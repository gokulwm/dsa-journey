# N-Queens II - LeetCode 52

## The Problem

Place `n` queens on an `n × n` chessboard so that no two attack each other, meaning no two share a row, a column or a diagonal. Return **how many** distinct ways this can be done. You don't need to build the boards, only count them.

**Example:** `n = 4`

- Queens in rows `1, 3, 0, 2` (listed column by column) ✅
- Queens in rows `2, 0, 3, 1` ✅
- Every other arrangement has at least one attacking pair.

Output: `2`

The tricky part is that each queen restricts all later ones, so a choice that looks fine now can turn out to be a dead end several columns later.

---

## Step 1: Brute Force

Every valid solution has exactly one queen per column. So try every row for every column, and check the full board only once it's complete.

```java
class Solution {
    public int totalNQueens(int n) {
        return generate(0, new int[n]);
    }

    private int generate(int col, int[] queens) {
        if (col == queens.length)
            return isValid(queens) ? 1 : 0;

        int count = 0;
        for (int row = 0; row < queens.length; row++) {
            queens[col] = row;
            count += generate(col + 1, queens);
        }
        return count;
    }

    private boolean isValid(int[] queens) {
        for (int i = 0; i < queens.length; i++) {
            for (int j = i + 1; j < queens.length; j++) {
                if (queens[i] == queens[j] || Math.abs(queens[i] - queens[j]) == j - i)
                    return false;
            }
        }
        return true;
    }
}
```

**Time: O(nⁿ · n²)**. There are nⁿ complete boards, and each check compares O(n²) pairs.
**Space: O(n)**. The `queens` array and a recursion depth of n.

The obvious first fix is to stop building on a broken board. If the first two queens already attack each other, nothing placed afterwards can repair it. So check each queen as it is placed, against the earlier ones only:

```java
class Solution {
    public int totalNQueens(int n) {
        return solve(0, new int[n]);
    }

    private int solve(int col, int[] queens) {
        if (col == queens.length)
            return 1;

        int count = 0;
        for (int row = 0; row < queens.length; row++) {
            if (isSafe(queens, col, row)) {
                queens[col] = row;
                count += solve(col + 1, queens);
            }
        }
        return count;
    }

    private boolean isSafe(int[] queens, int col, int row) {
        for (int prev = 0; prev < col; prev++) {
            if (queens[prev] == row || Math.abs(queens[prev] - row) == col - prev)
                return false;
        }
        return true;
    }
}
```

**Time: O(n! · n²)** as an upper bound, **Space: O(n)**. This is the "Better" tier: whole subtrees are pruned, but every safety test still rescans all earlier queens.

---

## Step 2: Thinking Toward an Optimized Approach

The pruned version keeps asking "does any earlier queen attack this square?" and answers it by visiting those queens one at a time. But the question doesn't care **which** queen is attacking. It only cares whether the square's **row** or either of its **diagonals** is already taken. That is three yes/no facts, and facts like these can be stored instead of recomputed.

Rows are easy to index. Diagonals need one observation: **every diagonal has an invariant**. Moving one step along one direction raises the column and lowers the row, so `col + row` never changes. Moving along the other direction raises both, so `col - row` never changes. Each invariant is therefore a name for its diagonal.

An `n × n` board has `2n - 1` diagonals in each direction. `col + row` already runs from `0` to `2n - 2`, so it works directly as an array index. `col - row` runs from `-(n - 1)` to `n - 1`, so it has to be shifted into the same non-negative range.

Now a safety test is three array reads. Two details follow from this. First, no column array is needed, because the recursion places exactly one queen per column. Second, the arrays are shared by every branch, so whatever is marked before the recursive call must be unmarked after it.

---

## My Optimized Solution

