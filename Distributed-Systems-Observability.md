_Distributed Systems Observability_ by Cindy Sridharan 

Context: Cloud Native Technologies, serverless paradigms, and all the new hotness make it hard to see system failures because so many things are abstractions on top of abstractions on top of abstractions. 

## Chapter 1: The Need for Observability 


_Observability_ is a property of a system that assumes the following things: 
* No system is 100% healthy 
* Distributed systems are unpredictable in how they fail 
* We cannot predict all the ways that systems will fail 
* Failure must be embraced
* Easier debugging is required for maintanence and growth of systems 

* Observability != monitoring 

_Observable Systems_ should be designed with the following practices in place: 
* Tested
* Failure modes should surface during testing 
* Deployed incrementally and rollback is metrics show weirdness 
* Post-release, systems should report data and its health and behavior 

## Chapter 2: Monitoring and Observability 

![figure 2-1](http://snappyimages.nextwavesrl.netdna-cdn.com/img/16cedaa9fd61e3f0f472732434abe827.png)

Observability is testing and monitoring combined 


## Chapter 3: Coding and Testing for Observability 
Paradigm shifts: 
* Companies used to have QA departments that would test software pre-production
* Now, most modern dev teams write their own tests, and test software in an envioronment that _is as close to production as possible_, but not production
* The next step: test in production, and write code and testing for failure instead of for success 

Coding for Failure 
* 