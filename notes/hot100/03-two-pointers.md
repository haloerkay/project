# 专题三：双指针（Two Pointers）

> 适用目标：2027-01-23 字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试
> 覆盖 Hot100 题单：**283. 移动零**、**11. 盛最多水的容器**、**15. 三数之和**、**42. 接雨水**（共 4 题）

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

双指针的核心价值在于：**利用有序性、区段不变量或木桶短板单调性，每移动一次指针就成批排除掉一整类不可能更优的状态**，从而把 $O(n^2)$ 降到 $O(n)$、把 $O(n^3)$ 降到 $O(n^2)$，或把 $O(n)$ 辅助空间压缩到 $O(1)$ 原地空间。

双指针主要分为三大流派：**同向快慢指针**（原地分区/去重）、**相向对撞指针**（有序夹逼/短板淘汰）、**固定基准 + 对撞双指针**（多元组求和）。

| 题目特征（读题关键词） | 指针流派 | 核心解题套路 | 代表题 |
| :--- | :--- | :--- | :--- |
| 原地修改数组、移除/移动特定元素、保持相对顺序 | **同向快慢指针** | 维护循环不变量：`[0, slow)` 已归位合法区，`[slow, fast)` 废弃/零区 | 283. 移动零 |
| 两端向中间收缩、面积/乘积由短板决定、每次可淘汰一侧 | **对撞双指针 + 贪心** | 哪边是短板就移动哪边，利用单调性剪枝整行/整列 | 11. 盛最多水的容器 |
| 无序数组求不重复三元组/四元组之和 | **排序 + 固定基准 + 对撞** | 先排序，固定外层下标并去重，内层对撞找两数和并在命中后去重 | 15. 三数之和 |
| 按列累计左右最大值中的较小值（前后缀空间优化到 $O(1)$） | **对撞双指针 + 双端最值** | 维护 `leftMax / rightMax`，哪边最大值更小就能确定哪边列的最终蓄水量 | 42. 接雨水 |

### 1.2 通用 Java 17 代码模板

#### 模板 A：同向快慢指针（原地分区，保序）

```java
int slow = 0; // [0, slow) 满足合法条件，[slow, fast) 为待覆盖/已跳过区间
for (int fast = 0; fast < nums.length; fast++) {
    if (isValid(nums[fast])) {
        if (slow != fast) {
            int tmp = nums[slow];
            nums[slow] = nums[fast];
            nums[fast] = tmp;
        }
        slow++;
    }
}
```

#### 模板 B：排序 + 对撞双指针 + 双重去重（K 数之和核心层）

```java
Arrays.sort(nums);
int left = start, right = nums.length - 1;
while (left < right) {
    int sum = nums[left] + nums[right];
    if (sum == target) {
        // 1. 记录答案
        ans.add(List.of(fixed, nums[left], nums[right]));
        // 2. 跳过左侧和右侧的所有重复值
        while (left < right && nums[left] == nums[left + 1]) left++;
        while (left < right && nums[right] == nums[right - 1]) right--;
        // 3. 同步向内收缩，寻找下一组解
        left++;
        right--;
    } else if (sum < target) {
        left++;
    } else {
        right--;
    }
}
```

#### 模板 C：对撞双指针维护双端最值（空间 $O(n) \to O(1)$ 模板）

```java
int left = 0, right = height.length - 1;
int leftMax = 0, rightMax = 0;
while (left < right) {
    leftMax = Math.max(leftMax, height[left]);
    rightMax = Math.max(rightMax, height[right]);
    if (leftMax < rightMax) {
        // 左侧短板确定，结算 left
        ans += leftMax - height[left];
        left++;
    } else {
        // 右侧短板确定，结算 right
        ans += rightMax - height[right];
        right--;
    }
}
```

### 1.3 本专题高频踩坑清单

