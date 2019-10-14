# 题目:

给两个整数数组 A 和 B ，返回两个数组中公共的、长度最长的子数组的长度。

示例 1:

输入:
A: [1,2,3,2,1]
B: [3,2,1,4,7]
输出: 3
解释:
长度最长的公共子数组是 [3, 2, 1]。
说明:

1 <= len(A), len(B) <= 1000
0 <= A[i], B[i] < 100

链接：[https://leetcode-cn.com/problems/maximum-length-of-repeated-subarray](https://leetcode-cn.com/problems/maximum-length-of-repeated-subarray)

# 题解:

动态规划，使用状态转移方程式f[i][j]=f[i+1][j+1]+1,并记录最大值

设 dp[i][j] 为 A[i:] 和 B[j:] 的最长公共前缀，那么答案就为所有 dp[i][j] 中的最大值 max(dp[i][j])。如果 A[i] == B[j]，那么状态转移方程为 dp[i][j] = dp[i + 1][j + 1] + 1，否则状态转移方程为 dp[i][j] = 0。

# 代码:

    def findLength(self, A: List[int], B: List[int]) -> int:
            memo = []
            for _ in range(len(A)+1):
                memo.append([0] * (len(B) + 1))
    
            for i in range(len(A)-1,-1,-1):
                for j in range(len(B)-1,-1,-1):
                    if A[i] == B[j]:
                        memo[i][j] = memo[i+1][j+1]+1
            maxN = 0
            for i in memo:
                maxN = max(maxN,max(i))
            return maxN

//第一次比较直接取出最大值
```
    	    memo = []
            for _ in range(len(A)+1):
                memo.append([0] * (len(B) + 1))
            maxN = 0
            for i in range(len(A)-1,-1,-1):
                for j in range(len(B)-1,-1,-1):
                    if A[i] == B[j]:
                        memo[i][j] = memo[i+1][j+1]+1
                        maxN = max(maxN, memo[i][j])
            return maxN
```
另外一种解法穷举法
```
    def findLength(self, A: [int], B: [int]) -> int:
        if len(A) ==1 and len(B)==1:
            return A==B
        elif len(A)==1:
            if B.__contains__(A[0]):
                return 1
            else:
                return 0
        elif len(B) == 1:
            if A.__contains__(B[0]):
                return 1
            else:
                return 0
        elif len(A)==0 or len(B) == 0:
            return 0
        count = 0
        #a b 长度
        for i in range(len(A)):
            for j in range(len(B)):
                if A[i] == B[j]:
                    index = 1
                    while index+i < len(A) and j+index <len(B):
                        if A[i+index] == B[j+index]:
                            count = max(count, index)
                        else:
                            count = max(count, index)
                            break
                        index += 1
            if count == len(A) or count == len(B):
                break
        return count
```