```java
class Solution {
    public int totalNQueens(int n) {
        boolean[] row = new boolean[n];
        boolean[] leftDiag = new boolean[2*n - 1];
        boolean[] rightDiag = new boolean[2*n - 1];
        return backTrack(0, n, row, leftDiag, rightDiag);
    }
    int backTrack(int col, int n, boolean[] row, boolean[] leftDiag, boolean[] rightDiag)
    {
        if(col == n)
            return 1;
        int count = 0;
        for(int rowIdx = 0;rowIdx < n;rowIdx++)
        {
            if(row[rowIdx] || leftDiag[col + rowIdx] || rightDiag[Math.abs(rowIdx - col - (n - 1))])
                continue;
            row[rowIdx] = true;
            leftDiag[col + rowIdx] = true;
            rightDiag[Math.abs(rowIdx - col - (n - 1))] = true;
            count += backTrack(col + 1, n, row, leftDiag, rightDiag);
            row[rowIdx] = false;
            leftDiag[col + rowIdx] = false;
            rightDiag[Math.abs(rowIdx - col - (n - 1))] = false;
        }
        return count;
    }
}
```

### Walking through the logic

1. **`row`, `leftDiag`, `rightDiag`** record which rows and diagonals are occupied by the queens placed so far.
2. **`if(col == n) return 1`** means all `n` columns received a queen safely, so this path is exactly one solution.
3. **`for rowIdx`** tries every row in the current column.
4. **`leftDiag[col + rowIdx]`** identifies one diagonal direction by its sum.
5. **`Math.abs(rowIdx - col - (n - 1))`** identifies the other. Since `rowIdx - col` is at most `n - 1`, the expression inside is never positive, so the result always equals `col - rowIdx + (n - 1)`.
6. **`continue`** skips the square if any of the three lines is taken.
7. **Mark, recurse, unmark**: `count += backTrack(col + 1, ...)` adds up the solutions below this placement, then the three flags are cleared so the next row starts from a clean state.

**Trace on `n = 4`** (grouped by the queen's row in column 0):

| Row in column 0 | What happens | Solutions |
|-----------------|--------------|-----------|
| 0 | Column 1 allows rows 2 and 3, and both branches run out of safe squares | 0 |
| 1 | Rows `1, 3, 0, 2` | 1 |
| 2 | Rows `2, 0, 3, 1` | 1 |
| 3 | Mirror image of row 0 | 0 |

Result: `2` ✅

> **Note (no change made to the code):** `leftDiag` and `rightDiag` are just labels for the two directions. `Math.abs` works correctly here, but only because its argument is never positive; writing `col - rowIdx + n - 1` would state the intent more directly.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (check complete boards) | O(nⁿ · n²) | O(n) | No pruning |
| Better (prune, rescan earlier queens) | O(n! · n²) | O(n) | O(n) safety test |
| **Backtracking + boolean arrays (mine)** | **O(n! · n)** | **O(n)** | O(1) safety test |
| Bitmask backtracking | O(n!) | O(n) | Visits only safe squares; smaller constant factor |

The factorial figures are upper bounds. Diagonal pruning removes far more of the search tree than they suggest.

---

## A Small Thing Worth Noting

The three boolean arrays are really three **sets of small integers**, and such a set fits in the bits of one `int`. That gives the bitmask version:

```java
class Solution {
    public int totalNQueens(int n) {
        return solve((1 << n) - 1, 0, 0, 0);
    }

    private int solve(int full, int rows, int d1, int d2) {
        if (rows == full)
            return 1;

        int count = 0;
        int free = full & ~(rows | d1 | d2);
        while (free != 0) {
            int bit = free & -free;
            free -= bit;
            count += solve(full, rows | bit, (d1 | bit) << 1, (d2 | bit) >> 1);
        }
        return count;
    }
}
```

Shifting `d1` and `d2` by one at each column moves every diagonal attack to the row it threatens next. `free & -free` picks out the lowest safe row, and because the masks are passed by value, there is nothing to undo.

The recognition rule: **when constraints live on a few lines or groups and `n` is small, store "is this line taken?" instead of rescanning placements.** The same idea drives Sudoku Solver (LC 37), with sets for rows, columns and boxes. LC 51 (N-Queens) is the same search, but it also has to record the board at each leaf.
