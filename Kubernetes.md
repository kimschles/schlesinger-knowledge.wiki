https://www.youtube.com/watch?v=H-FKBoWTVws
https://github.com/reactiveops/k8s-workshop/tree/master/complete
https://console.cloud.google.com/getting-started?_ga=2.201732755.-327865664.1531857474&pli=1&tutorial=gke_quickstart
Pluarlsight: Getting Started with Kubernetes 

Kubernetes is a tool that orchestrates microservices that are build into containers 

Kubernetes is a tool that helps: 
* Ensure your apps are up 24/7 (as close as possible)
* Devs can deploy code multiple times per day
* Use cloud resources effeciently 
* Fault-tolerant, self-healing
* Scalability 


## K8s Building Blocks 
Cluster 
    * made of of masters and nodes

### Masters
parts of the master: 
    * `kube-apiserver`
        * exposes the REST API 
        * consumes JSON through mainfest files 
    * cluster store 
        * uses `etcd` (a key value store)
        * stores state and config
        * ensures the data is distributed, observable and consistent
    * `kube-controller-manager` 
        * controles nodes, enpoints and namespace controllers
        * watches for changes 
        * maintains _desired state_ 
    * `kube-scheduler` 
        * watches the apiserver for changes 

### Nodes 
parts of the node: 
    * kubelet
        * main k8s agent
        * register node with cluster
        * watches apiserver
        * creates pods 
        * reports to master
        * endpoint is exposed on :10255
    * controller
        * pulls images
        * starts and stops containers 
        * usually docker 
    * kube-proxy 
        * handles networking
        * pod IP addresses 
        * all containers in a pod have the same IP 
        * load balances across a service

Pods
    * Made up of one or more containers
    * Defined in a manifest file
    * The manifest file is sent to the apiserver
    * The scheduler deploys it to a node 
    * No matter how many containers are in your pod, they share an IP 
Services
Deployments 



Three types of Services in Kubernetes 
* NodePort (default)
* LoadBalancer
* ClusterIP


Question: How are databases run in K8s? 