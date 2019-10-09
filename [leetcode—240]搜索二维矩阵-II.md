# 题目:

编写一个高效的算法来搜索 *m* x *n* 矩阵 matrix 中的一个目标值 target。该矩阵具有以下特性：

- 每行的元素从左到右升序排列。
- 每列的元素从上到下升序排列。

**示例:**

现有矩阵 matrix 如下：

    [
      [1,   4,  7, 11, 15],
      [2,   5,  8, 12, 19],
      [3,   6,  9, 16, 22],
      [10, 13, 14, 17, 24],
      [18, 21, 23, 26, 30]
    ]

给定 target = `5`，返回 `true`。

给定 target = `20`，返回 `false`。

# 题解1:

暴力遍历

# 代码:

    def searchMatrix(self, matrix:[[int]], target:int) -> bool:
            if len(matrix) == 0:return False
            else:
                if len(matrix[0])==0:
                    return False
            left = 0
            right = len(matrix)
            for i in range(right):
                for j in range(len(matrix[0])):
                    if matrix[i][j] == target:
                        return True
            return False

# 题解2 二分法

每次按照行二分

    def searchMatrix(self, matrix:[[int]], target:int) -> bool:
            if len(matrix) == 0:return False
            else:
                if len(matrix[0])==0:
                    return False
    
            rowCount = len(matrix)
            colCount = len(matrix[0])-1
            if matrix[0][0] > target or matrix[-1][-1]<target:
                return False
            if rowCount == 1:
                left = 0
                right = colCount
                while True:
                    mid = (left + right)//2
                    if mid == left:
                        return matrix[0][mid] == target or matrix[0][right] == target
                    else:
                        if matrix[0][mid]==target:
                            return True
                        elif matrix[0][mid] < target:
                            left = mid
                        elif matrix[0][mid] > target:
                            right = mid
            else:
                for i in  range(len(matrix)):
                    if self.searchMatrix([matrix[i]],target):
                        return True
                return False

# 题解3

优化按照行二分法

    def searchMatrix(self, matrix:[[int]], target:int) -> bool:
            if len(matrix) == 0:return False
            else:
                if len(matrix[0])==0:
                    return False
    
            rowCount = len(matrix)
            colCount = len(matrix[0])-1
            if matrix[0][0] > target or matrix[-1][-1]<target:
                return False
            if rowCount == 1:
                left = 0
                right = colCount
                while True:
                    mid = (left + right)//2
                    if mid == left:
                        return matrix[0][mid] == target or matrix[0][right] == target
                    else:
                        if matrix[0][mid]==target:
                            return True
                        elif matrix[0][mid] < target:
                            left = mid
                        elif matrix[0][mid] > target:
                            right = mid
            else:
                for i in  range(len(matrix)):
                    li:list = matrix[i]
                    if len(li)>0:
                        if li[0] <= target and li[-1] >= target:
                            if self.searchMatrix([matrix[i]], target):
                                return True
                return False

# 题解

先从左下角遍历，小余t，则向上走，大于t则向右走，知道找到或者走出边界。

    def searchMatrix(self, matrix:[[int]], target:int) -> bool:
            if len(matrix) == 0:return False
            else:
                if len(matrix[0])==0:
                    return False
    
            rowCount = len(matrix)-1
            colCount = 0
            while True:
                if rowCount < 0 or colCount <0 or rowCount >= len(matrix) :return False
                elif len(matrix[rowCount]) <= colCount:return False
    
                if matrix[rowCount][colCount] == target:
                    return True
                elif matrix[rowCount][colCount] < target:
                    colCount += 1
                elif matrix[rowCount][colCount] > target:
                    rowCount -=1