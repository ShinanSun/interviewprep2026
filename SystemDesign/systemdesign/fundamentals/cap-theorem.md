# CAP Theorem

### What is CAP Theorem? <a href="#what-is-cap-theorem" id="what-is-cap-theorem"></a>

At its core, CAP theorem states that in a distributed system, you can only have two out of three of the following properties:

* **Consistency**: All nodes see the same data at the same time. When a write is made to one node, all subsequent reads from any node will return that updated value.
* **Availability**: Every request to a non-failing node receives a response, without the guarantee that it contains the most recent version of the data.
* **Partition Tolerance**: The system continues to operate despite arbitrary message loss or failure of part of the system (i.e., network partitions between nodes).

When to Choose Consistency

Some systems absolutely require consistency, even at the cost of availability:

1. **Ticket Booking Systems**: Imagine if User A booked seat 6A on a flight, but due to a network partition, User B sees the seat as available and books it too. You'd have two people showing up for the same seat!
2. **E-commerce Inventory**: If Amazon has one toothbrush left and the system shows it as available to multiple users during a network partition, they could oversell their inventory.
3. **Financial Systems**: Stock trading platforms need to show accurate, up-to-date order books. Showing stale data could lead to trades at incorrect prices.

#### When to Choose Availability <a href="#when-to-choose-availability" id="when-to-choose-availability"></a>

The majority of systems can tolerate some inconsistency and should prioritize availability. In these cases, eventual consistency is fine. Meaning, the system will eventually become consistent, but it may take a few seconds or minutes.

1. **Social Media**: If User A updates their profile picture, it's perfectly fine if User B sees the old picture for a few minutes.
2. **Content Platforms (like Netflix)**: If someone updates a movie description, showing the old description temporarily to some users isn't catastrophic.
3. **Review Sites (like Yelp)**: If a restaurant updates their hours, showing slightly outdated information briefly is better than showing no information at all.

The key question to ask yourself is: "Would it be catastrophic if users briefly saw inconsistent data?" If the answer is yes, choose consistency. If not, choose availability.

### CAP Theorem in System Design Interviews <a href="#cap-theorem-in-system-design-interviews" id="cap-theorem-in-system-design-interviews"></a>

Understanding CAP theorem matters because it should be one of the first things you discuss in a system design interview as it will have a meaningful impact on how you design your system.In a system design interview, you typically begin by:

1. Aligning on functional requirements (features)
2. Defining non-functional requirements (system qualities)

When discussing non-functional requirements, CAP theorem should be your starting point. You need to ask the all important question: "Does this system need to prioritize consistency or availability?"If you prioritize consistency, your design might include:

* **Distributed Transactions**: Ensuring multiple data stores (like cache and database) remain in sync through two-phase commit protocols. This adds complexity but guarantees consistency across all nodes. This means users will likely experience higher latency as the system ensures data is consistent across all nodes.
* **Single-Node Solutions**: Using a single database instance to avoid propagation issues entirely. While this limits scalability, it eliminates consistency challenges by having a single source of truth.
* **Technology Choices**:
  * Traditional RDBMSs ([PostgreSQL](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-reads/postgres), MySQL)
  * Google Spanner
  * <a href="https://www.hellointerview.com/learn/system-design/deep-dives/dynamodb" target="_blank">DynamoDB</a> (in strong consistency mode)

On the other hand, if you prioritize availability, your design can include:

* **Multiple Replicas**: Scaling to additional read replicas with asynchronous replication, allowing reads to be served from any replica even if it's slightly behind. This improves read performance and availability at the cost of potential staleness.
* **Change Data Capture (CDC)**: Using CDC to track changes in the primary database and propagate them asynchronously to replicas, caches, and other systems. This allows the primary system to remain available while updates flow through the system eventually.
* **Technology Choices**:
  * [Cassandra](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-writes/cassandra)
  * <a href="https://www.hellointerview.com/learn/system-design/deep-dives/dynamodb" target="_blank">DynamoDB</a> (in multiple availability zone configuration)
  * [Redis](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-reads/redis) clusters

Most modern distributed databases offer configuration options for both consistency and availability. The key is understanding which to choose for your use case.\
<br>

