# Flower Planting With No Adjacent - LeetCode 1042

## The Problem

There are `n` gardens numbered `1` to `n`, and `paths` lists the two-way paths between them. Plant one of **4 flower types** in each garden so that no two gardens joined by a path get the same type. Every garden has **at most 3 paths**, and you may return any valid answer.

**Example:** `n = 3`, `paths = [[1,2],[2,3],[3,1]]`

- Garden 1 gets flower `1` ✅
- Garden 2 gets flower `2` ✅
- Garden 3 gets flower `3` ✅

Output: `[1,2,3]`

It looks like a hard graph-colouring problem. The catch is in the limit of 3 paths per garden.

---

## Step 1: Brute Force

Try all 4 flowers in every garden, and check the paths only once all gardens are planted.

```java
class Solution {
    public int[] gardenNoAdj(int n, int[][] paths) {
        int[] ans = new int[n];
        plant(0, ans, paths);
        return ans;
    }

    private boolean plant(int cur, int[] ans, int[][] paths) {
        if (cur == ans.length)
            return isValid(ans, paths);

        for (int f = 1; f <= 4; f++) {
            ans[cur] = f;
            if (plant(cur + 1, ans, paths))
                return true;
        }
        return false;
    }

    private boolean isValid(int[] ans, int[][] paths) {
        for (int[] p : paths)
            if (ans[p[0] - 1] == ans[p[1] - 1])
                return false;
        return true;
    }
}
```

**Time: O(4ⁿ · (n + p))** as an upper bound, where `p` is the number of paths. There are 4ⁿ assignments and each check reads all paths.
**Space: O(n)**. The answer array and the recursion depth.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force notices a clash only after planting everything. Checking a flower **as it is planted**, against that garden's neighbours only, cuts off a bad choice immediately. That needs an adjacency list, so each garden can find its neighbours without scanning every path.

Then the degree limit changes the picture. A garden has at most **3** neighbours, so they can block at most **3** flower types. There are **4**. So at least one flower is always free, **no matter what was planted earlier**.

That means no choice can ever lead to a dead end. Backtracking is still a correct way to write the search, but its undo branch never runs. Each garden is decided once, by trying at most 4 flowers against at most 3 neighbours, which is constant work.

---

## My Optimized Solution

```java
class Solution {
    public int[] gardenNoAdj(int n, int[][] paths) {
        //building hashmap
        HashMap<Integer, List<Integer>> graph = new HashMap<>();
        for(int i = 1;i <= n;i++)
            graph.put(i, new ArrayList<>());
        for(int i = 0;i < paths.length;i++)
        {
            graph.get(paths[i][0]).add(paths[i][1]);
            graph.get(paths[i][1]).add(paths[i][0]);
        }
        HashMap<Integer, Integer> flower = new HashMap<>();
        int[] ans = new int[n];
        backTrack(1, graph, flower, ans);
        return ans ;
    }
    boolean backTrack(int cur, HashMap<Integer, List<Integer>> graph, HashMap<Integer, Integer> flower, int[] ans)
    {
        if(cur > ans.length)
            return true;
        for(int i = 1;i <= 4;i++)
        {
            boolean check = true;
            for(int adj : graph.get(cur))
            {
                if(flower.containsKey(adj) && flower.get(adj) == i)
                {
                    check = false;
                    break;
                }
            }
            if(check)
            {
                flower.put(cur, i);
                ans[cur - 1] = i;
                if(backTrack(cur + 1, graph, flower, ans))
                    return true;
                flower.remove(cur);
                ans[cur - 1] = 0;
            }
        }
        return false;
    }

}
```

### Walking through the logic

1. **`graph`** is the adjacency list. Each path is added in both directions.
2. **`flower`** records the type planted in each garden so far, and **`ans`** stores the same values in output form.
3. **`cur > ans.length`** means all gardens `1..n` are planted.
4. **`for i = 1..4`** tries each flower, and the neighbour loop rejects one already used next door.
5. **`flower.put`** and **`ans[cur - 1] = i`** plant it. The `- 1` converts the 1-based garden number into an array index.
6. **Recurse** and return `true` on success.
7. **The undo lines** would restore state after a failure. Under this problem's constraints they are never reached.

**Trace on the example:**

| Garden | Planted neighbours | Flowers rejected | Planted |
|--------|--------------------|------------------|---------|
| 1 | none | none | 1 |
| 2 | 1 → 1 | 1 | 2 |
| 3 | 2 → 2, 1 → 1 | 1, 2 | 3 |

Result: `[1,2,3]` ✅

> **Note (no change made to the code):** the imports for `HashMap`, `List` and `ArrayList` are needed in a local file. `ans` already holds everything `flower` does (with `0` meaning unplanted), so the second map is redundant. The recursion goes `n` levels deep, up to 10⁴ here, which a loop would avoid.

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (check complete plantings) | O(4ⁿ · (n + p)) | O(n) | No pruning |
| **Backtracking (mine)** | **O(n + p)** | **O(n + p)** | Never actually backtracks; recursion depth n |
| Greedy loop | O(n + p) | O(n + p) | Same bound, no recursion or second map |

Since each garden has at most 3 paths, `p ≤ 1.5n`, so O(n + p) is simply O(n).

---

## A Small Thing Worth Noting

Because a free flower always exists, a plain greedy loop is enough:

```java
class Solution {
    public int[] gardenNoAdj(int n, int[][] paths) {
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++)
            graph.add(new ArrayList<>());
        for (int[] p : paths) {
            graph.get(p[0] - 1).add(p[1] - 1);
            graph.get(p[1] - 1).add(p[0] - 1);
        }

        int[] ans = new int[n];
        for (int g = 0; g < n; g++) {
            boolean[] used = new boolean[5];
            for (int adj : graph.get(g))
                used[ans[adj]] = true;
            int f = 1;
            while (used[f])
                f++;
            ans[g] = f;
        }
        return ans;
    }
}
```

The general rule: **a graph with maximum degree Δ can always be coloured greedily with Δ + 1 colours.** Here Δ = 3, so 4 colours are guaranteed to work. This is what separates it from the M-Coloring problem, where `m` can be smaller than Δ + 1, a greedy choice can fail and backtracking is really needed. Before writing a search, check whether the constraints already guarantee that it cannot fail.
