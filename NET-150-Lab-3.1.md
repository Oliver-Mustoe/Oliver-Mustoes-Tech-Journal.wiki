# Summary
In this lab we observed Address Resolution Protocol operations and drawed conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate.
# Commands
- arp - When entered into the filter bar in Wireshark, filters so you just see ARP packets.

# Lab Questions
## How to open an Admin Command Prompt
To open a admin control prompt: Right click on Command Prompt>"Open as Administrator">Then a window will open with command prompt as administrator.
## How to clear the ARP cache
To clear arp cache enter the command "netsh interface ip delete arpcache" as a administrator in Command Prompt.
## How can you filter a packet capture in Wireshark to view just ARP packets?
To filter a packet capture in Wireshark to view just ARP packets simply enter "arp" into the filter bar.
## Any other Wireshark info that is useful
Making sure that you are monitoring the right adapter I very important.
## Any issues you ran into and how they were resolved
Sometimes strange results would show up in the monitoring screen, to fix I simply ran the lab a few times to get concrete results.