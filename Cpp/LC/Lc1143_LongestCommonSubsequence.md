# 1143. Longest Common Subsequence (C++)

**Difficulty:** Medium | **Topics:** String, Dynamic Programming

**Link:** https://leetcode.com/problems/longest-common-subsequence/

---

## Problem Description

Given two strings `text1` and `text2`, return the **length of their longest common subsequence**. If there is no common subsequence, return `0`.

A **subsequence** is a new string generated from the original string with some characters (possibly none) deleted, without changing the relative order of the remaining characters. For example, `"ace"` is a subsequence of `"abcde"`.

A **common subsequence** of two strings is a subsequence that is common to both strings.

**Example 1**
```
Input: text1 = "abcde", text2 = "ace"
Output: 3
Explanation: The longest common subsequence is "ace" and its length is 3.
```

**Example 2**
```
Input: text1 = "abc", text2 = "abc"
Output: 3
```

**Example 3**
```
Input: text1 = "abc", text2 = "def"
Output: 0
```

**Constraints**
- `1 <= text1.length, text2.length <= 1000`
- `text1` and `text2` consist of only lowercase English characters.

---

## Intuition and Key Insight

Compare the strings one character at a time, using two indices `i` (in `text1`) and `j` (in `text2`). Define `LCS(i, j)` as the answer for the suffixes `text1[i:]` and `text2[j:]`.

- **Characters match** (`text1[i] == text2[j]`): they can both be part of the subsequence, so take them and continue with the rest of both strings: `1 + LCS(i + 1, j + 1)`.
- **Characters differ:** at least one of them is not used, so try skipping one from either string and take the better: `max(LCS(i + 1, j), LCS(i, j + 1))`.

Base case: if either suffix is empty, the answer is `0`.

The bottom-up table is filled from the ends of both strings toward the start, with an extra row and column of zeros representing the empty suffixes.

**Pattern to recognize:** "two sequences, match or skip" → 2D DP indexed by a position in each (Edit Distance, LCS, Distinct Subsequences).

---

## Approaches

### 1. Brute Force: Plain Recursion

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        return dfs(text1, text2, 0, 0);
    }

private:
    int dfs(const string& a, const string& b, int i, int j) {
        if (i == (int)a.size() || j == (int)b.size()) return 0;
        if (a[i] == b[j]) return 1 + dfs(a, b, i + 1, j + 1);
        return max(dfs(a, b, i + 1, j), dfs(a, b, i, j + 1));
    }
};
```

- **Time:** O(2^(m + n)), since the same `(i, j)` pairs are recomputed many times
- **Space:** O(m + n) for the recursion depth
- **Verdict:** Correct but exponential. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        vector<vector<int>> memo(text1.size(), vector<int>(text2.size(), -1));
        return dfs(text1, text2, 0, 0, memo);
    }

private:
    int dfs(const string& a, const string& b, int i, int j,
            vector<vector<int>>& memo) {
        if (i == (int)a.size() || j == (int)b.size()) return 0;
        if (memo[i][j] != -1) return memo[i][j];

        if (a[i] == b[j]) {
            return memo[i][j] = 1 + dfs(a, b, i + 1, j + 1, memo);
        }
        return memo[i][j] = max(dfs(a, b, i + 1, j, memo),
                                dfs(a, b, i, j + 1, memo));
    }
};
```

- **Time:** O(m x n)
- **Space:** O(m x n) for the memo, plus recursion depth up to m + n (about 2000, fine in C++)
- **Verdict:** Each pair is solved once. Safe in C++, unlike Python where the depth can hit the recursion limit.

### 3. Bottom-Up DP, Full 2D Table (Optimal)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        int m = text1.size(), n = text2.size();
        // extra row and column of zeros for the empty-suffix base case
        vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

        for (int i = m - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                if (text1[i] == text2[j]) {
                    dp[i][j] = 1 + dp[i + 1][j + 1];            // use both characters
                } else {
                    dp[i][j] = max(dp[i][j + 1], dp[i + 1][j]); // skip one character
                }
            }
        }

        return dp[0][0];
    }
};
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** Optimal time and the expected interview answer. No recursion, so no depth concern.

### 4. Bottom-Up DP, Two Rows (Space Optimized)

```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        if (text1.size() < text2.size()) swap(text1, text2);    // row length = shorter string
        int m = text1.size(), n = text2.size();

        vector<int> prev(n + 1, 0), cur(n + 1, 0);
        for (int i = m - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                if (text1[i] == text2[j]) {
                    cur[j] = 1 + prev[j + 1];
                } else {
                    cur[j] = max(cur[j + 1], prev[j]);
                }
            }
            swap(prev, cur);                        // O(1) swap, no copying
        }
        return prev[0];
    }
};
```

- **Time:** O(m x n)
- **Space:** O(min(m, n))
- **Verdict:** Each row depends only on the row below it, so two rows are enough. The tradeoff is that you can no longer reconstruct the subsequence itself. `cur[n]` stays 0 throughout, which is the empty-suffix base case.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Recursion | O(2^(m+n)) | O(m + n) | TLE |
| Memoization | O(m x n) | O(m x n) | Safe recursion depth in C++ |
| **2D table** | **O(m x n)** | **O(m x n)** | **Optimal time, standard** |
| **Two rows** | **O(m x n)** | **O(min(m, n))** | **Optimal space** |

*m = text1.size(), n = text2.size().*

---

## Walkthrough (2D Table)

