# 专题十：回溯算法（Backtracking）

> **适用目标**：2027 届字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试
> **覆盖题单（8 题）**：46、78、17、39、22、79、131、51

---

## 一、专题总览

### 1.1 核心思想：把组合/搜索问题抽象成一棵决策树

回溯本质上是**带状态撤销的深度优先搜索（DFS）**：沿着一条决策路径不断试探，触达终止条件（叶子或合法节点）时收集结果，返回上一层时**恢复现场**（Undo），再去尝试其他分支。大厂面试中，写对回溯核心靠三件事：

1. **选对思考视角**：同一道题往往有两种建模方式——**输入视角（选或不选）**与**答案视角（枚举选哪个）**。
2. **用好剪枝（Pruning）**：能提前判定无解的分支立刻 `return` / `break` / `continue`，剪枝决定是超时还是秒过。
3. **分清去重边界**：含重复元素时，必须精准区分**树层去重**与**树枝去重**。

#### 两大思考视角对比：选/不选 vs 枚举选哪个

| 维度 | 输入视角（选或不选） | 答案视角（枚举选哪个） |
| :--- | :--- | :--- |
| **核心问题** | 当前第 `i` 个元素，**选**还是**不选**？ | 当前结果的第 `k` 个空位，从剩余候选中**挑哪一个**？ |
| **分支数** | 固定二叉（2 条分支：不选 / 选） | 多叉（`for` 循环遍历所有合法候选） |
| **收集答案时机** | 通常只在叶子节点（`i == n`）收集 | 子集型每个节点都收集；组合/分割/排列在满足长度或边界时收集 |
| **典型适用题** | 78 子集、494 目标和、22 括号生成（选左/选右） | 46 全排列、39 组合总和、131 分割回文串、51 N 皇后、78 子集 |
| **面试推荐度** | 适合二元决策、容易向「记忆化搜索 / DP」平滑过渡 | **绝大多数回溯题首选**，天然适配 `for` 循环剪枝与同层去重 |

#### 「题目特征 → 解题套路」识别表

| 题目特征 | 典型题号 | 递归参数核心 | 是否允许回头选 | 关键剪枝 / 约束 |
| :--- | :--- | :--- | :--- | :--- |
| **全排列**（顺序敏感、元素不重用） | 46、47 | `boolean[] used`（或原地交换 `first`） | ✅ 从 `0` 开始，靠 `used[i]` 跳过已选 | 含重复元素时排序 + 树层去重 |
| **子集 / 组合**（顺序无关、不重用） | 78、90、77、40 | `start` 下标，递归传 `i + 1` | ❌ 只往后选 | 长度不足剪枝 / 升序超目标 `break` |
| **可重复选的组合**（完全背包型） | 39 | `start` 下标，递归传 `i`（非 `i + 1`） | ❌ 不回头但可重复选自己 | 必须先排序，`nums[i] > remain` 时 `break` |
| **多集合笛卡尔积 / 定长构造** | 17、22 | 层号 `index`（或 `left, right` 计数） | N/A（每层对应固定位置） | 用 `char[]` 按下标覆写，免去显式回溯 |
| **切割问题**（字符串划分） | 131、93 | 起始切点 `start`，枚举终点 `end` | ❌ 下一段从 `end + 1` 开始 | DP 预处理合法区间（如 `isPal[l][r]`） |
| **二维网格路径 / 棋盘放置** | 79、51、37 | 坐标 `(r, c)` 或行号 `row` | ❌ 同一路径不可复用格子 | 原地改字符标记 / 布尔数组或位掩码 $O(1)$ 判冲突 |

---

### 1.2 核心难点精讲：树层去重 vs 树枝去重（47 / 40 / 90 变式必考）

当输入数组**包含重复元素**（如 `[1, 1, 2]`），且题目要求**解集不能包含重复结果**时，必须区分两个概念：

- **同一树枝（纵向，父→子）**：表示当前路径已经选了第一个 `1`，下一层递归**可以**再选第二个 `1`（如 `[1, 1, 2]` 是合法的）。
- **同一树层（横向，兄弟节点）**：表示在同一轮 `for` 循环中，前一个相同元素 `1` 已经把以它开头的所有分支都探索完并回溯了，当前轮再选第二个 `1` 只会产生完全相同的子树，**必须跳过**。

```mermaid
flowchart TD
    Root["起点 nums = 1a, 1b, 2 (已排序)"] --> A["选 1a"]
    Root --> B["选 1b (同层前一个 1a 已回溯 → 树层剪枝!)"]
    Root --> C["选 2"]
    A --> A1["树枝继续选 1b (合法!)"]
    A --> A2["树枝选 2"]
    A1 --> A11["结果: 1, 1, 2"]
```

#### 三大去重变式（40 / 90 / 47）统一对照表

| 变式题 | 题型 | 前置条件 | 核心去重判断条件 | 原理剖析 |
| :--- | :--- | :--- | :--- | :--- |
| **40. 组合总和 II** | 组合（无序） | `Arrays.sort(nums)` | `if (i > start && nums[i] == nums[i - 1]) continue;` | `i == start` 是纵向进入新层（树枝，允许）；`i > start` 是同层横向推进（树层，相等则跳过） |
| **90. 子集 II** | 子集（无序） | `Arrays.sort(nums)` | `if (i > start && nums[i] == nums[i - 1]) continue;` | 与 40 完全一致，`start` 天然界定了当前树层的起点 |
| **47. 全排列 II** | 排列（有序） | `Arrays.sort(nums)` | `if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;` | `!used[i - 1]` 说明前一个相同数**刚刚在同层被撤销**（树层去重）；若写 `used[i - 1]` 则是树枝去重，虽能 AC 但把重复剪枝推迟到更深层，**效率远不如 `!used[i - 1]`** |
| **491. 非递减子序列** | 不可排序子集 | 不可排序 | 每层局部 `Set<Integer> levelUsed = new HashSet<>();` | 不能打乱原序时，用本层局部变量记录已用过的值，绝不跨层传递 |

---

### 1.3 通用 Java 17 代码模板（直接背诵）

#### 模板 A：答案视角——组合 / 子集 / 切割统一模板（含去重扩展点）

