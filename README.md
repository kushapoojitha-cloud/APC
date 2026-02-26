DEFINATION:
APC (Arbitrary Precision Calculator) is a C-based program designed to perform arithmetic operations on very large numbers beyond the limits of standard data types like int, long, or long long.
It stores each digit of a number separately using dynamic memory (typically a linked list).
It performs calculations digit by digit to prevent overflow.

PURPOSE:
To handle calculations involving extremely large numbers.
To avoid overflow errors caused by fixed-size data types.
To practically implement data structures like linked lists.
To strengthen concepts of pointers and dynamic memory allocation.
To simulate real-world high-precision arithmetic systems.

ARITHMETIC OPERATIONS SUPPORTED:
Addition (+) – Adds large numbers digit by digit while handling carry.
Subtraction (−) – Subtracts numbers using borrow logic.
Multiplication (×) – Multiplies numbers using digit-by-digit partial product method.
Division (÷) – Performs long division to calculate the quotient.