1. **三数之和外层去重错写成 `nums[i] == nums[i + 1]`**：这会提前跳过所有包含相同元素的合法三元组（如 `[-1, -1, 2]`）；必须与**已经枚举过的前一个位置**比较：`i > 0 && nums[i] == nums[i - 1]`。
2. **命中目标后忘记继续移动 `left++` 和 `right--`**：内层去重 `while` 循环结束后，`left` 和 `right` 仍停在重复值的最后一个位置，必须再各走一步，否则死循环！
3. **混淆「盛最多水的容器」与「接雨水」的模型**：前者选两根柱子构成**单个矩形**，不考虑中间柱子；后者每根柱子宽度为 1，按列（或按行）**累加全部凹槽水量**。
4. **单调栈实现接雨水时错用 `Stack` 或忘记判空左墙**：Java 应使用 `Deque<Integer> stack = new ArrayDeque<>()`；弹出凹槽底部后，若栈已空说明左侧无墙拦水，必须立即 `break`。
5. **快慢指针原地移动零时破坏相对顺序**：若用头尾对撞指针把零直接换到数组末尾，会打乱非零元素的原有顺序，不符合 283 题“保序”要求。

---

## 二、逐题精讲

### 283. 移动零（简单 · 面试频率 ★★）

- **一句话题意**：给定整数数组 `nums`，将所有 `0` 原地移动到数组末尾，同时**保持所有非零元素的相对顺序不变**，不能复制额外数组。

- **解题思路与洞察**：
  1. **朴素思路**：开一个新数组先把非零元素依次拷进去、再填回原数组并补零，时间 $O(n)$ 但空间 $O(n)$，违反原地要求；或者原地每遇到一个 `0` 就把后面元素整体左移，时间退化为 $O(n^2)$。
  2. **瓶颈定位**：缺少一个指针记录“下一个非零元素应该落位的位置”。
  3. **最优洞察**：使用**同向快慢指针**维护清晰的三段循环不变量：`[0, slow)` 全是已保序归位的非零元素，`[slow, fast)` 全是 `0`，`[fast, n)` 是未处理元素。`fast` 每次扫到非零元素时，由于 `slow != fast` 时 `nums[slow]` 必然为 `0`，只需把它搬到 `nums[slow]` 并把 `nums[fast]` 置 `0`（等价于交换），然后 `slow++`。一趟遍历即可原地完成。

- **最优解法（Java 17 · 快慢指针单趟交换/置零）**：

```java
class Solution {
    public void moveZeroes(int[] nums) {
        // 循环不变量：[0, slow) 全为非零且保序，[slow, fast) 全为 0
        int slow = 0;
        for (int fast = 0; fast < nums.length; fast++) {
            if (nums[fast] != 0) {
                // 当 slow != fast 时，nums[slow] 必然是 0，直接搬移并置零，避免无效自交换
                if (slow != fast) {
                    nums[slow] = nums[fast];
                    nums[fast] = 0;
                }
                slow++;
            }
        }
    }
}
```

- **追问/进阶解法（面试官追问：如何最小化数组写入次数？）**：
  - **覆盖 + 末尾补零法**：第一趟只做 `if (nums[fast] != 0) nums[slow++] = nums[fast];`，第二趟把 `[slow, n)` 全部填 `0`。
  - **写入次数对比**（极佳的工程权衡点）：
    - 当数组**非零元素极多、开头仅少量零**（如 `[0, 1, 2, ..., n]`）时：单趟置零法每次都要写 2 次共 $2(n-1)$ 次写操作；而“覆盖 + 补零法”仅写 $n$ 次，写操作减半！
    - 当数组**零极多、非零极少**（如 `[0, 0, ..., 0, 1]`）时：单趟置零法仅写 2 次；而“覆盖 + 补零法”末尾补零仍需写 $n$ 次。

- **复杂度分析**：
  - **时间复杂度**：$O(n)$，快指针单趟扫描数组，每个元素最多被访问一次。
  - **空间复杂度**：$O(1)$，仅使用常数个指针变量，完全原地修改。

- **易错点与边界条件**：
  1. **误用对撞双指针把 0 换到末尾**：虽然能把 0 都移到右侧，但会破坏非零元素的相对顺序（例如 `[0, 1, 0, 3, 12]` 会变成 `[12, 1, 3, 0, 0]`）。
  2. **忘记 `if (slow != fast)` 导致全非零数组把元素清零**：如果写成无条件 `nums[slow] = nums[fast]; nums[fast] = 0;`，当 `slow == fast` 时会把刚写进去的非零元素覆盖成 `0`！务必保留 `if (slow != fast)` 保护（或用三行 `tmp` 交换）。
  3. **极端输入**：全为 `0`（`slow` 始终为 0，零次写入）、全非零（`slow == fast` 全程同步，零次写入）、单元素 `[0]` 或 `[5]` 均自然兼容。

