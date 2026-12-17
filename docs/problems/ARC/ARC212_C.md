---
title: "ARC212 C - ABS Ball"
contest: ARC212
problem: C
url: https://atcoder.jp/contests/arc212/tasks/arc212_c
difficulty: 1825
score: 600
tags:
  - 组合数学
  - 特殊trick
thinking: 没什么想法，完整看了题解
---

# 题目分析

先考虑没有抵消的情况，即将 $p$ 个球分配到 $m$ 个盒子的乘积数。

即满足 $p = \sum c_i$ 情况下，求 $\sum_{c_1+c_2+...+c_m=p} \prod c_1c_2...c_m$。至于多出来的 $n-p$ 个，成对分配给某些盒子即可。

关键就是求给定 $p$ 的情况下的乘积之和。

这个问题可以转化为，从 $m$ 个各有 $c_1,c_2,...,c_m$ 个球，合计 $p$ 个球的 $m$ 个盒子中各选一个球的方案数。

这个问题直接从更高的角度，用插板法一次求出所有的分配方案即可。

可以这样思考，对第 $i$ 个盒子，选择其中某一个后，其左侧有 $a_i$ 个，其右侧有 $b_i$ 个，个数可以为 $0$。这样我们为 $m$ 组抽掉 $m$ 个后，还剩余 $p-m$ 个，剩下的需要分配到 $2m-1$ 组，方案数即为 $\binom{p-m+2m-1}{2m-1}=\binom{p+m-1}{2m-1}$。

额外的 $\frac{n-p}{2}$ 对分配给 $m$ 个盒子的方案即为插板法 $\binom{\frac{n-p}{2}+m-1}{m-1}$。

结果即为 $\sum_p \binom{\frac{n-p}{2}+m-1}{m-1}\binom{p+m-1}{2m-1}$，显然 $p$ 与 $n$ 同奇偶性。

复杂度 $O(N)$。

# 解题过程
没什么想法，学到了把和相等的乘积转方案数这一技巧。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii = pair<int, int>;
const int mod = 998244353;
const int N = 20000005;
ll fac[N], ifac[N];
ll qp(ll x, int n) {
  ll ret = 1;
  while (n) {
    if (n & 1) ret = ret * x % mod;
    x = x * x % mod;
    n >>= 1;
  }
  return ret;
}
ll C(int a, int b) { return fac[a] * ifac[b] % mod * ifac[a - b] % mod; }
void solve() {
  int n, m;
  cin >> n >> m, fac[0] = 1;
  for (int i = 1; i <= n + m; i++) fac[i] = fac[i - 1] * i % mod;
  ifac[n + m] = qp(fac[n + m], mod - 2);
  for (int i = n + m; i > 0; i--) ifac[i - 1] = ifac[i] * i % mod;
  ll ans = 0;
  for (int i = n; i >= m; i -= 2) ans += C(m + (n - i) / 2 - 1, m - 1) * C(m + i - 1, 2 * m - 1) % mod;
  cout << ans % mod * qp(2, m) % mod;
}
int main() {
  cin.tie(0)->sync_with_stdio(0);
  solve();
  return 0;
}
```
