# Implement Queue using Stacks - LeetCode 232

## The Problem

Build a **queue** (first in, first out) using only **stacks** (last in, first out). You need `push`, `pop`, `peek` and `empty`, and you may use only normal stack operations: push, pop or look at the top, size, and emptiness.

**Example:** `push(1)`, `push(2)`

- `peek()` returns `1` ✅
- `pop()` returns `1` and removes it ✅
- `empty()` returns `false`

Output: `1, 1, false`

The tricky part is that the element a queue wants next, the oldest one, sits at the **bottom** of a stack, the one place you cannot reach directly.

---

## Step 1: Brute Force

Keep everything in `s1`. To reach the oldest element, pour it all into `s2`, take the top, then pour it all back.

```java
class MyQueue {
    private final Stack<Integer> s1 = new Stack<>();
    private final Stack<Integer> s2 = new Stack<>();

    public void push(int x) { s1.push(x); }

    public int pop() {
        while (!s1.isEmpty()) s2.push(s1.pop());
        int ans = s2.pop();
        while (!s2.isEmpty()) s1.push(s2.pop());
        return ans;
    }

    public int peek() {
        while (!s1.isEmpty()) s2.push(s1.pop());
        int ans = s2.peek();
        while (!s2.isEmpty()) s1.push(s2.pop());
        return ans;
    }

    public boolean empty() { return s1.isEmpty(); }
}
```

**Time:** `push` and `empty` are **O(1)**. `pop` and `peek` are **O(n)** on every call.
**Space: O(n)** for the stored elements.

---

## Step 2: Thinking Toward an Optimized Approach

Pouring one stack into another **reverses** the order, so the oldest element lands on top. That is exactly the order a queue wants. The brute force produces this useful arrangement and then immediately destroys it by pouring everything back.

So **leave it there**. Give the two stacks fixed roles: one receives new arrivals, the other serves departures in queue order. Newer arrivals can wait in the first stack, because everything already in the second is older than them.

The one detail that falls out: transfer **only when the serving stack is empty**. Pouring onto a non-empty stack would place newer elements above older ones and break the order.

---

## My Optimized Solution

```java
class MyQueue {
    Stack<Integer> s1, s2;
    public MyQueue() {
        s1 = new Stack<>();
        s2 = new Stack<>();
    }
    
    public void push(int x) {
        s1.push(x);
    }
    
    public int pop() {
        if(!empty())
        {
        if(s2.isEmpty())
            {
                while(!s1.isEmpty())
                    s2.push(s1.pop());
            }
            return s2.pop();   
        }
        return -1;
    }
    
    public int peek() {
        if(!empty())
        {
        if(s2.isEmpty())
            {
                while(!s1.isEmpty())
                    s2.push(s1.pop());
            }
            return s2.peek();
        }
        return -1;
    }
    
    public boolean empty() {
        return s1.isEmpty() && s2.isEmpty();
    }
}

/**
 * Your MyQueue object will be instantiated and called as such:
 * MyQueue obj = new MyQueue();
 * obj.push(x);
 * int param_2 = obj.pop();
 * int param_3 = obj.peek();
 * boolean param_4 = obj.empty();
 */
```

### Walking through the logic

1. **`s1`** is the inbox and **`s2`** is the outbox.
2. **`push`** only touches the inbox: **`s1.push(x)`**.
3. **`if(!empty())`** guards against reading from an empty queue.
4. **`if(s2.isEmpty())`** refills the outbox only when it has run out.
5. **`while(!s1.isEmpty()) s2.push(s1.pop())`** reverses the inbox, putting the oldest element on top.
6. **`pop`** removes the top of `s2`; **`peek`** only reads it.
7. **`empty`** must check **both** stacks, since elements can be in either.

**Trace** (stacks written bottom → top):

| Operation | s1 | s2 | Returns |
|-----------|----|----|---------|
| `push(1)`, `push(2)` | [1, 2] | [] | – |
| `peek()` (transfer) | [] | [2, 1] | 1 |
| `pop()` | [] | [2] | 1 |
| `push(3)` | [3] | [2] | – |
| `pop()` (no transfer) | [3] | [] | 2 |
| `pop()` (transfer) | [] | [] | 3 |

Result: values leave as `1, 2, 3` ✅

---

## Comparison Table

| Approach | Time Complexity | Space Complexity | Notes |
|----------|-----------------|------------------|-------|
| Brute Force (pour out and back) | push O(1), pop/peek O(n) | O(n) | Destroys the useful order each time |
| **Inbox and outbox stacks (mine)** | **push O(1), pop/peek amortized O(1)** | **O(n)** | A single call can still cost O(n) |

---

## A Small Thing Worth Noting

**Amortized O(1)** does not mean every call is fast. It means a sequence of `m` operations costs O(m) in total. Count the work per element: it is pushed to `s1` once, popped from `s1` once, pushed to `s2` once and popped from `s2` once. That is at most **four stack operations in its whole life**, no matter how the calls are interleaved.

This "charge the cost to the element" argument also explains monotonic stacks and sliding windows, where a nested `while` loop looks quadratic but each element enters and leaves only once. Compare **LC 225 (Implement Stack using Queues)**: a queue transfer keeps the order instead of reversing it, so the same saving is not available there.
