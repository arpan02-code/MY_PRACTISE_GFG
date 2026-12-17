## 01. Largest Prime Factor

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/largest-prime-factor2601/1?source=explore)

### Problem Description

**Task:** Given a number n, your task is to find the largest prime factor of n.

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
- **Explanation:** The prime factorization of 5 is just 5. Therefore, the largest prime factor is 5.

##### Example 2

- **Input:**
```text
n = 24
```
- **Output:**
```text
3
```
- **Explanation:** The prime factorization of 24 is 2³×3. Among the prime factors (2, 3), the largest is 3.

##### Example 3

- **Input:**
```text
n = 13195
```
- **Output:**
```text
29
```
- **Explanation:** The prime factorization of 13195 is 5×7×13×29. The largest prime factor is 29.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-17 21:47:55
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def largestPrimeFactor(self, n: int) -> int:
        max_prime = -1

        # Divide out all factors of 2
        while n % 2 == 0:
            max_prime = 2
            n //= 2

        # Check odd divisors up to sqrt(n)
        d = 3
        while d * d <= n:
            while n % d == 0:
                max_prime = d
                n //= d
            d += 2

        # If a prime factor greater than sqrt(initial n) remains
        if n > 1:
            max_prime = n

        return max_prime
```

*Generated on: 17/12/2026, 21:47:59*