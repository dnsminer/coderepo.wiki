# Network monitoring and incident response via DNS 


It's just one mechanism in the layers of your defense in depth strategy but it can be quite effective at detecting and/or disrupting unwanted internet communications. 

The software in the coderepo is intended to help a small security team build out a DNS miner solution that fits their needs. The very nature of DNS is it's a distributed design and it's relatively platform agnostic. Rather than a big ./makeDNSminer.sh type script that does everything, the software tools are designed to build whatever components are needed on the servers that will be running the services.

To get a better understanding of the overall design and intention check out the presentation from Derbycon 2015 or read the white paper on our website. 

## Installation highlights

The step by step build guide is on it's way as well as some videos but for the moment this is the high level order of operations. Each of these steps could require anywhere from 15 minutes to 4 hours depending on skills and what challenges are encountered but the target is to  refine the installation over time to get a working system up in less than an 8 hour workday.

Review the steps below, if any look unfamiliar some online tutorial review may be required but the step by step guide will also include a fair bit of detail on each step.

1. Build out at least three servers but up to 6 are recommended if you require a high degree of fault tolerance. For the most part these can be small cloud based Linux servers, between 512 and 1gb ram. Public VPS rates are typically $4.00 - $10.00 per month for such things.  You'll need one machine that has at least 2 gigs of ram and 40+GB of disk, this machine does not have to be external to your organization.

2. Assuming the master DNS and log storage/mining applications will be resident on the same machine  install Python, Bind 9.9 or newer, Nginx, Openssl, newest Java runtime available, Logstash, ElasticSearch, Redis and Kibana. The last 4 should be available from Elastic directly,  /[Elastic Co](https://www.elastic.co/), if the VPS repo does not have them.

3. Install Bind9.9+ on the 3-5 DNS servers you have running on the internet as well as Python if it's not already there.

4. Install Logstash full client on the DNS servers providing recursion

5. Install Logstash forwarder, openSSL and BRO(latest stable) on the DNS servers providing forwarding 

6. Create a directory on each server, E.G., /opt/dnsminer and clone the repo.

7. Run the configuration programs which should guide most of the settings that need to be customized. 

8. Build an internal monitoring server call a Canary, it can be either ASP or PHP, sample code is in the contrib directory

9. Change the authoritative DNS servers within the organziation's local area network to use the recursion servers that were created.

10. Test recursion services, logging and redirection on black listed connections all works using the provit testing tools also stored under contrib  

