# 专题十五：动态规划（Dynamic Programming）

> **适用目标**：字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试（LeetCode Hot100 · Java 17）
> **覆盖题单（共 10 题）**：70、118、198、279、322、139、300、152、416、32

---

## 一、专题总览

### 1.1 动态规划核心思想与「DP 五步法」

动态规划的本质不是“背方程”，而是**用空间换时间，把指数级暴力搜索中的重叠子问题只算一次**。一道题能否用 DP 解决，看三个充要特征：
1. **最优子结构**：原问题的最优解可以由子问题的最优解推导出来；
2. **重叠子问题**：暴力递归树中大量子状态会被反复计算；
3. **无后效性**：一旦某个阶段的状态确定，后续决策只依赖当前状态值，不依赖它是怎么到达该状态的（若存在后效性，通常需要**增维**消除，如 152 题同步维护最小值、打家劫舍增维记录是否偷取）。

面试白板手撕 DP，严格按 **DP 五步法** 向面试官逐层推导，绝不凭空甩公式：

| 步骤 | 核心问题 | 面试实战铁律 |
| :--- | :--- | :--- |
| **第一步：定义状态** | `dp[i]`（或 `dp[i][j]`）的物理含义是什么？ | 先分清「前 `i` 个元素的全局最优」还是「**必须以第 `i` 个元素结尾**的局部最优」。涉及连续性或衔接条件（300 LIS、152 乘积最大子数组、32 最长有效括号）**必须定义“以 `i` 结尾”**。 |
| **第二步：转移方程** | 站在当前状态，**最后一步**有哪些合法决策？ | 只盯最后一步：选或不选（198、416）、接在哪个前驱后面（300）、最后一段切在哪里（139）、是否配对成功（32）。 |
| **第三步：初始化（Base Case）** | 最小子问题与非法状态如何赋值？ | 合法空起点常设为 `0` / `1` / `true`；求**最小值**时其余位置设安全无穷大（如 `amount + 1` 或 `0x3f3f3f3f`），**严禁直接用 `Integer.MAX_VALUE` 后再 `+ 1`**。 |
| **第四步：遍历顺序** | 算 `dp[i]` 时，它依赖的子状态是否已经算好？ | 线性 DP 通常从左到右；一维 0-1 背包容量必须**倒序**；完全背包组合数与排列数的**内外层循环顺序完全相反**。 |
| **第五步：答案位置与空间压缩** | 最终答案是 `dp[n]` 还是 `max(dp)`？能否降维？ | “前 `i` 个”定义通常返回 `dp[n]`；“以 `i` 结尾”定义必须返回全数组最大值 `max(dp[0..n-1])`。若 `dp[i]` 只依赖前 1~2 项，压为 $O(1)$ 滚动变量。 |

---

### 1.2 彻底讲透：0-1 背包 vs 完全背包遍历顺序

这是大厂后端面试最爱追问的底层原理，记住“**状态依赖图**”就能 100% 推导出来，永不混淆：

```mermaid
flowchart TD
    A["背包问题判断"] --> B{"每个物品能选几次?"}
    B -->|"最多 1 次 (0-1 背包)"| C["一维压缩: 外层物品 + 内层容量倒序"]
    B -->|"无限次 (完全背包)"| D{"问什么目标?"}
    D -->|"最值 / 最少件数 (279 / 322)"| E["容量正序, 外物品或外容量均可"]
    D -->|"组合数: 不计顺序 (518)"| F["外层物品 + 内层容量正序"]
    D -->|"排列数 / 拼接串: 计顺序 (377 / 139)"| G["外层容量正序 + 内层物品"]
```

| 背包类型 | 代表题目 | 一维遍历顺序 | 底层原因（面试这样讲最加分） |
| :--- | :--- | :--- | :--- |
| **0-1 背包**（每件最多用 1 次） | 416 分割等和子集、494 目标和、1049 最后一块石头 II | **外层物品，内层容量从大到小（倒序）** | 二维原方程是 `dp[i][j] = opt(dp[i-1][j], dp[i-1][j-w] + v)`。压成一维后，计算 `dp[j]` 需要用到**上一轮（未放物品 `i`）**的 `dp[j-w]`；倒序遍历时 `j-w` 尚未被本轮更新，保留的正是 `i-1` 层旧值。若正序，则 `dp[j-w]` 已放过物品 `i`，会退化成完全背包！ |
| **完全背包 · 最值/最少件数** | 279 完全平方数、322 零钱兑换 | **内层容量从小到大（正序）**；外物品/外容量均可 | 本身允许同一物品重复选取，正序时 `dp[j-w]` 已包含本轮结果，恰好对应 `dp[i][j] = opt(dp[i-1][j], dp[i][j-w] + v)`。外层放物品还能天然跳过 `coin > amount`。 |
| **完全背包 · 组合数**（不讲究顺序） | 518 零钱兑换 II | **外层物品，内层容量正序** | 物品按固定编号依次加入：先只用硬币 1 凑所有金额，再加入硬币 2……因此只可能出现 `{1, 2}`，不可能出现 `{2, 1}`，天然去重。 |
| **完全背包 · 排列数 / 字符串拼接**（讲究顺序） | 377 组合总和 Ⅳ、139 单词拆分 | **外层容量正序，内层物品（或分割点）** | 对每个容量 `j` 都尝试用所有物品作为“最后一个放进来的元素”，因此 `j = 3` 既会由 `dp[2] + 1` 转移，也会由 `dp[1] + 2` 转移，`[1, 2]` 与 `[2, 1]` 都被计入。字符串拼接严格看先后顺序，因此 139 必须外层枚举前缀长度 `i`！ |

---

### 1.3「题目特征 → 解题套路」识别表

| 题目关键词 / 特征 | 对应 DP 类型 | 状态定义核心 | Hot100 代表题 |
| :--- | :--- | :--- | :--- |
| 第 `i` 步只与前 1~2 步有关、不能选相邻元素 | 线性递推 / 选与不选 DP | `dp[i]` 表示到达/考虑前 `i` 项的最优解，可压至 $O(1)$ | 70 爬楼梯、198 打家劫舍 |
| 逐行/逐格由左上和上方推导 | 网格 / 三角形递推 | `dp[i][j] = dp[i-1][j-1] + dp[i-1][j]` | 118 杨辉三角 |
| 给一堆数/面额，无限次使用凑目标最值 | 完全背包（最值型） | `dp[i]` 表示凑出和为 `i` 的最少个数 | 279 完全平方数、322 零钱兑换 |
| 字符串能否/最少切分成字典中的若干段 | 前缀分割型 DP（有序完全背包） | `dp[i]` 表示前 `i` 个字符能否拆分，外层 `i` 内层 `j` | 139 单词拆分 |
| 求数组最长递增/满足某种偏序的不连续子序列 | 子序列 DP / 贪心 + 二分 | `dp[i]` 表示以 `nums[i]` 结尾的 LIS；`tails[k]` 存长度 `k+1` 最小结尾 | 300 最长递增子序列 |
| 连续子数组乘积最值、存在负数翻转大小关系 | 连续子数组 + 双状态维护 | 同步维护以 `i` 结尾的 `curMax` 和 `curMin` | 152 乘积最大子数组 |
| 将数组分成两半/选子集凑目标和（每个用 1 次） | 0-1 背包（可行性/方案数） | `dp[j]` 表示能否凑出和为 `j`，容量倒序 | 416 分割等和子集 |
| 括号匹配最长连续有效段 | 局部结尾 DP / 栈 / 双向计数 | `dp[i]` 表示以 `s[i]` 结尾的最长有效括号长度 | 32 最长有效括号 |

---

### 1.4 通用 Java 17 代码模板（可直接背）

#### 模板 1：线性一维 DP 与 $O(1)$ 滚动变量（70 / 198）

```java
// 适用于 dp[i] 仅依赖 dp[i-1] 与 dp[i-2] 的线性 DP
public int linearDpTemplate(int[] nums) {
    int prev2 = 0; // dp[i - 2]
    int prev1 = 0; // dp[i - 1]
    for (int x : nums) {
        int cur = Math.max(prev1, prev2 + x); // 按题意替换为具体转移
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

#### 模板 2：0-1 背包一维压缩模板（416 / 494 / 1049）

```java
// 可行性（boolean）版本；若求方案数改为 int[] + dp[0]=1 + dp[j]+=dp[j-w]
// 若求最大价值改为 int[] + dp[j]=Math.max(dp[j], dp[j-w]+v)
public boolean zeroOneKnapsackCanFill(int[] weights, int target) {
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int w : weights) {                  // 先遍历物品
        for (int j = target; j >= w; j--) {  // 后倒序遍历容量（防止重复选取）
            dp[j] = dp[j] || dp[j - w];
        }
    }
    return dp[target];
}
```

#### 模板 3：完全背包一维模板（最少件数 / 组合数 / 排列数）

```java
import java.util.Arrays;

// 1) 最少件数（322 / 279）：正序容量，初始化为 target + 1 防溢出
public int unboundedMinCount(int[] items, int target) {
    int inf = target + 1;
    int[] dp = new int[target + 1];
    Arrays.fill(dp, inf);
    dp[0] = 0;
    for (int item : items) {
        for (int j = item; j <= target; j++) {
            dp[j] = Math.min(dp[j], dp[j - item] + 1);
        }
    }
    return dp[target] > target ? -1 : dp[target];
}

