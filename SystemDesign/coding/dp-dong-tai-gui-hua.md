---
description: DP
---

# DP 动态规划

如果你说的是 **Dynamic Programming（动态规划，DP）**，我认为它的精髓可以浓缩成一句话：

**把一个复杂问题拆成相互关联的子问题，通过保存子问题的计算结果，避免重复计算，最终得到全局最优解。**

但真正掌握 DP，关键不是背公式，而是掌握下面几个思维方式。

### **1. DP 的五个核心要点**

#### **① Optimal Substructure（最优子结构）**

一个大问题的最优解，可以由更小子问题的最优解组合而成。

例如：

从 A 到 C 的最短路径，可以通过 A 到 B 的最短路径，加上 B 到 C 的距离得到。

核心问题：

> 我能不能用更小规模的问题的答案，构造当前问题的答案？

#### **② Overlapping Subproblems（重叠子问题）**

不同的计算路径会重复遇到相同的子问题。

例如 Fibonacci：

\\\[ F(n)=F(n-1)+F(n-2) \\]

计算 F(5) 时，F(3)、F(2) 会被重复计算。

DP 的价值就是把已经计算过的结果保存下来。

#### **③ State Definition（定义状态）**

最重要

这是 DP 最核心、也最难的部分。

你需要回答：

**dp\[i] 到底代表什么？**

例如：

* `dp[i]`：到达第 i 阶楼梯的方法数。
* `dp[i]`：前 i 个元素能够获得的最大收益。
* `dp[i][j]`：考虑前 i 个物品、容量为 j 时的最大价值。

State 定义得好，后面的 recurrence 往往就很自然。

#### **④ State Transition（状态转移方程）**

找到当前状态与之前状态之间的关系。

例如 Climbing Stairs：

\\\[ dp\[i]=dp\[i-1]+dp\[i-2] \\]

因为到达第 i 阶，只可能从 i-1 或 i-2 过来。

你需要思考：

* 当前状态有哪些可能的来源？
* 每种来源如何影响当前结果？
* 如何选择最大值、最小值或累加？

#### **⑤ Base Case（初始条件）**

确定最小规模问题的答案。

例如：

\\\[ dp\[0]=1,\quad dp\[1]=1 \\]

没有正确的 Base Case，整个 recurrence 就无法正确运行。

### **2. 做 DP 题目的标准思考框架**

我建议每道 DP 题都强制自己走下面六步：

1.  **Identify the problem**

    题目要求什么？Maximum、Minimum、Count 还是 Feasibility？
2.  **Define the state**

    `dp[i]` 或 `dp[i][j]` 具体代表什么？
3.  **Find the transition**

    当前状态如何从之前的状态推导出来？
4.  **Define base cases**

    最小规模问题的答案是什么？
5.  **Determine computation order**

    Bottom-up 还是 Top-down？计算顺序是什么？
6.  **Optimize complexity**

    Time Complexity 和 Space Complexity 能否优化？

### **3. DP 常见的几种类型**

| 类型               | 典型题目             | 核心思想       |
| ---------------- | ---------------- | ---------- |
| Linear DP        | Climbing Stairs  | 一维状态转移     |
| Knapsack DP      | 0/1 Knapsack     | 选择或不选择     |
| Grid DP          | Unique Paths     | 二维网格状态     |
| Subsequence DP   | LIS              | 前面元素对当前的影响 |
| String DP        | Edit Distance    | 两个字符串之间的状态 |
| Interval DP      | Burst Balloons   | 区间划分       |
| Tree DP          | House Robber III | 子树状态组合     |
| State Machine DP | Stock Trading    | 不同状态之间转换   |

### **4. 真正理解 DP 的关键：三个问题**

遇到任何 DP 题目，先不要急着写代码。

先问自己：

1. **What is the state?** 我需要记录什么信息，才能描述一个子问题？
2. **What is the transition?** 我如何从已经解决的子问题推导当前问题？
3. **What information do I need to remember?** 为了避免重复计算，需要保存哪些结果？

这三个问题如果回答清楚，基本就掌握了这道题的 DP 核心。

### **5. 我最推荐的学习顺序**

如果目标是 LeetCode / Coding Interview：

1. Climbing Stairs
2. House Robber
3. Maximum Subarray
4. Coin Change
5. 0/1 Knapsack
6. Longest Increasing Subsequence
7. Unique Paths
8. Longest Common Subsequence
9. Edit Distance
10. Best Time to Buy and Sell Stock

**最后记住一个非常重要的观点：**

DP 不是一种固定的算法模板，而是一种 problem-solving mindset。

它的核心不是 `dp[]` 数组，而是：

**如何定义一个足够完整的状态，使得未来的问题只依赖于已经解决的状态。**

这才是 Dynamic Programming 真正的精髓。
