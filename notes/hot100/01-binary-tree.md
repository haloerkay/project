# 《力扣 Hot100 全题精讲与同类题举一反三（Java 17 版）》· 01 二叉树专题

> **定位**：Hot100 刷题起点王牌专题（共 15 题），覆盖字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试最高频的树形递归、迭代、BFS、BST 与树形 DP 考法。  
> **吃透标准**：能一眼分清「遍历思维 vs 分解思维」、手写无 Bug 的迭代中序与层序模板、处理 `long` 防溢出与全负数初始化边界，并能在 30 秒内用面试官听得懂的语言讲清递归定义。

---

## 1. 专题总览

### 1.1 二叉树四大核心心法

#### 心法一：递归三要素（写不出递归时，强制按这 3 步填表）
1. **明确函数语义（契约）**：用一句话定义 `dfs(root)` 的输入含义和返回值含义，然后**无条件信任**递归调用能按契约完成左右子树的任务，绝不要用人脑去展开 5 层递归栈。
2. **找准基准条件（Base Case）**：通常是 `root == null` 返回什么（`0` / `null` / `true`），偶见叶子节点特判（如最小深度、路径总和 I/II）。
3. **写清单层推进逻辑**：拿到当前节点 `root` 以及左右子树的结果后，在正确的时机（前/中/后序位置）做组合、更新全局答案或返回给父节点。

#### 心法二：两种递归思维——「遍历思维」vs「分解思维」
所有二叉树递归题几乎都归入这两种范式之一（有时结合使用）：

| 维度 | 遍历思维（自顶向下 / Top-Down） | 分解思维（自底向上 / Bottom-Up） |
| :--- | :--- | :--- |
| **核心问法** | “能否通过**遍历一遍树**，顺手在外部变量里收集出答案？” | “原问题的答案，能否由**左子树答案 + 右子树答案 + 当前节点**推导出来？” |
| **信息流向** | 父节点把状态（深度、路径和、上下界）通过**参数**向下传给子节点 | 子节点把子问题结果（高度、单边最大增益、是否找到目标）通过**返回值**向上汇报 |
| **典型时机** | 逻辑主要写在**前序位置**（进入节点时）或配合后序做回溯 | 逻辑主要写在**后序位置**（左右子树都返回之后） |
| **常见签名** | `void dfs(TreeNode node, int depth, ...)` | `int/boolean/TreeNode dfs(TreeNode node)` |
| **代表题目** | 94 中序遍历、98 验证 BST（上下界）、199 右视图（DFS）、437 路径总和 III | 104 最大深度、226 翻转、543 直径、236 LCA、124 最大路径和 |

> **进阶合体技（树形 DP 经典套路）**：如 **543 二叉树的直径**、**124 最大路径和**，函数返回值代表「向上能提供的单边贡献」，而在后序位置顺便用左右返回值拼出「以当前节点为拐点的完整路径」去更新全局变量 `ans`。

#### 心法三：前、中、后序的本质是「三个执行时机」
不要把前中后序死记成“打印顺序”，它们是递归遍历每个节点时的**三个时间点**：

```java
void traverse(TreeNode root) {
    if (root == null) return;
    // 【前序位置】：刚进入节点时。只能拿到父节点通过参数传下来的信息。
    traverse(root.left);
    // 【中序位置】：左子树刚遍历完、右子树还没进。BST 专属黄金位置（天然严格升序）。
    traverse(root.right);
    // 【后序位置】：左右子树都已返回。既能拿到父节点参数，又能拿到左右子树的返回值，信息量最大！
}
```

- **只要题目依赖子树计算结果**（深度、节点数、直径、最近公共祖先、最大路径和），核心合并逻辑**一定在后序位置**。
- **只要题目涉及 BST 的有序性**（验证 BST、第 K 小、相邻节点差值），优先想**中序位置**。
- **只要题目需要把约束往下压**（合法上下界、当前深度、从根到当前的路径前缀和），核心更新逻辑**在前序位置**（若共享容器如 `Map`/`List`，则需在**后序位置回溯撤销**）。

#### 心法四：层序 BFS 与显式栈迭代
1. **层序 BFS**：按「层」推进，天然适合逐层收集（102）、找每层边界（199 右视图）、求最短/最小深度，以及防止极端退化成链表的树触发 `StackOverflowError`。关键动作是每轮 `while` 开头**先锁定 `int size = queue.size()`**。
2. **显式栈迭代（重点考中序）**：递归本质是 JVM 帮我们压栈。面试官常追问“不许用递归怎么写中序遍历 / 第 K 小？”，核心口诀是 **「一路向左压栈 → 弹栈访问 → 转向右子树」**，且 Java 中优先用 `Deque<TreeNode> stack = new ArrayDeque<>()`（严禁使用已过时的同步容器 `java.util.Stack`）。

---

### 1.2 解题路由思维图

```mermaid
flowchart TD
    A["拿到一道二叉树题"] --> B{"是否按层处理或找每层极值?"}
    B -->|"是"| C["BFS 层序遍历 (锁定 size)"]
    B -->|"否"| D{"是否是 BST 且利用有序性?"}
    D -->|"是"| E["中序遍历升序 或 上下界递归 / 二分构造"]
    D -->|"否"| F{"答案是否由左右子树结果推导?"}
    F -->|"是 (看子树返回值)"| G["分解思维: 后序 DFS (深度/直径/LCA/最大路径和)"]
    F -->|"否 (看父传信息或路径)"| H["遍历思维: 前序传参 (+ 后序回溯, 如前缀和/右视图)"]
```

---

### 1.3「题目特征 → 解题套路」速查识别表

| 题目特征 / 关键词 | 首选套路 | 关键细节 | Hot100 代表题 |
| :--- | :--- | :--- | :--- |
| 前/中/后序遍历、要求不用递归 | 显式栈 `ArrayDeque` 迭代（进阶 Morris） | 中序：一路向左压栈，弹栈访问，转向右 | 94、230 |
| 按层输出、每层最左/最右、最短路径 | BFS 队列（先固定 `size`） | `ArrayDeque` 禁放 `null`，含 `null` 用 `LinkedList` | 102、199、104 |
| 高度/深度、翻转、合并、判断结构对称 | 分解递归 / 双指针同步递归 | 对称看「外对外、内对内」 | 104、226、101 |
| 任意两点路径、拐弯路径最大长度/和 | 后序树形 DP（返回单链 + 更新全局拐点） | 全局答案注意初始化为 `Integer.MIN_VALUE`，负增益剪枝 | 543、124 |
| 二叉搜索树（BST）、第 K 小、有序数组构造 | 中序递增 / 上下界 `(lower, upper)` / 区间中点分治 | 上下界用 `long` 或 `TreeNode prev` 防 `Integer.MIN_VALUE` | 108、98、230 |
| 原地修改指针 / 展开为单链表 / O(1) 空间 | 左子树最右前驱拼接 或 逆后序头插 | 改指针前防止丢失 `curr.right`，别忘清空 `left = null` | 114 |
| 遍历序列还原二叉树 | 闭区间递归 + `HashMap` O(1) 定位根 | 先算 `leftSize = inRoot - inL` 再切左右区间 | 105 |
| 任意起点向下路径和等于 `targetSum` | 树上前缀和 + `HashMap` + 回溯 | 必须用 `long` 防累加溢出；先查后插；离开节点 `count - 1` | 437 |
| 最近公共祖先（LCA） | 后序汇报信号（找到谁就往上返谁） | 左右均非空则当前根为 LCA；仅一侧非空则透传 | 236 |

---

### 1.4 通用 Java 17 代码模板（考前必背）

#### 模板 0：力扣标准节点定义
```java
public class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode() {}
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

#### 模板 1：迭代中序遍历（面试最高频手写迭代模板）
```java
// 适用：94 中序遍历、98 验证 BST（中序版）、230 BST 第 K 小
public List<Integer> inorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);   // 一路向左压栈
            curr = curr.left;
        }
        curr = stack.pop();     // 弹出当前最左未访问节点
        res.add(curr.val);      // 【中序处理时机】
        curr = curr.right;      // 转向右子树
    }
    return res;
}
```

#### 模板 2：迭代前序 & 后序遍历（面试追问速写版）
```java
// 迭代前序：根 -> 左 -> 右（栈先进右再进左）
public List<Integer> preorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Deque<TreeNode> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        res.add(node.val);
        if (node.right != null) stack.push(node.right);
        if (node.left != null) stack.push(node.left);
    }
    return res;
}

// 迭代后序（不反转结果版）：记录上一次弹出的节点 prev，判断右子树是否已处理完
public List<Integer> postorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root, prev = null;
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }
        TreeNode top = stack.peek();
        if (top.right == null || top.right == prev) {
            res.add(top.val);
            prev = stack.pop();
        } else {
            curr = top.right;
        }
    }
    return res;
}
```

#### 模板 3：BFS 层序遍历模板
```java
// 适用：102 层序遍历、104 最大深度（迭代）、199 右视图（BFS）
public List<List<Integer>> bfsTemplate(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size(); // 锁定本层节点数
        List<Integer> level = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        res.add(level);
    }
    return res;
}
```

#### 模板 4：后序树形 DP 模板（单边返回 + 全局拐点更新）
```java
// 适用：543 直径、124 最大路径和
class TreeDPTemplate {
    private int globalAns = Integer.MIN_VALUE; // 若答案非负（如直径）可初始化为 0

    public int solve(TreeNode root) {
        dfs(root);
        return globalAns;
    }

    private int dfs(TreeNode node) {
        if (node == null) return 0;
        int leftVal = dfs(node.left);
        int rightVal = dfs(node.right);
        // 后序位置：用左右子树结果组合出“经过 node 的完整答案”并更新全局最优
        // globalAns = Math.max(globalAns, combine(node, leftVal, rightVal));
        // 向上返回“以 node 为端点、可供父节点拼接的单边值”
        return Math.max(leftVal, rightVal) + 1;
    }
}
```

#### 模板 5：树上前缀和 + 回溯模板
```java
// 适用：437 路径总和 III 及各类“树上任意向下路径和/异或和”变式
class TreePrefixSumTemplate {
    private final Map<Long, Integer> prefixCount = new HashMap<>();

    public int countPaths(TreeNode root, int target) {
        prefixCount.put(0L, 1);
        return dfs(root, 0L, target);
    }