- **同类题与大厂变式**：
  - **27. 移除元素**：原地移除所有等于 `val` 的元素且不要求保序 → 可用对撞双指针把末尾元素直接换到被删位置，进一步减少搬移次数。
  - **26. 删除有序数组中的重复项**：快慢指针原地去重 → 当 `nums[fast] != nums[slow - 1]` 时写入 `nums[slow++] = nums[fast]`。
  - **80. 删除有序数组中的重复项 II**：允许每个元素最多保留 $k=2$ 次 → 同理只需比较 `nums[fast] != nums[slow - 2]`。
  - **75. 颜色分类（荷兰国旗问题）**：原地将 `0, 1, 2` 分成三段 → 三指针分区维护 `[0, p0)`、`[p0, i)`、`(p2, n-1]` 三段不变量。

- **30 秒面试口述模板**：
  > “这题要求原地操作且保持非零元素的相对顺序，非常适合同向快慢双指针。我维护一个循环不变量：`[0, slow)` 都是已保序放好的非零元素，`[slow, fast)` 全是 0。`fast` 向右遍历，只要遇到非零元素，就把它放到 `slow` 位置、把 `fast` 位置置 0（前提是 `slow != fast`），然后 `slow++`。一趟遍历结束，时间 $O(n)$、空间 $O(1)$。如果业务场景中零很少，还可以改成先覆盖非零、最后统一补零来减少写操作次数。”

---

### 11. 盛最多水的容器（中等 · 面试频率 ★★★）

- **一句话题意**：给定非负整数数组 `height`（长度 $n \ge 2$），第 `i` 条垂线端点为 `(i, 0)` 和 `(i, height[i])`，选两条垂线与 x 轴构成容器，求最大蓄水面积 $\max_{i < j} (j - i) \times \min(height[i], height[j])$。

- **解题思路与洞察**：
  1. **朴素暴力**：两层循环枚举所有组合 `(i, j)` 计算面积，时间 $O(n^2)$，面对 $n = 10^5$ 必然超时。
  2. **瓶颈定位**：大量明显不如当前解的状态被重复枚举。
  3. **最优洞察（对撞双指针 + 短板剪枝证明）**：初始取最宽的左右边界 `left = 0, right = n - 1`。假设此时 `height[left] <= height[right]`，当前面积为 $W \times height[left]$。如果**固定 `left` 不动而向左收缩 `right`**，无论 `right` 移到任何 `k`（`left < k < right`），新宽度一定严格变小，且新高度 $\min(height[left], height[k]) \le height[left]$ 不可能变大，因此所有 `(left, k)` 的面积**严格小于当前面积**！
  4. **结论**：可以一次性安全淘汰较短的那一侧指针（向内移动一格），每次至少排除一整行/一整列的搜索空间，最终 $O(n)$ 必然覆盖全局最优解。

