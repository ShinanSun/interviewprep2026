# Handle Long Running Tasks



Solution: return HTTP Response with a jobId (DB: status pending) then process it asynchronously with Queue + Worker Pool\
\
\
\
During interview; Chose between TWO Choice of Queue;

* SQS&#x20;
* Kafka/Kinesis Stream

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>



When to use this Queue + Worker Pool ?

* Be concious about chosing this: every async qeuue hop we add is adding latency and new failure mode.

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>
