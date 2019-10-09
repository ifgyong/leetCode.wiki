# 题目:

给定一组区间，对于每一个区间 i，检查是否存在一个区间 j，它的起始点大于或等于区间 i 的终点，这可以称为 j 在 i 的“右侧”。

对于任何区间，你需要存储的满足条件的区间 j 的最小索引，这意味着区间 j 有最小的起始点可以使其成为“右侧”区间。如果区间 j 不存在，则将区间 i 存储为 -1。最后，你需要输出一个值为存储的区间值的数组。

注意:

你可以假设区间的终点总是大于它的起始点。
你可以假定这些区间都不具有相同的起始点。
示例 1:

输入: [ [1,2] ]
输出: [-1]

解释:集合中只有一个区间，所以输出-1。
示例 2:

输入: [ [3,4], [2,3], [1,2] ]
输出: [-1, 0, 1]

解释:对于[3,4]，没有满足条件的“右侧”区间。
对于[2,3]，区间[3,4]具有最小的“右”起点;
对于[1,2]，区间[2,3]具有最小的“右”起点。
示例 3:

输入: [ [1,4], [2,3], [3,4] ]
输出: [-1, 2, -1]

解释:对于区间[1,4]和[3,4]，没有满足条件的“右侧”区间。
对于[2,3]，区间[3,4]有最小的“右”起点。

# 题解:

归并排序，二分查找

# 代码:

    class Solution:
        def findRightInterval(self, intervals: List[List[int]]) -> List[int]:
            def find(array:[[int]],target) -> int:
                if len(array) == 0:return -1
                else:
                    left ,right = 0,len(array)-1
                    while left <= right:
                        mid = left + (right - left) // 2
                        if array[mid][0]==target:
                            return array[mid][2]
                        elif array[mid][0]<target:
                            left = mid + 1
                        elif array[mid][0] > target:
                            right = mid - 1
                        if mid >0:
                            if (array[mid][0] >= target and array[mid - 1][0] < target):
                                return array[mid][2]
                        else:
                            if array[mid][0] > target:
                                return array[mid][2]
                    return -1
            def merge(left: [int], right: [int]) -> [int]:
                i, j = 0, 0
                res = []
                while i < len(left) and j < len(right):
                    if left[i] < right[j]:
                        res.append(left[i])
                        i += 1
                    else:
                        res.append(right[j])
                        j += 1
                res += left[i:]
                res += right[j:]
                return res
            def merge_sort(li: [int]) -> [int]:
                if len(li) <= 1: return li
                mi = len(li) // 2
                l = merge_sort(li[:mi])
                r = merge_sort(li[mi:])
                return merge(l, r)
    
    
            if len(intervals) < 2:return [-1]
            else:
                newList =[]
                newList += intervals
                for i in  range(len(intervals)):
                    newList[i] += [i]#新增item的索引
                length = len(newList)
                newList = merge_sort(intervals)
    
                ret = [-1]*length
                for i in  range(length):
                    retIndex = find(newList,intervals[i][1])
                    if retIndex != -1:
                        ret[i] = retIndex
                return ret