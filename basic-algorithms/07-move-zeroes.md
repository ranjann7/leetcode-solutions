# Problem: Move Zeroes (Easy)

**Link:** https://leetcode.com/problems/move-zeroes/

### Approach

I used the two-pointer technique. One pointer tracks the position where the next non-zero element should be placed. I traverse the array and swap each non-zero element into its correct position, maintaining the relative order of non-zero elements.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

- Tested with an array containing multiple zeroes and an array containing only zeroes.
- The original relative order of non-zero elements is maintained.
- Learned how to modify arrays in-place.
