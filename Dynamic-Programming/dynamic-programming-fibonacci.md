# Dynamic Programming (Fibonacci as the Example)

> *Those who cannot remember the past are condemned to repeat it.* — DP

## The Problem

Compute the n-th Fibonacci number, defined by:

```
f(n) = f(n-1) + f(n-2)    for n >= 2
f(0) = 0,  f(1) = 1
```

**Example:** `n = 5`

```
f(0)=0, f(1)=1, f(2)=1, f(3)=2, f(4)=3, f(5)=5
```

Output: `5`

The definition is trivially recursive, which makes it the perfect first DP problem. The tricky part is not *what* to compute, it's noticing how much of the recursion is the **same work done again and again**.

DP has two ways to fix that:

1. **Memoization** (top-down): keep the recursion, but remember answers.
2. **Tabulation** (bottom-up): drop the recursion, fill answers from the base case upward.

---

## Step 1: Brute Force (Plain Recursion)

A direct translation of the definition:

```java
int fib(int n)
{
    if(n < 2)
        return n;
    return fib(n-1) + fib(n-2);
}
```

**Time: O(2ⁿ)**. Every call branches into two more calls, and the recursion tree roughly doubles in size at each level.
**Space: O(n)**. No extra data structure, but the recursion stack goes as deep as `n` frames (the longest chain is `fib(n) → fib(n-1) → ... → fib(1)`).

Look at the recursion tree for `fib(5)`:

```
                    fib(5)
                  /        \
            fib(4)          fib(3)
           /     \          /    \
       fib(3)   fib(2)   fib(2)  fib(1)
       /   \     /  \     /  \
   fib(2) fib(1) ...      ...
```

`fib(3)` is computed twice, `fib(2)` three times, and it only gets worse as `n` grows. That repetition is the entire problem.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force is slow for one specific reason: **overlapping subproblems**. A problem that has already been solved arises again as the recursion proceeds. `fib(3)` doesn't depend on *who* asked for it, its answer is always the same, yet we recompute it from scratch every time.

The fix is almost embarrassingly simple: **store the answer the first time, and look it up afterwards.** Subproblems can be stored in a map or a table, indexed by the parameters that change between calls. Here only `n` changes, so a one-dimensional array `dp[n]` is enough. Since `-1` can never be a valid Fibonacci value, we initialise the whole array with `-1` to mean "not computed yet."

This turns an exponential tree into a linear chain: there are only `n + 1` distinct subproblems (`fib(0)` through `fib(n)`), and each is now computed exactly once. The work per subproblem is a single addition, so the total drops from O(2ⁿ) to O(n).

Once memoization works, a second idea falls out. If every answer depends only on *smaller* answers, we don't need recursion at all. We can start at the base cases and build upward, which is **tabulation**. And once we see that `f(i)` only ever looks back two steps, we realise we don't need the whole table either, just the last two values.

**Steps to convert recursion into DP (memoization):**

1. Check whether the answer is already calculated. If yes, return it.
2. Else calculate it and update the `dp` array.
3. Keep the base case exactly as it was in the recursion.
4. Memoization is just the recursion run **top-down** (from the given case down to the base case).
5. To convert memoization to tabulation, flip the direction to **bottom-up**.

---

## My Optimized Solution

### Approach 1: Memoization (Top-Down)

```java
int fib(int[] dp, int n)
{
    if(n < 2)
    {
        dp[n] = n;
        return dp[n];
    }
    if(dp[n] != -1)
        return dp[n];
    dp[n] = fib(dp, n-1) + fib(dp, n-2);
    return dp[n];
}
```

Setup before calling it: create `int[] dp = new int[n + 1];` and fill it with `-1`.

#### Walking through the logic

1. **`dp`** is the memo table. `dp[i]` holds `fib(i)` once it has been computed, and `-1` until then.
2. **`if(n < 2)`** is the base case, copied unchanged from the plain recursion. `fib(0) = 0` and `fib(1) = 1`, so the answer is simply `n`.
3. **`if(dp[n] != -1) return dp[n];`** is the "have I solved this before?" check. This single line is what kills the repeated work.
4. **`dp[n] = fib(dp, n-1) + fib(dp, n-2);`** is the real computation, written back into the table so no one ever has to compute it again.
5. **`return dp[n];`** hands back the stored value.

**Trace on `n = 4`:**

| Call | `dp[n]` before | Action | `dp[n]` after |
|------|----------------|--------|---------------|
| `fib(4)` | -1 | compute `fib(3) + fib(2)` | pending |
| `fib(3)` | -1 | compute `fib(2) + fib(1)` | pending |
| `fib(2)` | -1 | compute `fib(1) + fib(0)` = 1 + 0 | **1** |
| `fib(1)` | - | base case → 1 | 1 |
| `fib(0)` | - | base case → 0 | 0 |
| `fib(3)` resumes | -1 | `fib(2)` (just 1) + `fib(1)` (1) | **2** |
| `fib(2)` (from `fib(4)`) | **1** | already stored → return immediately | 1 |
| `fib(4)` resumes | -1 | 2 + 1 | **3** |

