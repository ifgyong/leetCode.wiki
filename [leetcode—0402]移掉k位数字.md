# 题目:

给定一个以字符串表示的非负整数 num，移除这个数中的 k 位数字，使得剩下的数字最小。

注意:

num 的长度小于 10002 且 ≥ k。
num 不会包含任何前导零。
示例 1 :

输入: num = "1432219", k = 3
输出: "1219"
解释: 移除掉三个数字 4, 3, 和 2 形成一个新的最小的数字 1219。
示例 2 :

输入: num = "10200", k = 1
输出: "200"
解释: 移掉首位的 1 剩下的数字为 200. 注意输出不能有任何前导零。
示例 3 :

输入: num = "10", k = 2
输出: "0"
解释: 从原数字移除所有的数字，剩余为空就是0。

# 题解:

遍历从左寻找第一个比下一个大的数字并且删掉

# 代码:

    def removeKdigits(self, num: str, k: int) -> str:
            if k == 0:
                return num if len(num) else '0'
            else:
                if len(num) > 1:
                    newStr = ''
                    index = 1
                    maxStr = ''
                    while index < len(num):
                        l = int(num[index-1:index])
                        r = int(num[index:index + 1])
                        if l <= r:
                            index += 1
                        else:
                            maxStr = l
                            index -=1
                            break
                    if maxStr:
                        if index:
                            newStr: str = str(num[:index]) + str(num[index + 1:])
                        else:
                            newStr: str = str(num[1:])
                        while newStr[:1] == '0' and k > 0:
                            newStr = newStr[1:]
                        return self.removeKdigits(newStr,k-1)
                    else:
                        return self.removeKdigits(num[:len(num)-1], k - 1)
                elif len(num) == 1:
                    if k == 1 :
                        return '0'
                else:
                    return  '0'