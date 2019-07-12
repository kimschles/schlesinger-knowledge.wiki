Should persistent storage (dbs and key value stores) be put in a kubernetes cluster or extracted from K8s? 

We recommend hosting your databases and key value stores outside of kuberenetes because statefulsets with persistent volumes complicate cluster upgrades, requires you to implement distributed file systems, and may require you to customize your ami. 

Where persistence is necessary, we’d prefer to use datastores outside of the cluster, but residing in the same vpc/network.