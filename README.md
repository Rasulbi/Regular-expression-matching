# 🧩 Regular Expression Matching (LeetCode #10)

## 📌 Problem Statement

Given an input string `s` and a pattern `p`, implement regular expression matching with support for:

* `.` → Matches any single character
* `*` → Matches zero or more of the preceding element

The matching should cover the **entire input string**, not partial.

---

## 🧪 Examples

### Example 1:

```
Input: s = "aa", p = "a"
Output: false
```

### Example 2:

```
Input: s = "aa", p = "a*"
Output: true
```

---

## 🧠 Approach: Dynamic Programming

We use a **2D DP table**:

```
dp[i][j] = true/false
```

### Meaning:

* `dp[i][j]` → First `i` characters of string `s` match first `j` characters of pattern `p`

---

## ⚙️ Algorithm Steps

1. Initialize:

   * `dp[0][0] = true` (empty string matches empty pattern)

2. Handle patterns like `a*`, `a*b*`:

   * If `*` appears, it can eliminate the previous character

3. Fill DP table:

   * If characters match OR pattern has `.` → move diagonally
   * If pattern has `*`:

     * Zero occurrence → ignore previous char
     * One/more occurrence → check previous match

---


## ⏱ Time & Space Complexity

* Time Complexity: **O(m × n)**
* Space Complexity: **O(m × n)**

---

## 🎯 Key Points

* `.` → matches any single character
* `*` → depends on previous character
* Always consider:

  * Zero occurrence
  * Multiple occurrences
* Must match **entire string**

---

## 🚀 Conclusion

This problem is a classic **Dynamic Programming + String Matching** problem frequently asked in interviews. Mastering it helps in understanding complex pattern matching logic.

---
# Regular-expression-matching
