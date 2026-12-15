# 专题 09：图论（Hot100 共 4 题）

> **适用目标**：2027 届 Java 后端日常实习（字节 / 阿里 / 美团 / 腾讯）手撕算法冲刺  
> **语言版本**：Java 17（严格遵循力扣标准方法签名）

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

Hot100 的图论题精炼到了极致的 **4 大母题模型**：网格连通块、多源最短扩散、有向图依赖判环（拓扑排序）、字符串前缀索引（Trie）。几乎所有大厂面试中的图论手撕题，都可以直接归约到这 4 套核心模板上。

| 题目特征（题干信号） | 核心解题套路 | 代表题号 |
| :--- | :--- | :--- |
| 二维网格求**连通块数量 / 最大面积 / 周长 / 封闭区域** | **网格 DFS（沉岛染色）/ BFS**；若涉及**动态加点连通**则换**并查集** | 200 |
| 二维网格/无权图，**多个起点同时向外逐层扩散**求最短步数/时间 | **多源 BFS**：所有源点作为第 0 层一次性入队，按层 `size` 推进 | 994 |
| 任务/课程/模块之间存在**先后依赖关系**，问能否全部完成或输出执行顺序 | **Kahn 算法（入度数组 + BFS 拓扑排序）** 或 **DFS 三色标记判环** | 207 |
| 高频字符串**前缀匹配 / 词典查询 / 敏感词过滤 / 自动补全** | **Trie（前缀树）**：26 叉数组（小写字母）或 `HashMap`（通用字符集） | 208 |

---

### 1.2 通用 Java 17 代码模板（可直接背诵）

#### 模板 A：网格四方向 DFS / BFS 通用骨架
```java
private static final int[][] DIRS = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};

// 网格 DFS（沉岛染色）
private void dfs(char[][] grid, int r, int c) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') {
        return;
    }
    grid[r][c] = '2'; // 染色标记已访问
    for (int[] d : DIRS) {
        dfs(grid, r + d[0], c + d[1]);
    }
}
```

#### 模板 B：有向图邻接表 + Kahn 入度拓扑排序模板
```java
List<List<Integer>> graph = new ArrayList<>(n);
for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
int[] inDegree = new int[n];

for (int[] e : edges) { // 假设 e = [to, from] 表示依赖 from -> to
    graph.get(e[1]).add(e[0]);
    inDegree[e[0]]++;
}

Deque<Integer> queue = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    if (inDegree[i] == 0) queue.offer(i);
}

int visited = 0;
while (!queue.isEmpty()) {
    int u = queue.poll();
    visited++;
    for (int v : graph.get(u)) {
        if (--inDegree[v] == 0) queue.offer(v);
    }
}
return visited == n;
```

#### 模板 C：并查集（路径压缩 + 按秩合并）精简模板
```java
class UnionFind {
    private final int[] parent;
    private final int[] rank;
    private int count; // 当前连通分量数

    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        count = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // 路径压缩
        }
        return parent[x];
    }

    public boolean union(int x, int y) {
        int rx = find(x), ry = find(y);
        if (rx == ry) return false;
        if (rank[rx] < rank[ry]) {
            parent[rx] = ry;
        } else if (rank[rx] > rank[ry]) {
            parent[ry] = rx;
        } else {
            parent[ry] = rx;
            rank[rx]++;
        }
        count--;
        return true;
    }

    public int getCount() { return count; }
}
```

---

### 1.3 本专题高频踩坑清单

