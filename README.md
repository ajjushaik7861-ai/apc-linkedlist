# Modular Calculator with Linked-List History (C)

A menu-driven calculator in C, built as a modular project from my embedded systems training. Each operation lives in its own module, and every calculation is stored in a singly linked list that you can view later.

## Features

- Menu-driven interface
- Operations: addition, subtraction, multiplication, division, power
- Calculation history stored in a singly linked list (dynamic memory allocation)
- Divide-by-zero validation
- Makefile-based build

## Tech Stack

C | GCC | Make | Linked list | Dynamic memory

## Project Structure

```
APC-Calculator/
├── main.c            # Menu and control flow
├── apc.h             # Shared declarations
├── Common.c          # Utility functions
├── addition.c  subtraction.c  multiplication.c  division.c  power.c
├── linkedlist.c      # Linked list implementation
├── history.c         # Calculation history
├── Makefile
└── README.md
```

## Architecture

```
main.c (menu) -> operation modules -> linked list manager -> heap memory
```

## Data Structure

Each calculation is one node in a singly linked list:

```c
struct Node {
    double num1;
    double num2;
    char operator;
    double result;
    struct Node* next;
};
```

| Operation | Complexity |
|---|---|
| Insert a calculation | O(1) with a tail pointer |
| Display history | O(n) |
| Clear history | O(n) |

## Build and Run

```bash
git clone https://github.com/ajjushaik7861-ai/apc-linkedlist.git
cd apc-linkedlist
make
./calculator
```

## Sample Output

```
----- Calculator Menu -----
1. Addition  2. Subtraction  3. Multiplication
4. Division  5. Power  6. View History  7. Exit

Enter choice: 6
--- Calculation History ---
10 + 20 = 30
15 * 4 = 60
25 / 5 = 5
```

## Limitations

- Uses `double` arithmetic, so it is not arbitrary precision
- History is kept in memory only and is lost when the program exits

## Future Work

- True arbitrary precision using digit-by-digit arithmetic on doubly linked lists
- File-based history storage
- Stack-based expression evaluation

## What I Learned

Linked lists in C, dynamic memory allocation and freeing, modular program design, and Makefile builds.

## Author

**MD Abdul Azeez**, Embedded Systems | Firmware Developer (B.Tech ECE)
[LinkedIn](https://linkedin.com/in/md-abdul-azeez-424211280) | mdabdulazeez1602@gmail.com
