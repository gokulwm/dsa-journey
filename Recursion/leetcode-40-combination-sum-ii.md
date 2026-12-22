# Combination Sum II - LeetCode 40

## The Problem

You're given an array `candidates` of positive integers, **possibly with repeats**, and a `target`. Return every unique combination that adds up to `target`, where each **position** in the array is used at most once.

**Example:** `candidates = [10, 1, 2, 7, 6, 1, 5]`, `target = 8`

- `[1, 1, 6]` ✅ (the two 1s are separate elements)
- `[1, 2, 5]` ✅
- `[1, 7]` ✅
- `[2, 6]` ✅

Output: `[[1,1,6], [1,2,5], [1,7], [2,6]]`

The tricky part is that equal values may appear together inside one combination, but the same combination must not be reported twice just because it used the other `1`.

---

## Step 1: Brute Force

Try take and skip on every element, then let a set remove the repeated combinations.

```java
class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        Set<List<Integer>> seen = new HashSet<>();
        build(candidates, target, 0, new ArrayList<>(), seen);
        return new ArrayList<>(seen);
    }
    void build(int[] nums, int k, int idx, List<Integer> list, Set<List<Integer>> seen) {
        if (idx == nums.length) {
            if (k == 0) seen.add(new ArrayList<>(list));
            return;
        }
        list.add(nums[idx]);
        build(nums, k - nums[idx], idx + 1, list, seen);
        list.remove(list.size() - 1);
        build(nums, k, idx + 1, list, seen);
    }
}
```

**Time: O(2ⁿ · n)**. There are 2ⁿ subsets, and each match costs up to O(n) to copy and hash.
**Space: O(n)** for the recursion and current list, plus the set of results.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force treats the two `1`s as different choices. "Take the first, skip the second" and "skip the first, take the second" lead to **identical** futures, so the second one is pure repeated work.

First, **sort**, so equal values sit next to each other. Then change what "skip" means. Skipping a value should mean **skipping every remaining copy of it**. If we decide not to take this `1` here, we don't get to take the next `1` instead.

Taking still moves forward by one, so `[1, 1, 6]` remains reachable: take, take, and so on. For a block of equal values, the only possible decisions are now "take the first 0, 1, 2, ... copies," and each count happens exactly once.

Sorting also gives a cheap test: if the current value exceeds the remaining target, it cannot be taken.

---

## My Optimized Solution

```java
class Solution {
    List<List<Integer>> ans = new ArrayList<>();
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        backTrack(candidates, target, 0, new ArrayList<Integer>());
        return ans;
    }
    void backTrack(int[] nums, int target, int idx, List<Integer> list)
    {
        if(target == 0)
        {
            ans.add(new ArrayList<>(list));
            return;
        }
        if(nums.length <= idx)
            return;
        if(nums[idx] <= target)
        {
            list.add(nums[idx]);
            backTrack(nums, target - nums[idx], idx + 1, list);
            list.remove(list.size() - 1);
        }
        int cur = nums[idx];
        for(idx = idx + 1;idx < nums.length && nums[idx] == cur ;idx++){}
        backTrack(nums, target, idx, list);
    }
}
```

### Walking through the logic

1. **`Arrays.sort(candidates)`** groups equal values together.
2. **`if(target == 0)`** records a copy of the current list.
3. **`if(nums.length <= idx)`** stops when nothing is left to decide.
4. **`if(nums[idx] <= target)`** takes the element only if it fits, then recurses with **`idx + 1`** so that position is not reused.
5. **`list.remove(list.size() - 1)`** undoes the choice.
6. **The empty `for` loop** advances `idx` past every copy of **`cur`**.
7. **`backTrack(nums, target, idx, list)`** explores the combinations with no further copy of `cur`.

**Trace on sorted `[1, 1, 2, 5, 6, 7, 10]`, `target = 8` (key steps):**

| list | idx | target | What happens |
|------|-----|--------|--------------|
| [] | 0 | 8 | take the first 1 |
| [1] | 1 | 7 | take the second 1 |
| [1,1] | 2 | 6 | later reaches 6, record `[1,1,6]` |
| [1] | 2 | 7 | second 1 skipped; finds `[1,2,5]` and `[1,7]` |
| [] | 2 | 8 | **both** 1s skipped; finds `[2,6]` |

Result: `[[1,1,6], [1,2,5], [1,7], [2,6]]` ✅


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all subsets, then dedupe) | O(2ⁿ · n) | O(n) + results | Explores identical branches |
| **Sort + skip duplicates (mine)** | **O(2ⁿ · n)** worst case | **O(n)** | No duplicate combinations generated |
| Same, returning early when too large | O(2ⁿ · n) worst case | O(n) | Fewer wasted calls |

Space for the last two excludes the returned results. The sort adds O(n log n), which the search dominates.

---

## A Small Thing Worth Noting

The duplicate rule is: **equal values may be taken at different depths of one path, but never as alternative choices for the same slot.**

To stop early in the version above, add this after the `nums.length <= idx` check:

```java
if (nums[idx] > target)
    return;
```

The same sort-then-skip idea solves LC 90 (Subsets II). It also appears in LC 47 (Permutations II), where a `used[]` array is needed as well.
