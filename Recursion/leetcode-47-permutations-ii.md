# Permutations II - LeetCode 47

## The Problem

You're given an array `nums` that **may contain repeats**. Return every unique permutation.

**Example:** `nums = [1, 1, 2]`

- `[1,1,2]` ✅
- `[1,2,1]` ✅
- `[2,1,1]` ✅

Output: `[[1,1,2], [1,2,1], [2,1,1]]` (in any order)

The tricky part is that swapping the two `1`s gives a different arrangement of positions but the same list of values.

---

## Step 1: Brute Force

Build all `n!` arrangements of positions, using a `used` array, and let a set remove the repeats.

```java
class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        Set<List<Integer>> seen = new HashSet<>();
        build(nums, new boolean[nums.length], new ArrayList<>(), seen);
        return new ArrayList<>(seen);
    }
    void build(int[] nums, boolean[] used, List<Integer> list, Set<List<Integer>> seen) {
        if (list.size() == nums.length) {
            seen.add(new ArrayList<>(list));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            used[i] = true;
            list.add(nums[i]);
            build(nums, used, list, seen);
            list.remove(list.size() - 1);
            used[i] = false;
        }
    }
}
```

**Time: O(n · n!)**. There are n! leaves, and each costs O(n) to copy and hash.
**Space: O(n)** for the recursion, `used` and the current list, plus the set of results.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force always explores all `n!` arrangements, even for `[1,1,1,1]`, which has only one answer.

Think of a permutation as **filling positions from left to right**. At position `idx`, any value still remaining may be placed there. The key insight is that it is the **value** that matters, not which copy supplies it. So at each position, **try each distinct value only once**. A small set, local to that call, records which values have already had their turn.

The remaining values can live in the array itself. Everything before `idx` is fixed, and everything from `idx` onwards is still available. **Swapping** a chosen value into `idx` fixes it, and swapping back afterwards restores the array for the next choice.

---

## My Optimized Solution

```java
class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> ans = new ArrayList<>();
        backTrack(0, nums, ans);
        return ans;
    }
    void backTrack(int idx, int[] nums, List<List<Integer>> ans)
    {
        if(idx >= nums.length)
        {
            List<Integer> list = new ArrayList<>();
            for(int num : nums)
                list.add(num);
            ans.add(new ArrayList<>(list));
            return;
        }
        int temp;
        HashSet<Integer> set = new HashSet<>();
        for(int i = idx;i < nums.length;i++)
        {
            if(!set.contains(nums[i]))
            {
                set.add(nums[i]);
                temp = nums[idx];
                nums[idx] = nums[i];
                nums[i] = temp;
                backTrack(idx + 1, nums, ans);
                temp = nums[idx];
                nums[idx] = nums[i];
                nums[i] = temp;
            }
        }

    }
}
```

### Walking through the logic

1. **`if(idx >= nums.length)`** means every position is fixed, so the array is converted to a list and recorded.
2. **`HashSet<Integer> set`** is created fresh in each call. It tracks the values already tried **at this position only**.
3. **`for(int i = idx; ...)`** looks at every value still available.
4. **`if(!set.contains(nums[i]))`** skips a value that has already been placed at `idx`.
5. The **first swap** moves the chosen value into `idx`.
6. **`backTrack(idx + 1, ...)`** fills the remaining positions.
7. The **second swap** restores the array.

**Trace on `nums = [1, 1, 2]`:**

| Value at position 0 | Value at position 1 | Recorded |
|---------------------|---------------------|----------|
| 1 (i = 0) | 1 | `[1,1,2]` |
| 1 (i = 0) | 2 | `[1,2,1]` |
| 1 (i = 1) | skipped, already tried | – |
| 2 (i = 2) | 1 | `[2,1,1]` |
| 2 (i = 2) | second 1 skipped | – |

Result: 3 unique permutations = 3!/2! ✅

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all arrangements, then dedupe) | O(n · n!) | O(n) + results | Explores identical branches |
| **Swap + per-level HashSet (mine)** | **O(n · n!)** worst case | **O(n²)** | No duplicates generated |
| Sort + `used[]` array | O(n · n!) worst case | O(n) | Less auxiliary memory |

Space for the last two excludes the returned results. Your sets along one recursion path hold up to n + (n − 1) + ... + 1 values in total, which gives O(n²).

---

## A Small Thing Worth Noting

Sorting does **not** let you replace the set with `nums[i] == nums[i - 1]` here. Swapping disturbs the order, so equal values may no longer be adjacent deeper in the recursion.

If you want the neighbor comparison, leave the array untouched and use `used[]` on the sorted input:

```java
if (used[i] || (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])) continue;
```

This forces equal values to be used from left to right. The number of unique permutations is n! divided by the factorial of each value's frequency.
