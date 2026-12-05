## 01. Check Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an array arr[], check whether it is sorted in non-decreasing order. Return true if it is sorted otherwise false.Examples:Input: arr[] = [10, 20, 30, 40, 50]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The given array is not sorted.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 21:23:10
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isSorted(self, arr):
        # code here
        for i in range(1,len(arr)):
            if arr[i]<arr[i-1]:
                return False
        return True
```

*Generated on: 05/12/2026, 21:23:31*