1. **BFS “出队再标记”导致重复入队 TLE/MLE**：网格 BFS 中，节点必须在**入队的那一刻立刻标记已访问**（`grid[nr][nc] = '2'` 或 `visited[nr][nc] = true`）；如果等到 `poll()` 出队时才标记，同一格子会被多个相邻格子同时塞进队列，队列体积呈指数级爆炸。
2. **多源 BFS 步数多算 1 层（Off-by-one）**：当最后一层新鲜橘子全部变腐烂入队后，队列其实还不为空；如果只写 `while (!queue.isEmpty())` 而不加 `&& fresh > 0`（或判断本层是否真的发生了扩散），会把最后一批无事可做的出队也算成 1 分钟。
3. **有向图判环误用“二色 `visited`”**：在无向图中遇到已访问的非父节点即成环，但**有向图中存在菱形 DAG（`A→B→D` 且 `A→C→D`）**，遇到已完成探索的节点 `D` 不是环！DFS 判环必须使用**三色状态**（`0` 未访问、`1` 在当前递归栈中、`2` 已确认无环）。
4. **建图边方向反了**：课程表 `[a, b]` 表示“想学 `a` 必须先学 `b`”，有向边方向是 **`b → a`**，`inDegree[a]++`，千万不要把入度加到 `b` 上。
5. **网格 `char[][]` 与 `int[][]` 混用**：200 题入参是 `char[][]`（字符 `'1'`/`'0'`），994 题入参是 `int[][]`（数字 `1`/`2`/`0`），手撕时注意字符单引号，避免 `grid[i][j] == 1` 编译通过但逻辑全错的隐蔽 Bug。

---

## 二、逐题精讲

### 200. 岛屿数量（中等 · 面试频率 ★★★）

- **一句话题意**：给定由 `'1'`（陆地）和 `'0'`（水）组成的 $m \times n$ 二维字符网格 `grid`（$1 \le m, n \le 300$），上下左右四方向相连的 `'1'` 构成一座岛屿，返回网格中岛屿的总数量。

- **解题思路与洞察**：
  1. **问题抽象**：把每个 `'1'` 格子看成图中的顶点，上下左右相邻的 `'1'` 之间连无向边，本题本质就是求**无向图的连通分量个数**。
  2. **核心思路（沉岛染色）**：按行按列扫描整个网格，每发现一个未访问的陆地 `'1'`，就说明发现了一座新岛屿，计数器 `count++`，并立即从该点发起一次 **DFS 或 BFS**，把与它相连的所有 `'1'` 全部染成 `'2'`（或 `'0'`），防止后续扫描再次将其算作新岛。
  3. **为什么原地改成 `'2'` 比 `'0'` 更优雅？**：同样达到 $O(1)$ 额外标记空间，但用 `'2'` 区分“已访问陆地”和“原始海洋 `'0'`”，如果面试官要求“函数返回前不能破坏原矩阵”，只需最后再扫一遍把 `'2'` 还原回 `'1'` 即可。

- **最优解法（Java 17 · 网格 DFS）**：
```java
class Solution {
    private static final int[][] DIRS = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};

    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0 || grid[0].length == 0) {
            return 0;
        }
        int m = grid.length;
        int n = grid[0].length;
        int count = 0;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    count++;
                    dfs(grid, i, j);
                }
            }
        }
        return count;
    }

    private void dfs(char[][] grid, int r, int c) {
        // 越界或非未访问陆地，终止递归
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') {
            return;
        }
        // 原地染色为 '2'（已访问陆地），如需恢复原数组可事后将 '2' 改回 '1'
        grid[r][c] = '2';
        for (int[] d : DIRS) {
            dfs(grid, r + d[0], c + d[1]);
        }
    }
}
```

- **追问 / 进阶解法**：
  1. **BFS 解法（防止超大网格 DFS 触发 `StackOverflowError`）**：如果面试官问“网格扩大到 $1000 \times 1000$ 全是 `'1'` 时递归 DFS 会怎样？”，答：最坏递归深度达 $mn = 10^6$ 会导致 JVM 栈溢出，此时必须改用迭代 **BFS**（队列峰值空间仅 $O(\min(m, n))$）：
```java
private void bfs(char[][] grid, int startR, int startC) {
    int m = grid.length, n = grid[0].length;
    Deque<int[]> queue = new ArrayDeque<>();
    grid[startR][startC] = '2'; // 关键：入队即标记，绝不等出队再标记
    queue.offer(new int[]{startR, startC});

    while (!queue.isEmpty()) {
        int[] cur = queue.poll();
        for (int[] d : DIRS) {
            int nr = cur[0] + d[0];
            int nc = cur[1] + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == '1') {
                grid[nr][nc] = '2';
                queue.offer(new int[]{nr, nc});
            }
        }
    }
}
```
  2. **并查集（Union-Find）要点**：
     - **核心写法**：把二维坐标 `(i, j)` 展平为一维编号 `i * n + j`；初始化 `count` 为网格中 `'1'` 的总数；遍历网格，对于每个 `'1'` 只需检查**右侧 `(i, j + 1)` 和下方 `(i + 1, j)`** 是否也为 `'1'`（避免四方向重复合并），每次有效 `union` 使 `count--`，最终剩余的 `count` 即岛屿数量。
     - **何时优先选并查集？**：静态一次求解用 DFS/BFS 常数更小；但如果题目变成**动态实时填海造陆（每次新增一个 `'1'` 后立刻查询当前岛屿数，即 LC 305）**，或数据按流式分片/分布式读取，并查集可以在摊还 $O(\alpha(mn))$ 内完成增量维护，是唯一正解。

