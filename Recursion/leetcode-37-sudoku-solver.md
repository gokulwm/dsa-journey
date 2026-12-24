# Sudoku Solver - LeetCode 37

## The Problem

You're given a partially filled `9 × 9` Sudoku board, with `'.'` marking empty cells. Fill it in place so that every row, every column and every `3 × 3` box contains the digits `1` to `9` exactly once. The puzzle is guaranteed to have a single solution.

**Example:** the first row of a puzzle is `5 3 . . 7 . . . .`

- The first empty cell cannot be `3`, `5` or `7` (already in its row) ✅
- It cannot be `8` (already in its column) ✅
- It cannot be `6` or `9` (already in its box) ✅
- That leaves `1`, `2` and `4`, and only one of them can lead to a full solution.

Output (first row of the solved board): `5 3 4 6 7 8 9 1 2`

The tricky part is that a digit can be perfectly legal now and still be wrong, which may only show up dozens of cells later.

---

## Step 1: Brute Force

Fill every empty cell with every digit, and validate the board only once it is completely full.

```java
class Solution {
    public void solveSudoku(char[][] board) {
        fill(board, 0);
    }

    private boolean fill(char[][] board, int cell) {
        if (cell == 81)
            return isValid(board);

        int r = cell / 9, c = cell % 9;
        if (board[r][c] != '.')
            return fill(board, cell + 1);

        for (char d = '1'; d <= '9'; d++) {
            board[r][c] = d;
            if (fill(board, cell + 1))
                return true;
        }
        board[r][c] = '.';
        return false;
    }

    private boolean isValid(char[][] board) {
        boolean[][] seen = new boolean[27][9];
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                int d = board[r][c] - '1';
                int box = (r / 3) * 3 + c / 3;
                if (seen[r][d] || seen[9 + c][d] || seen[18 + box][d])
                    return false;
                seen[r][d] = seen[9 + c][d] = seen[18 + box][d] = true;
            }
        }
        return true;
    }
}
```

**Time: O(9^m · 81)**, where `m` is the number of empty cells. There are 9^m full boards and each takes 81 reads to validate.
**Space: O(m)** recursion depth.

This is unusable on a real puzzle. The obvious first fix is to reject a digit the moment it conflicts, by scanning its row, column and box before placing it:

```java
class Solution {
    public void solveSudoku(char[][] board) {
        solve(board, 0);
    }

    private boolean solve(char[][] board, int cell) {
        if (cell == 81)
            return true;

        int r = cell / 9, c = cell % 9;
        if (board[r][c] != '.')
            return solve(board, cell + 1);

        for (char d = '1'; d <= '9'; d++) {
            if (!isSafe(board, r, c, d))
                continue;
            board[r][c] = d;
            if (solve(board, cell + 1))
                return true;
            board[r][c] = '.';
        }
        return false;
    }

    private boolean isSafe(char[][] board, int r, int c, char d) {
        for (int k = 0; k < 9; k++) {
            if (board[r][k] == d || board[k][c] == d)
                return false;
            if (board[3 * (r / 3) + k / 3][3 * (c / 3) + k % 3] == d)
                return false;
        }
        return true;
    }
}
```

**Time: O(9^m · 27)** as an upper bound, **Space: O(m)**. This is the "Better" tier: dead branches are cut early, but every attempt re-reads up to 27 cells.

---

## Step 2: Thinking Toward an Optimized Approach

The pruned version asks the same thing over and over: "is this digit already in this row, column or box?" It answers by re-reading the board, even though almost nothing has changed since the last time it looked. Each placement changes exactly **one row, one column and one box**.

So the answer can be **maintained instead of recomputed**. Keep a set of used digits for each of the 9 rows, 9 columns and 9 boxes. Load them once from the given clues, add to three sets when a digit is placed, and remove from the same three when it is undone. A safety test becomes three lookups.

