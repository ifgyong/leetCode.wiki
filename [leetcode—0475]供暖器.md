# 题目:

冬季已经来临。 你的任务是设计一个有固定加热半径的供暖器向所有房屋供暖。

现在，给出位于一条水平线上的房屋和供暖器的位置，找到可以覆盖所有房屋的最小加热半径。

所以，你的输入将会是房屋和供暖器的位置。你将输出供暖器的最小加热半径。

说明:

给出的房屋和供暖器的数目是非负数且不会超过 25000。
给出的房屋和供暖器的位置均是非负数且不会超过10^9。
只要房屋位于供暖器的半径内(包括在边缘上)，它就可以得到供暖。
所有供暖器都遵循你的半径标准，加热的半径也一样。
示例 1:

输入: [1,2,3],[2]
输出: 1
解释: 仅在位置2上有一个供暖器。如果我们将加热半径设为1，那么所有房屋就都能得到供暖。
示例 2:

输入: [1,2,3,4],[1,4]
输出: 1
解释: 在位置1, 4上有两个供暖器。我们需要将加热半径设为1，这样所有房屋就都能得到供暖。

链接：[https://leetcode-cn.com/problems/heaters](https://leetcode-cn.com/problems/heaters)

# 题解:

遍历搜索没个房间距离最近的取暖器是多少，取出最大值即可。

房间距离取暖器距离使用二分搜索。

# 代码:

    class Solution {
       public int findRadius(int[] houses, int[] heaters) {
            Arrays.sort(houses);
            Arrays.sort(heaters);
            int radius = 0;
            int count = 0;
            while (count < houses.length){
                int radiusNow = findTarget(heaters,houses[count]);
                radius = Math.max(radius,radiusNow);
                count ++;
            }
            return radius;
        }
        public int findTarget(int[] houses ,int t){
            int left=0,right = houses.length-1;
            if (t < houses[0]){
                 return houses[0] - t;
            }else if (t > houses[right]){
                return t - houses[right];
            }
            while (left<=right){
                int mid = left+(right-left)/2;
                if (houses[mid] == t){
                    return 0;
                }
                else if (houses[mid] > t){
                    right = mid-1;
                }else {
                    left = mid +1;
                }
            }
            if (left == 0){
                return t-houses[left];
            }else {
                return Math.min(Math.abs(houses[left]-t),Math.abs(t-houses[left-1]));
            }
        }
    }