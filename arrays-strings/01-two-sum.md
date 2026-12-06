# Problem: Two Sum (Easy)

**Link:** https://leetcode.com/problems/two-sum/

### Approach

I used the brute force approach with two nested loops. The outer loop selects an element, and the inner loop searches for another element that adds up to the target. When the required sum is found, the indices are returned.

### Complexity

- Time: O(n²)
- Space: O(1) auxiliary space.

### Notes

- Used two test cases to verify the solution locally.
- The solution handles duplicate values correctly because it checks different indices.
- Learned how nested loops can be used to solve array problems.
