
给定两个数组，编写一个函数来计算它们的交集。
```
示例 1:

输入: nums1 = [1,2,2,1], nums2 = [2,2]
输出: [2,2]
示例 2:

输入: nums1 = [4,9,5], nums2 = [9,4,9,8,4]
输出: [4,9]
```
说明：

输出结果中每个元素出现的次数，应与元素在两个数组中出现的次数一致。
我们可以不考虑输出结果的顺序。
进阶:

如果给定的数组已经排好序呢？你将如何优化你的算法？
如果 nums1 的大小比 nums2 小很多，哪种方法更优？
如果 nums2 的元素存储在磁盘上，磁盘内存是有限的，并且你不能一次加载所有的元素到内存中，你该怎么办？

  链接：https://leetcode-cn.com/problems/intersection-of-two-arrays-ii
 
```
public int[] intersect(int[] nums1, int[] nums2) {
        HashMap<String,Integer> hashMap = new HashMap();
        for (int i = 0; i < nums1.length ; i++) {
            String key = Integer.toString(nums1[i]);
            if (hashMap.containsKey(key)){
                hashMap.put(key,hashMap.get(key)+1);
            }else {
                hashMap.put(key,1);
            }
        }
        ArrayList<Integer> arr= new ArrayList<>();
        for (int i = 0; i < nums2.length; i++) {
            String key = Integer.toString(nums2[i]);
            if (hashMap.containsKey(key)){
                arr.add(nums2[i]);
                if (hashMap.get(key)-1 == 0){
                    hashMap.remove(key);
                }else {
                    hashMap.put(key,hashMap.get(key)-1);
                }
            }
        }
        int[] ret = new int[arr.size()];
        for (int i = 0; i < arr.size(); i++) {
            ret[i] = arr.get(i);
        }
        return ret;
    }
```