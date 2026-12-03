# 322. Coin Change (C++)

**Difficulty:** Medium | **Topics:** Array, Dynamic Programming, Breadth-First Search

**Link:** https://leetcode.com/problems/coin-change/

---

## Problem Description

You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.

Return the **fewest number of coins** needed to make up that amount. If that amount cannot be made up by any combination of the coins, return `-1`.

You may assume that you have an **infinite number of each kind of coin**.

**Example 1**
```
Input: coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1
```

**Example 2**
```
Input: coins = [2], amount = 3
Output: -1
```

**Example 3**
```
Input: coins = [1], amount = 0
Output: 0
```

**Constraints**
- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 2^31 - 1`
- `0 <= amount <= 10^4`

---

## Intuition and Key Insight

To make amount `a`, the last coin you add is some coin `c`, and before it you had amount `a - c`. So the fewest coins for `a` is one more than the best among all `a - c`:

```
dp[a] = 1 + min(dp[a - c])   for every coin c <= a
```

with `dp[0] = 0`. Build the table from small amounts up, so every `dp[a - c]` is already known.

**Why greedy fails:** taking the largest coin first is not always optimal. With `coins = [1, 3, 4]` and `amount = 6`, greedy gives `4 + 1 + 1` (3 coins), but `3 + 3` uses only 2. That is why this needs DP.

The sentinel `amount + 1` marks unreachable amounts. It is larger than any real answer (the most coins you could ever need is `amount`, using all 1s), so it acts as "infinity" without risking overflow.

**Pattern to recognize:** "minimum number of items to reach a target, with unlimited reuse" → unbounded knapsack style DP over the target amount.

---

## Approaches

### 1. Brute Force: Plain Recursion

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        int res = dfs(coins, amount);
        return res >= INF ? -1 : res;
    }

private:
    static const int INF = 1e9;

    int dfs(vector<int>& coins, int rem) {
        if (rem == 0) return 0;
        if (rem < 0) return INF;
        int best = INF;
        for (int c : coins) {
            best = min(best, 1 + dfs(coins, rem - c));
        }
        return best;
    }
};
```

- **Time:** O(S^n) roughly, where S is the amount and n the number of coins, since the same remainders are recomputed many times
- **Space:** O(S) for the recursion depth
- **Verdict:** Correct but exponential. Mention it, then add memoization. `INF = 1e9` keeps `1 + INF` from overflowing `int`.

### 2. Top-Down DP (Memoization)

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> memo(amount + 1, -2);           // -2 = not computed yet
        int res = dfs(coins, amount, memo);
        return res >= INF ? -1 : res;
    }

private:
    static const int INF = 1e9;

    int dfs(vector<int>& coins, int rem, vector<int>& memo) {
        if (rem == 0) return 0;
        if (rem < 0) return INF;
        if (memo[rem] != -2) return memo[rem];

        int best = INF;
        for (int c : coins) {
            best = min(best, 1 + dfs(coins, rem - c, memo));
        }
        return memo[rem] = best;
    }
};
```

- **Time:** O(S x n), since each amount is solved once and tries every coin
- **Space:** O(S) for the memo and recursion
- **Verdict:** Fixes the blowup. Recursion depth can reach 10^4 when a 1-coin exists, which is fine for C++ but worth knowing.

### 3. Bottom-Up DP, Amount Outer Loop (Optimal)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> dp(amount + 1, amount + 1);     // amount + 1 acts as "infinity"
        dp[0] = 0;                                  // zero coins make amount 0

        for (int a = 1; a <= amount; a++) {
            for (int c : coins) {
                if (a - c >= 0) {
                    dp[a] = min(dp[a], 1 + dp[a - c]);
                }
            }
        }

        return dp[amount] != amount + 1 ? dp[amount] : -1;
    }
};
```

- **Time:** O(S x n), where S is the amount and n is the number of coins
- **Space:** O(S)
- **Verdict:** Optimal for this problem and the expected interview answer.

