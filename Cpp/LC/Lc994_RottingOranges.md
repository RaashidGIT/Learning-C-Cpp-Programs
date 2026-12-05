# 994. Rotting Oranges (C++)

**Difficulty:** Medium | **Topics:** Array, Breadth-First Search, Matrix

**Link:** https://leetcode.com/problems/rotting-oranges/

---

## Problem Description

You are given an `m x n` grid where each cell can have one of three values:
- `0` representing an empty cell,
- `1` representing a fresh orange, or
- `2` representing a rotten orange.

Every minute, any fresh orange that is **4-directionally adjacent** to a rotten orange becomes rotten.

Return the **minimum number of minutes** that must elapse until no cell has a fresh orange. If this is impossible, return `-1`.

**Example 1**
```
Input: grid = [[2,1,1],[1,1,0],[0,1,1]]
Output: 4
```

**Example 2**
```
Input: grid = [[2,1,1],[0,1,1],[1,0,1]]
Output: -1
Explanation: The orange in the bottom left corner (row 2, column 0) is never rotten,
because rotting only happens 4-directionally.
```

**Example 3**
```
Input: grid = [[0,2]]
Output: 0
Explanation: Since there are already no fresh oranges at minute 0, the answer is just 0.
```

**Constraints**
- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 10`
- `grid[i][j]` is `0`, `1`, or `2`

---

## Intuition and Key Insight

Rot spreads outward one step per minute from **every rotten orange at the same time**. That is exactly **multi-source BFS**: put all initially rotten oranges in the queue at once, then process the queue **level by level**. Each level is one minute.

Track the number of fresh oranges. Each time one rots, decrement the counter. When the BFS ends, any fresh orange left is unreachable, so the answer is `-1`. Otherwise the number of levels processed is the answer.

**Pattern to recognize:** "spreading from many sources simultaneously, count time or distance" → multi-source BFS with level-by-level processing.

---

## Approaches

### 1. Simulation (Brute Force)

```cpp
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int minutes = 0;

        while (true) {
            vector<pair<int, int>> toRot;
            for (int r = 0; r < rows; r++) {
                for (int c = 0; c < cols; c++) {
                    if (grid[r][c] != 1) continue;
                    for (auto& d : dirs) {
                        int nr = r + d[0], nc = c + d[1];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                            grid[nr][nc] == 2) {
                            toRot.push_back({r, c});
                            break;
                        }
                    }
                }
            }
            if (toRot.empty()) break;
            for (auto& [r, c] : toRot) grid[r][c] = 2;
            minutes++;
        }

        for (auto& row : grid)
            for (int v : row)
                if (v == 1) return -1;
        return minutes;
    }
};
```

- **Time:** O((m x n)²) worst case, since each minute rescans the whole grid and there can be up to m x n minutes
- **Space:** O(m x n) for the per-minute list
- **Verdict:** Intuitive and fine for a 10 x 10 grid, but wasteful. Mention it as the baseline.

### 2. Multi-Source BFS (Optimal)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        queue<pair<int, int>> q;
        int time = 0, fresh = 0;

        int ROWS = grid.size(), COLS = grid[0].size();
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                if (grid[r][c] == 1) fresh++;               // count fresh oranges
                if (grid[r][c] == 2) q.push({r, c});        // all rotten oranges are sources
            }
        }

        int directions[4][2] = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
        while (!q.empty() && fresh > 0) {
            int levelSize = q.size();                       // process exactly one minute
            for (int i = 0; i < levelSize; i++) {
                auto [r, c] = q.front();
                q.pop();
                for (auto& d : directions) {
                    int row = r + d[0], col = c + d[1];
                    // skip if out of bounds or not fresh
                    if (row < 0 || row == ROWS ||
                        col < 0 || col == COLS ||
                        grid[row][col] != 1) {
                        continue;
                    }
                    grid[row][col] = 2;                     // rot it (also marks it visited)
                    q.push({row, col});
                    fresh--;
                }
            }
            time++;
        }
        return fresh == 0 ? time : -1;
    }
};
```

- **Time:** O(m x n), since each cell is enqueued at most once
- **Space:** O(m x n) for the queue in the worst case
- **Verdict:** Optimal and the expected interview answer. Marking cells rotten in the grid doubles as the visited set.

### 3. Multi-Source BFS with Timestamps

