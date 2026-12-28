---
description: Heap
---

# 双指针|滑窗|栈|链表|二分查找|Heap

## 1. Two Pointer

精髓是，**每次移动一个指针，都要能证明你排除了某一批不可能的答案。** 有序数组里常用口诀是 **小左移，大右移，相等记录**。sum 太小，左边右移让和变大。sum 太大，右边左移让和变小。 更广义地说，two pointers 不是只找和。它是在数组上维护两个位置或一个区间，并通过移动指针持续缩小搜索范围。

用two pointer 来移动和排除不可能的答案 such we can avoid listing all possibilities (reduce to O(N))

去重可以用state map





## 2. Sliding Window

use this when solving a continous subarray/substring. Keep a sliding window with left and right pointers. Maintain only the state needed to decided window is valid

1. 固定长度： 左右同时往前走
2. 长度未知 （Variable Length） expand right, then Shrink left.
   1. 右边先走， 扩展到不满足条件
   2. 左边再收缩直到window valid again&#x20;





## 3. Intervals

先排序， 再逐个比较当前interval 和上一个保留的interval

1. Sorting by Start time 选重合
   1. Detect overlapping intervals
   2. Merge intervals: similarly above, intervals overlaps with previous interval can be merged into a single interval. &#x20;
   3. ```
      function mergeIntervals(intervals) {
          const sortedIntervals = intervals.sort((a, b) => a[0] - b[0]);
          const merged = [];
              
          for (const interval of sortedIntervals) {
              if (merged.length === 0 || interval[0] > merged[merged.length - 1][1]) {
                  merged.push(interval);
              } else {
                  merged[merged.length - 1][1] = Math.max(interval[1], merged[merged.length - 1][1]);
              }
          }
          return merged;
      }
      ```
2. Sorting by End time 用来贪心选择最多的non- overlapping intervals, 有限公司选择最早结束的， 给后面更多时间机会
   1.  example question： given a list of intervals and **asked to find the minimum number of intervals to remove to eliminate any overlap**.


   2. ```

      function nonOverlappingIntervals(intervals) {
          if (intervals.length === 0) {
              return 0;
          }
          intervals.sort((a, b) => a[1] - b[1]);
          let end = intervals[0][1];
          let count = 1;
          for (let i = 1; i < intervals.length; i++) {
              // Non-overlapping interval found
              if (intervals[i][0] >= end) {
                  end = intervals[i][1];
                  count++;
              }
          }
          return intervals.length - count;
      }
      ```



> Tip： 如果这类题有时候很多edge case 比较难写， 很多要考虑的edge 在for loop 里面， 考虑可以不可以分段处理， 分成2个for loop， 先预处理，再找答案。



## 4. Stack

**Stack 的核心价值是维护一种有顺序的状态，当一个问题需要记住之前的state， 并且在自己后的操作有限处理最近新加入的成员， 用stack**

#### **4.1 Stack 的核心思维：什么时候应该想到 Stack？**

当你遇到以下特征时，应该考虑 Stack：

<table data-header-hidden><thead><tr><th width="389.23828125"></th><th></th></tr></thead><tbody><tr><td><strong>题目特征</strong></td><td><strong>为什么用 Stack</strong></td></tr><tr><td>最近添加的元素需要优先处理</td><td>LIFO</td></tr><tr><td>有嵌套结构 - Nested Structure</td><td>需要保存尚未完成的上下文</td></tr><tr><td>左右括号匹配 <strong>Matching / Parentheses</strong></td><td>最近打开的括号必须最先关闭</td></tr><tr><td>寻找下一个 Greater / Smaller Element -<strong>Monotonic Stack（单调栈）</strong></td><td>保存还没有找到答案的元素</td></tr><tr><td>需要撤销之前的操作</td><td><p>undo previous state</p><p>保存历史状态, undo history state</p></td></tr></tbody></table>



#### 4.2 Monotonic Stack 模板

必须强调 **while loop**，因为一个 current element 可能连续 pop 多个元素。

口诀：**单调递增栈：遇小就 while pop，直到栈空或栈顶更小，再 push 当前元素。**

```
while stack and curr < stack[-1]:
    stack.pop()

stack.append(curr)
```

反过来，单调递减栈：**遇大就 while pop，直到栈空或栈顶更大，再 push 当前元素。**

<pre><code>// Find Next Greater Element
def nextGreaterElement(nums):
    n = len(nums)
    result = [-1] * n
    stack = [] # 这里 Stack 保存的是 index，而不是 value。

    for i in range(n):

        <a data-footnote-ref href="#user-content-fn-1">while</a> stack and nums[i] > nums[stack[-1]]:
            prev = stack.pop()
            result[prev] = nums[i]

        stack.append(i)

    return result
