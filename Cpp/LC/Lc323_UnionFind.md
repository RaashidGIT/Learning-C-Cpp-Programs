# 323. Number of Connected Components in an Undirected Graph (C++)

**Difficulty:** Medium | **Topics:** Depth-First Search, Breadth-First Search, Union Find, Graph

**Link:** https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/ (Premium problem)

---

## Problem Description

You have a graph of `n` nodes labeled from `0` to `n - 1`. You are given an integer `n` and an array `edges` where `edges[i] = [a_i, b_i]` indicates an undirected edge between nodes `a_i` and `b_i`.

Return the **number of connected components** in the graph.

**Example 1**
```
Input: n = 5, edges = [[0,1],[1,2],[3,4]]
Output: 2
Explanation: {0,1,2} and {3,4} are the two components.
```

**Example 2**
```
Input: n = 5, edges = [[0,1],[1,2],[2,3],[3,4]]
Output: 1
```

**Constraints**
- `1 <= n <= 2000`
- `1 <= edges.length <= 5000`
- `edges[i].length == 2`
- `0 <= a_i <= b_i < n`
- `a_i != b_i`
- There are no repeated edges.

---

## Intuition and Key Insight

A connected component is a group of nodes that can all reach each other. Two standard ways to count them:

- **Traversal:** loop over all nodes, and each time you find an unvisited one, flood-fill its whole component with DFS or BFS and add 1.
- **Union Find:** start with `n` components (every node alone). Each edge that joins two nodes in **different** components merges them, so subtract 1. Edges inside the same component change nothing. What remains is the answer.

The Union Find version with union by size and path compression is optimal. `union` returns `1` on a real merge and `0` otherwise, so `n - (number of merges)` is the answer directly.

**Pattern to recognize:** "count groups, or merge items into groups" → Union Find, or flood fill when the graph is static.

---

## Approaches

### 1. DFS with an Adjacency List

```cpp
class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        vector<vector<int>> adj(n);
        for (const auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);              // undirected: add both directions
        }

        vector<bool> visited(n, false);
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                dfs(i, adj, visited);               // flood-fill the whole component
                count++;
            }
        }
        return count;
    }

private:
    void dfs(int node, vector<vector<int>>& adj, vector<bool>& visited) {
        visited[node] = true;
        for (int nei : adj[node]) {
            if (!visited[nei]) dfs(nei, adj, visited);
        }
    }
};
```

- **Time:** O(V + E)
- **Space:** O(V + E) for the adjacency list, plus O(V) recursion depth
- **Verdict:** Simple and correct. Recursion depth is at most 2000, which is safe in C++.

### 2. BFS with an Adjacency List

```cpp
class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        vector<vector<int>> adj(n);
        for (const auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }

        vector<bool> visited(n, false);
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (visited[i]) continue;
            count++;
            visited[i] = true;
            queue<int> q;
            q.push(i);
            while (!q.empty()) {
                int node = q.front();
                q.pop();
                for (int nei : adj[node]) {
                    if (!visited[nei]) {
                        visited[nei] = true;        // mark on enqueue
                        q.push(nei);
                    }
                }
            }
        }
        return count;
    }
};
```

- **Time:** O(V + E)
- **Space:** O(V + E)
- **Verdict:** Same cost as DFS with no recursion.

### 3. Union Find with Union by Size and Path Compression (Optimal)

C++ translation of the Python solution from your notes, with the signature and the `raml` typo corrected.

```cpp
class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        par.resize(n);
        iota(par.begin(), par.end(), 0);            // each node starts as its own parent
        rnk.assign(n, 1);                           // size of each tree (used as the rank)

        int res = n;
        for (const auto& e : edges) {
            res -= unite(e[0], e[1]);
        }
        return res;
    }

private:
    vector<int> par, rnk;

    int find(int n1) {
        int res = n1;
        while (res != par[res]) {
            par[res] = par[par[res]];               // path compression (halving)
            res = par[res];
        }
        return res;
    }

    int unite(int n1, int n2) {
        int p1 = find(n1), p2 = find(n2);
        if (p1 == p2) return 0;                     // already connected, no merge

        if (rnk[p2] > rnk[p1]) {
            par[p1] = p2;                           // attach the smaller tree under the larger
            rnk[p2] += rnk[p1];
        } else {
            par[p2] = p1;
            rnk[p1] += rnk[p2];
        }
        return 1;                                   // two components became one
    }
};
```

- **Time:** O(V + E x alpha(V)), where alpha is the inverse Ackermann function (effectively constant)
- **Space:** O(V)
- **Verdict:** Optimal, and the best choice if edges arrive over time. No adjacency list is needed.

### 4. Union Find, Counting Roots at the End

```cpp
class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        par.resize(n);
        iota(par.begin(), par.end(), 0);

        for (const auto& e : edges) {
            par[find(e[0])] = find(e[1]);
        }

        unordered_set<int> roots;
        for (int i = 0; i < n; i++) roots.insert(find(i));
        return roots.size();                        // number of distinct roots
    }

private:
    vector<int> par;

    int find(int x) {
        while (x != par[x]) {
            par[x] = par[par[x]];
            x = par[x];
        }
        return x;
    }
};
```

- **Time:** O(V + E log V) without union by size, close to linear in practice
- **Space:** O(V)
- **Verdict:** Shorter, and counting distinct roots avoids tracking merges. Skipping union by size loses the near-constant guarantee but is fine here.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| DFS | O(V + E) | O(V + E) | Depth at most 2000, safe |
| BFS | O(V + E) | O(V + E) | No recursion |
| **Union Find, size + compression** | **O(V + E alpha(V))** | **O(V)** | **Optimal, works for streams** |
| Union Find, count roots | O(V + E log V) | O(V) | Shortest code |

