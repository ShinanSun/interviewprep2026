# Kafka



Producer:&#x20;

Consumers:

Broker: **broker** is a storage server in Kafka. It stores partition logs on disk and serves reads and writes for those partitions. A topic is not the storage itself. It is the name that groups related partitions stored across brokers.

Topics: A topic is a logical grouping of messages. Topics are the way you publish and subscribe to data in Kafka. When you publish a message, you publish it to a topic, and when you consume a message, you consume it from a topic. Topics are always multi-producer; that is, a topic can have zero, one, or many producers that write data to it.





<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>



<a href="https://notes.stephenholiday.com/Kafka.pdf" target="_blank">Apache Kafka</a> is an open-source distributed event streaming platform that can be used either as a <a href="https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#queue" target="_blank">message queue</a> or as a <a href="https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies#streams--event-sourcing" target="_blank">stream processing system</a>. Kafka excels in delivering high performance, scalability, and durability. It's engineered to handle vast volumes of data in real-time, and when configured properly (with appropriate replication and acknowledgment settings), it can provide strong guarantees against message loss.



It's a common anti-pattern in system design interviews to store large blobs of data in Kafka. Kafka is not a database, and it's not meant to store large files. It's meant to store small messages that can be processed quickly.\
For example, when designing YouTube, we need to perform post-processing on videos after uploading to chunk and transcode them. Naively, you might place the videos in Kafka so that the chunk/transcoding worker can pull them off the queue asynchronously and process them. This is not a good idea. Instead, you should store the videos in a distributed file system like S3 and place a message in Kafka with the location of the video in S3. This way, the Kafka message is small and serves as a pointer to the full video in S3.
