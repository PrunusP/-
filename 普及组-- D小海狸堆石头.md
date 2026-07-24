###题目：
[upl-image-preview uuid=b98c0ef6-574f-445d-a562-9c76a2c52bb9 url=https://discuss.517coding.com/assets/files/2026-07-24/1784902030-782042-2026-07-24-100619.png alt={TEXT?}]
![Uploading 截屏2026-07-24 下午10.06.19.png…]()


### 思路：
**1 可知，对于k个堆放点数，可以求这时能堆放的最大石头数量：**
    如图，建立平面直角坐标系，x轴表示点的编号，y轴表示点所对的石头堆放个数
[upl-image-preview uuid=dac31599-79fe-49b5-b1db-b8dc99c63132 url=https://discuss.517coding.com/assets/files/2026-07-22/1784723171-523817-6871784722526-pic.png alt={TEXT?}]

  由于要求这时能堆放的最大石头数量，以点（1，h）为起始点；由于两个相邻点的石头高度差值不能超过1，以点（k，1）为结束点。

   这时我们来寻找最理想的情况。因为两个相邻点的石头高度差值不能超过1，所以斜率绝对值最大为1，又因为此时斜率绝对值越大，点1到k的y值总和越大，不难想到满足 

$$\left \{ 
\begin{array}{c}
y=x+h-1\\y=-x+mid+1
\end{array}
\right.$$时为最理想的情况，



   这时若要求“对于k个堆放点数，可以求这时能堆放的最大石头数量”，只要知道点A的横坐标，再用两次等差数列求和就ok了。


   >点A的横坐标求法：联立$y=x+h-1$，$y=-x+mid+1$ 得 $x=\frac{mid+2-h}{2}$


   然而需要注意的是，点的编号为整数，而 $x=\frac{mid+2-h}{2}$ 不一定为整数，所以点A的坐标不能直接写作$(x,x+h-1)$。

对于$X_A$：将$x$向下取整得到$x1$，$1～x1$一定满足$y<=x+h-1$，且$x1$为最大的需满足$y<=x+h-1$的点，所以$X_A$就是向下取整的$x$! 

   对于$Y_A$：由于$x<=\frac{mid+2-h}{2}$ ，所以点A一定要满足$y<=x+h-1$的约束而不一定要满足$y<=-x+mid+1$（当且仅当$x=(mid+2-h)/2$时需满足），所以写$Y_A$为$x+h-1$而非$x+mid+1$。当然，写$min(x+h-1,-x+mid+1)$也行，表示同时受到两个式子的约束，~~我一开始就这么写的~~ 但没必要。

   ok前置准备完毕，开算：

$$
left=\frac{(h+y)*x}{2}\\
$$
$$
right=\frac{(k-x+1)*(k-x)}{2}\\
$$
$$
 tot=left+right
$$

**2 此时我们只能判断当n等于tot时，该点数是否满足所有堆放条件。还需证明对于k个堆放点数，所有小于这时能堆放的最大石头数量的石头数都是合法的：**

   不难想到可以这样：

[upl-image-preview uuid=8c6d46c2-512a-4468-a80c-efe0f7873357 url=https://discuss.517coding.com/assets/files/2026-07-22/1784727311-37522-image.png alt={TEXT?}]

类似这样把石头一块块拿掉
    ~~不会写证明（）~~

**3 显然，对于k个堆放点数，所有大于这时能堆放的最大石头数量的石头数都是不合法的，所以我们顺水推舟的二分堆放点数来解这道题：**

### 代码如下：

 ```
#include<iostream>
using namespace std;
using i128=__int128_t;

long long ans=0;
long long n,h;

i128 Check(long long mid){//mid个堆时,的单点最大堆放数量
    long long x=(mid+2-h)/2;//联立 y=x+h-1，y=-x+mid+1 得理论最大的点
    if(x<0)x=0;
    if(x>mid)x=mid;
    long long y=x+h-1;
    i128 left=(i128)(h+y)*x/2;
    i128 right=(i128)(mid-x+1)*(mid-x)/2;
    return left+right;
}

void LeastAmount(long long l, long long r){

    while(l<=r){
        long long mid=(l+r)/2;

        if(Check(mid)>=n){
            ans=mid;
            r=mid-1;
        }
        else{
            l=mid+1;
        }
    }

}

int main(){
    
    cin>>n>>h;
    
    LeastAmount(1,n);

    cout<<ans;

    return 0;
}

 ```

   $$**END**$$
