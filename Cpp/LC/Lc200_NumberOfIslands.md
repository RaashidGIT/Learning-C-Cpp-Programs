# 200. Number of Islands (C++)

**Difficulty:** Medium | **Topics:** Array, Depth-First Search, Breadth-First Search, Union Find, Matrix

**Link:** https://leetcode.com/problems/number-of-islands/

---

## Problem Description

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the **number of islands**.

An island is surrounded by water and is formed by connecting adjacent lands **horizontally or vertically**. You may assume all four edges of the grid are surrounded by water.

**Example 1**
```
Input: grid = [
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
Output: 1
```

**Example 2**
```
Input: grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
```

**Constraints**
- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 300`
- `grid[i][j]` is `'0'` or `'1'`

---

## Intuition and Key Insight

An island is a **connected component** of land cells. Scan every cell. When you find a land cell you have not visited, you have found a new island. Then flood-fill (BFS or DFS) from it to mark every cell of that island as visited, so it is never counted again. The number of times you start a flood-fill is the answer.

**Pattern to recognize:** "count connected regions in a grid or graph" → flood fill (BFS/DFS) or Union Find.

---

## Approaches

### 1. DFS, Modifying the Grid (Sink the Island)

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        int islands = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    dfs(grid, r, c, rows, cols);
                    islands++;
                }
            }
        }
        return islands;
    }

private:
    void dfs(vector<vector<char>>& grid, int r, int c, int rows, int cols) {
        if (r < 0 || c < 0 || r >= rows || c >= cols || grid[r][c] != '1') return;
        grid[r][c] = '0';                           // mark visited by sinking the land
        dfs(grid, r + 1, c, rows, cols);
        dfs(grid, r - 1, c, rows, cols);
        dfs(grid, r, c + 1, rows, cols);
        dfs(grid, r, c - 1, rows, cols);
    }
};
```

- **Time:** O(m x n), since each cell is visited a constant number of times
- **Space:** O(m x n) worst case for the recursion stack (a snake-shaped island of 90,000 cells)
- **Verdict:** Shortest code, no visited set. Deep recursion is usually fine on LeetCode's C++ stack, but it is a risk in general, and it mutates the input.

### 2. BFS with a Visited Set

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        if (grid.empty()) return 0;

        int rows = grid.size(), cols = grid[0].size();
        set<pair<int, int>> visit;
        int islands = 0;
        vector<pair<int, int>> directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        auto bfs = [&](int r, int c) {
            queue<pair<int, int>> q;
            visit.insert({r, c});
            q.push({r, c});
            while (!q.empty()) {
                auto [row, col] = q.front();
                q.pop();
                for (auto& [dr, dc] : directions) {
                    int nr = row + dr, nc = col + dc;
                    if (nr >= 0 && nr < rows &&
                        nc >= 0 && nc < cols &&
                        grid[nr][nc] == '1' &&
                        !visit.count({nr, nc})) {
                        q.push({nr, nc});
                        visit.insert({nr, nc});     // mark on enqueue
                    }
                }
            }
        };

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1' && !visit.count({r, c})) {
                    bfs(r, c);
                    islands++;
                }
            }
        }
        return islands;
    }
};
```

- **Time:** O(m x n log(m x n)) with `set` (O(m x n) average with `unordered_set` and a custom hash)
- **Space:** O(m x n) for the visited set, and the queue holds at most O(min(m, n)) cells at once
- **Verdict:** Faithful to the Python, but `set<pair<int,int>>` is slow in C++. Approach 3 replaces it with a boolean grid.

### 3. BFS with a Boolean Visited Grid (Optimal, Input Preserved)

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        vector<vector<bool>> visited(rows, vector<bool>(cols, false));
        int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int islands = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1' && !visited[r][c]) {
                    islands++;
                    queue<pair<int, int>> q;
                    q.push({r, c});
                    visited[r][c] = true;
                    while (!q.empty()) {
                        auto [x, y] = q.front();
                        q.pop();
                        for (auto& d : dirs) {
                            int nx = x + d[0], ny = y + d[1];
                            if (nx >= 0 && nx < rows && ny >= 0 && ny < cols &&
                                grid[nx][ny] == '1' && !visited[nx][ny]) {
                                visited[nx][ny] = true;
                                q.push({nx, ny});
                            }
                        }
                    }
                }
            }
        }
        return islands;
    }
};
```

- **Time:** O(m x n)
- **Space:** O(m x n) for the visited grid
- **Verdict:** Optimal, no recursion, and the input is preserved. This is the version to write when you cannot modify the grid.

### 4. BFS, Modifying the Grid

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int islands = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    islands++;
                    grid[r][c] = '0';
                    queue<pair<int, int>> q;
                    q.push({r, c});
                    while (!q.empty()) {
                        auto [x, y] = q.front();
                        q.pop();
                        for (auto& d : dirs) {
                            int nx = x + d[0], ny = y + d[1];
                            if (nx >= 0 && nx < rows && ny >= 0 && ny < cols &&
                                grid[nx][ny] == '1') {
                                grid[nx][ny] = '0';
                                q.push({nx, ny});
                            }
                        }
                    }
                }
            }
        }
        return islands;
    }
};
```

- **Time:** O(m x n)
- **Space:** O(min(m, n)) for the queue, with no visited structure
- **Verdict:** Least memory, at the cost of destroying the input grid.

### 5. Union Find (Disjoint Set Union)

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        parent.resize(rows * cols);
        iota(parent.begin(), parent.end(), 0);

        int count = 0;
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (grid[r][c] == '1') count++;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != '1') continue;
                if (r + 1 < rows && grid[r + 1][c] == '1')
                    unite(r * cols + c, (r + 1) * cols + c, count);
                if (c + 1 < cols && grid[r][c + 1] == '1')
                    unite(r * cols + c, r * cols + c + 1, count);
            }
        }
        return count;
    }

private:
    vector<int> parent;

    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];          // path compression
            x = parent[x];
        }
        return x;
    }

    void unite(int a, int b, int& count) {
        int ra = find(a), rb = find(b);
        if (ra != rb) {
            parent[ra] = rb;
            count--;                                // two islands merged into one
        }
    }
};
```

