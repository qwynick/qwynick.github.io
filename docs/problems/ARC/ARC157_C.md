---
title: "ARC157 C - YY Square"
contest: ARC157
problem: C
url: https://atcoder.jp/contests/arc157/tasks/arc157_c
difficulty: 1802
score: 600
tags:
  - 
thinking: 很快有了想法，但有漏洞
---

# 题目分析

看到平方，很快想到同时记录 $X^2,X,I$ 的系数。

具体推导一下，比如到前一位置时，有 $a$ 条路经是 $b$ 分，有 $c$ 条路径是 $d$ 分，那么当遇到一个新的 `YY` 的时候，应该有 $a$ 条路经是 $b+1$ 分，$c$ 条路经是 $d+1$ 分。
相应地：
- $X^2$ 由 $ab^2+cd^2$ 变为 $a(b+1)^2+c(d+1)^2=ab^2+2ab+a+cd^2+2cd+c=ab^2+cd^2+2(ab+cd)+a+c=X^2+2X+I$
- $X$ 由 $ab+cd$ 变为 $a(b+1)+c(d+1)=X+I$
- $I$ 由 $a+c$ 变为 $a+c=I$

复杂度 $O(N^2)$。

# 解题过程
想到了短的尽量不同色直到必须连同色为止。但是忽略了可能永远不出现同色边，循环不提前终止，导致输出漏了。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii = pair<int, int>;
const int mod = 998244353;
const int N = 2005;
vector<int> g[N];
ll d[N][N], d2[N][N], d1[N][N], d0[N][N];
char s[N][N];
void solve() {
  int n, m;
  cin >> n >> m;
  d0[1][1] = 1;
  for (int i = 1; i <= n; i++) {
    cin >> s[i], copy_backward(s[i], s[i] + m, s[i] + m + 1), s[i][0] = 0;
    for (int j = 1; j <= m; j++) {
      if (i != 1 || j != 1) {
        d2[i][j] = d2[i - 1][j] + d2[i][j - 1];
        d1[i][j] = d1[i - 1][j] + d1[i][j - 1];
        d0[i][j] = d0[i - 1][j] + d0[i][j - 1];
        if (s[i][j] == 'Y' && s[i - 1][j] == 'Y') {
          d2[i][j] += 2 * d1[i - 1][j] + d0[i - 1][j];
          d1[i][j] += d0[i - 1][j];
        }
        if (s[i][j] == 'Y' && s[i][j - 1] == 'Y') {
          d2[i][j] += 2 * d1[i][j - 1] + d0[i][j - 1];
          d1[i][j] += d0[i][j - 1];
        }
        d2[i][j] %= mod;
        d1[i][j] %= mod;
        d0[i][j] %= mod;
      }
    }
  }
  cout << d2[n][m];
}
int main() {
  cin.tie(0)->sync_with_stdio(0);
  solve();
  return 0;
}
```
