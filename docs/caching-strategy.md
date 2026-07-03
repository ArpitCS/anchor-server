# Location Caching with Elasticsearch — Reducing Google Places API Cost

## Overview

Goal: serve majority of location search requests from Elasticsearch cache. Only cache misses or invalid locations hit Google Places API.

Architecture flow:

```
User Query
    │
    ▼
[1] Input Validation Gate
    │ invalid? → reject (no API hit, no cache hit)
    │ valid?
    ▼
[2] ES Cache Lookup (geohash bucket or normalized text)
    │ hit? → return cached result
    │ miss?
    ▼
[3] Google Places API
    │
    ▼
[4] Write to ES index + return result
```

---

## How Platforms Like Swiggy Handle This

Swiggy/Zomato use layered location strategy:

- **Geohashing** (H3/S2) to group locations into grid cells — fast nearby lookup without per-coordinate API calls
- **Elasticsearch** as primary search layer — indexes location metadata (name, coordinates, type, serviceability polygon)
- **Redis** as L1 cache in front of ES — sub-millisecond for hot/repeated queries
- **MySQL/PostgreSQL** as source of truth for transactional data
- **Google Maps / Places API** only for cold cache misses or address resolution

ES shards by region (city/zone) to isolate hotspot traffic. Most "find hospitals near X" queries hit the same geohash bucket repeatedly — these serve from ES without any API call.

---

## Google Places API — What You Can Cache (Legally)

**Terms of Service constraint** (Section 3.2.3): you must **not** pre-fetch, index, store, or cache content from Places API responses. One exception:

> `place_id` is exempt from caching restrictions. Can be stored indefinitely.

**Strategy**: store `place_id` + your own enriched data (coordinates, name, type, serviceability) in ES. Never store raw API response fields (photos, reviews, formatted_address) beyond session.

Refresh `place_id` every 12 months — Google can change them. Refresh call:
```
GET https://maps.googleapis.com/maps/api/place/details/json
  ?place_id=<id>&fields=place_id&key=API_KEY
```
Free SKU: "Place Details - ID Refresh". Returns `INVALID_REQUEST` if ID stale.

---

## Validation Gate — Don't Cache Invalid Requests

Invalid location queries must **not** enter the cache lookup path. They will always miss ES, always hit Google API, and pollute the negative result space.

### Layer 1: Input Sanity (pre-query, zero cost)

```java
// Lat/lon range check
if (lat < -90 || lat > 90 || lon < -180 || lon > 180) → reject 400

// Text query minimum length
if (query.trim().length() < 3) → reject

// Gibberish heuristic: entropy check or regex
// "asdfghj", "12345678" → reject before any lookup
if (!isLikelyPlaceName(query)) → reject
```

### Layer 2: ES Existence Check (cheap, internal)

Before hitting Google, check if query resolves to anything in your ES index:

```json
GET /locations/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "name": { "query": "user input", "fuzziness": "AUTO" } } },
        { "geo_distance": { "distance": "500m", "location": { "lat": x, "lon": y } } }
      ],
      "minimum_should_match": 1
    }
  }
}
```

Hit → serve from ES.
Miss → proceed to Google.

### Layer 3: Google Geocoding / Address Validation API

Use Address Validation API when input granularity matters (user-typed address):

```
POST https://addressvalidation.googleapis.com/v1:validateAddress
{
  "address": { "addressLines": ["user input"] }
}
```

Key response fields:
- `verdict.addressComplete` — full address parsed
- `verdict.validationGranularity` — PREMISE, STREET, LOCALITY, etc.
- `verdict.possibleNextAction` — `ACCEPT`, `CONFIRM`, `FIX`

Only `ACCEPT` / `CONFIRM` → proceed to cache write. `FIX` or missing → return validation error to user, don't write to cache.

Geocoding API returns coordinates for almost any query (even partial), but **does not confirm existence**. Use `geometry.location_type`:
- `ROOFTOP` / `RANGE_INTERPOLATED` → valid, cacheable
- `APPROXIMATE` + long place_id → synthetic/uncertain → do not cache

---

## Elasticsearch Index Design for Location Cache

### Mapping

```json
PUT /location-cache
{
  "mappings": {
    "properties": {
      "place_id":       { "type": "keyword" },
      "name":           { "type": "text", "analyzer": "standard" },
      "name_keyword":   { "type": "keyword" },
      "location":       { "type": "geo_point" },
      "geohash":        { "type": "keyword" },
      "address":        { "type": "text" },
      "types":          { "type": "keyword" },
      "serviceable":    { "type": "boolean" },
      "city":           { "type": "keyword" },
      "cached_at":      { "type": "date" },
      "place_id_refreshed_at": { "type": "date" }
    }
  },
  "settings": {
    "index.requests.cache.enable": true,
    "number_of_shards": 5,
    "number_of_replicas": 1
  }
}
```

### Geohash Bucketing

Geohash precision controls bucket size:

| Precision | Cell size   | Use case |
|-----------|-------------|----------|
| 5         | ~5km × 5km  | City-level nearby |
| 7         | ~150m × 150m | Neighborhood |
| 9         | ~5m × 5m    | Building-level |

Generate geohash on write:

```java
import org.elasticsearch.common.geo.GeoHashUtils;

String geohash = GeoHashUtils.stringEncode(lon, lat, 7); // precision 7
doc.put("geohash", geohash);
```

Cache lookup by geohash prefix for nearby queries:

```json
{
  "query": {
    "prefix": { "geohash": "te7u" }
  }
}
```

