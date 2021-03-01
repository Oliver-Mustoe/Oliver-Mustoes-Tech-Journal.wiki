# Summary
In this lab we practiced filling out subnet charts.
# Commands
NONE
# Lab Questions
## What steps would you take to subnet a network?
First I would determine how many subnets I need/how many subnets per host. Then for each subnet I would determine the network address, broadcast address, and the IP range.
## Given a subnet network address, how would you determine...
### The broadcast address?
I would calculate what the binary number would be if each of the host ID bits was 1.
### The range of usable IP addresses?
First I would have to determine the network address and the broadcast address, then the first IP usable would be 1 above the network address and the last usable would be 1 before the broadcast address.
# Helpful resources
http://www4.northampton.edu/kmanna/Cisco_Student_Web/SG/How-to-Subnet%2010.pdf

https://www.ciscopress.com/articles/article.asp?p=2169292

https://www.deeserve.co.uk/blog/network-subnets-and-usable-ips-cidr-reference-guide/