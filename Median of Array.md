## 01. Median of Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-the-median0527/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of integers, calculate the median.Examples:Input: arr[] = [90, 100, 78, 89, 67]

#### Examples

##### Example 1

- **Output:**
```text
89
```
- **Explanation:** After sorting the array middle element is the median

##### Example 2

- **Input:**
```text
arr[] = [56, 67, 30, 79]
```
- **Output:**
```text
61.5
```
- **Explanation:** In case of even number of elements, average of two middle elements is the median. Input: arr[] = [1, 2]Output: 1.5Explanation: The average of both elements will result in 1.5.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-15 22:08:45
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def findMedian(self, arr):
    
        arr.sort()

        n = len(arr)

        if n % 2 != 0:
            
            return arr[n // 2]
        else:
            mid1 = arr[(n // 2) - 1]
            mid2 = arr[n // 2]
            return (mid1 + mid2) / 2
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-15 22:08:34
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def findMedian(self, arr):
    
        arr.sort()

        n = len(arr)

        if n % 2 != 0:
            
            return arr[n // 2]
        else:
            mid1 = arr[(n // 2) - 1]
            mid2 = arr[n // 2]
            return (mid1 + mid2) / 2
```

*Generated on: 15/12/2026, 22:09:02*