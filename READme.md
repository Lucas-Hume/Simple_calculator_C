# Simple C Calculator

A basic command-line calculator written in C that performs arithmetic operations on two numbers using a user-selected operator.

This project was created as an early programming exercise to demonstrate core C fundamentals such as input handling, control flow, and error checking.

---

## Features

- Supports the following operations:
  - Addition (`+`)
  - Subtraction (`-`)
  - Multiplication (`*`)
  - Division (`/`)
- Uses `switch` statements for operator handling
- Includes basic error handling:
  - Invalid operator detection
  - Division-by-zero protection
- Outputs results formatted to two decimal places

---

## How It Works

1. The program prompts the user to enter an arithmetic operator.
2. The user then enters two floating-point numbers.
3. A `switch` statement determines which operation to perform.
4. The result is calculated and printed to the console.

---

## Example Usage

```text
Enter an operator (+, -, /, *): *
Now enter number one and number two: 4 2
Result: 8.00
Compilation & Execution
Compile using gcc:

bash
Copy code
gcc calculator.c -o calculator
Run the program:

bash
Copy code
./calculator
Technologies Used
C (ANSI C)

Standard Library:

stdio.h

Learning Outcomes
This project demonstrates:

Basic C syntax and structure

User input via scanf

Conditional logic with switch

Defensive programming (error handling)

Floating-point formatting with printf