### 4. Bottom-Up DP, Coin Outer Loop

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> dp(amount + 1, amount + 1);
        dp[0] = 0;
        for (int c : coins) {
            for (long long a = c; a <= amount; a++) {
                dp[a] = min(dp[a], dp[a - c] + 1);
            }
        }
        return dp[amount] != amount + 1 ? dp[amount] : -1;
    }
};
```

- **Time:** O(S x n)
- **Space:** O(S)
- **Verdict:** Same result. Looping over coins first is the form used for **counting combinations** (LC 518). For a minimum, either loop order works. The inner index is `long long` because `c` can be up to 2^31 - 1, and starting an `int` loop at such a value is safe but comparing carefully avoids surprises. If `c > amount`, the loop body never runs.

### 5. BFS (Shortest Path View)

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        if (amount == 0) return 0;
        vector<bool> seen(amount + 1, false);
        queue<int> q;
        q.push(0);
        seen[0] = true;

        int steps = 0;
        while (!q.empty()) {
            steps++;
            int size = q.size();
            for (int i = 0; i < size; i++) {
                int cur = q.front();
                q.pop();
                for (int c : coins) {
                    long long nxt = (long long)cur + c;     // avoid int overflow for huge coins
                    if (nxt == amount) return steps;
                    if (nxt < amount && !seen[nxt]) {
                        seen[nxt] = true;
                        q.push((int)nxt);
                    }
                }
            }
        }
        return -1;
    }
};
```

- **Time:** O(S x n)
- **Space:** O(S)
- **Verdict:** Treats each amount as a node and each coin as an edge, so the first time you reach `amount` is the minimum number of coins. It can exit early, and it is a good "another way to see it" answer. The `long long` cast matters because `cur + c` can overflow `int` when `c` is near 2^31 - 1.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Plain recursion | O(S^n) | O(S) | TLE |
| Memoization | O(S x n) | O(S) | Deep recursion |
| **Bottom-up, amount loop** | **O(S x n)** | **O(S)** | **Optimal, standard** |
| Bottom-up, coin loop | O(S x n) | O(S) | Same result |
| BFS | O(S x n) | O(S) | Early exit, graph view |

*S = amount, n = number of coins.*

---

## Walkthrough (Bottom-Up)

`coins = {1, 2, 5}`, `amount = 11`. Sentinel value is `12`.

| a | Best coin choice | dp[a] |
|---|---|---|
| 0 | base case | 0 |
| 1 | 1 + dp[0] | 1 |
| 2 | 1 + dp[0] (coin 2) | 1 |
| 3 | 1 + dp[1] or 1 + dp[2] | 2 |
| 4 | 1 + dp[2] | 2 |
| 5 | 1 + dp[0] (coin 5) | 1 |
| 6 | 1 + dp[5] | 2 |
| 7 | 1 + dp[5] (coin 2) | 2 |
| 8 | 1 + dp[6] or 1 + dp[3] | 3 |
| 9 | 1 + dp[7] | 3 |
| 10 | 1 + dp[5] (coin 5) | 2 |
| 11 | 1 + dp[10] | **3** |

Result: `3` (5 + 5 + 1).

Unreachable case, `coins = {2}`, `amount = 3`: `dp[1]` stays `4` (no coin fits), `dp[2] = 1`, and `dp[3]` tries `1 + dp[1] = 5`, which is not less than `4`. So `dp[3] = 4 = amount + 1`, and the function returns `-1`.

---

## Why It Works

`dp[a]` is the minimum coins for exactly `a`. Any optimal solution for `a` ends with some coin `c`, and the rest is an optimal solution for `a - c` (**optimal substructure**). Trying every coin covers every possibility, and processing amounts in increasing order guarantees `dp[a - c]` is final before it is used.