- **复杂度分析**：
  - DFS：时间 $O(mn)$（每个格子最多被访问常数次），空间最坏 $O(mn)$（全陆地蛇形递归栈深度）。
  - BFS：时间 $O(mn)$，空间最坏 $O(\min(m, n))$（队列中最多同时存在一条对角线长度的节点）。
  - 并查集：时间 $O(mn \cdot \alpha(mn))$（$\alpha$ 为反阿克曼函数，近似常数），空间 $O(mn)$。

- **易错点与边界条件**：
  1. **`char` 类型比较忘加单引号**：入参是 `char[][]`，写成 `grid[i][j] == 1` 会按 ASCII 码 `1` 比较，结果恒为 `0`！
  2. **BFS 标记时机错误**：没有在 `queue.offer` 前标记 `grid[nr][nc] = '2'`，导致同一节点多次入队引发超时或超内存。
  3. **是否允许修改原数组**：面试前最好顺口问一句“能否原地修改 `grid` 做标记？如果不行，我开一个 `boolean[][] visited` 或用 `'2'` 标记后统一复原”，体现工程严谨性。

- **同类题与大厂变式**：
  1. **695. 岛屿的最大面积**：DFS 不再返回 `void`，而是返回 `1 + 四方向 DFS 之和`，取所有岛屿最大值。
  2. **463. 岛屿的周长**：DFS 每撞到一次边界或海洋 `'0'` 就返回 `1`（贡献一条边），撞到已访问陆地 `'2'` 返回 `0`。
  3. **130. 被围绕的区域**：逆向思考——只从四条外边界上的 `'O'` 出发 DFS 标记为存活区 `'#'`，其余未标记的 `'O'` 全部翻转为 `'X'`。
  4. **305. 岛屿数量 II（大厂高频追问）**：动态依次添加陆地并返回每步后的岛屿数量，标准并查集增量维护模板。

- **30 秒面试口述模板**：
  > “求岛屿数量本质上是统计二维网格中 `'1'` 的四连通分量个数。我逐格扫描矩阵，每遇到一个未访问的 `'1'`，岛屿数加 1，并立刻触发一次 DFS 把整座连通岛屿原地染成 `'2'` 避免重复计数。用 `'2'` 而不是 `'0'` 的好处是如果不能修改原数组，最后还能无损恢复。时间复杂度 $O(mn)$，DFS 最坏递归栈深度 $O(mn)$；如果网格特别大担心栈溢出，我也可以直接切换成 BFS，入队时就标记，队列空间能压到 $O(\min(m, n))$；如果后续需要动态填海造陆，则换成并查集。您看我先写 DFS 版本可以吗？”

---

### 994. 腐烂的橘子（中等 · 面试频率 ★★★）

- **一句话题意**：给定 $m \times n$ 网格 `grid`（$1 \le m, n \le 10$），`0` 为空格、`1` 为新鲜橘子、`2` 为腐烂橘子。每分钟，腐烂橘子会让上下左右 4 个相邻的新鲜橘子腐烂；返回所有新鲜橘子腐烂所需的**最少分钟数**，若存在永远无法腐烂的橘子则返回 `-1`。

