# Database 的选择

### Postgres



### DynamoDB

1. **Comments Database**: For the comments database, we'll choose DynamoDB because it is a fast, scalable, and highly available database. It's is a good fit for our use case because we are storing simple comments that don't require complex relationships with cross table queries or ACID transactions. It also provide automatic horizontal scaling on writes based on provided partition key (we can use LiveVideoId here as our shard key, so all related comments from one live video is together within one shard). DDB scale horizontally without your application managing shard placement or rebalancing. With standard PostgreSQL, scaling writes across multiple database shards usually requires you to design and operate the shard routing, data placement, rebalancing, and cross-shard query behavior yourself.



### OLAP - snowflake

OLAP stands for **Online Analytical Processing**. It means databases and tools built for analyzing large amounts of data, such as totals, averages, trends, and reports across many rows. OLAP is fast than postgres/DynamoDB for analytics because it stores and reads data by column. Snowflake are built for fast analytics (near real time) across many pre-aggregated rows and time ranges at a large scale



### Massive Write thoughput? Cassandra&#x20;

Cassandra; wide collumn store. does not restrict on column &#x20;

* Highly avaialble >> consistency. note that there is certainly no strong cross table/shard consistency within Cassandra. Leaderless Replication nodes give the high availability and fault tolerance
* Highly scalable: data partitioning with consistent hashing allow Cassandra highly scalable&#x20;
*

When to use?\
heavily write >> read, High write throughput 100K TPS





