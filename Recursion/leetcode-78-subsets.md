# Subsets - LeetCode 78

## The Problem

You're given an integer array `nums` of **distinct** values. Return every possible subset, including the empty set and the whole array.

**Example:** `nums = [1, 2, 3]`

- Sizes 0 and 1: `[]`, `[1]`, `[2]`, `[3]` ✅
- Sizes 2 and 3: `[1,2]`, `[1,3]`, `[2,3]`, `[1,2,3]` ✅

Output: `[[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]]` (in any order)

The tricky part is producing all of them exactly once, when the number of subsets doubles with every new element.

---

## Step 1: Brute Force

Number the subsets from `0` to `2ⁿ − 1`. In each number, bit `i` says whether `nums[i]` is included.

```java
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        int n = nums.length;
        List<List<Integer>> ans = new ArrayList<>();
        for (int mask = 0; mask < (1 << n); mask++) {
            List<Integer> list = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                if ((mask & (1 << i)) != 0) list.add(nums[i]);
            }
            ans.add(list);
        }
        return ans;
    }
}
```

**Time: O(n · 2ⁿ)**. There are 2ⁿ masks, and each one checks all `n` bits.
**Space: O(1)** extra, excluding the output.

This is already asymptotically optimal, because the output itself has total size O(n · 2ⁿ).

---

## Step 2: Thinking Toward an Optimized Approach

No method can beat the output size, so the goal here is not a better bound. It is a **structure that extends to harder problems**.

The bitmask builds each subset from nothing, even though many subsets share a beginning. `[1,2]` and `[1,2,3]` agree on the first two decisions. Treat the decisions as a **tree** instead: at each index, either **take** the element or **skip** it. A shared prefix is then built once and reused by everything below it.

Both branches must advance to the next index, so that each element is decided exactly once. With one shared list, the take branch has to be **undone** before the skip branch, and each finished list must be **copied** before it is stored.

---

## My Optimized Solution

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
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
        backTrack(idx + 1, arr, list, ans);
    }
}
```

### Walking through the logic

1. **`ans`** collects the subsets, and **`list`** holds the current choices.
2. **`if(idx >= arr.length)`** means every element has been decided, so a copy of `list` is recorded.
3. **`list.add(arr[idx])`** and the first **`backTrack(idx + 1, ...)`** explore taking the element.
4. **`list.remove(list.size() - 1)`** undoes that choice.
5. The second **`backTrack(idx + 1, ...)`** explores skipping it.

**Trace on `nums = [1, 2, 3]`:**

| Take 1? | Take 2? | Take 3? | Recorded |
|---------|---------|---------|----------|
| yes | yes | yes | `[1,2,3]` |
| yes | yes | no | `[1,2]` |
| yes | no | yes | `[1,3]` |
| yes | no | no | `[1]` |
| no | yes | yes | `[2,3]` |
| no | yes | no | `[2]` |
| no | no | yes | `[3]` |
| no | no | no | `[]` |

Result: 8 subsets = 2³ ✅


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Bitmask enumeration | O(n · 2ⁿ) | O(1) | Iterative, rebuilds each subset |
| **Take / skip backtracking (mine)** | **O(n · 2ⁿ)** | **O(n)** | Shares prefixes, extends to pruning |

Space excludes the returned results.

---

## A Small Thing Worth Noting

In take / skip recursion, **every call must make progress**. If the skip call passes `idx` instead of `idx + 1`, it repeats the exact state it came from and ends in a `StackOverflowError`.

Staying at `idx` is valid only when something else shrinks, as in the take branch of LC 39, where the remaining target gets smaller. For repeated values, add a sort and a duplicate skip to get LC 90.
