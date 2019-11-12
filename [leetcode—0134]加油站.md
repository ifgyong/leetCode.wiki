### 题目 
### 难度 ✨✨✨✨✨
在一条环路上有 N 个加油站，其中第 i 个加油站有汽油 gas[i] 升。

你有一辆油箱容量无限的的汽车，从第 i 个加油站开往第 i+1 个加油站需要消耗汽油 cost[i] 升。你从其中的一个加油站出发，开始时油箱为空。

如果你可以绕环路行驶一周，则返回出发时加油站的编号，否则返回 -1。

说明: 

如果题目有解，该答案即为唯一答案。
输入数组均为非空数组，且长度相同。
输入数组中的元素均为非负数。
```
示例 1:

输入: 
gas  = [1,2,3,4,5]
cost = [3,4,5,1,2]

输出: 3

解释:
从 3 号加油站(索引为 3 处)出发，可获得 4 升汽油。此时油箱有 = 0 + 4 = 4 升汽油
开往 4 号加油站，此时油箱有 4 - 1 + 5 = 8 升汽油
开往 0 号加油站，此时油箱有 8 - 2 + 1 = 7 升汽油
开往 1 号加油站，此时油箱有 7 - 3 + 2 = 6 升汽油
开往 2 号加油站，此时油箱有 6 - 4 + 3 = 5 升汽油
开往 3 号加油站，你需要消耗 5 升汽油，正好足够你返回到 3 号加油站。
因此，3 可为起始索引。
示例 2:

输入: 
gas  = [2,3,4]
cost = [3,4,3]

输出: -1

解释:
你不能从 0 号或 1 号加油站出发，因为没有足够的汽油可以让你行驶到下一个加油站。
我们从 2 号加油站出发，可以获得 4 升汽油。 此时油箱有 = 0 + 4 = 4 升汽油
开往 0 号加油站，此时油箱有 4 - 3 + 2 = 3 升汽油
开往 1 号加油站，此时油箱有 3 - 3 + 3 = 3 升汽油
你无法返回 2 号加油站，因为返程需要消耗 4 升汽油，但是你的油箱只有 3 升汽油。
因此，无论怎样，你都不可能绕环路行驶一周。

```

链接：https://leetcode-cn.com/problems/gas-station
### 题解1
从每一个加油站出发一个，看看是否有一条可以走完的路即可，复杂度0(N^2)。
```
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int[] dp = new  int[gas.length];
        for (int i = 0; i < gas.length; i++) {
            int j = 0,jj=0;
            for (; j <= gas.length; j++) {
                jj = (i+j)%gas.length;
                if (j == 0)dp[jj] = gas[jj];
                else {
                    if (jj == 0){
                        int maxIndex = gas.length-1;
                        dp[jj] = dp[maxIndex] - cost[maxIndex];
                    }else {
                        dp[jj] = dp[jj-1] - cost[jj-1] ;
                    }
                    if (dp[jj] < 0){
                        break;//这次不行了
                    }
                    if (jj != i)
                    {
                        dp[jj] += gas[jj];//添加当前的加油站的油
                    }
                }
            }
            //循环一遍 回到原点中间没有 <=0的油量
            if (dp[jj] >= 0){
                return i;
            }
        }
        return -1;
    }
```
### 题解2
加油站所有的油大于等于路上消耗的油，那么一定存在一条路可以走完这条路。

```
    public int canCompleteCircuit2(int[] gas, int[] cost) {
        int total = 0,current = 0,start = 0;
        for (int i = 0; i < gas.length; i++) {
            total += gas[i];
            total -= cost[i];
            current += gas[i];
            current -= cost[i];
            if (current < 0){
                current = 0;
                start = i+1;
            }
        }
        if (total >= 0)return start;
        return -1;
    }
```