# Maximum Product Subarray - LeetCode 152

## The Problem

You're given an integer array `nums`. Find the **contiguous, non-empty** subarray with the largest product and return that product.

**Example:** `nums = [2, -5, -2, -4, 3]`

- `[-2, -4, 3]` gives 24 ✅
- `[2, -5, -2]` gives 20 ❌

Output: `24`

The tricky part is that a very negative product can become the largest one after one more negative number, and a zero wipes everything out.

---

## Step 1: Brute Force

Take every start and keep multiplying forward.

```java
class Solution {
    public int maxProduct(int[] nums) {
        int max = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            int prod = 1;
            for (int j = i; j < nums.length; j++) {
                prod *= nums[j];
                max = Math.max(max, prod);
            }
        }
        return max;
    }
}
```

**Time: O(n²)**. Every (start, end) pair is visited once.
**Space: O(1)**.

---

## Step 2: Thinking Toward an Optimized Approach

Brute force treats all subarrays as equally promising. Signs tell us they aren't.

First, **zeros split the array**. No subarray with a non-zero product crosses a zero, so each zero-free segment can be solved on its own (and 0 itself remains a possible answer).

Inside a zero-free segment of integers, extending a subarray never shrinks its absolute value. So we want it as long as possible, with a positive sign. With an **even** number of negatives, the whole segment is the answer. With an **odd** number, one negative must be left out, so we cut either at the first negative or at the last one. One choice keeps a **suffix** of the segment and the other keeps a **prefix**. (A segment that is a single negative number is already its own prefix.)

So the best product is always a **prefix or a suffix** of some segment. We only need running products from both ends, restarting at 1 after each zero. The order of the two sweeps doesn't matter, so both can run in one loop.

---

## My Optimized Solution

```java
class Solution {
    public int maxProduct(int[] nums) {
        int prefixProd = 1, suffixProd = 1;
        int max = Integer.MIN_VALUE;
        int n = nums.length;
        for(int i = 0;i < n;i++)
        {
            prefixProd *= nums[i];
            suffixProd *= nums[n-1-i];
            max = Math.max(max, prefixProd);
            max = Math.max(max, suffixProd);
            if(prefixProd == 0)
                prefixProd = 1;
            if(suffixProd == 0)
                suffixProd = 1;
        }
        return max;
    }
}
```

### Walking through the logic

1. **`prefixProd`** grows from the left and **`suffixProd`** from the right.
2. **`nums[n-1-i]`** is the mirror index, which lets one loop cover both directions.
3. **`Math.max`** checks both products at every step, so a zero is considered before it is cleared.
4. **`if(... == 0) ... = 1`** starts a new segment after a zero.

**Trace on `nums = [2, -5, -2, -4, 3]`:**

| i | nums[i] | nums[n-1-i] | prefixProd | suffixProd | max |
|---|---------|-------------|------------|------------|-----|
| 0 | 2 | 3 | 2 | 3 | 3 |
| 1 | -5 | -4 | -10 | -12 | 3 |
| 2 | -2 | -2 | 20 | 24 | 24 |
| 3 | -4 | -5 | -80 | -120 | 24 |
| 4 | 3 | 2 | -240 | -240 | 24 |

Result: `24` ✅

> **Note (no change made to the code):** The running products are `int`. This is safe only while every prefix and suffix product of each zero-free segment fits in 32 bits, which depends on the problem's constraints. For unrestricted input the multiplication can overflow silently.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force | O(n²) | O(1) | Tries every subarray |
| DP (track max and min) | O(n) | O(1) | Carries the most negative product too |
| **Prefix and Suffix Products (mine)** | **O(n)** | **O(1)** | Same bounds as DP, relies on the sign argument |

---

## A Small Thing Worth Noting

The prefix/suffix argument depends on the elements being **integers**: a non-zero integer has absolute value at least 1, so a longer product is never smaller in size. With fractions this breaks. For `[0.5, 3, 0.5]` the best subarray is `[3]`, which is neither a prefix nor a suffix.

The DP version doesn't need that property. It keeps both the largest and smallest product ending at each index, and a negative number swaps their roles.
