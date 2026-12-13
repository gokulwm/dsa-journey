# Top K Frequent Elements - LeetCode 347

## The Problem

You're given an integer array `nums` and an integer `k`. Return the `k` values that appear **most often**. The answer can be in any order, and it is guaranteed to be unique.

**Example:** `nums = [1, 1, 1, 2, 2, 3]`, `k = 2`

- `1` appears 3 times ✅
- `2` appears 2 times ✅
- `3` appears only once.

Output: `[1, 2]`

The tricky part is that you are ranking values by something the array doesn't store directly: how often each one occurs. So you first have to build that information, then select from it.

---

## Step 1: Brute Force

Count each distinct value by scanning the rest of the array, then pick the largest count `k` times.

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        int n = nums.length;
        int[] freq = new int[n];
        boolean[] counted = new boolean[n];

        for (int i = 0; i < n; i++) {
            if (counted[i]) continue;
            for (int j = i; j < n; j++) {
                if (nums[j] == nums[i]) {
                    freq[i]++;
                    counted[j] = true;
                }
            }
        }

        int[] res = new int[k];
        for (int t = 0; t < k; t++) {
            int best = 0;
            for (int i = 1; i < n; i++) {
                if (freq[i] > freq[best]) best = i;
            }
            res[t] = nums[best];
            freq[best] = 0;
        }
        return res;
    }
}
```

**Time: O(n²)**. Counting compares up to n² / 2 pairs, and selection adds k scans of length n, where k ≤ n.
**Space: O(n)**. Two helper arrays of size n.

The obvious first fix is the counting. A `HashMap` counts everything in one pass, and then we can sort the distinct values by their counts:

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        HashMap<Integer, Integer> map = new HashMap<>();
        for (int num : nums) {
            map.put(num, map.getOrDefault(num, 0) + 1);
        }

        List<Integer> keys = new ArrayList<>(map.keySet());
        keys.sort((a, b) -> Integer.compare(map.get(b), map.get(a)));

        int[] res = new int[k];
        for (int i = 0; i < k; i++) {
            res[i] = keys.get(i);
        }
        return res;
    }
}
```

**Time: O(n + d log d)**, **Space: O(d)**, where d is the number of distinct values. This is the "Better" tier, but it fully orders all d values when we only care about the first k.

---

## Step 2: Thinking Toward an Optimized Approach

The problem splits into two independent questions: **how often does each value occur**, and **which k counts are the largest**. A hash map settles the first in a single pass, so all the remaining design effort belongs to the second.

Sorting answers more than was asked. It establishes the relative order of every pair of values, including the ones near the bottom that will never appear in the output. What we need is narrower: repeatedly hand me **the most frequent value still remaining**, and do that k times.

That is exactly the contract of a **priority queue**. A heap does not keep its contents fully sorted. It only maintains a partial order, strong enough to guarantee that the best element is at the root, and repairs that guarantee in logarithmic time after each removal.

The details fall out from there. The heap should hold the **values**, because those are what we return, but it must order them by their **counts**, so the comparator looks each value up in the map. Java's `PriorityQueue` is a min-heap by default, so the comparison is reversed to put the highest count at the root. After that, polling k times yields the answer.

---

## My Optimized Solution

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        HashMap<Integer, Integer> map = new HashMap<>();
        for(int i = 0;i < nums.length;i++)
            map.put(nums[i], map.getOrDefault(nums[i], 0) + 1);
        List<Integer> ans = new ArrayList<>();
        PriorityQueue<Integer> pq = new PriorityQueue<>((a, b)->Integer.compare(map.get(b), map.get(a)));
        for(Map.Entry<Integer, Integer> ele : map.entrySet())
            pq.offer(ele.getKey());
        for(int i = 0;i < k && !pq.isEmpty();i++)
            ans.add(pq.poll());
        int[] res = new int[ans.size()];
        for(int i = 0;i < ans.size();i++)
            res[i] = ans.get(i);
        return res;
    }
}
```

### Walking through the logic

1. **`map.put(nums[i], map.getOrDefault(nums[i], 0) + 1)`** builds the frequency table: each distinct value mapped to its count.
2. **`Integer.compare(map.get(b), map.get(a))`** orders the heap by count, with the arguments reversed so it behaves as a max-heap.
3. **`pq.offer(ele.getKey())`** pushes every distinct value into the heap. Each insertion sifts the value up according to its count.
4. **`ans.add(pq.poll())`** removes the most frequent remaining value, k times. The heap restores its order after each removal.
5. **`res[i] = ans.get(i)`** copies the `List<Integer>` into the `int[]` that the method signature requires.

**Trace on `nums = [1, 1, 1, 2, 2, 3]`, `k = 2`:**

Frequency map: `{1:3, 2:2, 3:1}`. The "heap holds" column lists its contents as value(count); it is not the internal array layout.

| Operation | Heap holds | ans |
|-----------|------------|-----|
| offer all keys | 1(3), 2(2), 3(1) | [] |
| poll, i = 0 | 2(2), 3(1) | [1] |
| poll, i = 1 | 3(1) | [1, 2] |

Result: `[1, 2]` ✅

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (nested counting) | O(n²) | O(n) | Rescans the array to count |
| Better (HashMap + sort) | O(n + d log d) | O(d) | Orders every distinct value |
| **HashMap + Max-Heap (mine)** | **O(n + d log d)** | **O(d)** | Same bound as sorting; only k values are removed in order |
| Min-Heap of size k | O(n + d log k) | O(d + k) | Evicts the weakest of the current top k |
| Bucket Sort by frequency | O(n) | O(n) | Uses counts as array indices |

---

## A Small Thing Worth Noting

To find the **largest** k items, the tighter tool is a **min**-heap, which sounds backwards. Keep at most k values, with the weakest at the root. Each new value is pushed in, and if the size exceeds k, the root is evicted. The root is the admission threshold, so the heap never grows past k + 1 and each operation costs O(log k).

Bucket sort goes further because a frequency is not an arbitrary number: it is an integer between 1 and n. Make an array of lists where index `f` holds the values occurring `f` times, then read it from the high end until you have k values. No comparisons between counts are needed, so the O(n log n) comparison-sorting barrier does not apply.

A good recognition rule: **"top k" or "k-th largest" → consider a heap of size k; if the ranking key is a small bounded integer → consider buckets.** The same ideas carry over to LC 215 (Kth Largest Element), LC 451 (Sort Characters By Frequency), LC 692 (Top K Frequent Words, where ties need a second comparison) and LC 973 (K Closest Points to Origin).
