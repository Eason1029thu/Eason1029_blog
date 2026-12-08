---
title: 三道线性dp：P1541、P1868、P2679
date: 2026-12-08 22:54:01
tags: [dp]
cover: /img/89532340_p0.jpg
---
# 三道线性dp：P1541、P1868、P2679
## 1.P1541
dp就是要由前面的状态推后面的状态。为了便于递推，我们要选择一些好的状态量。比如这道题里面当前每个卡片还剩多少张就是好的状态量，当前走的距离则可以用上面的量表示出来。而由均值最多只有30^4<1e6个状态，空间和时间上没问题。
代码如下
``` cpp
#include<bits/stdc++.h>
using namespace std;
int a[1000],b[10]={},m,n;
int dp[40][40][40][40];
int cnt(int i,int j,int k,int l)
{
    return b[1]-i+2*b[2]-2*j+3*b[3]-3*k+4*b[4]-4*l+1;
}
int main()
{
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=m;i++)
    {
        int tmp;
        cin>>tmp;
        b[tmp]++;
    }
    dp[b[1]][b[2]][b[3]][b[4]]=a[1];
    for(int i=b[1];i>=0;i--)
    {
        for(int j=b[2];j>=0;j--)
        {
            for(int k=b[3];k>=0;k--)
            {
                for(int l=b[4];l>=0;l--)
                {
                    int tmp=cnt(i,j,k,l);
                    if(i!=b[1])dp[i][j][k][l]=max(dp[i+1][j][k][l]+a[tmp],dp[i][j][k][l]);
                    if(j!=b[2])dp[i][j][k][l]=max(dp[i][j+1][k][l]+a[tmp],dp[i][j][k][l]);
                    if(k!=b[3])dp[i][j][k][l]=max(dp[i][j][k+1][l]+a[tmp],dp[i][j][k][l]);
                    if(l!=b[4])dp[i][j][k][l]=max(dp[i][j][k][l+1]+a[tmp],dp[i][j][k][l]);
                }
            }
        }
    }
    cout<<dp[0][0][0][0];
    return 0;
}
```
## 2.P1868
懒得写说明了我相信大家能看懂
``` cpp
#include<bits/stdc++.h>
using namespace std;
int a[3000010],n,m;
struct node
{
    int l;int r;
    bool operator<(const node& o)const
    {
        return r<o.r;
    }
}b[1500010]={};
int main()
{
    cin>>n;
    for(int i=1;i<=n;i++)cin>>b[i].l>>b[i].r;
    sort(b+1,b+n+1);
    int idx=1;
    for(int i=0;i<=3e6;i++)
    {
        if(i==0)a[i]=0;
        else a[i]=a[i-1];
        while(b[idx].r==i and idx<=n)
        {
            if(b[idx].l==0)a[i]=i+1;
            else a[i]=max(a[i],a[b[idx].l-1]+i-b[idx].l+1);
            idx++;
        }

    }
    cout<<a[3000000];
    return 0;
}
```
## 3.P2676

我一开始想的方案是（deepseek写的）  
状态定义  
f[j][l][i]：处理完 A 的前 i 个字符，匹配了 B 的前 j 个字符，  
            且还剩余 l 段可用的方案数。      
其中 0 ≤ j ≤ m，0 ≤ l ≤ k，0 ≤ i ≤ n。  

初始化  
f[0][k][0] = 1  

转移一（跳过 A[i]）  
f[j][l][i] += f[j][l][i-1]，对所有 0 ≤ j ≤ m，0 ≤ l ≤ k  

转移二（以 A[i] 为新一段的开头，匹配长度 t）  
若 B[j+1 .. j+t] == A[i .. i+t-1]，1 ≤ t ≤ m-j  
则对所有 1 ≤ l ≤ k：  
    f[j+t][l-1][i+t-1] += f[j][l][i-1]  

答案  
f[m][0][n]  

这个方法的时间复杂度是nm^2k,配合一些剪枝是可能可以过的，但是问题是会mle。  
mle的解决方案是看到递推对i的前后跨度不超过m<=200,所以想到用一个滚动数组。
解决了mle发现还会tle，但是只是常数问题，想尽办法没有解决，最后问deepseek，给了一个神秘的方法：    
只改数组布局   
把原来 dp[x][y][z] 里 位置维在中间 的布局，改成 dp[x][z][y]，让位置维落到最后一维。这样内层循环 l 访问的是 连续内存，cache 命中率高很多，内存大小不变（仍是 ≈93.5MB）。   
规则很简单：原来的 dp[X][Y][Z] 一律写成 dp[X][Z][Y]，其余代码、语法习惯、判断形式全部保持原样。
这样竟然快了一倍，神奇的底层逻辑。  
``` cpp
#include<bits/stdc++.h>
using namespace std;
int dp[210][530][210]={};//第一位表示已经构成了几位，第二位表示后面还剩几块
int n,m,k;
char a[1200],b[210];
bool c[210];
int main()
{
    cin>>n>>m>>k;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int j=1;j<=m;j++)cin>>b[j];
    c[0]=1;
    dp[0][0][k]=1;                      
    for(int i=1;i<=n;i++)//扫一遍a
    {
        int tmp=i%510;
        for(int x=0;x<=m;x++)
        {
            for(int y=0;y<=k;y++)
            {
                dp[x][tmp][y]=dp[x][(i-1)%510][y]+dp[x][tmp][y];   
                if(dp[x][tmp][y]>=1000000007)dp[x][tmp][y]-=1000000007;
            }
        }
        tmp=(i-1)%510;
        for(int j=0;j<=m-1;j++)//遍历第一位
        {
                for(int t=1;t<=m-j;t++)//遍历这一节可能的长度
                {
                    if(b[t+j]!=a[i+t-1])break;
                    for(int l=1;l<=k;l++)//遍历第二位
                    {
                        dp[j+t][(i+t-1)%510][l-1]=dp[j+t][(i+t-1)%510][l-1]+dp[j][tmp][l];
                        if(dp[j+t][(i+t-1)%510][l-1]>1000000007)dp[j+t][(i+t-1)%510][l-1]-=1000000007;
                    }
                }
            
        }
        if(i>=205)
        {
            tmp=(i-205)%510;
            for(int x=0;x<=m;x++)
            {
                for(int y=0;y<=k;y++)
                {
                    dp[x][tmp][y]=0;  
                }
            }
        }
    }
    cout<<dp[m][n%510][0];              
    return 0;
}
```
