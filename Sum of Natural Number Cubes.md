## 01. Sum of Natural Number Cubes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1?source=explore)

### Problem Description

**Task:** Given an integer n, calculate the sum of series 1³ + 2³ + 3³ + 4³ + … till n-th term.Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
784
```
- **Explanation:** 1³ + 2³ + 3³ + 4³ + 5³ + 6³ + 7³ = 784

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-11 20:39:52
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def sumOfSeries(self, n: int) -> int:
        # Sum of first n natural numbers: n * (n + 1) // 2
        s = (n * (n + 1)) // 2
        # Square that sum to get the sum of cubes
        return s * s
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-11 20:39:15
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def sumOfSeries(self, n: int) -> int:
        # Sum of first n natural numbers: n * (n + 1) // 2
        s = (n * (n + 1)) // 2
        # Square that sum to get the sum of cubes
        return s * s
```

*Generated on: 11/12/2026, 20:40:11*