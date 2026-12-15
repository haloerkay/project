# 专题十一：二分查找（Binary Search）

> **适用目标**：2027 届字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试
> **覆盖题单（6 题）**：35、74、34、33、153、4

---

## 一、专题总览

### 1.1 核心思想：红蓝染色法与 `lower_bound` 统一模板

二分查找号称「思路很简单，细节是魔鬼」：到底是 `left <= right` 还是 `left < right`？更新 `right = mid` 还是 `right = mid - 1`？返回 `left` 还是 `right`？

大厂面试彻底告别死记硬背的终极武器是 **红蓝染色法（Loop Invariant 循环不变量）**：

1. **寻找二段性（单调谓词）**：二分并不局限于「严格有序数组」，只要能找到一个判定条件 `isBlue(i)`，把区间分成左半边全为**红色（不满足）**、右半边全为**蓝色（满足）**，就能二分！
2. **牢记一个循环不变量**（全专题统一采用**闭区间 `[left, right]`**）：
   - `[0, left - 1]` 恒为**红色**（`< target` 或不满足条件）
   - `[right + 1, n - 1]` 恒为**蓝色**（`>= target` 或满足条件）
   - `[left, right]` 是当前**尚未染色**的待查区间
3. **三行死规律（永不死循环）**：
   - 循环条件固定 `while (left <= right)`（只要还有未染色元素就继续）；
   - `mid` 染红 → `left = mid + 1`；`mid` 染蓝 → `right = mid - 1`（每轮区间严格缩小至少 1）；
   - 循环结束时必然 `left == right + 1`：**`left` 永远指向第一个蓝色元素（`lower_bound`）**，**`right`（即 `left - 1`）永远指向最后一个红色元素**！

```mermaid
flowchart LR
    R["红区: 0 .. left-1 (恒不满足)"] --> U["待查区间: left .. right"]
    U --> B["蓝区: right+1 .. n-1 (恒满足)"]
```

#### 四大边界查询一键转化为 `lower_bound`（升序整数数组）

只要背熟一个 **`lowerBound(nums, target)`（返回首个 `>= target` 的下标，全红返回 `n`）**，四种常见查找全部秒杀：

| 目标查询 | 等价 `lower_bound` 转换 | 说明（防溢出提醒） |
| :--- | :--- | :--- |
| 第一个 `>= x` | `lowerBound(nums, x)` | 标准 `lower_bound` |
| 第一个 `> x` | `lowerBound(nums, (long) x + 1)` | 传 `long` 避免 `x == Integer.MAX_VALUE` 时 `x + 1` 溢出 |
| 最后一个 `< x` | `lowerBound(nums, x) - 1` | 首个 `>= x` 的左边一位（即红区末尾 `right`） |
| 最后一个 `<= x` | `lowerBound(nums, (long) x + 1) - 1` | 首个 `> x` 的左边一位（如 34 题右边界） |

#### 附：闭区间 vs 左闭右开写法速查（面试只固定写一种，看懂另一种）

| 维度 | 闭区间 `[left, right]`（本专题主推） | 左闭右开 `[left, right)` |
| :--- | :--- | :--- |
| 初始值 | `left = 0, right = n - 1` | `left = 0, right = n` |
| 循环条件 | `while (left <= right)` | `while (left < right)` |
| `mid` 染红（不满足） | `left = mid + 1` | `left = mid + 1` |
| `mid` 染蓝（满足） | `right = mid - 1` | `right = mid` |
| 结束状态与返回值 | `left == right + 1`，返回 `left` | `left == right`，返回 `left` |

---

### 1.2 「题目特征 → 解题套路」识别表

| 题目特征 | 典型题号 | 二段性构造方式 | 关键细节 |
| :--- | :--- | :--- | :--- |
| **有序数组找插入点 / 精确查值** | 35、704 | 红 `< target`，蓝 `>= target` | 精确查找需额外校验 `left < n && nums[left] == target` |
| **有序数组找左右边界 / 频次** | 34 | 复用 `lowerBound(target)` 与 `lowerBound((long) target + 1) - 1` | 空数组特判 + `long` 防 `target + 1` 溢出 |
| **严格递增二维矩阵** | 74 | 虚拟一维下标 `mid` 映射到 `(mid / n, mid % n)` | 除以**列数 `n`** 而非行数 `m` |
| **旋转数组找最值 / 局部峰谷** | 153、162 | 与固定锚点 `nums[n - 1]`（或相邻 `nums[mid + 1]`）比较 | 锚点 `n - 1` 天然为蓝，只需搜 `[0, n - 2]` |
| **旋转数组找目标值** | 33、81 | 每次二分必有一半有序，判断 `target` 是否落在有序半边 | 判左有序必须写 `nums[left] <= nums[mid]`（含等号） |
| **双有序数组求中位数 / 第 K 小** | 4 | 在**较短数组**上二分划分线 `i`，令 `j = half - i` | 保证 `m <= n` 使 `j` 永不越界，边界补 `±INF` |
| **答案二分（最大化最小值 / 最小化最大值）** | 875、1011、410 | 对答案值域二分，写 $O(n)$ 贪心 `check(mid)` 函数 | 字节/美团笔试高频，同样直接套红蓝模板 |

