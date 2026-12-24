# Proximity Search

PostGIS provides geometry/geography types and GiST-based spatial indexes; it is the strongest choice for shape-aware queries. ([postgis.net](https://postgis.net/docs/manual-3.4/en/)) Redis GEO stores coordinates in a geospatial index and supports circle/box searches; its internal representation uses a geohash-derived 52-bit encoding. ([redis.io](https://redis.io/docs/latest/develop/data-types/geospatial/), [redis.io](https://redis.io/docs/latest/commands/geohash/)) Elasticsearch supports both points and arbitrary geo shapes, including spatial relations such as `intersects`, `within`, and `contains`. ([elastic.co](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-geo-shape-query), [elastic.co](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/geo-shape)) MongoDB’s `2dsphere` index supports proximity, polygon-bound, and intersection queries. ([mongodb.com](https://www.mongodb.com/docs/manual/core/indexes/index-types/geospatial/2dsphere/))

For a ride-sharing / delivery interview, the mature default answer is:

```
PostGIS: durable delivery-zone and geofence source of truth
Redis GEO: real-time driver-location index for nearby-driver matching
```

```
Driver location update
    → durable location store / event stream
    → Redis GEO hot index

Rider requests nearby drivers
    → Redis GEO candidate lookup
    → exact-distance / availability filtering
    → return nearest drivers
```

For the cell-boundary issue: search the rider’s geographic cell **and adjacent cells**, then calculate precise distance on the returned candidates. That prevents missing a driver who is physically close but encoded in the neighboring cell.

| Option                         | Index approach                                                             | Best for                                            | Frequent updates                     | Interview caveat                                                                              |
| ------------------------------ | -------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------- |
| **PostgreSQL + PostGIS**       | Spatial index, commonly GiST / R-tree-like bounding boxes                  | Delivery zones, geofencing, roads, polygons         | Higher cost at very high write rates | Use as the durable source of truth for complex shapes                                         |
| **Redis GEO**                  | Geohash-like sortable encoding                                             | Nearby drivers/couriers, live matching              | Excellent                            | Search the rider’s cell plus neighboring cells; optionally calculate exact distance afterward |
| **Elasticsearch / OpenSearch** | Modern Elasticsearch uses a Lucene **BKD tree** for geo fields—not geohash | Map search combined with keyword search and filters | Good for indexed search workloads    | Use as a search index, not the primary transactional database                                 |

| Query                                                        | Good product               |
| ------------------------------------------------------------ | -------------------------- |
| “Is this address inside the delivery zone?”                  | PostGIS                    |
| “Does this road intersect a restricted area?”                | PostGIS                    |
| “Find available drivers within 3 km now.”                    | Redis GEO                  |
| “Find Thai restaurants within 3 km, rating > 4.5, open now.” | Elasticsearch / OpenSearch |
| “Our app already stores everything in MongoDB.”              | MongoDB `2dsphere`         |

```
Ride-sharing default:

PostGIS      → zones, service areas, complex geometry
Redis GEO    → live driver-location index
OpenSearch   → optional restaurant/place discovery search
```

Elasticsearch can accept geohash as an input and can create geohash-grid aggregations, but its modern geo query index is BKD-based. Redis GEO is the one here that uses a geohash-like encoding for nearby-point lookup.



#### Elasticsearch <a href="#using-elasticsearch" id="using-elasticsearch"></a>

Elasticsearch should fit obviously into many system design interview questions. Anything that involves complex searches is probably a good candidate. The majority of the time Elasticsearch is invoked in interviews it will be attached via Change Data Capture (CDC) to an authoritative data store like Postgres or DynamoDB.

Some things to keep in mind when using Elasticsearch in your interview:

1. It's usually not a good idea to use Elasticsearch as your database. It's a search engine first and foremost, and while it's incredibly powerful it's not meant to replace a traditional database. Earlier versions of Elasticsearch had a lot of issues with consistency and durability, and many of the issues that plagued CouchDB are issues that have plagued Elasticsearch. All to say: if you need the data to persist, put it somewhere else.
2. Elasticsearch is designed for read-heavy workloads. If you're dealing with a write-heavy system, you might want to consider other options or implement a write buffer. While it might be convenient that you can add field for e.g. the number of likes on a post or impression counts, there's a lot of reasons this will cause ElasticSearch to struggle.
3. Ensure you account for the eventual consistency model of Elasticsearch. Your results _will_ be stale, sometimes significantly. If your use-case can't tolerate this, you may need to consider alternatives.
4. Elasticsearch is _not_ a relational database. You'll want to denormalize your data as much as possible to make search queries efficient. This may require some additional transformation logic on the write side to make it happen. You should aim for your results to be provided by 1 or 2 queries.
5. Not all search problems require it! If your data is small (< 100k documents) or doesn't change often, there are many other and faster solutions. See if a simple query against your primary data store is sufficient and only consider Elasticsearch if you find that to be insufficient.
6. You need to be careful you're keeping Elasticsearch in sync with the underlying data. Failures in synchronization can lead to drift and are a common source of bugs with Elasticsearch.

