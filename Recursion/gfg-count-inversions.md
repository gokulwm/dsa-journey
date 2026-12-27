# Count Inversions - GeeksforGeeks

## The Problem

Given an array `arr`, count the pairs `(i, j)` with `i < j` and `arr[i] > arr[j]`. Each such pair is an **inversion**: two elements in the wrong order relative to each other. A sorted array has none.

**Example:** `arr = [2, 4, 1, 3, 5]`

- `(2, 1)` ✅
- `(4, 1)` ✅
- `(4, 3)` ✅

Output: `3`

The tricky part is that there can be about `n²/2` inversions, so anything faster than O(n²) must count them **in groups**, not one at a time.

---

## Step 1: Brute Force

Check every pair.

```java
class Solution {
    public int inversionCount(int arr[]) {
        int count = 0;
        for (int i = 0; i < arr.length; i++) {
            for (int j = i + 1; j < arr.length; j++) {
                if (arr[i] > arr[j]) count++;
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

The brute force learns one fact per comparison and forgets the rest. If `a > b` and we also knew that everything after `a` in some group was at least `a`, one comparison would settle **all** those pairs together. That knowledge is exactly what **sorted order** gives.

Split the array into halves. Every inversion is in exactly one place: **inside the left half**, **inside the right half**, or **across** them (larger element on the left, smaller on the right). The first two are the same problem on smaller arrays.

For cross inversions, the order *within* each half no longer matters: a pair is inverted based only on which side each element came from and their values. So each half can be safely **sorted after its own inversions are counted**.

Now merge the sorted halves. When the front of the right half is **strictly smaller** than the front of the left half, it is also smaller than **everything remaining** in the left half. Add that remaining length in one step. Equal elements are not inversions, so on a tie the left element is taken first.

The counting comes for free inside merge sort.

---

## My Optimized Solution

```java
class Solution {
    public int inversionCount(int arr[]) {
        return mergesort(arr, 0, arr.length - 1, 0);
        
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
        while(i < arr1.length && j < arr2.length)
        {
            if(arr1[i] <= arr2[j])
                nums[k++] = arr1[i++];
            else
            {
                count += arr1.length - i;
                nums[k++] = arr2[j++];
            }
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

1. **`mergesort`** returns the number of inversions in `nums[low..high]` and leaves that range sorted.
2. **`low < high`** fails for a single element, which has no inversions.
3. **The two recursive calls** count inversions inside each half.
4. **`merge`** copies the halves into `arr1` and `arr2`, then writes them back in order.
5. **`arr1[i] <= arr2[j]`** takes the left element on ties, so equal values are not counted.
6. **`count += arr1.length - i`** counts every remaining left element against `arr2[j]` at once.
7. **The two trailing loops** copy leftovers. They add nothing, as those pairs were already counted or are in order.

**Trace on `[2, 4, 1, 3, 5]`:**

| Merge | Cross pairs found | Added | Total | Result |
|---|---|---|---|---|
| `[2]` + `[4]` | none | 0 | 0 | `[2, 4]` |
| `[2, 4]` + `[1]` | `(2,1)`, `(4,1)` | 2 | 2 | `[1, 2, 4]` |
| `[3]` + `[5]` | none | 0 | 2 | `[3, 5]` |
| `[1, 2, 4]` + `[3, 5]` | `(4,3)` | 1 | 3 | `[1, 2, 3, 4, 5]` |

Result: `3` ✅

> **Note (no change made to the code):** The count is an `int`. A strictly decreasing array of length `n` has n(n−1)/2 inversions, which overflows once `n` reaches 65,537; use `long` if the constraints and signature allow. The `count` parameter is always passed as `0`, so it could be a local variable. The method also sorts the caller's array in place.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all pairs) | O(n²) | O(1) | Counts one pair at a time |
| **Merge Sort counting (mine)** | **O(n log n)** | **O(n)** | Counts in groups; reorders the input |

Each of the O(log n) levels does O(n) merging work. Space is O(n) for the temporary arrays plus O(log n) for recursion.

---

## A Small Thing Worth Noting

The inversion count equals the **minimum number of adjacent swaps** needed to sort the array. Each adjacent swap of an out-of-order pair removes exactly one inversion, and a sorted array has zero. So this is also the number of swaps bubble sort performs, computed without performing them.

**Recognition rule:** "count pairs `i < j` satisfying an order condition" → think merge sort, or a Fenwick tree (BIT) over compressed values, which is also O(n log n). A close variation is Reverse Pairs (LC 493), where the condition is `nums[i] > 2 * nums[j]`; there the counting needs its own pass before merging.