---

### 1.3 通用 Java 17 代码模板（直接背诵）

```java
class BinarySearchTemplate {
    /**
     * 闭区间红蓝染色统一模板：
     * 返回升序数组中第一个 >= target 的下标；若所有元素均 < target，返回 nums.length。
     * 参数使用 long，天然兼容 lowerBound(nums, (long) target + 1) 不溢出。
     */
    public int lowerBound(int[] nums, long target) {
        int left = 0, right = nums.length - 1;
        // 循环不变量：[0, left - 1] 恒红（< target），[right + 1, n - 1] 恒蓝（>= target）
        while (left <= right) {
            int mid = left + ((right - left) >>> 1); // 防 (left + right) int 溢出
            if (nums[mid] < target) {
                left = mid + 1;  // mid 染红，缩小左边界
            } else {
                right = mid - 1; // mid 染蓝，缩小右边界
            }
        }
        return left; // 循环结束时 left == right + 1，指向首个蓝色位置
    }
}
```

---

### 1.4 本专题高频踩坑清单

1. **`(left + right) / 2` 发生 `int` 溢出**：当数组长度或值域接近 `Integer.MAX_VALUE`（如 278 第一个错误的版本、69 平方根）时，加法会溢出成负数，必须养成肌肉记忆写 `left + ((right - left) >>> 1)`。
2. **返回前忘记越界校验**：`lowerBound` 在所有元素都 `< target` 时会返回 `nums.length`，直接访问 `nums[left]` 必然抛出 `ArrayIndexOutOfBoundsException`，精确查找前务必写 `if (left == nums.length || nums[left] != target)`。
3. **区间定义与更新语句混搭导致死循环**：在 `while (left < right)` 模式下把 `mid` 算成向下取整却写 `left = mid`，当只剩 2 个元素时 `mid == left` 会原地死循环；全程锁死闭区间 `left = mid + 1 / right = mid - 1` 可彻底根治死循环。
4. **33 题判左半边有序漏写等号**：写 `nums[left] < nums[mid]` 在 2 元素区间（如 `[3, 1]` 找 `1`）时 `left == mid`，会错误掉进右半边分支导致误判。
5. **只记「数组有序才能二分」的思维定势**：面试官问 153、162、4 或业务限流阈值二分时，核心是**构造二段性（红蓝单调边界）**而非整体排序。

---

## 二、逐题精讲

### 35. 搜索插入位置（简单 · 面试频率 ★★）

- **一句话题意**：给定无重复元素的升序数组 `nums` 和目标值 `target`，若 `target` 存在则返回其下标，否则返回它按顺序插入后的下标，要求 $O(\log n)$ 时间。

- **解题思路与洞察**：
  - 朴素做法是从左到右线性扫描找第一个 `>= target` 的位置，时间 $O(n)$，未利用数组有序性。
  - 题目两种情况可以彻底合一：无论 `target` 是否存在于数组中，答案都是**第一个大于等于 `target` 的元素下标**（若所有元素都小于 `target`，则插入到末尾 `nums.length`）。
  - 这正是红蓝染色 `lower_bound` 的标准定义：`< target` 染红、`>= target` 染蓝，二分结束直接返回 `left`。

- **最优解法（Java 17）**：

```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        // 循环不变量：[0, left - 1] 恒 < target（红），[right + 1, n - 1] 恒 >= target（蓝）
        while (left <= right) {
            int mid = left + ((right - left) >>> 1);
            if (nums[mid] < target) {
                left = mid + 1;  // 染红，答案一定在 mid 右侧
            } else {
                right = mid - 1; // 染蓝，答案可能是 mid 或在其左侧
            }
        }
        return left; // 首个 >= target 的位置；全红时自然等于 nums.length
    }
}
```

- **复杂度分析**：时间复杂度 $O(\log n)$，每轮将待查区间严格折半；空间复杂度 $O(1)$，仅用常数个指针变量。

- **易错点与边界条件**：
  1. `target` 大于数组全部元素时，答案应为 `nums.length`；若在左闭右开写法中把 `right` 误初始化为 `nums.length - 1`，最大只能返回 `n - 1` 而丢掉末尾插入位。
  2. `target` 小于数组全部元素时，循环结束 `left = 0, right = -1`，必须返回 `left` 而不是 `right`。
  3. 若在 `nums[mid] == target` 时提前 `return mid` 本题虽可行（因元素互异），但一旦推广到含重复元素的数组就会破坏「找第一个位置」的不变量，建议直接统一走 `lower_bound`。

