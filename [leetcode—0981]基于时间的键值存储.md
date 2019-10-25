# 题目:

创建一个基于时间的键值存储类 TimeMap，它支持下面两个操作：

1. set(string key, string value, int timestamp)

存储键 key、值 value，以及给定的时间戳 timestamp。
2. get(string key, int timestamp)

返回先前调用 set(key, value, timestamp_prev) 所存储的值，其中 timestamp_prev <= timestamp。
如果有多个这样的值，则返回对应最大的 timestamp_prev 的那个值。
如果没有值，则返回空字符串（""）。

示例 1：
```
输入：inputs = ["TimeMap","set","get","get","set","get","get"], inputs = [[],["foo","bar",1],["foo",1],["foo",3],["foo","bar2",4],["foo",4],["foo",5]]
输出：[null,null,"bar","bar",null,"bar2","bar2"]
解释：
TimeMap kv;
kv.set("foo", "bar", 1); // 存储键 "foo" 和值 "bar" 以及时间戳 timestamp = 1
kv.get("foo", 1); // 输出 "bar"
kv.get("foo", 3); // 输出 "bar" 因为在时间戳 3 和时间戳 2 处没有对应 "foo" 的值，所以唯一的值位于时间戳 1 处（即 "bar"）
kv.set("foo", "bar2", 4);
kv.get("foo", 4); // 输出 "bar2"
kv.get("foo", 5); // 输出 "bar2"

示例 2：

输入：inputs = ["TimeMap","set","set","get","get","get","get","get"], inputs = [[],["love","high",10],["love","low",20],["love",5],["love",10],["love",15],["love",20],["love",25]]
输出：[null,null,null,"","high","high","low","low"]
```
提示：

所有的键/值字符串都是小写的。
所有的键/值字符串长度都在 [1, 100] 范围内。
所有 TimeMap.set 操作中的时间戳 timestamps 都是严格递增的。
1 <= timestamp <= 10^7
TimeMap.set 和 TimeMap.get 函数在每个测试用例中将（组合）调用总计 120000 次。

链接：[https://leetcode-cn.com/problems/time-based-key-value-store](https://leetcode-cn.com/problems/time-based-key-value-store)

# 题解:

将key作为hash的key存储，value是装着value和时间戳的对象数组，根据题目时间戳是递增的，只需要每次将value对象装进数组，get的时候根据时间戳进行二分。即可解决问题。

链接：[https://leetcode-cn.com/problems/time-based-key-value-store/solution/ji-yu-hashhe-shu-zu-nei-cun-da-bai-100-by-fgyong_c/](https://leetcode-cn.com/problems/time-based-key-value-store/solution/ji-yu-hashhe-shu-zu-nei-cun-da-bai-100-by-fgyong_c/)

# 代码:

    class TimeMap {
    class Obj {
        String value;
        int timesamp;
        public Obj(String value,int timesamp){
            this.value = value;
            this.timesamp = timesamp;
        }
    }
    HashMap<String,ArrayList> map = new HashMap<String,ArrayList>();
        /** Initialize your data structure here. */
        public TimeMap() {
    
        }
    
        public void set(String key, String value, int timestamp) {
            Obj obj = new Obj(value,timestamp);
            if (map.containsKey(key)){
                ArrayList<Obj> arr = map.get(key);
                arr.add(obj);
                map.put(key,arr);
            }else {
                ArrayList<Obj> arr = new ArrayList<>();
                arr.add(obj);
                map.put(key,arr);
            }
        }
    
        public String get(String key, int timestamp) {
            ArrayList<Obj> arr = map.get(key);
            int left=0,right = arr.size()-1;
            while (left<=right){
                int mid = left+(right-left)/2;
                if (arr.get(mid).timesamp>timestamp){
                    right = mid-1;
                }else if (arr.get(mid).timesamp==timestamp){
                    return arr.get(mid).value;
                }else {
                    left=mid+1;
                }
            }
            if (right >=0 && right<=arr.size()-1){
                return arr.get(right).value;
            }
            return "";
    
        }
    }