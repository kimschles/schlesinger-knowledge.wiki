## IP and DNS 

[IP Addresses](https://www.lifewire.com/what-is-an-ip-address-2625920)

[Khan Academy: IP and DNS](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-ip-addresses-and-dns)

  * Internet Protocol Address
  * A number to identify a piece of hardware on a network (the internet and others)
  * IP addresses were developed by Vint Cerf and Bob Kahn to make sure that networks could communicate with one another. 
  * Most common IPv4 format: `151.101.65.121`
    * Each number is represented in bits. 
    * IPv4 addresses contain 32 bits 
    * 8 bits for each part of the address
    * The first slot is for country/network
    * The second slot is for region/network
    * The third slot is for a subnetwork
    * The fourth slot is the addresses of the specific device
  * IPv6 format: `2400:cb00:2048:1::c629:d7a2` (hexidecimal)
    * 128 bits per addresses

  * DNS servers have a list of domain names and the IP address of those domains
  * IP versions: IPv4 and IPv6
  * Kinds of IP addresses:
    * Private
    * Public
    * Static
    * Dynamic

* DNS servers are divided by zones. 

* [Cloudflare: DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)
* [OSU DevOps Bootcamp: DNS](http://devopsbootcamp.osuosl.org/dns.html)

* Checks cache
* If chache doesn't have a domain name and IP address saved, the browser (?) checks the root server
* The root server will tell the computer to check the top-level domain node (`.org`, `.com`, `.io`)