- **同类题与大厂变式**：
  - **704. 二分查找**：精确查找目标值；直接调本题逻辑，再加一句 `return (left < nums.length && nums[left] == target) ? left : -1;`。
  - **278. 第一个错误的版本**：数组换成 API `isBadVersion(v)`，范围 `1..n`（`n <= 2^31 - 1`）；标准红蓝染色，必须用 `left + ((right - left) >>> 1)` 防溢出。
  - **69. x 的平方根**：值域二分找最后一个满足 `mid * mid <= x` 的整数；用 `long` 计算平方或写 `mid <= x / mid` 防 `int` 溢出。

- **30 秒面试口述模板**：
  > 这道题无论是找到目标值还是找插入位置，本质上都是在升序数组里找第一个大于等于 `target` 的下标，也就是标准的 `lower_bound`。我用闭区间 `[left, right]` 配合红蓝染色来写：维护 `left` 左边全小于 `target`、`right` 右边全大于等于 `target`。每次取防溢出的中点 `mid`，小于 `target` 就 `left = mid + 1`，否则 `right = mid - 1`。循环结束时 `left` 就是答案，也能自然处理插在队头 `0` 和队尾 `n` 的边界。时间 `O(log n)`，空间 `O(1)`。

---

### 74. 搜索二维矩阵（中等 · 面试频率 ★★）

- **一句话题意**：给定 `m × n` 矩阵，每行从左到右升序，且每行首元素严格大于上一行尾元素；判断 `target` 是否存在于矩阵中。

- **解题思路与洞察**：
  - 朴素做法暴力遍历 $O(mn)$，或者逐行二分 $O(m \log n)$，都没有充分利用「行间也严格递增」的条件。
  - 将矩阵按行首尾拼接后，整体恰好是一条长度为 `m * n` 的**严格有序一维数组**；无需真的分配一维数组，虚拟下标 `mid` 与二维坐标之间存在一一映射：`row = mid / n`、`col = mid % n`。
  - 直接在 `[0, m * n - 1]` 上执行一次标准二分，即可在 $O(\log(mn))$ 时间内完成查找。

- **最优解法（Java 17）**：

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length, n = matrix[0].length;
        int left = 0, right = m * n - 1;
        while (left <= right) {
            int mid = left + ((right - left) >>> 1);
            // 虚拟一维下标转二维坐标：除以列数 n 得行号，对列数 n 取模得列号
            int val = matrix[mid / n][mid % n];
            if (val == target) {
                return true;
            } else if (val < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return false;
    }
}
```

- **追问 / 进阶解法（两次二分 vs 右上角排除法）**：
  - **两次二分**（防大矩阵 `m * n` 溢出 + 避免除法/取模指令开销）：先对第 `0` 列做一次二分，找最后一个 `matrix[r][0] <= target` 的行 `row`（若 `row < 0` 直接返回 `false`），再在 `matrix[row]` 内做一次标准二分。总复杂度同样为 $O(\log m + \log n) = O(\log(mn))$。
  - **与 240 题的本质区分**：如果面试官去掉「行首 > 上一行尾」的条件，只保留「每行升序、每列升序」，拉直后不再有序，此时必须改用从**右上角（或左下角）出发的 Z 字形排除法**（240 题），时间 $O(m + n)$。

- **复杂度分析**：时间复杂度 $O(\log(mn))$，等价于在长度为 $m \cdot n$ 的有序序列上执行一次二分；空间复杂度 $O(1)$，仅用常数个变量。

- **易错点与边界条件**：
  1. **行列映射把 `n` 误写成 `m`**：`mid / m` 和 `mid % m` 在非方阵（如 `3 × 4`）时会直接数组越界或查错元素，记住**每行有 `n` 个元素，所以除以/取模列数 `n`**。
  2. **超大矩阵的 `m * n` 溢出**：本题 `m, n <= 100` 不会溢出，但若面试官追问 `m, n <= 10^5`，应指出需用 `long` 或改用两次二分避免乘法溢出。
  3. **单行 / 单列矩阵**：`1 × 1`、`1 × n`、`m × 1` 均需确保 `right = m * n - 1 >= 0` 且不会发生除以 0（题目保证 `m, n >= 1`）。

- **同类题与大厂变式**：
  - **240. 搜索二维矩阵 II**：每行升序、每列升序，但行间可能交叉；不能拉直二分，从右上角 `(0, n - 1)` 出发，大了往左、小了往下，$O(m + n)$。
  - **378. 有序矩阵中第 K 小的元素**：同 240 矩阵性质，求第 `k` 小；按**值域**二分答案 `mid`，用左下角阶梯法 $O(n)$ 统计 `<= mid` 的元素个数。
  - **1351. 统计有序矩阵中的负数**：行列均非递增；从右上角阶梯统计 $O(m + n)$ 或逐行二分 $O(m \log n)$。

- **30 秒面试口述模板**：
  > 因为矩阵不仅每行递增，而且下一行第一个数严格大于上一行最后一个数，所以把它按行展开逻辑上就是一个长度为 `m * n` 的有序数组。我们不需要真开辟新数组，直接在 `[0, m * n - 1]` 上做一次标准二分，每次通过 `mid / n` 和 `mid % n`——注意都是用列数 `n`——就能 `O(1)` 拿到对应矩阵元素。时间复杂度 `O(log(mn))`，空间 `O(1)`。如果 `m * n` 非常大担心溢出，也可以拆成先对首列二分定位行、再对该行二分的两次二分写法。

---

### 34. 在排序数组中查找元素的第一个和最后一个位置（中等 · 面试频率 ★★★）

- **一句话题意**：给定非递减整数数组 `nums`（可能为空）和目标值 `target`，找出 `target` 在数组中的开始位置和结束位置；若不存在返回 `[-1, -1]`，要求 $O(\log n)$ 时间。

- **解题思路与洞察**：
  - 朴素改进是先用二分找到任意一个 `target`，再向左右线性扩散寻找边界；但若数组全是 `target`（如 `[8, 8, ..., 8]`），扩散会直接退化为 $O(n)$，大厂面试中写扩散必挂！
  - 必须两次二分彻底做到严格 $O(\log n)$：利用总览的 `lowerBound` 转换技巧，**只需写一个辅助函数**即可同时定位左右边界：
    - 左边界 `start = lowerBound(nums, target)`（首个 `>= target` 的下标）；
    - 若 `start == nums.length || nums[start] != target`，说明 `target` 不存在，直接返回 `[-1, -1]`；
    - 否则右边界就是首个 `>= target + 1` 的前一位：`end = lowerBound(nums, (long) target + 1) - 1`。

- **最优解法（Java 17）**：

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        int start = lowerBound(nums, target);
        // 越界或对应位置值不等于 target，说明数组中不存在该目标
        if (start == nums.length || nums[start] != target) {
            return new int[]{-1, -1};
        }
        // 使用 long 防止 target == Integer.MAX_VALUE 时 target + 1 溢出
        int end = lowerBound(nums, (long) target + 1) - 1;
        return new int[]{start, end};
    }

    // 红蓝染色统一模板：返回第一个 >= target 的下标；全 < target 返回 nums.length
    private int lowerBound(int[] nums, long target) {
        int left = 0, right = nums.length - 1;
        while (left <= right) {
            int mid = left + ((right - left) >>> 1);
            if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return left;
    }
}
```

