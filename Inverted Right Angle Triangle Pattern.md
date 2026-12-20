## 01. Inverted Right Angle Triangle Pattern

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/inverted-right-angletriangle-1605691171--104349/1)

### Problem Description

**Task:** Given an integer n, the task is to print an inverted right-angled triangle pattern using the * character. The pattern contains n rows, with the first row containing n stars and each subsequent row containing one fewer star.Examples: Input: n = 5

#### Examples

##### Example 1

- **Explanation:** Length of perpendicular and base of triangle is 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-20 19:01:01
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def rightPattern(self, n: int) -> None:
        # code here
        for i in range(n,0,-1):
            for j in range(1, i+1):
                print("*",end='')
                
                
            print()
```

*Generated on: 20/12/2026, 19:01:19*