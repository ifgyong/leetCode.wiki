# 题目:

给定一个非负整数的数据流输入 a1，a2，…，an，…，将到目前为止看到的数字总结为不相交的区间列表。

例如，假设数据流中的整数为 1，3，7，2，6，…，每次的总结为：

[1, 1]
[1, 1], [3, 3]
[1, 1], [3, 3], [7, 7]
[1, 3], [7, 7]
[1, 3], [6, 7]

进阶：
如果有很多合并，并且与数据流的大小相比，不相交区间的数量很小，该怎么办?

链接：[https://leetcode-cn.com/problems/data-stream-as-disjoint-intervals](https://leetcode-cn.com/problems/data-stream-as-disjoint-intervals)

# 题解:

二分查找索引进行插入

插入的时候只插入偶数，奇数索引是插在数组中间，所以可以忽略。

生成数用索引偶数到奇数即可。

# 代码:

    class SummaryRanges {
    
        ArrayList<Integer> arr = new ArrayList<Integer>();
        /** Initialize your data structure here. */
        public SummaryRanges() {
    
        }
    
        public void addNum(int val) {
            int left=0,right = arr.size()-1;
            while (left<=right){
                int mid = left+(right-left)/2;
                Integer now = arr.get(mid);
                if (now == val){
                    return;
                }else if (val > now){
                    left = mid+1;
                }else {
                    right = mid -1;
                }
            }
            if (left%2==0){
                if (left < arr.size() && arr.get(left)-1==val){
                    arr.set(left,val);
                }else {
                    arr.add(left,val);
                    arr.add(left,val);
                }
                if (left >0 && arr.get(left)-arr.get(left-1) <= 1){
                    arr.remove(left);
                    arr.remove(left-1);
                }
            }
        }
        public int[][] getIntervals() {
            int[][] ret = new int[arr.size()/2][2];
            int length = arr.size()/2;
            for (int i = 0; i < length; i++) {
                ret[i][0] = arr.get(i*2);
                ret[i][1] = arr.get(i*2+1);
            }
            return ret;
        }
    }