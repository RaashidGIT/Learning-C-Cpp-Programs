# 215. Kth Largest Element in an Array (C++)

**Difficulty:** Medium | **Topics:** Array, Divide and Conquer, Sorting, Heap (Priority Queue), Quickselect

**Link:** https://leetcode.com/problems/kth-largest-element-in-an-array/

---

## Problem Description

Given an integer array `nums` and an integer `k`, return the **k-th largest element** in the array.

Note that it is the k-th largest element in **sorted order**, not the k-th distinct element.

Can you solve it without sorting?

**Example 1**
```
Input: nums = [3,2,1,5,6,4], k = 2
Output: 5
```

**Example 2**
```
Input: nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
```

**Constraints**
- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

---

## Intuition and Key Insight

The k-th largest element is the element at index `n - k` of the **sorted** array. Sorting finds it in O(n log n), but you do not need the whole array sorted, only one element in its correct position.

Three ways to avoid a full sort:
- **Min-heap of size k:** keep the k largest values seen so far. The heap's top is the k-th largest. O(n log k).
- **Quickselect:** partition around a pivot as in quicksort, but recurse into only the side that contains index `n - k`. Average O(n).
- **Counting sort:** values lie in a small range (-10^4 to 10^4), so counting works in O(n + range).

**Pattern to recognize:** "k-th largest or smallest, or top k" → heap of size k, or quickselect.

---

## Approaches

### 1. Sorting

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        sort(nums.begin(), nums.end());
        return nums[nums.size() - k];               // k-th largest sits at index n - k
    }
};
```

- **Time:** O(n log n)
- **Space:** O(log n) for the sort's recursion stack
- **Verdict:** Correct, shortest, and fine to say first in an interview. It does not meet the "without sorting" follow-up, so move on to a heap or quickselect.

### 2. Min-Heap of Size k

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        priority_queue<int, vector<int>, greater<int>> minHeap;
        for (int num : nums) {
            minHeap.push(num);
            if (minHeap.size() > k) minHeap.pop();  // drop the smallest, keep the k largest
        }
        return minHeap.top();                       // smallest of the k largest = k-th largest
    }
};
```

- **Time:** O(n log k)
- **Space:** O(k)
- **Verdict:** The most common interview answer. It is predictable, has no bad worst case, and works on streams.

### 3. Quickselect, Last-Element Pivot (Optimal on Average)

C++ translation of the quickselect solution from your notes.

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        int target = nums.size() - k;               // target index in sorted order
        return quickSelect(nums, 0, nums.size() - 1, target);
    }

private:
    int quickSelect(vector<int>& nums, int l, int r, int target) {
        int pivot = nums[r];
        int p = l;                                  // store index
        for (int i = l; i < r; i++) {
            if (nums[i] <= pivot) {
                swap(nums[p], nums[i]);
                p++;                                // grow the "<= pivot" region
            }
        }
        swap(nums[p], nums[r]);                     // place the pivot at its final index

        if (p > target) return quickSelect(nums, l, p - 1, target);
        else if (p < target) return quickSelect(nums, p + 1, r, target);
        else return nums[p];
    }
};
```

- **Time:** O(n) average, **O(n²) worst case** (sorted or all-equal input with a last-element pivot)
- **Space:** O(log n) average recursion depth, O(n) worst case
- **Verdict:** Meets the follow-up on average, but the last-element pivot is vulnerable to sorted and all-equal tests. In C++ the worst case is a slow run and possibly a deep stack, so prefer approach 4.

### 4. Quickselect with a Random Pivot (Safer)

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        int target = nums.size() - k;
        int l = 0, r = nums.size() - 1;

        while (true) {                              // iterative, so no recursion depth issue
            int rnd = l + rand() % (r - l + 1);
            swap(nums[rnd], nums[r]);               // move a random pivot to the end

            int pivot = nums[r];
            int p = l;
            for (int i = l; i < r; i++) {
                if (nums[i] <= pivot) {
                    swap(nums[p], nums[i]);
                    p++;
                }
            }
            swap(nums[p], nums[r]);

            if (p > target) r = p - 1;
            else if (p < target) l = p + 1;
            else return nums[p];
        }
    }
};
```

- **Time:** O(n) expected
- **Space:** O(1)
- **Verdict:** The version to write in an interview. The random swap makes the bad case essentially impossible, and the loop removes recursion entirely. Note that all-equal arrays can still be slow with a `<=` partition, since `p` lands at `r` each time. A three-way partition fixes that (approach 5).

