# 207. Course Schedule (C++)

**Difficulty:** Medium | **Topics:** Depth-First Search, Breadth-First Search, Graph, Topological Sort

**Link:** https://leetcode.com/problems/course-schedule/

---

## Problem Description

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a_i, b_i]` indicates that you **must** take course `b_i` first if you want to take course `a_i`.

For example, the pair `[0, 1]` means: to take course 0 you have to first take course 1.

Return `true` if you can finish all courses. Otherwise, return `false`.

**Example 1**
```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: To take course 1 you should have finished course 0. So it is possible.
```

**Example 2**
```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: To take course 1 you should have finished course 0, and to take course 0 you should
also have finished course 1. So it is impossible.
```

**Constraints**
- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= a_i, b_i < numCourses`
- All the pairs `prerequisites[i]` are **unique**.

---

## Intuition and Key Insight

Model courses as a **directed graph**: an edge `b -> a` means "b must come before a". You can finish all courses **if and only if the graph has no cycle** (it is a DAG). A cycle means a set of courses each waiting on another in the loop, so none can ever start.

So the problem is **cycle detection in a directed graph**. Two standard ways:

- **DFS with a "currently on the path" marker:** if DFS reaches a node already on the current path, there is a cycle. Nodes fully explored without finding a cycle are safe and need not be revisited.
- **Kahn's algorithm (BFS topological sort):** repeatedly remove nodes with no remaining prerequisites. If every node gets removed, there was no cycle.

In the DFS version, `visitSet` holds the courses on the **current DFS path**, and clearing `preMap[crs]` after a successful check is a memoization trick that marks the course as "known to be completable".

**Pattern to recognize:** "can tasks with dependencies all be completed / is there a valid ordering" → cycle detection or topological sort.

---

## Approaches

### 1. DFS with Path Set (Optimal)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        // map each course to its prerequisite list
        preMap.assign(numCourses, {});
        for (const auto& p : prerequisites) {
            preMap[p[0]].push_back(p[1]);
        }

        visitSet.clear();
        for (int crs = 0; crs < numCourses; crs++) {
            if (!dfs(crs)) return false;
        }
        return true;
    }

private:
    vector<vector<int>> preMap;
    unordered_set<int> visitSet;                // all courses along the current DFS path

    bool dfs(int crs) {
        if (visitSet.count(crs)) return false;  // back on the current path: cycle
        if (preMap[crs].empty()) return true;   // no prerequisites left: completable

        visitSet.insert(crs);
        for (int pre : preMap[crs]) {
            if (!dfs(pre)) return false;
        }
        visitSet.erase(crs);                    // leaving the path
        preMap[crs].clear();                    // memoize: this course is known to be safe
        return true;
    }
};
```

- **Time:** O(V + E), since each node is fully explored at most once (after that its prerequisite list is emptied, so later visits return immediately)
- **Space:** O(V + E) for the map, plus O(V) for the path and recursion depth
- **Verdict:** Optimal and the classic interview answer. Recursion depth is at most 2000, which is safe in C++.

### 2. DFS with Three States (Color Marking)

```cpp
class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        for (const auto& p : prerequisites) {
            adj[p[0]].push_back(p[1]);
        }

        // 0 = unvisited, 1 = on the current path, 2 = fully processed and safe
        vector<int> state(numCourses, 0);
        for (int i = 0; i < numCourses; i++) {
            if (hasCycle(i, adj, state)) return false;
        }
        return true;
    }

