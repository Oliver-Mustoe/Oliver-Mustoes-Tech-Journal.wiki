# Summary
In this lab we used Wireshark to observe traffic in a simple LAN.

# Commands
- icmp - when entered into the display filter text box, Wireshark will only show ping packets

# Lab Questions
## How did you find the Ethernet interface to use for Wireshark?
When entering "ipconfig /all" into Command Prompt, there is only 1 Ethernet interface that has a default gateway. Because of this I knew this was the correct Ethernet interface to inspect with Wireshark. It also had the most activity in Wireshark.
## Did you use any filters to find your ping packets?
To find my ping packets I used the icmp filter.
## Where did you find the MAC addresses within the network packets?
In Wireshark, I clicked on a packet then on "Ethernet II" which gave me the source and destination MAC addresses. You could also look at the first 24 bytes as well.