```java
class BacktrackTemplateA {
    private final List<List<Integer>> res = new ArrayList<>();
    private final List<Integer> path = new ArrayList<>();

    public List<List<Integer>> solve(int[] nums) {
        // 若需去重或升序剪枝，先执行 Arrays.sort(nums);
        dfs(nums, 0);
        return res;
    }

    private void dfs(int[] nums, int start) {
        // 1. 收集结果（子集型在此直接收集；组合/切割型改为 if (满足终止条件) { res.add(...); return; }）
        res.add(new ArrayList<>(path));

        // 2. 枚举当前层选哪个
        for (int i = start; i < nums.length; i++) {
            // [可选] 树层去重（40 / 90 变式，前提已排序）：
            // if (i > start && nums[i] == nums[i - 1]) continue;

            // [可选] 升序剪枝（39 / 40 变式）：
            // if (nums[i] > remain) break;

            path.add(nums[i]);      // 做选择
            dfs(nums, i + 1);       // 不可复选传 i + 1；可复选（39）传 i
            path.remove(path.size() - 1); // 撤销选择（恢复现场）
        }
    }
}
```

#### 模板 B：输入视角——选或不选模板（以子集为例）

```java
class BacktrackTemplateB {
    private final List<List<Integer>> res = new ArrayList<>();
    private final List<Integer> path = new ArrayList<>();

    public List<List<Integer>> subsets(int[] nums) {
        dfs(nums, 0);
        return res;
    }

    private void dfs(int[] nums, int idx) {
        if (idx == nums.length) {
            res.add(new ArrayList<>(path));
            return;
        }
        // 分支 1：不选 nums[idx]
        dfs(nums, idx + 1);

        // 分支 2：选 nums[idx]
        path.add(nums[idx]);
        dfs(nums, idx + 1);
        path.remove(path.size() - 1);
    }
}
```

#### 模板 C：排列型模板（含 47 去重扩展点）

```java
class BacktrackTemplateC {
    private final List<List<Integer>> res = new ArrayList<>();
    private final List<Integer> path = new ArrayList<>();

    public List<List<Integer>> permute(int[] nums) {
        // 若含重复元素（47 变式），先 Arrays.sort(nums);
        boolean[] used = new boolean[nums.length];
        dfs(nums, used);
        return res;
    }

    private void dfs(int[] nums, boolean[] used) {
        if (path.size() == nums.length) {
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            // [可选] 47 树层去重（前提已排序）：
            // if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;

            used[i] = true;
            path.add(nums[i]);
            dfs(nums, used);
            path.remove(path.size() - 1);
            used[i] = false;
        }
    }
}
```

---

### 1.4 本专题高频踩坑清单

1. **直接 `res.add(path)` 忘记深拷贝**：Java 中 `List` 是引用传递，`path` 在回溯结束时会被清空，结果全变成空列表 `[[], [], ...]`，必须写 `res.add(new ArrayList<>(path))`。
2. **混淆 `break` 与 `continue`**：只有在**排序且单调递增**前提下的超额剪枝（如 39 题 `candidates[i] > remain`）才能用 `break`；像 131 题当前前缀非回文只能 `continue`（`"ab"` 不是回文但 `"aba"` 是回文）。
3. **忽略空输入与极端单元素**：例如 17 题 `digits = ""` 必须返回 `[]` 而非 `[""]`；79 题 `1×1` 矩阵若先枚举四邻再判结束会直接漏判返回 `false`。
4. **原地修改后未在提前 `return true` 路径恢复现场**：如 79 题把 `board[r][c]` 改成 `'\0'` 后，找到答案直接 `return true` 会污染调用方传入的棋盘数据，良好的工程习惯是返回前也要还原。
5. **用 `String` 拼接代替 `StringBuilder` / `char[]`**：在深层递归中反复 `path + c` 会产生大量临时 `String` 对象，不仅拖慢常数，还容易让面试官追问 GC 与内存开销。

---

## 二、逐题精讲

### 46. 全排列（中等 · 面试频率 ★★★）

- **一句话题意**：给定一个不含重复数字的数组 `nums`（`1 <= nums.length <= 6`），返回其所有可能的全排列，顺序任意。

- **解题思路与洞察**：
  - 朴素想法是写 $n$ 重嵌套循环枚举每个位置的数字，但 $n$ 是运行期变量，循环层数无法写死，自然转化为深度为 $n$ 的递归回溯。
  - 排列与组合的核心差异在于**顺序敏感**：`[1, 2]` 与 `[2, 1]` 属于不同结果，因此每一层都不能用 `start` 屏蔽前面的元素，必须每次都从 `0` 开始扫描整个数组。
  - 若每次在 `path` 里调用 `path.contains(nums[i])` 判重，单次检查需要 $O(n)$；维护一个等长的 `boolean[] used` 标记数组，可将判重降至 $O(1)$，进入下一层前置 `true`，回溯时恢复 `false`。

