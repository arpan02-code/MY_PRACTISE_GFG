## 01. Prime Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prime-number2314/1?source=explore)

### Problem Description

**Task:** Given a number n, find if it is a prime number or not.Examples :Input: n = 7

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 1 has only one divisor (1 itself), which is not sufficient for it to be considered prime.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-09 14:39:14
- **Status:** Correct
- **Marks:** 0

```python
class Solution:

  def isPrime(self, n):
    if n <= 1:
      return False
    if n <= 3:
      return True
    if n % 2 == 0 or n % 3 == 0:
      return False

    i = 5
    while i * i <= n:
      if n % i == 0 or n % (i + 2) == 0:
        return False
      i += 6

    return True
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-09 14:38:55
- **Status:** Correct
- **Marks:** 2

```python
class Solution:

  def isPrime(self, n):
    if n <= 1:
      return False
    if n <= 3:
      return True
    if n % 2 == 0 or n % 3 == 0:
      return False

    i = 5
    while i * i <= n:
      if n % i == 0 or n % (i + 2) == 0:
        return False
      i += 6

    return True
```

*Generated on: 09/12/2026, 14:39:17*