</code></pre>

TIP-1: Monotonic Stack 通常使用 `while`。因为当前元素可能连续解决多个之前等待答案的元素。

* while stack and nums\[i] > nums\[stack\[-1]]:

TIP-2: 不知道应该存 Value 还是 Index

* 需要比较值，需要计算距离、宽度、位置：<mark style="background-color:$success;">优先存 Index。</mark>
* 需要恢复上下文：存 Tuple，例如 `(string, count)`。
* 只需要比较值：可以存 Value。



#### 4.3 DFS 不希望使用递归?  避免递归深度限制

递归版本：

```
def dfs(node):
    if not node:
        return

    dfs(node.left)
    dfs(node.right)
```

Iterative DFS：

```
def dfs(root):
    if not root:
        return

    stack = [root]

    while stack:
        node = stack.pop()

        if node.right:
            stack.append(node.right)

        if node.left:
            stack.append(node.left)
```

## 5. Linked List 链表

#### 5.1 Traversing a Linked List <a href="#traversing-a-linked-list" id="traversing-a-linked-list"></a>

```
let curr = head;
while (curr) {
    curr = curr.next
}
```

#### 5.2 Deleting a Node With a Given Target

We'll keep two pointers, curr and prev. 因为我们不是双链条， 如果不用prev 没办法找到 previous node。

```
function deleteNode(head, target) {
    if (head.val === target) {
        return head.next;
    }
    
    let prev = null;
    let curr = head;
    
    while (curr) {
        if (curr.val === target) {
            prev.next = curr.next;
            break;
        }
        prev = curr;
        curr = curr.next;
    }
    
    return head;
}
```



#### **5.3 Fast & Slow Pointers（快慢指针）**

**口诀：Slow 一步，Fast 两步；相遇有环，Fast 到头无环。**

两个指针从同一个位置出发：

* Slow：每次移动一步。
* Fast：每次移动两步。

<figure><img src="../.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>



```
function fastAndSlow(head) {
    let fast = head;
    let slow = head;
    while (fast !== null && fast.next !== null) {
        fast = fast.next.next;
        slow = slow.next;
    }
    return slow;
}
```



#### 5.4 Reversing a linked List

The algorithm for reversing a linked list is an iterative algorithm which involves 3 pointers, prev, current, and next\_.

1. current points to the node we are currently reversing.
2. prev is the last node that was reversed, and also the node that current.next will point to after reversing.
3. next\_ is the next node we will reverse. We need a pointer to this node before we overwrite the current.next so we can continue reversing the list in the next iteration.

When the iteration completes, current will be None, and prev will be the new head of the linked list.

```
function reverse(head) {
    let prev = null;
    let current = head;
    while (current !== null) {
        let next = current.next;
        current.next = prev;
        prev = current;
        current = next;
    }
    return prev;
}
```

#### 5.5 Merging Two Linked List

When and Why to use a Dummy Node?&#x20;

If you find yourself writing a solution where you need to introduce a special case to initialize the head of a linked list, and the logic for handling the head is the same as the logic for handling the rest of the linked list, you should consider using a dummy node to simplify your solution.Using a dummy node under these conditions involves the following 3 steps:

1. Creating the dummy node to represent the head of the linked list you are constructing.
2. Now, you can iteratively append nodes to the end that linked list based on the logic of the problem.
3. Returning dummy.next as the head of the linked list you constructed.

```
function mergeTwoLists(l1, l2) {
    let dummy = new ListNode();
    let tail = dummy;
    while (l1 !== null && l2 !== null) {
        if (l1.val < l2.val) {
            tail.next = l1;
            l1 = l1.next;
        } else {
            tail.next = l2;
            l2 = l2.next;
        }
        tail = tail.next;
    }
    tail.next = l1 || l2;
    return dummy.next;
}
```

<br>

## 6. Binary Search&#x20;

Binary Search works by repeatedly cutting the relevant search space of <mark style="color:$info;background-color:$primary;">**Sorted Array**</mark> in half, until it either finds the target or the search space is empty, at which point it concludes that the target is not in the array. The halving is where the algorithm gets its O(log n) time complexity.

```
function binarySearch(nums, target) {
  let left = 0;
  let right = nums.length - 1;
  while (left <= right) {
    let mid = Math.floor((left + right) / 2);
    if (nums[mid] === target) {
      return mid;
    }
    if (nums[mid] < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }
  return -1;
}

```

#### **6.2 Binary Search on Answer — 解题思维总结**

**不直接搜索原数组中的value，而是在所有可能的答案范围内进行 Binary Search，通过一个 Validity Check 判断当前答案是否可行。**

