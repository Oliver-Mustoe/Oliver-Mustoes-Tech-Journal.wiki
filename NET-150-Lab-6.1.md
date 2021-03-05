# Summary
In this lab we practiced making a simple subnet design.
# Commands
NONE
# Lab Questions
## If you must support X equal-sized subnets, how many bits do you need in your subnet ID?
To determine the bits in the subnet ID you would need to support X equal-sized subnets you need to take away the as many bits from the host ID so 2^n (n being the number of bits you are taking away) is equal to or more than the required number of subnets.
