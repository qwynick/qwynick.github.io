---
title: "ARC166 C - LU / RD Marking"
contest: ARC166
problem: C
url: https://atcoder.jp/contests/arc166/tasks/arc166_c
difficulty: 1813
score: 600
tags:
  - 
thinking: 瞄了一下题解
---

# 题目分析

想到了一个点和右侧下侧有冲突，思路走向了容斥。没有想到直接沿斜线剖开，瞄了题解后瞬间会了。

其实同一框架下会冲突的边构成一条右上到左下折线。不同折线间的可行方案相乘即可。

折现和一排点其实没区别，就是不能连选，做一个 `DP` 即可。

接下来就是观察折线的长度，
- 对于对称的情形，比如 $3 \times 3$，折线就是 $1,3,5,5,3,1$。
- 对于非对称的情形，比如 $2 \times 3$，折线就是 $1,3,4,3,1$。
- 对于非对称的情形，比如 $1 \times 4$，折线就是 $1,2,2,2,1$。

也可以分析法验证一下中间部分是 $2n$。

假定 $n<m$，总结一下就是 $1,3,...2n-1...2n...2n-1,...,3,1$。
其中，$2n$ 的个数等于 $m-n$。

由于需要快速查询，可以把双阶乘预处理出来，这样查询时就只需要处理中间段的快速幂即可。

`DP` 复杂度 $O(N)$，查询时需要快速幂 $O(logN)$，总体复杂度 $O(N+TlogN)$。

# 解题过程
瞄了题解的拆分后就马上会了。但是一开始相错方向了。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii = pair<int, int>;
const int mod = 998244353;
const int N = 2000005;
int dp[N][2];
ll pd[N];
ll qp(ll x, int n) {
  ll ret = 1;
  while (n) {
    if (n & 1) ret = ret * x % mod;
    x = x * x % mod;
    n >>= 1;
  }
  return ret;
}
int add(int a, int b) { return a + b >= mod ? a + b - mod : a + b; }
void solve() {
  int n, m;
  cin >> n >> m;
  if (n > m) swap(n, m);
  int k = n * 2 - 1;
  ll ans = pd[k] * pd[k] % mod;
  cout << ans * qp(dp[2 * n][0] + dp[2 * n][1], m - n) % mod << '\n';
}
int main() {
  cin.tie(0)->sync_with_stdio(0);
  dp[1][0] = dp[1][1] = 1;
  for (int i = 2; i <= 2000000; i++) {
    dp[i][0] = add(dp[i - 1][1], dp[i - 1][0]);
    dp[i][1] = dp[i - 1][0];
  }
  pd[1] = 2;
  for (int i = 3; i < 2000000; i += 2) pd[i] = pd[i - 2] * (dp[i][0] + dp[i][1]) % mod;
  int t;
  cin >> t;
  while (t--) solve();
  return 0;
}
```
