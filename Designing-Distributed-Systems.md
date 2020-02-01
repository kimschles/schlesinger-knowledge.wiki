# Designing Distributed Systems by Brendan Burns 

> Once upon a time, people wrote programs that ran on one machine and were also accessed from that machine. The world has changed. 

Materials: https://github.com/brendandburns/designing-distributed-systems

## Introduction 
* Distributed systems allow for apps to be always-available, and able to scale instantly 
* DS are more reliable because there's no longer 1-2 single points of failure, but they are complicated to build and debug 

## Single-Node Patterns 
* Distributed systems are "applications made up of many different components running on many different machines." 
* The goal of containers: 
    * draw boundaries around resources (this needs 2 cores and 16 GB of memory)
    * establish team ownership of the container
    * separation of concerns/UNIX philosophy: do one thing and do it well
* A good place to start building DS is to have multiple containers on one node. 

## The Sidecar Pattern 
* A sidecar enhances the functionality of the app it sits next to. It either enhances or extends the app. 
* Examples: 
    * topz sidecar: shows the output of the `top` command in the browser
    * Transforming an old application from http to https; adding HTTPS to a legacy service 
    * istio: enabling MTLS, the envoy proxy 
* A sidecar is like a case for a computer. It only fits on a certain type of computer, and provides an extra layer of security. It doesn’t do much on it’s own, though.
* [The Sidecar pattern in Kubernetes](https://www.magalix.com/blog/the-sidecar-pattern)

![](https://d33wubrfki0l68.cloudfront.net/b7b7a33a62a27dead666a7c5ffc61cb89eeecf78/040b2/images/blog/2015-06-00-the-distributed-system-toolkit-patterns/sidecar-containers.png)

## The Ambassador Pattern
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

## The Adapter Pattern 
* The adapter container makes changes to the main container’s output so it is standardized. Usually used for monitoring and logging purposes. 
* Examples:
    * [CKAD Prep: multi-container pods](https://github.com/bmuschko/ckad-prep/blob/master/3-multi-container-pods.md)
* An adapter is like a trash compactor. It takes a variety of inputs, but the output is always the same size and shape. 
![](https://d33wubrfki0l68.cloudfront.net/a55d1c355a9f778e38a775a87fd5b2b52db661dc/0c44c/images/blog/2015-06-00-the-distributed-system-toolkit-patterns/adapter-containers.png)
    

