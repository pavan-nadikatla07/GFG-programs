## 01. Lambda Expression

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lambda-expression-in-c/1?selectedLang=java)

### Problem Description

**Task:** You need to use lambda expression to calculate square of a given number n.Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
36
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-30 14:16:39
- **Status:** Correct
- **Marks:** 2

```java
interface Square {
    int calculate(int n);
}

class Solution {
    public static int square(int n) {
        Square s = x -> x * x;
        return s.calculate(n);
    }
}
```

*Generated on: 30/12/2026, 3:23:53 pm*