# Generate Parentheses - LeetCode 22

## The Problem

You're given a number `n`. Produce **every** well-formed string that uses exactly `n` opening and `n` closing parentheses.

"Well-formed" means that, reading left to right, you never close a bracket that hasn't been opened, and by the end nothing is left open.

**Example:** `n = 2`

- `(())` is well-formed ✅
- `()()` is well-formed ✅
- `())(` is not, because the third character closes a bracket that doesn't exist.

Output: `["(())", "()()"]`

The tricky part is that almost all strings of brackets are invalid, so the challenge is to build the valid ones without wasting effort on the rest.

---

## Step 1: Brute Force

Every string of length `2n` is a sequence of binary choices: `(` or `)`. Generate all of them, then keep the ones that pass a validity check.

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();
        generate(new char[2 * n], 0, ans);
        return ans;
    }

    private void generate(char[] cur, int pos, List<String> ans) {
        if (pos == cur.length) {
            if (isValid(cur)) ans.add(new String(cur));
            return;
        }
        cur[pos] = '(';
        generate(cur, pos + 1, ans);
        cur[pos] = ')';
        generate(cur, pos + 1, ans);
    }

    private boolean isValid(char[] cur) {
        int balance = 0;
        for (char c : cur) {
            balance += (c == '(') ? 1 : -1;
            if (balance < 0) return false;
        }
        return balance == 0;
    }
}
```

**Time: O(n · 4ⁿ)**. There are 2²ⁿ = 4ⁿ strings, and checking each one takes up to 2n steps.
**Space: O(n)** auxiliary, for the character array and the recursion stack (the output list is not counted).

The obvious first fix: a valid string has exactly `n` of each bracket, so there is no reason to build a string with more than `n` of either. Keep two counters and stop a branch once a budget is spent.

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();
        generate(new char[2 * n], 0, n, n, ans);
        return ans;
    }

    private void generate(char[] cur, int pos, int openLeft, int closeLeft, List<String> ans) {
        if (pos == cur.length) {
            if (isValid(cur)) ans.add(new String(cur));
            return;
        }
        if (openLeft > 0) {
            cur[pos] = '(';
            generate(cur, pos + 1, openLeft - 1, closeLeft, ans);
        }
        if (closeLeft > 0) {
            cur[pos] = ')';
            generate(cur, pos + 1, openLeft, closeLeft - 1, ans);
        }
    }

    private boolean isValid(char[] cur) {
        int balance = 0;
        for (char c : cur) {
            balance += (c == '(') ? 1 : -1;
            if (balance < 0) return false;
        }
        return true;
    }
}
```

**Time: O(√n · 4ⁿ)**, since there are C(2n, n) ≈ 4ⁿ/√(πn) such strings, each checked in O(n). **Space: O(n)** auxiliary. This is the "Better" tier, but it still finishes strings that went wrong early.

---

## Step 2: Thinking Toward an Optimized Approach

The waste in both versions is **late rejection**. A string that begins with `)` is dead at its very first character, yet we go on to fill every remaining position, in every possible way, before the validity check finally says no.

So ask what the validity check really tests. It tracks a running balance and fails the moment that balance goes negative. Nothing later can repair this, which means **the condition can be enforced while building** instead of verified afterwards.

That gives two rules for extending a prefix. An opening bracket is allowed while we have used **fewer than `n`** of them. A closing bracket is allowed only while there are **more opens than closes**, so there is something for it to match.

These rules are also enough in the other direction. Any prefix that obeys them can always be completed: add the remaining opens, then close everything. So the search has **no dead ends**, every branch ends in an answer, and no final validity check is needed.

One detail falls out of using a single shared buffer: whatever a call's branch added must be removed once that branch is fully explored, so the sibling branch starts from the same prefix.

---

## My Optimized Solution

