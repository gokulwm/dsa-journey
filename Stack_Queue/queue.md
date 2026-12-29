# Queue

## Core Idea

A queue inserts at the **rear** and removes from the **front**: **FIFO** (First In, First Out), the same rule as **LILO** (Last In, Last Out). Because the two ends move independently, **two pointers** are required.

| Operation | Meaning |
|-----------|---------|
| `enqueue` | Insert at the rear |
| `dequeue` | Remove from the front and return it |
| `peek` | Read the front (or rear) without removing |
| `isEmpty` / `isFull` | State checks |

It can be implemented with an array or a linked list.

---


### Implementation Using an Array

```java
class Queue {
    private final int[] queue;
    private int front = -1, rear = -1;

    public Queue(int size) { queue = new int[size]; }

    public boolean isFull()  { return rear == queue.length - 1; }
    public boolean isEmpty() { return front == -1; }

    public void enqueue(int num) {
        if (isFull()) throw new IllegalStateException("Queue is full");
        if (isEmpty()) front = 0;
        queue[++rear] = num;
    }

    public int dequeue() {
        int data = peek();
        if (front == rear) front = rear = -1;
        else front++;
        return data;
    }

    public int peek() {
        if (isEmpty()) throw new IllegalStateException("Queue is empty");
        return queue[front];
    }
}
```

---

## The Weakness of the Linear Array Queue

Both pointers only move **forward**. Slots left behind `front` are free but unreachable, so `isFull` can report true while the array has empty space.

With capacity 3: enqueue 1, 2, 3, then dequeue once. `front = 1`, `rear = 2`. Slot 0 is free, yet the queue reports full.

Resetting `front = rear = -1` when the last element leaves recovers the whole array. It reuses space; it does not free memory. A **circular queue** solves the general case by wrapping indices with `% capacity`.

---

## Variants

| Variant | Idea | In Java |
|---------|------|---------|
| Circular queue | Indices wrap around, so freed slots are reused | `ArrayDeque` uses a circular array internally |
| Priority queue | Removal order follows priority, not arrival | `PriorityQueue` (a binary heap) |
| Deque (double-ended queue) | Insert and remove at both ends | `Deque`, `ArrayDeque`, `LinkedList` |
| Monotonic queue | An algorithm: a deque kept in sorted order | Sliding window maximum |

---

## Which Implementation to Choose

A circular array suits a known maximum size. A linked list (`head` as front, `tail` as rear) suits an unknown size, giving O(1) at both operations at the cost of one node per element. In everyday Java, use `Queue<Integer> q = new ArrayDeque<>();`.

---

## Complexity

| Operation | Time |
|-----------|------|
| `enqueue`, `dequeue`, `peek`, `isEmpty`, `isFull` | O(1) |
| Searching for a value | O(n) |

A priority queue differs: insert and remove are O(log n), peek is O(1).

---

## Pitfalls

- Forgetting the reset when the last element is removed.
- Reading `queue[rear]` without an empty check, which indexes `-1`.
- Treating "rear is at the end" as "no free slots".

---

## Recognition Checklist

- Items must be processed in arrival order.
- Level-by-level exploration: BFS on trees and graphs.
- Scheduling or buffering between a producer and a consumer.
- A sliding window that needs its maximum or minimum (monotonic deque).
