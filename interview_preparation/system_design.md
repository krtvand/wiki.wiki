### System design interview
### Resources
- Prep for the system design interview. [link](https://github.com/donnemartin/system-design-primer)
- [LeetCode](https://leetcode.com/) questions, tasks from interviews
- [System Design practice](https://tianpan.co/notes/2016-02-13-crack-the-system-design-interview)
- [educative](https://www.educative.io/track/scalability-system-design-for-developers) good course with detail explanation of solutions 

keep in mind: _What makes it interesting, though, and sets it apart from a coding or an algorithms interview, is that whatever solution you come up with during the interview is just a side effect. What we actually care about is the thought process behind your design choices._ [source](https://www.palantir.com/2011/10/how-to-rock-a-systems-design-interview/)


#### How to approach a system design interview question
[source](https://github.com/donnemartin/system-design-primer#how-to-approach-a-system-design-interview-question)

The system design interview is an open-ended conversation. You are expected to lead it.

You can use the following steps to guide the discussion. To help solidify this process, work through the System design interview questions with solutions section using the following steps.

##### Step 1: Outline use cases, constraints, and assumptions
Gather requirements and scope the problem. Ask questions to clarify use cases and constraints. Discuss assumptions.

- Who is going to use it?
- How are they going to use it?
- How many users are there?
- What does the system do?
- What are the inputs and outputs of the system?
- How much data do we expect to handle?
- How many requests per second do we expect?
- What is the expected read to write ratio?
##### Step 2: Create a high level design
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
