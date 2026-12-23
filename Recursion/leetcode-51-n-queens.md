# N-Queens - LeetCode 51

## The Problem

You're given an `n x n` chessboard and `n` queens. Return **every** way of placing all the queens so that no two attack each other: no shared row, no shared column, no shared diagonal. Each solution is a list of strings, one per row, with `'Q'` for a queen and `'.'` for an empty square.

**Example:** `n = 4`

- `[".Q..", "...Q", "Q...", "..Q."]` ✅
- `["..Q.", "Q...", "...Q", ".Q.."]` ✅

Output: these `2` boards.

The tricky part is that a queen placed now can make a later column impossible, so you need to be able to take a choice back.

---

## Step 1: Brute Force

Since two queens can never share a column, put exactly one queen in each column, try every row for it, and check the board only once it is full.

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> ans = new ArrayList<>();
        place(0, new int[n], ans);
        return ans;
    }

    private void place(int col, int[] rowOf, List<List<String>> ans) {
        int n = rowOf.length;
        if (col == n) {
            if (isValid(rowOf)) ans.add(build(rowOf));
            return;
        }
        for (int r = 0; r < n; r++) {
            rowOf[col] = r;
            place(col + 1, rowOf, ans);
        }
    }

    private boolean isValid(int[] rowOf) {
        for (int a = 0; a < rowOf.length; a++) {
            for (int b = a + 1; b < rowOf.length; b++) {
                if (rowOf[a] == rowOf[b] || Math.abs(rowOf[a] - rowOf[b]) == b - a) return false;
            }
        }
        return true;
    }

    private List<String> build(int[] rowOf) {
        int n = rowOf.length;
        List<String> board = new ArrayList<>();
        for (int r = 0; r < n; r++) {
            char[] line = new char[n];
            Arrays.fill(line, '.');
            for (int c = 0; c < n; c++) {
                if (rowOf[c] == r) line[c] = 'Q';
            }
            board.add(new String(line));
        }
        return board;
    }
}
```

**Time: O(nⁿ · n²)**. There are nⁿ full placements, and validating one compares O(n²) pairs of queens.
**Space: O(n)** auxiliary, for `rowOf` and the recursion stack (output excluded).

The obvious first fix is to stop checking so late. If two queens already clash in the first two columns, every board built on top of them is dead. So check each queen **as it is placed** and abandon the branch immediately:

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> ans = new ArrayList<>();
        place(0, new int[n], ans);
        return ans;
    }

    private void place(int col, int[] rowOf, List<List<String>> ans) {
        int n = rowOf.length;
        if (col == n) {
            ans.add(build(rowOf));
            return;
        }
        for (int r = 0; r < n; r++) {
            if (!isSafe(rowOf, col, r)) continue;
            rowOf[col] = r;
            place(col + 1, rowOf, ans);
        }
    }

    private boolean isSafe(int[] rowOf, int col, int r) {
        for (int c = 0; c < col; c++) {
            if (rowOf[c] == r || Math.abs(rowOf[c] - r) == col - c) return false;
        }
        return true;
    }

    private List<String> build(int[] rowOf) {
        int n = rowOf.length;
        List<String> board = new ArrayList<>();
        for (int r = 0; r < n; r++) {
            char[] line = new char[n];
            Arrays.fill(line, '.');
            for (int c = 0; c < n; c++) {
                if (rowOf[c] == r) line[c] = 'Q';
            }
            board.add(new String(line));
        }
        return board;
    }
}
```

**Time: O(n² · n!)** as an upper bound: O(n!) partial placements survive the row rule, each tries n rows, and each try scans up to n earlier queens. **Space: O(n)** auxiliary. This is the "Better" tier: it prunes early, but still re-reads the earlier queens for every candidate square.

---

## Step 2: Thinking Toward an Optimized Approach

The safety check keeps asking the same thing: "is any earlier queen on this row or on one of these diagonals?" It answers by visiting the queens one by one. But the question never depends on *which* queen is there, only on **whether that line is occupied**. That is a yes/no fact per line, and it can be recorded once, when the queen goes down.

Rows are easy to number. Diagonals need one observation. Moving along one diagonal direction, the row goes down as the column goes up, so **`row + col` stays constant**. Moving along the other, row and column rise together, so **`row - col` stays constant**. Each square therefore belongs to exactly one numbered diagonal of each kind.

On an `n x n` board each kind has `2n - 1` diagonals. `row + col` already runs from `0` to `2n - 2`. `row - col` runs from `-(n - 1)` to `n - 1`, so it has to be shifted before it can index an array.

