# Summary
In this lab we used packet tracer to configure two routers and multiple subnets using static routes.
# Commands
- ip route - The command used to configure the static route, can have the prefix "show" (must not be in config mode a.k.a must not have have (config) next to the router name) to display the current state of the routing table.
# Lab Questions
## When a router receives a packet, what steps does it go through to decide where to send the packet to next?
The steps a router goes through goes through to decide where to send the packet to next:
1. The router receives the packet
2. The router compares the packets network ID to its routing table
3. **If the router finds a match:** it will send the packet to its destination, which could either be its destined machine or the next hop on the way to its destined machine.
4. **If the router does not find a match:** it will dump the packet.
# Troubleshooting
Routers weren't working, simple case of enabling the interfaces for the fast Ethernet and serial.
# Sources
https://www.computernetworkingnotes.com/ccna-study-guide/ip-route-command-explained-with-examples.html