    private int dfs(TreeNode node, long currSum, int target) {
        if (node == null) return 0;
        currSum += node.val;
        int ans = prefixCount.getOrDefault(currSum - target, 0); // 先查
        prefixCount.put(currSum, prefixCount.getOrDefault(currSum, 0) + 1); // 再记
        ans += dfs(node.left, currSum, target);
        ans += dfs(node.right, currSum, target);
        prefixCount.put(currSum, prefixCount.get(currSum) - 1); // 离开子树必回溯
        return ans;
    }
}
```

---

### 1.5 本专题高频踩坑清单（Java 后端面试必避 5 雷）

1. **`ArrayDeque` 插入 `null` 直接抛 `NullPointerException`**：Java 的 `ArrayDeque`（包括当队列和当栈用）禁止存 `null`！正常 BFS 在入队前判 `if (node.left != null)` 就安全；但像 **101 对称二叉树迭代版** 需要把可能为 `null` 的子节点成对入队时，**必须改用 `LinkedList`**。
2. **整型溢出 & 边界值撞车**：
   - **98 验证 BST**：节点值可以是 `Integer.MIN_VALUE`（`-2^31`）或 `Integer.MAX_VALUE`（`2^31 - 1`），上下界若用 `int` 哨兵会误判失败，必须用 `long`（或中序 `TreeNode prev` 指针）。
   - **437 路径总和 III**：最多 1000 个节点、单节点可达 `10^9`，累加前缀和高达 `10^12`，必须用 `long`。
3. **全局最优值初始化错误 & 误用 `static` 字段**：
   - **124 最大路径和** 若全树是负数，初始化 `maxSum = 0` 会错误返回 `0`，必须用 `Integer.MIN_VALUE`。
   - 力扣 Java 判题机可能复用类加载环境，成员变量切忌写成 `private static int ans`，必须用实例字段（并在入口方法中确保初始值干净）。
4. **把「节点数」和「边数」搞混，或把「局部 BST 条件」当「全局 BST 条件」**：
   - **104 最大深度** 返回的是**节点数**，**543 二叉树直径** 要的是**边数**（等于 `leftDepth + rightDepth`，无需再 `+1`）。
   - **98 验证 BST** 不能只查 `left.val < root.val < right.val`，必须保证**整个左子树最大值 < root.val < 整个右子树最小值**。
5. **原地改指针忘记清空 `left` / 丢失 `right` / 忘记回溯撤销**：
   - **114 展开为链表** 只改 `curr.right` 没置 `curr.left = null` 会导致判题判错（仍存在左分支）。
   - **437 路径总和 III** 离开当前节点若不在 `HashMap` 里 `-1` 回溯，左子树的前缀和会错误串流到右子树。

---

## 2. 逐题精讲（共 15 题）

### 94. 二叉树的中序遍历（简单 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 100`），返回其按「左 → 根 → 右」中序遍历得到的节点值列表。
- **解题思路与洞察**：
  - 递归写法只需 3 行，面试几乎不会只考递归，面试官一定会追问**迭代写法**（考察对系统调用栈本质的理解）甚至 **Morris O(1) 空间遍历**。
  - 递归中序之所以能“先处理完左子树再回到根”，是因为调用栈暂存了沿途经过的祖先节点；所以我们手动维护一个 `Deque` 栈模拟这个过程。
  - 指针 `curr` 一路向左走并将沿途节点压栈，走到 `null` 说明左子树已空；此时弹栈得到的节点就是当前应访问的“根”，收集其值后，把 `curr` 转向 `curr.right`，循环往复直到 `curr == null && stack.isEmpty()`。
- **最优解法（Java 17 · 显式栈迭代，面试首选）**：
```java
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode curr = root;
        while (curr != null || !stack.isEmpty()) {
            // 1. 一路向左深入，沿途节点压栈等待后续回溯访问
            while (curr != null) {
                stack.push(curr);
                curr = curr.left;
            }
            // 2. 左子树为空，弹出栈顶节点（中序访问时机）
            curr = stack.pop();
            res.add(curr.val);
            // 3. 转向处理当前节点的右子树
            curr = curr.right;
        }
        return res;
    }
}
```
- **追问 / 进阶解法**：
  1. **递归解法（最简基线，时间 `O(n)`，空间 `O(H)`）**：
```java
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        dfs(root, res);
        return res;
    }

    private void dfs(TreeNode node, List<Integer> res) {
        if (node == null) {
            return;
        }
        dfs(node.left, res);
        res.add(node.val);
        dfs(node.right, res);
    }
}
```
  2. **Morris 遍历（O(1) 额外空间，大厂进阶加分项）**：核心思想是借用「当前节点左子树最右节点（即中序前驱）」原本为空的 `right` 指针临时指回 `curr` 作为“回家的线索”；第二次回到 `curr` 时再把 `pred.right = null` 恢复原树结构，避免破坏输入。
```java
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        TreeNode curr = root;
        while (curr != null) {
            if (curr.left == null) {
                // 无左子树，直接收集当前节点并向右走（可能沿线索回到祖先）
                res.add(curr.val);
                curr = curr.right;
            } else {
                // 找 curr 左子树的最右节点（中序前驱）
                TreeNode pred = curr.left;
                while (pred.right != null && pred.right != curr) {
                    pred = pred.right;
                }
                if (pred.right == null) {
                    // 第一次到达 curr：建立线索，进入左子树
                    pred.right = curr;
                    curr = curr.left;
                } else {
                    // 第二次到达 curr：左子树已遍历完，拆除线索并收集 curr
                    pred.right = null;
                    res.add(curr.val);
                    curr = curr.right;
                }
            }
        }
        return res;
    }
}
```
- **复杂度分析**：
  - 迭代 & 递归：时间复杂度 `O(n)`（每个节点精确入栈/出栈各一次），空间复杂度 `O(H)`（`H` 为树高，平衡树 `O(log n)`，退化为链表时 `O(n)`）。
  - Morris：时间复杂度 `O(n)`（每条边最多被走两次：找前驱 + 正常下行），额外空间复杂度 `O(1)`（不含返回列表）。
- **易错点与边界条件**：
  1. **外层 `while` 条件漏掉 `curr != null`**：当根节点刚被弹出且栈已空，但根还有右子树时，若只写 `while (!stack.isEmpty())` 会直接漏掉整个右子树。
  2. **使用老旧的 `java.util.Stack`**：`Stack` 继承 `Vector`，每个方法都带 `synchronized` 锁开销，面试中 Java 后端应规范使用 `Deque<TreeNode> stack = new ArrayDeque<>()`。
  3. **Morris 遍历忘记拆除线索**：若不把 `pred.right = null` 还原，会改变原二叉树结构甚至形成环，导致判题机或后续调用死循环。
- **同类题与大厂变式**：
  - **144. 二叉树的前序遍历**：迭代版只需先弹栈收集，再依次压入 `right`、`left`（先右后左保证左先出栈）。
  - **145. 二叉树的后序遍历**：迭代版可记录 `prev` 判断右子树是否刚访问完，或「根右左」遍历后再反转结果列表。
  - **173. 二叉搜索树迭代器（高频工程题）**：把本题迭代中序的「一路向左压栈」拆成构造函数与 `next()` 懒加载，做到均摊 `O(1)` 时间、`O(H)` 空间。
- **30 秒面试口述模板**：
  > “中序遍历的递归版很直接，但为了避免极端退化树导致栈溢出，我直接写显式栈迭代版。思路是用一个指针 `curr` 配合 `ArrayDeque` 模拟系统栈：只要 `curr` 非空就一路向左压栈，走到底后弹出栈顶收集节点值，然后把 `curr` 切到它的右孩子继续循环。每个节点进出栈各一次，时间 `O(n)`，空间 `O(H)`。如果您需要 `O(1)` 额外空间，我也可以用 Morris 遍历通过前驱节点的空右指针搭线索实现，遍历完会恢复树结构。”

---

### 104. 二叉树的最大深度（简单 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 10^4`），返回其最大深度——即从根节点到最远叶子节点的最长路径上的**节点数**。
- **解题思路与洞察**：
  - 直观可以用「遍历思维」：从根出发带着 `depth` 向下走，每到一个节点就更新全局最大深度 `maxDepth`。
  - 更优雅的是「分解思维」：一棵树的最大深度，严格等于 `max(左子树最大深度, 右子树最大深度) + 1`，而空树深度天然是 `0`。
  - 这样函数变成无副作用的纯递归，逻辑压缩到 4 行，也是后续 **543 直径**、**110 平衡二叉树** 的直接地基。
- **最优解法（Java 17 · 分解思维后序 DFS）**：
```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int leftDepth = maxDepth(root.left);
        int rightDepth = maxDepth(root.right);
        return Math.max(leftDepth, rightDepth) + 1;
    }
}
```
- **追问 / 进阶解法（BFS 迭代法——面试官追问“树深 10 万条退化成链表导致 StackOverflow 怎么办？”）**：
```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        int depth = 0;
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
            depth++; // 每完整剥离一层，深度加 1
        }
        return depth;
    }
}
```
- **复杂度分析**：
  - DFS：时间 `O(n)`（每个节点访问一次），空间 `O(H)`（递归调用栈深度，最坏链状树 `O(n)`）。
  - BFS：时间 `O(n)`，空间 `O(W)`（`W` 为树的最大宽度，满二叉树最底层约 `n/2`，即最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **空树与单节点返回值**：空树返回 `0`，单节点（仅有 `root`）返回 `1`（按节点数计，不是边数）。
  2. **混淆 DFS 与 BFS 的最坏空间场景**：链状退化树下 DFS 空间 `O(n)` 而 BFS 仅 `O(1)`；相反，完全二叉树下 DFS 空间仅 `O(log n)` 而 BFS 需 `O(n)`。
  3. **BFS 忘记提前保存 `int size = queue.size()`**：把 `queue.size()` 直接写在 `for` 循环条件里会导致循环随着子节点入队不断拉长，层级错乱。
- **同类题与大厂变式**：
  - **111. 二叉树的最小深度（高频坑题）**：求根到**最近叶子节点**的距离；陷阱是单侧为空时不能直接 `min(0, rightDepth) + 1`，因为空分支不是叶子，若一侧为空必须取非空侧深度 `+ 1`（或 BFS 遇第一个叶子直接返回）。
  - **559. N 叉树的最大深度**：从左右孩子改为遍历 `children` 列表取最大深度 `+ 1`。
  - **110. 平衡二叉树**：在求高度的后序递归中，若任意子树不平衡直接返回 `-1` 提前剪枝，做到自底向上 `O(n)` 一次遍历。
- **30 秒面试口述模板**：
  > “这道题用分解思维最清晰：定义 `maxDepth(root)` 返回以 `root` 为根的子树最大深度，空节点返回 0，非空节点在后序位置取左右子树最大深度加 1 即可。时间 `O(n)`，空间 `O(H)`。如果线上数据可能出现极深的退化斜树担心递归栈溢出，我会改用 BFS 层序遍历按层计数，彻底规避递归栈风险。”

---

