## 01. Quadratic Equation Roots

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/quadratic-equation-roots/1?source=explore)

### Problem Description

**Task:** Given a quadratic equation ax^2 + bx + c = 0, find its roots. If the equation has real roots, then return floor value of each root in decreasing order, If the roots are imaginary return -1, the driver code will print Imaginary.Examples:Input: a = 1, b = -2, c = 1

#### Examples

##### Example 1

- **Output:**
```text
[4, 3]
```
- **Explanation:** Roots of equation x^2 - 7x + 12 are 4 and 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-04 21:02:17
- **Status:** Correct
- **Marks:** 0

```python
import math


class Solution:

  def quadraticRoots(self, a, b, c):
    d = b * b - 4 * a * c
    if d < 0:
      return [-1]

    r1 = math.floor((-b + math.sqrt(d)) / (2 * a))
    r2 = math.floor((-b - math.sqrt(d)) / (2 * a))

    if r1 < r2:
      r1, r2 = r2, r1
    return [r1, r2]
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-04 21:02:03
- **Status:** Correct
- **Marks:** 1

```python
import math


class Solution:

  def quadraticRoots(self, a, b, c):
    d = b * b - 4 * a * c
    if d < 0:
      return [-1]

    r1 = math.floor((-b + math.sqrt(d)) / (2 * a))
    r2 = math.floor((-b - math.sqrt(d)) / (2 * a))

    if r1 < r2:
      r1, r2 = r2, r1
    return [r1, r2]
```

*Generated on: 04/12/2026, 21:02:39*