// 2) 组合数（518）：外层物品，内层容量正序
public int unboundedCombinations(int[] items, int target) {
    int[] dp = new int[target + 1];
    dp[0] = 1;
    for (int item : items) {
        for (int j = item; j <= target; j++) {
            dp[j] += dp[j - item];
        }
    }
    return dp[target];
}

// 3) 排列数（377）：外层容量正序，内层物品
public int unboundedPermutations(int[] items, int target) {
    int[] dp = new int[target + 1];
    dp[0] = 1;
    for (int j = 1; j <= target; j++) {
        for (int item : items) {
            if (j >= item) {
                dp[j] += dp[j - item];
            }
        }
    }
    return dp[target];
}
```

#### 模板 4：LIS 贪心 + 二分（300 / 354，$O(n \log n)$）

```java
// 严格递增用 lower_bound（tails[mid] < x）；非递减（允许相等）改为 tails[mid] <= x
public int lisTemplate(int[] nums) {
    int[] tails = new int[nums.length];
    int len = 0;
    for (int x : nums) {
        int left = 0, right = len; // 左闭右开 [0, len)
        while (left < right) {
            int mid = left + ((right - left) >>> 1);
            if (tails[mid] < x) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        tails[left] = x;
        if (left == len) {
            len++;
        }
    }
    return len;
}
```

---

### 1.5 本专题高频踩坑清单

1. **`Integer.MAX_VALUE + 1` 静默溢出为负数**：求最少件数（如 322 零钱兑换）时，若用 `Arrays.fill(dp, Integer.MAX_VALUE)`，转移写 `dp[i - coin] + 1` 会溢出成 `-2147483648`，再被 `Math.min` 当成最优解选走！正确做法是用 `amount + 1`（或 `0x3f3f3f3f`）作为安全哨兵。
2. **背包循环顺序与方向写反**：0-1 背包（416）一维压缩忘记**倒序**导致同一数字被重复用；字符串拆分（139）错把单词放外层、前缀长度放内层导致拼不出交替顺序（如 `"applepenapple"`）；组合数（518）和排列数（377）内外层颠倒。
3. **把“以 `i` 结尾”的 `dp[n - 1]` 直接当成全局答案**：在 300（LIS）、152（乘积最大子数组）、32（最长有效括号）中，`dp[i]` 强约束了结尾位置，最优子序列/子数组不一定在末尾结束，必须全程维护全局 `ans = Math.max(ans, dp[i])`。
4. **乘积类 DP 的负数反转与中间值溢出（152）**：遇到负数时“最大变最小、最小变最大”，只维护单一 `dpMax` 必然漏解；此外即便题目保证最终答案在 32 位 `int` 内，中间负乘积仍可能突破 `int`/`long` 范围发生翻号，需用 `double` 防溢出。
5. **滚动变量原地覆盖造成脏读**：同时依赖上一轮多个状态时（如 152 的 `curMax` 与 `curMin`、70/198 的 `prev1` 与 `prev2`），必须先用临时变量保存旧值（或遇负数先 swap），避免先改写了 `curMax` 再拿新值去算 `curMin`。

---

## 二、逐题精讲

### 70. 爬楼梯（简单 · 面试频率 ★★★）

- **一句话题意**：给定正整数 `n`（$1 \le n \le 45$），每次可爬 1 阶或 2 阶，返回爬到第 `n` 阶的不同方法总数。
- **解题思路与洞察**：
  - 朴素暴力是自顶向下递归 `f(n) = f(n - 1) + f(n - 2)`，由于没有缓存，大量子问题被重复展开，时间复杂度高达 $O(2^n)$。
  - 瓶颈在于重叠子问题：`f(n - 2)`、`f(n - 3)` 在左右分支被反复计算。
  - 按 DP 五步法：定义 `dp[i]` 为到达第 `i` 阶的方案数。最后一步只能从第 `i - 1` 阶迈 1 步，或从第 `i - 2` 阶迈 2 步，两类方案互斥且完备，故 `dp[i] = dp[i - 1] + dp[i - 2]`。
  - 进一步发现 `dp[i]` 只依赖前两项 `dp[i - 1]` 和 `dp[i - 2]`，无需 $O(n)$ 数组，直接用两个滚动变量将空间压到 $O(1)$。
- **最优解法（Java 17）**：

```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) {
            return n;
        }
        int prev2 = 1; // dp[i - 2]，到达第 1 阶的方案数
        int prev1 = 2; // dp[i - 1]，到达第 2 阶的方案数
        for (int i = 3; i <= n; i++) {
            int cur = prev1 + prev2;
            prev2 = prev1;
            prev1 = cur;
        }
        return prev1;
    }
}
```

- **追问/进阶解法（大厂高频：`n` 达到 $10^{18}$ 对 $10^9 + 7$ 取模 → 矩阵快速幂 $O(\log n)$）**：
  - 将递推改写为矩阵乘法：
    $$\begin{bmatrix} f(n) \\ f(n-1) \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}^{n-1} \begin{bmatrix} f(1) \\ f(0) \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}^{n} \begin{bmatrix} 1 \\ 0 \end{bmatrix}$$
  - 其中 $f(0) = 1, f(1) = 1$，因此 $M^n$ 的左上角元素 `res[0][0]` 即为 $f(n)$。

```java
class SolutionMatrixPow {
    private static final long MOD = 1_000_000_007L;

    public int climbStairsLargeN(long n) {
        long[][] res = {{1, 0}, {0, 1}}; // 2x2 单位矩阵
        long[][] base = {{1, 1}, {1, 0}};
        long exp = n;
        while (exp > 0) {
            if ((exp & 1L) == 1L) {
                res = multiply(res, base);
            }
            base = multiply(base, base);
            exp >>>= 1;
        }
        return (int) res[0][0];
    }

    private long[][] multiply(long[][] a, long[][] b) {
        long[][] c = new long[2][2];
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                // 每项乘积 < 10^18，相加 < 2*10^18 < Long.MAX_VALUE，无溢出
                c[i][j] = (a[i][0] * b[0][j] + a[i][1] * b[1][j]) % MOD;
            }
        }
        return c;
    }
}
```

- **复杂度分析**：
  - 滚动变量 DP：时间 $O(n)$，空间 $O(1)$，一次线性循环且仅用常量变量。
  - 矩阵快速幂进阶：时间 $O(\log n)$，空间 $O(1)$，二进制分解幂次只需 $O(\log n)$ 次 $2 \times 2$ 矩阵乘法。
- **易错点与边界条件**：
  1. **`n = 1` 与 `n = 2` 边界**：若直接写 `int[] dp = new int[n + 1]; dp[1] = 1; dp[2] = 2;`，当 `n = 1` 时会抛出 `ArrayIndexOutOfBoundsException`，必须先特判 `if (n <= 2) return n;`。
  2. **`int` 溢出边界**：本题约束 `n <= 45`（`f(45) = 1,836,311,903 < Integer.MAX_VALUE`），若面试官扩展到 `n >= 46` 会立即溢出，需主动沟通改用 `long` 或取模 `1_000_000_007`。
  3. **混淆斐波那契下标**：爬楼梯 `f(1) = 1, f(2) = 2, f(3) = 3`，比标准斐波那契数列 `F(1) = 1, F(2) = 1, F(3) = 2` 错位了一项，套矩阵幂公式时务必代 `n = 1, 2, 3` 手动验算。
- **同类题与大厂变式**：
  - **746. 使用最小花费爬楼梯**：从“方案数求和”变为“带权最小花费”，转移方程为 `dp[i] = Math.min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2])`，注意楼顶在下标 `n` 处。
  - **字节高频变式 · 每次可爬 `1..m` 阶**：转为完全背包排列数，外层 `i = 1..n`，内层 `step = 1..m` 累加 `dp[i - step]`（也可用滑动窗口维护前 `m` 项和降到 $O(n)$）。
  - **美团/阿里变式 · 不能连续两次跳两阶**：消除后效性需增维 `dp[i][0/1]` 表示到达第 `i` 阶且最后一步是跳 1 阶还是跳 2 阶，`dp[i][0] = dp[i-1][0] + dp[i-1][1]`，`dp[i][1] = dp[i-2][0]`。
- **30 秒面试口述模板**：
  > 这道题是典型的线性一维 DP。到第 `n` 阶的最后一步只有两种来源：从 `n-1` 阶迈 1 步，或者从 `n-2` 阶迈 2 步，所以转移方程是 `dp[i] = dp[i-1] + dp[i-2]`。因为每次只依赖前两个状态，我直接用两个滚动变量做到 $O(n)$ 时间和 $O(1)$ 空间；如果 `n` 很大比如 $10^{18}$，还可以用 $2 \times 2$ 矩阵快速幂优化到 $O(\log n)$。

---

### 118. 杨辉三角（简单 · 面试频率 ★）

- **一句话题意**：给定非负整数 `numRows`（$1 \le \text{numRows} \le 30$），生成并返回杨辉三角的前 `numRows` 行（第 `i` 行有 `i + 1` 个数，首尾为 `1`，其余等于上一行左右两数之和）。
- **解题思路与洞察**：
  - 若对每个位置 `(i, j)` 单独用组合数公式 $C(i, j) = \frac{i!}{j!(i-j)!}$ 计算阶乘，不仅容易提前溢出，重复求阶乘也会带来额外开销。
  - 杨辉三角本身就是天然的二维递推表：定义 `dp[i][j]` 为第 `i` 行第 `j` 列的值（0-indexed），首尾固定 `dp[i][0] = dp[i][i] = 1`，内部元素直接复用上一行结果 `dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j]`。
  - 由于本题要求返回完整的前 `numRows` 行，结果列表本身就充当了 `dp` 表，无需开辟额外二维数组。
- **最优解法（Java 17）**：

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> generate(int numRows) {
        List<List<Integer>> triangle = new ArrayList<>(numRows);
        for (int i = 0; i < numRows; i++) {
            List<Integer> row = new ArrayList<>(i + 1);
            for (int j = 0; j <= i; j++) {
                if (j == 0 || j == i) {
                    row.add(1);
                } else {
                    List<Integer> prev = triangle.get(i - 1);
                    row.add(prev.get(j - 1) + prev.get(j));
                }
            }
            triangle.add(row);
        }
        return triangle;
    }
}
```