- **解题思路与洞察**：
  1. **为什么不能对每个腐烂橘子分别跑 DFS/BFS？**：第一，DFS 找到的是任意路径而非最短路径；第二，网格中**同时存在多个初始腐烂源**，它们是在同一时间并行向外蔓延的，若逐个单源 BFS 再取每个格子的最小距离，既繁琐又反复遍历网格 $O(k \cdot mn)$。
  2. **核心洞察（多源 BFS = 虚拟超级源点）**：想象在图外增加一个虚拟超级源点 `S`，同时连向所有初始值为 `2` 的腐烂橘子，那么所有初始腐烂橘子都是 BFS 的**第 0 层**！
  3. **最优推导**：第一趟遍历把所有 `2` 入队、并统计新鲜橘子总数 `fresh`；随后按层（每轮固定弹出 `size = queue.size()` 个节点）同步向外扩散 1 步，每感染一个 `1` 就立刻改写为 `2` 并 `fresh--`。循环条件设为 `while (!queue.isEmpty() && fresh > 0)`，完美避免最后一批腐烂橘子多算 1 分钟！结束后若 `fresh == 0` 返回分钟数，否则返回 `-1`。

```mermaid
flowchart LR
    T0["第 0 分钟: 所有初始腐烂橘子一次性入队"] --> T1["第 1 分钟: 本层 size 个源同步感染相邻新鲜橘子, fresh--"]
    T1 --> T2["继续按层扩展, 直到 queue 空 或 fresh == 0"]
    T2 --> RES{"fresh == 0?"}
    RES -- 是 --> OK["返回 minutes"]
    RES -- 否 --> FAIL["存在隔离橘子, 返回 -1"]
```

- **最优解法（Java 17 · 多源 BFS）**：
```java
class Solution {
    private static final int[][] DIRS = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};

    public int orangesRotting(int[][] grid) {
        int m = grid.length;
        int n = grid[0].length;
        Deque<int[]> queue = new ArrayDeque<>();
        int fresh = 0;

        // 1. 收集全部初始腐烂橘子作为第 0 层，并统计新鲜橘子数量
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 2) {
                    queue.offer(new int[]{i, j});
                } else if (grid[i][j] == 1) {
                    fresh++;
                }
            }
        }

        int minutes = 0;
        // 2. 按层多源 BFS；fresh > 0 保证新鲜橘子归零瞬间停表，不会多计 1 分钟
        while (!queue.isEmpty() && fresh > 0) {
            int size = queue.size();
            minutes++;
            for (int k = 0; k < size; k++) {
                int[] cur = queue.poll();
                for (int[] d : DIRS) {
                    int nr = cur[0] + d[0];
                    int nc = cur[1] + d[1];
                    if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        // 入队即标记为 2，防止同一新鲜橘子被多个相邻腐烂橘子重复感染
                        grid[nr][nc] = 2;
                        fresh--;
                        queue.offer(new int[]{nr, nc});
                    }
                }
            }
        }
        return fresh == 0 ? minutes : -1;
    }
}
```

- **复杂度分析**：
  - 时间复杂度 $O(mn)$，初始扫描 $O(mn)$，BFS 阶段每个网格最多入队、出队各一次；空间复杂度 $O(mn)$，最坏情况下网格全为腐烂橘子全部进入队列。

- **易错点与边界条件**：
  1. **初始没有新鲜橘子（`fresh == 0`）**：例如 `[[0]]` 或 `[[2]]`，此时根本不需要等待，正确答案是 **`0` 分钟**而不是 `-1`。本代码中 `while` 直接跳过，最终 `fresh == 0` 返回 `0`，天然正确。
  2. **多算 1 分钟的经典 Off-by-one Bug**：若把条件写成 `while (!queue.isEmpty())` 且每次循环 `minutes++`，当最后一个新鲜橘子在第 `k` 分钟被感染入队后，队列尚未为空，还会再空跑第 `k + 1` 轮导致结果偏大 1。加上 `&& fresh > 0` 是最优雅的解法。
  3. **未提前锁死当前层大小 `size = queue.size()`**：在 `for` 循环中直接写 `k < queue.size()` 会把新入队的下一分钟橘子混在同一分钟里处理，彻底打乱层数计时。

- **同类题与大厂变式**：
  1. **542. 01 矩阵**：求每个 `1` 到最近 `0` 的距离，把所有 `0` 作为多源起点一次性入队做 BFS 即可（反过来从每个 `1` 出发会超时）。
  2. **1162. 地图分析**：求距离所有陆地最远的海洋单元格，将全部陆地 `1` 一次性入队多源 BFS，最后一层扩展到的步数即答案。
  3. **286. 墙与门（字节 / 阿里高频）**：网格含墙 `-1`、门 `0`、空房间 `INF`，把所有门 `0` 当多源起点同步 BFS，首次触达房间即最短距离。
  4. **1765. 地图中的最高点**：所有水域海拔必须为 `0`，相邻高度差至多为 `1`，将所有水域多源入队逐层 `+1` 赋值。

