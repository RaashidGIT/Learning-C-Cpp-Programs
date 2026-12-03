# 62. Unique Paths (C++)

**Difficulty:** Medium | **Topics:** Math, Dynamic Programming, Combinatorics

**Link:** https://leetcode.com/problems/unique-paths/

---

## Problem Description

There is a robot on an `m x n` grid. The robot starts at the **top-left** corner (`grid[0][0]`) and wants to reach the **bottom-right** corner (`grid[m - 1][n - 1]`). The robot can only move **right** or **down** at any point in time.

Given the two integers `m` and `n`, return the **number of possible unique paths** the robot can take to reach the bottom-right corner.

**Example 1**
```
Input: m = 3, n = 7
Output: 28
```

**Example 2**
```
Input: m = 3, n = 2
Output: 3
Explanation: From the top-left corner, there are a total of 3 ways to reach the bottom-right corner:
1. Right -> Down -> Down
2. Down -> Down -> Right
3. Down -> Right -> Down
```

**Constraints**
- `1 <= m, n <= 100`
- The answer will be less than or equal to `2 * 10^9`.

---

## Intuition and Key Insight

To reach a cell, the robot's last move came from the cell **above** or the cell to the **left**. So:

```
paths(i, j) = paths(i - 1, j) + paths(i, j - 1)
```

The first row and first column each have exactly 1 path (all rights, or all downs). This is the same recurrence as Pascal's triangle, which hints at a closed form.

Each row depends only on the row above it, so you only need to keep **one row** at a time. In the rolling-row version, `row` is the previous row, `newRow` is the current one, and the right-to-left fill uses `newRow[j + 1]` (the neighbor beside it) and `row[j]` (the cell above).

**Combinatorial view:** every path has exactly `m - 1` downs and `n - 1` rights, in any order, so the answer is `C(m + n - 2, m - 1)`.

**Pattern to recognize:** "count paths in a grid with limited moves" → 2D DP, compressible to 1D, or a binomial coefficient.

---

## Approaches

### 1. Brute Force: Recursion

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        return dfs(0, 0, m, n);
    }

private:
    int dfs(int i, int j, int m, int n) {
        if (i == m - 1 || j == n - 1) return 1;     // only one straight path remains
        return dfs(i + 1, j, m, n) + dfs(i, j + 1, m, n);
    }
};
```

- **Time:** O(2^(m + n)), since the same cells are recomputed many times
- **Space:** O(m + n) for the recursion depth
- **Verdict:** Correct but exponential, so it times out on larger grids. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<vector<int>> memo(m, vector<int>(n, -1));    // -1 = not computed
        return dfs(0, 0, m, n, memo);
    }

private:
    int dfs(int i, int j, int m, int n, vector<vector<int>>& memo) {
        if (i == m - 1 || j == n - 1) return 1;
        if (memo[i][j] != -1) return memo[i][j];
        return memo[i][j] = dfs(i + 1, j, m, n, memo) + dfs(i, j + 1, m, n, memo);
    }
};
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** Each cell is solved once. Recursion depth is at most about 200, which is safe.

### 3. Bottom-Up DP, Full 2D Table

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<vector<int>> dp(m, vector<int>(n, 1));       // first row and column are all 1
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
            }
        }
        return dp[m - 1][n - 1];
    }
};
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** The clearest version, and the stepping stone to the space-optimized one.

### 4. Rolling Row (Optimal DP)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<int> row(n, 1);                      // the previous row (starts as row 0)

        for (int i = 0; i < m - 1; i++) {
            vector<int> newRow(n, 1);               // last column is always 1
            for (int j = n - 2; j >= 0; j--) {      // fill right to left
                newRow[j] = newRow[j + 1] + row[j]; // (cell on the right) + (cell above)
            }
            row = newRow;
        }
        return row[0];
    }
};
```

- **Time:** O(m x n)
- **Space:** O(n)
- **Verdict:** Optimal for the DP family. This version mirrors the grid, so the "start" is effectively at the right end and the answer ends up in `row[0]`. By symmetry the count is the same.