- **复杂度分析**：时间复杂度 $O(\log n)$，最多执行两次标准二分查找；空间复杂度 $O(1)$，仅使用常数个指针变量。

- **易错点与边界条件**：
  1. **空数组 `nums = []`**：`left = 0, right = -1`，不进循环返回 `start = 0`，必须先判断 `start == nums.length` 短路返回，否则访问 `nums[start]` 越界。
  2. **`target + 1` 整型溢出**：本题虽给了 `target <= 10^9`，但面试官常把数据范围放宽到整个 `int`；将 `lowerBound` 参数设为 `long` 并传 `(long) target + 1` 可一次根治溢出隐患。
  3. **存在性校验漏判 `nums[start] != target`**：当 `target` 介于数组某两个相邻元素之间（如 `[1, 3]` 找 `2`），`start = 1` 并未越界，但 `nums[1] == 3 != 2`。

- **同类题与大厂变式**：
  - **LCR 172. 统计目标成绩的出现次数（原剑指 Offer 53-I）**：求排序数组中 `target` 出现次数；直接用本题方法返回 `end - start + 1`（不存在返回 `0`）。
  - **2529. 正整数和负整数的最大计数**：非递减数组中分别求 `< 0` 与 `> 0` 的个数；负数个数为 `lowerBound(nums, 0)`，正数个数为 `n - lowerBound(nums, 1)`。
  - **2080. 区间内查询数字的频率（工程高频变式）**：高频查询子数组 `[left, right]` 内某值的出现次数；预处理 `Map<Integer, List<Integer>>` 存每个值的有序下标列表，单次查询在该列表中用两次 `lowerBound` 定位 `[left, right]` 区间长度。

- **30 秒面试口述模板**：
  > 这题绝不能先二分找到一个 `target` 再向左右线性扩展，因为全相同数组会退化成 `O(n)`。我的做法是复用同一个 `lowerBound` 函数找第一个大于等于目标值的位置：先查 `start = lowerBound(nums, target)`，如果 `start` 越界或者 `nums[start] != target`，直接返回 `[-1, -1]`；如果存在，右边界就是 `lowerBound(nums, (long) target + 1) - 1`，这里用 `long` 可以顺手防 `Integer.MAX_VALUE + 1` 溢出。两次二分总时间 `O(log n)`，空间 `O(1)`。

---

### 33. 搜索旋转排序数组（中等 · 面试频率 ★★★）

