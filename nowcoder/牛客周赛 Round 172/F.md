### 思路
需要注意到起点变化后，哪些盒子归位，等价于把原来归位的盒子集合，跟着前 $i$ 次交换一起移动。

比如有交换操作 $(2,3),(1,2),(1,3)$，交换的是下标，原序列 $1,2,3$，所有操作完成后变成 $2,1,3$，此时改变起点， 使 $k=2$，原序列变成 $1,3,2$，在完成的基础上做第一次操作，变成 $2,3,1$， $3$ 在同一个位置上，这个位置上的值可以计入答案。

所以可以维护两个数组 $pre$ 和 $cur$，先从 $k=1$ 开始进行一次完整的交换得到 $cur$，枚举起点，如果要交换的两个索引位置上的数相同，减去贡献，交换后数字相同，加上贡献，答案是所有情况的最大值。

### 时间
$O(n+m)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    int n, m;
    cin >> n >> m;
    vector<ll>w(n + 1);
    vector<int>pre(n + 1), cur(n + 1);
    for (int i = 1; i <= n; i++)
    {
        cin >> w[i];
        pre[i] = cur[i] = i;
    }
    vector<pair<int, int> >op(m + 1);
    for (int i = 1, u, v; i <= m; i++)
    {
        cin >> u >> v;
        op[i] = {u, v};
        swap(cur[u], cur[v]);
    }
    ll ans = 0;
    for (int i = 1; i <= n; i++)
    {
        if (pre[i] == cur[i]) ans += w[i];
    }
    ll res = ans;
    for (int i = 1; i <= m; i++)
    {
        auto [u, v] = op[i];
        if (pre[u] == cur[u]) res -= w[u];
        if (pre[v] == cur[v]) res -= w[v];
        swap(pre[u], pre[v]);
        swap(cur[u], cur[v]);
        if (pre[u] == cur[u]) res += w[u];
        if (pre[v] == cur[v]) res += w[v];
        ans = max(ans, res);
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