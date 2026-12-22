# Permutations - LeetCode 46

## The Problem

You're given an array `nums` of **distinct** integers. Return every possible ordering of its elements.

**Example:** `nums = [1, 2, 3]`

- Starting with 1: `[1,2,3]`, `[1,3,2]` ✅
- Starting with 2: `[2,1,3]`, `[2,3,1]` ✅
- Starting with 3: `[3,1,2]`, `[3,2,1]` ✅

Output: all 3! = 6 orderings, in any order.

The tricky part is using every element exactly once in each ordering, without missing or repeating any ordering.

---

## Step 1: Brute Force

Fill each of the `n` positions with **any** element, then keep only the sequences with no repeats.

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        build(nums, new ArrayList<>(), ans);
        return ans;
    }
    void build(int[] nums, List<Integer> list, List<List<Integer>> ans) {
        if (list.size() == nums.length) {
            if (new HashSet<>(list).size() == nums.length) ans.add(new ArrayList<>(list));
            return;
        }
        for (int x : nums) {
            list.add(x);
            build(nums, list, ans);
            list.remove(list.size() - 1);
        }
    }
}
```

**Time: O(n · nⁿ)**. There are nⁿ sequences, and checking each one costs O(n).
**Space: O(n)** for the recursion, current list and temporary set, excluding the output.

The obvious first fix is to never pick an element twice, by marking the ones already in use:

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        build(nums, new boolean[nums.length], new ArrayList<>(), ans);
        return ans;
    }
    void build(int[] nums, boolean[] used, List<Integer> list, List<List<Integer>> ans) {
        if (list.size() == nums.length) {
            ans.add(new ArrayList<>(list));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            used[i] = true;
            list.add(nums[i]);
            build(nums, used, list, ans);
            list.remove(list.size() - 1);
            used[i] = false;
        }
    }
}
```

**Time: O(n · n!)**, **Space: O(n)**. This is the "Better" tier.

---

## Step 2: Thinking Toward an Optimized Approach

The `used` version is already as fast as the output allows. What remains is bookkeeping: a separate list, a separate marker array, and a scan over elements that are already taken.

All of that can live **inside the input array**. Split it at `idx`. Everything **before** `idx` is the permutation built so far, and everything **from** `idx` onwards is still unused. To choose an element for position `idx`, **swap** it there. The boundary then moves one step right.

No marker is needed, because used elements are never in the part being scanned. Swapping back after the recursive call restores the array, so the next choice starts from the same state.

---

## My Optimized Solution

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        backTrack(0, nums, ans);
        return ans;
    }
    void backTrack(int idx, int[] nums, List<List<Integer>> ans)
    {
        if(idx >= nums.length)
        {
            ans.add(new ArrayList<>(Arrays.stream(nums).boxed().toList()));
            return;
        }
        int temp;
        for(int i = idx;i < nums.length;i++)
        {
            temp = nums[idx] ;
            nums[idx] = nums[i];
            nums[i] = temp;
            backTrack(idx + 1, nums, ans);
            temp = nums[idx];
            nums[idx] = nums[i];
            nums[i] = temp;
        }
    }
}
```

### Walking through the logic

1. **`if(idx >= nums.length)`** means every position is fixed, so the current array is one permutation.
2. **`Arrays.stream(nums)`** turns the `int[]` into a stream, **`.boxed()`** converts each `int` to an `Integer`, and **`.toList()`** collects them into a list.
3. **`new ArrayList<>(...)`** copies that into a mutable list.
4. **`for(int i = idx; ...)`** tries every unused element at position `idx`. When `i == idx`, the element stays where it is.
5. The **first swap** places the choice.
6. **`backTrack(idx + 1, ...)`** permutes the rest.
7. The **second swap** restores the array.

**Trace on `nums = [1, 2, 3]`:**

| Swap at idx 0 | Swap at idx 1 | Recorded |
|---------------|---------------|----------|
| 1 stays | 2 stays | `[1,2,3]` |
| 1 stays | 3 moves in | `[1,3,2]` |
| 2 moves in | 1 stays | `[2,1,3]` |
| 2 moves in | 3 moves in | `[2,3,1]` |
| 3 moves in | 2 stays | `[3,2,1]` |
| 3 moves in | 1 moves in | `[3,1,2]` |

Result: 6 permutations = 3! ✅


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all sequences, then filter) | O(n · nⁿ) | O(n) | Builds invalid sequences |
| Better (`used[]` array) | O(n · n!) | O(n) | Only valid choices, extra markers |
| **In-place swapping (mine)** | **O(n · n!)** | **O(n)** | No markers or working list |

Space excludes the returned results.

---

## A Small Thing Worth Noting

Swapping does **not** produce permutations in lexicographic order. The trace shows `[3,2,1]` before `[3,1,2]`. If sorted output is required, use the `used[]` version on a sorted array.

For repeated values, this is the base of LC 47 (Permutations II): add a `HashSet` inside each call so that each value is tried only once per position.
