---
description: 'shortest path: BFS + minHeap'
---

# \[BFS] 求最短路径

## **1.0 BFS**

Compared to depth-first search, **BFS makes it much easier to tell when we have finished processing all nodes at a particular level**. This makes it a natural candidate for questions that ask something about the nodes at each level, which is shown below in the **Level-Order Traversal** algorithm.

给你两个最常用的 BFS 模板，直接记住就行。

#### **1.1 Tree BFS — Level Order Traversal**

**特点：不需要 visited，因为 Tree 没有环。**

```
function levelOrder(root) {
    if (!root) return [];

    let queue = [root];
    let result = [];

    while (queue.length > 0) {
        let size = queue.length;
        let level = [];

        for (let i = 0; i < size; i++) {
            let curr = queue.shift();

            level.push(curr.val);

            if (curr.left) queue.push(curr.left);
            if (curr.right) queue.push(curr.right);
        }

        result.push(level);
    }

    return result;
}
```

#### **2.2 Graph BFS — Graph Traversal**

**特点：需要 visited，避免重复访问和 cycle。**

```
function bfs(graph, start) {
    let queue = [start];
    let visited = new Set([start]);

    while (queue.length > 0) {
        let curr = queue.shift();
        // Process current vertex
        console.log(curr);

    for (let neighbor of graph.get(curr) || []) {
        if (!visited.has(neighbor)) {
            visited.add(neighbor);
            queue.push(neighbor);
        }
    }
}
```

#### 2.3 BFS on a Matrix

```
function bfs(grid) {
  let visited = new Set();
  const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]];
  
  let queue = [[0, 0]];
  visited.add("0,0");
  
  while (queue.length > 0) {
    let [row, col] = queue.shift();
    // enqueue neighbors
    for (let [dr, dc] of directions) {
      let nRow = row + dr;
      let mCol = col + dc;
      // check bounds and if neighbor is visited
      if (nRow >= 0 && nRow < grid.length && mCol >= 0 && mCol < grid[0].length &&
          !visited.has(`${nRow},${mCol}`)) {
        queue.push([nRow, mCol]);
        visited.add(`${nRow},${mCol}`);
      }
    }
  }
}
```



## 2.0 最短路径

**Dijkstra = BFS + min-heap + relax edges**



dist\[node] = 当前已知从起点到这个node 的最短时间

```
//relax an edge
const newDistance = currDistance + neighborWeighbor
if (newDistance < dist[neighbor]) { //找到到neighbor 更短的path
    dist[neighbor] = newDistance;
    minHeap.enqueue([newDistance, neighbor])
}
```

求对短路径的标准解法

```
var networkDelayTime = function(times, n, k) {
    const adjList = new Array(n + 1).fill(9).map(() => []);
    for (let [u, v, w] of times) {
        adjList[u].push([v, w]); // node -> [neighbor, weight]
    }
    const memo = new Array(n + 1).fill(Infinity);// shortest path record so far (start -> currNode);
    const minHeap = new PriorityQueue((a, b) => a[1] - b[1]); // sorted by weight (edge time)
    // setting up starting node
    minHeap.enqueue([k, 0]) // [node, weight]
    memo[k] = 0;

    while (minHeap.size()) {
        let [currNode, currTime] = minHeap.dequeue();
        
        for (let [neighbor, weight] of adjList[currNode]) {
            let newTime = currTime + weight;
            if (newTime < memo[neighbor]) {
                memo[neighbor] = newTime; // shorest path stored so far (startNode -> currNode)
                minHeap.enqueue([neighbor, newTime]);
            }
        }
    }

    let maxTime = 0;
    for (let i = 1; i <= n; i++) {
        if (memo[i] === Infinity) return -1;
        maxTime = Math.max(maxTime, memo[i]);
    }   

    return maxTime;
};
```
