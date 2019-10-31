给定一个链表，返回链表开始入环的第一个节点。 如果链表无环，则返回 null。

为了表示给定链表中的环，我们使用整数 pos 来表示链表尾连接到链表中的位置（索引从 0 开始）。 如果 pos 是 -1，则在该链表中没有环。

说明：不允许修改给定的链表。

 
```
示例 1：

输入：head = [3,2,0,-4], pos = 1
输出：tail connects to node index 1
解释：链表中有一个环，其尾部连接到第二个节点。


示例 2：

输入：head = [1,2], pos = 0
输出：tail connects to node index 0
解释：链表中有一个环，其尾部连接到第一个节点。


示例 3：

输入：head = [1], pos = -1
输出：no cycle
解释：链表中没有环。

```
 

进阶：
你是否可以不用额外空间解决此题？

 链接：https://leetcode-cn.com/problems/linked-list-cycle-ii

### 题解
使用快慢指针，然后在逗一次走一步，一定会在环的入口相遇。

因为快指针走到相遇点走了2N步，慢指针走了N步。
第二次都将步长变成1，从开始走到相遇点走了N步，
慢指针再圈内也走了N步走到了相遇点。

那么 既然一定会相遇，就一定首先在入口处相遇才能继续 在相遇点相遇。
因为步长都是1.
```
    public ListNode detectCycle(ListNode head) {
        if (head == null){return null;}
        ListNode slow = head;
        ListNode fast = head;
        while (fast!= null){

            slow = slow.next;
            fast = fast.next;
            if (fast == null || fast.next == null) return null;
            fast = fast.next;
            if (slow == fast)break;
        }
        //走到这里一定有换
         fast = head;
        while (fast != slow){
            fast = fast.next;
            slow = slow.next;
        }
        return fast;
    }
```
 