### 5. Single Array, In Place (Cleanest O(n))

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<int> dp(n, 1);
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[j] += dp[j - 1];                 // dp[j] is "above", dp[j - 1] is "left"
            }
        }
        return dp[n - 1];
    }
};
```

- **Time:** O(m x n)
- **Space:** O(n)
- **Verdict:** Same idea with no second vector. Updating in place works because `dp[j]` still holds the value from the row above when it is read. Using `min(m, n)` as the vector length reduces space further.

### 6. Combinatorics (Optimal, O(min(m, n)))

```cpp
class Solution {
public:
    int uniquePaths(int m, int n) {
        int k = min(m - 1, n - 1);
        int total = m + n - 2;
        long long res = 1;
        for (int i = 1; i <= k; i++) {
            res = res * (total - k + i) / i;        // multiply first, then divide: always exact
        }
        return (int)res;
    }
};
```

- **Time:** O(min(m, n))
- **Space:** O(1)
- **Verdict:** The fastest approach. Each path is a sequence of `m + n - 2` moves where you choose which `m - 1` are downs. After `i` steps `res` equals `C(total - k + i, i)`, so the division is always exact.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Recursion | O(2^(m+n)) | O(m + n) | TLE |
| Memoization | O(m x n) | O(m x n) | Each cell once |
| 2D table | O(m x n) | O(m x n) | Clearest |
| **Rolling row** | **O(m x n)** | **O(n)** | **Optimal DP** |
| Single array in place | O(m x n) | O(n) | Cleanest O(n) |
| **Combinatorics** | **O(min(m, n))** | **O(1)** | **Optimal overall** |

---

## Walkthrough (Rolling Row)

`m = 3`, `n = 3`. Start with `row = {1, 1, 1}`, and the loop runs `m - 1 = 2` times.

**Iteration 1:** `newRow = {1, 1, 1}`, fill from `j = 1` down to `0`

| j | newRow[j + 1] | row[j] | newRow[j] |
|---|---|---|---|
| 1 | 1 | 1 | 2 |
| 0 | 2 | 1 | 3 |

`row = {3, 2, 1}`

**Iteration 2:** `newRow = {1, 1, 1}`

| j | newRow[j + 1] | row[j] | newRow[j] |
|---|---|---|---|
| 1 | 1 | 2 | 3 |
| 0 | 3 | 3 | 6 |

`row = {6, 3, 1}`

Return `row[0] = 6`, which matches `C(4, 2) = 6`.

---

## Why It Works

**Rolling row:** each cell's count is the sum of the cell above and the neighbor beside it in the same row. Since only the previous row is needed, two vectors suffice. The beside-neighbor is the one to the right, because the fill goes right to left, and the last column is seeded with `1` (only one way along the edge).

**Why the answer is in `row[0]`:** the mirrored grid places the target at index 0, so the final value there is the total number of paths.

**Combinatorics:** a path is a string of `m + n - 2` moves, of which exactly `m - 1` are "down". Choosing their positions gives `C(m + n - 2, m - 1)`, and each choice is a distinct path.

---

## C++ Specific Notes

- **Overflow:** the final answer is at most 2 x 10^9, which fits in a signed 32-bit `int` (max about 2.147 x 10^9). The DP intermediate values never exceed the final answer, so `int` is safe. In the combinatorial version, `res * (total - k + i)` can exceed `int`, so `long long` is required.
- **Multiply before dividing:** `res * (total - k + i) / i` evaluates left to right, so the multiplication happens first. Dividing first would truncate and give wrong values.
- **`vector<int>(n, 1)`:** the two-argument constructor creates `n` copies of `1`. Braces `vector<int>{n, 1}` would create a two-element vector instead, a classic pitfall.
- **`row = newRow`** copies the vector. Use `row = move(newRow);` or `swap(row, newRow);` to avoid the copy (not needed at these sizes).
- **Passing the memo by reference:** `vector<vector<int>>&` avoids copying the table on each recursive call.
- **`min(m - 1, n - 1)`:** both arguments are `int`, so `std::min` compiles. Mixing `int` and `long long` would not.
- **Mutating inputs:** none. `m` and `n` are passed by value.

---

## Edge Cases and Pitfalls

- **`m = 1` or `n = 1`:** exactly 1 path. With `m = 1` the outer loop runs 0 times and returns `row[0] = 1`. With `n = 1`, the inner loop starts at `j = -1`, so it doesn't run, and `row` stays `{1}`.
- **`m = 1, n = 1`:** 1 path (already at the goal).
- **Initializing `newRow` with 0 instead of 1:** loses the last-column base case, giving wrong answers.
- **Off-by-one on the outer loop:** it must run `m - 1` times, since the first row is the initial `row`.
- **Mixing up `m` and `n`:** `m` is rows, `n` is columns. The answer is symmetric, `C(m + n - 2, m - 1) = C(m + n - 2, n - 1)`, so swapped arguments still give the right number, but the loop shapes change.
- **Division before multiplication** in the combinatorial version truncates and gives wrong values.
- **`int` overflow in the combinatorial product:** using `int res` instead of `long long` overflows for larger grids, which is undefined behavior in C++.

---

## Interview Follow-Ups

- **"What if there are obstacles?"** Unique Paths II (LC 63): set `dp = 0` on blocked cells.
- **"What if you can also move diagonally?"** Add `dp[i-1][j-1]` to the recurrence (Delannoy numbers).
- **"Minimum cost path instead of count?"** Minimum Path Sum (LC 64), with `min` instead of `+`.
- **"Return one actual path?"** Backtrack through the DP table, or build the string of `D` and `R` moves.
- **"Count paths with k turns?"** Add a state for direction and turn count.
- **"What if the grid is huge, with the answer modulo a prime?"** Use the binomial formula with factorials and modular inverses.
- **"Can you reduce space further?"** Yes, use `min(m, n)` as the vector length, or the O(1) combinatorial formula.

---

## Related Problems

- **63. Unique Paths II:** with obstacles
- **64. Minimum Path Sum:** minimize cost instead of counting
- **120. Triangle:** DP down a triangle
- **118. Pascal's Triangle:** the same recurrence
- **70. Climbing Stairs:** a 1D version of path counting
- **174. Dungeon Game:** DP from the bottom-right corner
- **221. Maximal Square:** 2D DP on a grid
- **741. Cherry Pickup:** two simultaneous paths
- **980. Unique Paths III:** backtracking over all cells

---
