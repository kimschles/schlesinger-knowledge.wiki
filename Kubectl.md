https://www.katacoda.com/courses/kubernetes/launch-single-node-cluster
https://www.katacoda.com/courses/kubernetes/kubectl-run-containers

Check your version of minikube
* `minikube version` 

Start your cluster 
* `minikube start` 

See details about your cluster and its health 
* `kubectl cluster-info` 

View the nodes in your cluster 
* `kubectl get nodes` 

Deploy a container onto the cluster 
* `kubectl run <name_of_deployment> <properties>`
* `kubectl run --image=<name_of_image_here> server --port=80`

Check the status of your pods 
* `kubectl get pods` 

View the status of your deployment
* `kubectl get deployments`

More information on your deployment 
* `kubectl describe deployment <name_of_deployment>`

Show the services you are running 
* `kubectl get svc` 

Scale up the number of pods you have running 
* `kubectl scale --replicas-3 deployment http`


Provide a dynamic port to a container with NodePort
* `kubectl expose deployment first-deployment --port=80 --type=NodePort`
