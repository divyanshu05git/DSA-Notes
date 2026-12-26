# Dutch National Flag Algorithm

## Problem
**Sort an Array Containing 0s, 1s and 2s**

- LeetCode: [75. Sort Colors](https://leetcode.com/problems/sort-colors/)
- Approach: Three Pointers
- Time Complexity: `O(n)`
- Space Complexity: `O(1)`


We divide the array into four regions:

- `[0 ... l-1]` → All `0s`
- `[l ... i-1]` → All `1s`
- `[i ... r]` → Unsorted region
- `[r+1 ... n-1]` → All `2s`


** nums[i] == 1**
- Element is already in the correct region.
- Increment `i`.

** nums[i] == 2**
- Swap `nums[i]` with `nums[r]`.
- Decrement `r`.
- Do NOT increment `i`, because the element swapped from the right is not processed yet.


```java
class Solution {
    public void sortZeroOneTwo(int[] nums) {
        int l = 0;
        int r = nums.length - 1;
        int i = 0;

        while (i <= r) {
            if (nums[i] == 0) {
                swap(nums, i, l);
                l++;
                i++;
            }
            else if (nums[i] == 2) {
                swap(nums, i, r);
                r--;
            }
            else {
                i++;
            }
        }
    }

    public void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

## Important Mistake to Avoid

A common mistake is incrementing `i` after swapping a `2`.

Incorrect:
```java
else if (nums[i] == 2) {
    swap(nums, i, r);
    r--;
    i++; // Wrong!
}
```

Why?

The element coming from the right side has not been examined yet. Incrementing `i` skips that element.

Correct:
```java
else if (nums[i] == 2) {
    swap(nums, i, r);
    r--;
}
```

## Complexity Analysis

- **Time Complexity:** `O(n)` — Each element is processed at most once.
- **Space Complexity:** `O(1)` — Sorting is performed in-place using three pointers.

