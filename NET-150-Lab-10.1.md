# Summary
In this lab we gained a better understanding of how to configure and troubleshoot RIP version 2 using packet tracer.
# Commands
- router rip - Enables RIP, places you in router config mode
- version 2 - Must be in router config mode, specifies router to only send RIP version 2 packets
- network - Must be in router config mode, associates that network with the RIP routing process, format used it "network <**ip-address**>"
- ping - A tool that tests connectivity on an IP network, it also measures the latency between 2 computers. Essentially showing the connectivity/delay between 2 computers. To use type "ping" followed by a IP address or hostname (EX. www.google.com) into command prompt.
# Lab Questions
## How do you enable RIPv2 on a router?
Use the "router rip" command.
## What networks should a RIP-enabled router advertise?
The router should advertise networks that are directly connected to the router, see them by entering "show ip route" in the CLI and the directly connected networks will have a "C" next to them.
## What command do you use to advertise a network?
You use the "network" command.
## How do you view the PDU details of a packet in Simulation Mode?
To view the PDU details: Find a/click on a packet> Click "Inbound PDU Details" or "Outbound PDU Details" depending on the information you need.
# Sources
https://www.netwrix.com/cisco_commands_cheat_sheet.html
https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping#:~:text=ping%20is%20the%20primary%20TCP,IP%20address%20of%20the%20computer.