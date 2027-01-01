## 01. Container With Most Water

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/container-with-most-water0535/1)

### Problem Description

**Task:** Given an array arr[] of non-negative integers, where each element arr[i] represents the height of the vertical lines, find the maximum amount of water that can be contained between any two lines, together with the x-axis.Note: In the case of a single vertical line it will not be able to hold water.Examples:Input: arr[] = [1, 5, 4, 3]

#### Examples

##### Example 1

- **Output:**
```text
12
```
- **Explanation:** 5 and 3 are 4 distance apart. So the size of the base is 4. Height of container = min(5, 3) = 3. So, total area to hold water = 4 * 3 = 12.Input: arr[] = [2, 1, 8, 6, 4, 6, 5, 5]Output: 25 Explanation: 8 and 5 are 5 distance apart. So the size of the base is 5. Height of container = min(8, 5) = 5. So, the total area to hold water = 5 * 5 = 25.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 22:36:10
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def maxWater(self, arr):
        left, right, max_area = 0, len(arr) - 1, 0

        while left < right:
            max_area = max(max_area, (right - left) * min(arr[left], arr[right]))
            if arr[left] < arr[right]:
                left += 1
            else:
                right -= 1

        return max_area
```

#### Solution 2 (Python)

- **Submitted:** 2026-10-14 19:59:18
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def maxWater(self, arr):
        left, right, max_area = 0, len(arr) - 1, 0

        while left < right:
            max_area = max(max_area, (right - left) * min(arr[left], arr[right]))
            if arr[left] < arr[right]:
                left += 1
            else:
                right -= 1

        return max_area
```

*Generated on: 01/01/2027, 22:36:32*