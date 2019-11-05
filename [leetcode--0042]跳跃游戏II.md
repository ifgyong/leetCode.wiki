### 题目
给定一个非负整数数组，你最初位于数组的第一个位置。

数组中的每个元素代表你在该位置可以跳跃的最大长度。

你的目标是使用最少的跳跃次数到达数组的最后一个位置。

示例:

输入: [2,3,1,1,4]
输出: 2
解释: 跳到最后一个位置的最小跳跃数是 2。
     从下标为 0 跳到下标为 1 的位置，跳 1 步，然后跳 3 步到达数组的最后一个位置。
说明:

假设你总是可以到达数组的最后一个位置。

 链接：https://leetcode-cn.com/problems/jump-game-ii
### 题解
贪心

> 每次都计算下次调的最远的来跳。


```
public int jump(int[] nums) {
        int index = 0,count=0;
        while (index < nums.length-1){
            int maxIndex=index;
            if (nums[index] > 0){
                if (nums[index]+index >= nums.length-1){
                    return count+1;
                }
                int maxStep = 0;
                for (int i = index+1; i < nums.length && i<=nums[index]+index; i++) {
                    if (nums[i]+i > maxStep){
                        maxStep = nums[i]+i;
                        maxIndex = i;
                    }
                }
                index = maxIndex;
                count++;
            }
        }
        return count;
    }
```