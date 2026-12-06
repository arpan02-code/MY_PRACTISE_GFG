## 01. Digits in N that Divide it

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-digits-in-given-number-n-which-divide-n3331/1?source=explore)

### Problem Description

**Task:** Given a non-negative integer s represented as a string, count the number of digits in s that divide the number represented by s.A digit is considered valid only if it is non-zero and the number represented by s is divisible by that digit.If a digit appears multiple times in s, each occurrence should be counted separately.Examples:Input: s = "35"

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** Every digit in "1122324" divides 1122324. So the answer is 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-06 21:53:31
- **Status:** Correct
- **Marks:** 4

```python
class Solution:

  def divisibleByDigits(self, s):
    # Precompute whether `s` is divisible by each digit 1..9
    divisible = {}
    for d in range(1, 10):
      rem = 0
      for ch in s:
        rem = (rem * 10 + (ord(ch) - 48)) % d
      divisible[d] = rem == 0

    count = 0
    for ch in s:
      d = ord(ch) - 48
      if d != 0 and divisible[d]:
        count += 1

    return count
```

*Generated on: 06/12/2026, 21:53:52*