### 思路
把压缩后的字符串每个字符放入 $map$，输出出现次数最多的字符即可。

### 时间
$O(nlogn)$

```cpp
#include <bits/stdc++.h>
using namespace std;
void solve()
{
    int n;
    string s;
    cin >> n >> s;
    map<char, int>mp;
    int len = 1;
    char pre = s[0];
    for (int i = 1; i < n; i++)
    {
        if (s[i] == pre) len++;
        else
        {
            string t = to_string(len);
            for (char c : t)
            {
                mp[c]++;
            }
            mp[pre]++;
            len = 1;
        }
        pre = s[i];
    }
    string t = to_string(len);
    for (char c : t)
    {
        mp[c]++;
    }
    mp[pre]++;
    int mx = 0;
    for (auto [v, c] : mp)
    {
        mx = max(mx, c);
    }
    for (auto [v, c] : mp)
    {
        if (c == mx) cout << v << " ";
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