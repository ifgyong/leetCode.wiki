# 题目:

给定一位研究者论文被引用次数的数组（被引用次数是非负整数），数组已经按照**升序排列**。编写一个方法，计算出研究者的 *h* 指数。

[h 指数的定义](https://baike.baidu.com/item/h-index/3991452?fr=aladdin): “h 代表“高引用次数”（high citations），一名科研人员的 h 指数是指他（她）的 （N 篇论文中）**至多**有 h 篇论文分别被引用了**至少** h 次。（其余的 *N - h* 篇论文每篇被引用次数**不多于** *h* 次。）"

**示例:**

    输入:citations = [0,1,3,5,6]输出:解释:5, 1, 3, 5, 63至少3不多于3h3

**说明:**

如果 *h* 有多有种可能的值 ，*h* 指数是其中最大的那个。

**进阶：**

- 这是 [H指数](https://leetcode-cn.com/problems/h-index/description/) 的延伸题目，本题中的 `citations` 数组是保证有序的。
- 你可以优化你的算法到对数时间复杂度吗？

# 题解:

二分法

    citations = [0,1,3,5,6]
    长度是4，大于等于3是3
    citations = [0,1,3,4，5,6，7，8]
    长度是4，大于等于4是4
    citations = [0,1]
    citations = [0,11]
    citations = [0,111]
    
    上边三个是1，
    数组长度减去当前的索引index，代表index的数值至少出现过的次数n，当n> 大于citations[index]则h=n，
    现在n求出来了，利用数组的升序，可以使用二分法求解
    
    
    
    

# 代码:

    def hIndex(self, citations: [int]) -> int:
            left = 0
            right = len(citations)-1
            count = len(citations)
            if right <0:return 0
            elif right == 0:
                return 1 if citations[0] > 0 else 0
            ret = 0
            while True:
                if right - left < 2:
                    if left == right:
                        if (count - left )  <= citations[left]:
                            ret = (count - left) if (count - left) > ret else ret
    
                    elif right - left == 1:
                        if (count - left )  <= citations[left]:
                            ret = (count - left)  if (count - left) > ret else ret
                        if (count - right )  <= citations[right]:
                            ret = count - right if count - right > ret else ret
                    break
                else:
                    middle = (left+right)//2
                    dis = count - middle
                    if dis   >= citations [middle] :
                        ret = citations [middle]
                        left = middle
                    else:
                        right = middle
            return ret