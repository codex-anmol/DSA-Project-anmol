# DSA-Project-anmol
# Courier Delivery Scheduling System

## About the Project
The Courier Delivery Scheduling System is a simple project developed using the C programming language. It helps manage courier details and schedule package deliveries according to their priority.

This project uses three main Data Structures: Linked List, Queue and Priority Queue.

## Features
- Add new courier details.
- Automatically generate unique Courier IDs.
- Store courier records using Linked List.
- Manage normal packages using Queue.
- Manage urgent and express packages using Priority Queue.
- Schedule deliveries according to package priority.
- Update delivery status (Pending / Delivered).
- Search courier details using Courier ID.
- Display all courier records.
- View pending deliveries.
- View delivery history.
- Delete completed courier records.

## DSA Concepts Used

**1. Linked List:** Used to store and manage courier records.

**2. Queue:** Used to manage normal packages using FIFO (First In First Out).

**3. Priority Queue:** Used to deliver Express and Urgent packages before Normal packages.

## Package Priority

| Package Type | Priority |
|---|---|
| Express | High |
| Urgent | Medium |
| Normal | Low |

## Technologies Used
- Programming Language: C
- IDE: Visual Studio Code
- Compiler: GCC

## Sample Data
The program contains five predefined sample courier records from different Indian states:

1. Aarav Sharma – Rajasthan
2. Priya Verma – Delhi
3. Arjun Patel – Gujarat
4. Meera Nair – Kerala
5. Rohan Das – West Bengal

New courier records can also be added through the menu.

## How to Run the Project

**Step 1:** Clone or download this repository.

**Step 2:** Open the project folder in VS Code.

**Step 3:** Compile the program:

```bash
gcc courier.c -o courier
```

**Step 4:** Run the program:

```bash
.\courier.exe
```

## Learning Outcomes
- Understanding Linked List, Queue and Priority Queue.
- Learning dynamic memory allocation.
- Using structures and functions in C.
- Understanding FIFO operations.
- Applying Data Structures to a real-life problem.

## Author
Anmol Sharma

## Project Type
DSA Mini Project – C Programming
