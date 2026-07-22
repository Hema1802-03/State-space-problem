# State-space-problem
To model a real-world river crossing problem as a state-space search problem and  implement its solution in Python using Breadth First Search (BFS).
# River Crossing Puzzle using Breadth-First Search (BFS)

## Overview

This project implements a **River Crossing Puzzle** solver using the **Breadth-First Search (BFS)** algorithm in Python.

The objective is to safely transport four characters from the **left bank** to the **right bank** of a river while satisfying given safety constraints.

The program explores all possible valid states using BFS and guarantees the **shortest sequence of moves** that reaches the goal.

---

## Problem Description

There are four people:

- **K** – King
- **Q** – Queen
- **M** – Minister
- **C** – Court Dancer

Initially, everyone is on the **left bank**.

The boat can carry **one or two people** at a time.

The goal is to move everyone to the **right bank** without violating the following constraints.

### Constraints

1. The **King (K)** cannot stay with the **Court Dancer (C)** unless the **Queen (Q)** is also present.

2. The **Queen (Q)** cannot stay with the **Minister (M)** unless the **King (K)** is also present.

If either condition is violated on any bank, that state is considered invalid.

---

## Algorithm Used

The solution uses **Breadth-First Search (BFS)**.

### Why BFS?

- Explores states level by level.
- Guarantees the shortest solution.
- Avoids revisiting previously explored states.
- Efficient for small state-space search problems.

---

## Project Structure

```
.
├── river_crossing.py
└── README.md
```

---

## Code Components

### 1. State Representation

Each state is represented as:

```python
(left_bank, right_bank, boat_position)
```

Example:

```python
(
    frozenset({'K','Q','M','C'}),
    frozenset(),
    'L'
)
```

where

- `left_bank` contains people on the left side.
- `right_bank` contains people on the right side.
- `boat_position` is either `'L'` or `'R'`.

---

### 2. Safety Check

The `bank_safe()` function verifies whether a bank satisfies all puzzle constraints.

```python
bank_safe(bank)
```

Returns:

- `True` → Safe state
- `False` → Invalid state

---

### 3. State Validation

```python
is_valid(state)
```

Checks both river banks to ensure the entire state is valid.

---

### 4. Successor Generation

```python
successors(state)
```

Generates all possible valid next states by moving:

- one person, or
- two people

across the river.

Invalid states are discarded immediately.

---

### 5. Breadth-First Search

```python
bfs()
```

The BFS algorithm:

1. Starts from the initial state.
2. Explores all valid moves.
3. Maintains a queue of unexplored states.
4. Tracks visited states to avoid cycles.
5. Stops when the goal state is reached.

---

### 6. Solution Display

```python
print_solution(solution)
```

Prints each step including:

- Step number
- People moved
- Boat position
- Left bank
- Right bank

---

## Initial State

```
Left Bank : K Q M C
Right Bank: -
Boat      : Left
```

---

## Goal State

```
Left Bank : -
Right Bank: K Q M C
Boat      : Right
```

---

## How to Run

### Requirements

- Python 3.x

### Execute

```bash
python river_crossing.py
```

---

## Sample Output

```
============================================================
Solution Found
============================================================

Step 0

Boat : L
Left Bank : ['C', 'K', 'M', 'Q']
Right Bank: []

Step 1

Move : ['Q', 'M']

Boat : R
Left Bank : ['C', 'K']
Right Bank: ['M', 'Q']

...
```

(The complete sequence depends on the BFS traversal order.)

---

## Time Complexity

Let **V** be the number of valid states and **E** be the number of transitions.

- **Time Complexity:** O(V + E)
- **Space Complexity:** O(V)

Since the puzzle contains only four people, the state space is relatively small, making BFS highly efficient.

---

## Features

- Breadth-First Search implementation
- Generates only valid successor states
- Avoids repeated states using a visited set
- Finds the shortest valid solution
- Clean and modular Python code
- Easy to extend for additional constraints

---

## Learning Outcomes

This project demonstrates:

- State-space search
- Breadth-First Search (BFS)
- Graph traversal
- Constraint satisfaction
- River crossing puzzle modeling in Python
- Efficient use of Python data structures (`deque`, `frozenset`, `set`, and `itertools`)

---

## Author

Developed as a Python implementation of the classic River Crossing Puzzle using Breadth-First Search (BFS).
