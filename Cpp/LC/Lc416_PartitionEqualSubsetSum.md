# 416. Partition Equal Subset Sum (C++)

**Difficulty:** Medium | **Topics:** Array, Dynamic Programming

**Link:** https://leetcode.com/problems/partition-equal-subset-sum/

---

## Problem Description

Given an integer array `nums`, return `true` if you can partition the array into **two subsets** such that the sum of the elements in both subsets is **equal**, or `false` otherwise.

**Example 1**
```
Input: nums = [1,5,11,5]
Output: true
Explanation: The array can be partitioned as [1, 5, 5] and [11].
```

**Example 2**
```
Input: nums = [1,2,3,5]
Output: false
Explanation: The array cannot be partitioned into equal sum subsets.
```

**Constraints**
- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 100`

---

## Intuition and Key Insight

Two subsets with equal sums means each has sum `total / 2`. So:

1. If `total` is odd, the answer is `false` immediately.
2. Otherwise, the problem becomes: **is there a subset of `nums` that sums to `target = total / 2`?** The other subset is automatically the rest, with the same sum.

That is the **0/1 knapsack / subset sum** problem. For each number you either take it or skip it, and you track which sums are reachable.

The set-of-reachable-sums solution keeps every achievable sum. For each number, every existing sum `t` produces two new options: `t` (skip) and `t + num` (take).

**Pattern to recognize:** "split into two groups with equal or minimal-difference sums" → subset sum DP with target `total / 2`.

---

## Approaches

### 1. Brute Force: Recursion (Take or Skip)

```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2) return false;
        return dfs(nums, 0, total / 2);
    }

private:
    bool dfs(vector<int>& nums, int i, int remaining) {
        if (remaining == 0) return true;
        if (i == (int)nums.size() || remaining < 0) return false;
        return dfs(nums, i + 1, remaining - nums[i]) || dfs(nums, i + 1, remaining);
    }
};
```

- **Time:** O(2^n)
- **Space:** O(n) for the recursion depth
- **Verdict:** Correct but exponential. With n up to 200 it times out. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2) return false;
        int target = total / 2;

        // memo[i][r]: -1 unknown, 0 false, 1 true
        vector<vector<int>> memo(nums.size(), vector<int>(target + 1, -1));
        return dfs(nums, 0, target, memo);
    }

private:
    bool dfs(vector<int>& nums, int i, int remaining, vector<vector<int>>& memo) {
        if (remaining == 0) return true;
        if (i == (int)nums.size() || remaining < 0) return false;
        if (memo[i][remaining] != -1) return memo[i][remaining];

        bool res = dfs(nums, i + 1, remaining - nums[i], memo) ||
                   dfs(nums, i + 1, remaining, memo);
        return memo[i][remaining] = res;
    }
};
```

- **Time:** O(n x target)
- **Space:** O(n x target)
- **Verdict:** Each `(i, remaining)` state is solved once. The recursion depth is at most 200, which is safe.