- **最优解法（Java 17）**：

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        List<Integer> path = new ArrayList<>(nums.length);
        boolean[] used = new boolean[nums.length];
        backtrack(nums, used, path, res);
        return res;
    }

    private void backtrack(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == nums.length) {
            res.add(new ArrayList<>(path)); // 必须拷贝当前快照
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue;
            }
            used[i] = true;
            path.add(nums[i]);
            backtrack(nums, used, path, res);
            path.remove(path.size() - 1);
            used[i] = false;
        }
    }
}
```

- **追问 / 进阶解法（原地交换法，省去 `used` 与 `path`）**：
  面试官常追问「能否省去 `used` 数组？」。可以把 `nums` 划分为已固定区 `[0, first - 1]` 和待选区 `[first, n - 1]`，每次将 `nums[i]` 与 `nums[first]` 交换即可（注意该做法输出**不保证字典序**）：

```java
class SolutionSwap {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        backtrack(nums, 0, res);
        return res;
    }

    private void backtrack(int[] nums, int first, List<List<Integer>> res) {
        if (first == nums.length) {
            List<Integer> perm = new ArrayList<>(nums.length);
            for (int x : nums) {
                perm.add(x);
            }
            res.add(perm);
            return;
        }
        for (int i = first; i < nums.length; i++) {
            swap(nums, first, i);
            backtrack(nums, first + 1, res);
            swap(nums, first, i); // 恢复原数组状态
        }
    }

    private void swap(int[] nums, int a, int b) {
        int tmp = nums[a];
        nums[a] = nums[b];
        nums[b] = tmp;
    }
}
```

- **复杂度分析**：时间复杂度 $O(n \times n!)$，共有 $n!$ 个全排列叶子，每个叶子拷贝路径耗费 $O(n)$；空间复杂度 $O(n)$，递归栈、`path` 与 `used` 数组深度均为 $n$（不计返回值）。

- **易错点与边界条件**：
  1. 忘记拷贝快照直接 `res.add(path)`，导致所有结果最终全为空列表。
  2. 原地交换法中把递归参数误写成 `i + 1` 而非 `first + 1`，导致跳层漏解或提前终止。
  3. 误用特殊值（如 `-1`）原地标记 `nums[i]` 已访问，但本题 `-10 <= nums[i] <= 10`，负数会直接冲突。

- **同类题与大厂变式**：
  - **47. 全排列 II**：输入含重复数字；先排序，增加树层去重 `if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;`。
  - **31. 下一个排列**：不枚举全量，原地 $O(n)$ 找字典序下一个排列；从右找首个升序对再交换并反转后缀。
  - **60. 排列序列**：直接返回 `1..n` 的第 `k` 个排列；用阶乘剪枝（康托展开思想）逐位定位，无需展开整棵树，$O(n^2)$。

- **30 秒面试口述模板**：
  > 这道题要生成所有无重复元素的全排列，因为顺序不同算不同方案，我用回溯逐位填数。具体做法是维护当前路径 `path` 和一个布尔数组 `used` 记录哪些下标已使用，每层从 `0` 遍历到 `n - 1`，跳过已使用的元素，选完递归下一位，返回时撤销选择。路径长度等于 `n` 时拷贝加入答案。总共有 `n!` 个结果、每个拷贝 `O(n)`，所以时间 `O(n * n!)`，额外空间 `O(n)`。

---

### 78. 子集（中等 · 面试频率 ★★★）

- **一句话题意**：给定一个元素互不相同的整数数组 `nums`（`1 <= nums.length <= 10`），返回其所有可能的子集（幂集），不能包含重复子集，顺序任意。

- **解题思路与洞察**：
  - 子集共有 $2^n$ 个（含空集和自身），元素之间顺序无关（`[1, 2]` 与 `[2, 1]` 视为同一子集）。
  - 如果按排列那样每次从 `0` 枚举，会产生大量重复子集；通过引入递增起点 `start`，强制规定「只能往后选下标更大的数」，即可从根源上保证每个子集按原下标升序唯一生成。
  - 与组合不同，子集对长度没有要求，因此**递归树的每一个节点（包括根节点空集）都是一个合法答案**，进入递归后第一时间收集 `path` 即可。

- **最优解法（Java 17）**：

```java
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> res = new ArrayList<>(1 << nums.length);
        backtrack(nums, 0, new ArrayList<>(), res);
        return res;
    }

    private void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> res) {
        // 答案视角：当前路径本身就是一个合法子集，每个节点都收集
        res.add(new ArrayList<>(path));

        for (int i = start; i < nums.length; i++) {
            path.add(nums[i]);
            backtrack(nums, i + 1, path, res); // 只能选 i 后面的元素，避免重复子集
            path.remove(path.size() - 1);
        }
    }
}
```

- **追问 / 进阶解法（位运算迭代法，零递归栈）**：
  面试官常追问「不用递归怎么写？」。因为 `n <= 10`，可以用 `0` 到 `(1 << n) - 1` 的二进制位掩码一一映射所有子集，第 `i` 位为 `1` 表示选中 `nums[i]`：

```java
class SolutionBitmask {
    public List<List<Integer>> subsets(int[] nums) {
        int n = nums.length;
        int total = 1 << n;
        List<List<Integer>> res = new ArrayList<>(total);
        for (int mask = 0; mask < total; mask++) {
            List<Integer> sub = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                if ((mask & (1 << i)) != 0) {
                    sub.add(nums[i]);
                }
            }
            res.add(sub);
        }
        return res;
    }
}
```

- **复杂度分析**：时间复杂度 $O(n \times 2^n)$，共 $2^n$ 个子集，每个子集平均拷贝长度 $n/2$；空间复杂度 $O(n)$，递归栈与 `path` 最多占 $n$（位运算迭代版额外空间为 $O(1)$，不计返回值）。

- **易错点与边界条件**：
  1. 误把 `res.add(new ArrayList<>(path))` 放在 `if (start == nums.length)` 里，导致漏掉所有中间长度的子集。
  2. 递归时误传 `start + 1` 而不是 `i + 1`，导致同一元素被反复选中甚至产生重复子集。
  3. 位运算写法中误写成 `(mask & (1 << i)) == 1`（当 `i > 0` 时结果是 `2, 4, 8...` 而非 `1`），正确写法是 `!= 0` 或 `((mask >>> i) & 1) == 1`。

- **同类题与大厂变式**：
  - **90. 子集 II**：数组含重复元素；先 `Arrays.sort(nums)`，在循环中加树层去重 `if (i > start && nums[i] == nums[i - 1]) continue;`。
  - **77. 组合**：只收集长度为 `k` 的子集；可做数量剪枝 `i <= n - (k - path.size()) + 1`，剩余元素不够直接停。
  - **491. 非递减子序列**：要求保持原顺序且长度 $\ge 2$，不可排序去重；每层用局部 `HashSet` 对本层选过的值去重。

- **30 秒面试口述模板**：
  > 求无重复数组的全部子集，我用回溯的「枚举选哪个」视角来做。因为子集不区分顺序，我维护一个 `start` 参数规定每次只从 `start` 往后选元素，这样就能天然避免 `[1, 2]` 和 `[2, 1]` 重复。又因为任何长度的路径都是合法子集，所以每次进入递归都先把当前 `path` 拷贝进结果集，再循环选 `i` 递归 `i + 1` 并回溯。一共 `2^n` 个子集，时间 `O(n * 2^n)`，空间 `O(n)`；如果需要非递归实现，也可以直接用 `0` 到 `2^n - 1` 的位掩码枚举。

---

### 17. 电话号码的字母组合（中等 · 面试频率 ★★）

- **一句话题意**：给定仅包含数字 `'2'`–`'9'` 的字符串 `digits`（`0 <= digits.length <= 4`），按手机九宫格映射返回所有可能的字母组合。

- **解题思路与洞察**：
  - 本质是求多个字符集合的**笛卡尔积**：第 `index` 层递归负责从 `digits[index]` 对应的 3~4 个字母中挑一个，拼成长度为 `digits.length()` 的字符串。
  - 与单个数组选元素的组合题不同，本题各层候选集彼此独立，**不存在元素重复冲突**，无需 `used` 数组，也不需要 `start` 参数，只需要层号 `index`。
  - 工程优化上，用静态常量数组 `String[] MAPPING` 替代 `HashMap<Character, String>`，通过 `digits.charAt(index) - '0'` 直接 $O(1)$ 寻址；路径用定长 `char[]` 或 `StringBuilder` 避免反复创建中间 `String`。

- **最优解法（Java 17）**：

```java
class Solution {
    private static final String[] MAPPING = {
        "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"
    };

