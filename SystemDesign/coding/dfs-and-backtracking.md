# DFS & Backtracking

## 1.0 DFS 通用版&#x20;

注意：Tree DFS 通常不需要 `visited`，因为树没有环；Graph DFS 通常需要。

```
function dfs(node) {
    // 1. Base case / termination， stops DFS from traversing down.

    if (!node) return;

    // 2. Mark visited (for graph/grid)
    visited.add(node);

    // 3. Process current node
    // ...

    // 4. Explore neighbors / children
    for (let neighbor of neighbors) {
        if (!visited.has(neighbor)) {
            dfs(neighbor);
        }
    }
}
```

#### 1.1 DFS on a matrix&#x20;

```
function numberOfIslands(grid) {
    const rows = grid.length, cols = grid[0].length;
    const visited = new Set();
    let count = 0;
    const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]];
    
    function dfs(r, c) {
        const key = `${r},${c}`;
        if (visited.has(key)) return;
        if (r < 0 || r >= rows || c < 0 || c >= cols) return;
        if (grid[r][c] !== 1) return;
        
        visited.add(key);
        for (const [dr, dc] of directions) {
            dfs(r + dr, c + dc);
        }
    }
    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            if (grid[r][c] === 1 && !visited.has(`${r},${c}`)) {
                dfs(r, c);
                count++;
            }
        }
    }
    return count;
}
```

#### **1.2 Boundary DFS（边界 DFS）**

**核心思想：反向思考，从边界出发找连通区域。**

* 不要逐个检查内部格子能否到达边界。
* 从边界符合条件的格子开始 DFS。
* 所有访问到的格子，都是与边界连通的格子。

**口诀：从边界出发，DFS 找连通区域。**



#### 1.3  Child -> Parent: return a value :up:

**子节点算结果，返回给父节点；父节点收集结果，再向上返回。**

记住 4 个理解点：

1. **Base case：** 遇到终止条件，返回什么值？**Base Case 的 return type 必须和 DFS 正常情况下的 return type 保持一致。**
2. **接收 child：** `left = dfs(node.left)`，获取子节点结果。
3. **组合结果：** 根据左右子节点的结果，计算当前节点的结果，再 `return`。

写 Return DFS 前，先问自己：

<mark style="background-color:$warning;">**“我希望每个节点从它的 children 那里拿到什么信息？”**</mark>

**经典模板**

```
function dfs(node) {
    if (!node) return 0;  // Base case

    let left = dfs(node.left);
    let right = dfs(node.right);

    return Math.max(left, right) + 1;
}
```

#### **1.4  Parent → Child 用 parameter pass value down**

* Parent 把信息通过参数传给 Child。
* Child 根据传入的信息继续 DFS。

```
function dfs(node, depth) {
    if (!node) return;

    if (!node.left && !node.right) {
        console.log(depth);
    }

    dfs(node.left, depth + 1);
    dfs(node.right, depth + 1);
}
```

Graph traversal is similar :

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td style="background-color:$secondary;">Direction</td><td style="background-color:$secondary;">How to pass information</td></tr><tr><td>Current vertex → Neighbor</td><td>Parameters</td></tr><tr><td>Neighbor → Current vertex</td><td>Return value</td></tr><tr><td>Shared across all vertices</td><td><code>visited</code> / global state</td></tr></tbody></table>

#### 1.5 Build Adjacency List



Use array:

```
const adjList = new Array(n).fill(0).map(() => []); // [[], [], ... []]

for (const [u, v] of edges) {
    adjList[u].push(v);
    adjList[v].push(u);
}
```

Use object

```
const adjList = new Map();
for (const [u, v] of edges) {
    if (!adjList.has(u)) adjList.set(u, []);
    if (!adjList.has(v)) adjList.set(v, []);

    adjList.get(u).push(v);
    adjList.get(v).push(u);
}

```



## 2.0 Backtracking: Choose, Explore & Undo

<figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>





