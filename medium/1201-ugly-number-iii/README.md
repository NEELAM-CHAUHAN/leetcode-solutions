# Ugly Number III

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

An **ugly number** is a positive integer that is divisible by `a`, `b`, or `c`.

Given four integers `n`, `a`, `b`, and `c`, return the `nth` **ugly number**.

 

Original
C++
**Example 1:**

```
Input: n = 3, a = 2, b = 3, c = 5
Output: 4
Explanation: The ugly numbers are 2, 3, 4, 5, 6, 8, 9, 10... The 3rd is 4.

```

**Example 2:**

```
Input: n = 4, a = 2, b = 3, c = 4
Output: 6
Explanation: The ugly numbers are 2, 3, 4, 6, 8, 9, 10, 12... The 4th is 6.

```

**Example 3:**

```
Input: n = 5, a = 2, b = 11, c = 13
Output: 10
Explanation: The ugly numbers are 2, 4, 6, 8, 10, 11, 12, 13... The 5th is 10.

```

 

**Constraints:**

- 1 <= n, a, b, c <= 109
- 1 <= a * b * c <= 1018
- It is guaranteed that the result will be in range [1, 2 * 109].

## Solution

**Language:** C++  
**Runtime:** 0 ms (beats 100.00%)  
**Memory:** 7.9 MB (beats 6.74%)  
**Submitted:** 2026-12-01T18:09:50.052Z  

```cpp
class Solution {
public:
    int nthUglyNumber(int n, int a, int b, int c) {
        long long ab = lcm(1LL * a, b), ac = lcm(1LL * a, c), bc = lcm(1LL * b, c), abc = lcm(ab, c);
        auto count = [&](long long x) {  // ugly numbers up to x
            return x / a + x / b + x / c - x / ab - x / bc - x / ac + x / abc;
        };

        long long x = (__int128)n * abc / count(abc);  // every abc numbers hold count(abc) ugly ones, evenly enough
        x = max({x / a * a, x / b * b, x / c * c});  // the last ugly number up to x
        long long have = count(x);
        while (have < n) {  // too few: step to the next ugly number
            x = min({x - x % a + a, x - x % b + b, x - x % c + c});
            have++;
        }
        while (have > n) {  // too many: step back to the previous one
            x--;
            x = max({x / a * a, x / b * b, x / c * c});
            have--;
        }
        return x;
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/ugly-number-iii/)