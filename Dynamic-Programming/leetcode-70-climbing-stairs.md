# Climbing Stairs - LeetCode 70

## The Problem

You're climbing a staircase with `n` steps. Each move takes you up either **1 step or 2 steps**. Count the number of **distinct ways** to reach the top. Order matters, so `1 + 2` and `2 + 1` are different ways.

**Example:** `n = 3`

- `1 + 1 + 1` ✅
- `1 + 2` ✅
- `2 + 1` ✅

Output: `3`

The tricky part is that the number of ways grows exponentially with `n`, so listing them one by one quickly becomes hopeless. We need to count paths without walking each of them.

---

## Step 1: Brute Force

Stand on step `cur` and try both moves. Every path that lands exactly on `n` counts as one way, and every path that overshoots counts as zero.

```java
class Solution {
    public int climbStairs(int n) {
        return count(0, n);
    }

    private int count(int cur, int n) {
        if (cur > n) return 0;
        if (cur == n) return 1;
        return count(cur + 1, n) + count(cur + 2, n);
    }
}
```

**Time: O(2ⁿ)**. Each call branches into at most two more, and the recursion is at most `n` deep. The tighter bound is Θ(φⁿ), where φ ≈ 1.618 is the golden ratio, which is still exponential.
**Space: O(n)**. The recursion stack is deepest along the all-1-steps path.

---

## Step 2: Thinking Toward an Optimized Approach

Draw the recursion tree and the waste is obvious. From step 0 you can go to step 1 or step 2. From step 1 you can also reach step 2. So the entire subtree below step 2 gets explored twice, and the duplication compounds at every level below it.

The key observation is that **the number of ways from step `cur` to the top depends only on `cur`**. It doesn't matter how you got there. The past affects which step you're standing on and nothing else.

That means there are only about `n` **genuinely different questions**, even though the brute force asks an exponential number of them. So answer each question once, write the answer down in an array indexed by `cur`, and return the stored value on every later visit. This is **memoization**: the recursion keeps its shape, but each repeated subtree collapses into a single array lookup.

Two small details fall out of this reasoning. First, the array needs a marker meaning "not computed yet" that can never be a real answer, and `-1` works because a count of ways is never negative. Second, the overshoot check `cur > n` must come *before* touching the array, because `cur` can reach `n + 1`, which is outside it.

---

## My Optimized Solution

```java
class Solution {
    public int climbStairs(int n) {
        int dp[] = new int[n+1];
        for(int i = 0;i < n;i++)
            dp[i] = -1;
        return DPrecurse(0, n, dp);
    }
    int DPrecurse(int cur, int n, int[] dp)
    {
        if(cur > n)
            return 0;
        if(cur == n)
        {
            dp[cur] = 1;
            return dp[cur];
        }
        if(dp[cur] != -1)
            return dp[cur];
        dp[cur] = DPrecurse(cur+1, n, dp) + DPrecurse(cur+2, n, dp);
        return dp[cur];
    }
}
```

### Walking through the logic

1. **`dp = new int[n+1]`** creates one slot for each step from `0` to `n`. `dp[cur]` means "number of ways to get from step `cur` to the top".
2. **`dp[i] = -1`** for `i < n` marks those steps as not computed yet.
3. **`if(cur > n) return 0`** handles overshooting. It is not a valid way, and returning early also prevents an out-of-bounds access.
4. **`if(cur == n)`** is the success base case. There is exactly one way to finish from the top: do nothing.
5. **`if(dp[cur] != -1)`** is the memo hit. This step was already solved, so its whole subtree is skipped.
6. **`dp[cur] = DPrecurse(cur+1, ...) + DPrecurse(cur+2, ...)`** splits on the first move. The two groups of paths don't overlap and together cover everything, so their counts add.

**Trace on `n = 4`** (in the order the slots get their final values):

| Step `cur` | Ways via +1 | Ways via +2 | `dp[cur]` |
|------------|-------------|-------------|-----------|
| 4 | – | – | 1 (base case) |
| 3 | `f(4)` = 1 | `f(5)` = 0 (overshoot) | 1 |
| 2 | `f(3)` = 1 | `f(4)` = 1 | 2 |
| 1 | `f(2)` = 2 | `f(3)` = 1 (memo hit) | 3 |
| 0 | `f(1)` = 3 | `f(2)` = 2 (memo hit) | 5 |

Result: `5` ✅

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (plain recursion) | O(2ⁿ) | O(n) | Re-solves the same steps repeatedly |
| **Memoized Recursion (mine)** | **O(n)** | **O(n)** | Each step solved once; uses array and call stack |
| Bottom-up with two variables | O(n) | O(1) | Same time, less memory |

---

## A Small Thing Worth Noting

The recurrence `ways(cur) = ways(cur+1) + ways(cur+2)` is the **Fibonacci sequence** in disguise. Since each value needs only the two values next to it, the whole array can be replaced by two variables, filled from the top of the stairs downward:

```java
class Solution {
    public int climbStairs(int n) {
        int next = 1;       // ways from step cur + 1
        int afterNext = 0;  // ways from step cur + 2
        for (int cur = n - 1; cur >= 0; cur--) {
            int here = next + afterNext;
            afterNext = next;
            next = here;
        }
        return next;
    }
}
```

The transferable idea is the path from **recursion → memoization → bottom-up → space compression**. First define what one state means, then cache it, then find an order that computes dependencies first, and finally keep only the states still needed. The same path works for LC 746 (Min Cost Climbing Stairs, take a minimum where this problem adds) and LC 198 (House Robber, choose between taking and skipping).