- **最优解法（Java 17 · 对撞双指针）**：

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0, right = height.length - 1;
        int maxWater = 0;
        while (left < right) {
            int width = right - left;
            if (height[left] < height[right]) {
                // 左侧是短板：固定 left 移动 right 面积只会更小，安全淘汰 left
                maxWater = Math.max(maxWater, width * height[left]);
                left++;
            } else {
                // 右侧是短板（或两侧等高）：安全淘汰 right
                maxWater = Math.max(maxWater, width * height[right]);
                right--;
            }
        }
        return maxWater;
    }
}
```

- **追问/进阶优化（常数剪枝与正确性证明）**：
  - **为什么左右相等时移动任意一边（甚至同时移动两边）都不会漏掉最优解？**
    当 `height[left] == height[right] = h` 时，任何以 `left` 为左端点的更窄容器面积都 $< W \cdot h$，任何以 `right` 为右端点的更窄容器面积也都 $< W \cdot h$，因此最优解绝不可能再包含当前的 `left` 或 `right`，移动任一边或同时内缩均完全正确。
  - **工程常数加速**：移动短板时，记录当前短板高度 `h = Math.min(height[left], height[right])`，只要新柱子高度 `<= h`，宽度变小且高度未增，可直接用 `while (left < right && height[left] <= h) left++;` 快速跳过。

- **复杂度分析**：
  - **时间复杂度**：$O(n)$，左右指针合计向中间移动 $n - 1$ 步，每步 $O(1)$。
  - **空间复杂度**：$O(1)$，仅使用常数个整型变量。

- **易错点与边界条件**：
  1. **面积计算是否会 `int` 溢出？**：本题 $n \le 10^5$、$height[i] \le 10^4$，最大面积 $10^9 \le 2^{31}-1$，不溢出；若面试放宽高度到 $10^6$ 以上，面积乘法需转 `long`。
  2. **先移动指针再算面积导致宽度错 1**：必须先用当前的 `right - left` 和当前 `height[left]/height[right]` 计算面积，再执行 `left++` 或 `right--`。
  3. **高度为 0 与仅两根柱子**：如 `[0, 0]` 返回 `0`，`[1, 1]` 返回 `1`；`while (left < right)` 恰好能正确处理 $n = 2$。

- **同类题与大厂变式**：
  - **42. 接雨水**：每根柱子占宽 1、需累加所有位置的水量 → 双指针维护双端 `leftMax/rightMax`（或单调栈）。
  - **84. 柱状图中最大的矩形**：同样算“宽度 × 最小高度”，但区间内**每一根柱子**都不能低于高度 → 无法仅靠两端剪枝，需用单调递增栈找左右第一个更矮柱子。
  - **167. 两数之和 II**：同属对撞双指针，每一步通过大小比较在二维搜索矩阵中排除一整行或一整列。

- **30 秒面试口述模板**：
  > “这题暴力枚举所有柱子对是 $O(n^2)$。我用对撞双指针从最宽的两端 `left = 0, right = n - 1` 开始向中间收缩，每次计算当前面积并**移动较短的那一侧指针**。之所以这样不会漏掉最优解，是因为如果固定短板去移动长板，宽度一定严格变小，而高度受限于短板不可能超过当前短板，面积必定变小，所以短板对应的所有其余组合都可以直接剪枝排除。这样双指针走完只需 $O(n)$ 时间、$O(1)$ 空间。”

---

### 15. 三数之和（中等 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `nums`，找出所有满足 `i != j != k` 且 `nums[i] + nums[j] + nums[k] == 0` 的三元组；答案中**不能包含重复的三元组**（顺序不限）。

- **解题思路与洞察**：
  1. **朴素思路**：三重循环 $O(n^3)$ 枚举并靠 `Set<List<Integer>>` 去重，超时且去重开销大；即使像“两数之和”那样用哈希表把内层降到 $O(n^2)$，去重逻辑也极其繁琐易错。
  2. **瓶颈定位**：无序数组既无法利用单调性收缩范围，也难以 $O(1)$ 跳过重复解。
  3. **最优洞察（排序 + 固定基准 + 对撞双指针 + 两处去重）**：
     - 先将数组升序排序（$O(n \log n)$），相同元素立刻相邻，天然支持 $O(1)$ 去重。
     - 外层固定第一个数 `nums[i]`（$0 \le i \le n - 3$），问题瞬间降维为在 `[i + 1, n - 1]` 有序区间内找两数和等于 `-nums[i]`，用对撞双指针 $O(n)$ 解决。
     - **两处去重**：① 外层 `i > 0 && nums[i] == nums[i - 1]` 时 `continue`（保证第一个数不重）；② 内层每命中一组 `sum == 0` 后，用 `while` 分别跳过 `left` 和 `right` 的重复值再同时内缩（保证第二、三个数不重）。
     - **剪枝提速**：若 `nums[i] > 0`（或当前最小三数和 > 0）直接 `break`；若当前最大三数和 < 0 直接 `continue`。

- **最优解法（Java 17 · 排序 + 双指针 + 两处去重与剪枝）**：

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        if (nums == null || nums.length < 3) {
            return ans;
        }
        Arrays.sort(nums);
        int n = nums.length;

        for (int i = 0; i < n - 2; i++) {
            // 剪枝 1：最小元素已大于 0，后面不可能凑出 0
            if (nums[i] > 0) {
                break;
            }
            // 去重 1：跳过与前一个基准相同的数（绝不能写 nums[i] == nums[i + 1]）
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }
            // 剪枝 2：当前 i 对应的最小三数和都 > 0，后续 i 只会更大，直接结束
            if (nums[i] + nums[i + 1] + nums[i + 2] > 0) {
                break;
            }
            // 剪枝 3：当前 i 对应的最大三数和都 < 0，直接尝试下一个更大的 i
            if (nums[i] + nums[n - 2] + nums[n - 1] < 0) {
                continue;
            }

            int left = i + 1, right = n - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum == 0) {
                    ans.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    // 去重 2：跳过左右指针相邻的重复值
                    while (left < right && nums[left] == nums[left + 1]) {
                        left++;
                    }
                    while (left < right && nums[right] == nums[right - 1]) {
                        right--;
                    }
                    // 必须再各自前进一步，否则死循环
                    left++;
                    right--;
                } else if (sum < 0) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        return ans;
    }
}
```

