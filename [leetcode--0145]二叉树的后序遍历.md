### 题目
给定一个二叉树，返回它的 后序 遍历。

示例:
```
输入: [1,null,2,3]  
   1
    \
     2
    /
   3 

输出: [3,2,1]
```
进阶: 递归算法很简单，你可以通过迭代算法完成吗？

链接：https://leetcode-cn.com/problems/binary-tree-postorder-traversal

迭代写法
```
    List<Integer> arr = new ArrayList<>();
    public List<Integer> postorderTraversal(TreeNode root) {
        Stack<TreeNode> stack = new Stack<>();
        if (root == null)return arr;
        stack.add(root);
        while (stack.isEmpty() ==false){
            TreeNode n = stack.pop();//出栈
            if (n.left != null)stack.add(n.left);//左节点入栈
            if (n.right!= null)stack.add(n.right);//右节点入栈
            arr.add(0,n.val);
        }
        return arr;
    }
```
递归写法
```
    List<Integer> arr = new ArrayList<>();
    public List<Integer> postorderTraversal(TreeNode root) {
        if (root == null)return arr;
        postorderTraversal(root.left);
        postorderTraversal(root.right);
        arr.add(root.val);
        return arr;
    }
```