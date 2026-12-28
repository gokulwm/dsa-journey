# Minimum Lights to Illuminate a Road - LeetCode 3964

## The Problem

A road has `n` positions, `0` to `n - 1`. If `lights[i] > 0`, there is already a bulb at `i` that lights every position from `i - lights[i]` to `i + lights[i]` (clipped to the road). If `lights[i] = 0`, there is no bulb there.

You may install new bulbs anywhere. Each new bulb has radius **1**, so a bulb at `j` lights `j - 1`, `j` and `j + 1`. Return the **minimum number of new bulbs** needed to light the whole road.

**Example:** `lights = [0, 0, 1, 0, 3, 0, 0, 0, 0, 0]`

- The bulb at index 2 lights `[1, 3]` ✅
- The bulb at index 4 lights `[1, 7]` ✅
- Positions `0`, `8` and `9` are still dark ❌
- One new bulb covers position `0`, and one more covers `8` and `9`

Output: `2`

The tricky part is not placing the new bulbs, which is a simple greedy. It's finding out **quickly** which positions are already lit, because the existing ranges can be long and overlap heavily.

---

## Step 1: Brute Force

Mark every position each existing bulb reaches. Then sweep left to right, and at the first dark position `i`, place a bulb at `i + 1` so that it covers `i`, `i + 1` and `i + 2`.

```java
class Solution {
    public int minLights(int[] lights) {
        boolean isBright[] = new boolean[lights.length];
        int res = 0;
        for(int i = 0;i < lights.length;i++)
        {
            if(lights[i] != 0)
            {
                for(int j = Math.max(0, i - lights[i]);j <= Math.min(lights.length - 1, i + lights[i]);j++)
                    isBright[j] = true;
            }
        }
        for(int i = 0;i < lights.length;i++)
        {
            if(!isBright[i])
            {
                if(i+1 < lights.length && lights[i+1] == 0)
                {
                    isBright[i] = true;
                    isBright[i+1] = true;
                    if(i+2 < lights.length)
                    isBright[i+2] = true;
                }
                else
                {
                    if(i - 1 >= 0)
                        isBright[i-1] = true;
                    isBright[i] = true;
                }
                res++;
            }
        }
        return res;
    }
}
```

**Time: O(n²)**. Each of up to `n` bulbs may mark up to `n` positions. With `n = 10⁵` this can reach about 10¹⁰ writes, which gives TLE.
**Space: O(n)** for the `isBright` array.


---

## Step 2: Thinking Toward an Optimized Approach

The greedy sweep is already linear. The waste is entirely in the **marking** step: when many ranges overlap, the same positions are set to `true` again and again. A position needs to be lit only once, no matter how many bulbs reach it.

So the idea is to **merge the overlapping ranges first**, and only then mark. After merging, the ranges are disjoint, so their total length is at most `n`.

Merging usually starts by sorting the ranges by left endpoint, but here they arrive ordered by their **centres**, and a later bulb with a large radius can reach further left than earlier ones. A **stack** handles this. Keep disjoint ranges on it, newest on top. When a new range overlaps the top, absorb it, take the combined range off, and compare it with the one underneath. This repeats as far back as the new range reaches.

Checking only `top.right >= new.left` is enough. The new bulb's centre is to the right of every earlier centre, so the new range can never lie completely to the left of an older one.

Two details fall out of this. Each absorbed range disappears for good, so the total merging work is linear. And when a dark position has a lit neighbour on its right, the new bulb still counts once, even though part of its reach overlaps light that is already there.

---

## My Optimized Solution

