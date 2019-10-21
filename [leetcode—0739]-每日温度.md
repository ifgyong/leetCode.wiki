# 题目:

根据每日 气温 列表，请重新生成一个列表，对应位置的输入是你需要再等待多久温度才会升高超过该日的天数。如果之后都不会升高，请在该位置用 0 来代替。

例如，给定一个列表 temperatures = [73, 74, 75, 71, 69, 72, 76, 73]，你的输出应该是 [1, 1, 4, 2, 1, 1, 0, 0]。

提示：气温 列表长度的范围是 [1, 30000]。每个气温的值的均为华氏度，都是在 [30, 100] 范围内的整数。

链接：[https://leetcode-cn.com/problems/daily-temperatures](https://leetcode-cn.com/problems/daily-temperatures)

# 题解:

倒序查找温度，小余最小值则填充1，大于最大值则填充0，处于中间的则遍历i→T.length范围内的大于T[i]的最小值。

# 代码:

    public int[] dailyTemperatures(int[] T) {
    
            int[] arr2 = new int[T.length];
            Arrays.fill(arr2,0);//填充0
    
            int[] ret = new int[T.length-1];
    
    
            int now_max = 30,now_min = 101;
    
            for (int i = T.length-1; i >= 0 ; i--) {
                if (T[i] >= now_max){
                    arr2[i] = 0;
                }else if (T[i] < now_min){
                    arr2[i] = 1;
                }else {
                    for (int j = i+1; j <T.length ; j++) {
                        if (T[j] > T[i]){
                            arr2[i] = j-i;
                            break;
                        }
                    }
                }
                now_max = Math.max(T[i],now_max);
                now_min = Math.min(T[i],now_min);
            }
            return arr2;
        }