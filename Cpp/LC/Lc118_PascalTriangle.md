# 118. Pascal's Triangle (C++)

**Difficulty:** Easy | **Topics:** Array, Dynamic Programming

**Link:** https://leetcode.com/problems/pascals-triangle/

---

## Problem Description

Given an integer `numRows`, return the first `numRows` rows of **Pascal's triangle**.

In Pascal's triangle, each number is the **sum of the two numbers directly above it**, and the edges of every row are `1`.

**Example 1**
```
Input: numRows = 5
Output: [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
```

**Example 2**
```
Input: numRows = 1
Output: [[1]]
```

**Constraints**
- `1 <= numRows <= 30`

---

## Intuition and Key Insight

Each row is built from the row above it. An inner value at position `j` in the new row is `prev[j - 1] + prev[j]`, and the two edge values are `1`.

The zero-padding trick: pad the previous row with a `0` on each side, so that **every** position (including the edges) follows the same rule "sum of two neighbors above", with no special cases:

```
prev    =    [1, 2, 1]
padded  = [0, 1, 2, 1, 0]
new row = [0+1, 1+2, 2+1, 1+0] = [1, 3, 3, 1]
```

**Pattern to recognize:** "each row or state depends on the previous one" → build iteratively from the previous row (a simple DP).

---

## Approaches

### 1. Combinatorics (Binomial Coefficients)

Entry `j` of row `i` (0-indexed) equals `C(i, j)`. Each entry in a row follows from the previous one: `C(i, j) = C(i, j - 1) x (i - j + 1) / j`.

```cpp
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>> res;
        for (int i = 0; i < numRows; i++) {
            vector<int> row(i + 1);
            long long c = 1;                        // C(i, 0)
            for (int j = 0; j <= i; j++) {
                row[j] = (int)c;
                c = c * (i - j) / (j + 1);          // next binomial coefficient
            }
            res.push_back(row);
        }
        return res;
    }
};
```

- **Time:** O(n²), since each entry is computed from the previous one in O(1)
- **Space:** O(n²) for the output
- **Verdict:** Mathematically clean. The multiplication happens before the division, so the result is always an exact integer. `long long` guards the intermediate product. Interviewers usually want the additive construction.

### 2. Standard Row-by-Row Construction

```cpp
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>> res;
        for (int i = 0; i < numRows; i++) {
            vector<int> row(i + 1, 1);              // edges are 1
            for (int j = 1; j < i; j++) {
                row[j] = res[i - 1][j - 1] + res[i - 1][j];
            }
            res.push_back(row);
        }
        return res;
    }
};
```

- **Time:** O(n²), since there are about n²/2 entries and each costs O(1)
- **Space:** O(n²) for the output
- **Verdict:** The most common answer. Fill the row with 1s so the edges are already correct, then compute only the inner values.

