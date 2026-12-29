# Stack

## Core Idea

A stack is a sequence in which insertion and removal happen at **one end only**, called the **top**. The element added last is the first to leave: **LIFO** (Last In, First Out), the same rule as **FILO** (First In, Last Out).

The restriction is the point. You give up access to the middle, and in return the structure always remembers *the most recent unfinished thing*.

| Operation | Meaning |
|-----------|---------|
| `push` | Insert at the top |
| `pop` | Remove the top element and return it |
| `peek` | Read the top element without removing it |
| `isEmpty` | Check whether there is nothing to pop |
| `isFull` | Check whether there is no room to push (fixed array only) |

---

## Implementation Using an Array


```java
class Stack {
    private final int[] stack;
    private int top = -1;

    public Stack(int size) { stack = new int[size]; }

    public boolean isFull()  { return top + 1 == stack.length; }
    public boolean isEmpty() { return top == -1; }

    public int peek() {
        if (isEmpty()) throw new IllegalStateException("Stack is empty");
        return stack[top];
    }

    public int pop() {
        if (isEmpty()) throw new IllegalStateException("Stack is empty");
        return stack[top--];
    }

    public void push(int num) {
        if (isFull()) throw new IllegalStateException("Stack is full");
        stack[++top] = num;
    }
}
```

An exception is used because any returned number, including 0, could be a real element.

---

## Implementation Using a Singly Linked List

My notes name this option. The code here is an added illustration. The **head** is the top, because a singly linked list inserts and deletes at the head in O(1).

```java
class LinkedStack {
    private static class Node {
        final int val;
        final Node next;
        Node(int val, Node next) { this.val = val; this.next = next; }
    }

    private Node head;

    public boolean isEmpty() { return head == null; }
    public void push(int num) { head = new Node(num, head); }

    public int peek() {
        if (isEmpty()) throw new IllegalStateException("Stack is empty");
        return head.val;
    }

    public int pop() {
        int val = peek();
        head = head.next;
        return val;
    }
}
```

---

## Two-Way Stack

Two stacks share **one common array** and grow toward each other. The exact implementation varies from person to person; the invariant does not.

```
index:    0    1    2    ...        size-2   size-1
        [ stack 1  -->    free space    <--  stack 2 ]
                 top1                 top2
```

### From my notes

| | Stack 1 | Stack 2 |
|---|---------|---------|
| Initial top | `top1 = -1` | `top2 = size` |
| Push moves | `top1++` | `top2--` |

- **Full:** the two tops are adjacent, `|top1 - top2| == 1`.
- **Empty:** `return top1 == -1 && top2 == size;`

### Full implementation

```java
class TwoStack {
    private final int[] arr;
    private int top1, top2;

    public TwoStack(int size) {
        arr = new int[size];
        top1 = -1;
        top2 = size;
    }

    public boolean isFull()   { return top2 - top1 == 1; }
    public boolean isEmpty1() { return top1 == -1; }
    public boolean isEmpty2() { return top2 == arr.length; }

    public void push1(int num) {
        if (isFull()) throw new IllegalStateException("Stack is full");
        arr[++top1] = num;
    }

    public void push2(int num) {
        if (isFull()) throw new IllegalStateException("Stack is full");
        arr[--top2] = num;
    }

    public int pop1() {
        if (isEmpty1()) throw new IllegalStateException("Stack 1 is empty");
        return arr[top1--];
    }

    public int pop2() {
        if (isEmpty2()) throw new IllegalStateException("Stack 2 is empty");
        return arr[top2++];
    }
}
```

All operations are **O(1)**. Stack 2 is a mirror image: it pushes with `--top2` and pops with `top2++`.

**Why grow from opposite ends?** Splitting the array into two fixed halves would let one stack overflow while the other half sits empty. With a moving boundary, overflow happens only when the whole array is used.

---

## Variants

| Variant | Idea | When it applies |
|---------|------|-----------------|
| Two-way stack | Two stacks in one array, growing toward each other | Two stacks share a fixed budget of space |
| Monotonic stack | An algorithm: keep the elements in sorted order by popping violators before each push | Next greater or smaller element |

---

## Which Implementation to Choose

| | Array | Linked list |
|---|-------|-------------|
| Capacity | Fixed | Grows as needed |
| Memory | Unused slots are reserved | One object and pointer per element |
| Locality | Contiguous, cache friendly | Nodes are scattered |

In everyday Java, `Deque<Integer> st = new ArrayDeque<>();` is the usual choice. `java.util.Stack` is a legacy synchronized class.

---

## Complexity

| Operation | Time |
|-----------|------|
| `push`, `pop`, `peek`, `isEmpty`, `isFull` | **O(1)** |
| Searching for a value | O(n) |

Space is O(n) for n elements (the array version reserves its full capacity).

---

## Pitfalls

- **"No indexing, so operations are O(n)"** is not right. The stack operations never search, so they are O(1). Only reaching an arbitrary element is O(n).
- `stack[++top]` moves first, then writes. `stack[top--]` reads first, then moves.
- Popping or peeking an empty stack (underflow) and pushing a full array (overflow) must be handled.

---

## Recognition Checklist

- The most recent item must be handled first.
- Things are nested or matched: brackets, function calls, undo.
- You need the nearest greater or smaller element on one side.
- A recursive solution needs to be made iterative.
