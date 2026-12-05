## 01. Reverse Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-an-array/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an array of integers arr[], reverse the array in place.Examples:Input: arr = [1, 4, 3, 2, 6, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1]Explanation: The array has only single element, hence the reversed array is same as the original.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 21:31:35
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def reverseArray(self, arr):
        # code here
        l= 0 
        r= len(arr) - 1
        
        while l<r:
            arr[l],arr[r]=arr[r],arr[l]
            r -=1
            l+=1
        return arr
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-05 21:31:22
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def reverseArray(self, arr):
        # code here
        l= 0 
        r= len(arr) - 1
        
        while l<r:
            arr[l],arr[r]=arr[r],arr[l]
            r -=1
            l+=1
        return arr
```

*Generated on: 05/12/2026, 21:31:59*