- **30 秒面试口述模板**：
  > “这道题要求所有腐烂橘子同时向外按分钟扩散，属于非常典型的无权图最短扩散问题，最适合用**多源 BFS**。我会先遍历一遍网格，把所有初始值为 `2` 的腐烂橘子一次性全部入队作为第 0 层，同时统计新鲜橘子总数 `fresh`。接着按层做 BFS，每一层用 `size = queue.size()` 锁住当前这一分钟的波前，向外感染相邻的新鲜橘子并立刻原地标为 `2`、`fresh--`。这里有个很关键的防错细节：循环条件写成 `!queue.isEmpty() && fresh > 0`，这样最后一批橘子腐烂后立刻停表，不会多算 1 分钟，也自然兼容初始 `fresh == 0` 返回 `0` 的边界。结束后看 `fresh` 是否归零决定返回 `minutes` 还是 `-1`。时空复杂度都是 $O(mn)$。”

---

### 207. 课程表（中等 · 面试频率 ★★★）

- **一句话题意**：共有 `numCourses` 门课（编号 `0 .. numCourses - 1`，$1 \le V \le 2000$）和先修关系 `prerequisites`（$0 \le E \le 5000$），其中 `[a, b]` 表示选修 `a` 之前必须先完成 `b`；判断是否可能完成所有课程的学习。

- **解题思路与洞察**：
  1. **问题抽象**：每门课是一个节点，先修关系 `[a, b]` 对应一条有向边 **`b → a`**（先 `b` 后 `a`）。能否修完所有课程，完全等价于：**该有向图中是否存在环（是否为 DAG 有向无环图）**——一旦出现 `A → B → A` 的循环依赖，就永远无法修完。
  2. **最优推导 1（Kahn 入度拓扑排序 · BFS）**：没有前置依赖的课程（`inDegree == 0`）可以直接先修！把所有入度为 `0` 的课程入队，每修完一门课 `cur`，就把它指向的所有后继课程的入度减 1；一旦某门后继课程入度降为 `0`，说明它的前置条件全部满足，立即入队。若最终出队总数 `visited == numCourses`，则无环；若还有课入度永远降不到 `0`，说明它们陷在环里（或依赖环），返回 `false`。
  3. **最优推导 2（DFS 三色标记判环）**：遍历每个节点深度搜索其后继，将节点分为 `0`（未访问）、`1`（正在当前 DFS 递归路径中）、`2`（已完成探索且确认下游无环）。若探索中撞到状态为 `1` 的节点，说明出现返祖边、必存在有向环；撞到状态 `2` 则直接跳过（剪枝），保证每条边只访问一次。

```mermaid
flowchart LR
    P0["建图: b -> a, inDegree[a]++"] --> P1["所有 inDegree == 0 入队"]
    P1 --> P2["出队 cur, visited++"]
    P2 --> P3["遍历后继 next: --inDegree[next]"]
    P3 --> P4{"inDegree[next] == 0?"}
    P4 -- 是 --> P5["next 入队"]
    P5 --> P2
    P4 -- 否 --> P2
    P2 -. 队列为空 .-> END{"visited == numCourses?"}
```

- **最优解法（Java 17 · Kahn 入度拓扑排序，面试首选）**：
```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        // 1. 构建邻接表与入度数组：pair = [course, pre] 表示有向边 pre -> course
        List<List<Integer>> graph = new ArrayList<>(numCourses);
        for (int i = 0; i < numCourses; i++) {
            graph.add(new ArrayList<>());
        }
        int[] inDegree = new int[numCourses];
        for (int[] edge : prerequisites) {
            int course = edge[0];
            int pre = edge[1];
            graph.get(pre).add(course);
            inDegree[course]++;
        }

        // 2. 将所有入度为 0 的课程（无先修依赖）入队
        Deque<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        // 3. BFS 拓扑排序：每学完一门课，削减其后继课程的入度
        int visited = 0;
        while (!queue.isEmpty()) {
            int cur = queue.poll();
            visited++;
            for (int next : graph.get(cur)) {
                if (--inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        // 能修完所有课程等价于图中不存在环
        return visited == numCourses;
    }
}
```