- **一句话题意**：给定元素互不相同的升序数组在未知下标处旋转一次后的结果 `nums` 以及目标值 `target`，若 `target` 存在返回其下标，否则返回 `-1`，要求 $O(\log n)$ 时间。

- **解题思路与洞察**：
  - 旋转后的数组由两段各自递增的子数组拼接而成（且左段最小值 > 右段最大值），整体不再单调，不能直接比较 `nums[mid]` 与 `target` 决定方向。
  - 关键洞察：**从任意中点 `mid` 将数组一分为二，左半 `[left, mid]` 和右半 `[mid, right]` 中至少有一半是严格有序的！**
  - 判断哪一半有序只需比较 `nums[left]` 与 `nums[mid]`：
    - 若 `nums[left] <= nums[mid]`，则左半 `[left, mid]` 有序；此时若 `target` 落在 `[nums[left], nums[mid])` 内，就收缩到左半 `right = mid - 1`，否则必然只能去右半 `left = mid + 1`；
    - 否则右半 `[mid, right]` 有序；若 `target` 落在 `(nums[mid], nums[right]]` 内，就收缩到右半 `left = mid + 1`，否则去左半 `right = mid - 1`。

- **最优解法（Java 17）**：

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        while (left <= right) {
            int mid = left + ((right - left) >>> 1);
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[left] <= nums[mid]) {
                // 左半区间 [left, mid] 有序（必须含等号，兼容 left == mid 的 2 元素场景）
                if (nums[left] <= target && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else {
                // 右半区间 [mid, right] 有序
                if (nums[mid] < target && target <= nums[right]) {
                    left = mid + 1;
                } else {
                    right = mid - 1;
                }
            }
        }
        return -1;
    }
}
```

- **追问 / 进阶解法（红蓝染色统一一次二分法）**：
  也能直接套红蓝染色模板：以末尾元素 `end = nums[n - 1]` 为参照判断 `nums[i]` 和 `target` 各自位于左段（`> end`）还是右段（`<= end`），定义 `isBlue(i)` 为「`nums[i]` 在旋转后的逻辑顺序中位于 `target` 或其右侧」：

```java
class SolutionRedBlue {
    public int search(int[] nums, int target) {
        int end = nums[nums.length - 1];
        int left = 0, right = nums.length - 1;
        while (left <= right) {
            int mid = left + ((right - left) >>> 1);
            if (isBlue(nums[mid], target, end)) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }
        return (left < nums.length && nums[left] == target) ? left : -1;
    }

