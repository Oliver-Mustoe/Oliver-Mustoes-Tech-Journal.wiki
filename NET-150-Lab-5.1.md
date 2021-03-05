# Summary
In this lab we practiced IP/Subnet mask exercises.
# Commands
NONE
# Lab Questions
## How do you convert a single octet within an IP address from decimal to binary?
To convert a single octet within an IP address to binary subtract 2^7-2^0 from your binary number. If the outcome is positive 1 goes in that place, if it is negative a 0 goes in that place.

For example to convert 164 to binary:

164-2^7 (128)=36

36-2^6 (64)=Not positive, skip

36-2^5=4

4-2^4=Not positive, skip

4-2^3=Not positive, skip

4-2^2=0

0-2^1=Not positive, skip

0-2^0=Not positive, skip

Meaning in binary it is = 10100100

## How do you find the network and host ID within an IP address?
### To find the network ID:
AND the binary form of the subnet mask and the binary form of the IP address.
### To find the host ID:
Whatever bits are left from the network ID are the host ID.
## How do you create a subnet ID within an IP address?
To create a subnet ID, take the required bits you would need away from the host ID and add them to the network ID. These added bits will be the subnet ID.
