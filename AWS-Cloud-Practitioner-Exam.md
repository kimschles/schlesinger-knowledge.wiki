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


* Identify the two main security layers of a VPC
> Security groups and NAT gateways 

Identify the name of a file that is uploaded to S3 
> Object?

Describe the purpose of AWS Cloudfront
> A content delivery network, or CDN; good DDoS attack protection 

## S3 (Simple Storage Service)
Describe the purpose of S3
* S3 is a way to store _lots_ of data and access it from almost an internet-connected device. 

S3 Primitives
1. A bucket: a root-level folder in S3
1. A folder: a subsection of a bucket
1. An object: files that are stored in buckets 

Storage Classes 
* Standard
    * General, all purpose storage
    * Durability: 99.999999999% (eleven nines)
    * Availability: 99.99%
    * Default
    * Most expensive option because there is redundant storage 
    * Use this class when you need to access files everyday
* RRS (reduced redundnacy storage)
    * For non-critical objects
    * Durability: 99.99%
    * Availability: 99.99%
    * Less expensive than stndard
    * When you have the original object somewhere other than S3 
* Infrequent access (S3-IA)
    * For objects you don't access very often
    * Durability: 99.999999999% (eleven nines)
    * Availability: 99.90%
    * 3rd most expensive
    * For files that you can wait some seconds or minutes for 
    * For files you access once a month or year 
* Glacier 
    * For long-term, archival storage
    * Can take several hours to retrive an object
    * Lowest cost 
    * For files you may never access again 

S3 Durability 
* The percentage of time over one year that a file stored in S3 _will not be lost_ 

S3 Availability 
* The percent of time over one year that a file stored in S3 _will be accessible_ 

## Networking Services
* VPC 
    * A private part of AWS that you control. You can decide which resources reside in your VPC and you can decide who can access these resources
* Subnet
    * A sub network
    * Includes all the computers in a specific location 
* ACL 
    * A firewall on the subnet layer 
* Security Groups
    * A firewall on the server level 


## EC2 Instances
* EC2 provides scaling computing capacity 
* EC2 Components
    * An OS
    * CPU
    * Hard Drive
    * Network card for internet access
    * Firewall 
    * RAM 
* AMI Options
    * Community AMIs
        * Free
        * You select the OS
    * AWS Marketplace AMIs    
        * Pay to use 
        * Comes with pre-loaded, licensed software
    * My AMIs
        * AMIs you create yourself    
* EC2 Buying Options
    * On Demand 
        * Most expensive
        * Most flexible
        * You are charged when the instance is running and your are billed per second 
        * You can provision and terminate at any time
        * For anything above your baseline
    * Reserved 
        * You buy 1 or 3 years to use an instance
        * The price is lower than on depand.
        * You can pay the entire cost upfront, part of it up front, or nothing upfront
        * You are responsible for the cost whether or not you use the instance to its capacity
        * For your baseline
    * Spot
        * You bid on an instance type, and you use than instance only when the spot price is at or below your bid price
        * For processing that can happen at any time and is not time sensitive
* EC2 Benefits 


Trust Advisor
* A service you can use to get advice on how to set up your infrastructure and 

CloudWatch
* A way to collect metrics and logs






## Questions I Missed
Which two AWS services can be used to store files? 
* S3
* EBS (Elastic Block Store)

Which services use Edge Locations?
* Cloudfront
* There are more Edge Locations that datacenters so that images and files can be cached and quickly accessed upon request

Explain the best practices in using reserved instances 



* Describe what you can you configure in the EC2 AMI Marketplace
> 


