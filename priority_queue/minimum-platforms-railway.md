# Minimum Number of Platforms Required for a Railway - Problem 0 (Not on LeetCode)

## The Problem

You're given the arrival and departure times of `n` trains at a single railway station. Find the **minimum number of platforms** needed so that no train ever has to wait for a platform. A train occupies a platform from its arrival time through its departure time, and a platform can only be reused by a later train if that train arrives **strictly after** the previous one has left.

**Example:** `Arrival = [900, 940, 950, 1100, 1500, 1800]`, `Departure = [910, 1200, 1120, 1130, 1900, 2000]` (times in HHMM format)

- Train 1 (900 → 910) is gone before train 2 arrives, so they can share a platform.
- Trains 2, 3 and 4 (940 → 1200, 950 → 1120, 1100 → 1130) are all in the station at 1100, so they need 3 platforms at once.
- Trains 5 and 6 (1500 → 1900, 1800 → 2000) overlap each other, but only two trains are present at that time.

Output: `3`

The tricky part is that we don't need to decide *which* train goes on *which* platform. We only need the largest number of trains that are in the station at the same moment.

---

## Step 1: Brute Force

The answer is the peak number of simultaneous trains, and that peak always occurs at the moment some train arrives (the count only goes up when someone arrives). So for every train `i`, count how many trains are present at `Arrival[i]`: those that arrived no later than `i` and haven't left before `i` arrives.

```java
class Solution {
    public int findPlatform(int[] Arrival, int[] Departure) {
        int n = Arrival.length;
        int maxPlatforms = 1;
        for (int i = 0; i < n; i++) {
            int platforms = 1;
            for (int j = 0; j < n; j++) {
                if (i != j && Arrival[j] <= Arrival[i] && Arrival[i] <= Departure[j])
                    platforms++;
            }
            maxPlatforms = Math.max(maxPlatforms, platforms);
        }
        return maxPlatforms;
    }
}
```

**Time: O(n²)**. For each of the `n` trains, we scan all `n` trains to see who overlaps it.
**Space: O(1)**. Only a couple of integer variables.

---

## Step 2: Thinking Toward an Optimized Approach

The brute force re-asks "who is in the station right now?" from scratch for every arrival, scanning the full list each time. But the answer to that question changes very little from one arrival to the next: a few trains have left, one new train has come in. The work is being thrown away and redone.

The fix starts with **sorting by arrival time**. Once trains are processed in the order they arrive, we only ever add one train at a time, so we can *maintain* the set of trains currently in the station instead of recomputing it. What we need to track for each train in the station is just its **departure time**, because that's the only thing that decides when its platform frees up.

Now the question at each new arrival is: "has any platform been freed before this train shows up?" The platform most likely to be free is the one whose train **departs earliest**. That is exactly what a **min-heap of departure times** gives us: the smallest departure is always on top, available in O(1), and removing or inserting costs O(log n). If the earliest departure is before the new arrival, that train has left and we can discard it (and any others that left too). Then the new train takes its place in the heap. The heap's size at any moment is the number of platforms in use, and the answer is the largest size it ever reaches.

One detail falls out of this: sorting only the arrival array would scramble the pairing between arrivals and departures. Each departure must stay attached to its own train, so we need to reorder the departures using the same ordering that sorted the arrivals.

---

## My Optimized Solution

```java
class Solution {
    public int findPlatform(int[] Arrival, int[] Departure) {
        Integer tempind[] = new Integer[Departure.length];
        for(int i = 0;i < tempind.length;i++)
            tempind[i] = i;
        Arrays.sort(tempind, (a, b)->Integer.compare(Arrival[a], Arrival[b]));
        int newDep[] = new int[Departure.length];
        for(int i = 0;i < newDep.length;i++)
            newDep[i] = Departure[tempind[i]];
        Arrays.sort(Arrival);
        PriorityQueue<Integer> plat = new PriorityQueue<>();
        plat.offer(newDep[0]);
        int count = 1;
        for(int i = 1;i < Arrival.length;i++)
        {
            if(Arrival[i] > plat.peek())
            {
                while(!plat.isEmpty() && plat.peek() < Arrival[i])
                    plat.poll();
                plat.offer(newDep[i]);
            }
            else
            {
                plat.offer(newDep[i]);
                count = Math.max(count, plat.size());
            }

        }
        return count;
    }
}
```

### Walking through the logic