- **追问 / 进阶解法（DFS 三色标记判环）**：
  - 面试官常追问：“除了入度 BFS，用 DFS 怎么判有向图是否有环？为什么普通的 `boolean[] visited` 不行？”
  - **核心回答**：在有向无环图（例如 `0→1, 0→2, 1→3, 2→3`）中，先从 `0→1→3` 访问完 `3` 后，再走 `0→2→3` 再次遇到 `3` 并不是环！因此必须区分“**正在当前递归栈上（1）**”和“**曾经访问过且已安全退栈（2）**”。
```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> graph = new ArrayList<>(numCourses);
        for (int i = 0; i < numCourses; i++) {
            graph.add(new ArrayList<>());
        }
        for (int[] edge : prerequisites) {
            graph.get(edge[1]).add(edge[0]);
        }

        // 0: 未访问, 1: 正在当前递归路径上, 2: 已确认下游无环
        int[] state = new int[numCourses];
        for (int i = 0; i < numCourses; i++) {
            if (state[i] == 0 && hasCycle(graph, state, i)) {
                return false;
            }
        }
        return true;
    }

    private boolean hasCycle(List<List<Integer>> graph, int[] state, int u) {
        state[u] = 1; // 标记进入当前路径
        for (int v : graph.get(u)) {
            if (state[v] == 1) {
                return true; // 命中当前栈中祖先节点，存在有向环
            }
            if (state[v] == 0 && hasCycle(graph, state, v)) {
                return true;
            }
        }
        state[u] = 2; // 退栈前标记为彻底安全，后续访问可直接跳过
        return false;
    }
}
```

- **复杂度分析**：
  - 两种解法时间复杂度均为 $O(V + E)$（$V = \text{numCourses}, E = \text{prerequisites.length}$，每个点与每条边均仅遍历一次）；空间复杂度均为 $O(V + E)$（邻接表存储边，加上入度数组/队列或 `state` 数组/递归栈）。

- **易错点与边界条件**：
  1. **有向边方向建反**：`[a, b]` 代表先学 `b` 再学 `a`（`b → a`），所以 `graph.get(b).add(a)` 且 `inDegree[a]++`。注：207 题只问能否修完，边全建反其实环不变；但**一旦追问 210 题输出选课顺序，建反边就会直接输出逆序导致 WA**，务必一开始就建正！
  2. **非连通图与孤立节点**：很多课程可能根本没出现在 `prerequisites` 里，初始化邻接表和遍历 `inDegree == 0` / `state == 0` 时必须覆盖 `0 .. numCourses - 1` 全部节点。
  3. **自环边（`[0, 0]`）与空依赖（`prerequisites.length == 0`）**：自环时 `inDegree[0] == 1` 永不入队，`visited = 0 != 1` 准确返回 `false`；空依赖时全员入度 `0` 全部出队，准确返回 `true`。

- **同类题与大厂变式**：
  1. **210. 课程表 II（超高频追问）**：在 Kahn 模板基础上，每次 `poll()` 把 `cur` 写入结果数组 `order[idx++] = cur`，若 `idx == numCourses` 返回 `order` 否则返回 `new int[0]`。
  2. **802. 找到最终的安全状态**：求不会走入环的所有起点，可直接用 DFS 三色标记（最终 `state[i] == 2` 即安全节点）或建反图做 Kahn 拓扑排序。
  3. **269. 火星词典（字节 / 阿里困难真题）**：通过比较有序词典中相邻两个单词的首个不同字符建立字符有向边，再跑 Kahn 拓扑排序；额外注意合法性特判（如 `"abc"` 排在 `"ab"` 前非法）。
  4. **310. 最小高度树**：无向图版的“剥洋葱”思想——把所有度为 `1` 的叶子节点入队逐层向内剥离，最后剩下的 `1` 或 `2` 个节点即树的中心。

