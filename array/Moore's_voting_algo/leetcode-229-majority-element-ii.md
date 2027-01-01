# Majority Element II - LeetCode 229

## The Problem

You're given an array `nums` of size `n`. Return every element that appears **more than `⌊n / 3⌋` times**.

**Example:** `nums = [1, 1, 1, 3, 2, 2, 2]`, `n = 7`, so an element needs at least 3 copies.

- `1` appears 3 times ✅
- `2` appears 3 times ✅
- `3` appears once ❌

Output: `[1, 2]`

At most **two** elements can qualify (three of them would need more than `n` slots), and there may be none. The tricky part is finding them in constant extra space.

---

## Step 1: Brute Force

Count each element with a full scan, skipping values already reported.

```java
class Solution {
    public List<Integer> majorityElement(int[] nums) {
        List<Integer> ans = new ArrayList<>();
        for (int i = 0; i < nums.length && ans.size() < 2; i++) {
            if (ans.contains(nums[i])) continue;
            int count = 0;
            for (int j = 0; j < nums.length; j++) {
                if (nums[j] == nums[i]) count++;
            }
            if (count > nums.length / 3) ans.add(nums[i]);
        }
        return ans;
    }
}
```

**Time: O(n²)**. Up to n full scans.
**Space: O(1)** besides the output.

The obvious first fix is to count in a hash map and report a value the moment it crosses the threshold.

```java
class Solution {
    public List<Integer> majorityElement(int[] nums) {
        List<Integer> ans = new ArrayList<>();
        HashMap<Integer, Integer> freq = new HashMap<>();
        for (int x : nums) {
            int c = freq.getOrDefault(x, 0) + 1;
            freq.put(x, c);
            if (c == nums.length / 3 + 1) ans.add(x);
            if (ans.size() == 2) break;
        }
        return ans;
    }
}
```

**Time: O(n)** on average. **Space: O(n)**.

---

## Step 2: Thinking Toward an Optimized Approach

This extends the Boyer-Moore idea from `n / 2`. There, we cancelled **pairs** of different elements. Here, we cancel **triples** of three different elements.

Each cancelled triple removes at most one copy of any value, and there can be at most `n / 3` triples. A value with more than `n / 3` copies therefore **cannot be fully cancelled**.

Since at most two values can qualify, we keep **two candidates** with a count each. A matching element raises its count. An empty slot takes a new element. If the element matches neither and both slots are full, both counts drop by one: that is the triple being thrown away.

Two details fall out of this. The two slots must always hold **different** values, so a slot may only adopt an element the other slot isn't holding. And surviving the cancellation doesn't prove that a value qualifies, so a **second pass** must count both candidates.

---

## My Optimized Solution

```java
class Solution {
    public List<Integer> majorityElementTwo(int[] nums) {
        List<Integer> ans = new ArrayList<>();
        int ele1 = Integer.MAX_VALUE, ele2 = Integer.MAX_VALUE, count1 = 0, count2 = 0;
        for(int i = 0;i < nums.length;i++)
        {
            if(count1 == 0 && ele2 != nums[i])
            {
                count1++;
                ele1 = nums[i];
            }
            else if(count2 == 0 && ele1 != nums[i])
            {
                count2++;
                ele2 = nums[i];
            }
            else if(nums[i] == ele1)
                count1++;
            else if(nums[i] == ele2)
                count2++;
            else
            {
                count1--;
                count2--;
            }
        }
        int resc1 = 0, resc2 = 0;
        for(int i = 0;i < nums.length;i++)
        {
            if(nums[i] == ele1)
                resc1++;
            else if(nums[i] == ele2)
                resc2++;
        }
        if(resc1 > nums.length/3)
            ans.add(ele1);
        if(resc2 > nums.length/3)
        {
            if(ans.size() == 0 || ans.get(0) < ele2)
                ans.add(ele2);
            else
            {
                ans.set(0, ele2);
                ans.add(ele1);
            }
        }
        return ans;
    }
}
```

### Walking through the logic

1. **`ele1`, `ele2`** are the candidates and **`count1`, `count2`** are their uncancelled copies.
2. **`count1 == 0 && ele2 != nums[i]`** fills the first slot, but never with the second slot's value.
3. **`count2 == 0 && ele1 != nums[i]`** does the same for the second slot.
4. **`nums[i] == ele1` / `nums[i] == ele2`** adds support to the matching candidate.
5. **`count1--; count2--`** removes one copy of each candidate along with the current element.
6. **The second loop** counts the real frequencies of the two candidates.
7. **The final block** keeps those above `n / 3` and places them in ascending order.

**Trace on `nums = [1, 1, 1, 3, 2, 2, 2]`** (`-` means still unset):

| i | nums[i] | ele1 | count1 | ele2 | count2 |
|---|---------|------|--------|------|--------|
| 0 | 1 | 1 | 1 | - | 0 |
| 1 | 1 | 1 | 2 | - | 0 |
| 2 | 1 | 1 | 3 | - | 0 |
| 3 | 3 | 1 | 3 | 3 | 1 |
| 4 | 2 | 1 | 2 | 3 | 0 |
| 5 | 2 | 1 | 2 | 2 | 1 |
| 6 | 2 | 1 | 2 | 2 | 2 |

Verification: `1` → 3, `2` → 3, both greater than 2.

Result: `[1, 2]` ✅

> **Note (no change made to the code):** LeetCode 229 expects the method name `majorityElement`, so `majorityElementTwo` will not compile there unless renamed. The ordering logic at the end is optional, since LeetCode accepts any order. `List` and `ArrayList` need `import java.util.*;` in a local file.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force | O(n²) | O(1) | Rescans for each element |
| Hash Map | O(n) average | O(n) | Counts every value |
| **Extended Boyer-Moore (mine)** | **O(n)** | **O(1)** | Two passes, two candidates |

---

## A Small Thing Worth Noting

This is the `k = 3` case of the **Misra-Gries algorithm**, which finds every element with more than `n / k` occurrences using `k − 1` boxes. A value already in a box raises its count. A new value takes an empty box. Otherwise every count drops by one and empty boxes are removed.

```java
HashMap<Integer, Integer> boxes = new HashMap<>();
for (int x : nums) {
    if (boxes.containsKey(x))
        boxes.put(x, boxes.get(x) + 1);
    else if (boxes.size() < k - 1)
        boxes.put(x, 1);
    else {
        boxes.replaceAll((key, c) -> c - 1);
        boxes.values().removeIf(c -> c == 0);
    }
}
// boxes holds candidates only; verify each with a second pass
```

The decrement step looks expensive, but each one cancels `k` elements, so it happens at most `n / k` times. At O(k) each, that is O(n) in total, and the space is O(k). The same algorithm is used to find **heavy hitters** in data streams too large to store.
