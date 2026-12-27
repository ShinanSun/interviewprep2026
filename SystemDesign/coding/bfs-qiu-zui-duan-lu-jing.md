---
description: 'shortest path: BFS + minHeap'
---

# 最短路径

> **Dijkstra = BFS + min-heap + relax edges**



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
