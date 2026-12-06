# Problem: Binary Search (Easy)

**Link:** https://leetcode.com/problems/binary-search/

### Approach

I used iterative binary search on a sorted array. I calculate the middle index and compare the middle element with the target. Depending on the comparison, I eliminate half of the search space until the target is found or the search range becomes empty.

### Complexity

- Time: O(log n)
- Space: O(1)

### Notes

- Tested with a target present and absent from the array.
- The input array must be sorted.
- Learned how binary search reduces the search space by half.