    public List<String> letterCombinations(String digits) {
        List<String> res = new ArrayList<>();
        // 关键边界：空串必须返回空列表 []，不能返回 [""]
        if (digits == null || digits.isEmpty()) {
            return res;
        }
        char[] path = new char[digits.length()];
        backtrack(digits, 0, path, res);
        return res;
    }

    private void backtrack(String digits, int index, char[] path, List<String> res) {
        if (index == digits.length()) {
            res.add(new String(path));
            return;
        }
        String letters = MAPPING[digits.charAt(index) - '0'];
        for (int i = 0; i < letters.length(); i++) {
            path[index] = letters.charAt(i); // 定长数组直接覆写，无需显式撤销
            backtrack(digits, index + 1, path, res);
        }
    }
}
```

- **追问 / 进阶解法（队列 BFS 迭代法）**：
  若面试官问「如果不想用递归栈，如何迭代实现？」，可用队列逐层扩展：初始入队空串 `""`，每读入一个数字，就把当前队列里的所有前缀弹出，分别追加该数字对应的每个字母后重新入队，队列中最终留下的即为全部组合（空间占用 $O(4^n)$，比 DFS 栈空间大，面试中顺手对比这点很加分）。

- **复杂度分析**：时间复杂度 $O(n \cdot 4^n)$（精确为 $O((m + k) \cdot 3^m \cdot 4^k)$，$m$ 为 3 字母数字个数，$k$ 为 4 字母数字个数），每个叶子构造字符串耗费 $O(n)$；空间复杂度 $O(n)$，为递归栈与 `char[] path` 的长度（不计返回值）。

- **易错点与边界条件**：
  1. **未特判空串 `""`**：直接进入 `backtrack` 会立刻命中 `index == 0`，错误返回 `[""]` 而非 `[]`。
  2. 映射表手误少写 `"7" -> "pqrs"` 或 `"9" -> "wxyz"` 的第 4 个字母，导致 `'7'`/`'8'`/`'9'` 错位。
  3. 用 `String` 拼接传参 `path + c` 虽能 AC，但频繁产生不可变对象，面试建议写 `char[]` 覆写或 `StringBuilder` + `deleteCharAt`。

- **同类题与大厂变式**：
  - **784. 字母大小写全排列**：字符串每个字母位可选大写或小写，数字位只有 1 种选择；直接原地修改 `char[]` 回溯。
  - **22. 括号生成**：同样是定长 `char[]` 逐位填充，但在放置 `'('` 和 `')'` 时增加了计数合法性约束。
  - **1087. 花括号展开（Plus / 高频面试题）**：解析 `"{a,b}c{d,e}"` 按字典序输出所有展开串；先将每组候选字符排序，再套用本题多集合回溯模板。

- **30 秒面试口述模板**：
  > 这道题可以看作按位做多集合的笛卡尔积。我先用长度为 10 的静态数组存好 `2` 到 `9` 对应的字母，特判输入为空串时直接返回空列表。接着用一个定长 `char[] path` 记录当前选出的字母，递归参数只需要当前处理到的数字下标 `index`：每层取出该数字对应的字母逐个覆写 `path[index]` 并递归 `index + 1`，当 `index` 到达串长时把 `path` 转成字符串加入答案。最坏每个数字对应 4 个字母，时间 `O(n * 4^n)`，额外空间 `O(n)`。

---

### 39. 组合总和（中等 · 面试频率 ★★★）

- **一句话题意**：给定无重复正整数数组 `candidates`（`2 <= candidates[i] <= 40`）和目标和 `target`，找出所有和为 `target` 的不同组合；同一个数字可以无限制重复选取。

- **解题思路与洞察**：
  - 朴素回溯每次从 `0` 枚举所有数字直到和 $\ge \text{target}$，但会产生 `[2, 2, 3]` 和 `[2, 3, 2]` 这类顺序不同的重复组合，且遇到大于剩余目标的数仍会无效递归。
  - 解决「可重复选但不能排列重复」的钥匙是：**引入 `start` 下标，递归时继续传 `i` 而非 `i + 1`**——传 `i` 允许下一层继续选当前数字，同时屏蔽了 `i` 之前的所有数字，彻底消除排列重复。
  - 进一步优化：**先对 `candidates` 升序排序**，循环中一旦发现 `candidates[i] > remain`，后面更大的数必然也超标，直接 `break` 剪掉整片子树。

- **最优解法（Java 17）**：

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> res = new ArrayList<>();
        Arrays.sort(candidates); // 排序以支持升序 break 剪枝
        backtrack(candidates, 0, target, new ArrayList<>(), res);
        return res;
    }

    private void backtrack(int[] candidates, int start, int remain,
                           List<Integer> path, List<List<Integer>> res) {
        if (remain == 0) {
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remain) {
                break; // 升序剪枝：后续元素只会更大，直接结束本层循环
            }
            path.add(candidates[i]);
            // 传入 i（允许复选自己），禁止回头选 [0, i - 1]（防止顺序重复）
            backtrack(candidates, i, remain - candidates[i], path, res);
            path.remove(path.size() - 1);
        }
    }
}
```

- **追问 / 进阶解法**：
  - **追问 1：如果只问「一共有多少种组合」而不要求输出具体方案？** 直接切到**完全背包 DP**（即 518 零钱兑换 II）：`dp[j] += dp[j - num]`，外层遍历物品 `candidates`、内层正向遍历容量 `j` 从 `num` 到 `target`，时间骤降至 $O(n \cdot \text{target})$。
  - **追问 2：如果 `candidates` 允许包含 `0` 或负数会怎样？** 可无限复选会导致死递归（和永远凑不完或无限加 `0`），必须补充约束（如限制组合最大长度，或禁止重复选取）。

