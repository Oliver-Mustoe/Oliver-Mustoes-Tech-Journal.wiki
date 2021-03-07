# Summary
In this lab we practiced making a simple subnet design.
# Commands
NONE
# Lab Questions
## If you must support X equal-sized subnets, how many bits do you need in your subnet ID?
To determine the bits in the subnet ID you would need to support X equal-sized subnets you would need to perform the equation 2^n (n being the number of bits you are taking away) until it is equal to or more than the required number of subnets. Meaning that whatever number "n" is is the number of bits you need in the subnet ID.

NOTE: If 2^n cannot not equal the required number of subnets and must be more, n should still the lowest number possible to get the required number of subnets.