### 题目
给你一个整数数组 nums，请你找出并返回能被三整除的元素最大和。

 
```
示例 1：

输入：nums = [3,6,5,1,8]
输出：18
解释：选出数字 3, 6, 1 和 8，它们的和是 18（可被 3 整除的最大和）。
示例 2：

输入：nums = [4]
输出：0
解释：4 不能被 3 整除，所以无法选出数字，返回 0。
示例 3：

输入：nums = [1,2,3,4,4]
输出：12
解释：选出数字 1, 3, 4 以及 4，它们的和是 12（可被 3 整除的最大和）。
 

提示：

1 <= nums.length <= 4 * 10^4
1 <= nums[i] <= 10^4

```
链接：https://leetcode-cn.com/problems/greatest-sum-divisible-by-three

### 题解

动态规划 声明数组存储3个元素，第一个元素放mod=0的最大值，第二个存放mod=1的最大值，第三个存放mod=3的值。

```
   public int maxSumDivThree(int[] nums) {
        int[] dp = {0,0,0};
        for (int i = 0; i <nums.length ; i++) {
            int mod = nums[i]%3;//取模 0 1 2
            int a = dp[(3+0-mod)%3];//反 取模
            int b = dp[(3+1-mod)%3];//反  取模
            int c = dp[(3+2-mod)%3];//  反  取模


            if (a>0  || mod == 0){
                dp[0] = Math.max(dp[0],a+nums[i]);
            }
            if (b>0  || mod == 1){
                dp[1] = Math.max(dp[1],b+nums[i]);
            }
            if (c>0  || mod == 2){
                dp[2] = Math.max(dp[2],c+nums[i]);
            }
        }
        return dp[0];
    }
```