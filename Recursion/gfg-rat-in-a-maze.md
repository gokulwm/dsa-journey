# Rat in a Maze - GeeksforGeeks

## The Problem

You're given a grid `maze` of `1`s (open) and `0`s (blocked). A rat starts at the top-left cell and wants to reach the bottom-right cell, moving **D**own, **L**eft, **R**ight or **U**p through open cells, never visiting a cell twice in the same path. Return **every** such path as a string of moves, in lexicographical order.

**Example:**

```
maze = 1 0 0 0
       1 1 0 1
       1 1 0 0
       0 1 1 1
```

- `DDRDRR` reaches the destination ✅
- `DRDDRR` reaches the destination ✅

Output: `["DDRDRR", "DRDDRR"]`

The tricky part is that all four directions are allowed, so without remembering where you've been, the rat can walk in circles forever.

---

## Step 1: Brute Force

Generate every move string that could possibly be a path, then simulate each one. A path that never repeats a cell has at most `rows × cols − 1` moves, which bounds the search.

```java
class Solution {
    private static final char[] DIRS = {'D', 'L', 'R', 'U'};

    public ArrayList<String> ratInMaze(int[][] maze) {
        ArrayList<String> ans = new ArrayList<>();
        generate("", maze.length * maze[0].length - 1, maze, ans);
        return ans;
    }

    void generate(String path, int maxLen, int[][] maze, ArrayList<String> ans) {
        if (isValid(path, maze)) ans.add(path);
        if (path.length() == maxLen) return;
        for (char d : DIRS) generate(path + d, maxLen, maze, ans);
    }

    boolean isValid(String path, int[][] maze) {
        int n = maze.length, m = maze[0].length;
        boolean[][] seen = new boolean[n][m];
        int i = 0, j = 0;
        if (maze[0][0] == 0) return false;
        seen[0][0] = true;
        for (char d : path.toCharArray()) {
            if (d == 'D') i++;
            else if (d == 'U') i--;
            else if (d == 'L') j--;
            else j++;
            if (i < 0 || j < 0 || i >= n || j >= m || maze[i][j] == 0 || seen[i][j]) return false;
            seen[i][j] = true;
        }
        return i == n - 1 && j == m - 1;
    }
}
```

**Time: O(4^(nm) · nm)**, where the grid is `n × m`. There are O(4^(nm)) strings, and each takes up to `nm` steps to simulate.
**Space: O(nm)** besides the output, for the recursion, the `seen` grid and the current string (the immutable prefixes held on the stack add up to O((nm)²)).

---

## Step 2: Thinking Toward an Optimized Approach

The brute force builds a whole string before asking whether it was any good. If the very first move walks into a wall, it still generates **every string that begins with that move**, and each one is doomed for the same reason. It also re-simulates shared prefixes from the start again and again.

The fix is to **check each move at the moment it is made**. Walk the maze while building the string: if a step leaves the grid, hits a wall or revisits a cell, abandon it immediately, and the entire subtree of strings behind it disappears. The rat's position and visited cells are carried down the recursion, so no prefix is ever replayed.

The important subtlety is that **"visited" belongs to the current path, not to the whole search**. A cell used by one route must be available to a different route. So a cell is marked on the way in and **unmarked on the way out**, and the move character is removed in the same way. That choose, explore, un-choose rhythm is backtracking.

Two details follow from this. Trying directions in the order `D, L, R, U` (alphabetical) means paths are discovered already sorted, so no sort is needed. And reaching the destination ends that branch, because a path cannot leave it and come back without visiting it twice.

---

## My Optimized Solution

```java
class Solution {
    public ArrayList<String> ratInMaze(int[][] maze) {
        int[][] visited = new int[maze.length][maze[0].length];
        ArrayList<String> ans = new ArrayList<>();
        backTrack(0, 0, maze, visited, new StringBuilder(), ans);
        return ans;
    }
    void backTrack(int i, int j, int[][] maze, int[][] visited, StringBuilder str, ArrayList<String> ans)
    {
        if(i < 0 || j < 0 || i >= maze.length || j >= maze[0].length || visited[i][j] == 1 || maze[i][j] == 0)
            return;
        if(i == maze.length - 1 && j == maze[0].length - 1)
        {
            ans.add(str.toString());
            return;
        }
        visited[i][j] = 1;
        str.append("D");
        backTrack(i+1, j, maze, visited, str, ans);
        str.deleteCharAt(str.length()-1);
        str.append("L");
        backTrack(i, j-1, maze, visited, str, ans);
        str.deleteCharAt(str.length()-1);
        str.append("R");
        backTrack(i, j+1, maze, visited, str, ans);
        str.deleteCharAt(str.length()-1);
        str.append("U");
        backTrack(i-1, j, maze, visited, str, ans);
        str.deleteCharAt(str.length()-1);
        visited[i][j] = 0;
    }
}
```

### Walking through the logic

1. **`visited`** marks the cells on the current path, **`str`** holds the moves taken so far, and **`ans`** collects complete paths.
2. **The guard clause** rejects out-of-bounds, already-visited and blocked cells in one place. The bounds checks come first, so the array accesses after them are safe.
3. **The destination check** records `str.toString()`, a snapshot copy, since `str` keeps changing afterwards. It sits after the guard, so a blocked destination is never counted.
4. **`visited[i][j] = 1`** claims the cell for this path.
5. **Each `append` → `backTrack` → `deleteCharAt` triple** tries one direction and restores the string, in the order `D, L, R, U`.
6. **`visited[i][j] = 0`** releases the cell so other paths can use it.

**Trace on a fully open 2×2 maze:**

| Current cell | Move tried | Outcome | `str` at that moment |
|---|---|---|---|
| (0,0) | D | go to (1,0) | `D` |
| (1,0) | D, L | out of bounds | `DD`, `DL` |
| (1,0) | R | destination, record | `DR` |
| (1,0) | U | (0,0) already visited | `DU` |
| (0,0) | L | out of bounds | `L` |
| (0,0) | R | go to (0,1) | `R` |
| (0,1) | D | destination, record | `RD` |
| (0,1) | L, R, U | visited or out of bounds | `RL`, `RR`, `RU` |

Result: `["DR", "RD"]` ✅


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (generate all strings, then validate) | O(4^(nm) · nm) | O((nm)²) | Explores doomed prefixes |
| **Backtracking with visited grid (mine)** | **O(3^(nm) · nm)** | **O(nm)** | Prunes at the first bad move |

Space excludes the output. The `3` is because, after the first move, the cell just left is already visited, leaving at most three choices. The extra `nm` covers copying a path into `ans`. This is a loose upper bound; walls and dead ends cut it sharply.

---

## A Small Thing Worth Noting

It's tempting to memoize on `(i, j)`, but that is **wrong** here. What can be reached from a cell depends on which cells the current path has already used, so the same `(i, j)` can have different answers on different visits. Compare a maze where you may only move `D` and `R`: no cycle is possible, the history stops mattering, and DP works.

The remaining waste is exploring regions that can no longer reach the destination. A DFS/BFS reachability check over unvisited cells before recursing would prune those, at O(nm) extra per call; it pays off only when such traps are large.

**Recognition rule:** "list **all** paths" + "no revisiting" → backtracking with mark and unmark. Related variations: Word Search (LC 79), Unique Paths III (LC 980).
