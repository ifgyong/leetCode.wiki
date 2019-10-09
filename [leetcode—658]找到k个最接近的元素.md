# 题目:

给定一个排序好的数组，两个整数 k 和 x，从数组中找到最靠近 x（两数之差最小）的 k 个数。返回的结果必须要是按升序排好的。如果有两个数与 x 的差值一样，优先选择数值较小的那个数。

示例 1:

输入: [1,2,3,4,5], k=4, x=3
输出: [1,2,3,4]

示例 2:

输入: [1,2,3,4,5], k=4, x=-1
输出: [1,2,3,4]

说明:

k 的值为正数，且总是小于给定排序数组的长度。
数组不为空，且长度不超过 
数组里的每个元素与 x 的绝对值不超过 10^4

# 题解:

首先找到mid距离x最近的数字的索引，然后使用双指针来添加距离mid最近的数字

# 代码:

    def findClosestElements(self, arr: List[int], k: int, x: int) -> List[int]:
            left ,right= 0,len(arr)
            up = False
            if len(arr) == 0:return -1
            if len(arr) <= k:return arr
            else:
                if arr[0] == arr[-1]:return arr[:k]
                elif arr[0] < arr[-1]:
                    up = True
                else:
                    up = False
            if up:
                if arr[0] >= x:return arr[:k]
                elif arr[-1] <= x:return arr[len(arr)-k:]
            else:
                if arr[0] <= x:return arr[:k]
                elif arr[-1] >= x:return arr[len(arr)-k:]
            mid = 0
            while left <= right:
                mid = left + (right - left)//2
                if arr[mid] == x:
                    break
                elif arr[mid] < x:
                    left = mid + 1 if up else mid - 1
                elif arr[mid] > x:
                    right = mid - 1 if up else mid + 1
            if arr[mid] != x:
                if abs(x - arr[left-1]) <= abs(x - arr[mid]):
                    mid = left -1
            ret = [arr[mid]]
            left = mid - 1
            right = mid +1
            while True:
                if len(ret) == k:
                    return ret
                if left >=0 and right <= len(arr)-1:
                    if abs(x - arr[left]) <= abs(x - arr[right]) :
                        ret.insert(0,arr[left])
                        left -= 1
                    else:
                        ret += [arr[right]]
                        right += 1
                elif left < 0:
                    ret = ret + arr[right:right+k-len(ret)]
                    return ret
                elif right > len(arr)-1:
                    arr2 = arr[:left+1]
                    arr2 = arr2[len(arr2)-k + len(ret): ]
                    ret =  arr2 + ret
                    return ret

# 解法2

排除法，将数组首和尾不符合的元素删除，那么剩下的就是需要的元素

    def findClosestElements(self, arr: List[int], k: int, x: int) -> List[int]:
            if len(arr) <= k:return arr
            else:
                while len(arr) > k:
                    left = abs(arr[0] - x)
                    right = abs(arr[-1] - x)
    
                    if left <= right:
                        del arr[-1]
                    elif left > right:
                        del arr[0]
                return arr