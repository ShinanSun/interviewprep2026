# Consistent Hashing

#### Consistent Hashing <a href="#consistent-hashing" id="consistent-hashing"></a>

Consistent hashing is a technique that solves the problem of data redistribution when adding or removing a instance in a distributed system. The key insight is to arrange both our data and our databases in a circular space, often called a "hash ring."Here's how it works:

1. We first create a hash ring with a fixed number of points. To keep it simple, let's say 100.
2. We then place our database nodes on the hash ring. In the case where we have 4 databases, we could put them at points 0, 25, 50, and 75.
3. In order to know which database an event should be stored on, we first hash the event ID like we did before, but instead of using modulo, we just find the hash value on the ring and then move clockwise until we find a database instance.

In reality, a hash ring usually has a hash space of 0 to 2^32 - 1 not 0-100, but the concept is the same.How did this solve our problem? Let's look at what happens when we add or remove a database:**Adding a Database (Database 5)** Let's say we add a fifth database at position 90 on our ring. Now:

* Only events that hash to positions between 75 and 90 need to move
* These events were previously going to DB1 (at position 0)
* All other events stay exactly where they are!



<figure><img src="../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

Only events that hashed to 75-90 on the ring need to bemoved!Hash Ring with DB5 addedWhereas before almost all data needed to be redistributed, with consistent hashing, we're only moving about 60% of the events that were on DB1 (the 75-90 range, which is 15 out of DB1's 25-unit span), or roughly 15% of all our events.**Removing a Database** Similarly, if Database 2 (at position 25) fails:

* Only events that were mapped to Database 2 need to move
* These events will now map to Database 3 (at position 50)
* Everything else stays put

<figure><img src="../../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

Hash Ring with DB2 removed

##### Virtual Nodes <a href="#virtual-nodes" id="virtual-nodes"></a>

We've made good progress, but there is still just one problem. In our example above where we removed database 2, we had to move all events that were stored on database 2 to database 3. Now database 3 has 2x the load of database 1 and database 4. We'd much prefer if we could spread the load more evenly so database 3 wasn't overloaded.The solution is to use what are called "virtual nodes". Instead of putting each database at just one point on the ring, we put it at multiple points by hashing different variations of the database name.

<figure><img src="../../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

Virtual node for database 1so that any event hashed to 16-20 goes to DB1Hash Ring with Virtual NodesFor example, instead of just hashing "DB1" to get position 0, we hash "DB1-vn1", "DB1-vn2", "DB1-vn3", etc., which might give us positions 20, 35, 65 and so on. We do this for each database, which results in the virtual nodes being naturally intermixed around the ring.Now when Database 2 fails:

* The events that were mapped to "DB2-vn1" will be redistributed to Database 1
* The events that were mapped to "DB2-vn2" will go to Database 3
* The events that were mapped to "DB2-vn3" will go to Database 4
* And so on...

This means the load from the failed database gets distributed much more evenly across all remaining databases instead of overwhelming just one neighbor. The more virtual nodes you use per database, the more evenly distributed the load becomes.Virtual nodes also help when adding a new database. Without virtual nodes, a new node only takes load from its single clockwise neighbor. With virtual nodes, the new node's virtual positions are spread around the ring, so it absorbs a small chunk of data from multiple existing nodes. This gives you a much more balanced cluster from the start, rather than only relieving one overloaded neighbor.

#### Addressing Hot Spots <a href="#addressing-hot-spots" id="addressing-hot-spots"></a>

Even with virtual nodes distributing data evenly, hot spots can still occur. A hot spot is when one node gets a disproportionate amount of traffic because certain keys are far more popular than others. Think of a ticketing system where a Taylor Swift concert generates 100x the reads of any other event.Consistent hashing doesn't solve this on its own since it distributes keys evenly, not traffic. Here are a few strategies that real systems use:

* Read replicas: Replicate popular keys across multiple nodes and load-balance reads among them. This is the most common approach.
* Key-space salting: Append a random suffix to hot keys (e.g., taylor-swift-{0..9}) so they hash to different nodes. Reads then scatter across those nodes and get aggregated.
* Adaptive rebalancing: Monitor traffic in real-time and move specific key ranges off overloaded nodes. This is operationally complex but some systems (like DynamoDB) do it automatically.

In an interview, the key distinction to make is: virtual nodes prevent structural imbalance (uneven key distribution), while replication and key salting prevent workload imbalance (uneven traffic).

