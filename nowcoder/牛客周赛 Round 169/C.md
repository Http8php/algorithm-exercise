### 思路
只有形如 $2^a3^b$ 的数会改变状态，而这些数的总操作数为 $$\sum_{a=0,b=0}^{a=\infty,b=\infty}\frac{n}{2^a3^b}=n\sum_{a=0}^{a=\infty}\frac{1}{2^a}\sum_{b=0}^{b=\infty}\frac{1}{3^b}=n\frac{1}{1-\frac{1}{2}}\frac{1}{1-\frac{1}{3}}=3n$$

由于 $n<=2\times 10^5$，可以在 $log$ 级别的时间内剔除 $x$ 中的 $2,3$ 因子，剔除后 $x=1$ 就暴力遍历改变灯的状态。

### 时间
$O(nlogn)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    int n;
    cin >> n;
    vector<int>ans(n + 1, 1);
    for (int i = 2; i <= n; i++)
    {
        int x = i;
        while (x % 2 == 0) x /= 2;
        while (x % 3 == 0) x /= 3;
        if (x == 1)
        {
            for (int j = i; j <= n; j += i) ans[j] ^= 1;
        }
    }
    int res = 0;
    for (int i = 1; i <= n; i++)
    {
        if (ans[i]) res++;
    }
    cout << res << '\n';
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