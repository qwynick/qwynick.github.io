---
title: "FHQTreap"
catagory: dataStucture
---

# FHQTreap

FHQTreap 通过线段树合并分裂来实现各种查询。

随机权重在合并两棵子树时确定谁是父，谁是子。避免了旋转平衡操作。

核心是分裂和合并操作。难点是想清楚分裂的时候两边虚位以待的父节点，及递归时的变化。

在数据随机时，树的高度为 $O(\log n)$ 级别，因此分裂合并都是 $O(\log n)$ 的。

代码以洛谷 3369 为例。

结构体设置：

```cpp
struct Node {
    int l, r, key, wt, sz;
} tr[N];
```


创建节点：

左右子节点为空，设置关键字和随机权重，结点大小。

```cpp
int creat(int key) {
    tr[++tot] = {0, 0, key, (int)rd(), 1};
    return tot;
}
```

合并两棵子树 $x,y$：（前提，$x$ 之中的所有结点的关键字都小于 $y$ 中所有结点的关键字）
- 如果有一边是空树，结束。
- 如果 $x$ 权重较小，$x$ 作为父节点，将 $y$ 挂在 $x$ 的右子树位置。当然 $y$ 需要和 $x$ 原本的右子树合并。
- 如果 $y$ 权重较小，$y$ 作为父节点，将 $x$ 挂在 $y$ 的左子树位置。当然 $x$ 需要和 $y$ 原本的左子树合并。

```cpp
int merge(int x, int y) {
    if (!x || !y) return x + y;
    if (tr[x].wt < tr[y].wt) {
        pushdown(x);
        tr[x].r = merge(tr[x].r, y);
        pushup(x);
        return x;
    } else {
        pushdown(y);
        tr[y].l = merge(x, tr[y].l);
        pushup(y);
        return y;
    }
}
```

插入一个数 key：
- 以 key 为基准将树分为两部分，左侧树 $x \le key$，右侧树 $z>key$。
- 新建一个节点 $y$。
- 将 $x,y,z$ 合并得到新树。

```cpp
void ins(int key) {
    split(root, key, x, z);
    y = creat(key);
    root = merge(merge(x, y), z);
}
```


各种操作后都需要 pushup 一下，汇总子树信息：

```cpp
void pushup(int node) { tr[node].sz = tr[tr[node].l].sz + tr[tr[node].r].sz + 1; }
```

分裂 node 的子树，基准为 key，左树右悬空结点为 $x$，右树左悬空结点为 $y$：
- 如果节点 node 为空，结束。
- 如果当前结点值 $\le key$，该节点划到左侧，并且该结点的左子树都 $\le key$，所以递归处理右子树。
- 如果当前结点值 $>key$，该节点划到右侧，并且该结点的右子树都 $>key$，所以递归处理左子树。
最终效果：以 $key$ 为基准把树剖开了，左侧树全部 $\le key$，右侧树全部 $>key$。

```cpp
void split(int node, int key, int& x, int& y) {
    if (!node) {
        x = y = 0;
        return;
    } else if (tr[node].key <= key) {
        x = node;
        split(tr[node].r, key, tr[node].r, y);

    } else {
        y = node;
        split(tr[node].l, key, x, tr[node].l);
    }
    pushup(node);
}
```

删除一个数 key：
- 以 $key-1$ 为基准将树分为两部分左侧树 $x<key,y \ge key$；再将 $y$ 树分为两部分，$y=key,z>key$。
- 合并 $y$ 的左右子树将 $y$ 根删掉。
- 合并 $x,y,z$ 得到新树。当然如果需要删除全部 $y$，直接合并 $x,z$ 即可。

```cpp
void del(int key) {
    split(root, key - 1, x, y);
    split(y, key, y, z);
    y = merge(tr[y].l, tr[y].r);
    root = merge(merge(x, y), z);
}
```

获取 key 的排名：
- 以 $key-1$ 为基准，将树分为两部分，$x<key,y \ge key$。
- 结果就是左侧树 $x$ 的大小 $+1$。
- 将树合并还原。

```cpp
int getrank(int key) {
    int x, y;
    split(root, key - 1, x, y);
    int ret = tr[x].sz + 1;
    root = merge(x, y);
    return ret;
}
```

获取某个排名 rank 的节点：检查左子树的 size：
- 如果 $size+1=rank$，那么根就是结果。
- 如果 $size>=rank$，结点属于左子树，检查左子树。
- 如果 $size<rank$，结点属于右子树，检查右子树，更新 $rank-=size+1$。

```cpp
int getnode(int rk) {
    int node = root;
    while (node) {
        if (tr[tr[node].l].sz + 1 == rk)
            return node;
        else if (tr[tr[node].l].sz >= rk)
            node = tr[node].l;
        else {
            rk -= tr[tr[node].l].sz + 1;
            node = tr[node].r;
        }
    }
    return node;
}
```

获取某个 key 的前驱：
- 按 $key-1$ 分裂两棵树
- 左侧树中最大的即为 $key$ 的前驱。
- 将树合并还原

```cpp
int pre(int key) {
    split(root, key - 1, x, y);
    int node = x;
    while (tr[node].r) node = tr[node].r;
    root = merge(x, y);
    return node;
}
```

获取某个 key 的后继：
- 按 $key$ 分裂两棵树
- 右侧树中最小的即为 $key$ 的后继。
- 将树合并还原

```cpp
int suf(int key) {
    split(root, key, x, y);
    int node = y;
    while (tr[node].l) node = tr[node].l;
    root = merge(x, y);
    return node;
}
```


3391 的分裂不一样，并且需要懒标记。

结构体设置：

```cpp
struct Node {
    int l, r, key, wt, sz, rev;
} tr[N];
```

创建节点：

左右子节点为空，设置关键字和随机权重，结点大小。

```cpp
int creat(int key) {
    tr[++tot] = {0, 0, key, (int)rd(), 1, 0};
    return tot;
}
```

各种操作前都需要pushdown一下，更新子树信息：

```cpp
void pushdown(int node) {
    if (!tr[node].rev) return;
    swap(tr[node].l, tr[node].r);
    tr[tr[node].l].rev ^= 1, tr[tr[node].r].rev ^= 1;
    tr[node].rev = 0;
}
```

本题的操作是对中间段翻转，所以需要将整棵树分为三段，左右侧不动，中间打懒标记。

分裂的依据是所需树的大小。

分裂 node 的子树，需要左子树大小为sz，左侧悬空父节点为 $x$，右侧悬空父节点为 $y$：
- 如果节点 node 为空，结束。
- 如果当前结点左子树小于 $sz$，先把该节点划到左侧，递归处理右子树（左子树全部划归左侧）。需要从右子树中再划出一部分给左边。
- 如果当前结点左子树大于等于 $sz$，先把该节点划到右侧，递归处理左子树。需要从左子树中划出一部分给左边。
最终效果：左侧树大小等于 $sz$。

```cpp
void split(int node, int sz, int& x, int& y) {
    if (!node)
        x = y = 0;
    else {
        pushdown(node);
        if (tr[tr[node].l].sz < sz) {
            x = node;
            split(tr[node].r, sz - tr[tr[node].l].sz - 1, tr[node].r, y);
        } else {
            y = node;
            split(tr[node].l, sz, x, tr[node].l);
        }
        pushup(node);
    }
}
```
