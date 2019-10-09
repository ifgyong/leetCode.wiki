# 题目:

反转一个单链表。

示例:

输入: 1->2->3->4->5->NULL
输出: 5->4->3->2->1->NULL
进阶:
你可以迭代或递归地反转链表。你能否用两种方法解决这道题？

# 题解:

翻转即可，迭代，非递归

# 代码:

    def reverseList(self, head: ListNode) -> ListNode:
            ret = None
            while head:
                if not ret:
                    ret = ListNode(head.val)
                    ret.next = None
                else:
                    newNode = ListNode(head.val)# head
                    newRet = ret
                    newNode.next = newRet
                    ret = newNode
                head = head.next
            return ret