1. **`tempind`** holds the indices `0..n-1`. Sorting it with the comparator **`Arrival[a] vs Arrival[b]`** gives the train order by arrival time, without touching the arrays yet. It is `Integer[]` (boxed) because `Arrays.sort` with a comparator needs objects.
2. **`newDep[i] = Departure[tempind[i]]`** rebuilds the departures in that same arrival order, so `newDep[i]` is the departure time of the train that arrives `i`-th. This keeps every train's arrival and departure paired.
3. **`Arrays.sort(Arrival)`** sorts the arrival times in place. This happens *after* the index sort, which matters: the comparator reads the original `Arrival`, so sorting it earlier would break the pairing.
4. **`plat`** is a min-heap of departure times for the trains currently occupying platforms. The first train goes in and **`count = 1`**.
5. For each next train, **`Arrival[i] > plat.peek()`** checks whether the earliest-departing train has already left before this one arrives.
6. If yes, **`while (plat.peek() < Arrival[i]) plat.poll()`** removes every train that has departed by now, then **`plat.offer(newDep[i])`** adds the new train. The heap can only stay the same size or shrink here, so `count` doesn't need updating.
7. If no, nobody has left yet, so the new train needs a fresh platform: **`offer`** it and update **`count = Math.max(count, plat.size())`**.

**Trace on the example** (already sorted by arrival, so `newDep = Departure`):

| i | Arrival[i] | plat.peek() | Arrival[i] > peek? | Action | Heap after | count |
|---|-----------|-------------|---------------------|--------|------------|-------|
| 0 | 900 | – | – | offer 910 | {910} | 1 |
| 1 | 940 | 910 | yes | poll 910, offer 1200 | {1200} | 1 |
| 2 | 950 | 1200 | no | offer 1120 | {1120, 1200} | 2 |
| 3 | 1100 | 1120 | no | offer 1130 | {1120, 1130, 1200} | 3 |
| 4 | 1500 | 1120 | yes | poll 1120, 1130, 1200, offer 1900 | {1900} | 3 |
| 5 | 1800 | 1900 | no | offer 2000 | {1900, 2000} | 3 |

Result: `3` ✅

> **Note (no change made to the code):**
> - `Arrays` and `PriorityQueue` need `import java.util.*;`, which the judge adds automatically but a local file would not.
> - `Arrays.sort(Arrival)` mutates the caller's input array. That is harmless on a judge, but worth knowing.
> - `newDep[0]` assumes `n >= 1`; an empty input would throw `ArrayIndexOutOfBoundsException`.
> - The strict `>` means a train arriving at the exact minute another departs is treated as needing its own platform. That matches the usual statement of this problem, but it is an assumption worth checking against the problem's wording.
> - The index-sort step uses boxed `Integer` objects and extra arrays (`tempind`, `newDep`). That costs O(n) extra space and is the main thing a simpler approach avoids (see the last section).

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (count overlaps at each arrival) | O(n²) | O(1) | Rescans every train for every arrival |
| **Sort by arrival + Min-Heap of departures (mine)** | **O(n log n)** | **O(n)** | Maintains the set of occupied platforms; extra arrays and boxed indices |
| Sort both arrays separately + Two Pointers | O(n log n) | O(1) extra* | Same time as mine, less space, shorter code |

*Ignoring the space used internally by the sort. This row is the better one, so my heap solution is not the optimal version, though it is correct and has the same time complexity.

---

## A Small Thing Worth Noting

The heap solution tracks *which* departure belongs to *which* train, but the problem never needed that. Think of it as a stream of events: "+1 train" at every arrival and "-1 train" at every departure. The answer is the maximum running total of those events. For that, arrivals and departures can be **sorted independently**, because we only care about the order of the events, not who they belong to.

```java
Arrays.sort(Arrival);
Arrays.sort(Departure);
int i = 0, j = 0, cur = 0, best = 0;
while (i < Arrival.length) {
    if (Arrival[i] <= Departure[j]) { cur++; i++; }   // someone arrives
    else { cur--; j++; }                               // someone leaves
    best = Math.max(best, cur);
}
```

The `<=` here is what encodes "arriving at the same minute as a departure still needs a new platform." Flip it to `<` if the problem allows immediate reuse.

A good recognition rule: **"minimum resources so that nothing overlaps" → maximum number of simultaneous intervals → sweep over sorted start/end events.** The same idea appears in Meeting Rooms II (LC 253), Car Pooling (LC 1094) and My Calendar III (LC 732). When the time range is small and bounded, as with HHMM values, you can also do the sweep with a difference array in O(n + T).