    private boolean isBlue(int x, int target, int end) {
        if (x > end) {
            // x 在左段：只有当 target 也在左段且 x >= target 时，x 才是蓝
            return target > end && x >= target;
        }
        // x 在右段：target 在左段（必然在 x 左侧），或 target 也在右段且 x >= target
        return target > end || x >= target;
    }
}
```

- **复杂度分析**：时间复杂度 $O(\log n)$，每轮通过有序半边排除一半搜索区间；空间复杂度 $O(1)$，仅需常数个变量。

- **易错点与边界条件**：
  1. **`nums[left] <= nums[mid]` 漏写等号**：当剩余 `[3, 1]` 且 `target = 1` 时，`left = 0, right = 1, mid = 0`，若写成 `<` 会误判右半有序，进而错误执行 `right = mid - 1` 丢失 `1`。
  2. **端点包含关系写漏等号**：判断 `target` 是否在左有序区间必须写 `nums[left] <= target && target < nums[mid]`（漏掉 `nums[left] <= target` 会错过 `target == nums[left]` 的情况）；右半区间同理必须写 `target <= nums[right]`。
  3. **把旋转数组当成必旋转（未旋转的升序数组也是合法输入）**：上述两种解法对完全未旋转的升序数组均天然兼容。

- **同类题与大厂变式**：
  - **81. 搜索旋转排序数组 II**：数组允许存在重复元素；当 `nums[left] == nums[mid] && nums[mid] == nums[right]` 时无法区分哪半边有序，需 `left++; right--;` 收缩区间，最坏时间退化为 $O(n)$。
  - **153. 寻找旋转排序数组中的最小值**：不给 `target`，直接定位旋转拐点最小值。
  - **162. 寻找峰值**：无序数组找任意局部极大值；比较 `nums[mid]` 与 `nums[mid + 1]`，顺着「上坡方向」二分必能撞到峰值。

- **30 秒面试口述模板**：
  > 旋转排序数组虽然整体不单调，但有一个非常好的性质：从 `mid` 切开，左右两半必然至少有一半是严格有序的。我的做法是先判断 `nums[mid] == target`；如果不相等，就用 `nums[left] <= nums[mid]` 判断左半是否有序——注意带等号以兼容只剩两个元素时 `left == mid` 的情况。确定有序的那一半后，直接检查 `target` 是否落在该有序区间的值域内，在就往这半边缩，不在就去另一半。每轮稳定砍掉一半区间，时间 `O(log n)`，空间 `O(1)`。

---

### 153. 寻找旋转排序数组中的最小值（中等 · 面试频率 ★★★）

- **一句话题意**：给定元素互不相同的升序数组旋转 `1..n` 次后的结果 `nums`（`1 <= n <= 5000`），找出并返回其中的最小元素，要求 $O(\log n)$ 时间。

- **解题思路与洞察**：
  - 旋转后数组由两段递增区间组成：左段（最小值之前）所有元素都严格大于右段最大值 `nums[n - 1]`；右段（从最小值到末尾）所有元素都小于等于 `nums[n - 1]`（数组完全未旋转时全部属于右段）。
  - 注意：**不要拿 `nums[0]` 做固定参照**（未旋转时全数组都 $\ge$ `nums[0]`，无法与已旋转区分，需要额外特判）；而拿**最后一个元素 `last = nums[n - 1]`** 做参照，天然兼容旋转和未旋转两种情况！
  - 套入红蓝染色模板：`> last` 为红（最小值左侧），`<= last` 为蓝（最小值及其右侧）。由于 `n - 1` 自身必然是蓝色，只需在 `[0, n - 2]` 中找第一个蓝色下标 `left`，最终 `nums[left]` 即为最小值！

- **最优解法（Java 17）**：

```java
class Solution {
    public int findMin(int[] nums) {
        int n = nums.length;
        int last = nums[n - 1];
        // 红蓝染色：> last 为红（左段），<= last 为蓝（右段，含最小值）
        // 下标 n - 1 必然为蓝，只需在 [0, n - 2] 寻找第一个蓝色位置
        int left = 0, right = n - 2;
        while (left <= right) {
            int mid = left + ((right - left) >>> 1);
            if (nums[mid] > last) {
                left = mid + 1;  // 染红：最小值一定在 mid 右侧
            } else {
                right = mid - 1; // 染蓝：最小值可能是 mid 或在其左侧
            }
        }
        return nums[left];
    }
}
```

- **追问 / 进阶解法（与动态 `nums[right]` 比较，直通 154 困难题）**：
  如果面试官立刻加码「数组里允许有重复元素怎么办？（即 154 题）」，固定比较 `nums[n - 1]` 会失效（如 `[2, 2, 2, 0, 2]` 中间和末尾都是 `2`，无法判断在左段还是右段）。此时需切换为**动态比较 `nums[mid]` 与 `nums[right]`**，并在相等时 `right--` 剥离重复末尾：

```java
class SolutionFor154 {
    public int findMinWithDuplicates(int[] nums) {
        int left = 0, right = nums.length - 1;
        while (left < right) {
            int mid = left + ((right - left) >>> 1);
            if (nums[mid] > nums[right]) {
                left = mid + 1;
            } else if (nums[mid] < nums[right]) {
                right = mid;
            } else {
                right--; // 无法判断在哪一段，安全丢弃右端点（至少还有 mid 保留相同值）
            }
        }
        return nums[left];
    }
}
```

- **复杂度分析**：时间复杂度 $O(\log n)$，每轮排除一半搜索区间；空间复杂度 $O(1)$，仅用常数个变量。

- **易错点与边界条件**：
  1. **用 `nums[0]` 当参照却忘记特判未旋转数组**：对于 `[1, 2, 3, 4]`，`nums[mid] >= nums[0]` 会把 `left` 一路推到末尾误返回 `4`；改用 `nums[n - 1]` 彻底规避此问题。
  2. **单元素数组 `nums = [1]`**：`left = 0, right = -1`，不进入循环直接返回 `nums[0]`，完全安全；如果把返回误写成 `nums[right]` 就会越界崩溃。
  3. **2 元素数组 `[2, 1]` 与 `[1, 2]`**：`left = 0, right = 0, mid = 0`；前者 `2 > 1` 得 `left = 1` 返回 `1`，后者 `1 <= 2` 得 `right = -1` 返回 `nums[0] = 1`，全覆盖无盲区。

- **同类题与大厂变式**：
  - **154. 寻找旋转排序数组中的最小值 II（困难）**：含重复元素；动态与 `nums[right]` 比较，相等时 `right--`，最坏 $O(n)$。
  - **33. 搜索旋转排序数组**：可先用本题定位最小值下标 `pivot`，再判断 `target` 属于左段还是右段执行标准二分（两段二分法，代码极易写对）。
  - **162. 寻找峰值**：与本题同款 `[0, n - 2]` 搜索区间，比较 `nums[mid] < nums[mid + 1]` 染红，否则染蓝，结束时 `left` 必为峰值。

- **30 秒面试口述模板**：
  > 这题用红蓝染色非常好理解：拿数组最后一个元素 `last = nums[n - 1]` 做参照，因为元素互不相同，最小值左边那段都严格大于 `last`（染红），最小值自己及它右边那段都小于等于 `last`（染蓝），而且哪怕数组完全没旋转这个性质也成立。既然 `n - 1` 已经是蓝色，我只需要在闭区间 `[0, n - 2]` 里二分找第一个蓝色位置：`nums[mid] > last` 就 `left = mid + 1`，否则 `right = mid - 1`。循环结束返回 `nums[left]`，时间 `O(log n)`，空间 `O(1)`。

---

### 4. 寻找两个正序数组的中位数（困难 · 面试频率 ★★★）

- **一句话题意**：给定长度分别为 `m` 和 `n` 的两个升序数组 `nums1`、`nums2`（`m + n >= 1`），求合并后的中位数，要求时间复杂度 $O(\log(m + n))$（最优可达 $O(\log(\min(m, n)))$）。

- **解题思路与洞察**：
  - 朴素归并需要 $O(m + n)$ 时间（双指针计数可将空间压到 $O(1)$，但时间仍不达标）。
  - 中位数的本质是一条**划分线**：把两个数组总共 `m + n` 个数切成左半边（共 `half = (m + n + 1) / 2` 个数）和右半边，使**左半边所有数 $\le$ 右半边所有数**。一旦 `nums1` 左边取了 `i` 个，`nums2` 左边必然取 `j = half - i` 个，只需确定唯一的自由度 `i`！
  - 先交换保证 `m <= n`（在较短数组上二分）：不仅让复杂度降到 $O(\log(\min(m, n)))$，更能从数学上保证对任意 `i ∈ [0, m]` 都有 `0 <= j <= n` 永不越界。
  - 合法划分需满足交叉有序：`nums1[i - 1] <= nums2[j]` 且 `nums2[j - 1] <= nums1[i]`。随着 `i` 增大，`nums1[i]` 增大而 `nums2[j - 1]` 减小，具备严格二段性！套入红蓝染色模板：在 `[0, m - 1]` 中找**第一个满足 `nums1[i] >= nums2[j - 1]` 的 `i`**（`i = m` 天然满足）：
    - 若 `i == 0`，左侧无 `nums1` 元素，自动满足 `nums1[i - 1] <= nums2[j]`；
    - 若 `i > 0`，因 `i - 1` 为红，必有 `nums1[i - 1] < nums2[half - (i - 1) - 1] = nums2[j]`，交叉条件双双成立！

- **最优解法（Java 17 · $O(\log(\min(m, n)))$ 划分线法）**：

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        // 保证 nums1 为较短数组：确保 O(log(min(m, n))) 且 j = half - i 永不越界
        if (nums1.length > nums2.length) {
            return findMedianSortedArrays(nums2, nums1);
        }
        int m = nums1.length, n = nums2.length;
        // 左半边元素总数：总长为奇数时左半多 1 个，中位数直接是左半最大值
        int half = (m + n + 1) / 2;

        // 红蓝染色：在 [0, m - 1] 中找首个满足 nums1[i] >= nums2[j - 1] 的划分点 i
        // 当 i ∈ [0, m - 1] 且 m <= n 时，可严格证明 1 <= j <= n，循环内零越界
        int left = 0, right = m - 1;
        while (left <= right) {
            int i = left + ((right - left) >>> 1);
            int j = half - i;
            if (nums1[i] < nums2[j - 1]) {
                left = i + 1;  // 染红：i 太小，需向右移动划分线
            } else {
                right = i - 1; // 染蓝：满足 nums1[i] >= nums2[j - 1]，尝试更小 i
            }
        }

        int i = left;
        int j = half - i;
        // 处理划分线贴着数组首/尾的 4 个边界哨兵
        int aLeft  = (i == 0) ? Integer.MIN_VALUE : nums1[i - 1];
        int aRight = (i == m) ? Integer.MAX_VALUE : nums1[i];
        int bLeft  = (j == 0) ? Integer.MIN_VALUE : nums2[j - 1];
        int bRight = (j == n) ? Integer.MAX_VALUE : nums2[j];

        int maxLeft = Math.max(aLeft, bLeft);
        if (((m + n) & 1) == 1) {
            return maxLeft;
        }
        int minRight = Math.min(aRight, bRight);
        return ((long) maxLeft + minRight) / 2.0;
    }
}
```

