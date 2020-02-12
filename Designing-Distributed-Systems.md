# Designing Distributed Systems by Brendan Burns 

> Once upon a time, people wrote programs that ran on one machine and were also accessed from that machine. The world has changed. 

Materials: https://github.com/brendandburns/designing-distributed-systems

### Introduction 
* Distributed systems allow for apps to be always-available, and able to scale instantly 
* DS are more reliable because there's no longer 1-2 single points of failure, but they are complicated to build and debug 

## Part I: Single-Node Patterns 
* Distributed systems are "applications made up of many different components running on many different machines." 
* The goal of containers: 
    * draw boundaries around resources (this needs 2 cores and 16 GB of memory)
    * establish team ownership of the container
    * separation of concerns/UNIX philosophy: do one thing and do it well
* A good place to start building DS is to have multiple containers on one node. 

### The Sidecar Pattern 
* A sidecar enhances the functionality of the app it sits next to. It either enhances or extends the app. 
* Examples: 
    * topz sidecar: shows the output of the `top` command in the browser
    * Transforming an old application from http to https; adding HTTPS to a legacy service 
    * istio: enabling MTLS, the envoy proxy 
* A sidecar is like a case for a computer. It only fits on a certain type of computer, and provides an extra layer of security. It doesn’t do much on it’s own, though.
* [The Sidecar pattern in Kubernetes](https://www.magalix.com/blog/the-sidecar-pattern)

![](https://d33wubrfki0l68.cloudfront.net/b7b7a33a62a27dead666a7c5ffc61cb89eeecf78/040b2/images/blog/2015-06-00-the-distributed-system-toolkit-patterns/sidecar-containers.png)

### The Ambassador Pattern
* The ambassador container handles interactions between the application container and everything else. 
* Examples:
    * Client-side sharding a service
        * splitting up requests so that they go to different redis shards. The ambassador is twoemproxy. 
        *  https://github.com/brendandburns/designing-distributed-systems/tree/master/ambassadors
    * Service Brokering 
    * Request splitting 
    * Circuit-breaking 
    * Istio does this for a lot of things. Canary builds, blue/green deployments, service discovery 
* Istio does this for a lot of things. Canary builds, blue/green deployments, service discovery 
![](https://d33wubrfki0l68.cloudfront.net/5b7d4af2e37b1d337ef0bd90b65b7944d7ecac8d/1d5bc/images/blog/2015-06-00-the-distributed-system-toolkit-patterns/ambassador-containers.png)

### The Adapter Pattern 
* The adapter container makes changes to the main container’s output so it is standardized. Usually used for monitoring and logging purposes. 
* Examples:
    * [CKAD Prep: multi-container pods](https://github.com/bmuschko/ckad-prep/blob/master/3-multi-container-pods.md)
* An adapter is like a trash compactor. It takes a variety of inputs, but the output is always the same size and shape. 
![](https://d33wubrfki0l68.cloudfront.net/a55d1c355a9f778e38a775a87fd5b2b52db661dc/0c44c/images/blog/2015-06-00-the-distributed-system-toolkit-patterns/adapter-containers.png)
    
## Part II: Serving Patterns 
### Chapter 5: Replicated Load-Balancing Services
#### Stateless Services 
* In order to have a highly-available service (99.9% availability), you must have at least two replicas 
* Horizontal scaling means that new replicas are created as more requests are sent to the service. The replicas as the same size and shape as the originals. 
* Load balancing enables service replicas, and horizontal scaling 
* A _readiness probe_ lets a load balancer know when an app is ready to serve requests 
    * You will need to include a special URL that the readiness probe can touch 
* A service can be alive, but not ready. 

#### Session Tracked Services 
* When you need to map a user's request to a specific machine (there may be caching)
* > Generally speaking, this session tracking is performed by hashing the source and destination IP addresses and using that key to identify the server that should service the requests. So long as the source and destination IP addresses remain constant, all requests are sent to the same replica.

#### A Caching Layer
* A caching web proxy is a server that saves already-requested responses and sends them to users so that the server doesn't handle all those requests 
* Actions depend on cache hits, cache misses and cache backfills
* In the book, Varnish is the open-source project used to demonstrate web caching 
* Benefits of an HTTP reverse proxy: 
    * Rate limiting 
        * Varnish has a `throttle` plugin     
        * http response code `429` means too many requests 
        * `X-RateLimit-Remaining` can be put in a header, and tells the developer how many requests they have remaining 
    * SSL Termination 
        * SSL enables HTTPS. Termination means switching from HTTPS to HTTP. 
        * nginx can do this, varnish cannot 
        * in the example, nginx does SSL termination, hands requests to varnish which does its reverse-proxy thing

<hr>

### Chapter 9: Ownership Election 
* How do you scale the process of assignment? 
* If you want highly-available services, you must have a distributed system that assigns ownership 
* The easiest way is to establish ownership is by only having one instance, AKA a _singleton_. A singleton in Kubernetes has pretty good uptime because the container will be restarted if killed, and it will be moved to another machine if the node fails. 

#### The Basics of Master Election 
Two ways of applying master elections: 
1. Distributed Consensus Algorithms: Paxos and RAFT  
2. Use a key-value store that already has a DCA. Examples: etcd, Zookeeper and consul. 
* "compare-and-swap operation for a particular key" (not sure what that means)

#### Implementing Locks
* Locks are a way to establish temporary ownership
* The most straight-forward lock is the mutual exclusion lock (Mutex)
* > A [lock](https://stackoverflow.com/questions/2332765/lock-mutex-semaphore-whats-the-difference) allows only one thread to enter the part that's locked and the lock is not shared with any other processes.
* > A mutex is the same as a lock but it can be system wide (shared by multiple processes).
* In a distributed system, you can lock a key-value store with a mutex. 
* Steps: 
    1. Acquire the lock
    1. (if needed) If the lock doesn't exist, claim a lock. 
    1. When you're done, unlock
* In a distributed system, the process could fail while holding a lock. If there's no way to unlock, you're in trouble. The solution is TTL functionality to locks. 
* In etcd: "Keys in etcd can be set to expire after a specified number of seconds. You can do this by setting a TTL (time to live) on the key when sending a PUT request:" `curl http://127.0.0.1:2379/v2/keys/foo -XPUT -d value=bar -d ttl=5`
* TTL = Time to Live 
* You need to ensure that only one lock holder is allowed at a time. 
    
#### Implementing Ownership 
* Long-term ownership requires a renewable lock 
* Leases in etcd: 

##### Handling Concurrent Data Manipulation 

How does this work when rolling K8s master nodes? 

### Etcd on Katacoda
Steps: 
1. Create a Custom Resource Definition for the etcd operator
1. Create a service account, role and role-binding 
1. Create the etcd operator deployment 
1. Create the etcd cluster custom resource 
1. Install the etcd client 

 