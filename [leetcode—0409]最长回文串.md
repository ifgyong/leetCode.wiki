# 题目:

给定一个包含大写字母和小写字母的字符串，找到通过这些字母构造成的最长的回文串。

在构造过程中，请注意区分大小写。比如 "Aa" 不能当做一个回文字符串。

注意:
假设字符串的长度不会超过 1010。

示例 1:

输入:
"abccccdd"

输出:
7

解释:
我们可以构造的最长的回文串是"dccaccd", 它的长度是 7。

链接：[https://leetcode-cn.com/problems/longest-palindrome](https://leetcode-cn.com/problems/longest-palindrome)

# 题解:

构造最长回文串其实可以转换成每个字母的个数，当个数为单数的时候可以作为回文的中间字母，当其他的字母个数大于1时候，则偶数可以放到回文字符串两边，所以偶数+1或者偶数就是最长的回文数

# 代码:

    def longestPalindrome(self, s: str) -> int:
            maxLength = 0
            dic = {}
            for i in  s:
                if dic.get(i):
                    dic[i] = dic[i]+1
                else:
                    dic[i] = 1
            haveSingle = 0
            for i in  dic.keys():
                if dic.get(i) > 1:
                    count = dic.get(i)
                    dic[i] = dic.get(i)%2
                    maxLength += (count - dic.get(i))
                    if dic[i] == 1:
                        haveSingle = 1
                elif dic.get(i) == 1:
                    haveSingle = 1
            if haveSingle==1:
                maxLength += 1
            return maxLength