The one piece of arithmetic needed is mapping a cell to its box. The rows split into three bands and the columns into three stacks, and the pair (band, stack) identifies the box.

Two details follow from the reasoning. First, this problem wants **one** solution and wants it left on the board, so the recursion should return a success flag and stop undoing as soon as it succeeds. Second, on failure the board cell and all three sets must be restored together, or they will disagree.

---

## My Optimized Solution

```java
class Solution {
    public void solveSudoku(char[][] board) 
    {
        HashMap<Integer, HashSet<Integer>> rowCheck = new HashMap<>();
        for(int i = 1;i < 10;i++)
            rowCheck.put(i, new HashSet<Integer>());
        HashMap<Integer, HashSet<Integer>> colCheck = new HashMap<>();
        for(int i = 1;i < 10;i++)
            colCheck.put(i, new HashSet<Integer>());
        HashMap<Integer, HashSet<Integer>> boxCheck = new HashMap<>();
        for(int i = 1;i < 10;i++)
            boxCheck.put(i, new HashSet<Integer>());
        int num;
        for(int i = 0;i < 9;i++)
        {
            for(int j = 0;j < 9;j++)
            {
                if(board[i][j] == '.')
                    continue;
                num = board[i][j] - '0';
                rowCheck.get(i+1).add(num);
                colCheck.get(j + 1).add(num);
                boxCheck.get(boxNumCalc(i, j)).add(num);
            }
                
        }
        backTrack(0, 0, board, rowCheck, colCheck, boxCheck);
    }
    boolean backTrack(int row, int col, char[][] board, HashMap<Integer, HashSet<Integer>> rowCheck, HashMap<Integer, HashSet<Integer>> colCheck, HashMap<Integer, HashSet<Integer>> boxCheck)
    {
        if(col >= 9)
        { 
            col = 0;
            row += 1;
        }
        if(row == 9)
            return true;
        if(board[row][col] != '.')
            return backTrack(row, col+1, board, rowCheck, colCheck, boxCheck);
        else
        {
            int boxNum = boxNumCalc(row, col);
            for(int i = 1;i <= 9;i++)
            {
                if(!rowCheck.get(row + 1).contains(i) && !colCheck.get(col + 1).contains(i) && !boxCheck.get(boxNum).contains(i))
                {
                    board[row][col] = (char)(i + '0');
                    rowCheck.get(row+1).add(i);
                    colCheck.get(col+1).add(i);
                    boxCheck.get(boxNum).add(i);
                    if(backTrack(row , col+1, board, rowCheck, colCheck, boxCheck))
                        return true;
                    rowCheck.get(row+1).remove(i);
                    colCheck.get(col+1).remove(i);
                    boxCheck.get(boxNum).remove(i);
                    board[row][col] = '.';
                }
            }
        }
        return false;
    }
    int boxNumCalc(int i, int j)
    {
        int boxNum;
        if(i < 3)
        {
            if(j < 3)
                boxNum = 1;
            else if(j < 6)
                boxNum = 2;
            else
                boxNum = 3;
        }
        else if(i < 6)
        {
            if(j < 3)
                boxNum = 4;
            else if(j < 6)
                boxNum = 5;
            else
                boxNum = 6;
        }
        else
        {
            if(j < 3)
                boxNum = 7;
            else if(j < 6)
                boxNum = 8;
            else 
                boxNum = 9;
        }
        return boxNum;
    }
}
```

### Walking through the logic

1. **`rowCheck`, `colCheck`, `boxCheck`** each map a unit number from 1 to 9 to the set of digits already used in it.
2. **The initial double loop** loads every given clue into the three sets it belongs to.
3. **`if(col >= 9)`** wraps to the start of the next row, so the recursion walks the board in reading order.
4. **`if(row == 9) return true`** means every cell has been filled consistently.
5. **`board[row][col] != '.'`** skips clues (and nothing else needs updating for them).
6. **The `contains` test** allows digit `i` only if its row, column and box are all free of it.
7. **Place, then recurse.** **`return true`** passes success straight up the stack, leaving the board filled.
8. **Otherwise undo** all three sets and reset the cell. If no digit works, **`return false`** tells the previous empty cell to try its next digit.
9. **`boxNumCalc`** numbers the boxes 1 to 9 in reading order.

