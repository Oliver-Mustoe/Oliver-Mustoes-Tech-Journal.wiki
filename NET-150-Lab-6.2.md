# Summary
In this lab we implemented the subnet design that was detailed in Lab 6-1.
# Commands
- ping - A tool that tests connectivity on an IP network, it also measures the latency between 2 computers. Essentially showing the connectivity/delay between 2 computers. To use type "ping" followed by a IP address or hostname (EX. www.google.com) into command prompt.
# Troubleshooting
Ping wasn't working outside of the PC's subnet, first found that the routers ports weren't on so I turned them on. Then I found that the interfaces weren't connected to the right subnets. Finally the PC's didn't have default gate ways setup, after setting up these pings worked from subnet to other subnets.
# Sources
https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping#:~:text=ping%20is%20the%20primary%20TCP,IP%20address%20of%20the%20computer.