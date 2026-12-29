# Implement Stack using Queues - LeetCode 225

## The Problem

Build a **stack** (last in, first out) using only **queues** (first in, first out). You need `push`, `pop`, `top` and `empty`, and you may use only normal queue operations: add at the back, remove or look at the front, size, and emptiness.

**Example:** `push(1)`, `push(2)`, `push(3)`

- `top()` returns `3` ✅
- `pop()` returns `3` and removes it ✅
- `empty()` returns `false`

Output: `3, 3, false`

The tricky part is that the element a stack wants next, the newest one, sits at the **back** of a queue, the one place you cannot remove from.

---

## Step 1: Brute Force

Keep everything in `q1`. To reach the newest element, move all the others into `q2`, take the last one, then move everything back.

```java
class MyStack {
    private final Queue<Integer> q1 = new ArrayDeque<>();
    private final Queue<Integer> q2 = new ArrayDeque<>();

    public void push(int x) { q1.add(x); }

    public int pop() {
        while (q1.size() > 1) q2.add(q1.poll());
        int ans = q1.poll();
        while (!q2.isEmpty()) q1.add(q2.poll());
        return ans;
    }

    public int top() {
        int ans = pop();
        q1.add(ans);
        return ans;
    }

    public boolean empty() { return q1.isEmpty(); }
}
```

**Time:** `push` and `empty` are **O(1)**. `pop` and `top` are **O(n)**, with about 2n element moves.
**Space: O(n)** for the stored elements.

---

## Step 2: Thinking Toward an Optimized Approach

The second loop does no useful work. After the first loop, `q2` already holds every remaining element, **in the original order**. Copying them back only changes which variable they are stored under.

So don't move the elements, **move the names**. Swap the two references: the full queue becomes `q1`, and the drained one becomes `q2`, ready for next time. A swap costs O(1), and the element moves are cut roughly in half.

The one detail that falls out: `top` must not lose the element it reads, so it has to put that element into the other queue, at the back, before swapping.

---

## My Optimized Solution

```java
class MyStack {
    Queue<Integer> q1;
    Queue<Integer> q2;
    public MyStack() {
        q1 = new ArrayDeque<>();    
        q2 = new ArrayDeque<>();
    }
    
    public void push(int x) {
        q1.add(x);
    }
    
    public int pop() {
        while(q1.size() != 1)
        {
            q2.add(q1.poll());
        }
        int ans = q1.poll();
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
        return ans;
    }
    
    public int top() {
        while(q1.size() != 1)
        {
            q2.add(q1.poll());
        }
        int ans = q1.poll();
        q2.add(ans);
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
        return ans;
    }
    
    public boolean empty() {
        return q1.isEmpty();
    }
}

/**
 * Your MyStack object will be instantiated and called as such:
 * MyStack obj = new MyStack();
 * obj.push(x);
 * int param_2 = obj.pop();
 * int param_3 = obj.top();
 * boolean param_4 = obj.empty();
 */
```

### Walking through the logic

1. **`q1`** holds the stack, oldest at the front and newest at the back. **`q2`** is empty between operations.
2. **`push`** is a plain **`q1.add(x)`**.
3. In **`pop`**, **`while(q1.size() != 1)`** shifts every element except the newest into `q2`.
4. **`int ans = q1.poll()`** removes that newest element.
5. The **`temp` swap** makes the queue with the survivors `q1` again, without copying anything.
6. **`top`** does the same, plus **`q2.add(ans)`** to put the element back at the end, preserving the order.
7. **`empty`** checks `q1` only.

**Trace:**

| Operation | q1 (front → back) | q2 | Returns |
|-----------|-------------------|----|---------|
| `push(1)`, `push(2)`, `push(3)` | [1, 2, 3] | [] | – |
| `top()` | [1, 2, 3] | [] | 3 |
| `pop()` | [1, 2] | [] | 3 |
| `empty()` | [1, 2] | [] | false |

Result: `3, 3, false` ✅


---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (move out and back) | push O(1), pop/top O(n) | O(n) | About 2n moves per read or removal |
| **Two queues with swap (mine)** | **push O(1), pop/top O(n)** | **O(n)** | About n moves; best when pushes dominate |
| One queue, rotate on push | push O(n), pop/top O(1) | O(n) | Better when reads and pops dominate |

Neither of the last two is better for every workload. They differ in **which operation pays**.

The one-queue version adds the new element, then rotates everything older behind it:

```java
class MyStack {
    private final Queue<Integer> q = new ArrayDeque<>();

    public void push(int x) {
        q.add(x);
        for (int i = 1; i < q.size(); i++) q.add(q.poll());
    }

    public int pop()      { return q.poll(); }
    public int top()      { return q.peek(); }
    public boolean empty() { return q.isEmpty(); }
}
```

---

## A Small Thing Worth Noting

Moving elements from one queue to another **keeps their order**. It never reverses them, so the work of reaching the newest element is not saved for the next call, and it has to be repeated.

The mirror problem, **LC 232 (Implement Queue using Stacks)**, behaves differently. Pouring one stack into another **reverses** the order, so a single transfer serves many later removals, giving amortized O(1). The structure of the tool decides whether the cost can be spread out.
