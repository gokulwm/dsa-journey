# Majority Element - LeetCode 169

## The Problem

You're given an array `nums` of size `n`. Return the element that appears **more than `n / 2` times**. The problem guarantees that such an element exists.

**Example:** `nums = [2, 2, 1, 1, 1, 2, 2]`, `n = 7`

- `2` appears 4 times, and 4 > 3 ✅
- `1` appears 3 times ❌

Output: `2`

The tricky part is finding it in one pass without remembering how often every value appeared.

---

## Step 1: Brute Force

Take each element and count how often it occurs in the whole array.

```java
class Solution {
    public int majorityElement(int[] nums) {
        for (int i = 0; i < nums.length; i++) {
            int count = 0;
            for (int j = 0; j < nums.length; j++) {
                if (nums[j] == nums[i]) count++;
            }
            if (count > nums.length / 2) return nums[i];
        }
        return -1;
    }
}
```

**Time: O(n²)**. Each of the n elements triggers a full scan.
**Space: O(1)**.

The obvious first fix is to stop recounting and store the frequencies in a hash map.

```java
class Solution {
    public int majorityElement(int[] nums) {
        HashMap<Integer, Integer> freq = new HashMap<>();
        for (int x : nums) {
            int c = freq.getOrDefault(x, 0) + 1;
            if (c > nums.length / 2) return x;
            freq.put(x, c);
        }
        return -1;
    }
}
```

**Time: O(n)** on average. **Space: O(n)** for the map.

Another route is to sort and return the middle element: a value filling more than half the array must cover the middle index.

```java
class Solution {
    public int majorityElement(int[] nums) {
        Arrays.sort(nums);
        return nums[nums.length / 2];
    }
}
```

**Time: O(n log n)**. **Space: O(log n)** for the sort's recursion. It also reorders the input.

---

## Step 2: Thinking Toward an Optimized Approach

The hash map keeps an exact count for every value, but the question only asks about one value that outnumbers **all the others combined**.

That suggests **cancellation**. Pair up two different elements and throw both away. Each such pair removes at most one copy of the majority element and at least one copy of something else. Since the majority started with more copies than everyone else together, it cannot be wiped out.

To do this in one pass, we don't need to store the pairs. We keep one **candidate** and one **count** of its uncancelled copies. A matching element raises the count. A different element cancels one copy and lowers it. When the count is zero, everything seen so far has been paired off, so the current element becomes the new candidate.

Dropping a fully cancelled block is safe: in the part that remains, the true majority is still a majority.

---

## My Optimized Solution

```java
class Solution {
    public int majorityElement(int[] nums) {
        int count = 0;
        int res = Integer.MAX_VALUE;
        for(int i = 0;i < nums.length;i++)
        {
            if(count == 0)
                res = nums[i];
            if(res == nums[i])
                count++;
            else
                count--;
        }
        return res;
    }
}
```

### Walking through the logic

1. **`res`** is the current candidate and **`count`** is its number of uncancelled copies.
2. **`if(count == 0)`** means the earlier block has fully cancelled, so `nums[i]` takes over as candidate.
3. **`if(res == nums[i]) count++`** adds support. A newly chosen candidate lands here at once, so its count becomes 1.
4. **`else count--`** cancels one candidate copy against one different element.
5. **`return res`** returns the survivor, which is the majority element because one is guaranteed.

**Trace on `nums = [2, 2, 1, 1, 1, 2, 2]`:**

| i | nums[i] | res | count |
|---|---------|-----|-------|
| 0 | 2 | 2 | 1 |
| 1 | 2 | 2 | 2 |
| 2 | 1 | 2 | 1 |
| 3 | 1 | 2 | 0 |
| 4 | 1 | 1 | 1 |
| 5 | 2 | 1 | 0 |
| 6 | 2 | 2 | 1 |

Result: `2` ✅

> **Note (no change made to the code):** This relies on the guarantee that a majority exists. Without it, `res` is only a candidate (for `[1, 2, 3]` it returns `3`), so a second pass must count it and check `count > n / 2`. The initial value `Integer.MAX_VALUE` is never used for a non-empty array, because the first iteration overwrites it.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force | O(n²) | O(1) | Recounts the same values |
| Sorting | O(n log n) | O(log n) | Reorders the input |
| Hash Map | O(n) average | O(n) | Counts every value |
| **Boyer-Moore Voting (mine)** | **O(n)** | **O(1)** | One pass, two variables |

---

## A Small Thing Worth Noting

The voting pass and the verification pass answer different questions. Voting says: **if** a majority exists, it is this one. Verification says whether it really exists.

A useful way to see why: split the array into pieces. A majority of the whole array must be the majority of **at least one** piece, because if it held at most half of every piece, it would hold at most half of the total. The reverse is not true. Winning one piece doesn't make a value the overall majority.

The same cancellation idea extends to "more than `n / 3`" (LC 229) with two candidates, and to "more than `n / k`" with `k − 1` candidates.
