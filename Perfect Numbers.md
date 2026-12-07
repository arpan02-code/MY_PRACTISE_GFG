## 01. Perfect Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/perfect-numbers3207/1?source=explore)

### Problem Description

**Task:** Given a number n, check if the number is perfect or not. A number is said to be perfect if sum of all its factors excluding the number itself is equal to the number.Examples:Input: n = 6

#### Examples

##### Example 1

- **Output:**
```text
falseExplanation: Factors of 15 are 1, 3, 5, 15. Excluding 15 their sum is 9 which is not equal to n itself. So, it's not a Perfect Number.
```
- **Explanation:** Factors of 6 are 1, 2, 3 and 6. Excluding 6 their sum is 6 which is equal to n itself. So, it's a Perfect Number.Input: n = 10

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-07 21:00:21
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isPerfect(self, n):
        if n <= 1:
            return False

        c_sum = 1
        limit = int(n ** 0.5)

        for d in range(2, limit + 1):
            if n % d == 0:
                c_sum += d
                pair = n // d
                if pair != d and pair != n:
                    c_sum += pair

        return c_sum == n
```

*Generated on: 07/12/2026, 21:00:41*