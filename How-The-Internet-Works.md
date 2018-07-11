From Kahn Academy's [How the Internet Works](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-wires-cables-and-wifi)

## How the Internet Works 

### The Basics 
* "The internet is a tangible, physical system that was made to move information. 
* We transfer binary over the internet 
* A bit is a 0 or 1 (on or off) 
* 8 bits is 1 byte 
* 1000 bytes is a kilobyte 
* 1000 kilobtye is a megabyte 

### Measuring the Transfer of Bits and Bytes 

* Bandwidth if the transmission capacity of a device 
* Bandwidth is measured by bitrate: the number of bits per second a system can transmit 
* Bitrate = 8 mbps (8 megabytes per second)
* Latency is the time it takes for a bit to travel from sender to receiver 

There are currently 3 ways we can transfer binary: 
1. Electricity 
* Ethernet cords 
* Cheap! 

2.  Light
* Fiber optic cable 
* Travels at the speed of light! 
* Almost no signal loss

3. Radio
* 1s and 0s are converted to radio waves
* Wireless! 

### [Packets, Routers and Reliability](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-packet-routers-and-reliability) 

* When you make a request to a server, it _does not_ respond with a direct, dedicated connection. 
* Instead, the response consists of multiple IP packets 
* Each packet has a header and payload 
    * The header says where the packet came from and where it's going using IP addresses
    * The payload is the data to be transferred 
* Each packet travels from the original computer to the recieving computer, but make take different routes
* Routers determine the route each packet takes: it takes the cheapest available route
* This makes the network fault tolerant and therefore reliable
* Packets arrive at the destination. TCP looks at all packets, and if they are all present, you're good to go. 
* If some packets are missing, TCP won't verify. It will request the missing packets. 