Result: `fib(4) = 3` ✅. Notice the second `fib(2)` is answered from the table without any recursion.

---

### Approach 2: Tabulation (Bottom-Up)

Starts from the base case and builds up to `n`.

```java
dp[0] = 0;
dp[1] = 1;
for(int i = 2; i <= n; i++)
{
    dp[i] = dp[i-1] + dp[i-2];
}
```

#### Walking through the logic

1. **`dp[0] = 0; dp[1] = 1;`** plant the base cases directly in the table.
2. **The loop** goes from `2` up to `n`, so by the time we compute `dp[i]`, both `dp[i-1]` and `dp[i-2]` are guaranteed to be filled. The loop order *is* the dependency order.
3. **`dp[n]`** is the answer when the loop finishes.

**Trace on `n = 5`:**

| i | dp[i-1] | dp[i-2] | dp[i] |
|---|---------|---------|-------|
| 0 | - | - | 0 |
| 1 | - | - | 1 |
| 2 | 1 | 0 | 1 |
| 3 | 1 | 1 | 2 |
| 4 | 2 | 1 | 3 |
| 5 | 3 | 2 | 5 |

Result: `5` ✅

---

### Approach 3: Space Optimized

```java
int fir = 0, sec = 1, cur;
for(int i = 2; i <= n; i++)
{
    cur = fir + sec;
    fir = sec;
    sec = cur;
}
return sec;
```

#### Walking through the logic

1. **`fir` and `sec`** are just `f(i-2)` and `f(i-1)`, the only two table entries the next step ever needs. They start as `f(0)` and `f(1)`.
2. **`cur = fir + sec;`** computes `f(i)`.
3. **`fir = sec; sec = cur;`** slides the window forward by one position: the old `f(i-1)` becomes the new `f(i-2)`, and `f(i)` becomes the new `f(i-1)`.
4. **`return sec;`** returns the most recent value, which is `f(n)` once the loop ends.

**Trace on `n = 5`:**

| i | fir | sec | cur (= fir + sec) | fir after | sec after |
|---|-----|-----|-------------------|-----------|-----------|
| start | 0 | 1 | - | - | - |
| 2 | 0 | 1 | 1 | 1 | 1 |
| 3 | 1 | 1 | 2 | 1 | 2 |
| 4 | 1 | 2 | 3 | 2 | 3 |
| 5 | 2 | 3 | 5 | 3 | 5 |

Result: `sec = 5` ✅

> **Note (no change made to the code):**
> - `return sec;` gives `1` for `n = 0`, but `fib(0)` should be `0`. A guard like `if(n < 2) return n;` at the top handles this. The same guard is needed for the tabulation version, since `dp[1] = 1` would be out of bounds when `n = 0` (array size is `n + 1 = 1`).
> - In the recursion section, the stack depth is `n`, so the space is O(n) rather than O(1) even though no array is used.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Plain Recursion | O(2ⁿ) | O(n) (stack only) | Recomputes the same subproblems repeatedly |
| Memoization (top-down) | O(n) | O(n) array + O(n) stack | Easiest conversion from recursion; each subproblem solved once |
| Tabulation (bottom-up) | O(n) | O(n) | No recursion, so no stack overflow risk |
| **Space Optimized (mine)** | **O(n)** | **O(1)** | Keeps only the last two values |

---

## A Small Thing Worth Noting

The real skill in DP is not writing the table, it's **recognising a DP problem and finding its recurrence**. Fibonacci hands you the recurrence for free; most problems don't. Here is the shortcut for getting there:

1. **Try to represent the problem in terms of an index** (or indices). The state, like `f(n)`, must capture everything needed to describe a subproblem.
2. **Do all possible steps on that index** according to the problem statement. Every legal move from this state becomes a recursive call.
3. **Combine the results of all those steps** depending on what the question asks:
   - Count all ways → **sum** up all the steps
   - Find the minimum → take the **min** of all steps
   - Find the maximum → take the **max** of all steps

For Fibonacci the "steps" are just `n-1` and `n-2`, combined by addition. The same shape (state = index, try every move, combine) is behind climbing stairs (count ways, `cur+1` and `cur+2`), house robber (max), and min-cost path problems.

Then the conversion path is always the same: **recursion → memoization → tabulation → space optimization**. A good recognition rule is that if the recursion tree shows the same arguments appearing more than once, you are looking at overlapping subproblems, and DP applies. A further rule of thumb: if each state only depends on the previous one or two states, the table can be collapsed into a few variables.
