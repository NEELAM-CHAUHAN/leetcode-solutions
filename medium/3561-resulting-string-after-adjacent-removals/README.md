# Resulting String After Adjacent Removals

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

You are given a string `s` consisting of lowercase English letters.

You **must** repeatedly perform the following operation while the string `s` has **at least** two **consecutive **characters:

- Remove the leftmost pair of adjacent characters in the string that are consecutive in the alphabet, in either order (e.g., 'a' and 'b', or 'b' and 'a').
- Shift the remaining characters to the left to fill the gap.

Return the resulting string after no more operations can be performed.

**Note:** Consider the alphabet as circular, thus `'a'` and `'z'` are consecutive.

 

Original
C++
**Example 1:**

**Input:** s = "abc"

**Output:** "c"

**Explanation:**

- Remove "ab" from the string, leaving "c" as the remaining string.
- No further operations are possible. Thus, the resulting string after all possible removals is "c".

**Example 2:**

**Input:** s = "adcb"

**Output:** ""

**Explanation:**

- Remove "dc" from the string, leaving "ab" as the remaining string.
- Remove "ab" from the string, leaving "" as the remaining string.
- No further operations are possible. Thus, the resulting string after all possible removals is "".

**Example 3:**

**Input:** s = "zadb"

**Output:** "db"

**Explanation:**

- Remove "za" from the string, leaving "db" as the remaining string.
- No further operations are possible. Thus, the resulting string after all possible removals is "db".

 

**Constraints:**

- 1 <= s.length <= 105
- s consists only of lowercase English letters.

## Solution

**Language:** C++  
**Runtime:** 27 ms (beats 100.00%)  
**Memory:** 42.9 MB (beats 100.00%)  
**Submitted:** 2026-12-05T17:23:08.209Z  

```cpp
constexpr int N=1e5;
char t[N];
class Solution {
public:
    static string resultingString(string& s) {
        int n=0;
        for (char c : s) {
            if (n>0 && (abs(t[n-1]-c)==1 || abs(t[n-1]-c)==25) )
                n--;  // cancel with last character in result string
            else 
                t[n++]=c;
        }
        return string(t, t+n);
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)