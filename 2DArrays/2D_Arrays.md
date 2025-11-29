# Two-Dimensional Arrays in C Programming
## Table of Contents
- [Introduction](#introduction)
- [Declaration and Initialization](#declaration-and-initialization)
- [Memory Layout](#memory-layout)
- [Accessing Elements](#accessing-elements)
- [Common Operations](#common-operations)
- [Input and Output](#input-and-output)
- [Solved Problems](#solved-problems)
- [Practice Problems](#practice-problems)
---
## Introduction
A **two-dimensional array** (2D array) is essentially an array of arrays. It can be visualized as a table or matrix with rows and columns. 2D arrays are fundamental in programming for representing matrices, grids, game boards, images, and tabular data.
### Visual Representation
```
      Column 0  Column 1  Column 2
Row 0    [0]       [1]       [2]
Row 1    [3]       [4]       [5]
Row 2    [6]       [7]       [8]
```
---
## Declaration and Initialization
### Basic Declaration
```c
// Syntax: datatype array_name[rows][columns];
int matrix[3][4];  // 3 rows, 4 columns
```
### Initialization Methods
#### Method 1: Initialize During Declaration
```c
int arr[3][3] = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```
#### Method 2: Compact Initialization
```c
int arr[3][3] = {1, 2, 3, 4, 5, 6, 7, 8, 9};
// Elements are filled row by row
```
#### Method 3: Partial Initialization
```c
int arr[3][3] = {
    {1},        // {1, 0, 0}
    {4, 5},     // {4, 5, 0}
    {7, 8, 9}   // {7, 8, 9}
};
// Unspecified elements are initialized to 0
```
#### Method 4: Without Specifying Rows
```c
int arr[][3] = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
// Compiler automatically determines rows = 3
// Columns must be specified
```
---
## Memory Layout
Two-dimensional arrays are stored in **row-major order** in C, meaning elements are stored row by row in contiguous memory locations.
### Example Memory Layout
```c
int arr[3][3] = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```
**Memory Representation:**
```
Address:  1000  1004  1008  1012  1016  1020  1024  1028  1032
Value:      1     2     3     4     5     6     7     8     9
Index:   [0][0][0][1][0][2][1][0][1][1][1][2][2][0][2][1][2][2]
```
### Formula to Calculate Address
```
Address of arr[i][j] = Base_Address + ((i * columns) + j) * sizeof(datatype)
```
---
## Accessing Elements
### Using Index Notation
```c
int matrix[3][3] = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
int element = matrix[1][2];  // Access row 1, column 2 → value is 6
matrix[0][0] = 10;           // Modify element at row 0, column 0
```
### Using Nested Loops
```c
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        printf("%d ", matrix[i][j]);
    }
    printf("\n");
}
```
---
## Common Operations
### 1. Traversing a 2D Array
```c
#include <stdio.h>
int main() {
    int arr[3][4] = {
        {1, 2, 3, 4},
        {5, 6, 7, 8},
        {9, 10, 11, 12}
    };
    
    printf("Array elements:\n");
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 4; j++) {
            printf("%3d ", arr[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```
**Output:**
```
Array elements:
  1   2   3   4 
  5   6   7   8 
  9  10  11  12 
```
### 2. Finding Sum of All Elements
```c
int sum = 0;
for (int i = 0; i < rows; i++) {
    for (int j = 0; j < cols; j++) {
        sum += arr[i][j];
    }
}
printf("Sum = %d\n", sum);
```
### 3. Finding Maximum and Minimum
```c
int max = arr[0][0];
int min = arr[0][0];
for (int i = 0; i < rows; i++) {
    for (int j = 0; j < cols; j++) {
        if (arr[i][j] > max) max = arr[i][j];
        if (arr[i][j] < min) min = arr[i][j];
    }
}
```
### 4. Transpose of a Matrix
```c
void transpose(int arr[][MAX], int result[][MAX], int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            result[j][i] = arr[i][j];
        }
    }
}
```
---
## Input and Output
### Taking Input from User
```c
#include <stdio.h>
int main() {
    int rows, cols;
    printf("Enter rows and columns: ");
    scanf("%d %d", &rows, &cols);
    
    int arr[rows][cols];
    
    printf("Enter elements:\n");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            scanf("%d", &arr[i][j]);
        }
    }
    
    printf("\nYou entered:\n");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            printf("%d ", arr[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```
---
## Solved Problems
### Problem 1: Matrix Addition
**Problem:** Add two matrices and store the result in a third matrix.
```c
#include <stdio.h>
int main() {
    int r, c;
    printf("Enter rows and columns: ");
    scanf("%d %d", &r, &c);
    
    int a[r][c], b[r][c], sum[r][c];
    
    printf("Enter elements of first matrix:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &a[i][j]);
    
    printf("Enter elements of second matrix:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &b[i][j]);
    
    // Addition
    for (int i = 0; i < r; i++) {
        for (int j = 0; j < c; j++) {
            sum[i][j] = a[i][j] + b[i][j];
        }
    }
    
    printf("\nSum of matrices:\n");
    for (int i = 0; i < r; i++) {
        for (int j = 0; j < c; j++) {
            printf("%d ", sum[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```
**Time Complexity:** O(r × c)  
**Space Complexity:** O(r × c)
---
### Problem 2: Matrix Multiplication
**Problem:** Multiply two matrices A(m×n) and B(n×p) to get C(m×p).
**Formula:** C[i][j] = Σ(A[i][k] × B[k][j]) for k = 0 to n-1
```c
#include <stdio.h>
int main() {
    int m, n, p;
    
    printf("Enter dimensions (m n p): ");
    scanf("%d %d %d", &m, &n, &p);
    
    int a[m][n], b[n][p], c[m][p];
    
    printf("Enter elements of first matrix (%dx%d):\n", m, n);
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            scanf("%d", &a[i][j]);
    
    printf("Enter elements of second matrix (%dx%d):\n", n, p);
    for (int i = 0; i < n; i++)
        for (int j = 0; j < p; j++)
            scanf("%d", &b[i][j]);
    
    // Initialize result matrix to 0
    for (int i = 0; i < m; i++)
        for (int j = 0; j < p; j++)
            c[i][j] = 0;
    
    // Matrix multiplication
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < p; j++) {
            for (int k = 0; k < n; k++) {
                c[i][j] += a[i][k] * b[k][j];
            }
        }
    }
    
    printf("\nProduct of matrices:\n");
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < p; j++) {
            printf("%d ", c[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```
**Time Complexity:** O(m × n × p)  
**Space Complexity:** O(m × p)
---
### Problem 3: Print Diagonal Elements
**Problem:** Print the main diagonal and anti-diagonal elements of a square matrix.
```c
#include <stdio.h>
int main() {
    int n;
    printf("Enter size of square matrix: ");
    scanf("%d", &n);
    
    int arr[n][n];
    
    printf("Enter elements:\n");
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            scanf("%d", &arr[i][j]);
    
    printf("\nMain diagonal: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i][i]);
    }
    
    printf("\nAnti-diagonal: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i][n-1-i]);
    }
    printf("\n");
    
    return 0;
}
```
**Time Complexity:** O(n²) for input, O(n) for printing diagonals  
**Space Complexity:** O(n²)
---
### Problem 4: Spiral Traversal
**Problem:** Print matrix elements in spiral order (clockwise from outside to inside).
```c
#include <stdio.h>
void spiralPrint(int arr[][100], int m, int n) {
    int top = 0, bottom = m - 1;
    int left = 0, right = n - 1;
    
    while (top <= bottom && left <= right) {
        // Print top row
        for (int i = left; i <= right; i++) {
            printf("%d ", arr[top][i]);
        }
        top++;
        
        // Print right column
        for (int i = top; i <= bottom; i++) {
            printf("%d ", arr[i][right]);
        }
        right--;
        
        // Print bottom row (if exists)
        if (top <= bottom) {
            for (int i = right; i >= left; i--) {
                printf("%d ", arr[bottom][i]);
            }
            bottom--;
        }
        
        // Print left column (if exists)
        if (left <= right) {
            for (int i = bottom; i >= top; i--) {
                printf("%d ", arr[i][left]);
            }
            left++;
        }
    }
}
int main() {
    int arr[4][4] = {
        {1,  2,  3,  4},
        {5,  6,  7,  8},
        {9, 10, 11, 12},
        {13, 14, 15, 16}
    };
    
    printf("Spiral order: ");
    spiralPrint(arr, 4, 4);
    printf("\n");
    
    return 0;
}
```
**Output:** `1 2 3 4 8 12 16 15 14 13 9 5 6 7 11 10`
**Time Complexity:** O(m × n)  
**Space Complexity:** O(1)
---
### Problem 5: Search in a Sorted Matrix
**Problem:** Search for an element in a matrix where each row and column is sorted in ascending order.
```c
#include <stdio.h>
#include <stdbool.h>
bool searchMatrix(int arr[][100], int m, int n, int target) {
    int row = 0;
    int col = n - 1;  // Start from top-right corner
    
    while (row < m && col >= 0) {
        if (arr[row][col] == target) {
            printf("Found at position (%d, %d)\n", row, col);
            return true;
        }
        else if (arr[row][col] > target) {
            col--;  // Move left
        }
        else {
            row++;  // Move down
        }
    }
    
    return false;
}
int main() {
    int arr[4][4] = {
        {1,  4,  7,  11},
        {2,  5,  8,  12},
        {3,  6,  9,  16},
        {10, 13, 14, 17}
    };
    
    int target = 8;
    
    if (!searchMatrix(arr, 4, 4, target)) {
        printf("Element not found\n");
    }
    
    return 0;
}
```
**Time Complexity:** O(m + n)  
**Space Complexity:** O(1)
---
### Problem 6: Row-wise and Column-wise Sum
**Problem:** Calculate and print the sum of each row and each column.
```c
#include <stdio.h>
int main() {
    int m, n;
    printf("Enter rows and columns: ");
    scanf("%d %d", &m, &n);
    
    int arr[m][n];
    
    printf("Enter elements:\n");
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            scanf("%d", &arr[i][j]);
    
    // Row-wise sum
    printf("\nRow-wise sum:\n");
    for (int i = 0; i < m; i++) {
        int sum = 0;
        for (int j = 0; j < n; j++) {
            sum += arr[i][j];
        }
        printf("Row %d: %d\n", i, sum);
    }
    
    // Column-wise sum
    printf("\nColumn-wise sum:\n");
    for (int j = 0; j < n; j++) {
        int sum = 0;
        for (int i = 0; i < m; i++) {
            sum += arr[i][j];
        }
        printf("Column %d: %d\n", j, sum);
    }
    
    return 0;
}
```
**Time Complexity:** O(m × n)  
**Space Complexity:** O(1) excluding input array
---
### Problem 7: Rotate Matrix by 90 Degrees
**Problem:** Rotate a square matrix 90 degrees clockwise in-place.
```c
#include <stdio.h>
void transpose(int arr[][100], int n) {
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            // Swap arr[i][j] and arr[j][i]
            int temp = arr[i][j];
            arr[i][j] = arr[j][i];
            arr[j][i] = temp;
        }
    }
}
void reverseRows(int arr[][100], int n) {
    for (int i = 0; i < n; i++) {
        int left = 0, right = n - 1;
        while (left < right) {
            int temp = arr[i][left];
            arr[i][left] = arr[i][right];
            arr[i][right] = temp;
            left++;
            right--;
        }
    }
}
void rotate90(int arr[][100], int n) {
    transpose(arr, n);
    reverseRows(arr, n);
}
void printMatrix(int arr[][100], int n) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            printf("%2d ", arr[i][j]);
        }
        printf("\n");
    }
}
int main() {
    int arr[100][100] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };
    int n = 3;
    
    printf("Original matrix:\n");
    printMatrix(arr, n);
    
    rotate90(arr, n);
    
    printf("\nRotated 90 degrees clockwise:\n");
    printMatrix(arr, n);
    
    return 0;
}
```
**Output:**
```
Original matrix:
 1  2  3 
 4  5  6 
 7  8  9 
Rotated 90 degrees clockwise:
 7  4  1 
 8  5  2 
 9  6  3 
```
**Time Complexity:** O(n²)  
**Space Complexity:** O(1)
---
### Problem 8: Saddle Point
**Problem:** Find saddle point(s) in a matrix. A saddle point is an element that is the minimum in its row and maximum in its column.
```c
#include <stdio.h>
#include <stdbool.h>
void findSaddlePoint(int arr[][100], int m, int n) {
    bool found = false;
    
    for (int i = 0; i < m; i++) {
        // Find minimum in current row
        int minCol = 0;
        for (int j = 1; j < n; j++) {
            if (arr[i][j] < arr[i][minCol]) {
                minCol = j;
            }
        }
        
        // Check if this element is maximum in its column
        bool isSaddle = true;
        for (int k = 0; k < m; k++) {
            if (arr[k][minCol] > arr[i][minCol]) {
                isSaddle = false;
                break;
            }
        }
        
        if (isSaddle) {
            printf("Saddle point found: %d at position (%d, %d)\n", 
                   arr[i][minCol], i, minCol);
            found = true;
        }
    }
    
    if (!found) {
        printf("No saddle point found\n");
    }
}
int main() {
    int arr[3][3] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };
    
    findSaddlePoint(arr, 3, 3);
    
    return 0;
}
```
**Time Complexity:** O(m × n × m) = O(m² × n)  
**Space Complexity:** O(1)
---
## Practice Problems
### Easy Level
1. **Sum of Matrix Boundary Elements**
   - Find the sum of all boundary elements of a matrix
   - Input: `[[1,2,3], [4,5,6], [7,8,9]]`
   - Output: `1+2+3+6+9+8+7+4 = 40`
2. **Check Identity Matrix**
   - Check if a given square matrix is an identity matrix
   - Identity matrix has 1s on main diagonal and 0s elsewhere
3. **Upper and Lower Triangular Sum**
   - Find sum of upper triangular and lower triangular elements separately
4. **Wave Print**
   - Print matrix in wave form:
   ```
   1  2  3
   4  5  6
   7  8  9
   Output: 1 4 7 8 5 2 3 6 9
   ```
5. **Swap Rows**
   - Swap two specified rows in a matrix
### Medium Level
6. **Set Matrix Zeroes**
   - If an element is 0, set its entire row and column to 0
   - Try to solve in-place with O(1) extra space
7. **Matrix Path Sum**
   - Find maximum sum path from top-left to bottom-right
   - You can only move right or down
8. **Check Symmetric Matrix**
   - Check if matrix is symmetric (A[i][j] == A[j][i] for all i,j)
9. **Zigzag Traversal**
   - Print matrix in zigzag order (alternating direction for each row)
10. **Find Kth Smallest Element**
    - Find the kth smallest element in a row-wise and column-wise sorted matrix
### Hard Level
11. **Median in Row-wise Sorted Matrix**
    - Find median of all elements in a matrix where each row is sorted
12. **Maximum Rectangle with All 1s**
    - In a binary matrix, find the area of largest rectangle containing only 1s
13. **Shortest Path in Binary Matrix**
    - Find shortest path from top-left to bottom-right in a binary matrix
    - You can move in 8 directions, and can only move through 0s
14. **Count Islands**
    - Count number of islands in a binary matrix
    - An island is a group of connected 1s (connected horizontally or vertically)
15. **Matrix Chain Multiplication**
    - Find minimum number of multiplications needed to multiply a chain of matrices
---
## Important Points to Remember
> [!IMPORTANT]
> - Column size must always be specified in 2D array declaration
> - Arrays are stored in row-major order in memory
> - Array indexing starts from 0
> - Bounds checking is not automatic in C - accessing out of bounds causes undefined behavior
> [!TIP]
> - Use `#define` for array sizes to make code more maintainable
> - Initialize arrays to avoid garbage values
> - For dynamic sizing, consider using Variable Length Arrays (VLAs) or dynamic memory allocation
> [!WARNING]
> - Passing 2D arrays to functions requires specifying column size
> - Very large 2D arrays may cause stack overflow - use dynamic allocation
> - Always validate array indices before access
---
## Common Patterns and Techniques
### 1. Four-Direction Movement (Up, Down, Left, Right)
```c
int dx[] = {-1, 1, 0, 0};
int dy[] = {0, 0, -1, 1};
for (int dir = 0; dir < 4; dir++) {
    int newX = x + dx[dir];
    int newY = y + dy[dir];
    // Check bounds and process
}
```
### 2. Eight-Direction Movement
```c
int dx[] = {-1, -1, -1, 0, 0, 1, 1, 1};
int dy[] = {-1, 0, 1, -1, 1, -1, 0, 1};
```
### 3. Passing 2D Arrays to Functions
```c
// Method 1: Specify all dimensions
void func(int arr[3][4]) { }
// Method 2: Specify column size only
void func(int arr[][4], int rows) { }
// Method 3: Using pointers (advanced)
void func(int (*arr)[4], int rows) { }
```
---
## Conclusion
Two-dimensional arrays are powerful data structures for representing matrices and grids. Master the basics of declaration, initialization, traversal, and common operations. Practice the problems to strengthen your understanding and become proficient in matrix manipulation.
Happy Coding! 🚀
