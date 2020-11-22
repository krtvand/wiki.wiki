### Difficulties
- Rebalancing

###  Features
- unlike other messaging systems, the **messages on a topic are not immediately removed after they are consumed**.  Instead, the configuration of each topic determines how much space the topic is permitted and how it is managed. Concept of making data expire is called as Cleanup. Its a Topic level configuration. It is important to restrict log segment to continue grow in size. [read more](https://medium.com/@sunny_81705/kafka-log-retention-and-cleanup-policies-c8d9cb7e09f8)
- log retention. after specified period of time/log size logs will be compacted or deleted:
    - Time Based Retention.
    - Size Based Retention.


### Exactly once processing
the same event can be processed multiple times due to following problems:
- message duplicated from publisher side for example due to retried write operation after some network error.
- consumer reads the same message twice.

Solutions:
- To prevent duplications from publisher we can use Transactions. [read more](https://cwiki.apache.org/confluence/display/KAFKA/Transactional+Messaging+in+Kafka)
- To avoid duplicate reading on consumer. we should store read offset [source](https://stackoverflow.com/questions/29647656/effective-strategy-to-avoid-duplicate-messages-in-apache-kafka-consumer)

### Unique constraint
Not supported. Log compaction though allows it to work as a data store quite well for some use cases
> Kafka is more of a message queue than a data store.
>