# Summary
In this lab we gained a better understanding og how to configure and troubleshoot RIP version 2 using packet tracer.
# Commands
- router rip - Enables RIP, places you in router config mode
- version 2 - Must be in router config mode, specifies router to only send RIP version 2 packets
- network - Must be in router config mode, associates that network with the RIP routing process, format used it "network <ip-address>"
# Lab Questions
## How do you enable RIPv2 on a router?
Use the "router rip" command.
## What networks should a RIP-enabled router advertise?
The router should advertise networks that are directly connected to the router, see them by entering "show ip route" in the CLI.
## What command do you use to advertise a network?
You use the "network" command.
## How do you view the PDU details of a packet in Simulation Mode?
To view the PDU details: Find a/click on a RIPv2 packet> Click "Inbound PDU Details tab"
# Sources
https://www.netwrix.com/cisco_commands_cheat_sheet.html
