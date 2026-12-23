---
title: "Splay"
catagory: dataStucture
---

# Splay

Splay 通过将最近查询点拉到特定位置实现均摊 $O(\log n)$。

核心是旋转操作和 Splay 操作。难点是想清楚旋转方式。

代码以洛谷 3391 为例。splay 加入了 MIN 和 MAX 两个哨兵，计数会有 +1。

结构体设置：

```cpp
struct Node {
    int s[2], p, v, cnt, size;
    bool flag;
} seg[N];
```

判断是否右节点：

`0` 是左节点，`1` 是右节点。自己是否等于父节点的右孩子。

```cpp
int which(int node) { return node == seg[seg[node].p].s[1]; }
```

对 $x$ 进行向上旋转操作，考虑 $y$ 是父节点，$z$ 是爷节点：
- 如果爷节点存在，把 $x$ 挂到 $z$ 上。挂的方向取决于 $y$ 在 $z$ 的哪侧。
- 把 $x$ 的一棵子树挂到 $y$ 上。挂的方向同 $x$ 在 $y$ 的方向，挂的子树是另一侧的那棵。
- 把 $y$ 挂到 $x$ 上。

```cpp
void rotate(int x) {
    int y = seg[x].p, z = seg[y].p, r = which(x);
    if (z) seg[z].s[which(y)] = x;
    seg[x].p = z;
    seg[y].s[r] = seg[x].s[r ^ 1];
    if (seg[y].s[r]) seg[seg[y].s[r]].p = y;
    seg[x].s[r ^ 1] = y, seg[y].p = x;
    pushup(y), pushup(x);
}
```

splay，把 $x$ 转到 $des$ 的下方：
- 只要 $x$ 的父节点不是 $des$，就需要向上。
- 如果 $x$ 的父节点的父节点不是 $des$，那么需要向上两次：如果 $x,y$ 是一个方向，转 $y$，否则转 $x$。
- 再转一次 $x$。

```cpp
void splay(int x, int des) {
    while (seg[x].p != des) {
        int y = seg[x].p;
        if (seg[y].p != des) rotate(which(x) == which(y) ? y : x);
        rotate(x);
    }
    if (!des) root = x;
}
```

插入一个数 $key$：
- 访问到 $x$，起父节点为 $pa$。
- 不断向下找 $x$，直到找到或者空。
- 如果存在，计数 $+1$；如果不存在，新建一个节点，左右根据大小关系定。
- 将 $x$ 进行 splay。

```cpp
void ins(int val) {
    int pa = 0, x = root;
    while (x && seg[x].v != val) {
        pa = x;
        x = seg[x].s[val > seg[x].v];
    }
    if (x)
        seg[x].cnt++;
    else {
        x = ++tot;
        seg[pa].s[val > seg[pa].v] = x;
        seg[x].p = pa;
        seg[x].cnt = 1;
        seg[x].v = val;
    }
    splay(x, 0);
}
```

各种操作前都需要 pushdown 一下，更新子树信息：

```cpp
void pushdown(int x) {
    if (seg[x].flag) {
        swap(seg[x].s[0], seg[x].s[1]);
        seg[seg[x].s[0]].flag ^= 1, seg[seg[x].s[1]].flag ^= 1;
        seg[x].flag = false;
    }
}
```

各种操作后都需要 pushup 一下，汇总子树信息：

```cpp
void pushup(int x) { seg[x].size = seg[x].cnt + seg[seg[x].s[0]].size + seg[seg[x].s[1]].size; }
```

后面部分，3391 并不需要，但是3369需要。

删除一个数 key：
- 找到 key 的前驱和后继，前驱转到根，后继转到前驱下方，此时后继的左子树就是 key。
- 将 key 节点 cnt-1，如果归零，就直接删掉。
- 将操作的点进行 splay

```cpp
void del(int val) {
    int pre = get_pre(val), suf = get_suf(val);
    splay(pre, 0);
    splay(suf, pre);
    int x = seg[suf].s[0];
    if (seg[x].cnt > 1) {
        seg[x].cnt--;
        splay(x, 0);
    } else
        seg[suf].s[0] = 0, splay(suf, 0);
}
```

查找一个 key 的节点：
- 如果当前结点不等于 key，需要继续找。
- 如果 key>当前节点值，走向右侧，否则走向左侧。
- 如果没找到，x 是最接近 key 的节点（可能大也可能小）。
- 定位到节点后，splay 到根，保证均摊。

```cpp
void find(int key) {
    int x = root;
    while (seg[x].s[key > seg[x].v] && seg[x].v != key) x = seg[x].s[key > seg[x].v];
    splay(x, 0);
}
```

获取 key 的排名：
- 把 key 转到根，检查左侧的个数。

```cpp
int get_rk(int val) {
    find(val);
    return seg[seg[root].s[0]].cnts;
}
```

获取某个排名 rank 的节点：检查左子树的 size：
- 如果 $size>=rank$，检查左子树。
- 如果 $size+cnt>=rank$，那么根就是结果。
- 如果 $size+cnt<rank$，检查右子树，$rank-=size+cnt$。

```cpp
int get_node(int rk) {
    int x = root;
    while (1) {
        pushdown(x);
        int szl = seg[seg[x].s[0]].size;
        if (szl >= rk)
            x = seg[x].s[0];
        else if (szl + seg[x].cnt >= rk)
            break;
        else
            rk -= szl + seg[x].cnt, x = seg[x].s[1];
    }
    splay(x, 0);
    return x;
}
```

获取某个 key 的前驱：
- 把 key 转到根，如果根小于 key，那么就是结果了（key 不存在，这是最接近的了）。
- 否则先左一步，再一直向右。

```cpp
int get_pre(int key) {
    find(key);
    int x = root;
    if (seg[x].v < key) return x;
    x = seg[x].s[0];
    while (seg[x].s[1]) x = seg[x].s[1];
    return x;
}
```

获取某个 key 的后继：
- 把 key 转到根，如果根大于 key，那么就是结果了（key 不存在，这是最接近的了）。
- 否则先右一步，再一直向左。

```cpp
int get_suf(int key) {
    find(key);
    int x = root;
    if (seg[x].v > key) return x;
    x = seg[x].s[1];
    while (seg[x].s[0]) x = seg[x].s[0];
    return x;
}
```

所有的操作的均摊复杂度为 $O(\log n)$。