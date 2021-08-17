## 动态规划的转移方程
**最长回文序列**
```
                if(s.charAt(i)== s.charAt(j)){
                    f[i][j] = f[i+1][j-1] + 2;
                }else{
                    f[i][j] = Math.max(f[i+1][j],f[i][j-1]);
                }



