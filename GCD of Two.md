## 01. GCD of Two

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/gcd-of-two-numbers3459/1?source=explore)

### Problem Description

**Task:** Given two positive integers a and b, find GCD of a and b.

> **Note:** Don't use the inbuilt gcd function

#### Examples

##### Example 1

- **Input:**
```text
a = 20, b = 28
```
- **Output:**
```text
4
```
- **Explanation:** GCD of 20 and 28 is 4

##### Example 2

- **Input:**
```text
a = 60, b = 36
```
- **Output:**
```text
12
```
- **Explanation:** GCD of 60 and 36 is 12

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(min(a, b)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-08 20:09:45
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def gcd(self, a, b):
        # Jab tak b zero nahi ho jaata, loop chalao (Euclidean Algorithm)
        while b != 0:
            # 'a' ko 'b' banao aur 'b' ko remainder (a % b) banao
            a, b = b, a % b

        # Jab b == 0 ho jaaye, tab 'a' hi hamara GCD hota hai
        return a
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-08 20:09:38
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def gcd(self, a, b):
        # Jab tak b zero nahi ho jaata, loop chalao (Euclidean Algorithm)
        while b != 0:
            # 'a' ko 'b' banao aur 'b' ko remainder (a % b) banao
            a, b = b, a % b

        # Jab b == 0 ho jaaye, tab 'a' hi hamara GCD hota hai
        return a
```

*Generated on: 08/12/2026, 20:09:54*