## 01. Today's GFG POTD Solution ✅ in O(1)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-coding2452/1)

### Problem Description

**Task:** Given an integer n, compute the sum of all natural numbers from 1 to n (inclusive).Examples:Input: n = 6

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** The sum of natural numbers up to 4 is: 1 + 2 + 3 + 4 = 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-25 19:03:31
- **Status:** Correct
- **Marks:** 0

```python
n = int(input())
s=0

for i in range(1,n+1): 
    s+=i
print(s)
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-25 19:03:01
- **Status:** Correct
- **Marks:** 0

```python
n = int(input())
s=0

for i in range(1,n+1): 
    s+=i
print(s)
```

#### Solution 3 (Python)

- **Submitted:** 2026-11-26 21:36:55
- **Status:** Correct
- **Marks:** 1

```python
def solve(n):
  total = 0
  for x in range(1, n + 1):
    total += x
  return total


n = int(input())
print(solve(n))
```

*Generated on: 25/12/2026, 19:03:53*