`text1 = "abcde"`, `text2 = "ace"`. The table is 6 x 4, with the last row and column all zeros. Fill from the bottom-right.

Final table (rows `i = 0..5` for `a b c d e _`, columns `j = 0..3` for `a c e _`):

| | a (j=0) | c (j=1) | e (j=2) | _ (j=3) |
|---|---|---|---|---|
| **a** (i=0) | **3** | 2 | 1 | 0 |
| **b** (i=1) | 2 | 2 | 1 | 0 |
| **c** (i=2) | 2 | 2 | 1 | 0 |
| **d** (i=3) | 1 | 1 | 1 | 0 |
| **e** (i=4) | 1 | 1 | 1 | 0 |
| **_** (i=5) | 0 | 0 | 0 | 0 |

Sample cells:
- `dp[4][2]`: `e == e`, so `1 + dp[5][3] = 1`.
- `dp[2][1]`: `c == c`, so `1 + dp[3][2] = 1 + 1 = 2`.
- `dp[0][0]`: `a == a`, so `1 + dp[1][1] = 1 + 2 = 3`.

Result: `dp[0][0] = 3`.

---

## Why It Works

`dp[i][j]` is the LCS length of the suffixes starting at `i` and `j`. Every cell depends only on cells with larger indices (`dp[i+1][j+1]`, `dp[i][j+1]`, `dp[i+1][j]`), and iterating `i` and `j` downward guarantees those are already filled.

**Why matching characters can be taken greedily:** if `text1[i] == text2[j]`, some optimal solution uses both, because matching them never hurts. Any optimal solution that skips one of them can be rearranged to use the pair without losing length. So `1 + dp[i+1][j+1]` is correct, with no need to also consider the skip options.

**Why the extra row and column:** they represent an empty suffix, which has LCS 0 with anything. That avoids bounds checks on `i + 1` and `j + 1`.

---

## C++ Specific Notes

- **Table dimensions:** `vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0))` allocates `(m + 1) x (n + 1)`. Sizing it `m x n` makes `dp[i + 1][j + 1]` an out-of-bounds read, which is undefined behavior in C++ (no exception).
- **No row aliasing bug:** the constructor `vector<vector<int>>(m + 1, vector<int>(n + 1))` copies the inner vector into each row, so rows are independent.
- **Use `int` loop counters:** `int m = text1.size();` first. With `size_t i`, the condition `i >= 0` is always true and the reverse loop never ends.
- **Pass by const reference in helpers:** `const string&` avoids copying the strings on each recursive call. LeetCode's signature passes by value, which copies once.
- **`swap(prev, cur)`** on vectors is O(1), since it swaps internal pointers.
- **`swap(text1, text2)`** on strings is also O(1).
- **Mixed signed/unsigned:** the recursive helpers cast with `(int)a.size()` to avoid sign-compare warnings.
- **Memory:** the full table is up to 1001 x 1001 ints, about 4 MB, which is fine.
- **Overflow:** none. The answer is at most 1000.

---

## Edge Cases and Pitfalls

- **No common characters** (`"abc"`, `"def"`): all cells are 0, the answer is `0`.
- **Identical strings:** the answer is the full length.
- **One string is a subsequence of the other** (`"abcde"`, `"ace"`): the answer is the shorter length.
- **Subsequence vs substring:** subsequence characters need not be contiguous. Longest Common *Substring* resets to 0 on a mismatch instead of taking a max.
- **Table dimensions:** it must be `(m + 1) x (n + 1)`. An undersized table causes silent out-of-bounds access.
- **Mixing up the loop direction:** with the suffix formulation the loops go downward. With the prefix formulation (`dp[i][j]` for the first `i` and `j` characters) they go upward. Don't mix the two.
- **Two-row version:** `cur[n]` must remain 0. Since it is never written in the loop, it does, but re-allocating or reusing rows incorrectly can break that.

---

## Interview Follow-Ups

- **"Return the subsequence itself, not just its length?"** Walk the full table from `(0, 0)`: on a match, add the character and move diagonally, otherwise move toward the larger neighbor. This needs the full 2D table (not the two-row version).
- **"Can you reduce space?"** Yes, two rows give O(min(m, n)), at the cost of reconstruction. Hirschberg's algorithm recovers the subsequence in O(min(m, n)) space.
- **"What about three strings?"** Extend to a 3D table, O(m x n x p).
- **"Longest common substring instead?"** Reset to 0 on a mismatch and track the global maximum.
- **"Minimum deletions to make two strings equal?"** `m + n - 2 x LCS` (LC 583).
- **"Shortest common supersequence?"** `m + n - LCS`, with reconstruction (LC 1092).
- **"Longest palindromic subsequence?"** LCS of a string with its reverse (LC 516).
- **"Can you do better than O(m x n)?"** Not in general for arbitrary strings, which is believed to be essentially optimal.

---

## Related Problems

- **583. Delete Operation for Two Strings:** `m + n - 2 x LCS`
- **712. Minimum ASCII Delete Sum for Two Strings:** weighted variant
- **1092. Shortest Common Supersequence:** LCS plus reconstruction
- **516. Longest Palindromic Subsequence:** LCS with the reversed string
- **72. Edit Distance:** the same two-index DP with three operations
- **115. Distinct Subsequences:** counting matches, a similar table
- **300. Longest Increasing Subsequence:** another classic subsequence DP
- **718. Maximum Length of Repeated Subarray:** the substring version
- **97. Interleaving String:** two-index DP over prefixes

---
