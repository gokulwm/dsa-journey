# Combination Sum - LeetCode 39

## The Problem

You're given an array `nums` of **distinct** positive integers and a `target`. Return every unique combination of elements that adds up to `target`. The same element may be used **any number of times**, and order doesn't matter: `[2,2,3]` and `[3,2,2]` are the same combination.

**Example:** `nums = [2, 3, 6, 7]`, `target = 7`

- `[2, 2, 3]` sums to 7 ✅
- `[7]` sums to 7 ✅

Output: `[[2,2,3], [7]]`

The tricky part is allowing unlimited reuse while never producing the same combination twice in a different order.

---

## Step 1: Brute Force

Try every element at every step, which builds every **ordered sequence** reaching the target. Then sort each sequence and let a set remove the reorderings.

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] nums, int target) {
        Set<List<Integer>> seen = new HashSet<>();
        build(nums, target, new ArrayList<>(), seen);
        return new ArrayList<>(seen);
    }
    void build(int[] nums, int k, List<Integer> seq, Set<List<Integer>> seen) {
        if (k == 0) {
            List<Integer> copy = new ArrayList<>(seq);
            Collections.sort(copy);
            seen.add(copy);
            return;
        }
        for (int x : nums) {
            if (x > k) continue;
            seq.add(x);
            build(nums, k - x, seq, seen);
            seq.remove(seq.size() - 1);
        }
    }
}
```

Let `n` be the number of elements, `T` the target, `m` the smallest element and `d = T/m`, the longest possible combination.

**Time: O(nᵈ · d log d)**. Each call branches up to `n` ways, to a depth of at most `d`, and each completed sequence is copied and sorted.
**Space: O(d)** for the recursion, plus the set of results.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force does its work first and removes duplicates afterwards. It builds `[2,2,3]`, `[2,3,2]` and `[3,2,2]` separately, only to discover they are one answer.

The fix is to **make duplicates impossible to generate**. Pick an order over the elements and never go backwards. At each index there are just two decisions: **use this element again**, or **move on for good**. Every combination then corresponds to exactly one path, described by how many times each element was taken.

Reuse falls out naturally: taking an element keeps the index where it is, and skipping it advances the index. Both branches make progress, because one shrinks the remaining target and the other shrinks the set of elements.

Two details follow. Since all elements are positive, a negative remainder can never recover, so that branch is cut. And since one list is shared by all calls, each addition must be undone, and a successful list must be **copied** before it is stored.

---

## My Optimized Solution

```java
class Solution {
    List<List<Integer>> res;
    public List<List<Integer>> combinationSum(int[] nums, int target) {
        res = new ArrayList<>();
        recurse(nums, 0, target, new ArrayList<Integer>());
        return res;
    }
    void recurse(int[] nums, int idx, int k, List<Integer> set)
    {
        if(k == 0)
        {
            res.add(new ArrayList<>(set));
            return;
        }
        if(k < 0)
            return;
        if(nums.length == idx)
        {
            if(k == 0)
                res.add(new ArrayList<>(set));
            return;
        }
        set.add(nums[idx]);
        recurse(nums, idx, k - nums[idx], set);
        set.remove(set.size() - 1);
        recurse(nums, idx + 1, k, set);
    }
}
```

### Walking through the logic

1. **`res`** collects the answers. **`k`** is the amount still needed, and **`set`** is the combination being built.
2. **`if(k == 0)`** records a copy, `new ArrayList<>(set)`. Storing `set` itself would leave every answer pointing to one list that ends up empty.
3. **`if(k < 0)`** abandons an overshoot.
4. **`if(nums.length == idx)`** stops when no elements remain.
5. **`recurse(nums, idx, k - nums[idx], set)`** takes the element and stays at `idx`, which allows reuse.
6. **`set.remove(set.size() - 1)`** restores the list.
7. **`recurse(nums, idx + 1, k, set)`** gives up this element permanently, which prevents reordered duplicates.

**Trace on `nums = [2, 3, 6, 7]`, `target = 7` (key steps):**

| set | idx | k | What happens |
|-----|-----|---|--------------|
| [] | 0 | 7 | take 2 |
| [2,2,2] | 0 | 1 | taking 2 again gives k = −1, cut |
| [2,2] | 1 | 3 | take 3 |
| [2,2,3] | 1 | 0 | record `[2,2,3]` |
| [] | 1 | 7 | 2 is no longer allowed; no hit using 3 |
| [] | 3 | 7 | take 7 |
| [7] | 3 | 0 | record `[7]` |

Result: `[[2,2,3], [7]]` ✅

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all sequences, then dedupe) | O(nᵈ · d log d) | O(d) + results | Generates every reordering |
| **Take / skip backtracking (mine)** | **O(2ᵈ⁺ⁿ · d)** (upper bound) | **O(d + n)** | No duplicates generated |
| Sorted loop with early `break` | O(2ᵈ⁺ⁿ · d) (upper bound) | O(d + n) | Same bound, fewer wasted calls |

Space for the last two excludes the returned results. The `+ n` is there because skip calls also occupy stack frames.

---

## A Small Thing Worth Noting

The recursive call's index **is** the reuse rule:

- `idx` after taking: unlimited reuse (this problem).
- `idx + 1` after taking: each position used at most once (the base of LC 40, which also needs duplicate skipping).
- Restarting from index 0: order matters, so you count sequences rather than combinations.

The one refinement available is to sort `nums` and loop over the choices, stopping at the first element larger than `k`. Sorted order guarantees every later element is too large as well, so those calls are never made:

```java
// after Arrays.sort(nums)
for (int i = idx; i < nums.length && nums[i] <= k; i++) {
    set.add(nums[i]);
    recurse(nums, i, k - nums[i], set);
    set.remove(set.size() - 1);
}
```
