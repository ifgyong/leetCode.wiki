# 题目:

给定四个包含整数的数组列表 A , B , C , D ,计算有多少个元组 (i, j, k, l) ，使得 A[i] + B[j] + C[k] + D[l] = 0。

为了使问题简单化，所有的 A, B, C, D 具有相同的长度 N，且 0 ≤ N ≤ 500 。所有整数的范围在 -228 到 228 - 1 之间，最终结果不会超过 231 - 1 。

例如:

输入:
A = [ 1, 2]
B = [-2,-1]
C = [-1, 2]
D = [ 0, 2]

输出:
2

解释:
两个元组如下:

1. (0, 0, 0, 1) -> A[0] + B[0] + C[0] + D[1] = 1 + (-2) + (-1) + 2 = 0
2. (1, 1, 0, 0) -> A[1] + B[1] + C[0] + D[0] = 2 + (-1) + (-1) + 0 = 0

链接：[https://leetcode-cn.com/problems/4sum-ii](https://leetcode-cn.com/problems/4sum-ii)

# 题解:

四个数组，暴力遍历是0(N^4)，机器受不了

那么a+b+c+d = 0,则a+b=-c-d

前两个数组的所有的和存储到字典中，出现的次数是value，然后遍历C和D是否存在-c-d为key的value，存在即表示相加为0

# 代码:

    def fourSumCount(self, A: List[int], B: List[int], C: List[int], D: List[int]) -> int:
            dir = {}
            count = 0
            for a in  A:
                for b in  B:
                    if dir.get(a+b):
                        dir[a+b] = dir.get(a+b) + 1
                    else:
                        dir[a + b] = 1
            for c in  C:
                for d in  D:
                    if dir.get(-(d+c)):
                        count += dir.get(-(c+d))
            return count