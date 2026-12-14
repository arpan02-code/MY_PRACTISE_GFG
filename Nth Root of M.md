## 01. Nth Root of M

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-nth-root-of-m5843/1?source=explore)

### Problem Description

**Task:** You are given 2 numbers n and m, the task is to find ^n√m (n^th root of m). If the root is not integer then return -1.

#### Examples

##### Example 1

- **Input:**
```text
n = 3, m = 8
```
- **Output:**
```text
2
```
- **Explanation:** 2³ = 8

##### Example 2

- **Input:**
```text
n = 3, m = 9
```
- **Output:**
```text
-1
```
- **Explanation:** 3rd root of 9 is not integer.

##### Example 3

- **Input:**
```text
n = 4, m = 16
```
- **Output:**
```text
2
```
- **Explanation:** 2⁴ = 16

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-14 21:48:12
- **Status:** Correct
- **Marks:** 4

```python
class Solution:

  def nthRoot(self, n: int, m: int) -> int:
    if m == 0:
      return 0
    if n == 1:
      return m

    low, high = 1, m

    while low <= high:
      mid = (low + high) // 2

      power = 1
      for _ in range(n):
        power *= mid
        if power > m:
          break

      if power == m:
        return mid
      elif power < m:
        low = mid + 1
      else:
        high = mid - 1

    return -1
```

*Generated on: 14/12/2026, 21:48:27*