### 226. 翻转二叉树（简单 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 100`），原地交换每个节点的左右子树并返回翻转后的根节点。
- **解题思路与洞察**：
  - 翻转整棵二叉树等价于「把所有节点的 `left` 和 `right` 指针都互换一次」，与交换的先后顺序（先换父再换子，还是先换子再换父）无关。
  - 因此既可以用**前序遍历**（先交换当前节点的左右孩子，再递归翻转左右子树），也可以用**后序遍历**（先递归翻转左右子树，再把返回的新左/新右子树反挂到当前节点）。
  - 唯一要警惕的是**不要直接套中序遍历模板**：在左子树翻完后立刻交换左右指针，此时原来的左子树跑到了右边，接着调用 `invertTree(root.right)` 会把同一棵子树翻两次、而原右子树一次没翻！
- **最优解法（Java 17 · 前序递归）**：
```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        // 前序位置：先交换当前节点的左右孩子
        TreeNode temp = root.left;
        root.left = root.right;
        root.right = temp;
        // 递归翻转左右子树
        invertTree(root.left);
        invertTree(root.right);
        return root;
    }
}
```
- **追问 / 进阶解法（BFS 迭代原地翻转——防递归栈溢出）**：
```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();
            TreeNode temp = node.left;
            node.left = node.right;
            node.right = temp;
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        return root;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（每个节点精确交换一次左右指针）；空间复杂度：递归版 `O(H)`（栈深），BFS 迭代版 `O(W)`（队列最大宽度，最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **中序翻转踩坑**：若写成 `invertTree(root.left); swap; invertTree(root.right);` 会重复翻转原左子树并漏翻原右子树（若硬要用中序，第二次递归必须还是 `invertTree(root.left)`）。
  2. **后序写法忘记暂存**：写成 `root.left = invertTree(root.right); root.right = invertTree(root.left);` 会导致第二行拿到的 `root.left` 已被覆盖！必须先用局部变量 `TreeNode left = invertTree(root.left); TreeNode right = invertTree(root.right);` 再赋值。
  3. **空树与单边子树**：当 `root.left == null` 但 `root.right != null` 时，`swap` 依然正确，无需额外判断哪边为空。
- **同类题与大厂变式**：
  - **101. 对称二叉树**：不真正修改原树，而是同步双指针检查左子树是否是右子树的“翻转镜像”。
  - **951. 翻转等价二叉树（中等）**：允许选择性地翻转任意节点，判断两棵树能否变得完全相同；递归同时尝试「不翻转配对」或「翻转配对」。
  - **2415. 反转二叉树的奇数层（中等）**：只反转完美二叉树奇数层的**节点值**（不动指针），用双指针对称 DFS（传入 `left, right, depth`）或 BFS 最顺手。
- **30 秒面试口述模板**：
  > “翻转整棵树本质就是对每个节点交换一次左右孩子指针。我采用前序递归：遇到空节点返回 `null`，否则先用临时变量交换 `root.left` 和 `root.right`，再分别递归处理左右子树。这里注意不能直接套中序遍历，否则交换后右指针指向的是已经翻过的原左子树。时间 `O(n)`，空间 `O(H)`，需要防爆栈也可以无缝改成 BFS 迭代。”

---

### 101. 对称二叉树（简单 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `1 ~ 1000`），判断它是否关于中轴线左右镜像对称。
- **解题思路与洞察**：
  - 朴素想法可能是“把中序遍历结果求出来看是不是回文”，但这是**错的**！反例 `[1, 2, 2, 2, null, 2]`，中序都是 `[2, 2, 1, 2, 2]` 回文，结构却不对称。另一个朴素法是先深拷贝并翻转右子树再对比，多了额外空间与拷贝开销。
  - 核心洞察：对称性无法只靠单节点自己判断，必须**双指针同步对比**两棵子树 `left` 和 `right`。
  - 两棵子树互为镜像，当且仅当满足三个条件：① `left.val == right.val`；② 外侧互为镜像（`left.left` 对 `right.right`）；③ 内侧互为镜像（`left.right` 对 `right.left`）。
- **最优解法（Java 17 · 双指针同步递归）**：
```java
class Solution {
    public boolean isSymmetric(TreeNode root) {
        if (root == null) {
            return true;
        }
        return isMirror(root.left, root.right);
    }

