# Summary 
In this lab we demonstrated understanding of VLAN uses and limitations and simple configuration of routing between VLANs.
# Commands
- ping - A tool that tests connectivity on an IP network, it also measures the latency between 2 computers. Essentially showing the connectivity/delay between 2 computers. To use type "ping" followed by a IP address or hostname (EX. www.google.com) into command prompt.
# Lab Questions
## How do you create a VLAN on a switch?
You click on the switch you want to create the VLAN on**>**Click "Config"**>**Click "VLAN Database"**>**Then in the designated fields enter the VLAN's Number and Name**>**Click "Add"
## How do you configure an access port on a switch?
You click on the switch you want to configure**>**You click on the interface you want to configure**>**You will see a drop down menu with either "Access" or "Trunk" on it, click and change it to "Access" if it is "Trunk"**>** Click on the "VLAN" drop down menu and select the VLAN, and only that VLAN, that the device connected that interface will be on
## How do you configure a trunk port on a switch?
You click on the switch you want to configure**>**You click on the interface you want to configure**>**You will see a drop down menu with either "Access" or "Trunk" on it, click and change it to "Trunk" if it is "Access"**>**Click on the "VLAN" drop down menu and select the VLANs that the interface will send packets out of to other switches
# Sources
https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping#:~:text=ping%20is%20the%20primary%20TCP,IP%20address%20of%20the%20computer.