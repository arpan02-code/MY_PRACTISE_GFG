## 01. Swap Two Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/swap-the-numbers/1)

### Problem Description

**Task:** Given two numbers a and b, you need to swap their values so a holds the value of b and b holds the value of a.Examples :Input: a = 1 b = 2

#### Examples

##### Example 1

- **Output:**
```text
2 1
```
- **Explanation:** Initially a = 1 and b = 2, now a = 2 and b = 1.

##### Example 2

- **Input:**
```text
a = 6 b = 7 Output: 7 6
```
- **Explanation:** Initially a = 6 and b = 7, now a = 7 and b = 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 22:22:20
- **Status:** Correct
- **Marks:** 0

```python
a = int(input())
b = int(input())
temp=a
# code here
a=b
b=temp

print(a,temp , end='')
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-21 22:22:04
- **Status:** Correct
- **Marks:** 0

```python
a = int(input())
b = int(input())
temp=a
# code here
a=b
b=temp

print(a,temp , end='')
```

#### Solution 3 (Python)

- **Submitted:** 2026-09-07 19:02:34
- **Status:** Correct
- **Marks:** 1

```python
a = int(input())
b = int(input())

# code here
a , b = b, a
print(a, b)
```

*Generated on: 21/12/2026, 22:22:35*