- **Time:** O(m x n x alpha(m x n)), effectively linear
- **Space:** O(m x n)
- **Verdict:** Start with every land cell as its own island, and subtract one for every successful merge. Slower in practice than BFS here, but it is the right tool when land is added over time (LC 305).

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| DFS, sink land | O(m x n) | O(m x n) stack | Shortest code, deep recursion |
| BFS + `set` of pairs | O(m x n log) | O(m x n) | Direct translation, slow |
| **BFS + boolean grid** | **O(m x n)** | **O(m x n)** | **Optimal, input preserved** |
| BFS, sink land | O(m x n) | O(min(m, n)) | Least memory, mutates input |
| Union Find | O(m x n x alpha) | O(m x n) | Best for dynamic land additions |

---

## Walkthrough (BFS)

```
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
```

| Scan cell | Land and unvisited? | Action | islands |
|---|---|---|---|
| (0,0) | Yes | BFS visits (0,0), (1,0), (0,1), (1,1) | 1 |
| (0,1), (1,0), (1,1) | Land, but visited | skip | 1 |
| (2,2) | Yes | BFS visits (2,2) only | 2 |
| (3,3) | Yes | BFS visits (3,3), (3,4) | 3 |
| (3,4) | Land, but visited | skip | 3 |

Result: `3`.

---

## Why It Works

Each BFS starting from an unvisited land cell reaches **exactly** the cells of its connected component, and marks all of them visited. So later scans never start a second BFS inside the same island, and every island is started exactly once. Counting BFS starts therefore counts islands.

**Why mark on enqueue, not on dequeue:** if you mark a cell only when it is popped, the same cell can be pushed by several neighbors before it is processed, bloating the queue and wasting time.

---

## C++ Specific Notes

- **`char`, not `int` or `string`:** the grid is `vector<vector<char>>`, so compare with `'1'` (single quotes). Comparing with `"1"` or the integer `1` is a bug or a compile error.
- **Structured bindings:** `auto [row, col] = q.front();` needs C++17, which LeetCode supports. Use `.first` and `.second` otherwise.
- **`set<pair<int,int>>` vs `unordered_set`:** `unordered_set<pair<int,int>>` does not compile, since there is no default hash for pairs. Encode the cell as `r * cols + c` in an `unordered_set<int>`, or use a boolean grid.
- **Lambda capture:** `[&]` captures `grid`, `visit`, `rows`, `cols` and `directions` by reference, which is what the BFS lambda needs.
- **`vector<bool>`** is bit-packed. It is compact and fine here.
- **Bounds checks before indexing:** the condition order `nx >= 0 && nx < rows && ...` short-circuits before `grid[nx][ny]`. Indexing out of bounds is undefined behavior, not an exception.
- **Empty grid:** `grid[0].size()` on an empty grid is undefined behavior, so guard with `if (grid.empty()) return 0;` outside LeetCode's guarantees.
- **DFS stack depth:** up to about 90,000 frames in the worst case. LeetCode's stack usually handles it, but prefer BFS if you are unsure.
- **`iota`** needs `<numeric>`.
- **Passing `count` by reference** (`int&`) in `unite` is what lets it decrement the caller's counter.

---

## Edge Cases and Pitfalls

- **All water:** no BFS ever starts, so the answer is `0`.
- **All land:** one island, `1`.
- **Single cell** (`{{'1'}}`): `1`. `{{'0'}}`: `0`.
- **Diagonals do not connect:** only the four directions count.
- **Marking visited on dequeue instead of enqueue:** duplicates fill the queue and slow it down.
- **Forgetting to preserve the input:** approaches 1 and 4 destroy the grid. Copy first if the caller needs it.
- **Mixing up rows and columns:** `grid.size()` is rows and `grid[0].size()` is columns.

---

## Interview Follow-Ups

- **"Can you avoid the extra visited set?"** Sink land to `'0'` as you visit it (approach 4), if modifying the input is allowed.
- **"What if land cells are added one at a time?"** Number of Islands II (LC 305), using Union Find to maintain the count in near O(1) per update.
- **"Include diagonal connections?"** Add the four diagonal directions.
- **"Largest island?"** Max Area of Island (LC 695), returning the size of each flood fill.
- **"Count distinct island shapes?"** LC 694, recording each island's path signature or normalized coordinates.
- **"What if the grid is too large for memory?"** Process row by row with Union Find, keeping only the previous row's labels.
- **"Wraparound grid (a torus)?"** Use modulo arithmetic for neighbors.
- **"Can you do better than O(m x n)?"** No, every cell must be read.

---

## Related Problems

- **695. Max Area of Island:** flood fill returning sizes
- **305. Number of Islands II:** dynamic land, Union Find
- **463. Island Perimeter:** counting edges
- **694. Number of Distinct Islands:** shape signatures
- **130. Surrounded Regions:** flood fill from the borders
- **417. Pacific Atlantic Water Flow:** multi-source flood fill
- **733. Flood Fill:** the basic fill operation
- **994. Rotting Oranges:** multi-source BFS on a grid
- **323. Number of Connected Components in an Undirected Graph:** the same idea on a graph

---