- **追问/进阶解法（119. 杨辉三角 II：只返回第 `rowIndex` 行且要求 $O(k)$ 额外空间）**：
  - 与 0-1 背包一维压缩思想完全一致：只维护一个长度为 `rowIndex + 1` 的一维列表，每生成下一行时在末尾补 `0`，然后**从右向左倒序更新** `row[j] += row[j - 1]`，避免正序覆盖 `row[j - 1]`！

```java
import java.util.ArrayList;
import java.util.List;

class SolutionRowOnly {
    public List<Integer> getRow(int rowIndex) {
        List<Integer> row = new ArrayList<>(rowIndex + 1);
        row.add(1);
        for (int i = 1; i <= rowIndex; i++) {
            row.add(0);
            // 倒序更新，确保读取的 row.get(j - 1) 是上一行的旧值
            for (int j = i; j >= 1; j--) {
                row.set(j, row.get(j) + row.get(j - 1));
            }
        }
        return row;
    }
}
```

- **复杂度分析**：
  - 时间复杂度 $O(\text{numRows}^2)$，共生成 $\frac{\text{numRows}(\text{numRows}+1)}{2}$ 个元素，每个元素 $O(1)$ 计算；
  - 空间复杂度 $O(1)$（不计返回值本身；若计入返回值则是 $O(\text{numRows}^2)$）。
- **易错点与边界条件**：
  1. **`numRows = 1` 时避免越界访问 `triangle.get(i - 1)`**：因为 `i = 0` 时 `j = 0` 命中 `j == 0 || j == i` 分支，不会进入 `else`，但如果先写 `List<Integer> prev = triangle.get(i - 1)` 在内层循环外就会在 `i = 0` 时触发 `IndexOutOfBoundsException`。
  2. **一维滚动压缩忘记倒序**：面试追问 119 题时，若 `j` 从 `1` 到 `i` 正序写 `row[j] += row[j - 1]`，会读到本行刚更新过的 `row[j - 1]` 导致整行错乱。
  3. **大行数整数溢出**：本题 `numRows <= 30` 最大值为 $\binom{29}{14} = 77{,}558{,}760$ 不会溢出 `int`；但若扩展到 `numRows >= 35`（$\binom{34}{17} > 2^{31} - 1$）会溢出，且若用组合数递推 $C(n, k) = C(n, k - 1) \times (n - k + 1) / k$ 必须用 `long` 计算乘法再除法。
- **同类题与大厂变式**：
  - **119. 杨辉三角 II**：只返回第 `rowIndex` 行，考察 $O(k)$ 倒序滚动数组或 $O(k)$ 时间组合数线性递推。
  - **120. 三角形最小路径和**：结构同为三角形网格，从“求方案值”变为“求自顶向下最小路径和”，同样可用 $O(n)$ 空间倒序滚动（或自底向上正序滚动）求解。
  - **62. 不同路径**：把杨辉三角斜旋转 $45^\circ$ 就是网格左上到右下的路径计数，状态转移同样是上加左。
- **30 秒面试口述模板**：
  > 杨辉三角就是一个二维递推表：第 `i` 行有 `i + 1` 个数，首尾固定为 `1`，中间第 `j` 个数直接等于上一行的 `prev[j - 1] + prev[j]`。生成完整三角直接复用结果列表，时间 $O(n^2)$，不计返回值额外空间 $O(1)$；如果只需要返回某一行，可以用单数组**从右往左倒序原地累加**，把空间降到 $O(k)$。

---

### 198. 打家劫舍（中等 · 面试频率 ★★★）

- **一句话题意**：给定非负整数数组 `nums`（$1 \le n \le 100$，$0 \le \text{nums}[i] \le 400$），表示每间房存放的金额，不能偷窃相邻两间房，返回能偷窃到的最高总金额。
- **解题思路与洞察**：
  - 朴素暴力枚举每间房“偷或不偷”并检查相邻合法性，时间复杂度 $O(2^n)$。若尝试“按奇偶下标分别求和取大”的贪心也是错的，反例 `[2, 1, 1, 2]` 最优解是选下标 `0` 和 `3`（和为 `4`，中间空了两间）。
  - 瓶颈在于贪心只看固定间隔，而递归存在大量“从第 `i` 间往后最多偷多少”的重叠子问题。
  - 定义 `dp[i]` 为**考虑前 `i` 间房（下标 `0..i-1`）能偷到的最高金额**。面对当前房间 `nums[i]`，只有两种互斥决策：① 不偷当前房，延续 `dp[i - 1]`；② 偷当前房，则前一间不能偷，收益为 `dp[i - 2] + nums[i]`。转移方程：`dp[i] = Math.max(dp[i - 1], dp[i - 2] + nums[i])`。
  - 只依赖前两项，使用 `prev2`、`prev1` 滚动变量将空间压到 $O(1)$。
- **最优解法（Java 17）**：

```java
class Solution {
    public int rob(int[] nums) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        int prev2 = 0; // dp[i - 2]：上上一间为止的最大收益
        int prev1 = 0; // dp[i - 1]：上一间为止的最大收益
        for (int num : nums) {
            int cur = Math.max(prev1, prev2 + num);
            prev2 = prev1;
            prev1 = cur;
        }
        return prev1;
    }
}
```

- **追问/进阶解法（面试高频追问：如何还原具体偷了哪几间房？）**：
  - 需要保留完整 `dp` 数组（长度为 `n + 1`，`dp[0] = 0, dp[1] = nums[0]`），算出 `dp[n]` 后从 `i = n` 倒推：若 `dp[i] == dp[i - 1]` 说明第 `i - 1` 间房没偷，`i--`；否则说明偷了第 `i - 1` 间房，记录下标并令 `i -= 2`。
- **复杂度分析**：
  - 时间复杂度 $O(n)$，单次遍历数组；
  - 空间复杂度 $O(1)$，仅维护两个滚动状态变量。
- **易错点与边界条件**：
  1. **单元素或空数组越界**：如果开 `dp[n]` 并硬写 `dp[0] = nums[0]; dp[1] = Math.max(nums[0], nums[1]);`，当 `nums.length == 1` 时会越界；采用 `prev2 = 0, prev1 = 0` 的虚拟前驱写法能天然兼容 `n = 0, 1, 2`。
  2. **误以为 `dp[i]` 必须偷第 `i` 间房**：本题 `dp[i]` 定义为“考虑前 `i` 间的最优解（偷不偷均可）”，因此 `dp[i]` 单调非递减，最终答案直接是 `prev1`。若错定义为“必偷第 `i` 间”，则需要考虑空 1 间和空 2 间（`dp[i-2]` 与 `dp[i-3]`）且答案需取 `max(dp[n-1], dp[n-2])`。
  3. **金额全为 0 或扩展到负数金额**：本题 `nums[i] >= 0`；若面试官追问数组可能含负数且允许一间都不偷，初始化 `prev2 = 0, prev1 = 0` 仍能正确处理（每步与 `prev1` 取最大保证收益不降为负）。
- **同类题与大厂变式**：
  - **213. 打家劫舍 II（字节/美团高频）**：房屋首尾连成环，首尾不能同时偷；拆成两个线性子问题 `robRange(0, n - 2)` 和 `robRange(1, n - 1)` 取较大值（注意 `n == 1` 特判）。
  - **337. 打家劫舍 III（树形 DP 高频）**：房屋排成二叉树，父子节点不能同时偷；后序 DFS 对每个节点返回 `int[]{不偷该节点的最大值, 偷该节点的最大值}`。
  - **740. 删除并获得点数**：选数值 `x` 就必须删除所有 `x - 1` 和 `x + 1`；按值域聚合 `points[val] += val` 后，完全等价于在 `points[]` 上做打家劫舍！
  - **2560. 打家劫舍 IV**：至少偷 `k` 间不相邻房屋且最小化最大窃取金额；“最小化最大值”秒切**二分答案 + 贪心校验**。
- **30 秒面试口述模板**：
  > 这是一道经典的“选与不选”线性 DP。我定义 `dp[i]` 表示考虑前 `i` 间房能偷到的最大金额。面对当前房间只有两种选择：不偷它，沿用前一位的结果 `prev1`；偷它，就不能偷前一间，收益是 `prev2 + nums[i]`，两者取 `Math.max`。因为每次只依赖前两个状态，我用两个滚动变量就能在 $O(n)$ 时间、$O(1)$ 空间内完成。

