## 01. Add Two Fractions

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/add-two-fractions/1)

### Problem Description

**Task:** Given four integers num1, den1, num2, and den2, representing two fractions num1/den1 and num2/den2, find their sum and return the resulting fraction in its simplified form.Return the answer as an array of two integers:The first element represents the numerator.The second element represents the denominator.Note: The driver will print the result in the format num/den.Examples : Input: num1 = 1, den1 = 500, num2 = 2, den2 = 500

#### Examples

##### Example 1

- **Output:**
```text
[1, 2]
```
- **Explanation:** 1/6 + 1/3 = 1/6 + 2/6 = 3/6 = 1/2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(min(numerator, denominator)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 19:53:39
- **Status:** Correct
- **Marks:** 1

```python
import math


class Solution:

  def addFraction(self, num1: int, den1: int, num2: int, den2: int):
    num = num1 * den2 + num2 * den1
    den = den1 * den2

    g = math.gcd(num, den)
    return [num // g, den // g]
```

*Generated on: 30/12/2026, 19:53:55*