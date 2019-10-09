# 题目:

编写一个高效的算法来判断 *m* x *n* 矩阵中，是否存在一个目标值。该矩阵具有如下特性：

- 每行中的整数从左到右按升序排列。
- 每行的第一个整数大于前一行的最后一个整数。

**示例 1:**

    输入:输出:

**示例 2:**

    输入:输出:

# 题解:

二位数组其实是二维的首元素可以组成一个一维数组，使用二分法，找到合适的数组，然后使用二分法搜索即可。

# 代码:

    def searchMatrix(self, matrix: [[int]], target: int) -> bool:
            if len(matrix) == 0 or (len(matrix) == 1 and matrix[0].__len__() == 0):
                return False
            return self.searchMat(matrix,0,len(matrix)-1,target)
        def searchMat(self,arr:[[int]],left:int,right:int,tar:int) ->bool:
            mid = (left+right)//2
            if right - left == 0:
                return self.searchInarr(arr[left],tar, 0, len(arr[left])-1)
            elif right - left == 1:
                return self.searchInarr(arr[left], tar, 0, len(arr[left]) - 1) or self.searchInarr(arr[right],tar,0,len(arr[right])-1)
            else:
                if arr[mid][0] == tar:return True
                elif arr[mid][0] > tar:
                    return self.searchMat(arr=arr,left=left,right=mid,tar=tar)
                else:
                    return self.searchMat(arr=arr, left=mid, right=right, tar=tar)
    
        def searchInarr(self,arr:[int],target:int,left:int,right:int) ->bool:
            if len(arr) == 0:
                return False
            if arr[left] > target or arr[-1] < target:
                return False
            else:
                mid = (left+right)//2
                if right - left == 0:
                    return arr[left] == target
                elif right - left == 1:
                    return arr[left] == target or arr[right] == target
                else:
                    if arr[mid] > target:
                        return self.searchInarr(arr, target, left, mid)
                    elif arr[mid] == target:
                        return True
                    else:
                        return self.searchInarr(arr, target, mid, right)