---

### 279. 完全平方数（中等 · 面试频率 ★★）

- **一句话题意**：给定正整数 `n`（$1 \le n \le 10^4$），返回和为 `n` 的完全平方数（如 `1, 4, 9, 16...`）的最少数量。
- **解题思路与洞察**：
  - 直观贪心“每次尽量减去最大的完全平方数”是错的！经典反例：`n = 12`，贪心选 `9 + 1 + 1 + 1` 需要 4 个，而最优解是 `4 + 4 + 4` 只需 3 个。
  - 换个视角看，这就是标准的**完全背包求最少物品数**：物品集合是所有不超过 `n` 的完全平方数 $1^2, 2^2, \dots, \lfloor\sqrt{n}\rfloor^2$，背包容量为 `n`，每种平方数可无限次选取。
  - 定义 `dp[i]` 为和为 `i` 的完全平方数的最少数量。枚举最后选用的完全平方数 $j^2$（$1 \le j^2 \le i$），则剩余部分 `i - j*j` 的最优解为 `dp[i - j*j]`，转移方程为 `dp[i] = Math.min(dp[i], dp[i - j * j] + 1)`。
  - 初始化时 `dp[0] = 0`，对于 `i >= 1` 最坏情况是全由 $1^2$ 凑成，直接初始化 `dp[i] = i`，既紧致又彻底规避了无穷大加 1 溢出的风险。
- **最优解法（Java 17 · 完全背包 DP）**：

```java
class Solution {
    public int numSquares(int n) {
        // dp[i] 表示和为 i 的完全平方数的最少数量，dp[0] = 0
        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            dp[i] = i; // 最坏情况全由 1^2 组成，同时避免 Integer.MAX_VALUE + 1 溢出
            for (int j = 1; j * j <= i; j++) {
                dp[i] = Math.min(dp[i], dp[i - j * j] + 1);
            }
        }
        return dp[n];
    }
}
```

- **追问/进阶解法（面试加分项：四平方和定理 $O(\sqrt{n})$ 时间 / $O(1)$ 空间 + BFS 思路）**：
  - **BFS 最短路视角**：把 `n` 当起点、每次减去一个完全平方数连一条无权边，首次到达 `0` 时的层数就是最少个数（配合 `boolean[] visited` 去重，实践中常比 DP 更快）。
  - **数学最优解（Lagrange 四平方和定理 + Legendre 三平方和定理）**：任意正整数最多由 4 个完全平方数组成；当且仅当 $n = 4^k(8m + 7)$ 时答案是 4；若 `n` 本身是完全平方数答案为 1；若存在 $i$ 使 $n - i^2$ 是完全平方数答案为 2；其余必为 3。

```java
class SolutionMath {
    public int numSquares(int n) {
        if (isPerfectSquare(n)) {
            return 1;
        }
        if (isFourSquares(n)) {
            return 4;
        }
        for (int i = 1; i * i <= n; i++) {
            if (isPerfectSquare(n - i * i)) {
                return 2;
            }
        }
        return 3;
    }

    private boolean isPerfectSquare(int x) {
        int r = (int) Math.sqrt(x);
        return r * r == x;
    }

    // Legendre 定理：当且仅当 n = 4^k * (8m + 7) 时，最少需要 4 个平方数
    private boolean isFourSquares(int x) {
        while (x % 4 == 0) {
            x /= 4;
        }
        return x % 8 == 7;
    }
}
```

- **复杂度分析**：
  - DP 解法：时间复杂度 $O(n\sqrt{n})$，外层 `n` 次、内层最多 $\sqrt{i}$ 次；空间复杂度 $O(n)$。
  - 数学定理进阶：时间复杂度 $O(\sqrt{n})$，空间复杂度 $O(1)$。
- **易错点与边界条件**：
  1. **`dp[0]` 必须为 0 且初始化不要漏设上限**：如果把 `dp` 全留默认 `0`，`Math.min(0, ...)` 会导致最终全部输出 `0`；必须设 `dp[i] = i`（或哨兵 `n + 1`），仅 `dp[0] = 0`。
  2. **内层循环条件漏等号 `j * j < i`**：写掉等号会导致 `i` 本身是完全平方数（如 `i = 4, 9`）时无法从 `dp[0] + 1` 转移，必须写 `j * j <= i`。
  3. **BFS 写法忘记 `visited` 去重**：不同路径会多次到达相同的剩余值（例如 `12 - 4 - 1 = 12 - 1 - 4 = 7`），若不记录已入队节点会导致队列指数爆炸超时。
- **同类题与大厂变式**：
  - **322. 零钱兑换**：把“物品固定为完全平方数”泛化为“给定任意硬币面额数组 `coins`”，并增加“无解返回 -1”的判断。
  - **518. 零钱兑换 II**：同样是完全背包，但从“求最少个数”变为“求组合方案数”，必须外层遍历物品、内层正序遍历容量。
  - **377. 组合总和 Ⅳ**：完全背包求**排列方案数**，必须外层正序遍历容量、内层遍历物品。
- **30 秒面试口述模板**：
  > 这题首先排除了贪心，因为像 `12` 贪心拿 `9+1+1+1` 要 4 个，而最优是 `4+4+4` 只要 3 个。我把它抽象为完全背包求最少物品数：物品是 $1^2, 2^2 \dots$，容量是 `n`，`dp[i]` 表示凑出 `i` 的最少个数，初始化 `dp[i] = i`，转移枚举 `j*j <= i` 取 `dp[i - j*j] + 1` 最小值，时间 $O(n\sqrt{n})$ 空间 $O(n)$。如果需要进一步极致优化，也可以用 BFS 最短路或四平方和定理做到 $O(\sqrt{n})$。

---

### 322. 零钱兑换（中等 · 面试频率 ★★★）

- **一句话题意**：给定不同面额的硬币数组 `coins`（$1 \le \text{coins.length} \le 12$，$1 \le \text{coins}[i] \le 2^{31}-1$）和总金额 `amount`（$0 \le \text{amount} \le 10^4$），每种硬币数量无限，返回凑成总金额所需的**最少硬币个数**；若无法凑成返回 `-1`。
- **解题思路与洞察**：
  - 同样不能用“优先选最大面额”的贪心：反例 `coins = [1, 3, 4], amount = 6`，贪心选 `4 + 1 + 1`（3 枚），最优解是 `3 + 3`（2 枚）。
  - 暴力 DFS 每次枚举使用哪枚硬币会产生指数级重复状态（凑出相同剩余金额 `rem` 被反复求解）。
  - 抽象为**完全背包求恰好装满的最少物品数**：定义 `dp[i]` 为凑出金额 `i` 所需的最少硬币数。对于每枚硬币 `coin`，只要 `i >= coin`，就能从 `dp[i - coin] + 1` 转移。
  - 关键细节在于“无解状态”的表示：因为所有硬币面额 $\ge 1$，凑出 `amount` 最多用 `amount` 枚硬币，因此将 `dp[1..amount]` 初始化为哨兵 `amount + 1`（充当无穷大），`dp[0] = 0`，既能区分无解又绝不会 `+ 1` 溢出。
- **最优解法（Java 17）**：