### 5. Quickselect with Three-Way Partition (Handles Duplicates)

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        int target = nums.size() - k;
        int l = 0, r = nums.size() - 1;

        while (l <= r) {
            int pivot = nums[l + rand() % (r - l + 1)];
            // partition into  [l, lt) < pivot,  [lt, i) == pivot,  (gt, r] > pivot
            int lt = l, i = l, gt = r;
            while (i <= gt) {
                if (nums[i] < pivot) swap(nums[lt++], nums[i++]);
                else if (nums[i] > pivot) swap(nums[i], nums[gt--]);
                else i++;
            }
            if (target < lt) r = lt - 1;
            else if (target > gt) l = gt + 1;
            else return pivot;                      // target falls in the "== pivot" block
        }
        return -1;                                  // unreachable
    }
};
```

- **Time:** O(n) expected, and all-equal input finishes in one pass
- **Space:** O(1)
- **Verdict:** The most robust quickselect. The whole block equal to the pivot is settled at once, so duplicates no longer cause quadratic behavior.

### 6. Counting Sort (Uses the Small Value Range)

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        const int OFFSET = 10000;
        vector<int> count(2 * OFFSET + 1, 0);
        for (int num : nums) count[num + OFFSET]++;

        for (int v = 2 * OFFSET; v >= 0; v--) {     // scan from the largest value down
            k -= count[v];
            if (k <= 0) return v - OFFSET;
        }
        return -1;                                  // unreachable
    }
};
```

- **Time:** O(n + R), where R = 20001 is the value range
- **Space:** O(R)
- **Verdict:** Linear time, no recursion, and no bad worst case. It depends on the bounded range, so it is a good "use the constraints" answer.

