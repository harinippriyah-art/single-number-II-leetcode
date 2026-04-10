Single Number II - Java Solution
An efficient implementation of the Single Number II problem using Bitwise Manipulation in Java.
Problem Description
Given an integer array nums where every element appears three times except for one, which appears exactly once, find that single element. The solution must have linear runtime complexity and use only constant extra space.
Solution Approach
This solution uses two variables, ones and twos, to track the state of each bit:
ones: Stores bits that have appeared exactly once.
twos: Stores bits that have appeared exactly twice.
When a bit appears for the third time, the bitwise logic & ~twos and & ~ones effectively clears it from both variables, resetting the count to zero.
After one full pass, the ones variable holds the unique number.
Complexity
Time Complexity: O(n)
Space Complexity: O(1)
