# Functions in C: A Comprehensive Guide
## Table of Contents
- [1. Introduction to Functions](#1-introduction-to-functions)
- [2. Function Declaration and Definition](#2-function-declaration-and-definition)
- [3. Return Types and Arguments](#3-return-types-and-arguments)
- [4. Scope and Lifetime of Variables](#4-scope-and-lifetime-of-variables)
- [5. Storage Classes](#5-storage-classes)
- [6. Functions and Pointers (Call by Reference)](#6-functions-and-pointers-call-by-reference)
- [7. Arrays as Parameters](#7-arrays-as-parameters)
- [8. Recursion](#8-recursion)
- [9. Solved Practice Problems](#9-solved-practice-problems)
---
## 1. Introduction to Functions
A **function** is a block of code that performs a specific task. It runs only when it is called. Functions allow you to divide a complex program into smaller, manageable, and reusable components.
### Why use functions?
*   **Reusability:** Write code once, use it multiple times.
*   **Modularity:** Break large programs into smaller, logical units.
*   **Abstraction:** Hide implementation details from the user.
*   **Debugging:** Easier to isolate and fix errors in specific blocks.
---
## 2. Function Declaration and Definition
In C, a function must be known to the compiler before it is used. This is often done in two steps: **Declaration** (Prototype) and **Definition** (Implementation).
### Syntax
```c
// 1. Declaration (Prototype)
// Tells compiler: "A function named 'funcName' exists, taking these args and returning this type."
return_type function_name(parameter_type1, parameter_type2);
// 2. Definition (Body)
// The actual code that runs.
return_type function_name(parameter_type1 param1, parameter_type2 param2) {
    // Body of the function
    return value;
}
```
### Example
```c
#include <stdio.h>
// Function Declaration (Prototype)
int add(int, int);
int main() {
    // Function Call
    int sum = add(10, 20);
    printf("Sum: %d\n", sum);
    return 0;
}
// Function Definition
int add(int a, int b) {
    return a + b;
}
```
> [!NOTE]
> If you define the function *before* `main()`, the declaration is optional. However, using prototypes is best practice for larger programs.
---
## 3. Return Types and Arguments
### Return Types
The data type of the value the function sends back.
*   **`void`**: Returns nothing.
*   **`int`, `float`, `char`, etc.**: Returns a specific value.
*   **Pointers (`int*`)**: Returns a memory address.
### Arguments (Parameters)
*   **Formal Parameters:** Variables in the function definition (e.g., `int a, int b`).
*   **Actual Arguments:** Values passed during the function call (e.g., `10, 20`).
```c
// Function returning char, taking no arguments
char getGrade() {
    return 'A';
}
// Function returning void, taking one argument
void printMessage(int times) {
    for(int i=0; i<times; i++) printf("Hello\n");
}
```
---
## 4. Scope and Lifetime of Variables
The **scope** determines where a variable can be accessed, and **lifetime** determines how long it stays in memory.
### Local Variables
*   **Scope:** Inside the block `{}` where they are declared.
*   **Lifetime:** Created when block is entered, destroyed when exited.
### Global Variables
*   **Scope:** Entire file (and other files if `extern` is used).
*   **Lifetime:** Entire duration of the program.
```c
#include <stdio.h>
int globalVar = 100; // Global variable
void demo() {
    int localVar = 10; // Local variable
    printf("%d %d", localVar, globalVar); // Accessible
}
int main() {
    demo();
    // printf("%d", localVar); // Error: localVar not accessible here
    return 0;
}
```
---
## 5. Storage Classes
Storage classes define the scope, visibility, and lifetime of variables.
| Storage Class | Keyword | Scope | Lifetime | Default Value | Location |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Automatic** | `auto` | Local | Function/Block | Garbage | Stack |
| **External** | `extern` | Global | Entire Program | Zero | Data Segment |
| **Static** | `static` | Local/Global | Entire Program | Zero | Data Segment |
| **Register** | `register`| Local | Function/Block | Garbage | CPU Register |
### The `static` Keyword
A static local variable retains its value between function calls.
```c
#include <stdio.h>
void counter() {
    static int count = 0; // Initialized only ONCE
    count++;
    printf("%d ", count);
}
int main() {
    counter(); // Output: 1
    counter(); // Output: 2 (remembers previous value)
    counter(); // Output: 3
    return 0;
}
```
---
## 6. Functions and Pointers (Call by Reference)
C passes arguments by **value** by default (copies are made). To modify the original variables, we use **pointers** (Call by Reference).
### Call by Value (No change to original)
```c
void modify(int x) {
    x = 100;
}
// calling modify(a) will NOT change 'a' in main.
```
### Call by Reference (Changes original)
We pass the *address* of the variable (`&a`) and accept it as a *pointer* (`int *x`).
```c
#include <stdio.h>
void swap(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}
int main() {
    int a = 10, b = 20;
    swap(&a, &b); // Pass addresses
    printf("a: %d, b: %d\n", a, b); // Output: a: 20, b: 10
    return 0;
}
```
---
## 7. Arrays as Parameters
Arrays are always passed by reference (technically, the base address is passed by value, which acts as a reference).
### Passing 1D Arrays
The parameter can be declared as `int arr[]` or `int *arr`.
```c
void printArray(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    arr[0] = 999; // This MODIFIES the original array
}
int main() {
    int nums[] = {1, 2, 3};
    printArray(nums, 3);
}
```
### Passing 2D Arrays
You **must** specify the number of columns.
```c
// Valid declarations
void printMatrix(int mat[][3], int rows);
void printMatrix(int (*mat)[3], int rows);
// Invalid
// void printMatrix(int mat[][], int rows); // Error: Column size missing
```
**Example:**
```c
void print2D(int arr[][3], int rows) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < 3; j++) {
            printf("%d ", arr[i][j]);
        }
        printf("\n");
    }
}
```
---
## 8. Recursion
Recursion is when a function calls itself. It must have a **Base Case** to stop the recursion.
### Structure
```c
void recursiveFunc() {
    if (base_condition) return; // Stop
    recursiveFunc(); // Call self
}
```
### Example: Factorial
Factorial of n ($n!$) = $n \times (n-1)!$
```c
#include <stdio.h>
int factorial(int n) {
    // Base Case
    if (n == 0 || n == 1) 
        return 1;
    
    // Recursive Case
    return n * factorial(n - 1);
}
int main() {
    printf("Factorial of 5: %d", factorial(5)); // 120
    return 0;
}
```
> [!WARNING]
> **Stack Overflow:** If the recursion is too deep or lacks a base case, the stack memory will run out, crashing the program.
---
## 9. Solved Practice Problems
### Problem 1: Check Prime Number
**Goal:** Create a function that returns `1` if a number is prime, `0` otherwise.
```c
#include <stdio.h>
#include <math.h>
// Function Declaration
int isPrime(int n);
int main() {
    int num = 29;
    if (isPrime(num))
        printf("%d is Prime\n", num);
    else
        printf("%d is not Prime\n", num);
    return 0;
}
// Function Definition
int isPrime(int n) {
    if (n <= 1) return 0; // 0 and 1 are not prime
    for (int i = 2; i <= sqrt(n); i++) {
        if (n % i == 0) return 0; // Found a divisor
    }
    return 1; // No divisors found
}
```
### Problem 2: Fibonacci Sequence (Recursion)
**Goal:** Find the nth Fibonacci number using recursion.
```c
#include <stdio.h>
int fibonacci(int n) {
    if (n == 0) return 0;
    if (n == 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}
int main() {
    int n = 10;
    printf("Fibonacci of %d is %d\n", n, fibonacci(n));
    return 0;
}
```
### Problem 3: Reverse an Array (Pointers)
**Goal:** Reverse an array in-place using a function.
```c
#include <stdio.h>
void reverseArray(int *arr, int size) {
    int start = 0, end = size - 1;
    while (start < end) {
        // Swap elements
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        
        // Move pointers
        start++;
        end--;
    }
}
int main() {
    int nums[] = {1, 2, 3, 4, 5};
    int size = 5;
    
    reverseArray(nums, size);
    
    printf("Reversed Array: ");
    for(int i=0; i<size; i++) printf("%d ", nums[i]);
    printf("\n");
    return 0;
}
```
### Problem 4: Power Function (Modular)
**Goal:** Calculate $x^y$ using a custom function.
```c
#include <stdio.h>
long long power(int base, int exp) {
    long long result = 1;
    for (int i = 0; i < exp; i++) {
        result *= base;
    }
    return result;
}
int main() {
    printf("2^10 = %lld\n", power(2, 10));
    return 0;
}
```
---
### Summary Checklist
- [x] **Declaration:** Prototype before main, definition after.
- [x] **Parameters:** Pass by value (default) vs Pass by reference (pointers).
- [x] **Arrays:** Always decay to pointers when passed.
- [x] **Static:** Variables that remember their value.
- [x] **Recursion:** Elegant but requires careful base cases.