    private boolean isMirror(TreeNode left, TreeNode right) {
        // 两者都为空，说明对称地同时走到底
        if (left == null && right == null) {
            return true;
        }
        // 仅一侧为空，或值不等，立即返回 false
        if (left == null || right == null || left.val != right.val) {
            return false;
        }
        // 外侧对偶 && 内侧对偶
        return isMirror(left.left, right.right) && isMirror(left.right, right.left);
    }
}
```
- **追问 / 进阶解法（迭代成对入队版——面试官常考“不用递归怎么写？”）**：
```java
class Solution {
    public boolean isSymmetric(TreeNode root) {
        if (root == null) {
            return true;
        }
        // 关键：必须用 LinkedList！ArrayDeque 禁止插入 null，否则抛 NullPointerException
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root.left);
        queue.offer(root.right);
        while (!queue.isEmpty()) {
            TreeNode u = queue.poll();
            TreeNode v = queue.poll();
            if (u == null && v == null) {
                continue;
            }
            if (u == null || v == null || u.val != v.val) {
                return false;
            }
            // 成对入队：外侧配对 + 内侧配对
            queue.offer(u.left);
            queue.offer(v.right);
            queue.offer(u.right);
            queue.offer(v.left);
        }
        return true;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（每个节点最多被成对比较一次）；空间复杂度：递归版 `O(H)`，迭代版 `O(n)`（队列最多存一整层成对节点）。
- **易错点与边界条件**：
  1. **Java 迭代版误用 `ArrayDeque` 存 `null`**：一旦叶子节点的 `null` 孩子被 `offer` 进 `ArrayDeque`，立刻抛 `NullPointerException`；必须用 `LinkedList` 或在入队前先判断空指针。
  2. **误用中序回文判断**：值全部相同但结构偏向一侧的树（如 `[1,2,2,2,null,2]`）中序结果仍是回文，必须同时比较结构与值。
  3. **空指针判断顺序**：必须先判 `left == null && right == null` 返回 `true`，再判 `left == null || right == null` 返回 `false`，最后才能安全解引用 `left.val != right.val`。
- **同类题与大厂变式**：
  - **100. 相同的树**：把配对方向从镜像（`left.left` vs `right.right`）改为同向（`p.left` vs `q.left` 且 `p.right` vs `q.right`）。
  - **572. 另一棵树的子树（高频）**：枚举 `root` 每个节点调用「100 相同的树」判断（`O(mn)`），进阶可用带空占位符的先序序列化 + KMP / 树哈希降到 `O(m + n)`。
  - **剑指 Offer 26. 树的子结构**：比 572 更宽容（不要求一路匹配到叶子，只要目标树 B 走空就返回 `true`）。
- **30 秒面试口述模板**：
  > “判断镜像对称不能靠中序回文，因为结构不同也可能值回文。我写一个双指针辅助函数 `isMirror(left, right)` 同步递归：两指针都空返回 `true`，单空或值不等返回 `false`，否则递归校验外侧 `(left.left, right.right)` 和内侧 `(left.right, right.left)` 是否同时对称。时间 `O(n)`，空间 `O(H)`。迭代版则用 `LinkedList` 成对入队弹出比较，这里特意不用 `ArrayDeque` 是因为它不允许存 `null`。”

---

### 543. 二叉树的直径（简单 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `1 ~ 10^4`），返回树中任意两节点之间最长路径的长度——长度以路径上的**边数**计算，路径可以不经过根节点。
- **解题思路与洞察**：
  - 朴素暴力：遍历树中每个节点作为路径的“最高拐点”，分别调用 `maxDepth(node.left) + maxDepth(node.right)` 求经过它的最长路径，再取全局最大。瓶颈在于每个节点反复重算子树深度，最坏退化成 `O(n^2)`。
  - 核心洞察：每一条简单路径在树中都唯一存在一个「最高拐点（LCA）」；经过拐点 `node` 的最长路径边数，恰好等于 **左子树最大深度（节点数）+ 右子树最大深度（节点数）**。
  - 因此只需在 **104 最大深度** 的后序递归里**顺手多写一行**：每次拿到 `leftDepth` 和 `rightDepth` 后，用 `leftDepth + rightDepth` 更新全局变量 `maxDiameter`，同时依旧向上返回 `Math.max(leftDepth, rightDepth) + 1`，一次后序遍历即可降到 `O(n)`！这也是困难题 **124 最大路径和** 的完美前哨战。
- **最优解法（Java 17 · 后序 DFS 顺便更新全局直径）**：
```java
class Solution {
    private int maxDiameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        maxDepth(root);
        return maxDiameter;
    }

    /**
     * 返回以 node 为根的子树最大深度（按节点数计），
     * 并在后序位置更新以 node 为最高拐点的最长路径边数。
     */
    private int maxDepth(TreeNode node) {
        if (node == null) {
            return 0;
        }
        int leftDepth = maxDepth(node.left);
        int rightDepth = maxDepth(node.right);
        // 经过 node 的路径边数 = 左深度 + 右深度（不需要 +1）
        maxDiameter = Math.max(maxDiameter, leftDepth + rightDepth);
        // 向上只能提供单边最大高度（节点数）
        return Math.max(leftDepth, rightDepth) + 1;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（每个节点仅访问一次，消除了重复求深度）；空间复杂度 `O(H)`（递归栈深度，最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **误把节点数当边数（多加了 1）**：例如 `root` 左右各挂 1 个叶子，`leftDepth = 1, rightDepth = 1`，路径有 3 个节点但只有 `1 + 1 = 2` 条边，切忌写成 `leftDepth + rightDepth + 1`。
  2. **误以为最长路径一定经过根节点**：若根只有极深的左子树且左子树分叉很宽、右子树为空，直径完全藏在左子树内部，所以必须在**每个节点**的后序位置都尝试更新 `maxDiameter`。
  3. **单节点边界**：树只有一个节点 `[1]` 时，`leftDepth = 0, rightDepth = 0`，直径为 `0`，初始化 `maxDiameter = 0` 恰好正确；切勿声明为 `static` 字段避免跨用例污染。
- **同类题与大厂变式**：
  - **124. 二叉树中的最大路径和（困难 · 必考升级版）**：把“每条边权为 1”换成“每个节点带可正可负的权值”，负增益子树需用 `Math.max(0, gain)` 剪枝，且 `maxSum` 初始化为 `Integer.MIN_VALUE`。
  - **687. 最长同值路径（中等）**：仅当子节点值等于当前节点值时才继承该侧长度（否则置 0），后序更新 `leftArrow + rightArrow`。
  - **1522. N 叉树的直径（中等）**：在每个节点收集所有子树深度中的**最大和次大值** `max1 + max2` 来更新全局直径。
  - **1245. 树的直径（无向无根树）**：任意点 BFS 找最远端点 `u`，再从 `u` 出发第二次 BFS 找最远端点 `v`，`dist(u, v)` 即为直径（两遍 BFS 经典结论）。
- **30 秒面试口述模板**：
  > “任意一条路径在二叉树里都有唯一的最高拐点，经过该拐点的最长路径边数就等于它左子树深度加右子树深度。如果对每个节点单独求深度是 `O(n^2)`，所以我们复用求最大深度的后序递归：函数向上返回当前子树的单边高度 `max(left, right) + 1`，同时在后序位置顺手用 `left + right` 更新全局最大直径。这样每个节点只访问一次，时间 `O(n)`，空间 `O(H)`。”

---

### 102. 二叉树的层序遍历（中等 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 2000`），按从上到下、每层从左到右的顺序逐层返回节点值的二维列表。
- **解题思路与洞察**：
  - 普通的队列 BFS 能做到「按层依次出队」，但如果直接 `while (!queue.isEmpty())` 逐个弹出，队列里会同时混着「当前层剩余节点」和「刚入队的下一层子节点」，无法切分哪几个节点属于同一层。
  - 核心洞察：每一轮外层循环开始时，队列中**恰好且全部**装的是当前这一层的所有节点！
  - 因此只需在每轮开头用一个局部变量 `int size = queue.size()` 把本层节点数**拍快照锁死**，内层精确循环 `size` 次弹出并收集本层节点，同时把它们的非空左右孩子入队，即可干净地按层切分。
- **最优解法（Java 17 · BFS 队列按层快照）**：
```java
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> res = new ArrayList<>();
        if (root == null) {
            return res;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            // 锁定当前层节点个数，避免受本轮新入队的下一层节点干扰
            int size = queue.size();
            List<Integer> level = new ArrayList<>(size);
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                level.add(node.val);
                if (node.left != null) {
                    queue.offer(node.left);
                }
                if (node.right != null) {
                    queue.offer(node.right);
                }
            }
            res.add(level);
        }
        return res;
    }
}
```
- **追问 / 进阶解法（DFS 携带 `depth` 参数——当树极宽但很浅、或面试官禁队列时）**：
```java
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> res = new ArrayList<>();
        dfs(root, 0, res);
        return res;
    }

    private void dfs(TreeNode node, int depth, List<List<Integer>> res) {
        if (node == null) {
            return;
        }
        // 首次到达该深度时初始化对应层的列表
        if (depth == res.size()) {
            res.add(new ArrayList<>());
        }
        res.get(depth).add(node.val);
        // 先左后右保证了同一层内的元素依然是从左到右有序追加
        dfs(node.left, depth + 1, res);
        dfs(node.right, depth + 1, res);
    }
}
```
- **复杂度分析**：
  - BFS：时间复杂度 `O(n)`（每个节点入队出队各一次），空间复杂度 `O(W)`（`W` 为最大层宽，满二叉树最底层为 `n/2`，即最坏 `O(n)`）。
  - DFS：时间复杂度 `O(n)`，额外空间复杂度 `O(H)`（不含返回列表）。
- **易错点与边界条件**：
  1. **空树未提前判空**：若 `root == null` 直接 `queue.offer(root)`，`ArrayDeque` 会直接抛出 `NullPointerException`。
  2. **把 `queue.size()` 写进 `for` 循环判断条件**：`for (int i = 0; i < queue.size(); i++)` 是经典致命 Bug，因为循环体内 `poll` 与 `offer` 会实时改变 `queue.size()`。
  3. **队列选型细节**：Java 后端面试推荐 `Queue<TreeNode> queue = new ArrayDeque<>()`（连续数组缓存友好、无节点包装对象 GC 压力），仅在需要放入 `null` 占位符时才换 `LinkedList`。
- **同类题与大厂变式**：
  - **103. 二叉树的锯齿形层序遍历（字节/美团超高频！）**：套用本题模板，加一个 `boolean leftToRight` 标志，奇数层用 `LinkedList` 头插（`addFirst`）或构造完 `Collections.reverse(level)`。
  - **107. 二叉树的层序遍历 II**：自底向上输出各层；正常 BFS 收集后调用 `Collections.reverse(res)` 即可。
  - **662. 二叉树最大宽度（中等 · 字节高频）**：给每个节点赋满二叉树堆编号（左 `2*idx`、右 `2*idx + 1`），为防长链编号溢出，每层开始前把该层所有节点编号统一减去队首偏移量 `base`。
  - **116 / 117. 填充每个节点的下一个右侧节点指针**：BFS 同层把 `prev.next = curr` 串联；进阶用已连好的上一层 `next` 指针构造下一层虚拟头链表做到 `O(1)` 空间。
- **30 秒面试口述模板**：
  > “层序遍历是标准 BFS 模板：先特判 `root == null` 返回空列表，再把根节点放进 `ArrayDeque`。外层 `while` 每轮先用局部变量 `size = queue.size()` 锁住当前层节点数量，内层精确弹出 `size` 个节点加入本层列表，并把非空左右孩子入队。每个节点进出队各一次，时间 `O(n)`，空间最坏 `O(n)`。如果面试官想按 DFS 写，也可以在先序递归里带 `depth` 参数按深度归桶。”

---

### 108. 将有序数组转换为二叉搜索树（简单 · 面试频率 ★★）

- **一句话题意**：给定严格递增的整数数组 `nums`（长度 `1 ~ 10^4`），将其构造成一棵**高度平衡**（任意节点左右子树高度差 `<= 1`）的二叉搜索树（BST）。
- **解题思路与洞察**：
  - 有序数组天然等价于一棵 BST 的**中序遍历结果**：任选一个下标 `mid` 作为根节点，其左侧元素全比它小（构成左子树），右侧元素全比它大（构成右子树），BST 性质自动成立。
  - 题目额外要求**高度平衡**：如果每次都选最左端元素当根，会退化成一条单边斜链表；要想左右子树节点数尽可能均分（相差不超过 1），最优解就是**每次取当前闭区间 `[left, right]` 的中点 `mid` 作为根**，然后递归分治构造 `[left, mid - 1]` 和 `[mid + 1, right]`。
  - 当区间长度为偶数时，选左中点 `left + (right - left) / 2` 或右中点 `left + (right - left + 1) / 2` 都严格满足高度平衡，均可通过。
- **最优解法（Java 17 · 闭区间分治递归）**：
```java
class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        return build(nums, 0, nums.length - 1);
    }

    private TreeNode build(int[] nums, int left, int right) {
        if (left > right) {
            return null;
        }
        // 统一使用防溢出中点写法
        int mid = left + (right - left) / 2;
        TreeNode root = new TreeNode(nums[mid]);
        root.left = build(nums, left, mid - 1);
        root.right = build(nums, mid + 1, right);
        return root;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（数组每个元素恰好创建一次 `TreeNode`）；空间复杂度 `O(log n)`（递归调用栈深度等于平衡树高度，不含返回树本身占用的 `O(n)` 空间）。
- **易错点与边界条件**：
  1. **区间开闭语义混用**：本代码严格坚持**左闭右闭 `[left, right]`**，因此终止条件必须是 `left > right`（注意当 `left == right` 时还有 1 个元素需要建节点，绝不能写成 `left >= right`！），且右区间起点是 `mid + 1`。
  2. **中点计算养成防溢出习惯**：虽然本题 `n <= 10^4` 不会溢出，但面试写 `left + (right - left) / 2` 而非 `(left + right) / 2` 是大厂代码规范加分项。
  3. **单元素与空数组**：`nums.length == 1` 时 `left = 0, right = 0, mid = 0`，左右递归触发 `0 > -1` 和 `1 > 0` 返回 `null`，恰好生成单节点树。
- **同类题与大厂变式**：
  - **109. 有序链表转换二叉搜索树（中等 · 面试常追问！）**：链表不能 `O(1)` 随机访问中点；做法一用快慢指针找中点分治 `O(n log n)`；最优做法二模拟中序遍历，先算长度 `n`，按左→根→右顺序推进链表全局指针 `curr`，做到 **`O(n)` 时间 + `O(log n)` 空间**！
  - **1382. 将二叉搜索树变平衡（中等）**：中序遍历把歪斜的 BST 转成有序数组，再直接套用本题 `108` 重建平衡 BST。
  - **105 / 106. 从遍历序列构造二叉树**：同样是闭区间 `[L, R]` 分治定位根、切分左右子区间建树。
- **30 秒面试口述模板**：
  > “有序数组就是 BST 的中序遍历序列。为了保证高度平衡，我用闭区间 `[left, right]` 做分治递归：每次取中点 `mid = left + (right - left) / 2` 作为根节点，保证左右子树节点数相差不超过 1，再递归构造 `[left, mid - 1]` 和 `[mid + 1, right]`，当 `left > right` 时返回 `null`。每个元素恰好建一次节点，时间 `O(n)`，递归栈空间 `O(log n)`。”

---

### 98. 验证二叉搜索树（中等 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `1 ~ 10^4`，值域覆盖完整 `int` 区间 `[-2^31, 2^31 - 1]`），判断其是否是严格有效的二叉搜索树（左子树所有节点值 `<` 根值 `<` 右子树所有节点值）。
- **解题思路与洞察**：
  - **最经典错误直觉**：只检查 `root.left.val < root.val && root.right.val > root.val` 并递归左右子树。这会漏判反例 `[5, 4, 6, null, null, 3, 7]`——节点 `3` 小于 `6` 局部合法，但它位于 `5` 的右子树中却小于 `5`，违反全局 BST 定义！
  - **最优思路一（自顶向下 · 上下界约束）**：把祖先施加的约束一路向下透传！每个节点都必须严格落在合法开区间 `(lower, upper)` 内；往左走时上界收紧为 `node.val`，往右走时下界收紧为 `node.val`。因节点值可能是 `Integer.MIN_VALUE / MAX_VALUE`，初始上下界必须用 `Long.MIN_VALUE` 和 `Long.MAX_VALUE`。
  - **最优思路二（中序遍历严格递增）**：合法 BST 的中序遍历序列**充要条件是严格单调递增**（不能相等！）。只需在中序遍历时记录上一个访问到的节点 `TreeNode prev`，一旦发现 `curr.val <= prev.val` 立刻剪枝返回 `false`；用 `TreeNode prev` 指针甚至能免疫 `long` 值域边界！
- **最优解法一（Java 17 · 上下界递归，使用 `long` 防边界撞车）**：
```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private boolean validate(TreeNode node, long lower, long upper) {
        if (node == null) {
            return true;
        }
        // 严格 BST 要求节点值严格处于开区间 (lower, upper)
        if (node.val <= lower || node.val >= upper) {
            return false;
        }
        // 左子树不能超过 node.val，右子树必须大于 node.val
        return validate(node.left, lower, node.val)
            && validate(node.right, node.val, upper);
    }
}
```
- **追问 / 进阶解法（中序遍历严格递增 · 迭代版，且用 `TreeNode prev` 彻底免疫所有值域边界）**：
```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode curr = root;
        TreeNode prev = null; // 相比 long 哨兵，节点指针即使面对 long 值域也永不撞界
        while (curr != null || !stack.isEmpty()) {
            while (curr != null) {
                stack.push(curr);
                curr = curr.left;
            }
            curr = stack.pop();
            if (prev != null && curr.val <= prev.val) {
                return false;
            }
            prev = curr;
            curr = curr.right;
        }
        return true;
    }
}
```
- **复杂度分析**：两种解法时间复杂度均为 `O(n)`（最坏遍历全树，发现违规可提前剪枝），空间复杂度均为 `O(H)`（递归栈或显式栈深度，最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **只检查父子局部大小关系**：忽略了“右子树里的深层左孙子节点必须仍大于祖先根”，这是面试现场最常见的失分点。
  2. **用 `Integer.MIN_VALUE / MAX_VALUE` 做初始上下界**：当测试用例为单节点 `[-2147483648]` 时，`node.val <= lower` 会误判为 `false`！必须用 `Long.MIN_VALUE / MAX_VALUE`（或者 `Integer` 包装类 `null` / `TreeNode prev`）。
  3. **相等元素处理错误**：BST 定义是**严格大于/小于**，出现重复值（如 `[2, 2, 2]`）不是合法 BST，条件必须是 `<=` 和 `>=` 而非 `<` 和 `>`。
- **同类题与大厂变式**：
  - **530 / 783. 二叉搜索树的最小绝对差**：中序遍历升序序列中，最小差值一定出现在**相邻两个遍历节点**之间，复用 `TreeNode prev` 边遍历边更新 `minDiff`。
  - **99. 恢复二叉搜索树（中等/偏难）**：BST 中恰好有两个节点被错误交换；中序遍历找出 1 对（相邻交换）或 2 对（不相邻交换）逆序对 `prev.val > curr.val`，记录第一个逆序的 `prev` 与最后一个逆序的 `curr` 并交换其 `val`。
  - **1373. 二叉搜索子树的最大键值和（困难）**：后序树形 DP，向上返回 4 元信息 `(isBST, minVal, maxVal, sum)`，统计整棵树里最大的合法 BST 子树和。
- **30 秒面试口述模板**：
  > “验证 BST 不能只比当前节点和左右孩子的大小，因为右子树的深层节点也必须大于上面的所有祖先。我有两种 `O(n)` 做法：一是自顶向下传合法开区间 `(lower, upper)`，因为节点值可能是 `Integer.MIN_VALUE` 或 `MAX_VALUE`，上下界必须用 `long`；二是利用 BST 中序严格递增的性质，用迭代中序配合一个 `TreeNode prev` 指针实时检查 `curr.val > prev.val`，既防爆栈又完全不依赖数值哨兵。”

---

### 230. 二叉搜索树中第 K 小的元素（中等 · 面试频率 ★★★）

- **一句话题意**：给定一棵合法 BST 的根节点 `root`（节点数 `n <= 10^4`）与正整数 `k`（`1 <= k <= n`），返回其中第 `k` 小的元素值。
- **解题思路与洞察**：
  - 朴素做法：中序遍历把所有 `n` 个节点值存进 `List`，再返回 `list.get(k - 1)`。瓶颈是即便 `k = 1`，也白白遍历了全部 `n` 个节点且额外占用了 `O(n)` 的列表空间。
  - 核心洞察：BST 中序遍历天然按从小到大产出元素，我们只需要在中序遍历到第 `k` 个节点时**立刻提前终止返回**！
  - 用 **94 题的迭代中序栈** 写比递归更优雅：不用维护跨层实例变量或靠 `if (k == 0) return;` 层层空转退栈，每弹栈一次 `--k`，减到 `0` 直接 `return curr.val`，时间精确优化到 **`O(H + k)`**！
- **最优解法（Java 17 · 迭代中序提前终止）**：
```java
class Solution {
    public int kthSmallest(TreeNode root, int k) {
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode curr = root;
        while (curr != null || !stack.isEmpty()) {
            while (curr != null) {
                stack.push(curr);
                curr = curr.left;
            }
            curr = stack.pop();
            // 每次弹栈恰好按从小到大顺序产出下一个元素
            if (--k == 0) {
                return curr.val;
            }
            curr = curr.right;
        }
        return -1; // 题目保证 1 <= k <= n，正常不会到达
    }
}
```
- **追问 / 进阶解法（力扣原题进阶追问 · 面试必问！）**：
  - **面试官追问**：“如果这棵 BST **经常被修改**（频繁插入/删除节点），并且需要**高频查询第 k 小**，如何优化？”
  - **回答要点（名次树 / Order Statistic Tree 思想）**：
    1. 瓶颈在于每次查询仍需 `O(H + k)`，如果 `k` 接近 `n`，单次查询退化为 `O(n)`。
    2. 改造思路：在每个节点上额外维护一个字段 `size`（以该节点为根的子树总结点数），在每次插入/删除沿路回溯时同步维护祖先的 `size`（均摊 `O(H)`）。
    3. 查询第 `k` 小就能像二分查找一样直接定位，单次查询降至 **`O(H)`**（若用红黑树 / AVL 保持平衡则严格 **`O(log n)`**）：
```java
// 进阶追问核心查找逻辑（假设节点维护了子树大小 size）
private int queryKth(AugNode node, int k) {
    while (node != null) {
        int leftSize = (node.left == null) ? 0 : node.left.size;
        if (k <= leftSize) {
            node = node.left;              // 第 k 小在左子树
        } else if (k == leftSize + 1) {
            return node.val;               // 命中当前节点
        } else {
            k -= (leftSize + 1);           // 跳过左子树和当前根，去右子树找剩余名次
            node = node.right;
        }
    }
    return -1;
}
```
- **复杂度分析**：
  - 迭代中序版：时间复杂度 `O(H + k)`（先花 `O(H)` 沉到最左叶子，再弹出 `k` 个节点即停，无需遍历整棵树）；空间复杂度 `O(H)`（栈深）。
  - 维护子树大小平衡树版：单次插入/删除/查询均为 `O(log n)`。
- **易错点与边界条件**：
  1. **写成 `k-- == 0` 导致偏移 1 位**：题目 `k` 是从 `1` 开始计数的（1-indexed），弹第一个元素时需先减再判（`--k == 0`），写成 `k-- == 0` 会错返第 `k + 1` 小（且 `k == n` 时直接越界返回 `-1`）。
  2. **递归写法忘记提前剪枝**：如果写递归中序，必须在入口加 `if (node == null || k == 0) return;`，否则找到答案后仍会继续遍历右子树浪费时间。
  3. **进阶追问漏提“树不平衡会退化”**：答出维护 `subTreeSize` 后，顺口补一句“配合 AVL/红黑树自平衡可保证 `H = O(log n)`”，面试官会立刻觉得你基础扎实。
- **同类题与大厂变式**：
  - **538 / 1038. 把二叉搜索树转换为累加树**：反向中序遍历（右 → 根 → 左）从大到小累加前缀和。
  - **剑指 Offer 54. 二叉搜索树的第 k 大节点**：把本题中序方向镜像成「右 → 根 → 左」，同样 `--k == 0` 提前返回。
  - **173. 二叉搜索树迭代器**：同样的迭代中序栈拆分成按需拉取流式接口。
- **30 秒面试口述模板**：
  > “利用 BST 中序遍历严格升序的性质，不需要把整棵树收集成数组再取第 `k` 个，直接用迭代中序栈一边弹出节点一边对 `k` 递减，一旦 `--k == 0` 立刻返回当前节点值。这样只需走下左链再弹 `k` 次，时间 `O(H + k)`，空间 `O(H)`。如果业务上这棵树频繁增删且高频查第 `k` 小，我会在节点上扩展维护子树节点数 `size`，查询时比较 `k` 和左子树大小决定往左还是往右走，配合平衡树可以把增删查都降到 `O(log n)`。”

---

### 199. 二叉树的右视图（中等 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 100`），想象你站在树的右侧从上到下看，返回每一层你能看到的最右侧节点值列表。
- **解题思路与洞察**：
  - **常见直觉陷阱**：以为“只要从 `root` 一直沿着 `root.right` 往下走就行”！反例 `[1, 2, 3, 4]`——第 2 层右边没有节点，但左子树伸到了第 2 层，所以从右侧看过去能透过空隙看到节点 `4`，答案是 `[1, 3, 4]` 而不是 `[1, 3]`。
  - **最优思路一（BFS 层序遍历）**：问题本质就是「返回每一层的**最后一个节点**」。直接复用 **102 层序遍历** 模板，每层循环到 `i == size - 1` 时把该节点值加入答案即可，直白零脑力负担。
  - **最优思路二（DFS 「根 → 右 → 左」先序遍历）**：既然每层只要最右边的那一个节点，我们优先递归右子树再递归左子树，同时携带当前深度 `depth`。因为**总是先走右边**，所以每个深度 `depth` **第一次**被访问到的节点（即满足 `depth == res.size()`），必然就是该层最右侧的节点！