- **复杂度分析**：
  - **时间复杂度**：$O(n^2)$，排序耗费 $O(n \log n)$，外层循环 $n$ 次内嵌对撞双指针 $O(n)$，整体主导项为 $O(n^2)$。
  - **空间复杂度**：$O(\log n)$（不计返回值空间），为 `Arrays.sort(int[])` 双轴快速排序所需的递归栈空间。

- **易错点与边界条件**：
  1. **外层去重方向写反**：如果写成 `nums[i] == nums[i + 1]`，对于 `[-1, -1, 2]` 会直接跳过第一个 `-1`，导致漏解；正确逻辑是“用过第一个 `-1` 后，后面再遇到 `-1` 才跳过”，即 `i > 0 && nums[i] == nums[i - 1]`。
  2. **内层去重放在 `sum == 0` 之外或忘记 `left < right` 越界保护**：若在 `while` 中漏写 `left < right`，全零数组 `[0, 0, 0, 0]` 会导致 `nums[left + 1]` 或 `nums[right - 1]` 数组越界；且内层去重完毕必须执行 `left++; right--;`。
  3. **数组长度不足 3 或全为 0**：`[0, 0, 0, 0]` 必须只返回一个 `[[0, 0, 0]]`，上述代码在 `i = 0` 记录一次后 `left` 跳过全部 `0`，随后 `i = 1` 被去重 1 跳过，精准输出唯一解。

- **同类题与大厂变式**：
  - **16. 最接近的三数之和**：找和最接近 `target` 的三元组总和 → 同样排序 + 双指针，维护最小 `Math.abs(sum - target)`，遇到 `sum == target` 直接早停返回。
  - **18. 四数之和**：多嵌套一层枚举 `j` → **核心坑点：① 四数相加可能溢出 `int`，必须转 `long`；② `target` 可为负数，不能用 `nums[i] > target` 剪枝，必须用最小四数和 `> target` 剪枝！**
  - **259. 较小的三数之和**：统计 `nums[i] + nums[left] + nums[right] < target` 的下标三元组个数 → 命中时 `[left + 1, right]` 全部满足，直接 `count += right - left; left++;`。
  - **611. 有效三角形的个数**：排序后枚举最大边 `k`（从 `n - 1` 倒序），对撞双指针在 `[0, k - 1]` 统计 `nums[l] + nums[r] > nums[k]`，满足时 `count += r - l; r--;`。

- **30 秒面试口述模板**：
  > “这题如果硬套哈希表，去重会很麻烦。我先将数组升序排序，然后外层枚举第一个数 `nums[i]`，内层用对撞双指针在 `[i + 1, n - 1]` 中找和为 `-nums[i]` 的两数对。关键是做好**两处去重**：外层用 `i > 0 && nums[i] == nums[i - 1]` 跳过重复基准，保证不漏像 `[-1, -1, 2]` 这种合法解；内层每找到一组解后，用 `while` 跳过左右指针的重复值并同步向内收缩。再配合最值上下界剪枝，时间 $O(n^2)$，额外空间 $O(\log n)$。”

