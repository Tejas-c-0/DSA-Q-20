# 🚀 Day 20 – Longest Substring Without Repeating Characters

## 📌 Problem

Given a string `s`, find the length of the longest substring without repeating characters.

### Example

```python
Input: s = "abcabcbb"
Output: 3
```

Explanation:

```python
"abc" is the longest substring without repeating characters.
```

---

# 💡 Approach – Sliding Window Technique

We use:

* a sliding window
* a set to track unique characters

### Steps:

* Expand the window using the `right` pointer
* If a duplicate character appears:

  * remove characters from the left side
  * shrink the window until duplicates are removed
* Track the maximum window length

This ensures every character is processed efficiently.

---

# ⚙️ Python Solution

```python
class Solution:
    def lengthOfLongestSubstring(self, s):
        char_set = set()
        left = 0
        max_length = 0

        for right in range(len(s)):
            while s[right] in char_set:
                char_set.remove(s[left])
                left += 1

            char_set.add(s[right])
            max_length = max(max_length, right - left + 1)

        return max_length
```

---

# 🧠 Dry Run

Input:

```python
"abcabcbb"
```

| Left | Right | Window | Max Length |
| ---- | ----- | ------ | ---------- |
| 0    | 0     | a      | 1          |
| 0    | 1     | ab     | 2          |
| 0    | 2     | abc    | 3          |
| 1    | 3     | bca    | 3          |
| 2    | 4     | cab    | 3          |
| 3    | 5     | abc    | 3          |

Final Answer:

```python
3
```

---

# ⏱️ Complexity Analysis

| Complexity       | Value |
| ---------------- | ----- |
| Time Complexity  | O(n)  |
| Space Complexity | O(n)  |

---

# 🧠 Key Learning

This problem teaches:

* Sliding window technique
* Efficient substring handling
* Dynamic window expansion and shrinking

Sliding window is one of the most important patterns for string and array problems.

---

# ⚠️ Important Insight

Instead of restarting from every index (brute force), the sliding window reuses previous work efficiently.

That reduces the complexity from `O(n²)` to `O(n)`.

---

# 🔗 LeetCode

Longest Substring Without Repeating Characters – LeetCode #3

---

# 📈 Progress Log

✅ Day 20 of DSA Journey
