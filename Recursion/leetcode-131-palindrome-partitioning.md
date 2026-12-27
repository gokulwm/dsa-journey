# Palindrome Partitioning - LeetCode 131

## The Problem

Given a string `s`, cut it into contiguous pieces so that **every** piece is a palindrome. Return **all** the ways of doing that.

**Example:** `s = "aab"`

- `a | a | b` ✅
- `aa | b` ✅
- `a | ab` ❌ (`ab` is not a palindrome)
- `aab` ❌

Output: `[["a","a","b"], ["aa","b"]]`

The tricky part is that a string of length `n` has `n − 1` gaps, each either cut or not, giving `2^(n−1)` partitions to consider.

---

## Step 1: Brute Force

Try every subset of cut positions using a bitmask, build the pieces, and keep the partition only if all of them are palindromes.

```java
class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> ans = new ArrayList<>();
        int n = s.length();
        for (int mask = 0; mask < (1 << (n - 1)); mask++) {
            List<String> parts = new ArrayList<>();
            int start = 0;
            for (int end = 1; end <= n; end++) {
                if (end == n || (mask & (1 << (end - 1))) != 0) {
                    parts.add(s.substring(start, end));
                    start = end;
                }
            }
            boolean ok = true;
            for (String p : parts) {
                if (!new StringBuilder(p).reverse().toString().equals(p)) {
                    ok = false;
                    break;
                }
            }
            if (ok) ans.add(parts);
        }
        return ans;
    }
}
```

**Time: O(n · 2ⁿ)**. There are 2^(n−1) masks, and each costs O(n) to slice and check.
**Space: O(n)** besides the output.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force decides **all the cuts first** and checks afterwards. Suppose the first piece is `ab`. It isn't a palindrome, yet the brute force still tries every way of cutting the rest of the string behind it, and all of them are dead on arrival.

So decide **one piece at a time**. Choose a first piece; only if it is a palindrome, solve the same problem on what remains. A bad piece removes its entire subtree of partitions in one check. Partitions sharing a prefix also share the work of validating it.

The shape is **choose, explore, un-choose**: add the piece to the current list, recurse on the rest, then remove it so the next choice starts clean. When nothing remains, every piece has already been verified, so the list is an answer. It must be **copied**, because the working list keeps changing.

---

## My Optimized Solution

```java
class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> ans = new ArrayList<>();
        backTrack(s, new ArrayList<String>(), ans);
        return ans;
    }
    boolean isPalin(String s)
    {
        int i = 0;
        int n = s.length();
        while(i <= n - i - 1)
        {
            if(s.charAt(i) != s.charAt(n - i - 1))
                return false;
            i++;
        }
        return true;
    }
    void backTrack(String s, List<String> parted, List<List<String>> ans)
    {
        if(s.length() == 0)
        {
            ans.add(new ArrayList<>(parted));
            return;
        }
        String sub1, sub2;
        for(int i = 1;i <= s.length();i++)
        {
            sub1 = s.substring(0, i);
            sub2 = s.substring(i, s.length());
            if(!isPalin(sub1))
                continue;
            parted.add(sub1);
            backTrack(sub2, parted, ans);
            parted.remove(parted.size() - 1);
        }
    }
}
```

### Walking through the logic

1. **`s`** is always the part still to be cut, and **`parted`** holds the palindromes chosen so far.
2. **`s.length() == 0`** means the whole string is consumed, so a copy of `parted` goes into `ans`.
3. **`for i = 1..s.length()`** tries every possible length for the next piece.
4. **`sub1` / `sub2`** are that piece and the remainder.
5. **`isPalin(sub1)`** compares characters from both ends inward; `continue` prunes the branch.
6. **`add` → `backTrack` → `remove`** chooses the piece, explores, and restores the list.

**Trace on `s = "aab"`:**

| Remaining `s` | `sub1` | Palindrome? | `parted` after choosing | Outcome |
|---|---|---|---|---|
| `aab` | `a` | yes | `[a]` | recurse |
| `ab` | `a` | yes | `[a, a]` | recurse |
| `b` | `b` | yes | `[a, a, b]` | record |
| `ab` | `ab` | no | `[a]` | pruned |
| `aab` | `aa` | yes | `[aa]` | recurse |
| `b` | `b` | yes | `[aa, b]` | record |
| `aab` | `aab` | no | `[]` | pruned |

Result: `[["a","a","b"], ["aa","b"]]` ✅

> **Note (no change made to the code):** `sub2` is built before the palindrome check, so it is wasted whenever the branch is pruned; creating it after the `continue` avoids that. In `isPalin`, `i <= n - i - 1` compares the middle character of an odd-length string with itself, which is harmless; `<` is enough.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (all cut masks) | O(n · 2ⁿ) always | O(n) | Pays the full cost on every input |
| **Backtracking (mine)** | **O(n · 2ⁿ) worst case** | **O(n²)** | Prunes early; suffix copies sit on the stack |
| Backtracking + palindrome DP table | O(n · 2ⁿ) worst case | O(n²) | O(1) checks; pass indices, not suffixes |

Space excludes the output. The worst case cannot improve: for `"aaaa…"` all 2^(n−1) partitions are answers, and writing them out already costs Θ(n · 2ⁿ). Pruning helps on inputs with few palindromes, and the DP table is a refinement of the checking cost, not a better bound.

---

## A Small Thing Worth Noting

Palindromes have a recursive structure: `s[l..r]` is one exactly when `s[l] == s[r]` and `s[l+1..r−1]` is one. That fills the whole table in O(n²):

```java
boolean[][] pal = new boolean[n][n];
for (int l = n - 1; l >= 0; l--)
    for (int r = l; r < n; r++)
        pal[l][r] = s.charAt(l) == s.charAt(r) && (r - l < 2 || pal[l + 1][r - 1]);
```

`l` runs backwards so that `pal[l + 1][...]` is ready when needed.

The follow-up, LC 132 (minimum cuts), shows where the technique changes. Asking for **all** partitions forces enumeration; asking only for the **minimum** lets every suffix be solved once, so DP brings it down to O(n²). **Recognition rule:** "list every way" → backtracking; "count or optimize over ways" → look for DP.
