## 01. Lambda with Multiple Parameters

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/multi-parameters-lambda-expression/1?selectedLang=java)

### Problem Description

**Task:** Given two positive integers a and b. Implement a lambda expression to compute their sum. Complete the function helperFunction() which takes no arguments and returns an instance implementing the functional interface Add. The interface Add contains a member function addParameters(int a, int b). Implement addParameters inside helperFunction() using a lambda expression to return the sum of the two integers, and return the interface instance. The driver code invokes addParameters(a, b) using the returned object and prints the result.Examples : Input: a = 5, b = 7

#### Examples

##### Example 1

- **Output:**
```text
6
```
- **Explanation:** The sum of 1 and 5 is 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-30 14:53:25
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public Add helperFunction() {
        // code here
        return (a,b)->a+b;
    }
}
```

*Generated on: 30/12/2026, 3:22:52 pm*