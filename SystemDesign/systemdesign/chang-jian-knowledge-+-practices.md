# 常见 knowledge + practices

numbers to know

Cache / active working data → RAM

* Read < 1ms
* Write < 1ms
* Throughput for read/write: 100k QPS per instance for in-memory caches like ElastiCache Redis.
* Memory-bound (up to 1TB)

\
Database files / durable data → SSD

* Read \~5ms || Read throughput  \~50k TPS
* Write \~10ms | | Write throughput \~10k TPS
* 64 TiB+ storage capacity



App Server compute:\
\- 1k RPS per instance&#x20;



### 1. 如何保证生产Global unique ID ？ Snowflake-style ID

Snowflake-style ID 最早来自 **Twitter（现在的 X）在 2010 年公开的 Snowflake 项目**。Twitter 当时需要为大量 Tweet 等对象生成 ID，但传统数据库的 auto-increment ID 很难在多台机器、多个数据中心同时扩展：大家都去请求同一个 counter，会形成中心化瓶颈和单点风险。 Annotation 1 ([blog.x.com](https://blog.x.com/en/engineering/announcing-snowflake), [github.com](https://github.com/twitter-archive/snowflake))

它的核心想法很漂亮：

> **不要先请求中央系统拿号码；让每台机器在本地就能生成一个全局不重复的数字。**

把下面三件事打包进一个 64-bit number：

```
timestamp + worker/machine ID + sequence number
```

Twitter 的早期实现正是用 timestamp、worker number 和 sequence number；worker ID 在启动时通过协调服务分配，以确保不同 generator 不会拿到同一编号。([blog.x.com](https://blog.x.com/en/engineering/announcing-snowflake), [github.com](https://github.com/twitter-archive/snowflake/blob/b3f6a3c6ca/src/main/scala/com/twitter/service/snowflake/IdWorker.scala))

它成为常见实践，不是因为 “Snowflake” 这个名字本身，而是因为它解决了一个很普遍的 trade-off：

| 方案                      | 优点                                  | 问题                             |
| ----------------------- | ----------------------------------- | ------------------------------ |
| Database auto-increment | 最简单、严格唯一                            | central DB/counter 可能成为瓶颈      |
| Random UUID             | 不需协调、容易生成                           | 很长，不适合直接做短链接 code              |
| Random Base62           | code 短、难猜                           | 需要 collision check + retry     |
| Snowflake-style ID      | 本地高速生成、全局唯一、较短、roughly time-ordered | 要管理 worker ID 和 clock rollback |

Snowflake ID 很适合：Tweet ID、订单 ID、消息 ID、短链接内部 ID 等。它的好处是 ID generator 可以有多台机器并发运行；每台机器本地生成，不需要每个请求都同步访问中央数据库。([blog.x.com](https://blog.x.com/en/engineering/announcing-snowflake), [github.com](https://github.com/twitter-archive/snowflake/blob/b3f6a3c6ca/src/main/scala/com/twitter/service/snowflake/IdWorker.scala))

但在短链接面试中，不要因为它“常见”就强行用。更成熟的表达是：

> For an initial design, I can generate random Base62 codes and use a conditional write to detect collisions. If ID generation itself becomes a high-throughput bottleneck, I can use a Snowflake-style distributed ID generator and Base62-encode the result.

也就是说：**规模化方案**：Snowflake numeric ID → Base62

* **最终安全网**：数据库仍拒绝重复 `shortCode`

这样你展示的是：先选简单可行的方案，再在规模需要时升级，而不是背诵某个技术名词。



#### 2: Read Scale: "How do you handle millions of concurrent reads for the same cached data?"Hot key issues in Cache layer? <a href="#how-do-you-handle-millions-of-concurrent-reads-for-the-same-cached-data" id="how-do-you-handle-millions-of-concurrent-reads-for-the-same-cached-data"></a>

Implement request coalescing pattern: basically if we have 5K request for the same key, we will make it a signle request to the cache storage instead of asking 5k times to produce hot read on a single key.  Request Coalesce reduces the backend load from potentially infinite to exactly N ( few).



When coalescing isn't enough for extreme loads, you need to distribute the load itself. ⇒ **Cache Key Fanout:**

Cache key fanout spreads a single hot key across multiple cache entries. Instead of storing the celebrity's post under one key, you store identical copies under ten different keys. So client can randomly pick one to spreading the requests workload. You can do this by just appending a random number or add salt to the key, like feed:taylor-swift:1, feed:taylor-swift:2, etc.

The trade-off with fanout is memory usage, cache consistency and complex validations in the server logic. You're storing the same data multiple times, and invalidation becomes more complex since you need to clear all copies. But for read-heavy scenarios where the hot key problem threatens availability, this redundancy is a small price for staying online.



3. How to scale Redis cluster to handle high concurrent users request? How do you scale your cache infrastructure to handle 10M concurrent users requesting feeds?

"With 10M concurrent users requesting feeds, a single cache instance can only handle \~100k requests per second, creating a massive bottleneck. The solution is regional cache masters with read replicas. Each region deploys one cache master that stores the complete regional feed (\~2000 recent articles), with multiple read replicas to distribute query load. Write operations from our feed generation workers go to the master, while user feed requests are load-balanced across all replicas. Since regional feeds are small enough to fit entirely in memory, we avoid complex sharding and can scale read capacity simply by adding replicas. With \~100 cache instances total across regions, we can handle the 10M concurrent requests while maintaining sub-200ms response times."



4. How would you make the Redis check and insert safe when two duplicate clicks for the same user and ad arrive at nearly the same time on different servers?

This is a two server race issue in Redis. Redis has a atomic check and set operation. Redis check the key existence first before creating a new insertion. So only one of the two concurrent request can succeed.&#x20;

In DB, this context is called **row-level lock. Row-level lock** means locking one relational database record so only one transaction can change it at a time.&#x20;



5. How would you handle hot partition for write into DB that would potentially overwhelm the database?

To address this, we can dynamically distribute the load by appending a random numerical suffix to the HOT partition key of each adId for these high-traffic ads. For instance, for a popular ad, instead of having a single partition key, we would create multiple keys like ‘adId:1’, ‘adId:2’, etc., up to ‘adId:10’.

This spreads the load across ten partitions, significantly mitigating the risk of any single partition becoming a bottleneck.



6. Handling continunous event stream processing?

* real-live stream processing pipeline: client -> event processor -> kinesis stream/kafka -> flink/Spark mapreduce processor (for aggreting data in a window) -> store in DB -> data analyzer server -> client side viewing the analytic metrics
* for data integrity and fault toleracene, we can add a periodic reconsiliation server: where we periodically run a cron scheduler to fix any incorrect data and correct them in the DB.  Kafka-> S3 -> MapReducer server (bind with cron schedular) -> write and correct rows in DB when conflicts



7. handling idempotency? click once vs click N times is the same result

* add a redis with a unique key to deduplicate the procedures to make sure the operation is legitiment. The unique key can be like ad\_id + user\_id + impression\_id ...&#x20;

&#x20;    &#x20;

If we have tens of thousands of comments or feeds or posts to display for a specific user, how can we allower users to "infinite scrolling" ??&#x20;



#### Viewers can see comments made before they joined the live feed <a href="#id-3-viewers-can-see-comments-made-before-they-joined-the-live-feed" id="id-3-viewers-can-see-comments-made-before-they-joined-the-live-feed"></a>

When a user joins a live video, they need two things:

1. They should immediately start seeing new comments as they are posted in real-time
2. They should see a history of comments that were posted before they joined

For the history of comments, users should be able to scroll up to view progressively older comments - this UI pattern is called "<a href="https://builtin.com/ux-design/infinite-scroll" target="_blank">infinite scrolling</a>" and is commonly used in chat applications.We can fetch the initial set of recent comments using our GET /comments/:liveVideoId endpoint.&#x20;

SOLUTION:\
Pagination is a common technique used to break up a large set of results into smaller chunks. It is typically used in conjunction with infinite scrolling to allow users to load more results as they scroll down the page.Whenever you have a requirement that involves loading a large set of results, you should consider pagination.When it comes to implementing pagination, there are two main approaches: offset pagination and cursor pagination.

A better approach is to use cursor pagination. Cursor pagination is a technique that uses a cursor to specify the starting point for fetching a set of results.&#x20;

Additionally, cursor pagination is stable, meaning that if a comment is added or deleted while the user is scrolling, the cursor will still point to the correct item in the list of results.

**Example request:**&#x20;

When the user opens a live video or news feed page, the client automatically requests the newest page of comments.

```
GET /comments/video1?pageSize=10&sort=desc
```

The server returns comments newest first. The client displays them and saves the **oldest** comment's cursor, because that is the boundary for loading older history.

```
{  "comments": [    { "commentId": "105", "createdAt": "..." },    { "commentId": "104", "createdAt": "..." },    { "commentId": "103", "createdAt": "..." }  ],  "nextCursor": "103"}
```

When the user scrolls up, the client sends that cursor. Cusor key can be a compound hash key of last comment id and timestamp (createdAt for comment object)

```
GET /comments/video1?cursor={lastCommentId+createdAt}&pageSize=10&sort=desc

GET /comments/video1?nextCursor={}&pageSize=10&limit=10
```



#### CDN and DNS

**DNS and CDN are different layers**, though one company (such as Cloudflare) can provide both.

```
User → DNS → finds where to go
User → CDN → receives cached/edge-served content
```

<table data-header-hidden><thead><tr><th width="157.412353515625"></th><th></th><th></th></tr></thead><tbody><tr><td></td><td>DNS</td><td>CDN</td></tr><tr><td>Main job</td><td>Resolves domain name → IP / endpoint</td><td>Delivers content from an edge location</td></tr><tr><td>Example</td><td><code>api.example.com → 203.0.113.10</code></td><td>Serve images, JS, video near the user</td></tr><tr><td>Typical data</td><td>DNS records: A, AAAA, CNAME, MX</td><td>Cached static assets; sometimes API proxying</td></tr><tr><td>Performance impact</td><td>Fast routing lookup</td><td>Reduces latency and origin-server load</td></tr></tbody></table>

They often work together:

```
User requests www.example.com
→ DNS returns a Cloudflare / CloudFront endpoint
→ CDN edge serves cached content
→ CDN contacts your origin only on a cache miss
```

So: **DNS tells the browser where to go; CDN helps deliver the content efficiently once it gets there.**



Exactly. Same cloud provider may offer both, but they are separate services:

| Cloud      | DNS service    | CDN / edge-delivery service |
| ---------- | -------------- | --------------------------- |
| AWS        | Route 53       | CloudFront                  |
| GCP        | Cloud DNS      | Cloud CDN                   |
| Azure      | Azure DNS      | Azure Front Door            |
| Cloudflare | Cloudflare DNS | Cloudflare CDN              |

A typical AWS setup is:

```
www.example.com
   ↓ DNS lookup
Route 53
   ↓ Alias record
CloudFront distribution
   ↓ cache miss only
Your origin: ALB / API Gateway / S3 / EC2
```

Route 53 is responsible for answering “where should `www.example.com` go?” CloudFront is responsible for caching/proxying content at edge locations. AWS documents this as a Route 53 alias record pointing to a CloudFront distribution. ([docs.aws.amazon.com](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html))

You can also mix providers:

```
Route 53 DNS → Cloudflare CDN
Cloudflare DNS → CloudFront CDN
Cloud DNS → CloudFront CDN
```

DNS only needs to point the domain to the CDN endpoint. GCP similarly separates Cloud DNS from Cloud CDN, while Azure DNS and Azure Front Door are separate services. ([docs.cloud.google.com](https://docs.cloud.google.com/dns/docs), [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/frontdoor/))

