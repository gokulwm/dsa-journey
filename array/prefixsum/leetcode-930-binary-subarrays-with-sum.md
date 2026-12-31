# Binary Subarrays With Sum - LeetCode 930

## The Problem

You're given a binary array `nums` (every element is `0` or `1`) and an integer `goal`. Count how many **contiguous** subarrays have a sum exactly equal to `goal`. Since the elements are only 0s and 1s, this is the same as counting the subarrays that contain exactly `goal` ones.

**Example:** `nums = [1, 0, 1, 0, 1]`, `goal = 2`

- `[1, 0, 1]` (indices 0 to 2) ✅
- `[1, 0, 1, 0]` (indices 0 to 3) ✅
- `[0, 1, 0, 1]` (indices 1 to 4) ✅
- `[1, 0, 1]` (indices 2 to 4) ✅

Output: `4`

The tricky part is the zeros: adding one changes a subarray's boundaries without changing its sum, so many different subarrays can share the same set of ones.

---

## Step 1: Brute Force

Pick every start `i` and every end `j`, then add up the elements in between.

```java
class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            for (int j = i; j < nums.length; j++) {
                int sum = 0;
                for (int x = i; x <= j; x++) {
                    sum += nums[x];
                }
                if (sum == goal) count++;
            }
        }
        return count;
    }
}
```

**Time: O(n³)**. There are O(n²) (start, end) pairs, and each one re-adds up to n elements.
**Space: O(1)**. Only a few integer variables.

The obvious first fix is to drop the inner `x` loop. Moving the end from `j` to `j + 1` only adds `nums[j + 1]`, so one running sum per start is enough:

```java
class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            int sum = 0;
            for (int j = i; j < nums.length; j++) {
                sum += nums[j];
                if (sum == goal) count++;
            }
        }
        return count;
    }
}
```

**Time: O(n²)**, **Space: O(1)**. This is the "Better" tier, but it still visits every (start, end) pair one at a time.

---

## Step 2: Thinking Toward an Optimized Approach

The O(n²) version treats each start as a fresh problem. But the sums for neighbouring starts differ by a single element, so almost all of that work is repeated.

The way out is to describe a subarray as a **difference of two prefix sums**. The sum of the elements from `i + 1` through `j` is `prefix[j] - prefix[i]`. So a subarray ending at `j` has sum `goal` exactly when some earlier prefix equals `prefix[j] - goal`.

This changes the question from "which starting points work?" to **"how many earlier prefixes had this particular value?"** A hash map from prefix value to frequency answers that in O(1) on average. One sweep from left to right is then enough, with each lookup counting every valid start for the current end at once.

**Frequencies matter here, not just presence.** A `0` leaves the prefix sum unchanged, so the same value shows up several times, and each occurrence marks a different starting point.

Two details follow from the reasoning. A subarray that begins at index 0 subtracts an empty prefix, so sum `0` must be recorded once before the loop. And the lookup must come *before* inserting the current prefix, otherwise with `goal = 0` the current prefix would match itself and count an empty subarray.

---

## My Optimized Solution

```java
class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        int prefixSum = 0;
        HashMap<Integer, Integer> map = new HashMap<>();
        map.put(0, 1);
        int ans = 0;
        for(int i = 0;i < nums.length;i++)
        {
            prefixSum += nums[i];
            if(map.containsKey(prefixSum - goal))
                ans += map.get(prefixSum - goal);
            map.put(prefixSum, map.getOrDefault(prefixSum, 0)+1);
        }
        return ans;
    }
}
```

### Walking through the logic

1. **`prefixSum`** is the running total, which here is the number of ones seen so far. **`map`** records how many times each total has appeared.
2. **`map.put(0, 1)`** seeds the empty prefix, so subarrays starting at index 0 are counted.
3. **`prefixSum += nums[i]`** extends the total to cover `nums[0..i]`.
4. **`map.containsKey(prefixSum - goal)`** asks whether some earlier prefix can be cut off to leave a sum of exactly `goal`.
5. **`ans += map.get(prefixSum - goal)`** adds one subarray for *each* time that prefix value occurred.
6. **`map.put(prefixSum, map.getOrDefault(prefixSum, 0)+1)`** records the current prefix for later positions, after the lookup.

**Trace on `nums = [1, 0, 1, 0, 1]`, `goal = 2`:**

| i | nums[i] | prefixSum | look up (prefixSum − goal) | found? | ans | map after |
|---|---------|-----------|----------------------------|--------|-----|-----------|
| – | – | 0 | – | – | 0 | {0:1} |
| 0 | 1 | 1 | -1 | no | 0 | {0:1, 1:1} |
| 1 | 0 | 1 | -1 | no | 0 | {0:1, 1:2} |
| 2 | 1 | 2 | 0 | yes (×1) | 1 | {0:1, 1:2, 2:1} |
| 3 | 0 | 2 | 0 | yes (×1) | 2 | {0:1, 1:2, 2:2} |
| 4 | 1 | 3 | 1 | yes (×2) | 4 | {0:1, 1:2, 2:2, 3:1} |

Result: `4` ✅

> **Note (no change made to the code):** A local file would need `import java.util.*;` for `HashMap`, which LeetCode adds automatically. Overflow is not a risk under this problem's constraints (`n ≤ 3·10⁴`): the largest possible answer, from an all-zero array with `goal = 0`, is `n(n+1)/2 = 450,015,000`, which fits in an `int`.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (re-sum every subarray) | O(n³) | O(1) | Recomputes overlapping sums |
| Better (running sum per start) | O(n²) | O(1) | Reuses the sum, still checks every pair |
| **Prefix Sum + HashMap (mine)** | **O(n)** average | **O(n)** | One pass; also works with negative numbers |
| Sliding Window, atMost(goal) − atMost(goal − 1) | O(n) | O(1) | Best space; relies on non-negative elements |

---

## A Small Thing Worth Noting

Because `nums` has no negative values, this problem also allows a sliding window. A window can't count "sum **exactly** `goal`" directly: when zeros sit at the left edge, several starts are valid and one pointer can't represent them all. But it can count "sum **at most** `goal`", since extending a window never lowers its sum and shrinking it never raises it. For each right end, after shrinking until the sum is at most `goal`, the number of valid subarrays ending there is `right - left + 1`.

Then **exactly(goal) = atMost(goal) − atMost(goal − 1)**, with `atMost` of a negative value defined as 0 (needed when `goal = 0`). Two passes, still O(n) time, and O(1) space.

A recognition rule: **"count subarrays with exactly K" + a condition that only grows as the window grows → consider atMost(K) − atMost(K − 1).** Related problems: LC 1248 (Count Number of Nice Subarrays), which becomes this one if odd numbers are mapped to 1 and even numbers to 0, and LC 992 (Subarrays with K Different Integers).
