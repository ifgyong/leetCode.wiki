### 题目

### 题解
第一次遍历所有寻找最高的山峰，然后从向⬅️和向➡️寻找第二高峰，两个高峰之间的沟壑就是存储水的量。

### code
```
class ObjIndexAndVal{
    int val;
    int index;
    ObjIndexAndVal(int val,int index){
        this.index = index;
        this.val = val;
    }
}
    public int trap(int[] height) {

        ObjIndexAndVal obj1 = new ObjIndexAndVal(0,0);
        ObjIndexAndVal obj2 = new ObjIndexAndVal(0,0);
        int l=0,r=height.length-1;
        for (int i = 0; i < height.length; i++) {
            if (height[i] >= obj1.val){
                obj1.val = height[i];
                obj1.index = i;
            }
        }
        obj2.index = obj1.index;
        obj2.val = obj1.val;
        int size = 0;

        while (obj1.index != 0 || obj2.index != height.length-1){

            ObjIndexAndVal objSub = getObjIndexAndVal(height,0,obj1.index-1);
            if (objSub.val != 0){
                int minH = Math.min(obj1.val,objSub.val);
                for (int i = objSub.index + 1; i < obj1.index; i++) {
                    size += (minH-height[i]);
                }
                obj1.index = objSub.index;
                obj1.val = objSub.val;
            }else {
                obj1.index = 0;
                obj1.val = objSub.val;
            }

            ObjIndexAndVal objSub2 = getObjIndexAndVal(height,obj2.index+1,height.length-1);
            if (obj2.val != 0){
                int minH2 = Math.min(obj2.val,objSub2.val);
                for (int i = obj2.index + 1; i < objSub2.index; i++) {
                    size += (minH2 - height[i] );
                }
                obj2.index = objSub2.index;
                obj2.val = objSub2.val;
            }else {
                obj2.index = height.length-1;
                obj2.val = objSub2.val;
            }
        }
        return size;
    }
    public ObjIndexAndVal getObjIndexAndVal(int[] height,int start,int end){
        ObjIndexAndVal obj1 = new ObjIndexAndVal(0,0);
        for (int i = start; i <= end; i++) {
            if (height[i] >= obj1.val){
                obj1.val = height[i];
                obj1.index = i;
            }
        }
        return obj1;
    }
```
### 题解2
可以利用面积差来计算出来水的多少

### code
```
|                    |
|--->s<-|--->s1<-----|
|  |石头|---> s2 <---| 
|  |石头|石头| --s3--|
|---------------------------------



    public int trap(int[] height) {
         int val = 0,index=0;
        int defaultSize = 0;
        for (int i = 0; i < height.length; i++) {
            if (height[i] > val){
                val = height[i];
                index = i;
            }
            defaultSize += height[i];
        }
        if (height.length == 0)return 0;
        int l_max = height[0],r_max=height[height.length-1],r_index=height.length-1;
        for (int i = 1; i <= index ; i++) {
            if (height[i]  > l_max){
                int now_maxArea = (height[i]-l_max) *i;
                defaultSize += now_maxArea;
                l_max = height[i];
            }
        }
        for (int i = height.length-1; i >=index ; i--) {
            if (height[i]  > r_max){
                int now_maxArea = (height[i]-r_max) *(height.length-i-1);
                defaultSize += now_maxArea;
                r_max = height[i];
            }
        }
        int ret = val * height.length - defaultSize;
        return ret;
    }
```


