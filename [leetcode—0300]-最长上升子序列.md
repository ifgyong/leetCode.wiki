# 题目:

给定一个无序的整数数组，找到其中最长上升子序列的长度。

**示例:**

    输入:[10,9,2,5,3,7,101,18]
    输出:4
    解释:[2,3,7,101]，

**说明:**

- 可能会有多种最长上升子序列的组合，你只需要输出对应的长度即可。
- 你算法的时间复杂度应该为 O(*n2*) 。

**进阶:** 你能将算法的时间复杂度降低到 O(*n* log *n*) 吗?

# 题解:

开辟另外的 空间存储n左边的，长度的length的最小值，当大于最小值(或不小于)最小值，则表示n是在长度为length的右边，则会生成一个新的长度为length+1的子串，把length+1，存储起来。直到遍历完成

# 代码:

    def lengthOfLIS(self, nums: [int]) -> int:
            def lengthOfLISGroup(nums:[int],group:dict) -> int:
                keys = [1]
                for i in  range(1,len(nums)):
                    less = False
                    for j in  range(len(keys)):
                        minInt = group.get(keys[j])
                        if nums[i] <= minInt:
                            less = True
                            group[keys[j]] = nums[i]
                            break
    
                    if less == False:
                        key = keys[-1]+1
                        group[key] = nums[i]
                        keys.append(key)
                return keys[-1]
            if len(nums) == 0:return 0
            elif len(nums) == 1:return 1
            elif len(nums) == 2:
                if nums[1] > nums[0]:
                    return 2
                else:
                    return 1
            else:
                ret = dict()
                ret[1] = nums[0]
                return lengthOfLISGroup(nums,ret)

# 解法动态+二分查找

复杂度0(Nlog N)

N:遍历元素

logN寻求元素e在升序子串的合适位子

    def lengthOfLIS(self, nums: List[int]) -> int:
            def lengthOfLISGroup(nums:[int],group:[int]) -> int:
                for i in  range(1,len(nums)):
                    lessTop = False
                    left ,right =0,len(group)-1
                    count = right +1
                    target = nums[i]
                    while left <= right:
                        mid =(right - left)//2+left
                        if mid < count-1:
                            if target > group[mid] :
                                if target < group[mid+1]:
                                    group[mid+1] = target#保存当前第min位的最小值
                                    break
                                else:
                                    left = mid+1
                            elif target < group[mid]:
                                right = mid - 1
                            elif target == group[mid]:
                                break
                        elif mid == count-1 :
                            if target < group[mid]:
                                group[mid] = target
                            elif target > group[mid]:
                                lessTop = True
                            break
                    if lessTop == True:
                        group.append(nums[i])
                return len(group)
            if len(nums) == 0:return 0
            elif len(nums) == 1:return 1
            elif len(nums) == 2:
                if nums[1] > nums[0]:
                    return 2
                else:
                    return 1
            else:
                ret = list()
                ret += [nums[0]]
                return lengthOfLISGroup(nums,ret)