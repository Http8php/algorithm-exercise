### 思路
由于保证一定是正方形，只需要两个点就可以知道边长。

### 时间
$O(1)$

```cpp
#include <bits/stdc++.h>
using namespace std;
void solve()
{
    vector<pair<int, int> >a;
    for (int i = 0, x, y; i < 4; i++)
    {
        cin >> x >> y;
        a.push_back({x, y});
    }
    auto [x1, y1] = a[0];
    auto [x2, y2] = a[1];
    int ans = max(abs(x1 - x2), abs(y1 - y2));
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