### 3. Zero-Padding Trick (Optimal)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>> res = {{1}};

        for (int i = 0; i < numRows - 1; i++) {
            vector<int> temp = {0};                 // pad so edges need no special case
            temp.insert(temp.end(), res.back().begin(), res.back().end());
            temp.push_back(0);

            vector<int> row;
            for (int j = 0; j < (int)res.back().size() + 1; j++) {
                row.push_back(temp[j] + temp[j + 1]);   // sum of the two neighbors above
            }
            res.push_back(row);
        }
        return res;
    }
};
```

- **Time:** O(n²)
- **Space:** O(n²) for the output, plus O(n) for the temporary padded row
- **Verdict:** Optimal in time, since the output itself has O(n²) entries. It removes all edge-case branching, which is the main appeal.

### 4. Compact Version with Index Guards

```cpp
class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>> res = {{1}};
        for (int i = 1; i < numRows; i++) {
            const vector<int>& prev = res.back();
            vector<int> row(i + 1);
            for (int j = 0; j <= i; j++) {
                int left = (j > 0) ? prev[j - 1] : 0;
                int right = (j < i) ? prev[j] : 0;
                row[j] = left + right;
            }
            res.push_back(row);
        }
        return res;
    }
};
```

- **Time:** O(n²)
- **Space:** O(n²)
- **Verdict:** The same padding idea without building a padded copy. Out-of-range neighbors are treated as `0` with ternaries. Note that `prev` is a reference into `res`, and `res.push_back(row)` may reallocate and invalidate it. That is safe here only because `prev` is not used after the push.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Binomial coefficients | O(n²) | O(n²) | Mathematical view |
| Row by row, edges prefilled | O(n²) | O(n²) | Most common |
| **Zero-padding** | **O(n²)** | **O(n²)** | **Optimal, no edge cases** |
| Index guards | O(n²) | O(n²) | No padded copy |

*The output has n(n + 1) / 2 entries, so O(n²) is optimal.*

---

## Walkthrough (Zero-Padding)

`numRows = 5`, starting with `res = {{1}}`, and the loop runs 4 times.

| Iteration | Previous row | Padded `temp` | New row |
|---|---|---|---|
| 1 | {1} | {0,1,0} | {0+1, 1+0} = {1,1} |
| 2 | {1,1} | {0,1,1,0} | {1,2,1} |
| 3 | {1,2,1} | {0,1,2,1,0} | {1,3,3,1} |
| 4 | {1,3,3,1} | {0,1,3,3,1,0} | {1,4,6,4,1} |

Result: `{{1},{1,1},{1,2,1},{1,3,3,1},{1,4,6,4,1}}`.

---

## Why It Works

A new row has exactly one more entry than the previous row. With zeros on both sides of the previous row, new entry `j` sits between padded positions `j` and `j + 1`, so it is `prev[j - 1] + prev[j]`, where any out-of-range neighbor counts as `0`. At the left edge that gives `0 + 1 = 1`, and at the right edge `1 + 0 = 1`, which are exactly the required edge values.

**Why `res.back().size() + 1` iterations:** the new row is one longer than the previous one, and `temp` has length `prev.size() + 2`, so `temp[j + 1]` is always in range.

**Why the loop runs `numRows - 1` times:** the first row is already in `res`.

---

## C++ Specific Notes

- **Braced init of the result:** `vector<vector<int>> res = {{1}};` creates one row containing a single `1`. Be careful: `vector<vector<int>> res = {1}` is a different (and wrong) thing.
- **Reference invalidation:** a reference like `res.back()` or `prev` points into the vector's storage. `res.push_back(...)` can reallocate and invalidate it, so finish using it before pushing. In the zero-padding version `res.back()` is only used before the push, which is safe.
- **`size()` is unsigned:** `j < res.back().size() + 1` would compare `int` with `size_t`. The code casts with `(int)` to avoid warnings and sign bugs.
- **Constructor trap:** `vector<int> row(i + 1, 1)` creates `i + 1` ones. `vector<int> row{i + 1, 1}` (braces) would instead create a two-element vector, which is a classic C++ pitfall.
- **Overflow:** for `numRows = 30`, the largest entry is `C(29, 14) = 77,558,760`, which fits in `int`. The binomial version uses `long long` for the intermediate product `c * (i - j)`.
- **Return by value:** `return res;` is moved or elided, so no copy.
- **`reserve`:** you can call `row.reserve(i + 1)` in approach 3 to avoid reallocations, but it isn't needed at n up to 30.

---

## Edge Cases and Pitfalls

- **`numRows = 1`:** the loop runs 0 times and returns `{{1}}`.
- **`numRows = 2`:** one iteration, giving `{{1},{1,1}}`.
- **Dangling reference:** keeping `prev = res.back()` as a reference and using it after `res.push_back` is undefined behavior.
- **Off-by-one in the loop count:** `i < numRows` in approach 3 would produce one row too many.
- **Row indexing:** with the combinatorial view, row `i` is 0-indexed and has `i + 1` entries.
- **Division before multiplication** in the binomial update would truncate and give wrong values. Multiply first, then divide.
- **Indexing `res[i - 1]` when `i = 0`:** only happens if the inner loop runs for the first row. In approach 2 the loop `j = 1; j < 0` never runs, so it is safe.

---

## Interview Follow-Ups

- **"Return only row k (LC 119)?"** Keep one row and update it in place from right to left, giving O(k) space.
- **"Can you compute a single entry directly?"** Use `C(i, j)`, computed iteratively as `C(i, j) = C(i, j - 1) x (i - j + 1) / j`, in O(j) time.
- **"What is the sum of row i?"** `2^i`, since each entry splits into two in the next row.
- **"Why is the triangle symmetric?"** `C(i, j) = C(i, i - j)`.
- **"What if the numbers get large?"** Use modular arithmetic, or big integers in languages without them.
- **"Can you do better than O(n²)?"** Not when returning the whole triangle, because the output itself has that many entries.

---

## Related Problems

- **119. Pascal's Triangle II:** a single row in O(k) space
- **120. Triangle:** minimum path sum down a triangle (DP)
- **62. Unique Paths:** the answer is a binomial coefficient
- **70. Climbing Stairs:** a row-to-row recurrence in 1D
- **509. Fibonacci Number:** appears as sums of the triangle's diagonals
- **96. Unique Binary Search Trees:** Catalan numbers, also from binomials
- **338. Counting Bits:** building each answer from earlier ones
- **1175. Prime Arrangements:** combinatorial counting

---
