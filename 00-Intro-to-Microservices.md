## Modern Microservices: An Introduction 
_Daniel Williams: June 21, 2018_ 
(https://github.com/kenzanlabs/modernmicroservices)

### Platforms & Infrastructure
* Must have an API 
    * SSH is not an API (talking to you, Ansible)
* Must be automatable 
* Must have software defined networking (SDN)
    * Virtual networking 
    * Allows reconfiguration of the network via API control 
    * Examples: AWS or GCP VPC 
* [Service Meshes](https://medium.com/microservices-in-practice/service-mesh-for-microservices-2953109a3c9a) are good 
    * Example: Istio 
    * Advanced proxying system 
    * Often handles load balancing, app request routing, circuit breaking 
* Storage 
    * Generally block storage 
    * Example: 
        * Elastic Block Storage (EBS)
        * K8s: EKS, GKE, KOPS
        * Amazon EC2
        * GCC 
        * OpenStack 
        * Ubuntu's MAAS 

### Continuous Delivery Tools
* Must have an API 
* Must be automatable 
* Must have triggers (for example, upon a successful build, deploy to to test env)
* Pipeline Diagram 
* Must have service discovery 
    * Allows a microservice to find other needed microservices 
* Must have health checks 
    * Verifies the microservice is running and happy 
    * Can be built into the microservice, handled by a [sidecar](https://docs.microsoft.com/en-us/azure/architecture/patterns/sidecar), or handled by an external service
* Integration and canary testing happens here 
* Examples: 
    * Spinnaker
    * Titus
    * AWS CodeDeploy, CodePipeline, CloudFormation 
    * Eureka, consul, etcd, AWS LBs
    * Terraform
    * Ansible
    * Chef and Puppet 

![](https://github.com/kenzanlabs/modernmicroservices/blob/master/0%20-%20Introduction/Continuous%20Delivery.svg)    

### Continuous Integration Tools
* Must have an API 
* Must be automatable
* Must have triggers
* Must have source storage (repos)
* Artifact storage is nice to have and required for larger systems 
* Unit and component testing happens here 
* Pipline digram
* Examples: 
    * Github, GitLab, BitBucket, Git 
    * Jenkins, TravisCI, GitLabCI, CircleCI
    * AWS and GCP Built Ins
    * Docker Repos
    * Code Analysis (a linter)

![](https://github.com/kenzanlabs/modernmicroservices/blob/master/0%20-%20Introduction/Continuous%20Integration.svg)


### Applications (Data Layer)
* Databases
* Deployments don't get cycled often
* This is where the $$$ is 
* Disaster recovery testing happens here 
* Examples: 
    * NoSQL: Redis, MongoDB, CouchDB
    * SQL: Postgres, MySQL, Maria, etc. 
    * Queues 
    * [Enterprise Service Bus](https://www.mulesoft.com/resources/esb/what-esb) 