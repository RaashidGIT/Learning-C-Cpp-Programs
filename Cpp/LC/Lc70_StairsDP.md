# 70. Climbing Stairs (C++)

**Difficulty:** Easy | **Topics:** Math, Dynamic Programming, Memoization

**Link:** https://leetcode.com/problems/climbing-stairs/

---

## Problem Description

You are climbing a staircase. It takes `n` steps to reach the top. Each time you can climb **1 or 2 steps**. In how many **distinct ways** can you climb to the top?

**Example 1**
```
Input: n = 2
Output: 2
Explanation: 1 + 1, or 2.
```

**Example 2**
```
Input: n = 3
Output: 3
Explanation: 1 + 1 + 1, 1 + 2, or 2 + 1.
```

**Constraints**
- `1 <= n <= 45`

---

## Intuition and Key Insight

To stand on step `i`, your last move was either a 1-step from `i - 1` or a 2-step from `i - 2`. So:

```
ways(i) = ways(i - 1) + ways(i - 2)
```

with `ways(0) = 1` (one way to stay at the bottom) and `ways(1) = 1`. This is the **Fibonacci sequence**. Each value depends only on the previous two, so you never need to store the whole table.

**Pattern to recognize:** "count the ways to reach a state where the last move came from a small fixed set of earlier states" → DP with a recurrence, then compress the space to the last few values.

---

## Approaches

### 1. Brute Force: Plain Recursion

```cpp
class Solution {
public:
    int climbStairs(int n) {
        if (n <= 1) return 1;
        return climbStairs(n - 1) + climbStairs(n - 2);
    }
};
```

- **Time:** O(2^n), since each call branches into two and the same subproblems are recomputed
- **Space:** O(n) for the recursion stack
- **Verdict:** Correct but exponential. For n = 45 it makes billions of calls and times out. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```cpp
class Solution {
public:
    int climbStairs(int n) {
        vector<int> memo(n + 1, -1);                // -1 means not computed yet
        return dp(n, memo);
    }

private:
    int dp(int i, vector<int>& memo) {
        if (i <= 1) return 1;
        if (memo[i] != -1) return memo[i];
        return memo[i] = dp(i - 1, memo) + dp(i - 2, memo);
    }
};
```

- **Time:** O(n), since each subproblem is solved once
- **Space:** O(n) for the memo and recursion stack
- **Verdict:** Removes the repeated work and shows the DP structure.

### 3. Bottom-Up DP (Table)

```cpp
class Solution {
public:
    int climbStairs(int n) {
        vector<int> dp(n + 1, 1);
        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }
};
```

- **Time:** O(n)
- **Space:** O(n)
- **Verdict:** No recursion, and the table makes the recurrence obvious. It is the stepping stone to the constant-space version. Allocating `n + 1` slots with `dp[1]` valid also works for `n = 1`.

### 4. Two Variables (Optimal)

C++ translation of the Python solution from your notes.

```cpp
class Solution {
public:
    int climbStairs(int n) {
        int one = 1, two = 1;                       // ways(i - 1) and ways(i - 2)

        for (int i = 0; i < n - 1; i++) {           // n - 1 steps of rolling forward
            int temp = one;
            one = one + two;                        // ways(i) = ways(i - 1) + ways(i - 2)
            two = temp;                             // old one becomes the new "two back"
        }

        return one;
    }
};
```

- **Time:** O(n)
- **Space:** O(1)
- **Verdict:** Optimal for this problem and the expected final answer.

### 5. Matrix Exponentiation

```cpp
class Solution {
public:
    int climbStairs(int n) {
        typedef array<array<long long, 2>, 2> Mat;

        auto mul = [](const Mat& A, const Mat& B) {
            Mat C = {{{0, 0}, {0, 0}}};
            for (int i = 0; i < 2; i++)
                for (int j = 0; j < 2; j++)
                    for (int k = 0; k < 2; k++)
                        C[i][j] += A[i][k] * B[k][j];
            return C;
        };

        Mat result = {{{1, 0}, {0, 1}}};            // identity
        Mat base = {{{1, 1}, {1, 0}}};
        int p = n;
        while (p) {
            if (p & 1) result = mul(result, base);
            base = mul(base, base);
            p >>= 1;
        }
        return (int)result[0][0];
    }
};
```

- **Time:** O(log n)
- **Space:** O(1)
- **Verdict:** Faster in theory, and worth mentioning when an interviewer asks "can you beat O(n)?". For n at most 45, the linear loop is simpler and just as fast. `long long` guards the intermediate products. The squared `base` can overflow `int` in the last iteration even when the answer fits.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Plain recursion | O(2^n) | O(n) | TLE |
| Memoization | O(n) | O(n) | Shows the DP structure |
| Bottom-up table | O(n) | O(n) | Clear recurrence |
| **Two variables** | **O(n)** | **O(1)** | **Optimal, standard** |
| Matrix exponentiation | O(log n) | O(1) | Beats linear, rarely needed |

