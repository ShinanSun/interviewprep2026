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



How to Construct Class in JS?&#x20;



```
 class Node {
    constructor(key, val) {
        this.key = key;
        this.val = val;
        this.prev = null
        this.next = null;
    }
 }

class LRUCache {
    constructor (capacity) {
        this.capacity = capacity;
        this.size = 0;
        this.cache = new Map();
        this.head = new Node(0);
        this.tail = new Node(0);
        
        //setup
        this.head.next = this.tail;
        this.tail.prev = this.head;
    }

    get(key) {
        if (!this.cache.get(key)) return -1;
        let node = this.cache.get(key);

        // shuffle to the front: head ↔ LRU ↔ ... ↔ MRU ↔ tail
        this.remove(node);
        this.add(node);
        return node.val;
    } 

    put(key, value) {
        let oldNode = this.cache.get(key);
        if (oldNode) {
            this.remove(oldNode)
        }
        
        let node = new Node(key, value);
        this.cache.set(key, node);
        this.add(node);
        if(this.size > this.capacity) {
            // evict one
            let lru = this.head.next
            this.remove(lru);
            this.cache.delete(lru.key);
        }
    }
//head ↔ LRU ↔ ... ↔ MRU ↔ tail
    add(node) {
        this.cache.set(node.key, node);

        let mru = this.tail.prev;
        this.tail.prev = node;
        node.prev = mru;
        mru.next = node;
        node.next = this.tail;
        this.size++;

    }

    remove(node) {
        this.cache.delete(node.key);

        let prev = node.prev;
        let next = node.next;
        prev.next = next;
        next.prev = prev;
        this.size--;
    }
}
```
