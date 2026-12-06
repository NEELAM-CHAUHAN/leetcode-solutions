# Valid Arrangement of Pairs

![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red)

## Problem

You are given a **0-indexed** 2D integer array `pairs` where `pairs[i] = [starti, endi]`. An arrangement of `pairs` is **valid** if for every index `i` where `1 <= i < pairs.length`, we have `endi-1 == starti`.

Return ***any** valid arrangement of *`pairs`.

**Note:** The inputs will be generated such that there exists a valid arrangement of `pairs`.

 

Original
C++
**Example 1:**

```
Input: pairs = [[5,1],[4,5],[11,9],[9,4]]
Output: [[11,9],[9,4],[4,5],[5,1]]
Explanation:
This is a valid arrangement since endi-1 always equals starti.
end0 = 9 == 9 = start1 
end1 = 4 == 4 = start2
end2 = 5 == 5 = start3

```

**Example 2:**

```
Input: pairs = [[1,3],[3,2],[2,1]]
Output: [[1,3],[3,2],[2,1]]
Explanation:
This is a valid arrangement since endi-1 always equals starti.
end0 = 3 == 3 = start1
end1 = 2 == 2 = start2
The arrangements [[2,1],[1,3],[3,2]] and [[3,2],[2,1],[1,3]] are also valid.

```

**Example 3:**

```
Input: pairs = [[1,2],[1,3],[2,1]]
Output: [[1,2],[2,1],[1,3]]
Explanation:
This is a valid arrangement since endi-1 always equals starti.
end0 = 2 == 2 = start1
end1 = 1 == 1 = start2

```

 

**Constraints:**

- 1 <= pairs.length <= 105
- pairs[i].length == 2
- 0 <= starti, endi <= 109
- starti != endi
- No two pairs are exactly the same.
- There exists a valid arrangement of pairs.

## Solution

**Language:** C++  
**Runtime:** 155 ms (beats 99.74%)  
**Memory:** 231.9 MB (beats 99.74%)  
**Submitted:** 2026-12-06T18:02:12.130Z  

```cpp
struct edge { int v, nxt; };

constexpr int N=1e5+1;
edge E[N];
int eidx=1; // 0 is the null sentinel
int vid=0;
unordered_map<int, int> mp;// vertex ->  its vid
int id2v[N];// vid -> vertex
int adj[N]; // heads of array-based linked lists
int deg[N]; // net outdegree

inline void addEdge(int u, int v) {
    int& head=adj[u];
    E[eidx]={v, head};
    head=eidx++;
    deg[u]++;
    deg[v]--;
}

int stk[N];
int rpath[N], pz;

// Hierholzer's algorithm
class Solution {
public:
    inline int getId(int u) {
        if (auto it=mp.find(u); it!=mp.end()) return it->second;
        int x=vid++;
        mp[u]=x;
        id2v[x]=u;
        adj[x]=0;
        deg[x]=0;
        return x;
    }

    inline void build_graph(vector<vector<int>>& pairs) {
        for (auto& edge : pairs) {
            addEdge(getId(edge[0]), getId(edge[1]));
        }
    }

    inline void euler(int i) {
        int top=0;
        stk[top]=i;
        while (top!=-1) {
            i=stk[top];
            int& head=adj[i];
            if (head==0) {
                rpath[pz++]=id2v[i];
                top--;
            } 
            else {
                int j=E[head].v;
                head=E[head].nxt;
                stk[++top]=j;
            }
        }
    }

    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {
        const int e=pairs.size();
        pz=vid=0;
        eidx=1;
        mp.clear();
        mp.reserve(e+1);

        build_graph(pairs);

        int i0=0;
        for (int v=0; v<vid; v++) {
            if (deg[v]==1) {
                i0=v;
                break;
            }
        }

        euler(i0);

        vector<vector<int>> ans;
        ans.reserve(e);
        for (int i=pz-2; i>= 0; i--) 
            ans.push_back({rpath[i+1], rpath[i]});
    
        return ans;
    }
};

auto init = []() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    return 'c';
}();
```

---

[View on LeetCode](https://leetcode.com/problems/valid-arrangement-of-pairs/)