- **复杂度分析**：时间复杂度 $O(S)$，其中 $S$ 为所有可行解的长度之和（宽松上界 $O(n \cdot 2^{\text{target}/M})$ 或 $O(n^{\text{target}/M})$，$M = \min(\text{candidates})$，取决于剪枝后实际搜索树大小）；空间复杂度 $O(\text{target} / M)$，为最深递归栈与 `path` 的最大长度（不计返回值）。

- **易错点与边界条件**：
  1. 未先排序就直接写 `if (candidates[i] > remain) break;`，导致后面更小的合法元素被错误跳过（未排序时只能 `continue`）。
  2. 忘记传 `start` 而从 `0` 开始循环，产生 `[2, 3, 2]` 和 `[2, 2, 3]` 的排列重复。
  3. 递归时习惯性传了 `i + 1`（错写成每个元素只能用一次）或 `start`（导致 `i` 增大后又回头选了 `start`）。

- **同类题与大厂变式**：
  - **40. 组合总和 II**：数组有重复元素且每个数只能用一次；排序 + 树层去重 `if (i > start && candidates[i] == candidates[i - 1]) continue;` + 递归传 `i + 1`。
  - **216. 组合总和 III**：从 `1..9` 选 `k` 个互异数字使其和为 `n`；同时对剩余个数和剩余和做上下界剪枝。
  - **377. 组合总和 Ⅳ**：顺序不同算不同方案，且只求方案数；完全背包排列版 DP，外层枚举容量 `1..target`、内层枚举 `nums`。
  - **518. 零钱兑换 II**：与本题完全同模型，但只求组合总数；完全背包组合版 DP，外层物品、内层容量。

- **30 秒面试口述模板**：
  > 这道题要找所有和为 `target` 的无序组合，且数字可以重复使用。我先对数组升序排序方便剪枝，然后做回溯：维护起点 `start` 和剩余目标 `remain`。每层从 `start` 开始枚举，如果当前数已经大于 `remain` 就直接 `break`；否则选中它并把 `i` 原样传给下一层——传 `i` 而不是 `i + 1` 保证当前数还能继续选，同时不回头选前面的数避免了排列重复。当 `remain` 减到 `0` 时收集结果。最坏空间复杂度是 `O(target / minVal)`。

---

### 22. 括号生成（中等 · 面试频率 ★★★）

- **一句话题意**：给定括号对数 `n`（`1 <= n <= 8`），生成并返回所有由 `n` 对括号组成的有效括号组合。

- **解题思路与洞察**：
  - 朴素暴力是生成全部 $2^{2n}$ 个由 `'('` 和 `')'` 构成的字符串，再逐个用栈校验合法性，时间 $O(n \cdot 4^n)$，绝大多数分支早在前缀阶段就已经非法（比如先放了 `')'`）。
  - 合法括号串有一个充要前缀性质：**任意前缀中，左括号数量 $\ge$ 右括号数量**，且最终左右括号各恰好 `n` 个。
  - 因此在逐位构造 `2n` 长度的字符数组时，实时维护已放的 `left` 和 `right` 数量：只要 `left < n` 就能放 `'('`；只要 `right < left` 就能放 `')'`。所有走到终点的路径**天然合法，无需二次校验**。