- **30 秒面试口述模板**：
  > “这道题本质上是判断有向图有没有环。把先修关系 `[a, b]` 建成有向边 `b -> a`，我首选 **Kahn 入度拓扑排序**，因为它迭代不爆栈，而且如果后面需要输出合法选课顺序也能一行扩展。具体做法是先建邻接表并统计每门课的入度，把所有入度为 `0` 的无依赖课程入队；每次出队一门课就让 `visited++`，并把所有后继课程入度减 1，入度降到 `0` 就入队。最终如果 `visited == numCourses` 说明全部修完无环，否则有环。时空复杂度都是 $O(V + E)$。如果您希望看 DFS 版本，我也可以补充基于 0/1/2 三色状态标记的判环写法。”

---

### 208. 实现 Trie (前缀树)（中等 · 面试频率 ★★★）

- **一句话题意**：实现前缀树类 `Trie`，支持插入单词 `insert(word)`、精确查找单词 `search(word)`、以及判断是否存在给定前缀 `startsWith(prefix)`（单词与前缀仅由小写英文字母 `'a'..'z'` 组成，长度 $\le 2000$，总调用次数 $\le 3 \times 10^4$）。

- **解题思路与洞察**：
  1. **为什么不用 `HashSet<String>`？**：`HashSet` 能 $O(L)$ 完成 `insert` 和 `search`，但面对 `startsWith(prefix)` 只能暴力遍历集合中所有字符串逐个比对前缀，时间退化到 $O(N \cdot L)$；且海量拥有公共前缀的字符串（如 URL、词典）在 `HashSet` 里会重复存储公共前缀。
  2. **核心数据结构设计**：构建一棵 **26 叉树**，根节点不存字符，每条边对应一个字母 `'a'..'z'`（用 `TrieNode[26]` 数组通过 `ch - 'a'` 实现 $O(1)$ 寻址）。从根沿单词字符逐层向下走，不存在则新建子节点，到达末尾节点时将 `isEnd` 置为 `true`。
  3. **代码抽象技巧**：`search` 和 `startsWith` 几乎完全相同，唯一区别是 `search` 额外要求落点节点的 `isEnd == true`。抽取私有方法 `searchPrefix(String prefix)` 返回落点节点，让两个公开方法一行复用，代码干净无冗余。

```mermaid
flowchart TD
    R["root"] --> A["a"]
    A --> P1["p"]
    P1 --> P2["p (isEnd=true: app)"]
    P2 --> L["l"]
    L --> E["e (isEnd=true: apple)"]
```

- **最优解法（Java 17 · 严格力扣 `Trie` 类签名）**：
```java
class Trie {
    private static class TrieNode {
        // 仅含小写字母，使用定长 26 数组实现 O(1) 寻址且避免装箱开销
        final TrieNode[] children = new TrieNode[26];
        boolean isEnd;
    }

    private final TrieNode root;

    public Trie() {
        root = new TrieNode();
    }

    public void insert(String word) {
        TrieNode cur = root;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) {
                cur.children[idx] = new TrieNode();
            }
            cur = cur.children[idx];
        }
        // 标记该节点为某个完整单词的结尾
        cur.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = searchPrefix(word);
        return node != null && node.isEnd;
    }

    public boolean startsWith(String prefix) {
        return searchPrefix(prefix) != null;
    }

    // 公共前缀定位逻辑，避免 search 与 startsWith 重复代码
    private TrieNode searchPrefix(String prefix) {
        TrieNode cur = root;
        for (int i = 0; i < prefix.length(); i++) {
            int idx = prefix.charAt(i) - 'a';
            if (cur.children[idx] == null) {
                return null;
            }
            cur = cur.children[idx];
        }
        return cur;
    }
}
```

- **追问 / 进阶解法（Java 后端高频场景扩展）**：
  1. **字符集扩大（含大小写、中文、Unicode）怎么办？**：把 `TrieNode[26]` 替换为 `Map<Character, TrieNode> children = new HashMap<>()`，避免每个节点开超大稀疏数组浪费内存；代价是哈希计算与 `Character` 装箱开销。
  2. **如何支持删除 `delete(word)` 与前缀词频统计？**：在 `TrieNode` 中增加 `int passCount`（经过该节点的单词数）与 `int endCount`（在此结束的单词数）。插入时沿途 `passCount++`、终点 `endCount++`；删除时先确认单词存在，再沿途 `passCount--`，一旦某个子节点的 `passCount == 0` 直接把父节点对应槽位置 `null` 触发 GC，杜绝僵尸节点内存泄漏！
  3. **工程落地亮点**：后端高频用于**敏感词过滤（AC 自动机 = Trie + KMP 失配指针）**、**Web 框架路由前缀匹配（Radix Tree 压缩前缀树，合并单分支节点省内存）**、**搜索联想词 Top-K 补全**。

