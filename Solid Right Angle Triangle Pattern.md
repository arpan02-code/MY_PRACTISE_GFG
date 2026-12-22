## 01. Solid Right Angle Triangle Pattern

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/right-angle-triangle-1605685807/1)

### Problem Description

**Task:** Given an integer n. Write a program to print the Right angle triangle wall. The length of perpendicular and base is s. Note: Print exactly single " " after "*". Print a new line after printing the triangle.Examples:Input: n = 4

#### Examples

##### Example 1

- **Explanation:** * * * * * * * * * * Explanation: Length of perpendicular and base of triangle is 4 .Input: n = 3 * * * * * * Explanation: Length of perpendicular and base of triangle is 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-22 20:43:27
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def printPattern(self, n):
        # code here 
        for i in range(1,n+1):
            for k in range(1,i+1):
                print('* ',end='')
            print()
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-19 21:59:08
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def printPattern(self, n):
        # code here 
        for i in range(1,n+1):
            for j in range(1,i+1):
                print('* ',end='')
            print()
```

*Generated on: 22/12/2026, 20:43:47*