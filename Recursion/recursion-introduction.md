# Recursion - An Introduction

## Core Idea

Recursion is a function calling itself, on a smaller version of the problem, until a terminating condition (the **base case**) is met.

Every recursive function needs three things:

1. **A contract:** what does one call promise? For example, "return the number of valid subsequences using indices `idx` onwards."
2. **A base case:** the input small enough to answer directly.
3. **Progress:** every call must move toward the base case (here, `idx + 1`).

When writing the recursive step, assume the smaller call already keeps its promise. Your job is only to combine its result with the current decision.

### The call stack

Each call gets its own **stack frame**, holding its parameters, local variables and the point to resume from. A caller pauses until its callee returns.

```
main(String[] args)
 └─ f(3)        waits
     └─ f(2)    waits
         └─ f(1)    waits
             └─ f(0)    base case, starts returning
```

Calls go down, returns come back up in reverse order. Code written *before* the recursive call runs on the way down, and code written *after* it runs on the way up.

**Stack overflow** is the overflow of the program's call stack. It happens when the base case is missing or never reached, or when the recursion is simply too deep. In Java it surfaces as `StackOverflowError`.

## Recursion Trees: Pick / Not Pick

Draw the tree before writing code. For subsequences, every element gives two choices: **take** it or **leave** it. For `{1, 2, 3}`:

```
                              []
                 take 1 /            \ skip 1
                     [1]                      []
              2? /         \              /         \
            [1,2]          [1]          [2]          []
       3? /      \       /     \       /    \       /   \
      [1,2,3]  [1,2]  [1,3]   [1]   [2,3]   [2]   [3]   []
```

The 8 leaves are the 2³ subsequences. A subsequence keeps the original order but need not be contiguous.

## Variants and Templates

| Goal | Return type | At the base case | Combining the two branches |
|---|---|---|---|
| Print all subsequences | `void` | print | run both |
| Print all with sum `k` | `void` | print if `sum == k` | run both |
| Print any one with sum `k` | `boolean` | return `sum == k` | stop at the first `true` |
| Count those with sum `k` | `int` | return `1` or `0` | add the results |

The tree is the same in all four. Only what travels back up changes.

### 1. Print all subsequences

```java
static void printAll(int idx, List<Integer> list, int[] nums) {
    if (idx == nums.length) {
        System.out.println(list);
        return;
    }
    list.add(nums[idx]);                 // take
    printAll(idx + 1, list, nums);
    list.remove(list.size() - 1);        // undo, then not take
    printAll(idx + 1, list, nums);
}
```

The add, recurse, remove cycle is **backtracking**. The invariant: when a call returns, the list is exactly as the call found it.

### 2. Print all subsequences with sum k

For `{1, 2, 1}` and `k = 2`, the answers are `[1, 1]` and `[2]`.

```java
static void printSumK(int idx, List<Integer> list, int sum, int k, int[] nums) {
    if (idx == nums.length) {
        if (sum == k) System.out.println(list);
        return;
    }
    list.add(nums[idx]);                 // pick
    printSumK(idx + 1, list, sum + nums[idx], k, nums);
    list.remove(list.size() - 1);        // not pick
    printSumK(idx + 1, list, sum, k, nums);
}
```

### 3. Print any one subsequence with sum k

The boolean return value acts as a marker that cancels all remaining calls once an answer is found.

```java
boolean subset(int idx, List<Integer> set, int sum, int k, int[] nums)
{
    if (idx == nums.length)
    {
        if (sum == k)
            return true;
        else
            return false;
    }
    sum += nums[idx];
    set.add(nums[idx]);
    if (subset(idx + 1, set, sum, k, nums))
        return true;

    sum -= nums[idx];
    set.remove(set.size() - 1);
    if (subset(idx + 1, set, sum, k, nums))
        return true;
    return false;
}
```

On success the function returns before removing anything, so `set` still holds the answer. The caller prints it if the result is `true`.

### 4. Count subsequences with sum k

```java
static int countSumK(int idx, int sum, int k, int[] nums) {
    if (idx == nums.length) {
        return sum == k ? 1 : 0;
    }
    int count = 0;
    count += countSumK(idx + 1, sum + nums[idx], k, nums);   // pick
    count += countSumK(idx + 1, sum, k, nums);               // not pick
    return count;
}
```

No global variable is needed: each call returns the total for its own subtree.

With more than two choices per call, the same pattern becomes a loop:

```java
int count = 0;
for (int i = 0; i < choices; i++) {
    count += solve(/* state after choice i */);
}
return count;
```

### 5. Linear recursion: balanced parentheses

Here there is only one call per step, so the tree is a single chain. `balance` counts the unmatched opening brackets. The input is assumed to contain only `(` and `)`.

```java
boolean validParan(String s, int idx, int balance)
{
    if (balance < 0)
        return false;
    if (idx < s.length())
    {
        if (s.charAt(idx) == '(')
            balance += 1;
        else
            balance -= 1;
        return validParan(s, idx + 1, balance);
    }
    else (idx == s.length())
        return balance == 0;
}
```

> **Note:** `else (idx == s.length())` does not compile, because `else` takes no condition. Writing plain `else` fixes it. The condition is already implied, since `idx` only grows by 1.

Call it as `validParan(s, 0, 0)`.

## Choosing What to Pass Around

| State | Type | Why |
|---|---|---|
| Position, sum, balance | `int` parameter | Java copies it into each frame, so a callee cannot change the caller's value |
| Chosen elements | `List<Integer>` | All frames share one object, so changes must be undone |
| Answer to the caller | return value | Keeps each call self-contained, with no global state |

This is why `printSumK` passes `sum + nums[idx]` and never subtracts. `subset` changes its own local `sum`, so it has to subtract before trying the second branch.

## Complexity

| Problem | Time | Extra space |
|---|---|---|
| Print all subsequences | O(n · 2ⁿ) | O(n) |
| Print all with sum `k` | O(n · 2ⁿ) worst case | O(n) |
| Print any one with sum `k` | O(2ⁿ) worst case | O(n) |
| Count with sum `k` | O(2ⁿ) | O(n) |
| Balanced parentheses | O(n) | O(n) |

The tree has 2ⁿ leaves, and printing one subsequence costs up to O(n). Space follows the **depth** of the tree, not the number of nodes, because only one root-to-leaf path is on the stack at a time.

## Pitfalls

- A missing or unreachable base case.
- Forgetting to undo a change to a shared list.
- Using `list.remove(nums[idx])` to undo. On a `List<Integer>`, an `int` argument is read as an **index**. Use `list.remove(list.size() - 1)`.
- Placing `return` inside `if (sum == k)`, so non-matching leaves run past the end of the array.
- Ignoring a recursive call's boolean result, which loses the early exit.
- Forgetting that when `k = 0`, the empty subsequence counts as an answer.

## Recognition Checklist

- Can the problem be stated in terms of a smaller version of itself?
- Is there a set of choices at each step (take or skip, or one of many)?
- What is the smallest case you can answer directly?
- What must each call return: nothing, a yes/no, or a count?
- Is any shared state changed that needs undoing?