```java
import java.util.Arrays;

class Solution {
    public int coinChange(int[] coins, int amount) {
        // 哨兵“无穷大”：硬币面额 >= 1，合法解最多用 amount 枚，amount + 1 既表示不可达又不会 +1 溢出
        int inf = amount + 1;
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, inf);
        dp[0] = 0;

        // 求最少硬币数与选取顺序无关；外层遍历硬币可天然过滤 coin > amount（含 Integer.MAX_VALUE）
        for (int coin : coins) {
            for (int i = coin; i <= amount; i++) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

- **追问/进阶解法（面试常问：怎么输出具体用了哪几枚硬币？）**：
  - 额外开一个 `int[] lastCoin = new int[amount + 1]`，每次发生更优更新 `dp[i - coin] + 1 < dp[i]` 时记录 `lastCoin[i] = coin`。最终若可达，从 `cur = amount` 开始循环收集 `lastCoin[cur]` 并令 `cur -= lastCoin[cur]` 直至 `cur == 0`。
- **复杂度分析**：
  - 时间复杂度 $O(n \cdot \text{amount})$，其中 $n = \text{coins.length}$，两层循环枚举所有硬币与金额；
  - 空间复杂度 $O(\text{amount})$，`dp` 数组长度为 `amount + 1`。
- **易错点与边界条件**：
  1. **用 `Integer.MAX_VALUE` 初始化导致溢出变负**：若写 `Arrays.fill(dp, Integer.MAX_VALUE)`，当 `dp[i - coin]` 不可达时执行 `dp[i - coin] + 1` 会变成 `Integer.MIN_VALUE`，立刻破坏 `Math.min`！务必用 `amount + 1`（或先判断 `dp[i - coin] != Integer.MAX_VALUE`）。
  2. **`coins[i]` 可能等于 `Integer.MAX_VALUE`**：如果采用“刷表法”（从 `i` 往 `i + coin` 推），`i + Integer.MAX_VALUE` 会溢出成负数触发越界！采用上述“填表法” `for (int i = coin; i <= amount; i++)`，当 `coin > amount` 时循环直接跳过，绝对安全。
  3. **`amount = 0` 边界**：总金额为 `0` 时需要 `0` 枚硬币（不是 `-1`）；由于 `dp[0] = 0` 且 `0 > 0` 为 `false`，代码能准确返回 `0`。
- **同类题与大厂变式**：
  - **518. 零钱兑换 II（阿里/美团高频）**：从“最少硬币数”改为“组合方案数”；转移改 `dp[i] += dp[i - coin]`，`dp[0] = 1`，**必须固定外层硬币、内层金额正序**。
  - **377. 组合总和 Ⅳ**：改为“排列方案数”（顺序不同算不同方案），**必须外层金额正序、内层遍历数字**。
  - **279. 完全平方数**：本题特例，硬币面额固定为完全平方数且总有解（因为包含面额 `1`）。
  - **字节变式 · 每种硬币有数量上限 `count[i]`**：升级为**多重背包**，需用二进制拆分（把 `count[i]` 拆成 $1, 2, 4, \dots$ 份转为 0-1 背包）或单调队列优化。
- **30 秒面试口述模板**：
  > 零钱兑换不能用贪心，比如面额 `[1, 3, 4]` 凑 `6` 时贪心拿 `4+1+1` 不是最优。这是标准的完全背包求最少件数：`dp[i]` 表示凑出金额 `i` 的最少硬币数，`dp[0] = 0`，其余初始化成哨兵 `amount + 1` 避免 `Integer.MAX_VALUE + 1` 溢出。外层枚举硬币、内层正序枚举金额更新 `dp[i] = min(dp[i], dp[i - coin] + 1)`，最后判断 `dp[amount] > amount` 返回 `-1` 或答案。

---

### 139. 单词拆分（中等 · 面试频率 ★★★）

- **一句话题意**：给定非空字符串 `s`（$1 \le n \le 300$）和字符串列表 `wordDict`（最多 1000 个单词，单个单词最长 20），字典中单词可重复使用，判断 `s` 能否由字典中一个或多个单词拼接而成。
- **解题思路与洞察**：
  - 朴素回溯每次枚举前缀切分点，遇到像 `s = "aaaa...ab"`, `wordDict = ["a", "aa", "aaa"]` 这样的用例会在大量重复下标位置反复失败，复杂度退化为 $O(2^n)$。
  - 核心洞察：**这是“讲究顺序”的完全背包可行性问题**。因为字符串拼接对单词先后顺序敏感，必须**外层遍历前缀长度 `i`，内层枚举最后一个单词的切分点 `j`**。
  - 定义 `dp[i]` 表示 `s` 的前 `i` 个字符 `s[0..i-1]` 能否被成功拆分。只要存在某个切分点 `j`（$0 \le j < i$），满足 `dp[j] == true` 且子串 `s[j..i-1]` 在字典的 `HashSet` 中，就有 `dp[i] = true`。
  - **关键剪枝**：字典中最长单词长度为 `maxLen`（本题 $\le 20$），因此子串长度 `i - j` 超过 `maxLen` 时绝不可能命中字典，内层 `j` 只需在 `[max(0, i - maxLen), i - 1]` 之间搜索，大幅压低复杂度！
- **最优解法（Java 17 · HashSet + 最大词长剪枝）**：

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> dict = new HashSet<>(wordDict);
        int maxLen = 0;
        for (String word : wordDict) {
            maxLen = Math.max(maxLen, word.length());
        }

        int n = s.length();
        // dp[i] 表示 s 的前 i 个字符 s[0..i-1] 能否被拆分为字典单词
        boolean[] dp = new boolean[n + 1];
        dp[0] = true; // 空串作为合法起点

        // 字符串拼接对顺序敏感，必须外层枚举前缀长度（背包容量），内层枚举分割点
        for (int i = 1; i <= n; i++) {
            int start = Math.max(0, i - maxLen);
            for (int j = i - 1; j >= start; j--) {
                if (dp[j] && dict.contains(s.substring(j, i))) {
                    dp[i] = true;
                    break; // 已确认可达，立即跳出内层循环
                }
            }
        }
        return dp[n];
    }
}
```

- **追问/进阶解法（Java 后端面试亮点：Trie 字典树优化消除 `substring` 对象分配与重复哈希）**：
  - 上述解法每次调用 `s.substring(j, i)` 都会拷贝字符数组并重新算哈希（单次 $O(L)$）。把 `wordDict` 建成 Trie，当 `dp[i] == true` 时从下标 `i` 顺着 Trie 向下匹配 `s[j]`，一旦子节点为空立刻 `break`，命中词尾就置 `dp[j + 1] = true`——零 `substring` 临时对象分配，总时间降至 $O(n \cdot L + M)$！

```java
import java.util.List;

class SolutionTrie {
    private static class TrieNode {
        TrieNode[] next = new TrieNode[26];
        boolean isEnd;
    }

    public boolean wordBreak(String s, List<String> wordDict) {
        TrieNode root = new TrieNode();
        for (String word : wordDict) {
            TrieNode cur = root;
            for (int i = 0; i < word.length(); i++) {
                int idx = word.charAt(i) - 'a';
                if (cur.next[idx] == null) {
                    cur.next[idx] = new TrieNode();
                }
                cur = cur.next[idx];
            }
            cur.isEnd = true;
        }

        int n = s.length();
        boolean[] dp = new boolean[n + 1];
        dp[0] = true;
        for (int i = 0; i < n; i++) {
            if (!dp[i]) {
                continue;
            }
            TrieNode cur = root;
            for (int j = i; j < n; j++) {
                cur = cur.next[s.charAt(j) - 'a'];
                if (cur == null) {
                    break; // 字典树失配，直接剪枝
                }
                if (cur.isEnd) {
                    dp[j + 1] = true;
                }
            }
        }
        return dp[n];
    }
}
```

- **复杂度分析**：
  - HashSet + `maxLen` 剪枝：时间复杂度 $O(n \cdot L^2 + M)$（$n = |s|$，$L \le 20$ 为最长词长，每次 `substring` 与哈希耗时 $O(L)$，$M$ 为字典总字符数）；空间复杂度 $O(n + M)$。
  - Trie 优化版：时间复杂度进一步降为 $O(n \cdot L + M)$，且避免循环内大量短命 `String` 对象触发 Young GC；空间复杂度 $O(n + 26M)$。
- **易错点与边界条件**：
  1. **把“遍历单词”放外层导致错判**：若先遍历 `wordDict` 再遍历 `i`，当字典顺序为 `["apple", "pen"]` 时，拼接 `"applepenapple"` 的最后一段 `"apple"` 无法再次使用 `"apple"`（因为第一轮早已跑完），导致误返 `false`。
  2. **忘记 `dp[0] = true` 或下标偏移 1 位**：`dp` 长度应为 `n + 1`，`dp[i]` 对应 `s.substring(0, i)`（左闭右开），切分点 `j` 截取的是 `s.substring(j, i)`，容易错写成 `s.substring(j, i + 1)` 越界。
  3. **未用 `HashSet` 或未做 `maxLen` 剪枝**：直接调 `wordDict.contains(...)` 是 $O(k)$ 线性查找，会退化性能；加上 `HashSet` 与 `maxLen` 剪枝后既快又干净。
- **同类题与大厂变式**：
  - **140. 单词拆分 II（字节/腾讯高频）**：要求返回所有可行的拆分句子；先用 139 的 DP 判可达性（防无效深搜超时），再做记忆化回溯拼出全部路径。
  - **472. 连接词**：判断字典中哪些单词可以由其他至少两个较短单词拼接而成；按词长升序排序，对每个词跑一次 139（或 Trie + DP），通过后再加入字典。
  - **132. 分割回文串 II**：同为前缀分割型 DP，把“判断 `s[j..i-1]` 是否在字典”替换为“预处理回文表 `isPal[j][i-1]`”，并求最少分割次数。
- **30 秒面试口述模板**：
  > 单词拆分本质是一个“顺序敏感的完全背包可行性问题”。我定义 `dp[i]` 表示字符串前 `i` 个字符能否成功拆分，`dp[0] = true`。因为拼接顺序有要求，外层必须遍历前缀长度 `i`，内层倒推切分点 `j`，只要 `dp[j]` 为真且 `s.substring(j, i)` 在 `HashSet` 字典里即可置 `dp[i] = true`。同时我记录了字典最大词长 `maxLen` 做内层范围剪枝；如果面试官关心 Java 下的 `substring` 内存开销，还可以换成 Trie 树做零拷贝匹配把时间降到 $O(nL)$。

---

### 300. 最长递增子序列（中等 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `nums`（$1 \le n \le 2500$，$-10^4 \le \text{nums}[i] \le 10^4$），返回其中**严格递增**子序列（可不连续，但保持原相对顺序）的最大长度。
- **解题思路与洞察**：
  - 暴力枚举所有子序列需要 $O(2^n)$。
  - **思路一（$O(n^2)$ 经典 DP）**：如果把 `dp[i]` 定义为“前 `i` 个元素的 LIS 长度”，拿到 `nums[i]` 时根本不知道前面那个 LIS 结尾有多大，无法判断是否能接上去！因此必须定义为 **`dp[i]` = 以 `nums[i]` 结尾的最长严格递增子序列长度**。枚举所有 `j < i`，只要 `nums[j] < nums[i]` 就能接在后面：`dp[i] = max(dp[i], dp[j] + 1)`，全局答案取 `max(dp[0..n-1])`。
  - **思路二（$O(n \log n)$ 贪心 + 二分，面试高分必杀技）**：瓶颈在于每个 `i` 都要线性扫描前面所有 `j`。换个角度想：**要让递增子序列尽可能长，同样长度下，结尾元素越小越好**（给后面的数留更大空间）。
  - 维护数组 `tails`，`tails[k]` 表示**长度为 `k + 1` 的所有递增子序列中，结尾元素的最小值**。反证法易知 `tails[0..len-1]` 必然**严格递增**！因此每来一个新数 `x`，只需在 `tails[0..len)` 中**二分查找第一个 `>= x` 的位置 `pos`（`lower_bound`）**并替换为 `x`；如果 `pos == len` 说明 `x` 比所有结尾都大，总长度 `len++`！