---

## Cache Key Strategy

For text-based queries (autocomplete):
- Normalize: lowercase, trim, remove punctuation
- Cache key: `SHA256(normalized_query + city_code)`

For coordinate-based queries:
- Snap to geohash precision 7 cell center
- Cache key: `geohash_precision_7`

```java
String cacheKey = DigestUtils.sha256Hex(
    normalizeQuery(input) + "|" + cityCode
);
```

---

## Request Flow — Spring Boot Service

```java
@Service
public class LocationSearchService {

    public LocationResult search(LocationQuery query) {
        // Layer 1: input validation
        validate(query); // throws 400 if invalid

        // Layer 2: Redis L1 cache
        String cacheKey = buildCacheKey(query);
        LocationResult cached = redisCache.get(cacheKey);
        if (cached != null) return cached;

        // Layer 3: ES lookup
        LocationResult esResult = esRepository.search(query);
        if (esResult != null) {
            redisCache.set(cacheKey, esResult, Duration.ofHours(6));
            return esResult;
        }

        // Layer 4: Google Places API (cache miss only)
        PlacesResult googleResult = googlePlacesClient.search(query);
        if (!isValid(googleResult)) {
            throw new InvalidLocationException("Location not found");
        }

        // Write to ES + Redis
        LocationResult result = mapToResult(googleResult);
        esRepository.index(result);
        redisCache.set(cacheKey, result, Duration.ofHours(6));

        return result;
    }
}
```

---

## ES Cache Internals — How Caching Works

ES has three built-in cache layers relevant here:

### Node Query Cache
- Caches filter clause results (geo_distance, term, range)
- Shared across all shards on node
- Invalidated on segment merge (i.e., new writes)
- Good for: `geo_distance` filters on mostly-static location data

Config:
```yaml
# elasticsearch.yml
indices.queries.cache.size: 15%
```

### Shard Request Cache
- Caches complete query response per shard
- Only for `size: 0` (aggregation) queries or enabled explicitly
- Invalidated on any index refresh
- Good for: aggregation dashboards, city-level stats

Enable per-request:
```
GET /location-cache/_search?request_cache=true
```

### Field Data Cache
- For sorting/aggregating on `keyword` fields
- Set `indices.fielddata.cache.size: 30%`

**Practical implication**: location data changes rarely → high cache hit rate on geo filters. Target >75% hit rate:

```bash
curl -X GET "localhost:9200/_nodes/stats/indices/query_cache" | \
  jq '.nodes[] | {hits: .indices.query_cache.hit_count, misses: .indices.query_cache.miss_count}'
```

---

## Redis L1 in Front of ES

For hot queries (repeated autocomplete, popular areas), add Redis with short TTL:

```java
// Cache key: SHA256 of normalized query
// TTL: 5–30 min for autocomplete, 24h for resolved place_id lookups

String key = "loc:" + sha256(normalizedQuery);
String cached = redis.get(key);
if (cached != null) return deserialize(cached);

// ES query...
redis.setex(key, 1800, serialize(result)); // 30 min TTL
```

Flow:
```
Request → Redis (< 1ms) → ES (5–50ms) → Google Places (200–500ms)
```

---

## TTL Strategy by Query Type

| Query type | Redis TTL | ES TTL (cached_at check) | Notes |
|---|---|---|---|
| Text autocomplete | 5 min | 7 days | Changes rarely |
| Coordinate reverse-geocode | 30 min | 30 days | Very stable |
| Place details by place_id | 24 hours | 12 months | Refresh place_id annually |
| Serviceability polygon check | 1 hour | configurable | Business-driven |

---

## Handling Cache Invalidation

Staleness risks:
- Business closes / moves → stale cache entry
- Google updates place_id → stale ID

Strategies:
- **TTL-based expiry** — simplest; accept eventual staleness
- **Async refresh on access** — serve stale, trigger background refresh if `cached_at > threshold`
- **Webhook / change feed** — if you maintain your own provider DB (e.g. for `ebh-locations`), CDC → invalidate ES cache on provider update

For the Bajaj use case (doctor/hospital locations): serviceability and provider data changes more often than raw geocoordinates. Keep two separate caches:
- `location-geocache` — coordinates, place_id — long TTL
- `location-servicecache` — serviceability, provider metadata — short TTL, sourced from MySQL sync

---

## Cost Reduction Estimate

Assume 10,000 location searches/day. Without caching: 10,000 Google API calls.

With this architecture:
- ~70–80% served from Redis (repeated popular queries)
- ~15–25% served from ES (first hit in session, cold Redis)
- ~2–5% actual Google API calls (new/unknown locations)

Cost reduction: **95–98%** of API calls eliminated. Google Places Autocomplete = $2.83/1000 requests → from ~$28/day to ~$0.60/day at 10k queries.

---

## Summary Checklist

- [ ] Input validation gate before any cache lookup
- [ ] Normalize + hash query for cache key
- [ ] Geohash precision 7 for coordinate bucketing
- [ ] ES index with `geo_point`, `keyword` geohash, `cached_at`
- [ ] Redis L1 (5–30 min TTL) in front of ES
- [ ] Only `place_id` stored from Google response (ToS compliance)
- [ ] Address Validation API for user-typed inputs before ES write
- [ ] `location_type == APPROXIMATE` → do not cache
- [ ] place_id refresh job every 12 months
- [ ] Monitor ES query cache hit rate (target > 75%)
- [ ] Separate geocache (long TTL) from servicecache (short TTL)
