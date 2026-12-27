---
description: graph
---

# 判断一个graph 有没有圈?



先问自己：这是 **undirected graph** 还是 **directed graph**？判断 cycle 的方法不同。

> **Cycle = 沿着边一直走，最终又回到了当前路径上已经见过的 node。**

### 1. Undirected graph

如何判断有圈？ 到达同一个current node 有两条path。一条from parent node，合理的。 如果它不是你刚刚来的 `parent`，就有 cycle。

<mark style="background-color:red;">关键：Cycle: a current node has a marked neighbor, that neighbor is not the parent, ⇒ different path, cycle</mark>



```
function hasCycleUndirected(adjList, n) {
  const visited = new Set();

  function dfs(node, parent) {
    visited.add(node);

    for (const neighbor of adjList.get(node)) {
      if (!visited.has(neighbor)) {
        if (dfs(neighbor, node)) return true;
      } else if (neighbor !== parent) {
        return true; // visited neighbor, but not the edge we came from
      }
    }

    return false;
  }

  for (let node = 0; node < n; node++) {
    if (!visited.has(node) && dfs(node, -1)) {
      return true;
    }
  }

  return false;
}
```

为什么需要 `parent`？

```
0 — 1
```

从 `0` 走到 `1` 后，\`1\` 会看到 neighbor `0`，但这只是原路返回，不是 cycle。

***

### 2. Directed graph

普通 `visited` 不够。你要知道一个 node 是否还在**当前 DFS path** 上。

使用三种状态：

```
0 = unvisited
1 = visiting   // currently in DFS path
2 = visited    // fully processed
```

如果走到一个 `visiting` node，就形成 cycle。

```
function hasCycleDirected(adjList, n) {
  const state = new Array(n).fill(0);

  function dfs(node) {
    state[node] = 1; // visiting

    for (const neighbor of adjList.get(node)) {
      if (state[neighbor] === 1) {
        return true; // back edge → cycle
      }

      if (state[neighbor] === 0 && dfs(neighbor)) {
        return true;
      }
    }

    state[node] = 2; // done
    return false;
  }

  for (let node = 0; node < n; node++) {
    if (state[node] === 0 && dfs(node)) {
      return true;
    }
  }

  return false;
}
```

例子：

```
0 → 1 → 2
    ↑   ↓
    └───┘
```

DFS path 是：

```
0 → 1 → 2
```

当 `2` 再指向仍处于 `visiting` 状态的 `1`，说明：

```
1 → 2 → 1
```

有 cycle。

### 最短记忆

```
Undirected:
visited neighbor AND neighbor !== parent → cycle

Directed:
edge to a node currently in DFS path / visiting → cycle
```
