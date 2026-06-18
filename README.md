# 18. 4Sum

## Problem Statement

Given an array `nums` of `n` integers and an integer `target`, return all unique quadruplets:

```text
[nums[a], nums[b], nums[c], nums[d]]
```

such that:

```text
a, b, c, and d are distinct indices
nums[a] + nums[b] + nums[c] + nums[d] == target
```

The solution set must not contain duplicate quadruplets.

---

## Example 1

Input:

```text
nums = [1,0,-1,0,-2,2]
target = 0
```

Output:

```text
[[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
```

---

## Example 2

Input:

```text
nums = [2,2,2,2,2]
target = 8
```

Output:

```text
[[2,2,2,2]]
```

---

## Approach

1. Sort the array.
2. Fix the first element using index `i`.
3. Fix the second element using index `j`.
4. Use Two Pointers:
   - `left = j + 1`
   - `right = n - 1`
5. Calculate:

```text
sum = nums[i] + nums[j] + nums[left] + nums[right]
```

6. If:
   - `sum == target` → store quadruplet.
   - `sum < target` → move `left`.
   - `sum > target` → move `right`.
7. Skip duplicates at every level.

---

## Algorithm

1. Sort the array.
2. Iterate `i` from `0` to `n-4`.
3. Skip duplicate values of `i`.
4. Iterate `j` from `i+1` to `n-3`.
5. Skip duplicate values of `j`.
6. Use two pointers to find remaining two numbers.
7. Store valid quadruplets.
8. Return the result list.

---

## Java Solution

```java
class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> res = new ArrayList<>();
        Arrays.sort(nums);

        int n = nums.length;

        for (int i = 0; i < n - 3; i++) {

            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            for (int j = i + 1; j < n - 2; j++) {

                if (j > i + 1 && nums[j] == nums[j - 1]) {
                    continue;
                }

                int left = j + 1;
                int right = n - 1;

                while (left < right) {

                    long sum = (long) nums[i] + nums[j]
                             + nums[left] + nums[right];

                    if (sum == target) {

                        res.add(Arrays.asList(
                            nums[i],
                            nums[j],
                            nums[left],
                            nums[right]
                        ));

                        while (left < right &&
                               nums[left] == nums[left + 1]) {
                            left++;
                        }

                        while (left < right &&
                               nums[right] == nums[right - 1]) {
                            right--;
                        }

                        left++;
                        right--;
                    }
                    else if (sum < target) {
                        left++;
                    }
                    else {
                        right--;
                    }
                }
            }
        }

        return res;
    }
}
```

---

## Dry Run

Input:

```text
nums = [1,0,-1,0,-2,2]
target = 0
```

After Sorting:

```text
[-2,-1,0,0,1,2]
```

### First Quadruplet

```text
-2 + (-1) + 1 + 2 = 0
```

Store:

```text
[-2,-1,1,2]
```

### Second Quadruplet

```text
-2 + 0 + 0 + 2 = 0
```

Store:

```text
[-2,0,0,2]
```

### Third Quadruplet

```text
-1 + 0 + 0 + 1 = 0
```

Store:

```text
[-1,0,0,1]
```

Final Answer:

```text
[[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
```

---

## Complexity Analysis

```text
Time Complexity: O(n³)

Space Complexity: O(1)
(excluding output list)
```

---

## Key Insight

Sorting enables the use of the Two Pointer technique. By fixing two elements and searching for the remaining two using pointers, we reduce the brute-force complexity from O(n⁴) to O(n³).
