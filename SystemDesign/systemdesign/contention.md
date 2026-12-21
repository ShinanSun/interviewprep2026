# Contention

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

witing it into the distributed lock in redis with a ttl at 10min

The NX guanrantees compare before set with atomic property at write&#x20;

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

4 to choose:\
\- conditional write: we compare at the row level atomically with row level locking before write transction completed to avoid double writes. WHERE inventory>0\
\- Pessimistic Locking: when u have to deal with very heavy collision issue where there are lots of race condition for the same ticket happens. You lock before process.&#x20;

&#x20;    \- Distributed Lock with redis at a TTL                  &#x20;

-Optimistic Concurrent Control OOC: when the collsion is relatively rare, u can handle with a version number to avoid double writes, if the verison number for wrting is no longer consistent, we retry. \
\- Serializable: more heavy and expensive



<figure><img src="../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>
