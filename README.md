# Moglix Hiring Assignment

## Problem Statement

Given a string containing only the characters `'('` and `')'`, return the length of the longest valid (well-formed) parentheses substring.

### Examples

**Example 1**

**Input**

```text
s = "(()"
```

**Output**


```text
2
```

**Explanation**

The longest valid parentheses substring is `"()"`.

---

**Example 2**

**Input**

```text
s = ")()())"
```

**Output**

```text
4
```

**Explanation**

The longest valid parentheses substring is `"()()"`.

---

**Example 3**

**Input**

```text
s = ""
```

**Output**

```text
0
```

---

## Solution Approach

This solution uses a **Stack** to keep track of indices of parentheses.

* Initialize the stack with `-1` to serve as the base index.
* Traverse the string from left to right.
* If the current character is `'('`, push its index onto the stack.
* If the current character is `')'`, pop an index from the stack.

  * If the stack becomes empty, push the current index as the new base.
  * Otherwise, calculate the length of the current valid substring using the current index and the index at the top of the stack.
* Keep track of the maximum valid substring length encountered during traversal.

## Algorithm

1. Create an empty stack and push `-1`.
2. Iterate through each character in the string.
3. For every `'('`, push its index.
4. For every `')'`:

   * Pop the top element.
   * If the stack is empty, push the current index.
   * Otherwise, update the maximum length using:

     ```
     currentLength = currentIndex - stack.peek()
     ```
5. Return the maximum length.

## Complexity Analysis

* **Time Complexity:** `O(n)`
* **Space Complexity:** `O(n)`

where `n` is the length of the input string.

## Project Structure

```text
moglix-hiring-assignment/
│
├── README.md
└── src/
    └── LongestValidParenthesesSolver.java
```

## How to Run

### Compile

```bash
javac src/LongestValidParenthesesSolver.java
```

### Run

```bash
java -cp src LongestValidParenthesesSolver
```

## Sample Output

```text
Input: "(()"
Output: 2

Input: ")()())"
Output: 4

Input: ""
Output: 0

Input: "()(()"
Output: 2

Input: "((()))"
Output: 6
```

## Language

* Java

## Author

**Achaman Pathak**
