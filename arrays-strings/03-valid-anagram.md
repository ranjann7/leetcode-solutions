# Problem: Valid Anagram (Easy)

**Link:** https://leetcode.com/problems/valid-anagram/

### Approach

I used a frequency counting approach with an integer array of size 26. Each character in the first string increments its frequency, while each character in the second string decrements the corresponding frequency. If all frequencies are zero, both strings are anagrams.

### Complexity

- Time: O(n)
- Space: O(1), since the frequency array always contains 26 elements.

### Notes

- Tested with anagrams and non-anagrams.
- Checked string lengths before processing.
- Learned how character frequency counting can efficiently solve string problems.
