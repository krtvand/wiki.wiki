## Service Discovery

### Client side discovery
popular in Java.

pros:

cons: we have to create client library for each language

### Server side discovery

**Implementation**
- API Gateway. Simple implementation, but adds second hop to interaction between two services
- DaemonSet. (Maesh can be used) On each node run some daemon, that proxies all traffic from our application. It is challenging to provide consistency
- Network routing with iptables. Used in Kubernetes.


## Service Configuration
### Pull model
Application at start time requests configuration from DB, Github, etc
Used to not store ssl certificates locally (for security)
### Push model
Application gets config from arguments or env variables


# TODO affinity

## Monitoring and Alerting
### Push model
- too many events in systems with heavy load and systems that include a lot of microservices

### Pull model
- It is difficult to calculate RPS. App have to store historical data beatween polls from prometheus
- Difficult to calculate Response time (Latency). It is customary to calculate histograms

## [Service mesh](service_mesh.md)