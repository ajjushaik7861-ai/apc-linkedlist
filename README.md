📌 APC Calculator System Using Linked List in C
📖 Project Overview

This project is a Modular Calculator System developed in C programming language as part of the APC (Advanced Programming in C) course.

The system is implemented using Linked List data structure to store and manage calculation history dynamically.
It follows modular programming and algorithmic design principles to ensure efficiency, scalability, and maintainability.

Each arithmetic operation is implemented in a separate module.

✨ Key Features

Menu-driven interface

Modular programming structure

Linked List implementation

Dynamic memory allocation

Calculation history storage

Makefile-based compilation

Error handling

Clean and readable code

🧮 Supported Operations

➕ Addition

➖ Subtraction

✖️ Multiplication

➗ Division

🔢 Power

🛠️ Technologies Used
Category	Technology
Language	C
Compiler	GCC
Build Tool	Make
OS	Windows / Linux / macOS
Standard	ANSI C
📂 Project Structure
APC-Calculator/
│
├── main.c              # Main controller
├── apc.h               # Header file
├── Common.c            # Utility functions
│
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
├── power.c
│
├── linkedlist.c        # Linked list implementation
├── history.c           # Calculation history
│
├── *.o
├── calculator
├── Makefile
└── README.md

🏗️ System Architecture
User Interface (main.c)
        ↓
Controller Layer
        ↓
Operation Modules
        ↓
Linked List Manager
        ↓
Memory Layer


The linked list stores each calculation result dynamically.

📊 Data Structure Used: Linked List

This project uses a Singly Linked List to store calculation history.

Node Structure
struct Node {
    double num1;
    double num2;
    char operator;
    double result;
    struct Node* next;
};


Each node stores:

First operand

Second operand

Operator used

Result

Pointer to next node

Linked List Operations Implemented
Operation	Description	Complexity
Insert	Add new calculation	O(1)
Traverse	Display history	O(n)
Delete	Clear history	O(n)
Search	Find record	O(n)
⚙️ Algorithms Implemented
1️⃣ Menu Control Algorithm

Controls user interaction.

Repeat
  Display Menu
  Get Choice
  Execute Operation
Until Exit


Complexity: O(1)

2️⃣ Calculation Storage Algorithm (Linked List Insertion)
Create New Node
Store operands and result
Link node at end
Update head pointer


Complexity: O(1)

3️⃣ History Display Algorithm (Traversal)
temp = head
While temp != NULL
  Print data
  temp = temp->next


Complexity: O(n)

4️⃣ Division Validation Algorithm
If denominator == 0
  Display error
Else
  Perform division


Complexity: O(1)

5️⃣ Power Calculation Algorithm

Uses standard exponentiation.

result = pow(base, exponent)


Complexity: O(1)

⚙️ Installation & Setup
Clone Repository
git clone https://github.com/your-username/APC-LinkedList-Calculator.git
cd APC-LinkedList-Calculator

Compile Using Makefile
make

Manual Compilation
gcc main.c Common.c addition.c subtraction.c multiplication.c division.c power.c linkedlist.c history.c -o calculator

▶️ How to Run
./calculator


On Windows:

calculator.exe

📌 Sample Output
----- Calculator Menu -----

1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Power
6. View History
7. Exit

Enter choice: 6

--- Calculation History ---
10 + 20 = 30
15 * 4 = 60
25 / 5 = 5

🎯 Learning Outcomes

Understanding Linked List in C

Dynamic memory allocation

Modular programming

Algorithm design

File organization

Memory management

Debugging techniques

🚀 Future Enhancements

Doubly linked list implementation

Stack-based expression evaluation

File-based history storage

GUI version

Scientific calculator

🤝 Contribution Guidelines

Fork repository

Create branch

Commit changes

Push changes

Create Pull Request

👨‍💻 Author

MD Abdul Azeez
