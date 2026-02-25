🪜 Ways to Reach the N'th Stair
📌 Problem Statement

There are n stairs, and a person standing at the bottom wants to reach the top.

The person can climb:

1 stair at a time

2 stairs at a time

Your task is to count the total number of distinct ways the person can reach the top.

⚠️ Order matters.
(1 + 2) and (2 + 1) are considered different ways.

🧠 Understanding the Pattern

Let’s analyze small values of n:

n	Ways	Explanation
1	1	(1)
2	2	(1+1), (2)
3	3	(1+1+1), (1+2), (2+1)
4	5	(1+1+1+1), (1+1+2), (1+2+1), (2+1+1), (2+2)

You may notice a pattern:

ways(n)=ways(n−1)+ways(n−2)

This is the Fibonacci sequence.

🚀 Approach

To reach the nth stair:

If the last step was 1 stair, then we came from (n-1)

If the last step was 2 stairs, then we came from (n-2)

So,

f(n) = f(n-1) + f(n-2)
💻 Solutions
🔹 1. Recursive Solution (Not Efficient)
class Solution {
    int countWays(int n) {
        if(n <= 2) return n;
        return countWays(n-1) + countWays(n-2);
    }
}

⏱ Time Complexity: O(2^n) .
