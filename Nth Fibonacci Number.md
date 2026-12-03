## 01. Nth Fibonacci Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-fibonacci-number1335/1)

### Problem Description

**Task:** Find the n-th Fibonacci number for a given non-negative integer n.The Fibonacci sequence is defined as:
F(0) = 0
F(1) = 1
F(n) = F(n - 1) + F(n - 2) for n ≥ 2

#### Examples

##### Example 1

- **Input:**
```text
n = 5
```
- **Output:**
```text
5
```
- **Explanation:** The 5th Fibonacci number is 5.

##### Example 2

- **Input:**
```text
n = 0
```
- **Output:**
```text
0
```
- **Explanation:** The 0th Fibonacci number is 0.

##### Example 3

- **Input:**
```text
n = 1
```
- **Output:**
```text
1
```
- **Explanation:** The 1st Fibonacci number is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(log n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-03 21:32:48
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def nthFibonacci(self, n: int) -> int:
        if n == 0:
            return 0
        if n == 1:
            return 1

        prev2, prev1 = 0, 1
        for _ in range(2, n + 1):
            curr = prev1 + prev2
            prev2, prev1 = prev1, curr

        return prev1
```

*Generated on: 03/12/2026, 21:33:10*