---

### 42. 接雨水（困难 · 面试频率 ★★★）

- **一句话题意**：给定 $n$ 个非负整数 `height` 表示宽度为 `1` 的柱子高度，计算下雨后所有柱子之间总共能接住多少单位雨水。

- **解题思路与洞察**：
  1. **木桶本质（按列视角）**：任意一列 `i` 上方能接的水量，完全取决于它左侧最高柱子 `leftMax[i]` 和右侧最高柱子 `rightMax[i]` 中**较矮的那根**，即：
     $$\text{water}[i] = \min(\text{leftMax}[i], \text{rightMax}[i]) - \text{height}[i]$$
  2. **解法演化路径（面试官最爱听的渐进推导）**：
     - **暴力 $O(n^2)$**：对每列分别向左、向右扫描找最高柱子。
     - **前后缀预处理 $O(n)$ 时间 / $O(n)$ 空间**：预先从左到右算 `leftMax[]`，从右到左算 `rightMax[]`，再遍历累加。
     - **对撞双指针 $O(n)$ 时间 / $O(1)$ 空间（最优）**：观察到我们根本不需要知道每列两侧的**精确**最大值，只要知道**较短的那一侧是谁**！维护 `left, right` 及已扫描区间的 `leftMax, rightMax`：若 `leftMax < rightMax`，由于 `left` 右侧真实的最高柱子一定 $\ge rightMax > leftMax$，因此 `left` 列的短板**已经 100% 确定就是 `leftMax`**，可以直接结算 `leftMax - height[left]` 并 `left++`；反之结算 `right` 并 `right--`。
     - **单调递减栈 $O(n)$ 时间 / $O(n)$ 空间（按行/分层视角）**：把柱子依次压入单调递减栈，一旦遇到更高的柱子 `height[i]`，说明和栈顶前面的柱子形成了“V 形凹槽”，不断弹出槽底、按层结算 `宽度 × 高度差`。

```mermaid
flowchart LR
    A["暴力按列扫描 O(n^2) / O(1)"] --> B["前后缀数组按列预处理 O(n) / O(n)"]
    B --> C["对撞双指针短板结算 O(n) / O(1) 最优"]
    A --> D["单调递减栈按层结算 O(n) / O(n)"]
```

- **最优解法（Java 17 · 解法一：对撞双指针，$O(1)$ 空间，面试首选）**：

```java
class Solution {
    public int trap(int[] height) {
        if (height == null || height.length < 3) {
            return 0;
        }
        int left = 0, right = height.length - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;

        while (left < right) {
            leftMax = Math.max(leftMax, height[left]);
            rightMax = Math.max(rightMax, height[right]);
            if (leftMax < rightMax) {
                // left 左侧精确最大值为 leftMax，右侧真实最大值 >= rightMax > leftMax
                // 因此 left 列的短板已唯一确定为 leftMax
                water += leftMax - height[left];
                left++;
            } else {
                // 同理，right 列的短板已唯一确定为 rightMax
                water += rightMax - height[right];
                right--;
            }
        }
        return water;
    }
}
```

- **追问/进阶解法二（单调递减栈，按行结算，扩展性强）**：

```java
class Solution {
    public int trap(int[] height) {
        if (height == null || height.length < 3) {
            return 0;
        }
        // 存柱子下标，保证栈底到栈顶对应高度单调非递增
        Deque<Integer> stack = new ArrayDeque<>();
        int water = 0;

        for (int i = 0; i < height.length; i++) {
            // 当前柱子高于栈顶，说明右侧挡板出现，逐层结算凹槽水量
            while (!stack.isEmpty() && height[i] > height[stack.peek()]) {
                int bottomIdx = stack.pop();
                if (stack.isEmpty()) {
                    // 弹出底部后没有左挡板，无法蓄水
                    break;
                }
                int leftIdx = stack.peek();
                int width = i - leftIdx - 1;
                int boundedHeight = Math.min(height[leftIdx], height[i]) - height[bottomIdx];
                water += width * boundedHeight;
            }
            stack.push(i);
        }
        return water;
    }
}
```