- **最优解法（Java 17 · $O(n \log n)$ 贪心 + 二分）**：

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        // tails[k] 表示长度为 k + 1 的严格递增子序列的“最小结尾元素”
        int[] tails = new int[nums.length];
        int len = 0;

        for (int x : nums) {
            // 在严格有序区间 [0, len) 中二分查找第一个 >= x 的位置（lower_bound）
            int left = 0, right = len;
            while (left < right) {
                int mid = left + ((right - left) >>> 1);
                if (tails[mid] < x) {
                    left = mid + 1;
                } else {
                    right = mid;
                }
            }
            tails[left] = x;
            if (left == len) {
                len++; // x 大于所有已知结尾，LIS 长度 + 1
            }
        }
        return len;
    }
}
```

- **基础/对比解法（Java 17 · $O(n^2)$ 经典 DP，面试常要求先讲清再优化）**：

```java
import java.util.Arrays;

class SolutionDP {
    public int lengthOfLIS(int[] nums) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        int n = nums.length;
        // dp[i] 表示“必须以 nums[i] 结尾”的最长严格递增子序列长度
        int[] dp = new int[n];
        Arrays.fill(dp, 1); // 每个元素自身构成长度为 1 的子序列
        int ans = 1;

        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] < nums[i]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }
            }
            ans = Math.max(ans, dp[i]);
        }
        return ans;
    }
}
```

- **追问要点（如何打印出真正的 LIS 序列？）**：
  - **切记**：贪心二分结束后的 `tails[0..len-1]` 只是“各长度的最小结尾”，**并不一定是合法子序列**（反例 `[3, 4, 5, 1]` 跑完 `tails = [1, 4, 5]`）！
  - 若要还原真实路径：额外维护 `tailIdx[k]`（`tails[k]` 对应的原数组下标）和 `prev[i]`（`nums[i]` 在 LIS 中的前驱下标，置为 `left > 0 ? tailIdx[left - 1] : -1`），最后从 `tailIdx[len - 1]` 沿 `prev` 倒推并反转即可。
- **复杂度分析**：
  - 贪心 + 二分：时间复杂度 $O(n \log n)$，遍历 `n` 个元素，每次二分查找耗时 $O(\log n)$；空间复杂度 $O(n)$。
  - 经典 DP：时间复杂度 $O(n^2)$，双层循环；空间复杂度 $O(n)$。
- **易错点与边界条件**：
  1. **严格递增 vs 非递减的二分条件写错**：本题要求**严格递增**，二分必须找第一个 **`>= x`**（`if (tails[mid] < x) left = mid + 1`），这样遇到相等元素 `[7, 7, 7]` 时会原地覆盖而非增长长度；若题目改为“最长非递减子序列（允许相等）”，只需把 `<` 改成 `<=` 找第一个 `> x`。
  2. **$O(n^2)$ DP 错返回 `dp[n - 1]`**：因为 `dp[i]` 定义为“以 `nums[i]` 结尾”，全局最长子序列不一定结束在最后一个元素（如 `[1, 2, 3, 0]` 中 `dp[3] = 1`），必须全程维护全局最大值 `ans`。
  3. **误把 `tails` 直接当真实 LIS 返回**：面试官若顺手追问“直接返回 `tails` 前 `len` 项就是答案序列吗？”，一定要立刻给出反例 `[3, 4, 5, 1]` 并说出 `prev[]` 前驱追踪方案。
- **同类题与大厂变式**：
  - **354. 俄罗斯套娃信封问题（字节/美团超爱考）**：二维 LIS；先把信封按宽度 `w` **升序**，宽度相同时按高度 `h` **降序**排序（防止同宽信封互相嵌套），再对高度 `h` 跑一次 $O(n \log n)$ LIS！
  - **673. 最长递增子序列的个数**：在 $O(n^2)$ DP 基础上同步维护 `cnt[i]`（以 `nums[i]` 结尾的最长 LIS 条数），长度更长就覆盖 `cnt[i] = cnt[j]`，相等就累加 `cnt[i] += cnt[j]`。
  - **334. 递增的三元子序列**：等价于判断 LIS 长度是否 $\ge 3$，只需把 `tails` 缩成两个变量 `first`、`second`，做到 $O(n)$ 时间、$O(1)$ 空间。
  - **1143. 最长公共子序列（LCS）**：双序列二维 DP，若其中一个序列元素互异，还可映射下标后转化为本题的 LIS 用 $O(n \log n)$ 求解。
- **30 秒面试口述模板**：
  > LIS 有两层解法。基础版是 $O(n^2)$ DP：定义 `dp[i]` 为以 `nums[i]` 结尾的最长递增子序列长度，往前找所有比它小的 `nums[j]` 转移，全局取最大。为了优化到 $O(n \log n)$，我用贪心加二分：维护一个严格递增数组 `tails`，`tails[k]` 存长度为 `k + 1` 的递增子序列的最小结尾值——结尾越小越有潜力接更多数。每遍历一个元素 `x`，二分找第一个 `>= x` 的位置替换它，如果落在末尾就让长度加 1。

---

### 152. 乘积最大子数组（中等 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `nums`（$1 \le n \le 2 \times 10^4$，$-10 \le \text{nums}[i] \le 10$），找出乘积最大的**非空连续子数组**并返回该乘积（题目保证最终答案在 32 位有符号整数范围内）。
- **解题思路与洞察**：
  - 暴力枚举所有子数组 `(l, r)` 需要 $O(n^2)$。若直接套用 53 题“最大子数组和”的 Kadane 算法只维护单一 `curMax`，会立刻出错！
  - 错因在于**乘法不满足单调最优子结构（存在负负得正）**：一个当前看似很糟糕的**极大负数乘积**（如 `-100`），一旦在下一步遇到负数（如 `-2`），会瞬间反转为最大正数 `+200`！
  - 消除后效性的标准套路是**增维同步维护两个状态**：定义 `curMax` 与 `curMin` 分别为**以当前位置 `i` 结尾**的连续子数组的最大乘积与最小乘积。
  - 当遇到 `nums[i] < 0` 时，原本的最大乘积乘上负数会变成最小，原本的最小乘积乘上负数会变成最大，因此先交换 `curMax` 和 `curMin`，再统一转移 `curMax = max(x, curMax * x)`、`curMin = min(x, curMin * x)`，全局取 `max(ans, curMax)`。
- **最优解法（Java 17 · 同步维护 `curMax` / `curMin`）**：

```java
class Solution {
    public int maxProduct(int[] nums) {
        // 使用 double 存储中间乘积的工程考量：
        // 1. 题目保证最终答案在 32 位 int 范围内，double 有 53 位尾数精度，对所有合法结果 100% 精确；
        // 2. 力扣加强用例含形如 [0, 10*9, -10, 10*9, 0]，中间最小乘积达 -10^19，
        //    用 int/long 会溢出翻正导致错解，而 double 不会因溢出变号。
        double curMax = nums[0];
        double curMin = nums[0];
        double ans = nums[0];

        for (int i = 1; i < nums.length; i++) {
            double x = nums[i];
            // 当前元素为负时，先前的最大与最小乘积角色互换
            if (x < 0) {
                double tmp = curMax;
                curMax = curMin;
                curMin = tmp;
            }
            curMax = Math.max(x, curMax * x);
            curMin = Math.min(x, curMin * x);
            ans = Math.max(ans, curMax);
        }
        return (int) ans;
    }
}
```

- **追问/进阶解法（双向扫描前后缀乘积法，同样 $O(n)$ 时间 / $O(1)$ 空间）**：
  - 换个纯数学视角：以 `0` 为界将数组切成若干不含 `0` 的区间。在任意不含 `0` 的区间内，若负数有**偶数个**，整段全乘最大；若负数有**奇数个**，最大值一定来自“去掉最左端负数及其左侧”或“去掉最右端负数及其右侧”——即**一定贴着左端点或右端点**！因此同步算前缀积与后缀积，遇 `0` 重置为 `1` 即可。

```java
class SolutionTwoPass {
    public int maxProduct(int[] nums) {
        int n = nums.length;
        double ans = nums[0];
        double prefix = 1, suffix = 1;
        for (int i = 0; i < n; i++) {
            prefix = (prefix == 0 ? 1 : prefix) * nums[i];
            suffix = (suffix == 0 ? 1 : suffix) * nums[n - 1 - i];
            ans = Math.max(ans, Math.max(prefix, suffix));
        }
        return (int) ans;
    }
}
```

- **复杂度分析**：
  - 时间复杂度 $O(n)$，仅单次遍历数组；
  - 空间复杂度 $O(1)$，只用常量滚动变量。
- **易错点与边界条件**：
  1. **中间乘积溢出翻号（大厂面试极佳亮点）**：用 `int` 会在力扣加强用例 `[0,10,10,10,10,10,10,10,10,10,-10,10,10,10,10,10,10,10,10,10,0]` 上直接 WA（`-10^10` 溢出成正数）；甚至末尾再补一个 `1` 时 `long` 也会在 `-10^19` 处溢出翻正。用 `double` 既精确覆盖全部 32 位整数又不会符号翻转。
  2. **未暂存旧值就覆盖 `curMax`**：若不写 `if (x < 0) swap`，而是直接写三元最值转移，务必先用 `double prevMax = curMax;` 存旧值再更新 `curMin`，否则 `curMin` 会误用刚被改写的新 `curMax`！
  3. **全负数或单负数数组错把 `ans` 初始化为 `0`**：如 `nums = [-2]` 必须返回 `-2`（要求非空子数组），`ans`、`curMax`、`curMin` 必须全部初始化为 `nums[0]`，不能初始化为 `0` 或 `1`。
- **同类题与大厂变式**：
  - **53. 最大子数组和（Kadane 算法）**：加法无符号反转，只需维护单个 `curMax = Math.max(x, curMax + x)`。
  - **1567. 乘积为正数的最长子数组长度**：同样按正负号双状态转移，同步维护以 `i` 结尾的“正乘积最长长度 `pos`”和“负乘积最长长度 `neg`”，遇 `0` 双清零。
  - **918. 环形子数组的最大和**：跨首尾的最大子数组等价于“总和减去中间最小子数组和”，同样需要同步维护最大和最小两个状态（特判全负数组）。
  - **628. 三个数的最大乘积**：不要求连续，但同样受“两负一正”影响，答案为 `max(最大三数之积, 最小两数 × 最大一数)`。
- **30 秒面试口述模板**：
  > 这题不能像最大子数组和那样只维护单个最大值，因为遇到负数时会“负负得正”，原本最小的负数乘积可能瞬间翻盘变成最大值。所以我采用双状态 DP，同步维护以当前位置结尾的最大乘积 `curMax` 和最小乘积 `curMin`：只要当前数是负数就先交换两者，再统一和当前数本身取最值。另外为了防止中间负乘积超过 `int` 溢出翻号，我用 `double` 保存中间态，时间 $O(n)$，空间 $O(1)$。

---

### 416. 分割等和子集（中等 · 面试频率 ★★★）

- **一句话题意**：给定只包含正整数的非空数组 `nums`（$1 \le n \le 200$，$1 \le \text{nums}[i] \le 100$），判断能否将其分割成两个元素和相等的子集。
- **解题思路与洞察**：
  - 先做数学转化与快速剪枝：设数组总和为 `sum`。若 `sum` 为奇数，绝不可能分成两个等和整数子集，直接返回 `false`；设 `target = sum / 2`，若数组中最大值 `maxVal > target` 也必然无解（其余全部元素之和不足 `target`），直接返回 `false`。
  - 于是原题等价于：**能否从 `nums` 中选出若干个元素（每个最多用 1 次），使其和恰好等于 `target`？**这就是最经典的 **0-1 背包可行性问题**！
  - 定义二维状态 `dp[i][j]` 表示前 `i` 个数能否凑出和 `j`，转移为 `dp[i][j] = dp[i-1][j] || dp[i-1][j - nums[i-1]]`。
  - 由于第 `i` 行只依赖第 `i - 1` 行左上方，压缩为一维 `boolean[] dp`，**外层遍历元素 `num`，内层容量 `j` 必须从大到小倒序遍历**（保证同一元素不会被重复使用），并动态记录前缀和上限 `curSum` 与提前返回剪枝。
- **最优解法（Java 17 · 一维 0-1 背包 + 剪枝）**：

```java
class Solution {
    public boolean canPartition(int[] nums) {
        if (nums == null || nums.length < 2) {
            return false;
        }
        int sum = 0;
        int maxVal = 0;
        for (int num : nums) {
            sum += num;
            maxVal = Math.max(maxVal, num);
        }
        // 总和为奇数，不可能等分
        if ((sum & 1) == 1) {
            return false;
        }
        int target = sum >>> 1;
        if (maxVal > target) {
            return false;
        }
        if (maxVal == target) {
            return true;
        }

        // dp[j] 表示能否选出若干元素使和恰好为 j
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;

        int curSum = 0;
        for (int num : nums) {
            // 前面元素总和最多只能凑到 curSum，缩小倒序起点加速
            curSum = Math.min(target, curSum + num);
            // 0-1 背包一维压缩必须倒序遍历容量，避免同一元素被多次选取
            for (int j = curSum; j >= num; j--) {
                dp[j] = dp[j] || dp[j - num];
            }
            if (dp[target]) {
                return true; // 已凑出目标和，提前结束
            }
        }
        return dp[target];
    }
}
```

- **追问/进阶解法（面试加分：位运算压位优化 $O(n \cdot \text{target} / 64)$）**：
  - 观察内层转移 `dp[j] |= dp[j - num]`，本质上是把整个 `boolean[]` 位图左移 `num` 位再与原位图按位或：`bits = bits.or(bits.shiftLeft(num))`！
  - 在 Java 中，`java.util.BitSet` 没有内置左移方法，可直接用 `BigInteger`（初始 `BigInteger.ONE`，每步 `f = f.or(f.shiftLeft(num))`，最后判 `f.testBit(target)`）或手写 `long[]` 位图，在 `target` 较大时有数十倍常数加速。
- **复杂度分析**：
  - 时间复杂度 $O(n \cdot \text{target})$，其中 `target = sum / 2`（最坏 $200 \times 10000 = 2 \times 10^6$，远在 10ms 级）；
  - 空间复杂度 $O(\text{target})$，一维布尔数组空间。
- **易错点与边界条件**：
  1. **内层容量错写成正序 `for (int j = num; j <= target; j++)`**：一旦正序，数组 `[1, 2, 5]` 中 `num = 2` 会先让 `dp[2] = true`，紧接着在 `j = 4` 时又复用刚算出的 `dp[2]` 推出 `dp[4] = true`，把单元素 `2` 用了两次导致误返 `true`！
  2. **漏判 `sum` 为奇数**：如果直接 `int target = sum / 2`，像 `[1, 2, 2]`（`sum = 5, target = 2`）会因为能凑出 `2` 而错误返回 `true`（另一半其实是 `3`）。
  3. **数组长度为 1 或含单元素大于 `target`**：`nums = [2]` 总和为偶数但无法分成两个非空等和子集（实际按 `maxVal > target` 或 `length < 2` 都能拦截；若不做 `length < 2` 判断，遇到 `nums = [0]` 变式就会漏掉）。
- **同类题与大厂变式**：
  - **494. 目标和（字节/阿里高频）**：给每个数加 `+` 或 `-` 使其和为 `S`；设正数和为 `P`，则 $P - (\text{sum} - P) = S \Rightarrow P = \frac{\text{sum} + S}{2}$，转化为 0-1 背包**求方案数** `dp[j] += dp[j - num]`（注意判 `|S| > sum` 与奇偶性）。
  - **1049. 最后一块石头的重量 II**：两两相撞抵消，等价于分成两堆使两堆差值最小；转化为容量为 `sum / 2` 的 0-1 背包**求能装下的最大重量**，答案是 `sum - 2 * dp[sum / 2]`。
  - **698. 划分为 k 个相等的子集**：当 $k > 2$ 时无法靠单次 0-1 背包解决（需要同时分配给 `k` 个桶），需改用状态压缩 DP（$O(n \cdot 2^n)$）或排序降序 + 强剪枝回溯。
- **30 秒面试口述模板**：
  > 首先把问题转化：如果数组总和是奇数或者最大值超过总和的一半，直接返回 `false`；否则等价于问“能否选出若干元素恰好凑出 `target = sum / 2`”，每个元素只能用一次，就是标准的 0-1 背包可行性问题。我直接用一维布尔数组 `dp[j]` 压缩空间，`dp[0] = true`，外层遍历元素，内层从大到小**倒序**遍历容量避免同一元素被重复使用，并加上当前前缀和上限和命中 `dp[target]` 提前返回的剪枝，时间 $O(n \cdot \text{target})$，空间 $O(\text{target})$。

---

### 32. 最长有效括号（困难 · 面试频率 ★★★）

- **一句话题意**：给定只包含 `'('` 和 `')'` 的字符串 `s`（$0 \le n \le 3 \times 10^4$），找出最长有效（格式正确且连续）括号**子串**的长度。
- **解题思路与洞察**：
  - 暴力枚举所有偶数长度子串再用栈校验合法性，时间复杂度 $O(n^3)$（优化校验也是 $O(n^2)$），在 $n = 3 \times 10^4$ 下必然超时。
  - **解法一（动态规划，$O(n)$ 时间 / $O(n)$ 空间）**：定义 **`dp[i]` = 必须以 `s[i]` 结尾的最长有效括号子串长度**。以 `'('` 结尾一定无效（`dp[i] = 0`）；当 `s[i] == ')'` 时只有两种合法结构：
    - ① 形如 `...()`（`s[i - 1] == '('`）：当前配对贡献 `2`，再拼接 `i - 2` 结尾的有效段，即 `dp[i] = (i >= 2 ? dp[i - 2] : 0) + 2`；
    - ② 形如 `...))`（`s[i - 1] == ')'`）：跨过以 `i - 1` 结尾的长度为 `dp[i - 1]` 的有效段，检查对应左端前一个位置 `pre = i - dp[i - 1] - 1` 是否为 `'('`；若是，则不仅匹配成功贡献 `dp[i - 1] + 2`，**还必须把 `pre` 紧邻前面那段有效长度 `dp[pre - 1]` 接上**！
  - **解法二（栈 + 哨兵法，$O(n)$ 时间 / $O(n)$ 空间）**：保持栈底始终存放“最后一个未匹配的右括号下标”（初始压入哨兵 `-1`）。遇 `'('` 压下标，遇 `')'` 先弹栈；若弹空说明当前 `')'` 失配，压入自身作为新哨兵；若非空则当前有效段长度为 `i - stack.peek()`。
  - **解法三（双向扫描计数，$O(n)$ 时间 / $O(1)$ 空间，极致最优）**：从左往右统计 `left` 和 `right`，相等时更新答案，`right > left` 时归零；单向扫描会漏掉始终 `left > right` 的情况（如 `"(()"`），对称再从右往左扫一遍（`left > right` 时归零）即可完美补齐！
- **最优解法一（Java 17 · 动态规划，本专题核心）**：

```java
class Solution {
    public int longestValidParentheses(String s) {
        int n = s.length();
        if (n < 2) {
            return 0;
        }
        // dp[i] 表示“以 s[i] 结尾”的最长有效括号子串的长度
        int[] dp = new int[n];
        int maxLen = 0;

        for (int i = 1; i < n; i++) {
            if (s.charAt(i) == ')') {
                if (s.charAt(i - 1) == '(') {
                    // 情况 1：...()
                    dp[i] = (i >= 2 ? dp[i - 2] : 0) + 2;
                } else {
                    // 情况 2：...))，尝试跨过 i - 1 结尾的合法段找到对应的 '('
                    int pre = i - dp[i - 1] - 1;
                    if (pre >= 0 && s.charAt(pre) == '(') {
                        // 千万不要遗漏拼接 pre 之前紧邻的合法段 dp[pre - 1]
                        dp[i] = dp[i - 1] + 2 + (pre >= 1 ? dp[pre - 1] : 0);
                    }
                }
                maxLen = Math.max(maxLen, dp[i]);
            }
        }
        return maxLen;
    }
}
```

- **追问/进阶解法二（Java 17 · 栈 + 哨兵法，最直观好写，$O(n)$ / $O(n)$）**：

```java
import java.util.ArrayDeque;
import java.util.Deque;

