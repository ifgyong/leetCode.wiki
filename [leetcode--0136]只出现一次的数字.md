给定一个非空整数数组，除了某个元素只出现一次以外，其余每个元素均出现两次。找出那个只出现了一次的元素。

说明：

你的算法应该具有线性时间复杂度。 你可以不使用额外空间来实现吗？

示例 1:

输入: [2,2,1]
输出: 1
示例 2:

输入: [4,1,2,1,2]
输出: 4

链接：https://leetcode-cn.com/problems/single-number 

### 题解
利用只出现一次的作为解答方案，其他的数字都是双数，则利用异或的偶数次是0，奇数次值不变。
### 代码
```
    public int singleNumber(int[] nums) {
        int ret = 0;
        for (int i = 0; i <nums.length ; i++) {
            ret ^= nums[i];
        }
        return ret;
    }
```