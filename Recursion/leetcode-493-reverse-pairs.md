# Reverse Pairs - LeetCode 493

## The Problem

Given an integer array `nums`, count the pairs `(i, j)` with `i < j` and `nums[i] > 2 * nums[j]`.

**Example:** `nums = [1, 3, 2, 3, 1]`

- `(3, 1)` using indices 1 and 4: `3 > 2` ✅
- `(3, 1)` using indices 3 and 4: `3 > 2` ✅
- `(3, 2)`: `3 > 4` is false ❌

Output: `2`

The tricky part is that the condition compares against **twice** the value, and values span the whole `int` range, so `2 * nums[j]` can overflow.

---

## Step 1: Brute Force

Check every pair, doing the arithmetic in `long`.

```java
class Solution {
    public int reversePairs(int[] nums) {
        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if ((long) nums[i] > 2L * nums[j]) count++;
            }
        }
        return count;
    }
}
```

**Time: O(n²)**, since there are n(n−1)/2 pairs.
**Space: O(1)**.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force treats every pair as unrelated. But split the array into halves, and each pair is **inside the left half**, **inside the right half**, or **across** them. The first two are smaller copies of the same problem.

For a cross pair, `i < j` is automatic, so the order **within** each half no longer matters. That means both halves can be **sorted**. Then, if a left element exceeds twice the first `j` right elements, the next (larger or equal) left element exceeds twice those same `j` elements too. The **right pointer never moves backwards**, so all cross pairs are counted in one linear sweep.

The difference from counting ordinary inversions is important. There, the comparison that decides the merge order is the same one that decides what to count. Here they differ: merging asks `a < b`, counting asks `a > 2b`. A single pointer walk cannot serve both, so **count first, then merge**, as two separate passes over the same sorted halves.

---

## My Optimized Solution

```java
class Solution {
    public int reversePairs(int[] nums) {
        return mergesort(nums, 0, nums.length - 1, 0);
    }
    int mergesort(int[] nums, int low, int high, int count)
    {
        if(low < high)
        {
            int mid = low + (high - low)/2;
            count += mergesort(nums, low, mid, 0);
            count += mergesort(nums, mid+1, high, 0);
            count += merge(nums, low, high);
            return count;
        }
        return count;
    }
    int merge(int[] nums, int low, int high)
    {
        int count = 0;
        int mid = low + (high-low)/2;
        int arr1[] = new int[mid - low + 1];
        int arr2[] = new int[high - mid];
        for(int i = low;i <= mid;i++)
            arr1[i - low] = nums[i];
        for(int i = mid+1;i <= high;i++)
            arr2[i - mid - 1] = nums[i];
        int i = 0, j = 0, k = low;
        for(i = 0;i < arr1.length;i++)
        {
            while(j < arr2.length && (long)arr1[i] > (long)2*arr2[j])
                j++;
            count += j;
        }
        i = 0; j = 0; k = low;
        while(i < arr1.length && j < arr2.length)
        {
            if(arr1[i] < arr2[j])
                nums[k++] = arr1[i++];
            else
                nums[k++] = arr2[j++];
        }
        while(i < arr1.length)
            nums[k++] = arr1[i++];
        while(j < arr2.length)
            nums[k++] = arr2[j++];
        return count;
    }
}
```

### Walking through the logic

1. **`mergesort`** returns the number of reverse pairs in `nums[low..high]` and leaves that range sorted.
2. **The two recursive calls** count pairs inside each half.
3. **`arr1` and `arr2`** are copies of the two sorted halves.
4. **The counting loop** advances `j` while `arr1[i] > 2 * arr2[j]`. The casts make the multiplication happen in `long`.
5. **`count += j`** adds how many right elements the current left element beats. `j` is never reset between values of `i`.
6. **The reset `i = 0; j = 0; k = low`** starts an ordinary merge, which restores sorted order for the parent call.

**Trace on `[1, 3, 2, 3, 1]`:**

| Halves | Pairs counted | Added | Total | Merged |
|---|---|---|---|---|
| `[1]` + `[3]` | none | 0 | 0 | `[1, 3]` |
| `[1, 3]` + `[2]` | none | 0 | 0 | `[1, 2, 3]` |
| `[3]` + `[1]` | `(3,1)` | 1 | 1 | `[1, 3]` |
| `[1, 2, 3]` + `[1, 3]` | `(3,1)` | 1 | 2 | `[1, 1, 2, 3, 3]` |

Result: `2` ✅

> **Note (no change made to the code):** The `int` count is safe under this problem's limit of 5·10⁴ elements, since the maximum is about 1.25·10⁹. The `count` parameter is always passed as `0`, so it could be a local variable. The method sorts the caller's array in place.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all pairs) | O(n²) | O(1) | Checks one pair at a time |
| **Merge Sort with counting pass (mine)** | **O(n log n)** | **O(n)** | Two linear passes per merge |

The counting loop has a nested `while`, but `j` only moves forward, so each merge is still linear. Space is O(n) for temporary arrays plus O(log n) for recursion.

---

## A Small Thing Worth Noting

The counting pass works for any condition that is **monotonic over sorted halves**: once a right element qualifies for some left element, it qualifies for every larger one. So the same skeleton handles `nums[i] > c * nums[j]` for a positive constant `c`, or `nums[i] > nums[j] + d`. LC 327 (Count of Range Sum) applies the idea to prefix sums, with two forward-only pointers.

The casts matter too. With `nums[j]` near `Integer.MAX_VALUE`, `2 * nums[j]` in `int` wraps to a negative number and reports pairs that do not exist.
