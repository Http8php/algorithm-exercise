### 标签
动态规划，前缀和

### 思路
只要一段内所有同种字符出现的次数 $>1$，就可以在这个字符后分一段，要划分成最多段，考虑动态规划。

设 $dp[i]$ 为前 $i$ 个字符最多划出几段，由于 $n\le 5*10^3$，可以 $O(n^2)$ 地找前面所有合法的断点，设前面的断点为 $j$，只要所有字符在 $[j+1,i]$ 段的出现次数都 $>1$，就可以进行转移 `dp[i]=max(dp[i],dp[j]+1)`，判断出现次数用前缀和维护。

### 时间
$O(26n^2)$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    int n;
    string s;
    cin >> n >> s;
    s = " " + s;
    vector<vector<int> >sum(26, vector<int>(n + 1));
    for (int i = 1; i <= n; i++)
    {
        sum[s[i]-'a'][i]++;
    }
    for (int i = 0; i < 26; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            sum[i][j] += sum[i][j-1];
        }
        if (sum[i][n] == 1)
        {
            cout << -1;
            return;
        }
    }
    vector<int>p, dp(n + 1);
    for (int i = 1; i <= n; i++)
    {
        bool ok = true;
        for (int j = 0; j < 26; j++)
        {
            if (sum[j][i] == 1) ok = false;
        }
        for (int v : p)
        {
            bool ok1 = true;
            for (int j = 0; j < 26; j++)
            {
                if (sum[j][i] - sum[j][v] == 1) ok1 = false;
            }
            if (ok1) dp[i] = max(dp[i], dp[v] + 1);
        }
        if (ok)
        {
            dp[i] = max(dp[i], 1);
            p.push_back(i);
        }
    }
    cout << dp[n];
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