### 思路
有一个长度为 $n$ 的字符串，首先发现如果刚开始有一个位置可以删，则字符串可以删到只剩首尾，也就是删 $n-2$ 次，如果首尾相同则只能删 $n-3$ 次。

但是对于形如 $abacbaba$ 的字符串，先手删 $c$ 即可胜利。发现这与正常删 $n-3=5$ 次奇偶性相同，所以情况是包含的。

从总操作次数的奇偶性就可以判断谁胜利，奇数 $First$，偶数 $Second$。

### 时间
$O(L)$ 其中 $L$ 为字符串长度。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
void solve()
{
    string s;
    cin >> s;
    int n = s.length();
    bool ok = false;
    for (int i = 1; i < n - 1; i++)
    {
        if (s[i-1] != s[i+1]) ok = true;
    }
    int ans = (ok ? (s[0] == s[n-1] ? n - 3 : n - 2) : 0);
    cout << (ans & 1 ? "First" : "Second");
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