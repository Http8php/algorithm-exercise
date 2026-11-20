### 标签
$bfs$

### 思路
由于题目的限制，图中 $*$ 的数量就是路径长度 $cnt$，且刚好一圈，难点在于如何确定顺时针方向。

方法是找到左上角的任意一个点作为起点，在 $bfs$ 第一步往右走，记录每个点的 $dis[x][y]$。答案就是 $ans=dis[x_2][y_2]-dis[x_1][y_1]$，如果 $dis[x_1][y_1]>dis[x_2][y_2]$，说明答案为另一半 $cnt-ans$。

### 时间
$O(nm)$

```cpp
#include <bits/stdc++.h>
using namespace std;
int dx[] = {-1, 1, 0, 0};
int dy[] = {0, 0, -1, 1};
void solve()
{
    int n, m;
    cin >> n >> m;
    vector<vector<char> >a(n + 1, vector<char>(m + 1));
    int cnt = 0, mn = n + m, x = 0, y = 0;
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            cin >> a[i][j];
            if (a[i][j] == '*')
            {
                cnt++;
                if (i + j < mn)
                {
                    mn = i + j;
                    x = i, y = j;
                }
            }
        }
    }
    int x1, y1, x2, y2;
    cin >> x1 >> y1 >> x2 >> y2;
    queue<pair<int, int> >q;
    q.push({x, y});
    vector<vector<int> >vis(n + 1, vector<int>(m + 1));
    vector<vector<int> >dis(n + 1, vector<int>(m + 1));
    vis[x][y] = 1;
    while (!q.empty())
    {
        auto [u, v] = q.front();
        q.pop();
        if (u == x && v == y)
        {
            int nu = u;
            int nv = v + 1;
            vis[nu][nv] = 1;
            dis[nu][nv] = dis[u][v] + 1;
            q.push({nu, nv});
        }
        else
        {
            for (int k = 0; k < 4; k++)
            {
                int nu = u + dx[k];
                int nv = v + dy[k];
                if (nu < 1 || nu > n || nv < 1 || nv > m) continue;
                if (vis[nu][nv] || a[nu][nv] == '.') continue;
                vis[nu][nv] = 1;
                dis[nu][nv] = dis[u][v] + 1;
                q.push({nu, nv});
            }
        }
    }
    int ans = abs(dis[x1][y1] - dis[x2][y2]);
    if (dis[x1][y1] > dis[x2][y2]) ans = cnt - ans;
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