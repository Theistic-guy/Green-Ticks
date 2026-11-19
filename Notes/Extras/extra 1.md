# Minimum Window Substring

Tags: #Sliding-Window #Two-Pointers #HashMap #Strings #LeetCode76

## Problem

Find the shortest substring of `s` containing every character in `t`, including duplicates. Return `""` if no such window exists.

## Key Idea

Use a variable-size sliding window with two pointers. Expand `right` until the window is valid, then shrink `left` while it remains valid to find the minimum length.

## Python Solution

```
from collections import Counterclass Solution:    def minWindow(self, s: str, t: str) -> str:        need = Counter(t)        window = Counter()        required = len(need)  # Distinct required characters        formed = 0            # Requirements currently satisfied        left = 0        best_start = 0        best_len = float("inf")        for right, ch in enumerate(s):            window[ch] += 1            # A character requirement becomes satisfied            if ch in need and window[ch] == need[ch]:                formed += 1            # Shrink while the window is valid            while formed == required:                length = right - left + 1                if length < best_len:                    best_len = length                    best_start = left                left_ch = s[left]                window[left_ch] -= 1                # A requirement becomes unsatisfied                if (left_ch in need                        and window[left_ch] < need[left_ch]):
```

## Intuition & Invariant

- `need`: Required frequency of each character in `t`.
    
- `window`: Frequency of characters in the current window.
    
- `required = len(need)`: Number of distinct character requirements.
    
- `formed`: Number of distinct requirements currently satisfied.
    

The window is valid exactly when:

\[ \text{formed}=\text{required} \]

Increment `formed` when a required character's frequency reaches its target.

Decrement `formed` when removing a character causes its frequency to fall below its target.

## Algorithm

1. Expand `right` and update `window`.
    
2. Update `formed` when a requirement becomes satisfied.
    
3. While the window is valid, record the best answer.
    
4. Remove `s[left]` and update `formed` if a requirement becomes unsatisfied.
    
5. Advance `left` and continue.
    

## Complexity

- Time: \(O(|s|+|t|)\) — each pointer moves forward at most \(|s|\) times.
    
- Auxiliary space: \(O(|s|+|t|)\) for the general dictionary-based implementation.
    

## Common Mistakes

- Using global string frequencies instead of current-window frequencies.
    
- Counting total matching characters instead of satisfied distinct requirements.
    
- Using `>=` carelessly when updating `formed`, causing duplicate counting.
    
- Recording the answer after shrinking, when the window may already be invalid.
    
- Stopping as soon as `right` reaches the end; continue shrinking valid windows.
    
- Repeatedly checking every character requirement, resulting in \(O(|s|\cdot|t|)\) time.
    

## Interview Recall

Remember: Expand → Satisfy → Record → Shrink → Invalidate.

The transferable insight is to maintain window validity incrementally rather than recomputing it from scratch.