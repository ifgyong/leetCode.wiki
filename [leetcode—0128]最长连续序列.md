### 题目 hard
给定一个未排序的整数数组，找出最长连续序列的长度。

要求算法的时间复杂度为 O(n)。

示例:
```
输入: [100, 4, 200, 1, 3, 2]
输出: 4
解释: 最长连续序列是 [1, 2, 3, 4]。它的长度为 4。
```
链接：https://leetcode-cn.com/problems/longest-consecutive-sequence


### 题解
排序的话也是可以解决当前问题，但是复杂度不是题目要求的。这里不再展示排序的代码，请自行编写。

#### 将数组用hash存储起来，然后遍历hash，取出来item-1的值，判断是否存在，存在的话则就下一个，不存在的话，进入while循环判断连续多少个数字在hash中。
```
    public int longestConsecutive(int[] nums) {
         Map<Integer,Integer> map = new HashMap<>();
        Integer intMax = 0,intMin = Integer.MAX_VALUE;
        for (int i = 0; i < nums.length; i++) {
            if (map.containsKey(nums[i])==false){
                map.put(nums[i],1);
            }else {
                map.put(nums[i],map.get(nums[i])+1);
            }
            intMax = Math.max(intMax,nums[i]);
            intMin = Math.min(intMin,nums[i]);
        }
        int ret = 0;
        for (Integer item:map.keySet()) {

            if (map.containsKey(item-1)==false){
                int now = item;
                while (map.containsKey(now)){
                    now ++;
                }
                ret = Math.max(now - item,ret);
            }
        }
        return ret;
    }
```