```java
class Solution {
    public int minLights(int[] lights) {
        boolean isBright[] = new boolean[lights.length];
        int res = 0;
        Deque<List<Integer>> st = new LinkedList<>();
        List<Integer> temp;
        for(int i = 0;i < lights.length;i++)
        {
            if(lights[i] != 0)
            {
                int left = Math.max(0, i-lights[i]);
                int right = Math.min(lights.length-1, i+lights[i]);
                temp = new ArrayList<>(Arrays.asList(left, right));
                while(!st.isEmpty() && st.peek().get(1) >= temp.get(0))
                {
                    st.peek().set(0, Math.min(st.peek().get(0), temp.get(0)));
                    st.peek().set(1, Math.max(st.peek().get(1), temp.get(1)));
                    temp = st.pop();
                }
                st.push(temp);
            }
        }
        while(!st.isEmpty())
        {
            for(int i = st.peek().get(0);i <= st.peek().get(1);i++)
                isBright[i] = true;
            st.pop();
        }

        for(int i = 0;i < lights.length;i++)
        {
            if(!isBright[i])
            {
                if(i+1 < lights.length && !isBright[i+1])
                {
                    isBright[i] = true;
                    isBright[i+1] = true;
                    if(i+2 < lights.length)
                        isBright[i+2] = true;
                }
                else
                    isBright[i] = true;
                res++;
            }
        }
        return res;
    }
}
```

### Walking through the logic

1. **`left` and `right`** turn each existing bulb into the range it lights, clipped to the road.
2. **`st.peek().get(1) >= temp.get(0)`** checks whether the newest stored range overlaps the current one.
3. **The two `set` calls** widen the top range to the union of both. **`temp = st.pop()`** then takes that union off, so it can be compared with the range below.
4. **`st.push(temp)`** stores the final range once nothing else overlaps it.
5. **The draining loop** marks each disjoint range, so no position is marked twice.
6. **The greedy sweep:** the leftmost dark position `i` must be covered by some new bulb. Placing it at `i + 1` covers `i` and reaches as far right as possible.
7. **The `else` branch:** if `i + 1` is already lit (or does not exist), only `i` needs marking. The answer still increases by one.

**Trace on `lights = [0, 0, 1, 0, 3, 0, 0, 0, 0, 0]`:**

Merging:

| i | new range | stack before | action | stack after |
|---|-----------|--------------|--------|-------------|
| 2 | [1, 3] | empty | push | [1, 3] |
| 4 | [1, 7] | [1, 3] | overlaps, merge | [1, 7] |

Greedy sweep, with positions `1` to `7` lit:

| dark i | is i + 1 dark? | newly marked | res |
|--------|----------------|--------------|-----|
| 0 | no | 0 | 1 |
| 8 | yes | 8, 9 | 2 |

Result: `2` ✅

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (mark every range) | O(n²) | O(n) | Re-marks the same positions |
| **Stack Merge + Greedy (mine)** | **O(n)** | **O(n)** | Each range pushed once, absorbed at most once |
| Difference Array + Gap Counting (standard) | O(n) | O(n) | Same order, smaller constants, no merging |

---

## A Small Thing Worth Noting

You don't need to know **which** ranges overlap, only **how many** cover each position. A **difference array** records `+1` where a range starts and `-1` just after it ends, and a prefix sum recovers the coverage count. The order of the ranges stops mattering.

The greedy can also be replaced by arithmetic: a dark stretch of length `L` needs exactly `ceil(L / 3)` bulbs, written as `(L + 2) / 3` in integer division.

```java
class Solution {
    public int minLights(int[] lights) {
        int n = lights.length;

        // Difference array to mark which positions are already covered
        int[] diff = new int[n + 1];
        for (int i = 0; i < n; i++) {
            int radius = lights[i];
            if (radius > 0) {
                int start = Math.max(0, i - radius);
                int end = Math.min(n - 1, i + radius);
                diff[start] += 1;
                diff[end + 1] -= 1;
            }
        }

        // Convert difference array into actual coverage using prefix sums
        boolean[] covered = new boolean[n];
        int sum = 0;
        for (int i = 0; i < n; i++) {
            sum += diff[i];
            covered[i] = sum > 0;
        }

        // Each uncovered segment needs ceil(length / 3) new bulbs
        int bulbsNeeded = 0;
        int i = 0;
        while (i < n) {
            if (!covered[i]) {
                int start = i;
                while (i < n && !covered[i]) {
                    i++;
                }
                int gapLength = i - start;
                bulbsNeeded += (gapLength + 2) / 3;
            } else {
                i++;
            }
        }

        return bulbsNeeded;
    }
}
```

**Recognition rule:** many range updates followed by one read of the final array means difference array. The same idea drives LC 1094 (Car Pooling) and LC 1109 (Corporate Flight Bookings).