With three boolean arrays, the safety check becomes three lookups. The price is that the arrays are shared state: whatever is marked on the way down must be **unmarked on the way back**, along with the board square, or a sibling branch will see queens that are no longer there. Columns need no array at all, because the recursion places one queen per column by construction.

---

## My Optimized Solution

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> ans = new ArrayList<>();
        char[][] mat = new char[n][n];
        for(int i = 0;i < n;i++)
        {
            for(int j = 0;j < n;j++)
                mat[i][j] = '.';
        }
        boolean[] row = new boolean[n];
        boolean[] leftDiag = new boolean[2*n - 1];
        boolean[] rightDiag = new boolean[2*n - 1];
        backTrack(n, 0, mat, row, leftDiag, rightDiag, ans);
        return ans;
    }
    void backTrack(int n, int col, char[][] mat, boolean[] row, boolean[] leftDiag, boolean[] rightDiag, List<List<String>> ans)
    {
        if(col == n)
        {
            List<String> arr = new ArrayList<>();
            for(int i = 0;i < n;i++)
                arr.add(new String(mat[i]));
            ans.add(arr);
            return;
        }
        boolean flag = true;
        for(int i = 0;i < n;i++)
        {
            if(row[i] == true || leftDiag[i + col] == true || rightDiag[Math.abs(i - col - (n - 1))] == true)
                continue;
            mat[i][col] = 'Q';
            row[i] = true;
            leftDiag[i + col] = true;
            rightDiag[Math.abs(i - col - (n - 1))] = true;
            backTrack(n, col + 1, mat, row, leftDiag, rightDiag, ans);
            row[i] = false;
            leftDiag[i + col] = false;
            rightDiag[Math.abs(i - col - (n - 1))] = false;
            mat[i][col] = '.';
        }
    }

}
```

### Walking through the logic

1. **`mat`** is the board, filled with `'.'` before the search begins.
2. **`row`**, **`leftDiag`** and **`rightDiag`** record which rows and diagonals are already occupied.
3. **`col == n`** means every column has a queen. Each `char[]` row is copied into a new `String`, so later backtracking cannot change a saved solution.
4. **`for i`** tries every row in the current column.
5. **`leftDiag[i + col]`** identifies the diagonal on which `row + col` is constant.
6. **`Math.abs(i - col - (n - 1))`** identifies the other diagonal. Since `i - col` is at most `n - 1`, the value inside is never positive, so this equals `(n - 1) - (i - col)`, which lies in `0..2n-2`.
7. **Choose:** place `'Q'` and mark all three arrays.
8. **Explore:** recurse into `col + 1`.
9. **Un-choose:** clear the three marks and restore `'.'`.

**Trace on `n = 4`** (rows chosen for columns 0, 1, 2, 3):

| Path so far | What happens next |
|-------------|-------------------|
| [0] | column 1 can use row 2 or 3 |
| [0, 2] | column 2 has no safe row, backtrack |
| [0, 3, 1] | column 3 has no safe row, backtrack |
| [1, 3, 0, 2] | all columns filled, solution 1 ✅ |
| [2, 0, 3, 1] | all columns filled, solution 2 ✅ |
| [3, ...] | every branch dies |

Result: `[["..Q.","Q...","...Q",".Q.."], [".Q..","...Q","Q...","..Q."]]` ✅


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (validate full boards) | O(nⁿ · n²) | O(n) | No pruning |
| Better (prune, scan earlier queens) | O(n² · n!) | O(n) | O(n) safety check |
| **Backtracking + occupancy arrays (mine)** | **O(n · n! + S · n²)** | **O(n²)** | O(1) safety check; keeps a full board |

Here `S` is the number of solutions, and each one costs O(n²) to copy out. Space excludes the output. The `n!` figures are upper bounds, since diagonal pruning removes many more branches.

---

## A Small Thing Worth Noting

The real idea here is **turning a geometric condition into an array index**. "Do these two squares share a diagonal?" becomes "do they have the same `row + col` or the same `row - col`?", and a scan becomes a lookup.

A recognition rule: **"list all valid arrangements" + "each choice restricts later ones" → backtracking, with constraint state that you mark and unmark.** The same shape solves N-Queens II (LC 52), where you only count solutions and need no board, and Sudoku Solver (LC 37), where the occupied sets are per row, column and box. The three boolean arrays can also be packed into three integers as bitmasks, which keeps the same search tree with cheaper constant-factor work.