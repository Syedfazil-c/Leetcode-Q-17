Maximum Subarray

Problem

Given an integer array nums, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

Approach

- Initialize current_sum and max_sum with the first element of the array.
- Traverse the array starting from the second element.
- At each element:
  - Decide whether to start a new subarray from the current element.
  - Or continue the previous subarray by adding the current element.
- Update current_sum with the larger value.
- Update max_sum if current_sum is greater.
- Return max_sum after traversing the array.

Complexity

Time Complexity: O(n)

Space Complexity: O(1)

Key Insight

At every element, compare:

- Current element (start a new subarray)
- Current subarray sum + current element (continue the existing subarray)

Choose the larger value.

Keep track of the maximum sum found during the traversal.

Example

Input:

nums = [-2,1,-3,4,-1,2,1,-5,4]

Output:

6

Explanation:

Maximum Subarray = [4,-1,2,1]

Sum = 4 + (-1) + 2 + 1 = 6

Input:

nums = [1]

Output:

1

Explanation:

The only subarray is [1], so the maximum sum is 1.

Code

class Solution:

    def maxSubArray(self, nums):
    
        current_sum = nums[0]
        
        max_sum = nums[0]

        for i in range(1, len(nums)):
        
            current_sum = max(nums[i], current_sum + nums[i])
            
            max_sum = max(max_sum, current_sum)

        return max_sum