### 3. Set of Reachable Sums

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2) return false;
        int target = total / 2;

        unordered_set<int> dp;
        dp.insert(0);                               // the empty subset sums to 0

        for (int i = nums.size() - 1; i >= 0; i--) {
            unordered_set<int> nextDP;
            for (int t : dp) {
                if (t + nums[i] == target) return true;     // early exit
                nextDP.insert(t + nums[i]);                 // take nums[i]
                nextDP.insert(t);                           // skip nums[i]
            }
            dp = nextDP;
        }
        return dp.count(target) > 0;
    }
};
```

- **Time:** O(n x target), since the set holds at most `target + 1` distinct sums
- **Space:** O(target)
- **Verdict:** Correct, with a useful early exit. In C++ hash sets carry real overhead, so the array version below is usually much faster. Sums above `target` are kept in the set here, which is harmless but wasteful. You can skip inserting `t + nums[i]` when it exceeds `target`.

### 4. Boolean Array, 0/1 Knapsack (Standard Optimal)

```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2) return false;
        int target = total / 2;

        vector<bool> dp(target + 1, false);
        dp[0] = true;
        for (int num : nums) {
            for (int s = target; s >= num; s--) {   // go downward so each number is used once
                if (dp[s - num]) dp[s] = true;
            }
            if (dp[target]) return true;
        }
        return dp[target];
    }
};
```

- **Time:** O(n x target)
- **Space:** O(target)
- **Verdict:** The textbook answer. The inner loop must go **downward** so that `dp[s - num]` still reflects the state before the current number was added. Going upward would reuse the same number multiple times (unbounded knapsack).

### 5. Bitset (Fastest)

```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2) return false;
        int target = total / 2;

        bitset<10001> bits;                         // bit s set means sum s is reachable
        bits[0] = 1;
        for (int num : nums) {
            bits |= bits << num;
        }
        return bits[target];
    }
};
```

- **Time:** O(n x target / 64) in effect
- **Space:** O(target) bits
- **Verdict:** One shift and OR per number, and very fast. The size is a compile-time constant, so `10001` comes from the maximum target (200 x 100 / 2 = 10,000, plus 1). Bits shifted past the end are discarded, which is fine since sums above the target are never needed.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Recursion | O(2^n) | O(n) | TLE |
| Memoization | O(n x T) | O(n x T) | Each state once |
| Set of sums | O(n x T) | O(T) | Correct, hash overhead |
| **Boolean array** | **O(n x T)** | **O(T)** | **Standard, downward loop** |
| **Bitset** | **O(n x T / w)** | **O(T) bits** | **Fastest** |

*T = target = total / 2. With these constraints, T is at most 10,000.*

---

## Walkthrough (Set of Sums)

`nums = {1, 5, 11, 5}`, total = 22, `target = 11`. The loop processes numbers from the end.

| Number | `dp` before | New sums | `dp` after |
|---|---|---|---|
| 5 | {0} | 0+5 = 5, keep 0 | {0, 5} |
| 11 | {0, 5} | 0+11 = 11 equals target, **return true** | |

Result: `true`.

Failing case, `nums = {1, 2, 3, 5}`, total = 11 (odd), so it returns `false` immediately.

Another failing case, `nums = {1, 2, 5}`, total = 8, target = 4:

| Number | `dp` before | `dp` after |
|---|---|---|
| 5 | {0} | {0, 5} |
| 2 | {0, 5} | {0, 2, 5, 7} |
| 1 | {0, 2, 5, 7} | {0, 1, 2, 3, 5, 6, 7, 8} |

4 is never reached, so the result is `false`.

---

## Why It Works

`dp` after processing a group of numbers is exactly the set of sums achievable by choosing a subset of them. Adding a new number either leaves each sum unchanged (skip) or increases it by the number (take), which covers every subset exactly once.

**Why only `total / 2` matters:** if some subset sums to `total / 2`, the complement sums to `total - total / 2 = total / 2` as well, so both halves are equal.

**Why the odd check is safe:** two equal integer halves force an even total.

**Why the order of the numbers does not matter:** subset sums do not depend on the order in which elements are considered, so iterating in reverse is fine.

---

## C++ Specific Notes

- **Mutating a container while iterating:** the set version builds a separate `nextDP` instead of inserting into `dp` during the loop. Inserting into an `unordered_set` while iterating it can invalidate iterators (rehashing) and is undefined behavior.
- **`for (int i = nums.size() - 1; i >= 0; i--)`:** `i` must be a signed `int`. With `size_t`, `i >= 0` is always true and the loop never ends.
- **`accumulate`** needs `<numeric>`. The sum is at most 200 x 100 = 20,000, so `int` is safe.
- **`vector<bool>`** is bit-packed and works fine here. `vector<char>` is slightly faster if it matters.
- **`bitset<N>` size is a compile-time constant:** you cannot size it from `target` at runtime. Use a fixed upper bound, or `vector<bool>`, or `boost::dynamic_bitset`.
- **`bits << num`** returns a new bitset, and `|=` merges it in place. Bits shifted beyond index `N - 1` are dropped.
- **`return memo[i][remaining] = res;`** assigns the `bool` into an `int` cell and returns it, converting back to `bool`.
- **Downward loop condition:** `s >= num` stops before `s - num` goes negative, so no out-of-bounds access.
- **Pass by reference:** the signature takes `vector<int>&`, so nothing is copied. These solutions do not modify the input.

---

## Edge Cases and Pitfalls

- **Odd total:** return `false` immediately. This is the cheapest pruning.
- **Single element** (`{1}`): total is odd, so `false`. `{2}` has total 2 and target 1, which is unreachable, so `false`.
- **Two equal elements** (`{3, 3}`): target 3 is reached on the first number, so `true`.
- **One element larger than the target** (`{1, 1, 10}`): that element can never be used. The array version skips it automatically since the loop `s = target; s >= num` never runs.
- **Upward inner loop in the array version:** reuses numbers and gives wrong `true` answers. For example, with `{3, 5}` and target 4, hmm, the total is odd and it exits early, so consider `{2, 6}` instead: target 4 is built from 2 + 2 when going upward, which is wrong, while the correct answer is `false`.
- **Bitset too small:** if the maximum target exceeds the bitset size, `bits[target]` is out of range. Here the bound is 10,000.
- **Forgetting `dp[0] = true`:** nothing becomes reachable, and every answer is `false`.

---

## Interview Follow-Ups

- **"Minimum difference between two subset sums?"** Last Stone Weight II (LC 1049) or the classic min-difference problem: compute reachable sums up to `total / 2` and take the largest one reachable.
- **"Partition into k equal subsets?"** LC 698, which needs backtracking with bitmask DP (NP-hard in general).
- **"Count the number of ways to reach the target?"** Target Sum (LC 494) or counting subsets: change the boolean array to counts, with `dp[s] += dp[s - num]`.
- **"Return the actual two subsets?"** Keep a 2D table or parent pointers, then backtrack from the target.
- **"Why not greedy?"** Greedy (largest first) can fail, so DP is needed.
- **"Can you speed up?"** Use the bitset, or sort and prune, or return early when the target is hit.
- **"Is it NP-hard?"** Yes in general (Partition problem), but the DP is pseudo-polynomial in the target, which is fine for small values.

---

## Related Problems

- **494. Target Sum:** counting subsets with a given sum
- **1049. Last Stone Weight II:** minimum difference partition
- **698. Partition to K Equal Sum Subsets:** k-way partition (backtracking)
- **322. Coin Change:** unbounded knapsack, minimizing coins
- **518. Coin Change II:** unbounded knapsack, counting ways
- **474. Ones and Zeroes:** 2D 0/1 knapsack
- **39. Combination Sum:** subset sum with reuse, backtracking
- **78. Subsets:** the underlying take-or-skip structure
- **2035. Partition Array Into Two Arrays to Minimize Sum Difference:** meet in the middle

---
