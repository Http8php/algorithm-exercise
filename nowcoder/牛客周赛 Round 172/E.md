### 标签
并查集，启发式合并

### 思路
由于图无自环和重边，所以环的大小一定 $\ge 3$，模拟加边过程，连通块的数量会逐渐减少，出现环时，一定是在同一个连通块内加了一条边。维护连通块用并查集， $f[i]$ 记录 $i$ 的双亲。

所以当一个连通块内出现环时，就可以把这个连通块内未记录答案的点记录为当前加的边的编号。我们需要一个 `vector<set<int> >g` 来记录双亲为 $p$ 且还未记录答案的点，`vector<int>vis` 来记录这个连通块已经记录答案了。初始 $g[i]=\set{i}$，设 $f1$ 为 $u$ 的双亲， $f2$ 为 $v$ 的双亲，加的编号未 $i$ 的边 $(u,v)$ 有几种情况：

- `f[u]==f[v]`，把 $g[f[u]]$ 内的点答案设为 $i$。
- `vis[u]&&vis[v]`，说明两个连通块都有简单环，不用操作。
- `vis[u]&&!vis[v]`，说明 $u$ 所在的连通块有简单环，把 $v$ 所在连通块内的点答案设为 $i$。
- `!vis[u]&&vis[v]`，同理，把 $u$ 所在连通块内的点答案设为 $i$。
- `!vis[u]&&!vis[v]`，说明两个连通块都没有简单环，需要合并两个连通块内的点，此时可以启发式合并，即把小的连通块放入大的连通块内，每个元素最多移动 $logn$ 次。

最后合并双亲，`f[v]=u`，对每条边都这样处理。

### 时间
$O(n + mlogn)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 2e5 + 10;
int n, m, f[N];
int find(int x)
{
    if (x == f[x]) return x;
    return f[x] = find(f[x]);
}
void join(int c1, int c2)
{
    int f1 = find(c1), f2 = find(c2);
    if (f1 != f2) f[f1] = f2;
}
void solve()
{
    cin >> n >> m;
    vector<int>ans(n + 1, -1), vis(n + 1);
    vector<set<int> >g(n + 1);
    for (int i = 1; i <= n; i++)
    {
        f[i] = i;
        g[i].insert(i);
    }
    for (int i = 1, u, v; i <= m; i++)
    {
        cin >> u >> v;
        int fu = find(u), fv = find(v);
        if (fu == fv)
        {
            if (!vis[fu])
            {
                vis[fu] = 1;
                for (int x : g[fu])
                {
                    ans[x] = i;
                }
                g[fu].clear();
            }
        }
        else
        {
            if (g[fu].size() < g[fv].size()) swap(fu, fv);
            if (!vis[fu] && vis[fv])
            {
                for (int x : g[fu])
                {
                    ans[x] = i;
                }
                g[fu].clear();
                vis[fu] = 1;
            }
            else if (vis[fu] && !vis[fv])
            {
                for (int x : g[fv])
                {
                    ans[x] = i;
                }
                g[fv].clear();
                vis[fv] = 1;
            }
            else if (!vis[fu] && !vis[fv])
            {
                for (int x : g[fv])
                {
                    g[fu].insert(x);
                }
                g[fv].clear();
            }
            join(fv, fu);
        }
    }
    for (int i = 1; i <= n; i++)
    {
        cout << ans[i] << " ";
    }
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