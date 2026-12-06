# Problem: Best Time to Buy and Sell Stock (Easy)

**Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

### Approach

I used a single-pass approach. I maintain the minimum stock price encountered so far and calculate the potential profit at each day. The maximum profit is updated whenever a better opportunity is found.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

- Tested with increasing and decreasing stock prices.
- Learned how to find maximum profit using a single traversal.