- **复杂度分析**：
  - 时间复杂度：单次 `insert` / `search` / `startsWith` 均为 $O(L)$（$L$ 为输入字符串长度），与已存储单词总数无关；空间复杂度 $O(T \cdot \Sigma)$（$T$ 为所有插入字符串的节点总数，最坏为总字符长度，$\Sigma = 26$ 为字符集大小）。

- **易错点与边界条件**：
  1. **混淆前缀存在与单词存在**：插入 `"apple"` 后，`startsWith("app")` 应为 `true`，但 `search("app")` 必须为 `false`，切记 `search` 要同时判断 `node != null && node.isEnd`。
  2. **先插长词再插短词**：先插 `"apple"` 再插 `"app"` 时，沿途节点都已存在不会新建，但走到 `'p'` 末尾**依然必须设置 `cur.isEnd = true`**，不要把 `isEnd = true` 误放进 `if (cur.children[idx] == null)` 分支里！
  3. **内部类声明为 `static`**：Java 中将 `TrieNode` 声明为 `private static class` 可以避免每个节点隐式持有外部 `Trie` 实例的引用，在百万级节点场景下显著节省内存。

- **同类题与大厂变式**：
  1. **211. 添加与搜索单词 - 数据结构设计**：搜索支持通配符 `.`，遇到普通字符按 Trie 走，遇到 `.` 时 DFS 枚举当前节点所有非空子节点。
  2. **212. 单词搜索 II（大厂高频困难题）**：将词典建 Trie，在二维网格上 DFS 同步沿 Trie 走，当前前缀不在 Trie 中立刻剪枝回溯，并可动态剪除已匹配完成的叶子节点。
  3. **648. 单词替换**：将所有词根存入 Trie，对句子中的每个单词从根往下查，遇到**第一个 `isEnd == true`** 就提前截断替换为最短词根。
  4. **421. 数组中两个数的最大异或值**：**01-Trie**，把每个 32 位整数的二进制位从高位到低位插入二叉树，查询时贪心优先走相反比特位。

- **30 秒面试口述模板**：
  > “前缀树的核心价值是用公共前缀复用存储，并把前缀查找 `startsWith` 从哈希表的全量扫描降到和词长相关的 $O(L)$。因为本题限定小写英文字母，我设计一个静态内部类 `TrieNode`，里面放一个长度为 26 的子节点数组和一个 `isEnd` 布尔标记。实现上我会抽取一个私有的 `searchPrefix` 方法来定位前缀末端节点：`startsWith` 只需判断落点非空，`search` 再多校验 `isEnd` 为 `true`。单次操作时间都是 $O(L)$。如果实际业务里要支持中文或全 ASCII，可以把数组换成 `HashMap`；如果要支持删除，再给节点加上 `passCount` 引用计数做剪枝释放。我现在开始写。”

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 200 | 岛屿数量 | 网格 DFS / BFS（动态连通：并查集） | 遇 `'1'` 计数 + 沉岛染 `'2'`；BFS 入队即标记防爆炸 | ★★★ 必背 |
| 994 | 腐烂的橘子 | 多源 BFS 按层扩散 | 所有 `2` 作第 0 层入队，`!q.isEmpty() && fresh > 0` 防多计 1 分钟 | ★★★ 必背 |
| 207 | 课程表 | Kahn 入度拓扑排序 + DFS 三色判环 | `pre -> course`，入度 0 入队查 `visited == n`；DFS 须 0/1/2 三色 | ★★★ 必背 |
| 208 | 实现 Trie (前缀树) | 26 叉前缀树 + `searchPrefix` 复用 | `TrieNode[26] + isEnd`，`search` 查非空且 `isEnd`，`startsWith` 仅查非空 | ★★★ 必背 |
