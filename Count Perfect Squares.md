## 01. Count Perfect Squares

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-squares3649/1)

### Problem Description

**Task:** Given a positive integer n, find the number of perfect squares that are less than n in the sample space of perfect squares. The sample space consists of all perfect squares starting from 1 (i.e., 1, 4, 9, 16, 25, …)Examples :Input: n = 9

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** 1 is the only Perfect Square less than 3. So, the Output is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** sqrt(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 22:18:32
- **Status:** Correct
- **Marks:** 0

```python
import math

class Solution:
    def countSquares(self, n):
        return math.isqrt(n - 1)
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-24 20:59:38
- **Status:** Correct
- **Marks:** 0

```python
import math

class Solution:
    def countSquares(self, n):
        return math.isqrt(n - 1)
```

#### Solution 3 (Python)

- **Submitted:** 2026-12-23 21:41:29
- **Status:** Correct
- **Marks:** 1

```python
import math

class Solution:
    def countSquares(self, n):
        return math.isqrt(n - 1)
```

*Generated on: 26/12/2026, 22:18:54*