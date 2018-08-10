Check out these resources:
* [Kubernetes is a Platform Platform](https://github.com/kimschles/schlesinger-knowledge/wiki/Kubernetes-Platform)
* [Kubernetes vs. ECS](https://platform9.com/blog/kubernetes-vs-ecs/)
* [Official Kubernetes Glossary](https://kubernetes.io/docs/reference/glossary/?all=true)


Layer 

Cluster
* A set of computers that run containers managed by K8s  
* A cluster refers to hardware 

CRD
* Custom Resource Definition 


Pod 
* Generally, one container 
    * One process in one container 
* A group of containers that K8 deploys and schedules. A pod is one node, and all containers in a pod share an IP address, kernel namespaces and filesystems via localhost
* A pod is the simplest thing in K8s. A set of running containers on your cluster

Deployment 
* Like a recipe written in `yaml` 
* Creates and updates pods
* Can scale up and down
* Can roll back or roll forward to different versions 

Label 

Master Node 
* Control everything in the cluster
* Contains the Controller Manager, Scheduler and API Server
* A computer in the cluster 

Worker Node 
* Houses all the containers and resources 

Controller Manager 
Scheduler 
Kubelet 

HPA 
* Horizontal Pod Autoscaler
* An API that scales the number of pod replicas based on CPU utilization or custom metric targets 

Job
* A task that runs until it is completed 

Service 
* An API object that descibes how to access objects 
* Exposes things 
* Like a load balancer: allows us to access pods in a consistent way 

Taint 

Namespace
* A way to segment out your workflow and workload 
* Applications within the same namespace can talk to each other 

Configmap 
*

Secrets 
* K8 has a secrets object
* Secrets are stored in etcd
* RO: store secrets in a cloud storage bucket, not in the container