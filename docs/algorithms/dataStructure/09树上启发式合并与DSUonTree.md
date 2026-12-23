---
title: "树上启发式合并与DSUonTree"
catagory: dataStucture
---

# 树上启发式合并与DSUonTree

如果需要在子树的根统计各个子树信息，可以用树上启发式合并或者 DSUonTree。

## 树上启发式合并

一般用 map 记录子树信息，然后一步步向上合并，合并的时候，考虑 map 的大小，从小的合并入大的。

由于每次合并一定会让小的集合大小翻倍，所以每个点最多被合并 $logn$ 次。由于操作的是 $map$，单次操作复杂度是 $logn$，总复杂度 $O(log^2n)$。

## DSU on Tree

核心思想是求出重儿子后，对每个结点，先统计轻子树并清空，再统计重子树不清空，并入轻儿子统计整个子树。

这样轻儿子每次被合并都会让大小翻倍，每个轻儿子最多被合并 $logn$，如果单次操作 $O(1)$，则总复杂度是 $O(nlogn)$ 的。

```cpp
void add(int k) { // 取决于具体要求
    if (++cnt[k] > mxm)
        mxm = cnt[k], mxk = 1;
    else if (cnt[k] == mxm)
        mxk++;
}
```

第一轮dfs确定dfs序、确定重儿子。

```cpp
void dfs1(int node) {
    L[node] = ++ts, idx[ts] = node;
    for (int nxt : g[node]) {
        dfs1(nxt), sz[node] += sz[nxt];
        if (sz[nxt] > sz[hv[node]]) hv[node] = nxt;
    }
    R[node] = ts;
}
```

第二轮dfs开始处理数据。

由于子树之间数据不能干扰，所以每个子树跑完都应该清空再处理下一个。

因为轻儿子较小，处理和清空都容易，首先处理轻儿子，这样可以保证复杂度。

重儿子处理完后，可以不清空，此时将轻儿子一并算进来，统计当前根这个大子树的信息。

这里利用 dfs 序进行快速区间 add 和 del。

keep 记录当前结点是否是重儿子，重儿子 keep；轻儿子不 keep，结束时需要清空。

```cpp
void dfs2(int node, int keep) {
    for (int nxt : g[node])
        if (nxt != hv[node]) dfs2(nxt, 0);
    if (hv[node]) {
        dfs2(hv[node], 1);
        for (int nxt : g[node])
            if (nxt != hv[node])
                for (int i = L[nxt]; i <= R[nxt]; i++) add(c[idx[i]]);
    }
    add(c[node]);
    sum += ull(mxm ^ node) * (mxk ^ node) % mod9;
    if (!keep) {
        for (int i = L[node]; i <= R[node]; i++) cnt[c[idx[i]]] = 0; // del 操作
        mxm = mxk = 0;
    }
}
```