- **最优解法（Java 17）**：

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> res = new ArrayList<>();
        char[] path = new char[2 * n];
        backtrack(n, 0, 0, path, res);
        return res;
    }

    private void backtrack(int n, int left, int right, char[] path, List<String> res) {
        if (left == n && right == n) {
            res.add(new String(path));
            return;
        }
        // 左括号还有配额即可放
        if (left < n) {
            path[left + right] = '(';
            backtrack(n, left + 1, right, path, res);
        }
        // 严格保证任意前缀右括号数不超过左括号数
        if (right < left) {
            path[left + right] = ')';
            backtrack(n, left, right + 1, path, res);
        }
    }
}
```

- **追问 / 进阶解法（卡特兰数区间 DP）**：
  面试官常追问「知道总方案数是多少吗？怎么用 DP 递推？」。
  - 合法括号总数为第 $n$ 个**卡特兰数** $C_n = \frac{1}{n + 1}\binom{2n}{n}$。
  - DP 递推式：任意 `i` 对合法括号都可唯一拆分为 `"(" + A + ")" + B`，其中 `A` 有 `p` 对括号、`B` 有 `q = i - 1 - p` 对括号（`0 <= p <= i - 1`），枚举 `(p, q)` 组合 `dp[p]` 与 `dp[q]` 即可自底向上推出 `dp[n]`。

- **复杂度分析**：时间复杂度 $O\!\left(\frac{4^n}{\sqrt{n}}\right)$，合法序列共有第 $n$ 个卡特兰数 $C_n \approx \frac{4^n}{n\sqrt{\pi n}}$ 个，每个叶子 `new String(path)` 耗时 $O(n)$；空间复杂度 $O(n)$，递归深度与 `char[] path` 均为 $2n$（不计返回值）。

- **易错点与边界条件**：
  1. 放右括号的条件误写成 `right < n` 而不是 `right < left`，会生成 `")("` 等大量非法序列。
  2. 写了 `if (left < n) ... else if (right < left) ...`，互斥判断导致合法分支丢失（两个 `if` 必须独立并列）。
  3. 使用 `StringBuilder` 时忘记在每个分支结束后 `deleteCharAt(sb.length() - 1)`，导致路径污染（用定长 `char[2 * n]` 按 `left + right` 覆写可彻底避免此问题）。

- **同类题与大厂变式**：
  - **20. 有效的括号**：包含 `()[]{}` 三种括号的合法性判定；用 `Deque` 模拟栈。
  - **32. 最长有效括号**：求给定括号串的最长合法子串长度；DP、栈或左右双向计数器扫描（$O(1)$ 空间）。
  - **301. 删除无效的括号（困难）**：删除最少数量的非法括号返回所有合法结果；先统计多余的左右括号数，再用回溯 + 树层去重剪枝（或 BFS 按层删除）。

- **30 秒面试口述模板**：
  > 与其枚举全部 `2^(2n)` 种序列再校验合法性，不如在生成阶段直接剪枝。任何合法括号串都满足两个约束：左括号总数不超过 `n`，且任意时刻右括号数量不能超过左括号。所以我用一个长度为 `2n` 的 `char[]` 记录路径，递归维护已放置的 `left` 和 `right`：只要 `left < n` 就尝试放 `'('`，只要 `right < left` 就尝试放 `')'`，两个分支独立探测。到达 `left == n && right == n` 时直接收集，合法结果数就是第 `n` 个卡特兰数，时间 `O(4^n / sqrt(n))`，额外空间 `O(n)`。

---

### 79. 单词搜索（中等 · 面试频率 ★★★）

- **一句话题意**：给定 `m × n` 字符网格 `board` 和目标单词 `word`，判断 `word` 是否能由网格中水平或垂直相邻的单元格依次连接构成；同一路径中每个单元格最多使用一次。

- **解题思路与洞察**：
  - 单词的起点可以在网格的任意位置，因此外层遍历全部 `(r, c)` 作为起点发起四方向 DFS；一旦某条路径匹配完成立刻返回 `true`。
  - 与 200 岛屿数量不同，本题属于**路径搜索**而非连通块遍历：某条岔路走不通时，沿途格子的访问状态必须**回溯撤销**，否则会阻挡其他路径经过该格子。
  - 空间优化上，题目限定网格仅含大小写英文字母，因此可以直接将当前格子原地改成哨兵字符 `'\0'` 作为访问标记，回溯时还原原字符，省去 $O(mn)$ 的 `boolean[][] visited` 数组。

- **最优解法（Java 17）**：

```java
class Solution {
    private static final int[][] DIRS = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};

    public boolean exist(char[][] board, String word) {
        int m = board.length, n = board[0].length;
        char[] chars = word.toCharArray();
        if (chars.length > m * n) {
            return false;
        }
        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (dfs(board, chars, r, c, 0)) {
                    return true;
                }
            }
        }
        return false;
    }

    private boolean dfs(char[][] board, char[] word, int r, int c, int idx) {
        if (board[r][c] != word[idx]) {
            return false;
        }
        // 最后一个字符匹配成功直接返回，完美兼容 1x1 单格棋盘
        if (idx == word.length - 1) {
            return true;
        }
        char saved = board[r][c];
        board[r][c] = '\0'; // 原地标记已访问
        for (int[] d : DIRS) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < board.length && nc >= 0 && nc < board[0].length
                    && board[nr][nc] != '\0') {
                if (dfs(board, word, nr, nc, idx + 1)) {
                    board[r][c] = saved; // 提前返回前也恢复现场，避免污染调用方输入
                    return true;
                }
            }
        }
        board[r][c] = saved; // 回溯撤销标记
        return false;
    }
}
```

- **追问 / 进阶优化（字节/美团高频追问：全是 `'a'` 只有末尾是 `'b'` 导致指数爆炸怎么办？）**：
  只需在 DFS 前加 10 行 $O(mn)$ 预处理即可把最坏用例从超时压到 0ms：
  1. **频次预检**：用 `int[128]` 统计 `board` 和 `word` 中各字符出现次数，若 `word` 某字符数量大于 `board` 直接返回 `false`。
  2. **稀有端优先反转**：若 `board` 中 `word` 首字符数量 > 尾字符数量，直接**反转 `word`** 从出现更少的尾部开搜，大幅削减起始分支数！

- **复杂度分析**：时间复杂度 $O(m \cdot n \cdot 3^L)$，$L$ 为单词长度，最坏枚举 $m \cdot n$ 个起点，除首步外每步不能回头最多 3 个方向；空间复杂度 $O(L)$，原地标记省去 `visited` 矩阵，仅占递归栈深度 $L$。

- **易错点与边界条件**：
  1. **单格矩阵 `1×1` 漏判**：如果把终止条件写成 `idx == word.length` 放在四方向递归入口，当棋盘只有 `[['a']]` 且 `word = "a"` 时，四方向全部越界，循环不进入递归就会误判 `false`；必须在校验 `board[r][c] == word[idx]` 后立刻检查 `idx == word.length - 1`。
  2. **把回溯写成岛屿遍历**：走完一条失败路径忘记把 `board[r][c]` 复原，导致后续合法路径无法经过该格子。
  3. 仅在失败分支恢复 `board[r][c]` 而在 `return true` 前忘记恢复，虽然 LeetCode 只判布尔值，但在工程/并发场景下会悄悄破坏入参矩阵。

- **同类题与大厂变式**：
  - **212. 单词搜索 II（困难）**：给定成百上千个单词找所有能拼出的词；把所有词建一棵 **Trie（前缀树）**，在网格上跑一次回溯，同时对已匹配的叶子摘除剪枝。
  - **200. 岛屿数量**：同样是二维网格 DFS，但找连通块时访问过就永久沉岛，**不需要**回溯撤销。
  - **1219. 黄金矿工**：网格回溯求不重复走过格子的最大路径和，原地置 `0` 并在回溯时还原金矿值。

- **30 秒面试口述模板**：
  > 这道题要找网格中是否存在匹配目标单词的不重复路径，我用二维网格回溯来解。外层枚举每个格子作为起点，进入 DFS 后先判断当前字符是否匹配 `word[idx]`，若已匹配到最后一位直接返回 `true`，这样也能自然兼容 `1×1` 的网格。为了省掉 `visited` 数组，我把当前格子原地改成 `'\0'` 标记已访问，向四个方向继续递归，无论成败返回前都还原现场。时间复杂度 `O(m * n * 3^L)`，空间 `O(L)`。如果面试需要进一步防极端重复字符卡超时，还可以在开搜前做字符频次统计，并把首尾出现更少的一端作为搜索起点。

---

### 131. 分割回文串（中等 · 面试频率 ★★）

- **一句话题意**：给定一个小写字母字符串 `s`（`1 <= s.length <= 16`），将 `s` 分割成若干子串，使每个子串都是回文串，返回所有可能的分割方案。

- **解题思路与洞察**：
  - 把长度为 $n$ 的字符串切分，本质是在相邻字符间的 $n - 1$ 个缝隙里决定切或不切，最多有 $2^{n-1}$ 种切法。
  - 用「枚举选哪个」视角建模：递归参数 `start` 表示当前待切割后缀的起点，循环枚举这一刀切到的右端点 `end`（`start <= end < n`）；只有当 `s[start..end]` 是回文串时，才把它加入路径并递归处理 `end + 1`。
  - 朴素回溯每次都用双指针 $O(n)$ 校验 `s[start..end]` 是否回文，同一子串会被反复检验多次；先用区间 DP 在 $O(n^2)$ 时间内预处理二维布尔表 `isPal[i][j]`，回溯阶段即可 $O(1)$ 查表判定。

- **最优解法（Java 17）**：

```java
class Solution {
    public List<List<String>> partition(String s) {
        int n = s.length();
        boolean[][] isPal = new boolean[n][n];
        // DP 预处理所有子串回文性：状态转移依赖左下角 isPal[i + 1][j - 1]，因此 i 倒序、j 正序
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i; j < n; j++) {
                if (s.charAt(i) == s.charAt(j) && (j - i <= 2 || isPal[i + 1][j - 1])) {
                    isPal[i][j] = true;
                }
            }
        }

        List<List<String>> res = new ArrayList<>();
        backtrack(s, 0, isPal, new ArrayList<>(), res);
        return res;
    }

    private void backtrack(String s, int start, boolean[][] isPal,
                           List<String> path, List<List<String>> res) {
        if (start == s.length()) {
            res.add(new ArrayList<>(path));
            return;
        }
        for (int end = start; end < s.length(); end++) {
            if (!isPal[start][end]) {
                continue; // 只能 continue，不能 break：更长的子串仍可能是回文
            }
            path.add(s.substring(start, end + 1));
            backtrack(s, end + 1, isPal, path, res);
            path.remove(path.size() - 1);
        }
    }
}
```

- **追问 / 进阶要点**：
  - **时空权衡讨论**：预处理 `isPal` 表需要 $O(n^2)$ 空间；如果不预处理而改为双指针现场判回文，额外空间降至 $O(n)$，最坏时间复杂度仍同阶为 $O(n \cdot 2^n)$（因为全相同字符如 `"aaa...a"` 时每次生成子串本身就需要 $O(n)$）。面试中主动说出这一权衡非常加分。
  - **若题目只求「最少切几刀」**：不能用回溯，转成 132 题一维线性 DP（复用这里的 `isPal` 预处理表）。

- **复杂度分析**：时间复杂度 $O(n \cdot 2^n)$，最坏全相同字符有 $2^{n-1}$ 种切法，每种切法构造全部子串总长 $O(n)$（$O(n^2)$ 预处理被指数项支配）；空间复杂度 $O(n^2)$，用于存储 `isPal` 回文表（递归栈为 $O(n)$，不计返回值）。

- **易错点与边界条件**：
  1. **把 `continue` 误写成 `break`**：例如 `"aba"`，当 `start = 0, end = 1` 时 `"ab"` 不是回文，但 `end = 2` 时 `"aba"` 是回文，绝不能中断循环。
  2. **DP 预处理遍历方向写反**：`isPal[i][j]` 依赖 `isPal[i + 1][j - 1]`，如果 `i` 正序从 `0` 到 `n - 1` 枚举，查到的 `isPal[i + 1][j - 1]` 全是未计算的 `false`。
  3. **`substring` 右边界漏加 `1`**：Java 的 `s.substring(start, end + 1)` 是左闭右开，写成 `s.substring(start, end)` 会切出空串并导致死逻辑。

- **同类题与大厂变式**：
  - **132. 分割回文串 II（困难）**：求分割成回文串的**最少切割次数**；先用本题同款 $O(n^2)$ DP 建 `isPal`，再做 `dp[j] = min(dp[i - 1] + 1)` 线性 DP。
  - **93. 复原 IP 地址（高频！）**：同样是字符串切割回溯，但固定切 4 段、每段值在 `[0, 255]` 且禁止多位数前导零（如 `"01"`），剩余字符过长/过短可提前剪枝。
  - **140. 单词拆分 II**：将字符串按字典拆分成所有合法句子；可用记忆化搜索（`Map<Integer, List<String>>`）避免重复计算同一后缀。

- **30 秒面试口述模板**：
  > 分割回文串可以看作从左到右不断枚举下一刀的落点。为了避免回溯过程中重复判断同一个子串是不是回文，我先用区间 DP 在 `O(n^2)` 时间内预处理出 `isPal[i][j]` 表（`i` 倒序、`j` 正序）。然后做回溯：维护当前起点 `start`，循环枚举右端点 `end`，如果 `isPal[start][end]` 为真就把这段子串加入路径并递归 `end + 1`，不为真就 `continue`——注意这里不能 `break`，因为更长的子串仍可能是回文。走到串尾收集结果，整体时间 `O(n * 2^n)`，空间 `O(n^2)`。

---

### 51. N 皇后（困难 · 面试频率 ★★）

- **一句话题意**：在 `n × n` 国际象棋棋盘上放置 `n` 个皇后（`1 <= n <= 9`），使任意两个皇后不在同一行、同一列或同一斜线上，返回所有不同的棋盘方案。

- **解题思路与洞察**：
  - 朴素做法在 $n^2$ 个格子中选 $n$ 个再校验，搜索空间巨大；注意到每行**有且仅有**一个皇后，立刻将二维问题降维为按行决策的一维排列：`queens[row] = col` 表示第 `row` 行皇后放在第 `col` 列。
  - 若每次放皇后都向上扫描已放的 `row` 行检查列和对角线，单次校验需 $O(n)$；利用数学不变量可将冲突检测降至 **$O(1)$**：
    - 同列：`col` 相同 → `boolean[n] colUsed`
    - 同主对角线（左上→右下）：`row - col` 为定值，范围 `[-(n-1), n-1]`，平移 `+(n - 1)` 映射到 `[0, 2n - 2]` → `boolean[2 * n - 1] diag1`
    - 同副对角线（右上→左下）：`row + col` 为定值，范围 `[0, 2n - 2]` → `boolean[2 * n - 1] diag2`
  - 仅在 `row == n` 到达合法叶子时，再根据 `queens[]` 一次性拼装棋盘字符串，避免搜索过程中频繁修改 `char[][]`。

- **最优解法（Java 17）**：

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> res = new ArrayList<>();
        int[] queens = new int[n]; // queens[r] = c 表示第 r 行皇后在第 c 列
        boolean[] colUsed = new boolean[n];
        boolean[] diag1 = new boolean[2 * n - 1]; // 主对角线：r - c + (n - 1)
        boolean[] diag2 = new boolean[2 * n - 1]; // 副对角线：r + c
        backtrack(0, n, queens, colUsed, diag1, diag2, res);
        return res;
    }

    private void backtrack(int row, int n, int[] queens, boolean[] colUsed,
                           boolean[] diag1, boolean[] diag2, List<List<String>> res) {
        if (row == n) {
            res.add(buildBoard(queens, n));
            return;
        }
        for (int col = 0; col < n; col++) {
            int d1 = row - col + n - 1;
            int d2 = row + col;
            if (colUsed[col] || diag1[d1] || diag2[d2]) {
                continue;
            }
            queens[row] = col;
            colUsed[col] = diag1[d1] = diag2[d2] = true;
            backtrack(row + 1, n, queens, colUsed, diag1, diag2, res);
            colUsed[col] = diag1[d1] = diag2[d2] = false;
        }
    }

    private List<String> buildBoard(int[] queens, int n) {
        List<String> board = new ArrayList<>(n);
        char[] rowChars = new char[n];
        for (int r = 0; r < n; r++) {
            Arrays.fill(rowChars, '.');
            rowChars[queens[r]] = 'Q';
            board.add(new String(rowChars));
        }
        return board;
    }
}
```

