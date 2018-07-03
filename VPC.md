Virtual Private Network 

A VPC is private subsection of AWS or GCP that you control. You decide who can access the resources you put in your VPC.


[An Introduction to Amazon VPC: Private Islands for Rent](https://www.youtube.com/watch?v=aMSWlV4whSg)

A VPC is like renting a private island from Amazon. 

### VPC 
* Self-contained: You get a CIDR of your choosing 
* You can customize your subnet structure, routing and security 

### Region
* Like the part of the earth where the island resides 
* In AWS, you select a region that is in one geographical area
* There are multiple datacenters
* You can have the datacenter close to you or your customers 
* A VPC lives in one region 

### Internet Gateway
* This is like the channel that takes you from your island to the ocean 
* All communication with the internet happens through IGW 
* One IGW per VPC 
* Public wubnets use as default gateway 
* Private subnets use a NAT gateway to send traffic to the IGW 

## Subnets
### Public Subnet
* Like the shallow water around the island 
    * Instances have public IP
    * Traffic will flow directly to the IGW
    * Can interface with instances inside 
    * Houses all ingress points to your VPC 
    * Security is important! Minimize your footprint

### DMZ
* Like the guest cabanas 
* VPN appliance

### Bastion Host 
* Like the helipad 
* An ingress point that is an alternative VPN 
* Access prive instances
    * SSH for Admins
    * Tunnel for automation tools
* Needs strict security
    * Restrict ports
    * SSH user-specific keys 

### Elastic Load Balancer
* Like the arrival jetty where vistors come and walk onto the island
* Public interface
* Gateway to your applications and services
* Expose different ports outside vs. inside
* SSL and SSL termination
* High availability and failover 

 

NAT 
Private 
### Routing Tables 
### Network ACLs 
### Security Groups
### Advanced Topics 