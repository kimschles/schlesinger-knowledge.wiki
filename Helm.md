Helm is a package manager for Kubernetes 
A helm chart is a peice of software run in a K8s cluter

from https://www.katacoda.com/courses/kubernetes/helm-package-manager

## Commands 
Install helm
`curl -LO https://storage.googleapis.com/kubernetes-helm/helm-v2.8.2-linux-amd64.tar.gz`
`tar -xvf helm-v2.8.2-linux-amd64.tar.gz`
`mv linux-amd64/helm /usr/local/bin/` 

Initialize Helm on the server and client
`helm init`

Update helm charts so that they are up to date 
`helm repo update` 

Search for available helm charts
`helm search <name_of_software>`
example: `helm search redis` 

Inspect a chart
`helm inspect <name_of_chart_and_release>`
example: `helm inspect stable/redis` 

Deploy a chart to your cluster
`helm deploy <name_of_chart_and_release>`
example: `helm deploy stable/redis` 

Look at what you've deployed with helm
`helm ls` 