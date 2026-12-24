# M-Coloring Problem - GeeksforGeeks

## The Problem

You're given an undirected graph as an adjacency list and `m` colours. Decide whether every vertex can be given one of those colours so that **no two adjacent vertices share a colour**.

**Example:** vertices `0..3`, edges `0-1, 1-2, 2-3, 3-0, 0-2` (a square with one diagonal), `m = 3`

- `0 → 1`, `1 → 2`, `2 → 3`, `3 → 2` ✅ every edge joins different colours
- With `m = 2` it is impossible, because `0, 1, 2` form a triangle.

Output: `true`

The tricky part is that a colour which suits a vertex now can leave a later vertex with no colour at all.

---

## Step 1: Brute Force

Give every vertex every colour, and check the edges only once all vertices are coloured.

```java
class Solution {
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        return assign(0, new int[adj.size()], adj, m);
    }

    private boolean assign(int cur, int[] colour, ArrayList<ArrayList<Integer>> adj, int m) {
        if (cur == colour.length)
            return isValid(colour, adj);

        for (int c = 1; c <= m; c++) {
            colour[cur] = c;
            if (assign(cur + 1, colour, adj, m))
                return true;
        }
        return false;
    }

    private boolean isValid(int[] colour, ArrayList<ArrayList<Integer>> adj) {
        for (int u = 0; u < colour.length; u++)
            for (int v : adj.get(u))
                if (colour[u] == colour[v])
                    return false;
        return true;
    }
}
```

**Time: O(m^V · (V + E))**. There are m^V complete colourings, and each check walks the whole adjacency list.
**Space: O(V)**. The colour array and the recursion depth.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force finishes colourings that were doomed early. If vertices `0` and `1` are adjacent and both got colour `1`, no choice for the remaining vertices can repair it, yet all of them are still tried.

The fix is to **test a colour at the moment it is assigned**. Only the new vertex can introduce a new conflict, so there is no need to check the whole graph: **look at that vertex's neighbours and nothing else**. Neighbours that are not coloured yet cannot conflict, and they will check against this vertex when their turn comes. That is why every edge still gets verified exactly where it matters.

If no colour survives the test, the mistake lies in an earlier choice, so the recursion returns failure and the previous vertex tries its next colour. Two details follow. An assignment must be removed when it is undone, or it would block colours for no reason. And since only a yes/no answer is needed, the first full colouring ends the search.

---

## My Optimized Solution

```java
class Solution {
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        
        HashMap<Integer, Integer> colour = new HashMap<>();
        return backTrack(0, m, adj, colour);
    }
    boolean backTrack(int cur, int m, ArrayList<ArrayList<Integer>> adj, HashMap<Integer, Integer> colour)
    {
        if(cur >= adj.size())
            return true;
        for(int c = 1;c <= m;c++)
        {
            boolean check = true;
            for(int neigh : adj.get(cur))
            {
                if(colour.containsKey(neigh) && colour.get(neigh) == c)
                {
                    check = false;
                    break;
                }
            }
            if(check)
            {
                colour.put(cur, c);
                if(backTrack(cur + 1, m, adj, colour)) return true;
                colour.remove(cur);
            }
        }
        return false;
    }
}
```

### Walking through the logic

1. **`colour`** maps each already coloured vertex to its colour.
2. **`cur >= adj.size()`** means every vertex was coloured without conflict.
3. **`for c = 1..m`** tries each colour on vertex `cur`.
4. **The neighbour loop** rejects `c` if any coloured neighbour already uses it, and `break`s at the first conflict.
5. **`colour.put`** then **recurse**. A `true` result is passed straight up.
6. **`colour.remove(cur)`** undoes the choice before the next colour is tried.
7. **`return false`** tells the previous vertex that its choice led nowhere.

**Trace on the example, `m = 3`:**

| Vertex | Coloured neighbours | Colours rejected | Assigned |
|--------|---------------------|------------------|----------|
| 0 | none | none | 1 |
| 1 | 0 → 1 | 1 | 2 |
| 2 | 0 → 1, 1 → 2 | 1, 2 | 3 |
| 3 | 0 → 1, 2 → 3 | 1 | 2 |

Result: `true` ✅

With `m = 2`, vertex 2 has no legal colour. The search backs up through vertex 1 to vertex 0, tries the other colour, fails the same way and returns `false`.


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (check complete colourings) | O(m^V · (V + E)) | O(V) | No pruning |
| **Backtracking with neighbour check (mine)** | **O(m^V · Δ)** | **O(V)** | Δ is the maximum degree; average O(1) map access |
| Backtracking + symmetry breaking | O(m^V · Δ) worst-case bound | O(V) | Skips colourings that differ only in colour names |

---

## A Small Thing Worth Noting

**Colour names are interchangeable.** Swapping colours `1` and `2` everywhere turns one valid colouring into another, so a failed search gets repeated once for every renaming. The `m = 2` case above shows it: trying colour `2` on vertex 0 could never succeed after colour `1` had failed.

The fix is to allow at most **one new colour** at each vertex:

```java
class Solution {
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        return solve(0, 0, new int[adj.size()], adj, m);
    }

    private boolean solve(int cur, int used, int[] colour,
                          ArrayList<ArrayList<Integer>> adj, int m) {
        if (cur == colour.length)
            return true;

        for (int c = 1; c <= Math.min(m, used + 1); c++) {
            if (!isSafe(cur, c, colour, adj))
                continue;
            colour[cur] = c;
            if (solve(cur + 1, Math.max(used, c), colour, adj, m))
                return true;
            colour[cur] = 0;
        }
        return false;
    }

    private boolean isSafe(int cur, int c, int[] colour, ArrayList<ArrayList<Integer>> adj) {
        for (int neigh : adj.get(cur))
            if (colour[neigh] == c)
                return false;
        return true;
    }
}
```

The bigger picture: for `m = 2` this is a bipartiteness test, solvable in O(V + E) with BFS or DFS (LC 785), while for `m ≥ 3` the problem is NP-complete, so no polynomial algorithm is known. Sudoku (LC 37) is the same problem in disguise: 81 vertices, 9 colours, an edge between any two cells sharing a row, column or box, and some vertices coloured in advance. The symmetry trick does not carry over directly there, because the given clues make the digits distinct from one another.
