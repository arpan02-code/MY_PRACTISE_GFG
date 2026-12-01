## 01. Java code

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/dequeue-traversal/1)

### Problem Description

**Task:** Given a deque dq containing integer elements, the task is to traverse the dq and print elements of it. Note: Print a newline at the end.

#### Examples

##### Example 1

- **Input:**
```text
dq = [1, 2, 3, 4, 5]
```
- **Output:**
```text
1 2 3 4 5
```
- **Explanation:** dq will look like [1, 2, 3, 4, 5].

##### Example 2

- **Input:**
```text
dq = [1]
```
- **Output:**
```text
1
```
- **Explanation:** dq will look like [1].

#### Constraints

- **1.** `1 ≤ dq.size() ≤ 10⁵`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-01 21:25:12
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def printDeque(self, dq):
        print(" ".join(str(x) for x in dq))
```

*Generated on: 01/12/2026, 21:25:36*