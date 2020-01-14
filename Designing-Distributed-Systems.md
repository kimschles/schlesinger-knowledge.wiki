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
* Two containers: the application (core logic) and the sidecar (somehow improves the application)
* 3D model setup: Application container is a large block, sidecar container is a smaller block, and they are both sitting in water, which represents that both have access to the same filesystem, disk, network, etc. 
* Example use: adding HTTPS to a legacy service 
* Note: the `topz` docker container doesn't work. 
Error: 
```bash 
$ docker run --pid=container:${APP_ID} -p 8080:8080 brendanburns/topz:db0fa58 server --addr=0.0.0.0:8080

$ docker: Error response from daemon: OCI runtime create failed: container_linux.go:348: starting container process caused "exec: \"server\": executable file not found in $PATH": unknown.
ERRO[0001] error waiting for container: context canceled
``` 
* [The Sidecar pattern in Kubernetes](https://www.magalix.com/blog/the-sidecar-pattern)