class SolutionStack {
    public int longestValidParentheses(String s) {
        int maxLen = 0;
        // 栈底永远维持“最后一个未匹配右括号的下标”，初始哨兵为 -1
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(-1);

        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == '(') {
                stack.push(i);
            } else {
                stack.pop();
                if (stack.isEmpty()) {
                    // 弹出了断链哨兵，当前 ')' 无可匹配对象，成为新的哨兵
                    stack.push(i);
                } else {
                    maxLen = Math.max(maxLen, i - stack.peek());
                }
            }
        }
        return maxLen;
    }
}
```

- **追问/进阶解法三（Java 17 · 双向扫描计数，空间最优 $O(n)$ / $O(1)$）**：

```java
class SolutionTwoPass {
    public int longestValidParentheses(String s) {
        int n = s.length();
        int maxLen = 0;

        // 从左向右：能捕获所有正常闭合段，但会漏掉左括号始终多于右括号的段（如 "(()"）
        int left = 0, right = 0;
        for (int i = 0; i < n; i++) {
            if (s.charAt(i) == '(') {
                left++;
            } else {
                right++;
            }
            if (left == right) {
                maxLen = Math.max(maxLen, 2 * right);
            } else if (right > left) {
                left = 0;
                right = 0;
            }
        }

        // 从右向左：对称扫描，补齐左括号过多导致的漏算
        left = 0;
        right = 0;
        for (int i = n - 1; i >= 0; i--) {
            if (s.charAt(i) == '(') {
                left++;
            } else {
                right++;
            }
            if (left == right) {
                maxLen = Math.max(maxLen, 2 * left);
            } else if (left > right) {
                left = 0;
                right = 0;
            }
        }
        return maxLen;
    }
}
```

- **复杂度分析**：
  - DP 解法 / 栈解法：时间复杂度 $O(n)$，每个字符访问/入栈出栈至多一次；空间复杂度 $O(n)$。
  - 双向扫描解法：时间复杂度 $O(n)$（两遍线性扫描）；空间复杂度 **$O(1)$**，大厂面试追问空间优化时的标准答案。
- **易错点与边界条件**：
  1. **DP 情况 2 漏加 `dp[pre - 1]`**：面对 `"()(())"`，在最后一位 `i = 5` 时只算 `dp[4] + 2` 会得到 `4` 而漏掉最前面已经断开拼接的 `"()"`（`dp[1] = 2`），正确结果应为 `6`，且访问 `dp[pre - 1]` 前必须判 `pre >= 1` 防越界！
  2. **栈解法不压哨兵 `-1` 导致算错连续段长度**：若只在栈里存 `'('` 的下标并在弹出时用 `i - popped + 1` 计算，遇到 `"()()"` 时第二段只会算出 `2` 而无法和第一段拼接成 `4`；压入哨兵 `-1` 并用 `i - stack.peek()` 才能一步算出完整连续长度。
  3. **空字符串 / 全同向括号与 `pre < 0` 越界**：输入 `""`、`"((("`、`")))"` 都应返回 `0`；DP 中计算 `pre = i - dp[i - 1] - 1` 可能为 `-1`（如 `i = 2, s = "())"`），必须先判 `pre >= 0` 再调 `s.charAt(pre)`。
- **同类题与大厂变式**：
  - **20. 有效的括号**：判断整串是否合法且支持三种括号 `()[]{}`，纯栈匹配基础题。
  - **678. 有效的括号字符串**：引入通配符 `'*'`（可充当 `'('`、`')'` 或空串），用双计数器维护左括号可能数量的上下界 `[minOpen, maxOpen]`（思路神似本题双计数）。
  - **301. 删除无效的括号**：删除最少数量括号返回所有合法字符串，BFS 按层删减或 DFS 统计多余左右括号数剪枝回溯。
  - **921. 使括号有效的最少添加**：单遍贪心统计未匹配的 `'('` 和多余的 `')'` 数量，时间 $O(n)$ 空间 $O(1)$。
- **30 秒面试口述模板**：
  > 这题有三种 $O(n)$ 做法，我可以根据需求按空间由松到紧实现：用 DP 时定义 `dp[i]` 为以 `s[i]` 结尾的最长有效长度，只有 `s[i] == ')'` 才转移，分 `...()` 和 `...))` 两种情况，尤其第二种跨过 `dp[i-1]` 找到匹配左括号 `pre` 后别忘接上 `dp[pre - 1]`；用栈的话压入哨兵 `-1` 维护最后一个失配右括号下标，匹配成功直接 `i - stack.peek()`；如果要把空间压到 $O(1)$，就做左右双向扫描统计左右括号计数，互相补齐单向漏算。

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 70 | 爬楼梯 | 线性 DP（$O(1)$ 滚动 / 矩阵快速幂） | 最后一步跨 1 或 2 阶，`cur = prev1 + prev2`，超大 `n` 上矩阵幂 | P1（热身必会） |
| 118 | 杨辉三角 | 二维递推（119 倒序滚动） | 首尾为 `1`，中间等于上行 `j-1` 加 `j`；只求单行用一维倒序 | P2（了解即可） |
| 198 | 打家劫舍 | 选与不选线性 DP（$O(1)$ 滚动） | 不偷沿用 `prev1`，偷就 `prev2 + num`，环拆两段树做后序 | P0（高频必背） |
| 279 | 完全平方数 | 完全背包求最少件数（+ 四平方和定理） | 物品是平方数，`dp[i] = i` 防溢出，内层 `j*j <= i` 转移 | P1（背包过渡） |
| 322 | 零钱兑换 | 完全背包求最少件数 | 哨兵用 `amount + 1` 防 `MAX_VALUE+1` 溢出，外币内额跳过大面额 | P0（最高频） |
| 139 | 单词拆分 | 前缀分割 DP（有序完全背包 / Trie） | 顺序敏感外层 `i` 内层 `j`，用 `maxLen` 剪枝或 Trie 零拷贝 | P0（最高频） |
| 300 | 最长递增子序列 | $O(n^2)$ 结尾 DP + $O(n\log n)$ 贪心二分 | `tails[k]` 存长度 `k+1` 最小结尾，严格递增找 `lower_bound` | P0（最高频） |
| 152 | 乘积最大子数组 | 双状态 DP（同步维护 max/min） | 遇负数先 swap `curMax`/`curMin`，用 `double` 防中间负积溢出翻号 | P0（极易踩坑） |
| 416 | 分割等和子集 | 0-1 背包可行性（一维倒序） | 奇数/超半剪枝，外层元素内层**倒序**容量，防同一元素复用 | P0（背包母题） |
| 32 | 最长有效括号 | 结尾 DP + 哨兵栈 + $O(1)$ 双向扫描 | DP 别漏 `+ dp[pre-1]`；栈底哨兵 `-1`；左右双扫 $O(1)$ 空间封神 | P0（Hard 必刷） |