**Why `amount + 1` works as infinity:** the largest sensible answer is `amount` (all 1-coins), so `amount + 1` can never be a real result. Adding 1 to it still gives a value at least `amount + 1`, so unreachable states never look better than reachable ones.

---

## C++ Specific Notes

- **Overflow with `INT_MAX` as infinity:** `1 + INT_MAX` is signed overflow, which is undefined behavior. That is why the DP uses `amount + 1` (and the recursive versions use `1e9`) instead.
- **`a - c >= 0` with huge coins:** `c` can be up to 2^31 - 1, but `a` is at most 10^4, so `a - c` is a large negative `int` that does not overflow. The guard correctly skips such coins.
- **`cur + c` in BFS can overflow:** `cur` is at most 10^4 and `c` up to 2^31 - 1, so the sum can exceed `INT_MAX`. Promote to `long long` before adding.
- **`static const int INF = 1e9;`** inside a class is fine for in-class use as a value. Taking its address (for example passing it to `min` by reference) may need an out-of-class definition before C++17, so `constexpr` or a local `const int` is safer.
- **`vector<bool>`** is bit-packed, so it is compact but slightly slower than `vector<char>`. Fine here.
- **Memo sentinel:** `-2` marks "not computed" because `INF` and real answers are never negative.
- **`size()` comparisons:** none here, since loops iterate over `amount` (an `int`) and use range-based `for` for coins.
- **Pass by reference:** the signature takes `vector<int>&`, so nothing is copied. These solutions do not modify the input.
- **Sorting coins:** not needed, but sorting and breaking when `c > a` can prune work.

---

## Edge Cases and Pitfalls

- **`amount = 0`:** the answer is `0`. The vector has length 1, the loop doesn't run, and `dp[0] = 0` is returned.
- **No solution** (`{2}`, `amount = 3`): return `-1`, which is the purpose of the final sentinel check.
- **Single coin equal to the amount** (`{5}`, `amount = 5`): returns `1`.
- **Coins larger than the amount:** skipped by the `a - c >= 0` check.
- **Greedy trap** (`{1,3,4}`, `amount = 6`): the answer is 2, not 3.
- **Initializing with 0 instead of a large value:** `min` would never improve it, and every answer would be wrong.
- **Using `INT_MAX` as infinity with `+ 1`:** overflows in C++. Use `amount + 1`.
- **Unsorted or duplicate coins:** no problem for the DP.
- **Forgetting `dp[0] = 0`:** every entry would stay at the sentinel and the answer would always be `-1`.

---

## Interview Follow-Ups

- **"Count the number of ways to make the amount?"** Coin Change II (LC 518). Loop coins on the outside so combinations are not double counted as permutations.
- **"Count ordered sequences instead?"** Combination Sum IV (LC 377), with the amount loop on the outside.
- **"Return the actual coins used?"** Store, for each amount, the coin that gave the best value, then walk back from `amount`.
- **"What if each coin can be used only once?"** 0/1 knapsack, iterating the amount **downward** in the inner loop.
- **"Why doesn't greedy work?"** Give the `{1,3,4}`, 6 counterexample. Greedy works only for special coin systems (like US coins).
- **"Can you reduce time?"** Sort coins and break early when `c > a`, or use BFS with early exit.
- **"What if the amount is huge?"** The table is O(S) memory. For very large amounts with small coins, use a number-theoretic shortcut for large values, which is beyond a typical interview.

---

## Related Problems

- **518. Coin Change II:** count combinations
- **377. Combination Sum IV:** count ordered sequences
- **279. Perfect Squares:** the same DP with square numbers as coins
- **139. Word Break:** reachability DP over prefixes
- **70. Climbing Stairs:** the same recurrence with counting
- **300. Longest Increasing Subsequence:** another classic 1D DP
- **416. Partition Equal Subset Sum:** 0/1 knapsack
- **474. Ones and Zeroes:** 2D knapsack
- **983. Minimum Cost For Tickets:** DP over days

---