### 7. Library: `nth_element`

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        nth_element(nums.begin(), nums.begin() + k - 1, nums.end(), greater<int>());
        return nums[k - 1];
    }
};
```

- **Time:** O(n) average (introselect)
- **Space:** O(1)
- **Verdict:** One line, and it is exactly quickselect. Mention it as a shortcut, but interviewers usually want the manual version.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Sort | O(n log n) | O(log n) | Simplest, not the "without sorting" answer |
| Min-heap of size k | O(n log k) | O(k) | Reliable, works on streams |
| Quickselect, last pivot | O(n) avg, O(n²) worst | O(log n) | Vulnerable to sorted and equal input |
| **Quickselect, random pivot** | **O(n) expected** | **O(1)** | **Preferred form** |
| **Quickselect, 3-way** | **O(n) expected** | **O(1)** | **Robust to duplicates** |
| Counting sort | O(n + R) | O(R) | Uses the value bound |
| `nth_element` | O(n) avg | O(1) | Library shortcut |

---

## Walkthrough (Quickselect, Last Pivot)

`nums = {3, 2, 1, 5, 6, 4}`, `k = 2`, so the target index is `6 - 2 = 4`.

**Call 1:** `l = 0`, `r = 5`, pivot = `4`, `p = 0`

| i | nums[i] | <= 4? | Action | nums | p |
|---|---|---|---|---|---|
| 0 | 3 | Yes | swap with p=0 | {3,2,1,5,6,4} | 1 |
| 1 | 2 | Yes | swap with p=1 | {3,2,1,5,6,4} | 2 |
| 2 | 1 | Yes | swap with p=2 | {3,2,1,5,6,4} | 3 |
| 3 | 5 | No | skip | {3,2,1,5,6,4} | 3 |
| 4 | 6 | No | skip | {3,2,1,5,6,4} | 3 |

Place the pivot: swap `nums[3]` and `nums[5]` → `{3,2,1,4,6,5}`, `p = 3`.
`p (3) < target (4)`, so recurse on the right side: `quickSelect(4, 5)`.

**Call 2:** `l = 4`, `r = 5`, pivot = `5`, `p = 4`

| i | nums[i] | <= 5? | Action | p |
|---|---|---|---|---|
| 4 | 6 | No | skip | 4 |

Place the pivot: swap `nums[4]` and `nums[5]` → `{3,2,1,4,5,6}`, `p = 4`.
`p == target`, so return `nums[4] = 5`.

Result: `5`.

---

## Why It Works

After partitioning, the pivot sits at index `p`, which is its **final sorted position**. Everything to its left is `<=` it, and everything to its right is `>` it. If `p` equals the target index, the pivot is the answer. If `p` is larger, the target lies in the left part, and if smaller, in the right part. Only one side is ever explored, which is why the average cost is n + n/2 + n/4 + ... = O(n), instead of quicksort's O(n log n).

**Why `target = n - k`:** quickselect finds an index in ascending order, and the k-th largest is the (n - k)-th smallest, counting from 0.

**Why the heap works:** a min-heap of size k keeps the k largest values seen. Its top is the smallest of those, which is exactly the k-th largest.

**Why three-way partition helps:** it places every element equal to the pivot in its final position at once, so a run of duplicates shrinks the search range by the whole run, not by one element.

---

## C++ Specific Notes

- **`nums.size() - k` is unsigned:** assigning to `int target` is fine here since `k <= n`. If `k` could exceed `n`, it would wrap to a huge value.
- **Recursion depth:** the last-pivot version can recurse up to 10^5 frames on sorted or all-equal input. That risks a stack overflow in C++, so the iterative versions (4 and 5) are safer.
- **`rand()`:** needs `<cstdlib>`, and `rand() % m` has a slight modulo bias, which is irrelevant here. For better randomness use `mt19937` with `uniform_int_distribution`.
- **`swap(nums[p], nums[i])` when `p == i`:** a self-swap is harmless for `int`.
- **`priority_queue` is a max-heap by default:** the min-heap needs `greater<int>` and the container type as template arguments.
- **`minHeap.size() > k`:** compares `size_t` with `int`. It is safe for positive `k`, but it gives a sign-compare warning.
- **`nth_element` comparator:** `greater<int>()` arranges the largest elements first, so index `k - 1` holds the k-th largest. With the default `less`, you would use index `n - k` instead.
- **Mutating the input:** every approach except the heap and counting sort reorders `nums`. Copy first if the caller needs the original.
- **Falling off the end of a non-void function** is undefined behavior, which is why the loops end with an unreachable `return`.
- **Overflow:** none, since values stay within ±10^4.

---

## Edge Cases and Pitfalls

- **Single element** (`{5}`, `k = 1`): target index 0, and it returns 5.
- **Duplicates** (`{3,2,3,1,2,4,5,5,6}`, `k = 4`): the k-th largest counts duplicates, so the answer is `4`, not the 4th distinct value.
- **All equal** (`{2,2,2,2}`): with `<=` and a last-element pivot, `p` ends at `r` every time, so the range shrinks by one and the cost is O(n²) with deep recursion. The three-way partition solves it.
- **Sorted input:** the same O(n²) behavior with the last-element pivot.
- **Off-by-one on k:** `n - k` for the k-th largest. `k = 1` is the maximum, at index `n - 1`.
- **Heap direction:** use a min-heap of size k, not a max-heap of everything, to get O(n log k).
- **Counting sort offset:** forgetting `+ OFFSET` gives a negative index for negative values, which is undefined behavior.
- **`nth_element` index:** with `greater<>` use `k - 1`, with the default order use `n - k`. Mixing them returns the wrong element.

---

## Interview Follow-Ups

- **"Can you avoid the O(n²) worst case?"** Use a random pivot (expected O(n)), a three-way partition for many duplicates, or median of medians for a guaranteed O(n), though that is rarely worth the complexity.
- **"What if the data is a stream?"** Keep a size-k min-heap, updating it on each arrival (LC 703).
- **"What if the data doesn't fit in memory?"** Use a heap, which needs only O(k) memory, or do a distributed quickselect by counting values per range.
- **"What is the difference between heap and quickselect here?"** The heap is O(n log k), stable in performance, and streamable. Quickselect is O(n) average, in place, and needs the whole array in memory.
- **"Return the top k elements, not just the k-th?"** After quickselect, the elements at indices `n - k` and above are the k largest (unordered).
- **"Smallest k-th instead?"** Use target index `k - 1`.
- **"Can you do better than O(n)?"** No, you must look at every element at least once.

---

## Related Problems

- **347. Top K Frequent Elements:** top k by frequency, bucket sort or heap
- **973. K Closest Points to Origin:** top k by distance, heap or quickselect
- **703. Kth Largest Element in a Stream:** size-k min-heap
- **378. Kth Smallest Element in a Sorted Matrix:** heap or binary search
- **295. Find Median from Data Stream:** two heaps
- **912. Sort an Array:** quicksort, heap sort, merge sort
- **75. Sort Colors:** three-way partition (Dutch national flag)
- **692. Top K Frequent Words:** heap with a custom comparator
- **414. Third Maximum Number:** tracking the top 3

---