- **追问 / 进阶解法（位运算状态压缩，高阶性能优化加分项）**：
  当面试官追问「空间还能不能更省 / 52 题只求方案数怎么优化常数？」时，可以用 3 个 `int` 位掩码替代三个布尔数组：下一行主对角线冲突整体左移 1 位，副对角线冲突整体右移 1 位，并用 `avail & -avail` 直接跳到下一个合法列（省去无效列的循环）：

```java
class SolutionBitmask {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> res = new ArrayList<>();
        int[] queens = new int[n];
        int fullMask = (1 << n) - 1;
        dfs(0, n, fullMask, 0, 0, 0, queens, res);
        return res;
    }

    private void dfs(int row, int n, int fullMask, int cols, int diag1, int diag2,
                     int[] queens, List<List<String>> res) {
        if (row == n) {
            List<String> board = new ArrayList<>(n);
            char[] rowChars = new char[n];
            for (int r = 0; r < n; r++) {
                Arrays.fill(rowChars, '.');
                rowChars[queens[r]] = 'Q';
                board.add(new String(rowChars));
            }
            res.add(board);
            return;
        }
        // 所有可放列的位置对应二进制位为 1
        int avail = fullMask & ~(cols | diag1 | diag2);
        while (avail != 0) {
            int bit = avail & -avail; // 取出最低位的 1
            avail &= avail - 1;       // 消去最低位的 1
            queens[row] = Integer.numberOfTrailingZeros(bit);
            dfs(row + 1, n, fullMask,
                cols | bit,
                ((diag1 | bit) << 1) & fullMask,
                (diag2 | bit) >>> 1,
                queens, res);
        }
    }
}
```

