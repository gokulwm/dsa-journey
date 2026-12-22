# Subsets II - LeetCode 90

## The Problem

You're given an integer array `nums` that **may contain repeats**. Return every unique subset. The empty set counts, and order inside a subset doesn't matter.

**Example:** `nums = [1, 2, 2]`

- `[]`, `[1]`, `[2]` ✅
- `[1, 2]`, `[2, 2]` ✅
- `[1, 2, 2]` ✅

Output: `[[], [1], [1,2], [1,2,2], [2], [2,2]]` (in any order)

The tricky part is that the two `2`s are different positions but the same value, so picking "only the first" and "only the second" gives the same subset.

---

## Step 1: Brute Force

Generate all 2ⁿ subsets with take / skip, and let a set drop the repeats. The array is sorted first so that equal subsets are written in the same order.

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        Set<List<Integer>> seen = new HashSet<>();
        build(0, nums, new ArrayList<>(), seen);
        return new ArrayList<>(seen);
    }
    void build(int idx, int[] arr, List<Integer> list, Set<List<Integer>> seen) {
        if (idx == arr.length) {
            seen.add(new ArrayList<>(list));
            return;
        }
        list.add(arr[idx]);
        build(idx + 1, arr, list, seen);
        list.remove(list.size() - 1);
        build(idx + 1, arr, list, seen);
    }
}
```

**Time: O(n · 2ⁿ)**. There are 2ⁿ leaves, and each subset costs up to O(n) to copy and hash.
**Space: O(n)** for the recursion and current list, plus the set of results.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force builds duplicates and then throws them away. With `k` copies of one value, it explores 2ᵏ ways of choosing among them, but only `k + 1` are different: take none, one, two, and so on up to `k`.

So the question at a block of equal values is not **which** copies to take, only **how many**. **Sorting** puts the copies next to each other. Then the rule is: the take branch moves to the very next element, while the skip branch **jumps past every copy** of the current value. Once you decline a `2`, you decline all the remaining `2`s.

Every path now ends in a different subset, so no set is needed.

---

## My Optimized Solution

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums); //as subsets are not to be in same order, we are sorting it, subsequence has to be in same order
        List<List<Integer>> ans = new ArrayList<>();
        backTrack(0, nums, new ArrayList<Integer>(), ans);
        return ans;
    }
    void backTrack(int idx, int[] arr, List<Integer> list, List<List<Integer>> ans)
    {
        if(idx >= arr.length)
        {
            ans.add(new ArrayList<>(list));
            return;
        }
        list.add(arr[idx]);
        backTrack(idx + 1, arr, list, ans);
        list.remove(list.size() - 1);
        int cur = arr[idx];
        for(idx = idx + 1; idx < arr.length && cur == arr[idx];idx++){}
        backTrack(idx, arr, list, ans);
    }
}
```

### Walking through the logic

1. **`Arrays.sort(nums)`** groups equal values. Reordering is safe because a subset, unlike a subsequence, has no required order.
2. **`if(idx >= arr.length)`** means every value has been decided, so a copy of `list` is recorded.
3. **`list.add(arr[idx])`** and **`backTrack(idx + 1, ...)`** explore taking this element.
4. **`list.remove(list.size() - 1)`** undoes the choice.
5. **The empty `for` loop** moves `idx` past all copies of **`cur`**.
6. **`backTrack(idx, ...)`** explores taking no further copy of `cur`.

**Trace on `nums = [1, 2, 2]`:**

| Decision path | Recorded |
|---------------|----------|
| take 1, take 2, take 2 | `[1,2,2]` |
| take 1, take 2, skip 2 | `[1,2]` |
| take 1, skip all 2s | `[1]` |
| skip 1, take 2, take 2 | `[2,2]` |
| skip 1, take 2, skip 2 | `[2]` |
| skip 1, skip all 2s | `[]` |

Result: `[[1,2,2], [1,2], [1], [2,2], [2], []]` ✅ (6 leaves instead of 8)

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all subsets, then dedupe) | O(n · 2ⁿ) | O(n) + results | Builds repeats, then discards them |
| **Sort + skip duplicates (mine)** | **O(n · 2ⁿ)** worst case | **O(n)** | Each unique subset generated once |

Space for your solution excludes the returned results. The worst case is when all values are distinct. When all values are equal, there are only `n + 1` subsets.

---

## A Small Thing Worth Noting

The number of unique subsets is the product of **(frequency + 1)** over the distinct values. For `[1, 2, 2]` that is (1 + 1) × (2 + 1) = 6, which matches the trace. It is a quick way to check your output size.

This is the same duplicate-skipping step as LC 40 (Combination Sum II). The difference is only what gets recorded: LC 40 records paths that hit the target, while this problem records every leaf.