```cpp
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        queue<tuple<int, int, int>> q;                      // (row, col, minute it rotted)
        int fresh = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) q.push({r, c, 0});
                else if (grid[r][c] == 1) fresh++;
            }
        }

        int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int minutes = 0;
        while (!q.empty()) {
            auto [r, c, t] = q.front();
            q.pop();
            minutes = max(minutes, t);
            for (auto& d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1) {
                    grid[nr][nc] = 2;
                    fresh--;
                    q.push({nr, nc, t + 1});
                }
            }
        }
        return fresh == 0 ? minutes : -1;
    }
};
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** Stores each orange's rot time in the queue, so there is no level loop. Slightly more memory, and some people find it easier to reason about.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Simulation | O((m x n)²) | O(m x n) | Baseline |
| **Multi-source BFS, levels** | **O(m x n)** | **O(m x n)** | **Optimal, standard** |
| Multi-source BFS, timestamps | O(m x n) | O(m x n) | Same, no level loop |

---

## Walkthrough (Level BFS)

`grid = {{2,1,1},{1,1,0},{0,1,1}}`. Initially `fresh = 6`, `q = {(0,0)}`, `time = 0`.

| Minute | Queue processed | Newly rotten | fresh after |
|---|---|---|---|
| 1 | (0,0) | (0,1), (1,0) | 4 |
| 2 | (0,1), (1,0) | (0,2), (1,1) | 2 |
| 3 | (0,2), (1,1) | (2,1) | 1 |
| 4 | (2,1) | (2,2) | 0 |

`fresh == 0`, so the answer is `4`.

Unreachable case, `{{2,1,1},{0,1,1},{1,0,1}}`: the orange at (2,0) has no rotten neighbor path, so the queue empties with `fresh = 1` and the result is `-1`.

---

## Why It Works

BFS from all sources at once visits every cell in order of its **shortest distance to any rotten orange**. Each level corresponds to one minute, so the level at which a fresh orange is reached is the minute it rots. The last level that rots something is the total time.

**Why `while (!q.empty() && fresh > 0)`:** the loop stops as soon as no fresh oranges remain. This avoids counting an extra, useless minute for the final level (whose neighbors are all already rotten or empty).

**Why capture `levelSize = q.size()` first:** the queue grows during the level, so the size must be read once before the loop to process exactly the current level.

**Why check `fresh` at the end:** oranges walled off by empty cells are never reached, so they remain fresh.

---

## C++ Specific Notes

- **Capture the level size before the loop:** writing `for (int i = 0; i < q.size(); i++)` re-evaluates `q.size()` each iteration while the queue grows, mixing levels. In Python `range(len(q))` evaluates once, but C++ does not.
- **Structured bindings:** `auto [r, c] = q.front();` needs C++17, which LeetCode supports. Copy before `pop()`: the binding copies the values, so it is safe. A reference (`auto& [r, c]`) would dangle after `pop()`.
- **`queue<tuple<int,int,int>>`** needs `<tuple>`, and `q.push({r, c, 0})` builds the tuple in place.
- **Bounds checks before indexing:** the short-circuit order guarantees `grid[row][col]` is only read when `row` and `col` are valid. Out-of-range indexing is undefined behavior, not an exception.
- **`row == ROWS` style checks** are equivalent to `>=`, since indices only move by 1.
- **`int` for `ROWS`/`COLS`:** avoids signed/unsigned comparison warnings from `grid.size()`.
- **Mutating the input:** the grid is modified in place. Copy first if the caller needs it.
- **Pass by reference:** `vector<vector<int>>&` avoids copying the grid.

---

## Edge Cases and Pitfalls

- **No fresh oranges** (`{{0,2}}` or `{{0}}`): answer `0`. The `fresh > 0` condition skips the loop entirely.
- **Fresh oranges but no rotten ones** (`{{1}}`): the queue is empty, `fresh = 1`, so the answer is `-1`.
- **Isolated fresh orange:** blocked by empty cells, so `-1`.
- **Counting an extra minute:** a plain `while (!q.empty())` with `time++` per level overcounts by one, since the last level rots nothing. The `fresh > 0` guard (or the timestamp version) avoids it.
- **Using `q.size()` directly in the loop condition:** mixes levels, as noted above.
- **Marking rotten on dequeue instead of enqueue:** the same orange could be queued by several neighbors and `fresh` would be decremented more than once.

---

## Interview Follow-Ups

- **"Why BFS and not DFS?"** BFS explores in order of distance, so levels equal minutes. DFS does not give shortest times.
- **"What if rot spreads diagonally too?"** Add the four diagonal directions.
- **"Return the minute each orange rots?"** Store the time in a matrix, as in the timestamp version.
- **"What if some oranges rot at different start times?"** Use Dijkstra with a priority queue.
- **"What if the grid is huge?"** BFS is already linear. Process frontier by frontier and avoid storing extra per-cell data.
- **"Walls and gates style variants?"** Multi-source BFS from the gates (LC 286).
- **"Can you do better than O(m x n)?"** No, every cell has to be read.

---

## Related Problems

- **286. Walls and Gates:** multi-source BFS from gates
- **542. 01 Matrix:** multi-source BFS for distance to nearest 0
- **1091. Shortest Path in Binary Matrix:** single-source BFS on a grid
- **200. Number of Islands:** flood fill components
- **417. Pacific Atlantic Water Flow:** multi-source flood fill
- **1162. As Far from Land as Possible:** multi-source BFS
- **752. Open the Lock:** BFS over states
- **127. Word Ladder:** BFS shortest transformation
- **733. Flood Fill:** basic grid fill

---
