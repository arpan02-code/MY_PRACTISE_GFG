## 01. class Solution: def lcmAndGcd(self, a : int, b : int) -> List[int]: # code here L1,T2=a,b while b>0: r=a%b a=b b=r gcd=a lcm=int((L1*T2)/gcd) return lcm,gcd

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lcm-and-gcd4516/1?source=explore)

### Problem Description

**Task:** Given two integers a and b, You have to compute their LCM and GCD and return an array containing their LCM and GCD.Examples:Input: a = 5 , b = 10

#### Examples

##### Example 1

- **Output:**
```text
[1, 1]
```
- **Explanation:** LCM of 1 and 1 is 1, while their GCD is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log(min(a, b))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-12 20:54:11
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def lcmAndGcd(self, a: int, b: int) -> List[int]:
        # code here
        x,y =a,b
        
        while y:
            x,y= y,x%y
        gdc=x
        
        lcm=(a*b)//gdc
        
        return[lcm,gdc]
```

*Generated on: 12/12/2026, 20:54:33*