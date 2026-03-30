# Rules

> **Not allowed:** use of AI tools (e.g. ChatGPT, Copilot) or external searches (e.g. Google).

> **Implement your solution at:** [https://dotnetfiddle.net](https://dotnetfiddle.net)

---

# Two Sum

Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.

You may assume that each input would have **exactly one solution**, and you may not use the same element twice.

You can return the answer in any order.

---

## Examples

**Example 1:**
```
Input:  nums = [2,7,11,15], target = 9
Output: [0,1]
```
> Because `nums[0] + nums[1] == 9`, we return `[0, 1]`

**Example 2:**
```
Input:  nums = [3,2,4], target = 6
Output: [1,2]
```

**Example 3:**
```
Input:  nums = [3,3], target = 6
Output: [0,1]
```

---

## Constraints

- 2 <= nums.length <= 10<sup>4</sup>
- -10<sup>9</sup> <= nums[i] < 10<sup>9</sup>
- -10<sup>9</sup> <= target <= 10<sup>9</sup>
- Only one valid answer exists.

---

## Follow-up

> Can you come up with an algorithm that is less than O(n<sup>2</sup>) time complexity?

---

## Starter Code

```csharp
using System;
using System.Collections.Generic;

public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        // Implement the solution here
    }

    static bool IsCorrect(int[] result, int[] expected) {
        return result.Length == 2 && new HashSet<int>(result).SetEquals(expected);
    }

    static void Print(string label, int[] nums, int target, int[] result, int[] expected) {
        bool pass = IsCorrect(result, expected);
        string status = pass ? "PASS" : "FAIL";

        Console.WriteLine($"{label} [{status}]");
        Console.WriteLine();
        Console.WriteLine($"Input:    nums = [{string.Join(", ", nums)}], target = {target}");
        Console.WriteLine($"Index:    [{result[0]}] = {nums[result[0]]}, [{result[1]}] = {nums[result[1]]}");
        Console.WriteLine($"Expected: [{expected[0]}, {expected[1]}]");
        Console.WriteLine($"Output:   [{result[0]}, {result[1]}]");
        Console.WriteLine();
    }

    static void Main() {
        var solution = new Solution();

        int[] nums1 = new int[] { 2, 7, 11, 15 };
        int target1 = 9;
        int[] expected1 = new int[] { 0, 1 };
        int[] result1 = solution.TwoSum(nums1, target1);
        Print("Example 1:", nums1, target1, result1, expected1);

        int[] nums2 = new int[] { 3, 2, 4 };
        int target2 = 6;
        int[] expected2 = new int[] { 1, 2 };
        int[] result2 = solution.TwoSum(nums2, target2);
        Print("Example 2:", nums2, target2, result2, expected2);

        int[] nums3 = new int[] { 3, 3 };
        int target3 = 6;
        int[] expected3 = new int[] { 0, 1 };
        int[] result3 = solution.TwoSum(nums3, target3);
        Print("Example 3:", nums3, target3, result3, expected3);
    }
}
```
