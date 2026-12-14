### 思路
由于相邻的数为 $2$ 倍关系，且 $x$ 在 $a,b$ 中间，所以候选值只有 $\set{\frac{a}{2},2a,\frac{b}{2},2b}$ 这四个，并且要保证 $\frac{a}{2},\frac{b}{2}$ 是整数。枚举并检查是否满足条件。

### 时间
$O(szlogsz)$ $sz$ 为候选值集合大小

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    int a, b;
    cin >> a >> b;
    set<int>s;
    s.insert(a * 2);
    if ((a & 1) == 0) s.insert(a / 2);
    s.insert(b * 2);
    if ((b & 1) == 0) s.insert(b / 2);
    int ans = 0;
    for (int v : s)
    {
        if (min(a, v) * 2 == max(a, v) && min(b, v) * 2 == max(b, v)) ans++;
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