---
description: method
---

# JavaScript 常用method

#### PriorityQueue

排序规则速查

* **从小到大（小顶堆 Min-Heap）：** `(a, b) => a[1] - b[1]`
* **从大到小（大顶堆 Max-Heap）：** `(a, b) => b[1] - a[1]`

```
//min heap
const minHeap = new PriorityQueue((a, b) => a[1] - b[1]);

// 2. Add/remote elements: O(log n)
minHeap.enqueue(10);
minHeap.enqueue(5);
const smallest = minHeap.dequeue();

// 3. Peek at the smallest element: O(1)
const top = minHeap.front(); 

// 5. Check size or emptiness: O(1)
console.log(minHeap.size());    // 1
console.log(minHeap.isEmpty()); // false


// 大顶堆：按索引 1 的值从大到小排列
const maxHeap = new PriorityQueue((a, b) => b[1] - a[1]);

maxHeap.enqueue(['A', 10]);
maxHeap.enqueue(['B', 30]);
maxHeap.enqueue(['C', 20]);

console.log(maxHeap.front());   // ['B', 30]
console.log(maxHeap.dequeue()); // ['B', 30]
console.log(maxHeap.dequeue()); // ['C', 20]


```