#### Data Movement in Practice <a href="#data-movement-in-practice" id="data-movement-in-practice"></a>

Consistent hashing tells you where data should live, but it doesn't magically teleport terabytes of data when a node goes down. In practice, most distributed databases use replication alongside consistent hashing to handle failures without moving data at all.For example, DynamoDB replicates each partition across three availability zones. When a primary node fails, a replica is promoted via a consensus algorithm like Raft, and no data needs to move. Cassandra works similarly, replicating data to N consecutive nodes on the ring so reads can be served from surviving replicas.Data movement really only happens during planned membership changes like adding capacity or permanently replacing a node to restore the replication factor. Even then, consistent hashing ensures only a bounded fraction of keys need to be re-replicated, not the entire dataset.

### Consistent Hashing in the Real World <a href="#consistent-hashing-in-the-real-world" id="consistent-hashing-in-the-real-world"></a>

While our example focused on scaling a database, note that consistent hashing applies to any scenarios where you need to distribute data across a cluster of servers. This cluster could be databases, sure, but they could also be caches, message brokers, or even just a set of application servers.We see consistent hashing (or variations of it) used in many heavily relied on, scaled, systems. For example:

1. [Apache Cassandra](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-writes/cassandra): Uses consistent hashing to distribute data across the ring
2. <a href="https://www.hellointerview.com/learn/system-design/deep-dives/dynamodb" target="_blank">Amazon's DynamoDB</a>: Uses consistent hashing under the hood for partition placement
3. <a href="https://en.wikipedia.org/wiki/Content_delivery_network" target="_blank">Content Delivery Networks (CDNs)</a>: Use consistent hashing to determine which edge server should cache specific content

Not every distributed system uses consistent hashing. Redis Cluster, for example, uses a fixed hash slot approach instead. It divides the key space into 16,384 slots using CRC16(key) mod 16384 and assigns ranges of slots to nodes. This is simpler to reason about, though it requires more coordination when rebalancing. The choice between consistent hashing and fixed hash slots is a real design trade-off you might discuss in an interview.

### When to use Consistent Hashing in an Interview <a href="#when-to-use-consistent-hashing-in-an-interview" id="when-to-use-consistent-hashing-in-an-interview"></a>

Most modern distributed systems handle [sharding](https://www.hellointerview.com/learn/courses/system-design/lesson/thinking-in-scale/sharding) and data distribution for you. When designing a system using DynamoDB, Cassandra, etc you typically just need to mention that these systems use consistent hashing (or a form of it) under the hood to handle scaling.However, consistent hashing becomes a crucial topic in infrastructure-focused interviews where you're asked to design distributed systems from scratch. Here are the common scenarios:

1. Design a distributed database
2. Design a distributed cache
3. Design a distributed message broker

In these deep infrastructure interviews, you should be prepared to explain several key concepts:

1. Why consistent hashing beats simple modulo-based [sharding](https://www.hellointerview.com/learn/courses/system-design/lesson/thinking-in-scale/sharding) for data distribution
2. How virtual nodes improve load balancing across the cluster
3. Strategies for handling node failures and additions
4. How hot spots arise and techniques to mitigate them (replication, key salting)
5. The relationship between consistent hashing and replication for fault tolerance

The key is recognizing when to go deep versus when to simply acknowledge that existing solutions handle this complexity for you. Most system design interviews fall into the latter category!

### Conclusion <a href="#conclusion" id="conclusion"></a>

Consistent hashing is one of those algorithms that revolutionized distributed systems by solving a seemingly simple problem: how to distribute data across servers while minimizing redistribution when the number of servers changes.While the implementation details can get complex, the core concept is beautifully simple - arrange everything in a circle and walk clockwise. This elegant solution is now built into many of the distributed systems we use daily, from DynamoDB to Cassandra.One thing to keep in mind: the term "consistent hashing" gets used loosely in practice. As Martin Kleppmann points out in Designing Data-Intensive Applications, some systems that claim to use consistent hashing actually use variations like hash-based partitioning with fixed slot ranges. The core principle of minimizing data movement during rebalancing is what matters, even if the exact implementation differs from the textbook ring approach.In your next system design interview, remember: you usually don't need to implement consistent hashing yourself. Just know when it's being used under the hood, and save the deep dive for those infrastructure-heavy questions where it really matters.