目标通常是找到：

* Smallest Valid Answer（最小的有效答案）
* Largest Valid Answer（最大的有效答案）

**1. 什么时候应该想到 Binary Search on Answer？**

1. 答案是一个数值（Value），而不是数组中的 Index。
2. 答案存在一个明确的范围 `[min, max]`。
3.  Validity Check 具有 Monotonic Property（单调性）。

    \- 这个要找的答案具有单调性， 因为这样我们才能确定搜索方向：

    * `False` → 答案太小，往右找， left = mid + 1;
    * `True` → 答案已经有效，往左找更小的。right = mid, right 依然valid， 所以right 也可能就是答案

**标准模板：Find Smallest Valid Answer**

```
Value:  1  2  3  4  5  6  7  8  9  10
Valid:  F  F  F  F  T  T  T  T  T  T
                       ^
                  First Valid

function binarySearchOnAnswer(left, right) {

    while (left < right) {

        const mid = left + Math.floor((right - left) / 2);

        if (isValid(mid)) {
            right = mid;       // Keep mid, search smaller
        } else {
            left = mid + 1;    // mid is too small
        }
    }

    return left;
}
```

记住这个口诀：

**Valid → right = mid**

**Invalid → left = mid + 1**

**直到 left == right，找到第一个 Valid Answer。**

为什么使用 `left < right`？

因为当 `left == right` 时，搜索空间只剩一个候选答案，已经收敛。

### **4. 反过来：Find Largest Valid Answer**

如果 Validity Pattern 是：

```
Value:  1  2  3  4  5  6  7  8  9  10

Valid:  T  T  T  T  T  F  F  F  F  F
```

目标是找到最后一个 `true`。

此时：

* `mid` valid：答案可能更大，向右找。
* `mid` invalid：答案太大，向左找。

代码：

```
function binarySearchOnAnswer(left, right) {

    while (left < right) {

        const mid = left + Math.ceil((right - left) / 2);

        if (isValid(mid)) {
            left = mid;        // Keep mid, search larger
        } else {
            right = mid - 1;
        }
    }

    return left;
}
```

注意这里使用 `Math.ceil()`，而不是 `Math.floor()`。

因为我们使用 `left = mid`，必须避免 `mid == left` 时出现无限循环。

## 7. Heap

Heap 是一种 Complete Binary Tree（完全二叉树）。

<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

<table data-header-hidden><thead><tr><th width="185.078125"></th><th width="454.74609375"></th><th></th></tr></thead><tbody><tr><td style="background-color:$secondary;"><strong>Operation</strong></td><td style="background-color:$secondary;"><strong>Built-in Method</strong></td><td style="background-color:$secondary;"><strong>Time Complexity</strong></td></tr><tr><td>Peek（查看 Top）</td><td>heap.front()</td><td>O(1)</td></tr><tr><td>Push（插入）</td><td>heap.enqueue()</td><td>O(log n)</td></tr><tr><td>Pop（删除 Top）</td><td>heap.dequeue()</td><td>O(log n)</td></tr><tr><td>Heapify（构建 Heap）</td><td>new PriorityQueue((a, b)⇒ a-b, <mark style="background-color:$info;"><strong>nums_array)</strong></mark></td><td>O(n)</td></tr><tr><td></td><td>heap.size()</td><td></td></tr><tr><td></td><td>heap.isEmpty()</td><td></td></tr></tbody></table>

```
const maxHeap = new PriorityQueue((a, b) => b - a);

const minHeap = new PriorityQueue((a, b) => a - b);
minHeap.enqueue(10);
minHeap.enqueue(3);
minHeap.enqueue(7);

minHeap.front();    // 3
minHeap.dequeue();  // removes 3
minHeap.front();    // 7
```

**Heap（堆）题型：核心思想与解题思路总结**

Heap 最重要的不是排序，而是：**快速维护一组元素中的最大值或最小值，每次都能在 O(1) 时间拿到当前最重要的元素， 如果题目需要反复从一组数据中取最大值或最小值，而不是一次性排序，优先考虑 Heap。**

**核心原则：保留什么，就用相反方向的 Heap 淘汰最差的候选者。**

8. 想保留最大的 K 个 → 用 Min Heap 淘汰最小的。
9. 想保留最小的 K 个 → 用 Max Heap 淘汰最大的。
10. 想保留最近的 K 个 → 用 Max Heap 淘汰最远的。

**K Largest → Min Heap**

**K Smallest → Max Heap**

**Top K Frequent → HashMap + Min Heap**

**K Closest → Max Heap**

**Merge K Lists → Min Heap**

**Median → Two Heaps**



## 8. Greedy 贪心算法





[^1]: 
