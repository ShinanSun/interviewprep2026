# Real-time Update



<figure><img src="../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>



### Kafka and Pub/Sub

Producer:&#x20;

Consumers:

Broker: **broker** is a storage server in Kafka. It stores partition logs on disk and serves reads and writes for those partitions. A topic is not the storage itself. It is the name that groups related partitions stored across brokers.

Topics: A topic is a logical grouping of messages. Topics are the way you publish and subscribe to data in Kafka. When you publish a message, you publish it to a topic, and when you consume a message, you consume it from a topic. Topics are always multi-producer; that is, a topic can have zero, one, or many producers that write data to it.





<figure><img src="../../.gitbook/assets/image (2) (1).png" alt=""><figcaption></figcaption></figure>



<a href="https://notes.stephenholiday.com/Kafka.pdf" target="_blank">Apache Kafka</a> is an open-source distributed event streaming platform that can be used either as a <a href="https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#queue" target="_blank">message queue</a> or as a <a href="https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#streams--event-sourcing" target="_blank">stream processing system</a>. Kafka excels in delivering high performance, scalability, and durability. It's engineered to handle vast volumes of data in real-time, and when configured properly (with appropriate replication and acknowledgment settings), it can provide strong guarantees against message loss.



It's a common anti-pattern in system design interviews to store large blobs of data in Kafka. Kafka is not a database, and it's not meant to store large files. It's meant to store small messages that can be processed quickly.\
For example, when designing YouTube, we need to perform post-processing on videos after uploading to chunk and transcode them. Naively, you might place the videos in Kafka so that the chunk/transcoding worker can pull them off the queue asynchronously and process them. This is not a good idea. Instead, you should store the videos in a distributed file system like S3 and place a message in Kafka with the location of the video in S3. This way, the Kafka message is small and serves as a pointer to the full video in S3.



### Pub/Sub System

A pub/sub system lets one service publish an event to a named topic or channel, then delivers it to every service subscribed to that topic or channel.



<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>





The main difference is durability.&#x20;

* Kafka is a durable event log that consumer can later replay, it is good when consumers must reliably process every event or catch up after downtime. durable event log that consumers can replay
* Redis Pub/Sub is low-latency live delivery and does not retain messages. Redis pub/sub provides low latency and super dynamic as well. servers can dynamically subscribe as viewers join a video. The fire-and-forget nature of Redis pub/sub isn't a problem because we're persisting comments to the database anyway. its not meant to design for duriability rather for fast reconnection and flexibility.&#x20;



可以，最容易记的版本是：

<table data-header-hidden><thead><tr><th width="132.29425048828125"></th><th></th><th></th></tr></thead><tbody><tr><td>Aspect</td><td>Redis Pub/Sub</td><td>Kafka</td></tr><tr><td>Core model</td><td>Live broadcast</td><td>Durable event log</td></tr><tr><td>Memory hook</td><td><strong>“Fire and forget.”</strong></td><td><strong>“Keep it—I’ll get it when I’m ready.”</strong></td></tr><tr><td>If a consumer is offline</td><td>Misses the message</td><td>Can catch up later</td></tr><tr><td>Message retention</td><td>No built-in retention</td><td>Stores events for replay</td></tr><tr><td>Consumption style</td><td>Push to currently connected subscribers</td><td>Consumer reads from an offset: <strong>“Give me everything since offset X.”</strong></td></tr><tr><td>Best for</td><td>Live comments, presence, transient notifications</td><td>Reliable processing, audit trails, recovery after downtime</td></tr><tr><td>Dynamic viewer groups</td><td>Natural: subscribe/unsubscribe as viewers join/leave</td><td>Less natural when many short-lived groups are created</td></tr><tr><td>Latency</td><td>Very low</td><td>Low, but optimized more for durability and throughput</td></tr></tbody></table>

Redis natively supports a publish/subscribe (Pub/Sub) messaging pattern: messages broadcast to multiple subscribers in real time. This is useful for building chat systems, real-time notifications, or any scenario where you want to decouple message producers from consumers

```
PUBLISH channel message   # Sends a message to all subscribers of 'channel'
SUBSCRIBE channel         # Listens for messages on 'channel'
```



<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>



the update servie is separated with client-side service <br>



<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>















