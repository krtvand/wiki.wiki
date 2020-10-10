### System design interview
### Resources
- Prep for the system design interview. [link](https://github.com/donnemartin/system-design-primer)
- [LeetCode](https://leetcode.com/) questions, tasks from interviews
- [System Design practice](https://tianpan.co/notes/2016-02-13-crack-the-system-design-interview)
- [educative](https://www.educative.io/track/scalability-system-design-for-developers) good course with detail explanation of solutions
- SOA vs Microservices (https://habr.com/ru/company/mailru/blog/342526/)

keep in mind: _What makes it interesting, though, and sets it apart from a coding or an algorithms interview, is that whatever solution you come up with during the interview is just a side effect. What we actually care about is the thought process behind your design choices._ [source](https://www.palantir.com/2011/10/how-to-rock-a-systems-design-interview/)


#### How to approach a system design interview question
[source](https://github.com/donnemartin/system-design-primer#how-to-approach-a-system-design-interview-question)

The system design interview is an open-ended conversation. You are expected to lead it.

You can use the following steps to guide the discussion. To help solidify this process, work through the System design interview questions with solutions section using the following steps.

##### Step 1: Outline use cases, constraints, and assumptions
Gather requirements and scope the problem. Ask questions to clarify use cases and constraints. Discuss assumptions. clarify functional(what service must do) and nonfunctional requirements (scalability, availability)

- Who is going to use it?
- How are they going to use it?
- How many users are there?
- What does the system do?
- What are the inputs and outputs of the system?
- How much data do we expect to handle?
- How many requests per second do we expect?
- What is the expected read to write ratio?
##### Step 2: Create a high level design
**Start with a simple solution first**
Outline a high level design with all important components.

Sketch the main components and connections
Justify your ideas
##### Step 3: Design core components
Dive into details for each core component. For example, if you were asked to design a url shortening service, discuss:

- Generating and storing a hash of the full url
- MD5 and Base62
- Hash collisions
- SQL or NoSQL
- Database schema
- Translating a hashed url to the full url
- Database lookup
- API and object-oriented design
##### Step 4: Scale the design
Identify and address bottlenecks, given the constraints. For example, do you need the following to address scalability issues?

Load balancer
Horizontal scaling
Caching
Database sharding
Discuss potential solutions and trade-offs. Everything is a trade-off. Address bottlenecks using principles of scalable system design.

##### Back-of-the-envelope calculations
You might be asked to do some estimates by hand. Refer to the Appendix for the following resources:

- [Use back of the envelope calculations](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html)
- [Powers of two table](https://github.com/donnemartin/system-design-primer#powers-of-two-table)
- [Latency numbers every programmer should know](https://github.com/donnemartin/system-design-primer#latency-numbers-every-programmer-should-know)


### System design interview questions with solutions

#### Designing a URL shortener
[solution_1](https://www.educative.io/courses/grokking-the-system-design-interview/m2ygV4E81AR) (preferable)  
[solution_2](https://tianpan.co/notes/84-designing-a-url-shortener)  
[solution_3](https://github.com/donnemartin/system-design-primer/blob/master/solutions/system_design/pastebin/README.md) (based on relational DB, not good for me)  
Encode Url:
- Choice 1. md5 from full url
- Choice 2. Distributed Seq Id Generator. Id int number converted to base62 string

Database. Storing urls.
- MySQL(bad!)(10k qps, slow, no relation), 
- KV (100k qps, MongoDB/HBase/Voldemort/Redis/Memcached)


#### Rate Limiting (local and distributed)
[solution_1](https://www.youtube.com/watch?v=FU4WlwfS3G0)  
Application need to reject requests from noisy neighbor.

**Step 1: Outline use cases**
- may be we can take Nginx? rate limiting can be archived with load balancer.
- we need distributed or single host limiter?

 
##### Step 3: Design core components
- Rules manager. retrieve and store definitions of what we should throttle. each service can send rules via api or we can describe rules in config file.
- Rate limiter (returns true/false for request)

throttled requests can be queued and repeated later or discarded 

##### Step 3.1 Rate limiting algorithm
- Token bucket algorithm

##### Step 3.2 how to integrate rate limiter with services?
- as instrumentation library. Pros: Fast
- as daemon. Pros: Programming language agnostic. own memory space 

##### Step 3.3 possible problems
- when we have a huge amount of users we should store buckets for each user in memory! we should clear unused.
- in distributed limiter we can give network split.


##### Step 4: Scale the design
to scale rate limiter we should create distributed limiter. To archive this rate limiters should be able to talk to each other and share information about how many tokens consumed. But sharing data take time and we must forsee situations when updates from neighbors about consumed tokens are delayed and our bucket may contain negative value of tokens. 
Sharing information between hosts can be implemented:
- broadcasting. each host send data to all neighbors. but there is problem of how host discover each others. Applicable to small clusters
- gossip protocol. 
- distributed cache (common store). Redis.
- master host. host send data only to master. master responses to them. master can be elected with consensus algorithm (RAFT, Paxos)
Communication between host: tcp or udp 


#### Notification Service
[solution_1](https://www.youtube.com/watch?v=bBTPZ9NdSk8)  
##### Step 1: Outline use cases, constraints, and assumptions

actors:
- publisher. sent messages
- subscriber. can subscribe for different types of messages

use cases:
- publisher create topic (optionally)
- publisher sent message (endpoint publish(message, topic))
- subscriber subscribe for topic ()

functional requirenents:
- subscriber can be unreachble for some period of time, so we should store messages to garanty delivering messages for each registered subscriber

potential problems:
- duplication of messages. can appear at publisher or on sender service due to network problems
- what we should do if message cannot be deliverep to subscriber? Subscriber can define rules.

##### Step 2: Create a high level design
![high level design](notification_service_high_level_design.png)

frontend service: 
- process requests from publishers. 
- stores metadata about topics and subscribers. 
- optionally metadata storage can be implemented as dedicated service.

reverse proxy:
- ssl termination
- rate limiting
- load balancing
- etc

(optional) metadata service:
caching layer between frontend and persistent storage. introducing this service we simplify frontend service.  

metadata database:
- must be fust
- low writes, many reads
- redis can be used
- must be distributed if there are millions of subscribers and many topics.

messages storage:  
has to store messages for several days to handle unavailability of subscribers. also should be fast and scalable.
Choosing solution:
- Can we use database? Yes
- SQL or NoSQL? NoSql - there are no relationship
- Which type of NoSql? We can use document oriented DB if messages are long, otherwise if messages are limited in size we can use key-value storage. Column Db also suitable. We can use Apache Cassandra (column DB), Amazon DynamoDB (key-value), Redis 
- message queues is suitable. for example Apache Kafka, Amazon SQS.

dead-letter queue:
- storing messages that failed to send. because subscriber unreachble

senders:
- pick message for given subscriber
- send


#### Distributed Message Queue
[solution_1](https://www.youtube.com/watch?v=iJLL-KPqBpM)
##### Step 1: Outline use cases, constraints, and assumptions
**functional requirements:**
- send_message(queue_name, content)
- receive_message(queue_name)

**non-functional requirements:**
scalabe
highly available
highly performant

##### Step 2: Create a high level design
![main components](distributed_message_queue_high_level_design.png)
- load balancer
- frontend. stateless service. It has functions of api gateway + server-side encryption/decryption for messages, Metadata service communication, request (messages) deduplication
- backend
- metadata service