- **追问 / 进阶解法（求两个有序数组的第 K 小元素 · $O(\log(m + n))$）**：
  大厂面试极爱把本题变式成「求两个有序数组的第 $K$ 小元素」（无需中位数特化）。核心思路：每次比较 `nums1[i + k/2 - 1]` 与 `nums2[j + k/2 - 1]`，较小那一方的前 `k/2` 个元素**绝不可能是第 `k` 小**，直接一次性排除，将 `k` 折半：

```java
class SolutionKth {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int total = nums1.length + nums2.length;
        if ((total & 1) == 1) {
            return getKth(nums1, nums2, total / 2 + 1);
        }
        long a = getKth(nums1, nums2, total / 2);
        long b = getKth(nums1, nums2, total / 2 + 1);
        return (a + b) / 2.0;
    }

    // 返回两个有序数组合并后的第 k 小元素（1-indexed）
    private int getKth(int[] nums1, int[] nums2, int k) {
        int i = 0, j = 0;
        int m = nums1.length, n = nums2.length;
        while (true) {
            if (i == m) return nums2[j + k - 1];
            if (j == n) return nums1[i + k - 1];
            if (k == 1) return Math.min(nums1[i], nums2[j]);

            int step = k / 2;
            int ni = Math.min(i + step, m) - 1;
            int nj = Math.min(j + step, n) - 1;
            if (nums1[ni] <= nums2[nj]) {
                k -= (ni - i + 1); // 实际排除个数（不能直接减 k / 2，防止触发数组末尾截断）
                i = ni + 1;
            } else {
                k -= (nj - j + 1);
                j = nj + 1;
            }
        }
    }
}
```

