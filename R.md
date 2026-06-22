# Stack Implementation in C++

## Overview

This project demonstrates the implementation of a Stack data structure using an array in C++. The program is menu-driven and allows the user to perform basic stack operations interactively.

## Features

* Push an element onto the stack
* Pop an element from the stack
* View the top element (Peek)
* Display all elements in the stack
* User-defined stack size
* Overflow and Underflow handling

## Stack Operations

### Push

Adds an element to the top of the stack.

### Pop

Removes the top element from the stack.

### Peek

Displays the top element without removing it.

### Display

Shows all elements currently present in the stack.

## Algorithm

### Push Operation

1. Check if the stack is full.
2. If full, display "Stack Overflow".
3. Otherwise, increment the top pointer.
4. Insert the new element.

### Pop Operation

1. Check if the stack is empty.
2. If empty, display "Stack Underflow".
3. Otherwise, remove the top element.
4. Decrement the top pointer.

## Time Complexity

| Operation | Time Complexity |
| --------- | --------------- |
| Push      | O(1)            |
| Pop       | O(1)            |
| Peek      | O(1)            |
| Display   | O(n)            |

## How to Compile

```bash
g++ stack.cpp -o stack
```

## How to Run

```bash
./stack
```

## Sample Input

```text
Enter stack size: 5
1
10
1
20
4
```

## Sample Output

```text
10 pushed into stack.
20 pushed into stack.
Stack elements (top to bottom): 20 10
```

## Technologies Used

* C++
* GNU G++ Compiler
* Linux/WSL
* Git & GitHub

## Author

Maharanth Ram
