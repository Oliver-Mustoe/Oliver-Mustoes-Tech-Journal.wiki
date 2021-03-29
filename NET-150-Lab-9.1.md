# Summary
In this lab we observed and reflected on the implications of internetworking when connecting multiple routers in packet tracer.
# Commands
- ip route - The command used to create/configure a static route, can have the prefix "show" (must not be in config mode a.k.a must not have have (config) next to the router name) to display the current state of the routing table.
# Lab Questions
## How do you enter "config mode" from the command-line interface of a router?
1. Enter "enable"
2. Enter "config terminal"
## How do you enter a static route through the command-line interface (i.e., what command do you use, and what information does the command include?)
You would use the "ip route" command in the following format:

ip route <**Destination network**> <**Subnet mask**> <**Interface that packet will exit (endpoint)**>

**NOTE**: "Interface that packet will exit" does not mean the interface that it will exit on its own router, its the interface that it will enter on the hop a.k.a the next router interface.
# Sources
https://www.computernetworkingnotes.com/ccna-study-guide/ip-route-command-explained-with-examples.html
https://www.cisco.com/E-Learning/bulk/public/tac/cim/cib/using_cisco_ios_software/cmdrefs/show_ip_route.htm