- **复杂度分析**：划分线法时间复杂度 $O(\log(\min(m, n)))$，仅在较短数组的长度上做一次二分；空间复杂度 $O(1)$，尾递归交换最多执行一次。

- **易错点与边界条件**：
  1. **忘记先保证 `nums1.length <= nums2.length`**：若在长数组上二分，当 `i > half` 时 `j = half - i < 0` 直接负数越界，当 `i` 过小时 `j > n` 也会越界。
  2. **空数组输入（如 `nums1 = [], nums2 = [1, 2]`）**：`m = 0` 时 `left = 0, right = -1` 跳过循环直接用 `i = 0, j = half` 走哨兵计算，必须正确设置 `Integer.MIN_VALUE / MAX_VALUE` 避免访问 `nums1[-1]` 或 `nums1[0]`。
  3. **偶数均值写 `/ 2` 丢小数，或 `maxLeft + minRight` 潜在溢出**：必须用 `/ 2.0` 返回 `double`；转 `long` 相加可防御极端大整数输入。

- **同类题与大厂变式**：
  - **大厂高频真题 · 两个有序数组的第 K 小元素**：直接套用上面进阶解法的 `getKth`，时间 $O(\log k)$，注意每次减去的是实际排除数量 `ni - i + 1`。
  - **295. 数据流的中位数**：输入是动态不断到达的乱序数据流，不能二分；用**大顶堆存左半、小顶堆存右半**维持数量差 $\le 1$，插数 $O(\log n)$、查中位数 $O(1)$。
  - **410. 分割数组的最大值（答案二分典范）**：把数组分成 `k` 个连续子数组使最大子数组和最小；在 `[max(nums), sum(nums)]` 上用红蓝染色二分答案，内层贪心验证。

- **30 秒面试口述模板**：
  > 要求 `O(log(min(m, n)))` 就不能归并，我的核心思路是**在较短的数组上二分划分线**。中位数等价于把两个数组切成左右两半，左半总数固定为 `half = (m + n + 1) / 2`，且左半最大值小于等于右半最小值。先保证 `nums1` 更短，这样只要选定 `nums1` 左边取 `i` 个，`nums2` 左边就固定取 `j = half - i` 个，而且 `j` 永不越界。接下来用红蓝染色在 `[0, m - 1]` 中找第一个满足 `nums1[i] >= nums2[j - 1]` 的位置，找到后对四个边界补上正负无穷哨兵，总长为奇数返回左半最大值，偶数返回左半最大与右半最小的均值。时间 `O(log(min(m, n)))`，空间 `O(1)`。

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :---: | :--- | :--- | :--- | :---: |
| 35 | 搜索插入位置 | 红蓝染色 `lower_bound` | 首个 `>= target` 的下标，`left` 自然兼容 `0` 与 `n` | ★★ |
| 74 | 搜索二维矩阵 | 虚拟一维二分 / 两次二分 | 映射 `matrix[mid / n][mid % n]`，切记除以**列数 `n`** | ★★ |
| 34 | 在排序数组中查找元素的第一个和最后一个位置 | 复用 `lower_bound` 查双边界 | 左 `lb(t)` 判存在，右 `lb((long)t + 1) - 1` 防溢出 | ★★★ |
| 33 | 搜索旋转排序数组 | 有序半边判别 / 红蓝一次二分 | `nums[left] <= nums[mid]` 带等号判左有序，再判值域 | ★★★ |
| 153 | 寻找旋转排序数组中的最小值 | 锚点 `nums[n - 1]` 红蓝染色 | 与末尾比 `> last` 染红，在 `[0, n - 2]` 找首个蓝点 | ★★★ |
| 4 | 寻找两个正序数组的中位数 | 短数组划分线红蓝二分 / 第 K 小排除 | 保证 `m <= n`，搜首个 `nums1[i] >= nums2[j - 1]`，四哨兵收尾 | ★★★ |