- **复杂度分析**：时间复杂度 $O(n!)$，第 0 行最多选 $n$ 列，第 1 行最多 $n - 1$ 列……受对角线剪枝实际远小于 $n!$，每个合法解构造棋盘耗费 $O(n^2)$；空间复杂度 $O(n)$，为递归栈、`queens` 及三个占用数组（不计返回值）。

- **易错点与边界条件**：
  1. **主对角线下标出现负数越界**：`row - col` 最小为 `-(n - 1)`，忘记加上偏移量 `n - 1` 会直接抛出 `ArrayIndexOutOfBoundsException`。
  2. **对角线数组长度开小**：`row + col` 最大为 `2n - 2`，数组长度必须至少 `2 * n - 1`（开 `n` 必越界）。
  3. **忘记撤销全部三个标记**：回溯时只重置了 `colUsed[col]` 漏掉 `diag1` 或 `diag2`，导致后续合法解全部被误杀。

- **同类题与大厂变式**：
  - **52. N 皇后 II**：只要求返回不同解决方案的总数；去掉 `queens` 和 `buildBoard`，直接用上面的位运算版本做计数，极速 AC。
  - **37. 解数独（困难）**：二维多约束回溯典范；用三个 `boolean[9][9]`（或 3 个 `int[9]` 位掩码）分别记录每行、每列、每个 `3×3` 宫格（编号 `(r / 3) * 3 + c / 3`）已填数字，填满即提前返回 `true`。

- **30 秒面试口述模板**：
  > N 皇后因为每行恰好放一个，我可以按行逐层回溯，每层枚举当前行放在哪一列。核心优化是把冲突判断做成 `O(1)`：同一列用 `col` 标记，同一主对角线满足 `row - col` 为定值（加偏移 `n - 1` 映射到数组），同一副对角线满足 `row + col` 为定值，用三个布尔数组分别记录占用状态。只在递归到第 `n` 行时再一次性把记录列号的 `queens` 数组转成棋盘字符串。时间复杂度上界 `O(n!)`，额外空间 `O(n)`；如果进一步优化常数，还可以把三个布尔数组压缩成三个 `int` 位掩码用 `lowbit` 跳跃枚举。

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :---: | :--- | :--- | :--- | :---: |
| 46 | 全排列 | `used[]` 回溯 / 原地交换 | 顺序敏感每层从 `0` 搜，`used` 判重、叶子深拷贝 | ★★★ |
| 78 | 子集 | `start` 回溯 / 位掩码迭代 | `i + 1` 不回头，递归树**每个节点**都是答案 | ★★★ |
| 17 | 电话号码的字母组合 | 静态映射表 + 定长 `char[]` 回溯 | 多集合笛卡尔积免去重，**先特判空串返回 `[]`** | ★★ |
| 39 | 组合总和 | 排序剪枝 + 传 `i` 可复选回溯 | 升序遇超额直接 `break`，传 `i` 可复选且防排列重复 | ★★★ |
| 22 | 括号生成 | 双计数剪枝回溯（卡特兰数） | `left < n` 放左、`right < left` 放右，两分支并列独立 | ★★★ |
| 79 | 单词搜索 | 网格四向 DFS + 原地 `'\0'` 标记 | 末位即返回兼容 `1×1`，路径失败/成功都要还原现场 | ★★★ |
| 131 | 分割回文串 | 区间 DP 预处理 + 切割回溯 | `i` 倒序建 `isPal`，非回文只能 `continue` 绝不 `break` | ★★ |
| 51 | N 皇后 | 按行回溯 + 3 组占用表 / 位掩码 | 列 `col`、主 `r-c+n-1`、副 `r+c` 实现 `O(1)` 判冲突 | ★★ |
