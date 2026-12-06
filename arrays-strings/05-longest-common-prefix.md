# Problem: Longest Common Prefix (Easy)

**Link:** https://leetcode.com/problems/longest-common-prefix/

### Approach

I used horizontal scanning. The first string is initially considered the prefix. I compare it with each remaining string and remove characters from the end until a common prefix is found.

### Complexity

- Time: O(n × m), where n is the number of strings and m is the maximum string length.
- Space: O(m) for the prefix variable.

### Notes

- Tested with strings having a common prefix and strings having no common prefix.
- Learned how string comparison and prefix matching work.
