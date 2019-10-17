# 题目:

请你帮忙设计一个程序，用来找出第 n 个丑数。

丑数是可以被 a 或 b 或 c 整除的 正整数。

示例 1：
```
输入：n = 3, a = 2, b = 3, c = 5
输出：4
解释：丑数序列为 2, 3, 4, 5, 6, 8, 9, 10... 其中第 3 个是 4。
```
示例 2：
```
输入：n = 4, a = 2, b = 3, c = 4
输出：6
解释：丑数序列为 2, 3, 4, 6, 8, 9, 12... 其中第 4 个是 6。
```
示例 3：
```
输入：n = 5, a = 2, b = 11, c = 13
输出：10
解释：丑数序列为 2, 4, 6, 8, 10, 11, 12, 13... 其中第 5 个是 10。
```
示例 4：
```
输入：n = 1000000000, a = 2, b = 217983653, c = 336916467
输出：1999999984
```
提示：
> 1 <= n, a, b, c <= 10^9
> 1 <= a * b * c <= 10^18

本题结果在 [1, 2 * 10^9] 的范围内

链接：[https://leetcode-cn.com/problems/ugly-number-iii](https://leetcode-cn.com/problems/ugly-number-iii)

# 题解:

利用第n个抽数在min(a,b,c)*max(a,b,c)中间，

他们的公倍数是重复计算的，需要单独减去，abc的公倍数重复减去了需要加上去

# 代码:

    class Solution {
            public int min(int a,int b,int c){
            int m = Integer.MAX_VALUE;
            m=a<b?a:b;
            m=m<c?m:c;
            return m;
        }
       public int nthUglyNumber(int n, int a, int b, int c) {
            int rt = min(a,b,c);
            rt=Integer.MAX_VALUE/n >=rt?rt*n:Integer.MAX_VALUE;
    
            int left=0,right=rt;
            int[] minPlus= new int[4];
            minPlus[0]=getMinComNumber(a, b);
            minPlus[1]=getMinComNumber(a,c);
            minPlus[2]=getMinComNumber(b,c);
            minPlus[3] = getMinComNumber(a, b, c);
    
            int[] arr={a,b,c};
            Arrays.sort(arr);
            int m1 = arr[0],m2=arr[1],m3=arr[2];
    
            while (left<=right){
                int mid = left +(right-left)/2;
                int count1 = mid/m1;//m1的倍数
                int count2 = mid/m2;//m2的倍数
                int count3 = mid/m3;//m3的倍数
    
                int dis1 = mid/minPlus[0];//ab的公倍数出现的次数
                int dis2 = mid/minPlus[1];//ac的公倍数出现的次数
                int dis3 = mid/minPlus[2];//bc的公倍数出现的次数
                int dis4= mid/minPlus[3];//abc的公倍数出现的次数
                int dd = count1+count2+count3 -dis1-dis2-dis3+dis4;
                if (dd > n){
                    right=mid;
                }else if (dd<n){
                    if (left==mid && left <right){
                        left=right;
                    }else {
                        left = mid;
                    }
                }else {
                    if (mid%a==0 ||mid%b==0 ||mid%c==0){
                        return mid;
                    }else {
                        right=mid-1;
                    }
                }
            }
            return -1;
        }
        public int getMinComNumber(int a,int b){
            if (Math.min(a,b)==1){
                return Math.max(a,b);
            }else {
                int minCount = Math.min(a,b);
                int maxCount = Math.max(a,b);
                int i = maxCount;
                boolean have = false;
                while (have==false){
                    if (i%minCount == 0 && i%maxCount == 0){
                        have=true;
                        break;
                    }
                    if (Integer.MAX_VALUE - maxCount >=i){
                        i += maxCount;
                    }else {
                        break;
                    }
    
                }
                return i;
            }
        }
        public int getMinComNumber(int a,int b,int c){
            int maxN = a>b?a:b;
            maxN = maxN>c?maxN:c;
            int minN = min(a, b, c);
            int minCount = minN;
            int maxCount = maxN;
            int i = maxCount;
            boolean have = false;
            while (have==false){
                if (i%a == 0 && i%b == 0&& i%c==0){
                    have=true;
                    break;
                }
                if (Integer.MAX_VALUE - maxCount >=i){
                    i += maxCount;
                }else {
                    break;
                }
            }
            return i;
        }
    }

暴力解法超时

    public int nthUglyNumber(int n, int a, int b, int c) {
            int[] arr={a,b,c};
            Arrays.sort(arr);
            a = arr[0];
            b = arr[1];
            c = arr[2];
            int count = 1;
            int a_count=a,b_count=b,c_count=c;
            while (a_count==b_count || b_count==c_count ||a_count==c_count){
                if (a_count==b_count ||a_count==c_count){
                    a_count = add(a_count,a);
                }
                if (b_count==c_count){
                    b_count = add(b_count,b);
                }
            }
            while (count < n){
                int min_count = min(a_count,b_count,c_count) ;
    //            最小的值向上增加
                if (a_count==min_count) {
                    a_count = add(a_count,a);
                }else if (b_count==min_count){
                    b_count= add(b_count,b);
                }else if (c_count == min_count){
                    c_count = add(c_count,c);
                }
    //            如果有公倍数则跳过
                while (a_count==b_count || b_count==c_count ||a_count==c_count){
                    if (a_count==b_count ||a_count==c_count){
                        a_count = add(a_count,a);
                    }
                    if (b_count==c_count){
                       b_count = add(b_count,b);
                    }
                }
                count ++;
            }
            return min(a_count,b_count,c_count);
        }
        public int min(int a,int b,int c){
            int m = Integer.MAX_VALUE;
            m=a<b?a:b;
            m=m<c?m:c;
            return m;
        }
        public int add(int a,int b){
            if (Integer.MAX_VALUE - a>b){
                a += b;
            }else {
                a = Integer.MAX_VALUE;
            }
            return a;
        }