---

## Walkthrough (Two Variables)

`n = 5`, start with `one = 1`, `two = 1`, and the loop runs `n - 1 = 4` times.

| Iteration | temp | one (new) | two (new) | Meaning |
|---|---|---|---|---|
| start | | 1 | 1 | ways(1), ways(0) |
| 1 | 1 | 2 | 1 | ways(2), ways(1) |
| 2 | 2 | 3 | 2 | ways(3), ways(2) |
| 3 | 3 | 5 | 3 | ways(4), ways(3) |
| 4 | 5 | 8 | 5 | ways(5), ways(4) |

Return `one = 8`, so there are 8 ways to climb 5 stairs.

---

## Why It Works

At every point `one` holds `ways(i)` and `two` holds `ways(i - 1)`. The update `one = one + two` applies the recurrence, and `two = temp` shifts the old `one` into the "previous" slot. After `n - 1` updates starting from `ways(1)`, `one` is `ways(n)`.

**Why the loop runs `n - 1` times:** you start already at `ways(1)`, so reaching `ways(n)` takes `n - 1` steps.

**Why both start at 1:** `ways(0) = 1` (the empty climb) and `ways(1) = 1` (a single step).

---

## C++ Specific Notes

- **Overflow:** the maximum answer for `n = 45` is 1,836,311,903, which fits in a signed 32-bit `int` (max about 2.147 x 10^9). For `n = 46` it would be 2,971,215,073, which overflows, so use `long long` if the constraint grows.
- **Signed overflow is undefined behavior** in C++, unlike Python's unbounded integers. That matters if you ever test with `n > 45`.
- **Tuple-style swap:** C++ has no `one, two = one + two, one`. Use a `temp`, or `tie(one, two) = make_tuple(one + two, one);` from `<tuple>`.
- **Memo assignment as expression:** `return memo[i] = ...;` assigns and returns in one step.
- **Recursion depth:** at most 45 frames, so no stack concern.
- **`typedef array<array<long long,2>,2> Mat`** needs `<array>`. A `using Mat = ...;` alias is the modern spelling.
- **Brace initialization of `array<array<...>>`** needs the extra braces (`{{{1,0},{0,1}}}`) in older compilers.
- **Unused loop variable:** `i` is only a counter here, so there is no style issue in C++.

---

## Edge Cases and Pitfalls

- **`n = 1`:** the loop runs 0 times and returns `1`. Correct.
- **`n = 2`:** the loop runs once, giving `one = 2`.
- **Off-by-one in the loop count:** `i < n` would return `ways(n + 1)`. Check against `n = 2` (answer 2) to verify.
- **Mixing up the update order:** doing `one = one + two` then `two = one` loses the old `one`, which is why the temp variable is needed.
- **Memo sized `n`, not `n + 1`:** writing `memo[n]` would be out of bounds, which is undefined behavior.
- **`n = 0`:** outside the constraints. The two-variable loop would run `-1` times (not at all) and return 1, which happens to match `ways(0) = 1`.

---

## Interview Follow-Ups

- **"What if you can take 1, 2 or 3 steps?"** Tribonacci recurrence, `ways(i) = ways(i-1) + ways(i-2) + ways(i-3)`, keeping three values.
- **"What if you can take any step size from a set `S`?"** General DP, `dp[i] = sum(dp[i - s] for s in S if i >= s)`, which is Coin Change style counting (LC 377).
- **"What if some steps are broken?"** Set `dp[i] = 0` for broken steps.
- **"What if each step has a cost?"** Min Cost Climbing Stairs (LC 746), with `min` instead of `+`.
- **"Can you do better than O(n)?"** Yes, matrix exponentiation or fast doubling gives O(log n).
- **"What if n is huge and the answer is needed modulo a prime?"** Apply `% MOD` at every addition, using fast doubling.
- **"How is this related to Fibonacci?"** `ways(n) = Fib(n + 1)` with `Fib(1) = Fib(2) = 1`.

---

## Related Problems

- **746. Min Cost Climbing Stairs:** the same recurrence with costs
- **509. Fibonacci Number:** the same sequence
- **1137. N-th Tribonacci Number:** three-term recurrence
- **198. House Robber:** a two-state rolling DP
- **213. House Robber II:** circular variant
- **377. Combination Sum IV:** counting ordered ways with a set of steps
- **322. Coin Change:** minimum coins, a similar DP shape
- **62. Unique Paths:** 2D grid path counting
- **91. Decode Ways:** counting ways with a 1-or-2 character choice

---