- **最优解法一（Java 17 · BFS 层序取每层末尾）**：
```java
class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) {
            return res;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                // 当前层最后一个出队的节点即为该层最右节点
                if (i == size - 1) {
                    res.add(node.val);
                }
                if (node.left != null) {
                    queue.offer(node.left);
                }
                if (node.right != null) {
                    queue.offer(node.right);
                }
            }
        }
        return res;
    }
}
```
- **追问 / 进阶解法（DFS 「根 → 右 → 左」· 代码极简，面试官极爱追问两种写法对比）**：
```java
class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        dfs(root, 0, res);
        return res;
    }

    private void dfs(TreeNode node, int depth, List<Integer> res) {
        if (node == null) {
            return;
        }
        // 优先访问右子树，因此某深度首次到达时（depth == res.size()）必为该层最右节点
        if (depth == res.size()) {
            res.add(node.val);
        }
        dfs(node.right, depth + 1, res);
        dfs(node.left, depth + 1, res);
    }
}
```
- **复杂度分析**：
  - BFS：时间复杂度 `O(n)`，空间复杂度 `O(W)`（队列最大宽度，满二叉树最坏 `O(n)`）。
  - DFS：时间复杂度 `O(n)`，空间复杂度 `O(H)`（递归栈深度，平衡树仅 `O(log n)`，退化斜树最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **只走右链忽略更深的左子树**：这是最典型错误，一定要用反例 `[1, 2, 3, 4]` 自查。
  2. **DFS 先递归 `left` 再递归 `right`**：如果顺序写反，变成「左视图」了；若想维持先左后右，则需在到达每层时不断覆写 `res.set(depth, node.val)`（逻辑不如先右后左简洁）。
  3. **空树输入 `root == null`**：BFS 必须提前判空返回空列表，DFS 在入口 `node == null` 直接 `return` 自动返回空列表。
