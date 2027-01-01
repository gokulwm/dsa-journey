# Maximum Subarray - LeetCode 53

## The Problem

You're given an integer array `nums`. Find the **contiguous, non-empty** subarray with the largest sum and return that sum.

**Example:** `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

- `[4, -1, 2, 1]` sums to 6 ✅
- `[4]` sums to 4, which is smaller ❌

Output: `6`

The tricky part is that a negative element can still belong to the best subarray, as `-1` does here.

---

## Step 1: Brute Force

Try every start and end, and add up each subarray.

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int ans = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            for (int j = i; j < nums.length; j++) {
                int sum = 0;
                for (int x = i; x <= j; x++) sum += nums[x];
                ans = Math.max(ans, sum);
            }
        }
        return ans;
    }
}
```

**Time: O(n³)**. O(n²) subarrays, each taking up to n additions.
**Space: O(1)**.

The obvious first fix is to extend the previous sum instead of rebuilding it.

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int ans = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            int sum = 0;
            for (int j = i; j < nums.length; j++) {
                sum += nums[j];
                ans = Math.max(ans, sum);
            }
        }
        return ans;
    }
}
```

**Time: O(n²)**. **Space: O(1)**.

---

## Step 2: Thinking Toward an Optimized Approach

The O(n²) version tries every starting point, but most of them can be ruled out.

Suppose the running sum from some start becomes **negative** at index `j`. Any subarray that continues past `j` from that start carries this negative total with it. Dropping it and starting at `j + 1` always gives a larger sum.

What about starting somewhere in the middle of that stretch? The running sum stayed non-negative before `j`, so the part we would skip was helping, not hurting. A later start inside the stretch can't do better than the original one. So **every start in the stretch is finished**, and we can jump past all of them.

In short: **don't carry a negative sum into the future.**

One detail falls out of this. The answer must be recorded **before** the reset, so that an all-negative array returns its largest element instead of 0.

---

## My Optimized Solution

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int ans = Integer.MIN_VALUE;
        int sum = 0;
        for(int i = 0;i < nums.length;i++)
        {
            sum += nums[i];
            ans = Math.max(ans, sum);
            if(sum < 0)
                sum = 0;
        }
        return ans;
    }
}
```

### Walking through the logic

1. **`sum`** is the total of the current subarray and **`ans`** is the best total seen.
2. **`sum += nums[i]`** extends the current subarray.
3. **`ans = Math.max(ans, sum)`** records it while it is still intact.
4. **`if(sum < 0) sum = 0`** discards a stretch that would only drag down what follows.

**Trace on `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`:**

| i | nums[i] | sum after adding | ans | reset? |
|---|---------|------------------|-----|--------|
| 0 | -2 | -2 | -2 | yes |
| 1 | 1 | 1 | 1 | no |
| 2 | -3 | -2 | 1 | yes |
| 3 | 4 | 4 | 4 | no |
| 4 | -1 | 3 | 4 | no |
| 5 | 2 | 5 | 5 | no |
| 6 | 1 | 6 | 6 | no |
| 7 | -5 | 1 | 6 | no |
| 8 | 4 | 5 | 6 | no |

Result: `6` ✅

> **Note (no change made to the code):** `Integer.MIN_VALUE` is safe here because the array is non-empty, so `ans` is overwritten in the first iteration. Under LeetCode's limits (up to 10⁵ elements, each at most 10⁴ in magnitude) the sum stays within `int`.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force | O(n³) | O(1) | Re-adds every subarray |
| Better (running sum) | O(n²) | O(1) | Still tries every start |
| **Kadane's Algorithm (mine)** | **O(n)** | **O(1)** | One pass |

---

## A Small Thing Worth Noting

Kadane's algorithm is a small dynamic program. Let `best(i)` be the largest sum of a subarray **ending at** `i`. Then `best(i) = max(nums[i], best(i-1) + nums[i])`: either start fresh or extend. The answer is the largest `best(i)`. Since only the previous value is needed, the DP table shrinks to one variable.

To return the subarray itself, remember a tentative start index at each reset, and save the start and end whenever `ans` improves.