---

## Walkthrough (Union Find)

`n = 5`, `edges = {{0,1},{1,2},{3,4}}`. Start with `res = 5`, `par = {0,1,2,3,4}`, `rnk = {1,1,1,1,1}`.

| Edge | find(a), find(b) | Merge? | Action | res | par |
|---|---|---|---|---|---|
| {0,1} | 0, 1 | Yes | ranks tie, so `par[1] = 0`, `rnk[0] = 2` | 4 | {0,0,2,3,4} |
| {1,2} | 0, 2 | Yes | `rnk[2] = 1 < rnk[0] = 2`, so `par[2] = 0`, `rnk[0] = 3` | 3 | {0,0,0,3,4} |
| {3,4} | 3, 4 | Yes | ranks tie, so `par[4] = 3`, `rnk[3] = 2` | 2 | {0,0,0,3,3} |

Result: `2`.

Cycle case, adding the edge `{0,2}` afterward: `find(0) = find(2) = 0`, so `unite` returns `0` and `res` stays unchanged.

---

## Why It Works

Every node begins as its own component, so there are `n` of them. An edge between two nodes in different components merges them and lowers the count by exactly 1. An edge between nodes already in the same component (a cycle) adds no new connectivity, so the count stays the same. After all edges, the count is the number of components.

**Path compression** (`par[res] = par[par[res]]`) flattens trees during `find`, and **union by size** keeps trees shallow by attaching the smaller tree under the larger. Together they make each operation near O(1) amortized.

**Why `find` compares with `par[res]`:** a node is a root exactly when it is its own parent.

---

## C++ Specific Notes

- **`union` is a reserved keyword** in C++, so the function cannot be named `union`. It is called `unite` here.
- **Member variables for `par` and `rnk`:** `find` and `unite` need to share them. Declaring them as private members is the usual LeetCode style. Resize or assign them inside `countComponents`, since LeetCode may reuse one `Solution` object across test cases.
- **`iota`** (from `<numeric>`) fills `par` with `0, 1, 2, ...`.
- **`rnk.assign(n, 1)`** resets the vector to `n` ones, which is safe across repeated calls.
- **`roots.size()`** returns `size_t`, implicitly converted to `int` on return. Fine here.
- **Adjacency list:** `vector<vector<int>> adj(n)` creates `n` empty vectors. Add each edge in both directions for an undirected graph.
- **`vector<bool>`** is bit-packed and fine for visited flags.
- **Recursion depth:** at most 2000 frames for the DFS version, which is safe in C++.
- **Pass by reference:** `edges` is `vector<vector<int>>&`, so nothing is copied, and `const auto& e` avoids copying each edge.
- **Unused parameter warnings:** none, since both `n` and `edges` are used.

---

## Edge Cases and Pitfalls

- **No edges:** every node is isolated, so the answer is `n`. The loop doesn't change `res`.
- **Single node** (`n = 1`): answer `1`.
- **Fully connected graph:** answer `1`.
- **Isolated nodes mixed with connected ones:** each isolated node counts as its own component. Starting `res = n` handles this, while a traversal that only starts from edge endpoints would miss them.
- **Cycles:** the edge inside an existing component returns `0` from `unite`, so it does not reduce the count.
- **Duplicate edges:** the constraints forbid them, but Union Find handles them anyway (the second returns `0`).
- **Naming the function `union`:** a compile error, because `union` is a C++ keyword.
- **Forgetting both directions** in the adjacency list for the traversal versions: the graph is undirected, so each edge must be added both ways.
- **Stale state across test cases:** if `par` and `rnk` are members and are not reset at the start of `countComponents`, a reused `Solution` object carries over old data.

---

## Interview Follow-Ups

- **"Is this graph a valid tree?"** Valid Tree (LC 261): it needs exactly `n - 1` edges and a single component, or no edge may return `0` from `unite`.
- **"Find the edge that creates a cycle?"** Redundant Connection (LC 684): the first edge whose `unite` returns `0`.
- **"What if edges arrive one at a time and you must report the count after each?"** Union Find, because each update is near O(1). Traversal would need a full recount each time.
- **"What if nodes are strings, such as names or emails?"** Map them to ids with an `unordered_map`, or use a map-based parent structure (Accounts Merge, LC 721).
- **"Return the size of the largest component?"** Track sizes in `rnk`, and take the max over roots.
- **"What if the graph is directed?"** Components become weak or strong connectivity, and strongly connected components need Tarjan's or Kosaraju's algorithm.
- **"Why is the answer `n - (edges that merge)`?"** Each merging edge reduces the count by exactly one, and a spanning forest has `n - components` edges.
- **"Can you do better than O(V + E)?"** No, every edge may matter, so you must read the input.

---

## Related Problems

- **261. Graph Valid Tree:** one component and no cycle
- **684. Redundant Connection:** the edge that closes a cycle
- **547. Number of Provinces:** the same problem on an adjacency matrix
- **200. Number of Islands:** components on a grid
- **721. Accounts Merge:** Union Find over strings
- **990. Satisfiability of Equality Equations:** Union Find with constraints
- **1319. Number of Operations to Make Network Connected:** `components - 1` cables needed
- **305. Number of Islands II:** dynamic land with Union Find
- **128. Longest Consecutive Sequence:** Union Find or hash set grouping

---
