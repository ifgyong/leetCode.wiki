# 题目:

你是产品经理，目前正在带领一个团队开发新的产品。不幸的是，你的产品的最新版本没有通过质量检测。由于每个版本都是基于之前的版本开发的，所以错误的版本之后的所有版本都是错的。

假设你有 n 个版本 [1, 2, ..., n]，你想找出导致之后所有版本出错的第一个错误的版本。

你可以通过调用 bool isBadVersion(version) 接口来判断版本号 version 是否在单元测试中出错。实现一个函数来查找第一个错误的版本。你应该尽量减少对调用 API 的次数。

示例:

给定 n = 5，并且 version = 4 是第一个错误的版本。

    调用 isBadVersion(3) -> false
    调用 isBadVersion(5) -> true
    调用 isBadVersion(4) -> true

所以，4 是第一个错误的版本。

# 题解:

利用错误版本之前都是正确的，错误版本之后都是错误的思路，最终是mid是第一个错误的，那么mid-1就是最后一个正确的。

利用二分法，关键代码

mid = (left + right) // 2
if right - left <= 1:
if isBadVersion2(left):return left
elif isBadVersion2(right):return right

left和right是无线靠近正确的值，当right-left小余2，则真确的值就找到了。

# 代码:

    def firstBadVersion(self, n):
            def isBadVersion2(version: int):
                return isBadVersion(version)
            left = 1
            right = n
            if n==0:return 0
            elif n == 1:return 1 if isBadVersion2(n)==True else 0
            elif n == 2:
                if isBadVersion2(1):
                    return 1
                elif isBadVersion2(2):
                    return 2
            while True:
                mid = (left + right) // 2
                if right - left <= 1:
                    if isBadVersion2(left):return left
                    elif isBadVersion2(right):return right
                if isBadVersion2(mid)==True:
                    right = mid
                else:
                    left=mid