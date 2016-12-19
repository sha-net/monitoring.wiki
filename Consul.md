### Service discovery

What are we planing to do now?  
1. We will install two Consul servers (Bootstrap + web and Server for HA)  
2. We will install client on one of our servers and define a service  

The bootstrap server:    
* apt-get update
* apt-get install git unzip -y
* open [Consul download page](https://www.consul.io/downloads.html) and download the latest consul version  
* unzip the 