# Summary
In this lab we configured two routers and multiple subnets using dynamic routing (RIP).
# Commands
- router rip - Enables RIP, places you in router config mode
- version 2 - Must be in router config mode, specifies router to only send RIP version 2 packets
- network - Must be in router config mode, associates that network with the RIP routing process, format used it "network <**ip-address**>"
- ping - A tool that tests connectivity on an IP network, it also measures the latency between 2 computers. Essentially showing the connectivity/delay between 2 computers. To use type "ping" followed by a IP address or hostname (EX. www.google.com) into command prompt.
- ip route - The command used to create/configure a static route, can have the prefix "show" (must not be in config mode a.k.a must not have have (config) next to the router name) to display the current state of the routing table.
# Lab Questions
## How do you view the routes in a router's routing table?
You use the command "show ip route"
# Sources
https://www.netwrix.com/cisco_commands_cheat_sheet.html
https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping#:~:text=ping%20is%20the%20primary%20TCP,IP%20address%20of%20the%20computer.
https://www.computernetworkingnotes.com/ccna-study-guide/ip-route-command-explained-with-examples.html