- **同类题与大厂变式**：
  - **513. 找树左下角的值（中等）**：BFS 时先入队 `right` 再入队 `left`，最后一个出队的就是最底层最左节点；或 DFS 先左后右记录首次达到的 `maxDepth`。
  - **515. 在每个树行中找最大值（中等）**：BFS 每层内维护 `int levelMax = Integer.MIN_VALUE`。
  - **545. 二叉树的边界（中等 · 字节/微软高频）**：逆时针收集「左边界（不含叶）+ 所有叶子 + 逆序右边界（不含叶）」，注意区分“左边界”与“左视图”的细微差别！
- **30 秒面试口述模板**：
  > “右视图不能简单一路走 `right`，因为左子树可能比右子树更深、在更底层露出来。这道题本质是取每一层的最右节点，有两种 `O(n)` 解法：BFS 层序遍历每层锁 `size`，取 `i == size - 1` 的元素；或者用 DFS 按「根 → 右 → 左」顺序遍历并传 `depth`，因为每次都优先探右子树，所以当 `depth == res.size()` 首次到达该层时遇到的节点就是最右节点。满二叉树下 DFS 空间 `O(log n)` 更省，偏斜树下 BFS 不会爆栈。”

---

### 114. 二叉树展开为链表（中等 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 2000`），将其原地展开为一个与**先序遍历顺序相同**的单链表，链表中所有节点 `right` 指向下一节点、`left` 全部置为 `null`；进阶要求 `O(1)` 额外空间。
- **解题思路与洞察**：
  - 朴素做法：先做一遍先序遍历把所有节点按序放进 `List<TreeNode>`，再遍历列表依次把 `list.get(i).right = list.get(i + 1)`、`left = null`。时间 `O(n)`，但空间 `O(n)`，达不到面试官要求的 `O(1)` 原地空间。
  - **O(1) 空间核心洞察（寻找左子树最右前驱法，思想与 Morris 同源）**：在先序遍历「根 → 左子树 → 右子树」中，当前节点 `curr` 的右子树 `curr.right` 紧跟在**左子树最后一个被访问的节点**之后——而这个节点恰好就是**左子树一路向右走到底的最右节点 `pred`**！
  - 因此对于每个有左子树的 `curr`：找到左子树最右节点 `pred`，把 `curr.right` 整坨挂到 `pred.right`，再把 `curr.left` 挪到 `curr.right` 并置 `curr.left = null`，随后 `curr = curr.right` 往后推进。虽然内层有 `while` 找 `pred`，但左子树右脊上的每个节点只会充当一次 `pred`（之后 `curr.left` 立刻清空，永不再进入左侧），所以总时间仍是严格 `O(n)`、额外空间严格 `O(1)`！
- **最优解法（Java 17 · O(1) 空间前驱拼接法，面试王炸）**：
```java
class Solution {
    public void flatten(TreeNode root) {
        TreeNode curr = root;
        while (curr != null) {
            if (curr.left != null) {
                // 1. 寻找左子树最右节点（即先序遍历中 curr.right 的直接前驱）
                TreeNode pred = curr.left;
                while (pred.right != null) {
                    pred = pred.right;
                }
                // 2. 把原右子树接到前驱节点右侧，防止丢失原右子树
                pred.right = curr.right;
                // 3. 把左子树整体搬移到右指针，并彻底断开左指针
                curr.right = curr.left;
                curr.left = null;
            }
            // 4. 沿展开后的右链继续向后推进
            curr = curr.right;
        }
    }
}
```
- **追问 / 进阶解法（逆后序递归头插法：「右 → 左 → 根」，代码极简且思维巧妙）**：
  - 为什么不能直接正向先序递归改指针？因为改写 `root.right = root.left` 时会冲掉原本还没访问的 `root.right`！
  - 反过来想：先序是「根 → 左 → 右」，如果我们倒着按 **「右 → 左 → 根」** 访问节点，并用全局指针 `nextHead` 记录已经拼好的后缀链表头，就能安全地用头插法从链表尾巴一路倒拼回根节点！
```java
class Solution {
    private TreeNode nextHead = null; // 指向已经展开好的右半段链表头节点

    public void flatten(TreeNode root) {
        if (root == null) {
            return;
        }
        // 逆先序（右 -> 左 -> 根），倒着头插不会覆盖尚未访问的右子树
        flatten(root.right);
        flatten(root.left);
        root.right = nextHead;
        root.left = null;
        nextHead = root;
    }
}
```
- **复杂度分析**：
  - 前驱拼接法：时间复杂度 `O(n)`（每个节点最多被 `curr` 访问一次、被 `pred` 路过一次），额外空间复杂度 `O(1)`。
  - 逆后序递归法：时间复杂度 `O(n)`，空间复杂度 `O(H)`（递归栈深度，最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **忘记清空 `curr.left = null`**：只挂好了 `right` 指针却忘了断掉 `left`，展开后仍是树而非单链表，必定 WA。
  2. **指针赋值顺序写反导致丢失原右子树**：必须先执行 `pred.right = curr.right;`，再执行 `curr.right = curr.left;`，最后才 `curr.left = null;`。
  3. **空树或全右链树**：`root == null` 时 `while (curr != null)` 直接跳过；若只有右链，每次跳过 `if` 直接 `curr = curr.right`，零额外操作。
- **同类题与大厂变式**：
  - **426. 将二叉搜索树转化为排序的双向链表（剑指 Offer 36 · 大厂超高频！）**：中序遍历维护 `head` 和 `prev`，连接 `prev.right = curr; curr.left = prev;`，最后把首尾连成循环双向链表。
  - **897. 递增顺序搜索树（简单）**：把 BST 按**中序**展开为只有右节点的递增单链表，用虚拟头节点 `dummy` 配合 `prev` 指针中序串联，同样要置 `curr.left = null` 防止成环！
  - **430. 扁平化多级双向链表（中等）**：把 `child` 当左子树、`next` 当右子树，本质与本题 114 完全同构，只是多了维护 `prev` 双向指针。
- **30 秒面试口述模板**：
  > “不用额外数组存储先序序列，我可以用 `O(1)` 额外空间原地展开。观察先序顺序「根 → 左子树 → 右子树」，右子树恰好接在左子树最后一个访问节点后面，而这个节点就是左子树一路向右的最右节点 `pred`。所以我用指针 `curr` 从根推进：只要有左子树，就找到 `pred`，把 `curr.right` 接到 `pred.right`，再把 `curr.left` 移到 `curr.right` 并清空 `curr.left`，然后 `curr = curr.right`。每个节点最多被访问两次，时间 `O(n)`，空间 `O(1)`。如果追求代码极简，也可以按「右 → 左 → 根」逆先序递归头插。”

---

### 105. 从前序与中序遍历序列构造二叉树（中等 · 面试频率 ★★★）

- **一句话题意**：给定一棵无重复元素二叉树的前序遍历数组 `preorder` 和中序遍历数组 `inorder`（长度均为 `1 ~ 3000`），重建并返回这棵二叉树。
- **解题思路与洞察**：
  - 核心规律：前序遍历的结构是 `[根 | 左子树 | 右子树]`，中序遍历的结构是 `[左子树 | 根 | 右子树]`。因此前序区间的第一个元素 `preorder[preL]` 就是当前子树的根节点；在 `inorder` 中找到这个根的位置 `inRoot`，就能精确算出左子树的节点个数 `leftSize = inRoot - inL`，从而同时把前序和中序都一刀切成左右两半，递归建树！
  - 朴素实现的瓶颈：每层递归都在 `inorder` 里线性扫描找 `rootVal`，最坏（链状树）会退化成 `O(n^2)`；另外如果用 `Arrays.copyOfRange` 切片数组，还会造成 `O(n^2)` 的额外拷贝开销。
  - 最优优化：① 入口先用 `HashMap<Integer, Integer>` 一次性预处理 `inorder` 的「值 → 下标」映射，把每层查找根的位置降到 **`O(1)`**；② 递归只传闭区间下标 `(preL, preR, inL, inR)`，零数组拷贝，总时间降至严格 `O(n)`！
- **最优解法（Java 17 · `HashMap` O(1) 定位 + 闭区间分治）**：
```java
class Solution {
    private Map<Integer, Integer> inIndexMap;

    public TreeNode buildTree(int[] preorder, int[] inorder) {
        int n = inorder.length;
        // 预设容量避免 HashMap 频繁扩容
        inIndexMap = new HashMap<>(n * 2);
        for (int i = 0; i < n; i++) {
            inIndexMap.put(inorder[i], i);
        }
        return build(preorder, 0, n - 1, 0, n - 1);
    }

    private TreeNode build(int[] preorder, int preL, int preR, int inL, int inR) {
        if (preL > preR) {
            return null;
        }
        // 1. 前序左端点即当前子树的根节点
        int rootVal = preorder[preL];
        // 2. O(1) 定位根在中序中的下标，并算出左子树节点总数
        int inRoot = inIndexMap.get(rootVal);
        int leftSize = inRoot - inL;

        TreeNode root = new TreeNode(rootVal);
        // 3. 按闭区间严格切分左右子树（验证长度：左 leftSize 个，右剩余全部）
        root.left = build(preorder, preL + 1, preL + leftSize, inL, inRoot - 1);
        root.right = build(preorder, preL + leftSize + 1, preR, inRoot + 1, inR);
        return root;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（建 `HashMap` `O(n)` + 每个节点恰好构造一次且定位根 `O(1)`）；空间复杂度 `O(n)`（`HashMap` 占 `O(n)` + 递归栈 `O(H)`，总计 `O(n)`）。
- **易错点与边界条件**：
  1. **把 `inRoot` 直接当成 `leftSize` 使用**：只有第一层递归时 `inL == 0`，进入右子树后 `inL > 0`！必须用相对长度 **`leftSize = inRoot - inL`** 来推算前序右边界 `preL + leftSize`，绝不能直接写 `preL + inRoot`！
  2. **前序左右子区间切错 1 位**：口算校验法——左区间长度 `(preL + leftSize) - (preL + 1) + 1 = leftSize`，右区间起点紧接其后 `preL + leftSize + 1`，与 `inRoot - 1` / `inRoot + 1` 一一对应。
  3. **面试追问：“如果树中有重复元素，还能唯一还原吗？”**：不能！因为 `inorder` 中出现多个相同值时无法确定哪一个是当前子树的根，对应的形态不唯一（例如前序 `[2, 2]`、中序 `[2, 2]` 既可以是左斜树也可以是右斜树）。
- **同类题与大厂变式**：
  - **106. 从中序与后序遍历序列构造二叉树（高频同胞题）**：后序末尾 `postorder[postR]` 是根，依然用 `HashMap` 定位 `inRoot` 并算 `leftSize = inRoot - inL`，左子树后序区间 `[postL, postL + leftSize - 1]`，右子树 `[postL + leftSize, postR - 1]`。
  - **889. 根据前序和后序遍历构造二叉树（中等）**：没有中序无法唯一确定（单孩子分不清左右），任选一个合法解：把 `preorder[preL + 1]` 当作左子树根节点，去 `postorder` 里找它的下标确定 `leftSize`。
  - **1008. 前序遍历构造二叉搜索树（中等）**：BST 的中序天然有序，无需 `HashMap`，直接维护全局前序下标 + 上下界 `(lower, upper)` 做到 `O(n)` 时间一次构造！
  - **297. 二叉树的序列化与反序列化（困难 · 大厂常考）**：带 `null` 占位符的单一路先序遍历或层序遍历就能唯一还原含重复元素的任意二叉树。
- **30 秒面试口述模板**：
  > “前序的第一个元素一定是当前子树的根，用它去中序里找到根的位置 `inRoot`，就能把中序切成左右子树并算出左子树节点数 `leftSize = inRoot - inL`，进而把前序也精确切分后递归建树。为了避免每层线性查找导致 `O(n^2)` 退化，以及避免数组切片拷贝，我先用 `HashMap` 缓存中序的值到下标映射实现 `O(1)` 定位，递归只传闭区间下标。总时间 `O(n)`，空间 `O(n)`。”

---

### 437. 路径总和 III（中等 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `0 ~ 1000`，节点值 `[-10^9, 10^9]`）与目标和 `targetSum`，求所有**方向只能从父节点向下到子节点**（无需从根开始，也无需在叶子结束）且路径节点值之和等于 `targetSum` 的路径总数。
- **解题思路与洞察**：
  - **朴素暴力（双重 DFS）**：外层 DFS 枚举每个节点作为路径起点，内层 DFS 从该起点一路向下累加统计等于 `targetSum` 的路径数。瓶颈是对同一条长链的每个前缀重复求和，最坏（链状树）时间复杂度 `O(n^2)`。
  - **最优洞察（把「560 和为 K 的子数组」搬到树上！）**：由于路径**严格单向向下**，任意一段合法路径 `(u → ... → v)` 的节点和，等价于「从根到 `v` 的前缀和 `currSum`」减去「从根到 `u` 父节点的前缀和 `prevSum`」！
  - 因此只需一次 DFS，用 `HashMap<Long, Integer>` 记录**当前从根到当前节点这条祖先链上**各个前缀和出现的次数：
    1. 到达节点 `node`，更新 `currSum += node.val`（**必须用 `long`**！1000 个 `10^9` 累加高达 `10^12`，`int` 必溢出！）。
    2. 先查 `prefixCount.getOrDefault(currSum - targetSum, 0)`，即为以 `node` 为终点的合法路径数。
    3. 再把 `currSum` 计数 `+1`，递归左右子树。
    4. **后序位置必须回溯 `count - 1`**！否则左子树算完的前缀和会残留在 `HashMap` 里，导致右子树误把左子树分支当成自己的祖先，跨子树串味！
- **最优解法（Java 17 · 树上前缀和 + `HashMap` + 回溯，`long` 防溢出）**：
```java
class Solution {
    private Map<Long, Integer> prefixCount;

