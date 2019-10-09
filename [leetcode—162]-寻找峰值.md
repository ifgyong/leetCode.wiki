# 题目:

峰值元素是指其值大于左右相邻值的元素。

给定一个输入数组 nums，其中 nums[i] ≠ nums[i+1]，找到峰值元素并返回其索引。

数组可能包含多个峰值，在这种情况下，返回任何一个峰值所在位置即可。

你可以假设 nums[-1] = nums[n] = -∞。

示例 1:

输入: nums = [1,2,3,1]
输出: 2
解释: 3 是峰值元素，你的函数应该返回其索引 2。
示例 2:

输入: nums = [1,2,1,3,5,6,4]
输出: 1 或 5
解释: 你的函数可以返回索引 1，其峰值元素为 2； 或者返回索引 5， 其峰值元素为 6。
说明:

你的解法应该是 O(logN) 时间复杂度的。

# 题解:

思路是利用二分法，寻找峰值，峰值是可能是多个，所以利用nums[i] 和num[i+1]来判断是否在上坡或者下坡的路上,寻找山峰，上坡一定会出现山峰，下拨一定有山谷的思路。

# 代码:

    class Solution:
        def findPeakElement(self, nums: List[int]) -> int:
            count = len(nums)
            if count <= 1:return 0
            elif count == 2:return 0 if nums[0] > nums[1] else 1
            else:
                return self.findPeakElementInArray(0,count-1,nums)
    
        def findPeakElementInArray(self,left:int,right:int, nums: [int]) -> int:
            middle = int((left + right) /2)
            if right == left:
                return left
            elif right - left == 1:
                return left if nums[left]>nums[right] else right
            elif right - left == 2:#山峰找到
                if nums[left] < nums[left+1] and nums[left+1] > nums[right]:
                    return left+1
                elif nums[left]<nums[left+1] and nums[left+1] < nums[right]:
                    return right
                elif nums[left]>nums[left+1] and nums[left+1] > nums[right]:
                    return left
                else:
                    return left
            else:
                if nums[middle] < nums[middle+1]:
                        return self.findPeakElementInArray(middle, right, nums)
                else:
                        return self.findPeakElementInArray(left,middle,nums)

## 遍历法

时间复杂度0(n)，空间复杂度0(1)

    def findPeakElement(self, nums: [int]) -> int:
            count = len(nums)
            if count <= 1:return 0
            elif count == 2:return 0 if nums[0] > nums[1] else 1
            else:
                if nums[count-1] > nums[count-2]:return count-1
                elif nums[0]>nums[1]:return 0
                else:
                    max = count-1
                    for i in range(1, max):
                        if nums[i-1] < nums[i] and nums[i] > nums[i+1]:
                            return i