```java
class Solution {
    
    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();
        StringBuilder str = new StringBuilder();
        backTrackParan(str, 0, 2*n, 0, ans);
        return ans;
    }
    void backTrackParan(StringBuilder str, int curCount, int maxCount, int curOpenCount, List<String> ans)
    {
        int curCloseCount = curCount - curOpenCount;
        int maxOCcount = maxCount / 2;
        if(curOpenCount < maxOCcount)
        {
            str.append("(");
            backTrackParan(str, curCount + 1, maxCount, curOpenCount + 1, ans);
        }
        if(curOpenCount > curCloseCount)
        {
            str.append(")");
            backTrackParan(str, curCount + 1, maxCount, curOpenCount, ans);
        }
        if(curCount == maxCount)
            ans.add(str.toString());
        if(str.length() > 0)
            str.deleteCharAt(str.length() - 1);
    }
}
```

### Walking through the logic

1. **`str`** is the single buffer holding the current prefix. **`curCount`** is its length, **`maxCount`** is `2n`, and **`curOpenCount`** is the number of `(` in it.
2. **`curCloseCount = curCount - curOpenCount`** derives the number of `)` instead of passing a fourth counter.
3. **`curOpenCount < maxOCcount`** is the first rule: open a bracket only while fewer than `n` have been used.
4. **`curOpenCount > curCloseCount`** is the second rule: close only when something is unmatched. In this call, `curOpenCount` stays the same, so the extra length counts as a close.
5. **`curCount == maxCount`** records a finished string. At that length both counts equal `n`, so neither `if` above could have fired.
6. **`str.deleteCharAt(str.length() - 1)`** is the undo step. Each call removes **the character its parent appended to reach it**, just before returning. By the time the parent tries its second branch, the buffer is already restored.
7. **`str.length() > 0`** protects the root call, which has no parent and therefore no character to remove.

**Trace on `n = 2`:**

| Call (`str` on entry) | open / close | Branches taken | Recorded | `str` on return |
|---|---|---|---|---|
| `""` | 0 / 0 | `(` | – | `""` |
| `(` | 1 / 0 | `(`, then `)` | – | `""` |
| `((` | 2 / 0 | `)` | – | `(` |
| `(()` | 2 / 1 | `)` | – | `((` |
| `(())` | 2 / 2 | none | `(())` | `(()` |
| `()` | 1 / 1 | `(` | – | `(` |
| `()(` | 2 / 1 | `)` | – | `()` |
| `()()` | 2 / 2 | none | `()()` | `()(` |

Rows are listed in the order the calls are entered.

Result: `["(())", "()()"]` ✅

> **Note (no change made to the code):** `List` and `ArrayList` need `import java.util.*;`, which LeetCode adds automatically but a local file would not. `curCount` always equals `str.length()`, so that parameter is redundant. The more common style places `deleteCharAt` immediately after each recursive call, which pairs every append with its undo and removes the need for the `length() > 0` guard.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all strings, then check) | O(n · 4ⁿ) | O(n) | Explores every `(` / `)` sequence |
| Better (limit each bracket to `n`) | O(√n · 4ⁿ) | O(n) | Right counts, order still checked at the end |
| **Backtracking with both rules (mine)** | **O(4ⁿ / √n)** | **O(n)** | Builds only valid prefixes |

Space excludes the output list, which takes O(4ⁿ / √n) for any approach.

---

## A Small Thing Worth Noting

The number of answers is the **Catalan number** Cₙ = C(2n, n) / (n + 1): 1, 2, 5, 14, 42 for `n` = 1 to 5. It grows like 4ⁿ / n^1.5, and each answer costs O(n) to copy, which is where O(4ⁿ / √n) comes from. Since the output itself is that large, no algorithm that lists all the strings can be asymptotically faster.

The same numbers count the shapes of binary trees with `n` nodes, the valid push/pop orders of a stack, and the ways to fully parenthesize a product of `n + 1` factors. They share one structure: two kinds of steps, where one kind may never outnumber the other. When a problem has that "never go negative" condition, expect Catalan numbers, and enforce the condition **during** construction. Related problems: LC 20 (Valid Parentheses), LC 32 (Longest Valid Parentheses) and LC 301 (Remove Invalid Parentheses).
