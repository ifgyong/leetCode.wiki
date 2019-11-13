### 题目
将一个按照升序排列的有序数组，转换为一棵高度平衡二叉搜索树。

本题中，一个高度平衡二叉树是指一个二叉树每个节点 的左右两个子树的高度差的绝对值不超过 1。

示例:
```
给定有序数组: [-10,-3,0,5,9],

一个可能的答案是：[0,-3,9,-10,null,5]，它可以表示下面这个高度平衡二叉搜索树：

      0
     / \
   -3   9
   /   /
 -10  5
```
链接：https://leetcode-cn.com/problems/convert-sorted-array-to-binary-search-tree

### 题解

二叉搜索树性质，左边的比根节点小，右边的比根节点大，则利用二分将数组中间的取出来当做root，mid左边的是root.left，mid右边的是root.right子树，迭代即可。

当l>r则返回null；

```

   public TreeNode sortedArrayToBST(int[] nums) {
        Arrays.sort(nums);
        if (nums .length == 0)return null;
        return toBST(nums,0,nums.length-1);
    }
    public TreeNode toBST(int[] nums,int l,int r){
        if (l > r)return null;
        int mid = l+(r-l)/2;
        TreeNode root = new TreeNode(nums[mid]);
        root.left = toBST(nums,l,mid-1);
        root.right = toBST(nums,mid+1,r);
        return root;
    }
```