**Trace on the first empty cell `(0, 2)` of LeetCode's sample board** (candidates `1`, `2`, `4`):

| Digit at (0, 2) | Passes the set test? | What happens deeper | Outcome |
|-----------------|----------------------|---------------------|---------|
| 1 | yes | Every continuation eventually hits a cell with no legal digit | undone |
| 2 | yes | Same | undone |
| 3 | no (row and box) | – | skipped |
| 4 | yes | The rest of the board fills | kept |

Result: first row `5 3 4 6 7 8 9 1 2` ✅

> **Note (no change made to the code):** `HashMap` and `HashSet` need `import java.util.*;`, which LeetCode adds automatically. The solution is correct, but the containers are heavier than the data requires: the keys are fixed integers 1 to 9, so arrays would do, and `boxNumCalc` reduces to `(i / 3) * 3 + j / 3 + 1`.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (validate full boards) | O(9^m · 81) | O(m) | No pruning |
| Better (prune by scanning) | O(9^m · 27) | O(m) | Re-reads the board per attempt |
| **Backtracking + HashSets (mine)** | **O(9^m)** | **O(m)** | O(1) average safety test; hashing and boxing overhead |
| Bitmasks + fewest-candidates cell | O(9^m · 81) worst case | O(m) | Scans to choose a cell, but usually explores far fewer branches |

`m` is at most 81, and the 27 sets have a fixed maximum size, so in strict terms everything here is bounded by a constant. Writing the bounds in terms of `m` is what makes the approaches comparable.

---

## A Small Thing Worth Noting

Your sets make each **check** cheap, but they do not change **which** branches get explored. Cells are still taken in reading order. A much bigger lever is to always fill the empty cell with the **fewest candidates** next. A cell with one candidate involves no guessing, and a cell with zero exposes a dead end immediately.

With bitmasks, a cell's candidates come from one expression:

```java
class Solution {
    private final int[] rows = new int[9], cols = new int[9], boxes = new int[9];

    public void solveSudoku(char[][] board) {
        for (int r = 0; r < 9; r++)
            for (int c = 0; c < 9; c++)
                if (board[r][c] != '.')
                    toggle(r, c, 1 << (board[r][c] - '1'));
        solve(board);
    }

    private void toggle(int r, int c, int bit) {
        rows[r] ^= bit;
        cols[c] ^= bit;
        boxes[(r / 3) * 3 + c / 3] ^= bit;
    }

    private boolean solve(char[][] board) {
        int bestR = -1, bestC = -1, bestMask = 0, bestCount = 10;
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                if (board[r][c] != '.')
                    continue;
                int free = 0x1FF & ~(rows[r] | cols[c] | boxes[(r / 3) * 3 + c / 3]);
                int count = Integer.bitCount(free);
                if (count < bestCount) {
                    bestR = r;
                    bestC = c;
                    bestMask = free;
                    bestCount = count;
                }
            }
        }
        if (bestR == -1)
            return true;

        while (bestMask != 0) {
            int bit = bestMask & -bestMask;
            bestMask -= bit;
            board[bestR][bestC] = (char) ('1' + Integer.numberOfTrailingZeros(bit));
            toggle(bestR, bestC, bit);
            if (solve(board))
                return true;
            toggle(bestR, bestC, bit);
            board[bestR][bestC] = '.';
        }
        return false;
    }
}
```

The recognition rule: **in constraint-satisfaction backtracking, there are two separate levers: how fast you test a choice, and which variable you decide first.** Compare this with N-Queens II (LC 52), which counts every solution and so always undoes its choice. Here the search stops at the first success, and the `boolean` return is what protects the finished board from being undone.
