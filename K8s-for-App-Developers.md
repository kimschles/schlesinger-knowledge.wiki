# Kubernetes for App Developers 

_Aaron Schlesinger, KubeCon 2018_ 

[Github Repo](https://github.com/aarons-demo-code/2018-12-12-KubeCon-North-America)

Using K8s is challenging for developers. There is no UX SIG for Kubernetes 

## App Developer Persona 
* 100%(ish) business logic 
* Work with, or are PMs
* 'Undifferentiated' tech is painful (the code that glues parts together)

## Kubernetes is Frustrating 
* The feedback loop is too long between applying yaml and seeing the result 
* What _is_ an app in K8s?  
* Conceptual overload and context switching 

## Concepts Needed to Deploy a Web App
* Pods 
* Pod networking
* Deployments (replicasets?)
* Services 
* Ingress
* Ingress Controllers
* Databases 
* RBAC 

## Case Studies 
* Heroku 
    * one command to get your app running on the internet `git push heroku master`
* Databases 
    * Provision the DB
    * Store the password 
    * Inject the password into the app 
* DB Migrations Possibilities:
    * Run migration before starting the app 
    * Run migration in an init container  
    * Run a migration job, then deploy      
* Athens 
    * Global proxy for Go dependency management system 
    * Project lead by arschles 

## Patterns K8s Should Strive To Implement for App Developers 
* Easy to start 
* Add features piecemeal
* Help with configs 
* Provision + secure secrets 
    * Make sure you can rotate passwords
* **Encode** things 

## 


