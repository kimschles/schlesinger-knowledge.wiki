Check out these resources:
* [Kubernetes is a Platform Platform](https://github.com/kimschles/schlesinger-knowledge/wiki/Kubernetes-Platform)
* [Kubernetes vs. ECS](https://platform9.com/blog/kubernetes-vs-ecs/)
* [Official Kubernetes Glossary](https://kubernetes.io/docs/reference/glossary/?all=true)


Layer 

Cluster
* A set of computers that run containers managed by K8s  

Pod 
* A group of containers that K8 deploys and schedules. A pod is one node, and all containers in a pod share an IP address, kernel namespaces and filesystems via localhost

Deployment 
Label 

Master Node 
* Contains the Controller Manager, Scheduler and API Server

Worker Node 
* 

Controller Manager 
Scheduler 
Kubelet 

HPA 
* Horizontal Pod Autoscaler
* An API that scales the number of pod replicas based on CPU utilization or custom metric targets 

Job
* A task that runs until it is completed 

