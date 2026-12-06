# Problem: Valid Parentheses (Easy)

**Link:** https://leetcode.com/problems/valid-parentheses/

### Approach

I used a stack to check matching parentheses. Opening brackets are pushed onto the stack. Whenever a closing bracket appears, I check whether it matches the most recently inserted opening bracket. The string is valid only if all brackets match and the stack is empty at the end.

### Complexity

- Time: O(n)
- Space: O(n)

### Notes

- Tested with correctly matched and incorrectly matched brackets.
- Checked for an empty stack before accessing its top element.
- Learned how the Last In, First Out (LIFO) principle works.