private:
    bool hasCycle(int node, vector<vector<int>>& adj, vector<int>& state) {
        if (state[node] == 1) return true;
        if (state[node] == 2) return false;
        state[node] = 1;
        for (int nei : adj[node]) {
            if (hasCycle(nei, adj, state)) return true;
        }
        state[node] = 2;
        return false;
    }
};
```

- **Time:** O(V + E)
- **Space:** O(V + E)
- **Verdict:** The textbook white/gray/black DFS. Same idea, with the memo kept in a state array instead of by emptying lists. It does not mutate the graph structure.

### 3. Kahn's Algorithm (BFS Topological Sort)

```cpp
class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        vector<int> indegree(numCourses, 0);
        for (const auto& p : prerequisites) {
            adj[p[1]].push_back(p[0]);          // edge pre -> crs
            indegree[p[0]]++;
        }

        queue<int> q;
        for (int i = 0; i < numCourses; i++) {
            if (indegree[i] == 0) q.push(i);
        }

        int taken = 0;
        while (!q.empty()) {
            int node = q.front();
            q.pop();
            taken++;
            for (int nxt : adj[node]) {
                if (--indegree[nxt] == 0) {     // all prerequisites done
                    q.push(nxt);
                }
            }
        }
        return taken == numCourses;
    }
};
```

- **Time:** O(V + E)
- **Space:** O(V + E)
- **Verdict:** No recursion, so no depth concern. It also produces a valid course order as a by-product (the order nodes are dequeued), which is exactly Course Schedule II (LC 210). If a cycle exists, the nodes on it never reach in-degree 0, so `taken < numCourses`.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| **DFS + path set** | **O(V + E)** | **O(V + E)** | **Optimal, classic** |
| DFS, three colors | O(V + E) | O(V + E) | Textbook form |
| Kahn's BFS | O(V + E) | O(V + E) | No recursion, gives an ordering |

*V = numCourses, E = prerequisites.size().*

---

## Walkthrough (DFS + Path Set)

`numCourses = 4`, `prerequisites = {{1,0},{2,1},{3,2}}`, so `preMap = {0: {}, 1: {0}, 2: {1}, 3: {2}}`.

| Call | visitSet | Action | Result |
|---|---|---|---|
| dfs(0) | {} | `preMap[0]` is empty | true |
| dfs(1) | {} | add 1, call dfs(0) which returns true, remove 1, clear `preMap[1]` | true |
| dfs(2) | {} | add 2, call dfs(1) which returns true immediately (list now empty), clear `preMap[2]` | true |
| dfs(3) | {} | add 3, call dfs(2) which returns true immediately, clear `preMap[3]` | true |

Returns `true`.

Cycle case, `{{1,0},{0,1}}`, so `preMap = {0: {1}, 1: {0}}`:

| Call | visitSet | Action |
|---|---|---|
| dfs(0) | {} | add 0, call dfs(1) |
| dfs(1) | {0} | add 1, call dfs(0) |
| dfs(0) | {0, 1} | 0 is in `visitSet`, return **false** |

The `false` propagates up, and `canFinish` returns `false`.

---

## Why It Works

**Cycle detection:** `visitSet` contains exactly the nodes on the current recursion path. Reaching a node that is already on the path means a chain of prerequisites leads back to itself, which is a cycle.

**Why erase from `visitSet` on the way out:** after a node is fully explored, it is no longer on the current path. Reaching it again via a different route (a diamond shape, not a cycle) must not be flagged.

**Why clearing `preMap[crs]` is safe:** once `dfs(crs)` returns `true`, every prerequisite chain below it is acyclic. Emptying its list makes later visits hit the empty-list base case and return instantly, so each node's subtree is explored once. That is what makes it O(V + E) rather than exponential.

**Why the outer loop over all courses:** the graph may be disconnected, so DFS has to start from every node.

---

## C++ Specific Notes

- **State as members:** `preMap` and `visitSet` are private members shared with `dfs`. Reset them at the start of `canFinish` (`assign`, `clear`), since LeetCode may reuse one `Solution` object across test cases.
- **`preMap.assign(numCourses, {})`** creates `numCourses` empty vectors, and also wipes any leftover state from a previous call.
- **Modifying a vector while iterating it:** in `dfs`, `preMap[crs].clear()` happens only after the `for` loop over `preMap[crs]` has finished, so no iterator is invalidated. Clearing inside the loop would be undefined behavior. A recursive call could also clear a *different* node's list, which is fine.
- **`unordered_set::count`** returns 0 or 1, and is a clean membership test.
- **Edge direction:** `p[0]` is the course and `p[1]` is its prerequisite. The DFS stores `preMap[p[0]].push_back(p[1])` ("needs"), while Kahn's stores `adj[p[1]].push_back(p[0])` ("unlocks"). Mixing them up is the most common bug.
- **`--indegree[nxt] == 0`:** pre-decrement, then compare. Post-decrement would compare the old value.
- **Recursion depth:** at most about 2000 frames, safe in C++.
- **Pass by reference:** `vector<vector<int>>&` avoids copying the prerequisites, and `const auto& p` avoids copying each pair.
- **A bool array** (`vector<bool>` or `vector<int>` states) is lighter than `unordered_set` for the path marker, if speed matters.

---

## Edge Cases and Pitfalls

- **No prerequisites:** every course is independent, so `true`.
- **Single course:** `true`.
- **Self-loop** (`{{0,0}}`): a course requires itself, so `dfs(0)` adds 0 and then calls `dfs(0)`, which finds it in `visitSet` and returns `false`.
- **Disconnected graph with a cycle in one part:** found because the outer loop starts DFS from every node.
- **Diamond dependency** (`0 -> 1, 0 -> 2, 1 -> 3, 2 -> 3`): not a cycle. Erasing nodes from `visitSet` on exit keeps this from being flagged.
- **Forgetting to erase from `visitSet`:** a diamond is wrongly reported as a cycle.
- **Forgetting the memoization:** the answer stays correct, but time can blow up exponentially on graphs with many overlapping paths.
- **Edge direction mix-up:** `[a, b]` means `b` before `a`.
- **Stale member state across test cases:** not resetting `preMap` and `visitSet` at the start.

---

## Interview Follow-Ups

- **"Return a valid order of courses?"** Course Schedule II (LC 210): Kahn's algorithm's dequeue order, or DFS post-order reversed.
- **"Which courses are in the cycle?"** Courses never removed by Kahn's algorithm (they have nonzero in-degree at the end), or track the path in DFS when the cycle is found.
- **"Minimum number of semesters to finish all courses?"** Parallel Courses (LC 1136): Kahn's algorithm level by level, counting levels.
- **"Why is the DFS O(V + E) and not exponential?"** Memoization: a node is fully explored once, then marked safe.
- **"DFS or BFS in an interview?"** Kahn's is iterative and gives an ordering for free. DFS is shorter to write and shows cycle detection directly.
- **"What if edges arrive over time?"** Incremental cycle detection, which is more advanced (online topological order maintenance).
- **"Is the graph a DAG?"** That is exactly the question here.
- **"Can you do better than O(V + E)?"** No, every edge may matter.

---

## Related Problems

- **210. Course Schedule II:** return the actual order
- **1136. Parallel Courses:** minimum semesters
- **802. Find Eventual Safe States:** nodes that cannot reach a cycle
- **269. Alien Dictionary:** topological sort over letters
- **329. Longest Increasing Path in a Matrix:** DFS with memoization on a DAG
- **684. Redundant Connection:** cycle detection in an undirected graph
- **261. Graph Valid Tree:** acyclic and connected
- **323. Number of Connected Components in an Undirected Graph:** Union Find or DFS
- **1462. Course Schedule IV:** reachability queries on prerequisites

---
