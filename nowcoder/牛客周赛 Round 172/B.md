### 思路
两个数乘积为奇数当且仅当两个数都是奇数，而对于一个数，只要个位是奇数，这个数就是奇数。

右边的数始终是字符串的最后一位，如果这一位是偶数，说明没有方案。遍历时，看当前位是不是奇数，如果是奇数，答案加一。

### 时间
$O(n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    string s;
    cin >> s;
    int n = s.length();
    int ans = 0, c2 = s[n-1];
    if ((c2 & 1) == 0)
    {
        cout << 0;
        return;
    }
    for (int i = 0; i < n - 1; i++)
    {
        int c1 = s[i] - '0';
        if (c1 & 1) ans++;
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