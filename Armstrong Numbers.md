## 01. Armstrong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, determine whether it is an Armstrong number or not.An Armstrong number is a number where, sum of each digit raised to the power digit count, is equal to the original number.Examples:Input: n = 153

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 1³ + 5³ + 3³ = 153, which is equal to the original number.

##### Example 2

- **Input:**
```text
n = 1634Output: true
```
- **Output:**
```text
false
```
- **Explanation:** 1³ + 0³ + 0³ = 1, which is not equal to 100.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(d), where d is the number of digits in nAuxiliary Space: O(d)
- **Expected Auxiliary Space Complexity:** O(d)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-10 13:34:16
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def armstrongNumber(self, n: int) -> bool:
        # code here
        digit = str(n)
        power = len(digit)
        sum_digit= sum(int(d)**power for d in digit)
        if sum_digit == n:
            return True
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-10 13:34:05
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def armstrongNumber(self, n: int) -> bool:
        # code here
        digit = str(n)
        power = len(digit)
        sum_digit= sum(int(d)**power for d in digit)
        if sum_digit == n:
            return True
```

*Generated on: 10/12/2026, 13:34:37*