    public int pathSum(TreeNode root, int targetSum) {
        prefixCount = new HashMap<>();
        // 空路径前缀和为 0 出现 1 次，确保从根节点出发的合法路径能被统计到
        prefixCount.put(0L, 1);
        return dfs(root, 0L, targetSum);
    }

    private int dfs(TreeNode node, long currSum, int targetSum) {
        if (node == null) {
            return 0;
        }
        // currSum 为 long，自动触发整型提升，彻底杜绝 1000 * 10^9 溢出
        currSum += node.val;

        // 1. 先查询以当前节点为终点的合法路径数（必须在放入 currSum 之前，防止 targetSum == 0 时自匹配）
        int count = prefixCount.getOrDefault(currSum - targetSum, 0);

        // 2. 将当前前缀和加入当前祖先路径计数
        prefixCount.put(currSum, prefixCount.getOrDefault(currSum, 0) + 1);

        // 3. 向下探索左右子树
        count += dfs(node.left, currSum, targetSum);
        count += dfs(node.right, currSum, targetSum);

        // 4. 后序位置回溯减 1：离开当前子树时恢复现场，避免污染兄弟分支
        prefixCount.put(currSum, prefixCount.get(currSum) - 1);
        return count;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（每个节点访问一次，`HashMap` 查改均摊 `O(1)`）；空间复杂度 `O(H)`（递归栈深度与 `HashMap` 中同时存在的前缀和个数均不超过树高 `H`，最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **用 `int` 存前缀和导致溢出 WA（本题头号杀手！）**：力扣专门构造了节点值全为 `10^9` 的长链用例，累加超 `2^31 - 1` 后变负数，直接算错。`currSum` 和 `Map` 的 Key 必须都是 `Long` / `long`，初始化用 `0L`。
  2. **先 `put(currSum)` 再查询 `currSum - targetSum`**：一旦 `targetSum == 0`，刚放进去的自己会匹配自己（算出长度为 0 的空路径），导致所有节点都多算 1 条！必须严格坚持 **「先查后插」**。
  3. **忘记初始化 `prefixCount.put(0L, 1)` 或忘记后序回溯减 1**：少了 `put(0L, 1)` 会漏掉所有从根节点起步的路径；少了回溯减 1 会把左子树路径和串到右子树里多算路径。
- **同类题与大厂变式**：
  - **560. 和为 K 的子数组（Hot100 必刷前置题）**：一维数组版前缀和 + `HashMap`，本题就是 560 题加了一步“离开子树时回溯减 1”。
  - **112. 路径总和（简单）**：判断是否存在从**根到叶子**的路径和等于 `targetSum`；注意必须是真叶子（`left == null && right == null`），不能走到空节点判 `target == 0`。
  - **113. 路径总和 II（中等）**：输出所有从根到叶子且和等于 `targetSum` 的具体路径列表，标准 DFS + `path` 列表回溯。
  - **124. 二叉树中的最大路径和（困难）**：允许路径**拐弯（不限单向向下）**，前缀和失效，必须改用后序树形 DP。
- **30 秒面试口述模板**：
  > “暴力枚举每个节点当起点再往下搜是 `O(n^2)`。因为题目要求路径只能单向向下，这本质就是把一维数组的「和为 K 的子数组」搬到了树上：用 DFS 维护从根到当前节点的前缀和 `currSum`，配合 `HashMap` 记录当前祖先链上各前缀和出现次数。核心有三个细节：一是前缀和用 `long` 防止 `10^9` 累加溢出，且初始化放入 `(0L, 1)`；二是先查 `currSum - targetSum` 再插入 `currSum`，避免 `targetSum == 0` 时自匹配；三是离开当前节点时在后序位置把计数减 1 回溯，防止左子树污染右子树。时间 `O(n)`，空间 `O(H)`。”

---

### 236. 二叉树的最近公共祖先（中等 · 面试频率 ★★★）

- **一句话题意**：给定二叉树根节点 `root`（节点数 `2 ~ 10^5`，节点值互不相同）以及树中必然存在的两个不同节点 `p`、`q`，返回它们的最近公共祖先（LCA，一个节点也可以是它自己的祖先）。
- **解题思路与洞察**：
  - 朴素做法：先 DFS 一遍用 `HashMap<TreeNode, TreeNode>` 记录每个节点的父指针，再从 `p` 一路向上爬到根把祖先放进 `HashSet`，最后从 `q` 向上爬遇到的第一个在 `HashSet` 里的节点就是 LCA。时间 `O(n)`，但多用了父指针表和集合。
  - **最优分解思维（自底向上汇报信号）**：重新定义函数 `lowestCommonAncestor(root, p, q)` 的语义——**在以 `root` 为根的子树中寻找 `p` 和 `q`**：
    - 如果 `root == null`，啥也没找到，返回 `null`；
    - 如果 `root == p || root == q`，直接返回 `root`（注意：即便另一个节点藏在 `root` 下方，由于题目保证 `p`、`q` 都在树中，外层另一分支必然全返 `null`，最终 `root` 会一路原样透传到顶成为真正 LCA！）；
    - 否则递归问左右子树拿到 `left` 和 `right`：
      - 若 `left != null && right != null`，说明 `p`、`q` 分别落在了当前 `root` 的左右两侧，当前 `root` 就是它俩首次汇合的最近公共祖先，返回 `root`！
      - 若仅一侧非空（另一侧为 `null`），说明两个目标都在非空那一侧（或者只找到其中一个），原样向上透传该非空结果；若两侧全空则返回 `null`。
- **最优解法（Java 17 · 后序分解递归，极简经典）**：
```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        // 走到空节点，或者命中 p / q 本身，直接向上汇报
        if (root == null || root == p || root == q) {
            return root;
        }
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);
        // p、q 分居左右子树，当前 root 即为首次汇合的最近公共祖先
        if (left != null && right != null) {
            return root;
        }
        // 仅一侧非空（已找到 LCA 或单个目标），透传向上；均为空则返回 null
        return left != null ? left : right;
    }
}
```
- **追问 / 进阶解法（字节/阿里超高频追问 · LC 1644：“如果 `p` 或 `q` 可能不在树中怎么办？”）**：
  - **关键陷阱**：如果 `p` 在树中但 `q` 不在树中，上面那份代码因为看到 `root == p` 就**提前 `return root`**，没有确认 `q` 是否存在，会错误返回 `p`（正确应返回 `null`）！
  - **破解之道**：**绝不在前序位置提前返回**，先完整后序递归左右子树，并用布尔标记确认 `p` 和 `q` 都真实存在：
```java
class SolutionFollowUp {
    private boolean foundP = false;
    private boolean foundQ = false;

    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        TreeNode lca = dfs(root, p, q);
        return (foundP && foundQ) ? lca : null;
    }

    private TreeNode dfs(TreeNode node, TreeNode p, TreeNode q) {
        if (node == null) {
            return null;
        }
        // 必须先彻底遍历左右子树，不能在前序提前剪枝
        TreeNode left = dfs(node.left, p, q);
        TreeNode right = dfs(node.right, p, q);
        if (node == p) {
            foundP = true;
            return node;
        }
        if (node == q) {
            foundQ = true;
            return node;
        }
        if (left != null && right != null) {
            return node;
        }
        return left != null ? left : right;
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（最坏每个节点访问一次）；空间复杂度 `O(H)`（递归栈深度，退化斜树最坏 `O(n)`）。
- **易错点与边界条件**：
  1. **不理解为什么 `p` 是 `q` 的祖先时提前返回仍正确**：面试官几乎必问这一点！核心前提是「题目保证 `p`、`q` 均存在于树中」；若去掉该前提就必须改写成上面的全后序追踪版（LC 1644）。
  2. **比较节点时误用 `root.val == p.val` 代替引用比较**：虽然本题保证值互不相同，但工程规范与防重复值场景下应坚持用引用比较 `root == p || root == q`。
  3. **多组查询场景的追问**：如果同一棵静态树要查 10 万次不同 `(p, q)` 的 LCA，单次 `O(n)` 会超时；应提一下工程优化——预处理父指针跳表（**树上倍增 Binary Lifting**）或欧拉序转 RMQ，单次查询降至 `O(log n)` / `O(1)`。
- **同类题与大厂变式**：
  - **235. 二叉搜索树的最近公共祖先（高频）**：利用 BST 有序性，迭代从根往下走：若 `p, q` 都小于 `curr` 往左走，都大于 `curr` 往右走，否则一左一右（或命中自身）当前 `curr` 就是 LCA！做到 `O(H)` 时间 + **`O(1)` 空间**。
  - **1644. 二叉树的最近公共祖先 II**：不保证 `p`、`q` 都在树中（见上方进阶代码）。
  - **1650. 二叉树的最近公共祖先 III（带 `parent` 指针，字节常考！）**：无需给 `root`，把两条向上找父节点的链当成「**160 相交链表**」，双指针 `a = (a == null) ? q : a.parent` 走两圈直接 `O(H)` 时间 + `O(1)` 空间相交！
  - **1676. 二叉树的最近公共祖先 IV（K 个节点的 LCA）**：把所有目标节点放进 `HashSet`，把条件 `root == p || root == q` 替换成 `targetSet.contains(root)`，其余代码一字不改！
- **30 秒面试口述模板**：
  > “这道题用后序分解思维非常简洁：定义递归函数在当前子树里找 `p` 或 `q`。遇到 `null` 返回 `null`，遇到 `p` 或 `q` 就直接向上返回它自己；否则递归拿到左右子树的结果 `left` 和 `right`。如果左右都非空，说明 `p`、`q` 分居两侧，当前 `root` 就是最近公共祖先；如果只有一侧非空，说明目标全在那一侧，直接把非空结果往上透传即可。因为题目保证 `p`、`q` 必存在，哪怕 `p` 是 `q` 的祖先，提前返回 `p` 也能一路透传到顶。时间 `O(n)`，空间 `O(H)`。如果题目不保证两者都在树中，我再把早停改成全后序遍历并用两个布尔值兜底。”

---

### 124. 二叉树中的最大路径和（困难 · 面试频率 ★★★）

- **一句话题意**：给定非空二叉树根节点 `root`（节点数 `1 ~ 3 * 10^4`，节点值 `[-1000, 1000]`），求树中任意一条**非空简单路径**（可起止于任意节点、每个节点最多经过一次、无需经过根）的节点值之和的最大值。
- **解题思路与洞察**：
  - **对比 543 题（二叉树的直径）秒懂本质**：543 题等价于“所有边权为 1、求拐弯最长路径”；本题把边权换成了**可正可负的节点权值**！
  - 同样，任何一条合法路径在树中都有**唯一的最高拐点 `node`**。站在每个节点 `node` 的视角，必须严格区分两个完全不同的概念：
    1. **「对内成环/拐弯更新答案」**：以 `node` 为最高拐点，可以同时把左子树提供的单链和右子树提供的单链拼起来，形成完整路径 `node.val + leftGain + rightGain`，拿它去刷新全局最大值 `maxSum`。
    2. **「对外向上汇报单边贡献 `maxGain(node)`」**：当 `node` 作为子节点向父节点汇报时，**绝对不能把左右两条链都带上**（否则经过父节点时路径就会分叉成“Y”字形，不再是合法简单路径！），只能挑收益更大的那一条单链返回：`node.val + Math.max(leftGain, rightGain)`。
  - **负贡献剪枝**：如果某侧子树算出来的最大单边贡献 `< 0`，说明连上它只会拖后腿，宁可断开不要——直接 `Math.max(0, maxGain(child))` 归零舍弃！
- **最优解法（Java 17 · 后序树形 DP：单边贡献 + 全局拐点更新）**：
```java
class Solution {
    // 必须初始化为 Integer.MIN_VALUE，应对整棵树全为负数的用例（如 [-3]）
    private int maxSum = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        maxGain(root);
        return maxSum;
    }

    /**
     * 返回以 node 为端点、向下延伸的一条【单边路径】的最大节点和（供父节点拼接）。
     * 同时在后序位置计算以 node 为最高拐点的完整路径和，更新全局答案 maxSum。
     */
    private int maxGain(TreeNode node) {
        if (node == null) {
            return 0;
        }
        // 左右子树若提供负收益，直接与 0 取最大值相当于剪枝断开不选
        int leftGain = Math.max(0, maxGain(node.left));
        int rightGain = Math.max(0, maxGain(node.right));

        // 1. 对内更新：以当前 node 为最高拐点（可同时连接左右单链）的完整路径和
        int pathThroughNode = node.val + leftGain + rightGain;
        maxSum = Math.max(maxSum, pathThroughNode);

        // 2. 对外汇报：向父节点只能提供一条不拐弯的单边路径
        return node.val + Math.max(leftGain, rightGain);
    }
}
```
- **复杂度分析**：时间复杂度 `O(n)`（每个节点精确访问一次，后序位置 `O(1)` 合并）；空间复杂度 `O(H)`（递归调用栈深度，最坏退化链状树 `O(n)`）。最大可能路径和为 `3 * 10^4 * 1000 = 3 * 10^7`，不会超出 `int` 范围。
- **易错点与边界条件**：
  1. **`maxSum` 错误初始化为 `0`**：一旦测试用例是全负数树（如单节点 `[-3]` 或 `[-2, -1]`），路径至少包含 1 个节点，答案应为 `-3` 或 `-1`，初始化为 `0` 会错误输出 `0`！必须用 `Integer.MIN_VALUE`。
  2. **把「对外返回值」和「对内更新值」写混**：如果 `return node.val + leftGain + rightGain;`，父节点再拼接自己时路径就会在 `node` 处分叉，严重违反简单路径定义！
  3. **漏掉 `Math.max(0, ...)` 对负增益子树剪枝**：若 `node = 2`、左子 `-1`、右子 `-5`，不剪枝会把负子树强行拼进来，算成 `2 + (-1) + (-5) = -4` 而错过最优解 `2`。
- **同类题与大厂变式**：
  - **543. 二叉树的直径**：本题的“无负权、节点权换边权为 1”简化版，两题合起来刷效果翻倍。
  - **687. 最长同值路径（中等）**：把“负增益归零”换成“与当前节点值不等则该侧贡献归零”，套路与本题 100% 一致。
  - **字节面试高频追问：“如何同时输出最大路径和对应的具体节点列表？”**：思路是在 `maxGain` 中额外返回该单边路径的最佳节点序列（或记录每个节点选左/选右的决策指针 `bestChild` + 刷新 `maxSum` 时的最高拐点 `bestPeak`），结束后从 `bestPeak` 沿决策指针向左右两侧还原出完整路径并拼接（左侧逆序 + `bestPeak` + 右侧正序）。
  - **337. 打家劫舍 III（中等 · 树形 DP 另一大流派）**：后序返回长度为 2 的数组 `int[]{不偷当前节点最大收益, 偷当前节点最大收益}`。
- **30 秒面试口述模板**：
  > “这道题和 543 求二叉树直径是同一套后序树形 DP 框架。任意一条路径都有唯一的最高拐点，所以我把逻辑拆成两件事：递归函数 `maxGain(node)` 向上只返回以 `node` 为起点的单边最大路径和（不能分叉），如果某侧子树增益小于 0 就和 0 取最大值直接剪枝不要；同时在后序位置，把当前节点和左右正增益拼成一条拐弯路径 `node.val + leftGain + rightGain` 去更新全局 `maxSum`。细节上全局 `maxSum` 必须初始化为 `Integer.MIN_VALUE` 以兼容全负数树。时间 `O(n)`，空间 `O(H)`。”

---

## 3. 专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 94 | 二叉树的中序遍历 | 显式栈迭代（进阶 Morris） | `ArrayDeque` 一路向左压栈、弹栈收集、转向右子树 | ★★★（必背模板） |
| 104 | 二叉树的最大深度 | 后序分解递归 / BFS | 空返 0，非空 `max(L, R) + 1`；防爆栈换 BFS | ★★☆（基础地基） |
| 226 | 翻转二叉树 | 前/后序递归 / BFS | 每个节点交换一次左右指针；忌直接套中序翻重 | ★★☆（基础手感） |
| 101 | 对称二叉树 | 双指针同步递归 / 队列成对 | 外对外 `L.left vs R.right`、内对内 `L.right vs R.left`；迭代存 `null` 用 `LinkedList` | ★★★（高频常考） |
| 543 | 二叉树的直径 | 后序树形 DP | 返回单边高度 `max(L, R)+1`，后序用 `L+R` 刷全局边数 | ★★★（124 前哨） |
| 102 | 二叉树的层序遍历 | BFS 队列按层快照 | 每轮开头锁死 `int size = queue.size()` 再循环弹出 | ★★★（必背模板） |
| 108 | 将有序数组转换为二叉搜索树 | 闭区间中点分治 | `[left, right]` 取 `mid = left + (right - left) / 2` 当根，`left > right` 返空 | ★★☆（分治入门） |
| 98 | 验证二叉搜索树 | 上下界 `long` 递归 / 中序 `prev` | 传 `(lower, upper)` 用 `Long.MIN/MAX_VALUE`，或中序迭代 `curr.val > prev.val` | ★★★（大厂高频坑） |
| 230 | 二叉搜索树中第 K 小的元素 | 迭代中序早停（进阶名次树） | 迭代中序弹栈 `--k == 0` 即停 `O(H+k)`；频繁修改维护子树 `size` | ★★★（含系统设计追问） |
| 199 | 二叉树的右视图 | BFS 取层末 / DFS 根右左 | BFS 取 `i == size - 1`；DFS 先右后左首次到达 `depth == res.size()` 收集 | ★★★（双解必会） |
| 114 | 二叉树展开为链表 | O(1) 前驱拼接 / 逆后序头插 | 找左子树最右节点 `pred`，接上 `curr.right`，左移右并置 `left = null` | ★★★（原地指针王牌） |
| 105 | 从前序与中序遍历序列构造二叉树 | `HashMap` + 闭区间分治 | 缓存中序下标，`leftSize = inRoot - inL` 精切前中序区间 | ★★★（下标易错必刷） |
| 437 | 路径总和 III | 树上前缀和 + `HashMap` + 回溯 | `long` 防溢出、放 `(0L, 1)`、先查再插、离开子树计数 `-1` 回溯 | ★★★（高频拉分题） |
| 236 | 二叉树的最近公共祖先 | 后序汇报信号 | 遇空或 `p/q` 直接返；左右均非空当前为 LCA，否则透传非空侧（追问 LC 1644） | ★★★（大厂 TOP3） |
| 124 | 二叉树中的最大路径和 | 后序树形 DP + 负增益剪枝 | `maxSum = Integer.MIN_VALUE`；负子树 `max(0, gain)`；拐弯更新、单边返回 | ★★★（压轴 Hard 必杀） |
