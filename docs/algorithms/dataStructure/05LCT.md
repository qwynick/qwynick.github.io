---
title: "LCT"
catagory: dataStucture
---

# LCT

动态树相对于树链剖分来说，可以多处理树的连接和断开。

总体思想，运用 splay 维护辅助树，间接维护原树的信息。

每个 splay 保存了一条从上到下的实链的节点，splay 的中序遍历就是这条实链上的点浅到深的顺序。

splay 之间通过虚边连接。

动态树的 splay 与普通的有些许差异。

**简单的部分：**

结构体与宏设置：

$s$ 记录左右儿子的编号，$p$ 记录各顶点父节点（如果该点是某个 splay 的根，则记录的是该链条最浅的点的父节点），$v$ 记录当前节点值，$sum$ 记录子树值， $flag$ 懒标记。

```cpp
struct Node {
    int s[2], p, v, sum, flag;
} tr[N];
#define ls(x) tr[x].s[0]
#define rs(x) tr[x].s[1]
```

懒标记下传

```cpp
void pushdown(int x) {
    if (tr[x].flag) {
        swap(ls(x), rs(x));
        tr[ls(x)].flag ^= 1, tr[rs(x)].flag ^= 1;
        tr[x].flag = 0;
    }
}
```

子树信息更新到父节点

```cpp
void pushup(int x) { tr[x].sum = tr[x].v ^ tr[ls(x)].sum ^ tr[rs(x)].sum; }
```

判断自己是否为右儿子

```cpp
int which(int node) { return node == rs(tr[node].p); }
```

判断自己是否为某个实链的根。

```cpp
bool isroot(int x) {
    int y = tr[x].p;
    return ls(y) != x && rs(y) != x;
}
```

**splay中比较核心和难的部分：**

旋转：

$x$ 父节点为 $y$，$y$ 父节点为 $z$。

只旋转到 $x$ 所在实链的顶部，而非整个树。

这里判定 $y$ 非根而非 $z$ 为空，虽然本质上 $z$ 为空也可以写作 $y$ 为根。

```cpp
void rotate(int x) {
    int y = tr[x].p, z = tr[y].p, r = which(x);
    if (!isroot(y)) tr[z].s[which(y)] = x;
    tr[x].p = z;
    tr[y].s[r] = tr[x].s[r ^ 1];
    if (tr[y].s[r]) tr[tr[y].s[r]].p = y;
    tr[x].s[r ^ 1] = y, tr[y].p = x;
    pushup(y), pushup(x);
}
```

处理 $x$ 的信息之前，必须把他前面所有点的懒标记下传到 $x$。这里可以递归处理。

此为一般 splay 中没有的部分。

```cpp
void pushall(int x) {
    if (!isroot(x)) pushall(tr[x].p);
    pushdown(x);
}
```

传统的 splay 直接从根开始向下处理，而这里的 splay 从其所在的实链开始向下传。

```cpp
void splay(int x) {
    pushall(x);
    while (!isroot(x)) {
        int y = tr[x].p;
        if (!isroot(y)) rotate(which(x) == which(y) ? y : x);
        rotate(x);
    }
}
```

**LCT的核心操作：**

核心操作 access，将 $x$ 连通到总根，并断开 $x-root$ 路径上无关点的实链接。

$y$ 是下层实链的根，$splay(x)$ 后 $x$ 是上层实链的根。

$rs(x)=y$ 之后，$y$ 所在实链和 $x$ 就连通了。隐含 $x$ 和原来的 $rs(x)$ 变成了虚边连接。本质上就是改变了实链向下延伸的支路。

注意 $ls(y)$ 并没有被切掉，其取值小于 $y$，实际就是从 $y$ 到 $x$ 之间的结点。

逐步向上做，直到 $x$ 跑出树外，此时，初始的 $x$ 就连到了所在辅助树的总根，为后面 $x$ 的转动做准备。

```cpp
void access(int x) {
    int y;
    for (y = 0; x; y = x, x = tr[x].p) {
        splay(x);
        rs(x) = y;
        pushup(x);
    }
}
```

将 $x$ 指定为原树总根。

首先连通 $x$ 到总根的实链路径，然后把 $x$ 转到总根。

转完后，$x$ 由下面提到根节点，因此当前实链深度信息全部要反过来，就维护深度信息的 splay 来说，就是交换左右子树，通过懒标记打 $1$ 实现。

```cpp
void makeroot(int x) {
    access(x);
    splay(x);
    tr[x].flag ^= 1;
}
```

找 $x$ 所在原树的根。

原树的根一定在最上层的 splay 内（包含深度最浅的点）。

因为 splay 维护的深度信息，$x$ 转到根后，一直向左就是最浅的。

```cpp
int findroot(int x) {
    access(x);
    splay(x);
    while (ls(x)) pushdown(x), x = ls(x);
    splay(x);
    return x;
}
```

剖出一条 $x-y$ 的路径作为实链。

把 $x$ 作为原树的根，打通 $y$ 到 $x$ 的路径，把 $y$ 转到顶点。此时 $y$ 作为辅助树的根，保存有 $x-y$ 路径上的权值。

此处必须对 $y$ 进行旋转，因为 $x$ 虽然 makeroot 之后是根（既是原树也是辅助树），但是在 $access(y)$ 之后，可能已经不是辅助树的根了。

```cpp
void split(int x, int y) {
    makeroot(x);
    access(y);
    splay(y);
}
```

链接 $x$ 和 $y$。

首先把 $x$ 做成总根。

将 $y$ 连通总根，如果 $y$ 节点所在树的总根不是 $x$，那么说明 $x$ 和 $y$ 不在一棵树，可以连通。

因为 $x$ 没有父节点，可以将 $x$ 的父节点设置为 $y$。

```cpp
void link(int x, int y) {
    makeroot(x);
    if (findroot(y) != x) tr[x].p = y;
}
```

断开 $x$ 和 $y$。

首先将 $x$ 设置为辅助树的总根。

如果 $y$ 所在的树总根是 $x$ 且 $y$ 的父节点就是 $x$。

```cpp
void cut(int x, int y) {
    makeroot(x);
    if (findroot(y) == x && tr[y].p == x && !ls(y)) {
        rs(x) = tr[y].p = 0;
        pushup(x);
    }
}
```
