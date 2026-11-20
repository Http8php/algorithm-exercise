### 标签
树形 $dp$

### 思路
给 $u-v$ 连边形成长度为 $3$ 的倍数的环，等价于原先的边长度 $dis+1\equiv 0\pmod 3$，设 $fa$ 为 $u,v$ 的 $LCA$，原先的边长为 $u-fa$ 距离加 $fa-v$ 距离。

设 $dp[u][i]$ 为以 $u$ 为根的子树中离 $u$ 的距离余数为 $i$ 的点个数，初始只有一个点，$dp[u][0]=1$。当 $v$ 变到 $u$ 节点后，所有点距离 $+1$，余数为 $0$ 的点变成余数为 $1$ 的，$1$ 变成 $2$，以此类推。

统计答案时，$u-v$ 的 $dis$ 要是 $2$ 的组合，即 $\set{0,2},\set{2,0},\set{1,1}$，有统计方程 $$ans+=dp[u][0]*dp[v][1]+dp[u][1]*dp[v][0]+dp[u][2]*dp[v][2]$$

注意要先统计答案再转移，否则会重复计数。

### 时间
$O(n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 2e5 + 10;
ll ans, dp[N][3];
vector<vector<int> >g(N);
void dfs(int u, int fa)
{
    dp[u][0] = 1;
    for (int v : g[u])
    {
        if (v == fa) continue;
        dfs(v, u);
        ll c1 = dp[v][0];
        ll c2 = dp[v][1];
        ll c0 = dp[v][2];
        ans += c0 * dp[u][2] + c1 * dp[u][1] + c2 * dp[u][0];
        dp[u][0] += c0;
        dp[u][1] += c1;
        dp[u][2] += c2;
    }
}
void solve()
{
    int n;
    cin >> n;
    for (int i = 0, u, v; i < n - 1; i++)
    {
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1, 0);
    cout << ans << '\n';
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