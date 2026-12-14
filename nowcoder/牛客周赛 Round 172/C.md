### 标签
分类讨论

### 思路
由于只能改两个值，影响最多两行两列的区域，所以 $1$ 出现次数为奇数的行数不能超过 $2$，列数也是一样。

统计出 $1$ 为奇数的行数 $c1$ 和列数 $c2$，进行分类讨论：
- $c1=2,c2=2$，交点有四个，要选对角，只有两种情况
- $c1=2,c2=0$，每一列选需要改的行，$m$ 种情况
- $c1=0,c2=2$，每一行选需要改的列，$n$ 种情况
- 其他情况无解

### 时间
$O(nm)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 1010;
char a[N][N];
void solve()
{
    int n, m;
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            cin >> a[i][j];
        }
    }
    int c1 = 0, c2 = 0;
    for (int i = 1; i <= n; i++)
    {
        int cnt = 0;
        for (int j = 1; j <= m; j++)
        {
            if (a[i][j] == '1') cnt++;
        }
        if (cnt & 1) c1++;
    }
    for (int i = 1; i <= m; i++)
    {
        int cnt = 0;
        for (int j = 1; j <= n; j++)
        {
            if (a[j][i] == '1') cnt++;
        }
        if (cnt & 1) c2++;
    }
    if (c1 == 2 && c2 == 2) cout << 2;
    else if (c1 == 0 && c2 == 2) cout << n;
    else if (c1 == 2 && c2 == 0) cout << m;
    else cout << 0;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int t = 1;
    //cin >> t;
    while (t--)
    {
        solve();
    }
    return 0;
}
```