- **追问/进阶解法三（前后缀最大值数组，按列预处理，最直觉）**：

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        if (n < 3) {
            return 0;
        }
        int[] leftMax = new int[n];
        int[] rightMax = new int[n];

        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.max(leftMax[i - 1], height[i]);
        }
        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.max(rightMax[i + 1], height[i]);
        }

        int water = 0;
        for (int i = 0; i < n; i++) {
            water += Math.min(leftMax[i], rightMax[i]) - height[i];
        }
        return water;
    }
}
```

- **复杂度分析**：
  - **解法一（双指针）**：时间 $O(n)$，空间 **$O(1)$**（最优）。
  - **解法二（单调栈）**：时间 $O(n)$（每个下标最多入栈、出栈各一次），空间 $O(n)$（最坏递减序列全入栈）。
  - **解法三（前后缀）**：时间 $O(n)$，空间 $O(n)$（两个长度为 $n$ 的辅助数组）。

- **易错点与边界条件**：
  1. **数组长度 $< 3$**：至少需要 3 根柱子才能构成凹槽，`n < 3` 直接返回 `0`，避免前后缀数组下标越界。
  2. **双指针终止点 `left == right` 为什么不用再算？**：移动策略始终保留较大 `max` 的一侧不动，最终两指针必然相遇在全局最高柱子（或并列最高柱子）处，该列蓄水量恒为 `0`。
  3. **单调栈中宽度的计算与相同高度柱子**：凹槽宽度是两墙**之间**的距离 `i - leftIdx - 1`（极易少减 1）；遇到平底凹槽（如 `[3, 1, 1, 3]`）时，第一次弹出右边 `1` 算出高度差 `1 - 1 = 0`，第二次弹出左边 `1` 以完整宽度 `2` 乘高度差 `3 - 1 = 2`，逻辑天然正确无需特判。

- **同类题与大厂变式**：
  - **11. 盛最多水的容器**：选两根柱子构成单个最大矩形，不累加中间列 → 对撞双指针短板贪心。
  - **84. 柱状图中最大的矩形**：单调栈姐妹题 → 改用**单调递增栈**，弹出柱子时左右栈顶与当前位置即为第一个更矮的边界。
  - **407. 接雨水 II（二维接雨水）**：柱子变成二维矩阵 → 无法用一维双指针，改为将四周边界放入**最小堆（优先队列）**，每次弹出最矮边界向内四方向 BFS 灌水更新水位（Dijkstra 思想）。

- **30 秒面试口述模板**：
  > “接雨水主要有按列算和按行算两种思路。按列算的话，每列能接的水等于它左右最高柱子的较小值减去自身高度；先预处理 `leftMax` 和 `rightMax` 数组能做到时间 $O(n)$、空间 $O(n)$。进一步可以用对撞双指针把空间压到 $O(1)$：动态维护已扫描过的 `leftMax` 和 `rightMax`，只要 `leftMax < rightMax`，说明 `left` 右侧真实最高柱子一定不低于 `rightMax`、更高于 `leftMax`，所以 `left` 列的短板已经确定，直接累加 `leftMax - height[left]` 并右移 `left`；反之结算 `right`。此外如果面试需要横向按层拓展，也可以用单调递减栈在遇到更高柱子时逐层计算凹槽水量。”

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 283 | 移动零 | 同向快慢指针 | `[0, slow)` 保序非零，`[slow, fast)` 全 0，遇非零且 `slow != fast` 搬移置零 | P1（热身必稳） |
| 11 | 盛最多水的容器 | 对撞双指针 + 贪心 | 面积由短板决定，**谁矮移谁**直接剪枝掉短板的全部组合 | P0（高频） |
| 15 | 三数之和 | 排序 + 双指针 + 去重 | 先排序固定 `i`，**外层判 `i-1` 去重，内层命中后跳过重复再双双内缩** | P0（必背必考） |
| 42 | 接雨水 | 双指针 / 单调栈 / 前后缀 | **哪边 `max` 小就确定哪边短板**（$O(1)$ 空间）；单调递减栈按层算 `w × h` | P0（大厂压轴） |
