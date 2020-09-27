# Consistent hashing 

all possible hash values are splitted to chunks. Each partition process some number of chunks. 

Can be used in:
- **Apache Cassandra**. Default configuration. [Detail explanation](https://dzone.com/articles/introduction-apache-cassandras)
- **MongoDB**. [Detail explanation](https://docs.mongodb.com/manual/sharding/)
- **Postgresql**. The table is partitioned by specifying a modulus and a remainder for each partition. Each partition will hold the rows for which the hash value of the partition key divided by the specified modulus will produce the specified remainder. When creating a hash partition, a modulus and remainder must be specified. The modulus must be a positive integer, and the remainder must be a non-negative integer less than the modulus. Typically, when initially setting up a hash-partitioned table, you should choose a modulus equal to the number of partitions and assign every table the same modulus and a different remainder (see examples, below). However, it is not required that every partition have the same modulus, only that every modulus which occurs among the partitions of a hash-partitioned table is a factor of the next larger modulus. This allows the number of partitions to be increased incrementally without needing to move all the data at once. For example, suppose you have a hash-partitioned table with 8 partitions, each of which has modulus 8, but find it necessary to increase the number of partitions to 16. You can detach one of the modulus-8 partitions, create two new modulus-16 partitions covering the same portion of the key space (one with a remainder equal to the remainder of the detached partition, and the other with a remainder equal to that value plus 8), and repopulate them with data. You can then repeat this -- perhaps at a later time -- for each modulus-8 partition until none remain. While this may still involve a large amount of data movement at each step, it is still better than having to create a whole new table and move all the data at once.
- **Redis**. [Detail explanation](https://redis.io/topics/partitioning). It is recommended to use preharding. - start multiple redis instances (32/64) even if you have only one node. Implementation of partitioning can be very depends on you use redis as cache or data store.  <br> Implementations of Redis partitioning:
    * Redis Cluster - is the preferred way to get automatic sharding and high availability. Redis Cluster is a mix between query routing and client side partitioning. Redis Cluster does not use consistent hashing, but a different form of sharding where every key is conceptually part of what we call an **hash slot**. The user can force multiple keys to be part of the same hash slot by using a concept called **hash tags**.
    * Twemproxy - usefull if redis used as cache 
    * Clients supporting consistent hashing. redis-py does not support consistent hashing.
    
  Disadvantages of partitioning:
    * Operations involving multiple keys are usually not supported. For instance you can't perform the intersection between two sets if they are stored in keys that are mapped to different Redis instances (actually there are ways to do this, but not directly).
    * Redis transactions involving multiple keys can not be used.
        


Cannot be used:
- Mysql
