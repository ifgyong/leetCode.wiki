### 题目
根据一棵树的前序遍历与中序遍历构造二叉树。

注意:
你可以假设树中没有重复的元素。

例如，给出
```
前序遍历 preorder = [3,9,20,15,7]
中序遍历 inorder = [9,3,15,20,7]
返回如下的二叉树：

    3
   / \
  9  20
    /  \
   15   7

```
链接：https://leetcode-cn.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal

### 题解
1. 前序遍历的数组p[0]是根节点
2. 中序遍历查到p[0]值左边的左子树，右边的是右子树
3. 根据前两条迭代即可。


```
 int startCount = 0;//独立不作为函数的参数穿进去，原因是递归 入栈，参数不变，导致执行完left，再执行right的时候值还没变。
public TreeNode buildTree(int[] preorder, int[] inorder) {
    if (preorder.length == 0 || inorder.length == 0)return null;
     return build(preorder,inorder,0,inorder.length-1);
    }
private TreeNode build(int[] p,int[] ints,int start2,int end2){
        if (startCount >= p.length || start2 > end2)return null;
        TreeNode root = new TreeNode(p[startCount]);
        int i = start2;
        for (; i <= end2 ; i++) {
            if (ints[i] == p[startCount]){
                break;
            }
        }
    startCount++;
        root.left = build(p,ints,start2,i-1);
        root.right = build(p,ints,i+1,end2);
        return root;
}

```