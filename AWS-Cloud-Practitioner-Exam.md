Cloud Practitioner Exam Prep
From LinuxAcademy 

* Provide a simple definition of the cloud 
> The cloud is a computer located somewhere else that you can access via the internet and use in some way. The servers are generally located in large data centers which are distributed all over the world.

* How a web request works 
1. The web server sends it's IP Address and Domain to a DNS server 
1. The browser sends the domain name to a DNS server (https://www.kimschlesinger.com)
1. The DNS server sends the IP address for the web server to user wants 
1. The browser sends the request to the IP address 
1. The server sends back the content to the user 
1. The user sees the web page! 
 
* Describe AWS from the 10,000 foot view 
> IaaS: Infrastructure as a Service: storage, computing power, databases, networking, analytics, dev tools, visualization, security 

* Define High Availability
> The thing you want is available when you try to access it 

* Define Fault Tolerance 
> The ability for something to withstand a certain amount of failure and still remain functional 

* Define Scalability 
> The ability to grow in size, capacity and scope when required 

* Define Elasticity 
> The ability to scale up and down when required (scalability only gets bigger, elasticity means you get bigger and smaller)  

* Describe the most common reasons individuals use cloud services 
> Storage, backups and sharing 

* Explain how AWS regions are distrubuted throughout the world and how they are structured for fault tolerance 
> AWS data centers and servers are located in multiple regions across the globe. Each region has many Availability Zones so that if one datacenter is taken down, there are two others that can continue to process requests. 

* Describe how AWS Availability zones are structured 
> Each AWS regions has multiple availability zones which are isolated from one another. Well-structured apps will make use of more than one AZ. Each AZ can communicate with another one in its region with low-latency. 

* How does the concept of High Availability apply to consumers/enterprise users of AWS?
> Redundant backups and sharing files across multiple servers makes services 'highly available' 

## IAM 
* Identity and Access Management 
* An IAM user has a username, password and permissions to access AWS services
* Principle of Least Privledge: Without being given explicit permissions, an IAM user will not be able to access any services 
* IAM policies can be attached to users or groups 
* IAM permission policies: 