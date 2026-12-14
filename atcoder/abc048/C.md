### 标签
贪心

### 思路
相邻两个位置的糖果数量不超过 $x$，如果超过了，优先减去 $2\le i\le n-1$ 位置上的糖果一定更优。

所以遍历时从 $2$ 开始，如果 $a_i+a_{i-1}>x$，先在 $a_i$ 上减，总数仍超过则在 $a_{i-1}$ 上减。

### 时间
$O(n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    int n;
    ll x;
    cin >> n >> x;
    vector<ll>a(n + 1);
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    ll ans = 0;
    for (int i = 2; i <= n; i++)
    {
        ll d = a[i] + a[i-1] - x;
        if (d > 0)
        {
            ans += d;
            if (d <= a[i]) a[i] -= d;
            else
            {
                a[i-1] -= d - a[i];
                a[i] = 0;
            }
        }
    }
    cout << ans;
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