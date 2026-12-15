# 专题二：哈希（Hash）

> 适用目标：2027-01-23 字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试
> 覆盖 Hot100 题单：**1. 两数之和**、**49. 字母异位词分组**、**128. 最长连续序列**（共 3 题）

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

哈希表的本质是用 **$O(n)$ 额外空间换取均摊 $O(1)$ 的查找、插入与去重能力**，把原本需要嵌套循环 $O(n^2)$ 或排序 $O(n \log n)$ 的“历史状态检索 / 特征归类 / 存在性判断”降到线性时间 $O(n)$。

在 Java 后端面试中，哈希题往往是“热身第一题”或“高频秒杀题”，面试官看重两点：**一是 5 分钟内 bug-free 写出最优解，二是能否自然延伸到哈希冲突、初始容量、`equals/hashCode` 契约与流式/海量数据变式**。

| 题目特征（读题关键词） | 首选数据结构 | 核心解题套路 | 代表题 |
| :--- | :--- | :--- | :--- |
| 在无序数组中找满足 `a + b == target` 或配对关系的元素/下标 | `HashMap<值, 下标/次数>` | **边遍历边查“补数”**：先查 `target - x` 是否在历史记录中，再写入当前 `x` | 1. 两数之和 |
| 按某种“等价特征”将对象/字符串分组（异位词、移位串等） | `HashMap<规范化Key, List<原元素>>` | **特征归一化（Canonical Key）**：排序字符串或频次编码作 Key，用 `computeIfAbsent` 聚合 | 49. 字母异位词分组 |
| 要求 $O(n)$ 查询无序数组中的存在性、去重、找连续段 | `HashSet<Integer>` | **只从起点触发扩展**：全部入 `Set` 去重，遍历 `Set` 仅当 `x - 1` 不存在时向右数 | 128. 最长连续序列 |
| 仅含小写字母 / ASCII 字符的频次统计与比对 | `int[26]` / `int[128]` | **定长数组替代 HashMap**：无自动装箱开销、无哈希冲突、常数极小 | 49（进阶）、242 |

### 1.2 通用 Java 17 代码模板

#### 模板 A：单趟查补数（配对 / 计数型）

```java
Map<Integer, Integer> seen = new HashMap<>();
for (int i = 0; i < nums.length; i++) {
    int need = target - nums[i];
    if (seen.containsKey(need)) {
        // 找到配对：历史下标 seen.get(need) 与当前下标 i
        return new int[]{seen.get(need), i};
    }
    // 必须“先查后存”，避免当前元素与自身配对
    seen.put(nums[i], i);
}
```

#### 模板 B：特征归类分组（`computeIfAbsent` 标准写法）

```java
Map<String, List<String>> groups = new HashMap<>();
for (String s : strs) {
    String key = buildCanonicalKey(s); // 排序或频次编码
    groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
}
return new ArrayList<>(groups.values());
```

#### 模板 C：去重 + 起点剪枝（$O(n)$ 连续段探测）

```java
Set<Integer> set = new HashSet<>();
for (int x : nums) {
    set.add(x);
}
int best = 0;
// 关键：遍历去重后的 set，而不是原数组 nums
for (int x : set) {
    if (!set.contains(x - 1)) { // 仅从每段连续序列的最小起点出发
        int curr = x;
        while (set.contains(curr + 1)) {
            curr++;
        }
        best = Math.max(best, curr - x + 1);
    }
}
```

### 1.3 本专题高频踩坑清单

1. **数组直接当 `HashMap` 的 Key**：Java 中 `int[]` / `char[]` 没有重写 `equals()` 和 `hashCode()`，默认按对象地址比较，放入 `HashMap` 永远无法按内容命中；必须转成 `String` 或使用 `Arrays.toString(...)` / 自定义不可变 key。
2. **频次拼接编码忘记分隔符导致哈希冲突**：把 `int[26]` 频次直接拼成字符串时，`[1, 10]` 和 `[11, 0]` 都会拼成 `"110"` 造成不同单词误归一组；必须附带字母前缀（如 `a1b10`）或分隔符（如 `1#10#`）。
3. **配对题“先存后查”导致自己配自己**：如 `nums = [3, 2, 4], target = 6`，如果先 `put(3, 0)` 再查 `6 - 3 = 3`，会错误返回 `[0, 0]`。
4. **连续序列题遍历原数组 `nums` 而非 `set` 导致退化 $O(n^2)$**：当数组存在大量重复的序列起点（如 5 万个 `1` 和 `2..50000`）时，遍历 `nums` 会反复从 `1` 往右扫描，直接超时。
5. **忽略 `HashMap` 扩容与整型溢出边界**：工程追问中若已知元素数量 $n$，建议按 `(int) (n / 0.75f) + 1` 指定初始容量减少 rehash；算法题中若元素值域放宽到 `int` 极限，`target - nums[i]` 或 `x - 1` 需防 `int` 溢出（用 `long` 或边界特判）。

---

## 二、逐题精讲

### 1. 两数之和（简单 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `nums` 和目标值 `target`，找出数组中和为 `target` 的**两个不同下标**并返回；题目保证恰好存在唯一有效解，且同一个元素不能使用两次。

- **解题思路与洞察**：
  1. **朴素暴力**：双层循环枚举所有下标对 `(i, j)`（`i < j`），判断是否 `nums[i] + nums[j] == target`，时间复杂度 $O(n^2)$。
  2. **瓶颈定位**：固定当前元素 `nums[i]` 后，内层循环本质上是在已扫描或剩余元素中线性查找 `target - nums[i]`，耗费 $O(n)$。
  3. **最优洞察**：用 `HashMap<值, 下标>` 记录“已经遍历过的元素及其下标”。遍历到 `nums[i]` 时，只需 $O(1)$ 查询 `target - nums[i]` 是否已出现过：若存在则直接返回 `[历史下标, i]`；否则把 `(nums[i], i)` 存入表中。**先查后存**天然避免了“同一元素复用两次”，也能正确处理 `[3, 3], target = 6` 这类同值不同下标的情况。

- **最优解法（Java 17）**：

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        // key: 元素值, value: 该元素首次（或最近）出现的下标
        Map<Integer, Integer> indexMap = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            // 先查后存：保证不会把 nums[i] 自己和自己配对
            if (indexMap.containsKey(complement)) {
                return new int[]{indexMap.get(complement), i};
            }
            indexMap.put(nums[i], i);
        }
        return new int[0];
    }
}
```

- **追问/进阶解法（面试高频延伸）**：
  - **追问 1：如果数组已经有序，能否做到 $O(1)$ 空间？**
    可以，放弃哈希表，改用**对撞双指针**（`left = 0, right = n - 1`），和小于 `target` 则 `left++`，大于则 `right--`（对应 LC 167）。
  - **追问 2：如果存在多组解，要求返回所有不重复的值对（而非下标）？**
    排序后用对撞双指针 + 跳过重复值，时间 $O(n \log n)$、额外空间 $O(\log n)$；或遍历时用 `Set<Integer> seen` 和 `Set<Integer> used` 配合去重，时间 $O(n)$。
  - **追问 3：如果 `nums` 是 10 亿级数据，单机内存放不下 `HashMap`？**
    外部归并排序后双指针扫描；或按 `x` 与 `target - x` 的对称哈希函数（如 `Math.min(x, target - x) % B`）分桶落盘，保证互为补数的元素落在同一分片内，再逐桶读入内存用 `HashMap` 求解。

- **复杂度分析**：
  - **时间复杂度**：$O(n)$，数组仅遍历一次，每次哈希表查询和插入均摊 $O(1)$。
  - **空间复杂度**：$O(n)$，最坏情况下哈希表需要存储 $n - 1$ 个元素。

- **易错点与边界条件**：
  1. **先存后查导致自匹配**：若先执行 `indexMap.put(nums[i], i)` 再查 `complement`，当 `target = 2 * nums[i]` 时会错误返回 `{i, i}`。
  2. **重复元素覆盖问题是否影响结果？**：若数组有两个相同值 `x`，仅当 `2 * x == target` 时它们才是答案——此时遇到第二个 `x` 会先查到第一个 `x` 并立即返回；若 `2 * x != target`，则 `x` 最多在唯一解中用一次，覆盖下标不影响正确性。
  3. **极端值域下的整型溢出**：本题约束 `-10^9 <= nums[i], target <= 10^9`，`target - nums[i]` 最大绝对值 $2 \times 10^9$ 不溢出 `int`；但若面试官将值域放宽到完整 `int` 范围（`[-2^31, 2^31 - 1]`），`target - nums[i]` 会溢出，需改用 `long complement = (long) target - nums[i]` 与 `Map<Long, Integer>`。

- **同类题与大厂变式**：
  - **167. 两数之和 II - 输入有序数组**：输入已升序，要求常量空间 → 对撞双指针，时间 $O(n)$、空间 $O(1)$。
  - **15. 三数之和**：返回所有不重复三元组 → 排序 + 固定首元素 + 对撞双指针 + 两处去重。
  - **454. 四数相加 II**：四个独立数组各选一个数求和为 0 → 分组两两求和，`A + B` 频次存 `HashMap`，再枚举 `-(C + D)` 累加次数，时间 $O(n^2)$。
  - **170. 两数之和 III - 数据结构设计**：流式支持 `add(x)` 与 `find(val)` → 写多读少用 `Map<值, 频次>` 计数（查时特判 `complement == x` 需频次 $\ge 2$），读多写少可预存所有两数和。

- **30 秒面试口述模板**：
  > “这题暴力枚举两层循环是 $O(n^2)$，瓶颈在于重复找配对值 `target - nums[i]`。我可以用一个 `HashMap` 记录已经遍历过的元素值到下标的映射。单趟遍历数组时，先去 Map 里查 `target - nums[i]` 是否存在：存在就直接返回两个下标，不存在再把当前值和下标存进去。这样既保证时间复杂度 $O(n)$、空间 $O(n)$，又因为先查后存，天然避免了同一元素被重复使用的问题。”

---

### 49. 字母异位词分组（中等 · 面试频率 ★★★）

- **一句话题意**：给定字符串数组 `strs`（元素仅含小写字母，可含空串），将所有互为字母异位词（所含字母及各自出现次数完全相同）的字符串分到同一组，返回分组结果列表（组间与组内顺序任意）。

- **解题思路与洞察**：
  1. **朴素暴力**：两两字符串比较是否为异位词并归类，若有 $n$ 个长度最多为 $k$ 的字符串，两两比对最坏 $O(n^2 k)$。
  2. **瓶颈定位**：缺少一个“等价类唯一指纹（Canonical Key）”，导致每个新字符串都要和已有各组的代表逐一比对。
  3. **最优洞察**：互为异位词的字符串具有两个等价不变量——① **按字符排序后的字符串完全相同**；② **26 个字母的出现频次签名完全相同**。因此只需为每个字符串算出该唯一 Key，用 `HashMap<String, List<String>>` 直接归桶即可。
  4. **两种 Key 取舍**：当单串长度 $k$ 较小（本题 $k \le 100$）时，排序作 Key 代码极简且常数极优；当 $k$ 极大（如 $10^5$）时，频次编码作 Key 可以把 $O(k \log k)$ 降到 $O(k + 26)$。

- **最优解法（Java 17 · 排序作 Key，面试首选简洁版）**：

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        for (String s : strs) {
            char[] chars = s.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
        }
        return new ArrayList<>(groups.values());
    }
}
```

- **追问/进阶解法（频次编码作 Key，大字符串场景去排序开销）**：

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        for (String s : strs) {
            int[] count = new int[26];
            for (int i = 0; i < s.length(); i++) {
                count[s.charAt(i) - 'a']++;
            }
            // 仅拼接出现过的字母及其频次，字母本身充当天然分隔符，绝无哈希冲突
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i < 26; i++) {
                if (count[i] > 0) {
                    sb.append((char) ('a' + i)).append(count[i]);
                }
            }
            String key = sb.toString();
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
        }
        return new ArrayList<>(groups.values());
    }
}
```

- **复杂度分析**：
  - 记 $n = \text{strs.length}$，$k$ 为最长字符串长度，$\Sigma = 26$。
  - **排序法**：时间 $O(n \cdot k \log k)$（每个串排序 $O(k \log k)$），空间 $O(n \cdot k)$（哈希表存储全部字符串及其 Key）。
  - **频次编码法**：时间 $O(n \cdot (k + \Sigma))$，空间 $O(n \cdot (k + \Sigma))$；当 $k \gg \Sigma$ 时理论上严格优于排序法。

- **易错点与边界条件**：
  1. **直接用 `int[]` 或 `char[]` 作 Map Key**：数组在 Java 中按引用地址算 `hashCode`/`equals`，即使两个 `int[26]` 内容完全一致也会分到不同桶，**必须转为 `String`**。
  2. **频次拼接缺少分隔符引发碰撞**：如果直接 `for (int c : count) sb.append(c);`，那么 `"bdddddddddd"`（`b:1, d:10`）和 `"bbbbbbbbbbc"`（`b:10, c:1`）会拼出相同前缀 `"01010..."` 产生碰撞；采用 `"a1b10"` 字母+数字编码或 `"1#10#"` 分隔符可彻底避免。
  3. **空字符串与重复字符串边界**：输入如 `["", ""]` 时，两种解法生成的 Key 均为 `""`，会正确归入同一组 `[["", ""]]`，注意不要错误地用 `Set` 去重把重复原串丢掉。

- **同类题与大厂变式**：
  - **242. 有效的字母异位词**：仅判断两个串是否异位词 → 单 `int[26]` 一加一减检查是否全 0，若含 Unicode 则用 `HashMap<Character, Integer>`。
  - **438. 找到字符串中所有字母异位词**：在长串 `s` 中找出所有与 `p` 互为异位词的子串起点 → 定长滑动窗口 + `int[26]` / `diff` 差值计数。
  - **249. 移位字符串分组**：按凯撒循环移位等价关系分组（如 `"abc"` 和 `"bcd"` 一组） → 将每个字符相对首字符的偏移量 `(c - s.charAt(0) + 26) % 26` 拼成带分隔符的 Key 归桶。

- **30 秒面试口述模板**：
  > “互为字母异位词的字符串，排序后的结果一定完全相同，且 26 个字母的频次分布也完全一致。最简洁的做法是把每个字符串转成字符数组排序，用排序后的新字符串作为 `HashMap` 的 Key，通过 `computeIfAbsent` 把原串追加到对应的分组列表中，时间复杂度 $O(nk \log k)$。如果单个字符串长度 $k$ 非常大，还可以优化成统计 `int[26]` 频次并拼成带字母前缀的唯一编码作 Key，把复杂度降到 $O(n(k + 26))$。”

---

### 128. 最长连续序列（中等 · 面试频率 ★★★）

- **一句话题意**：给定一个**未排序**的整数数组 `nums`（可能为空、含负数与重复元素），找出数字值连续（公差为 1，不要求在原数组中相邻）的最长序列长度，要求时间复杂度 **$O(n)$**。

- **解题思路与洞察**：
  1. **朴素思路**：先排序再去重扫描统计最长连续段，时间 $O(n \log n)$，不满足题目 $O(n)$ 要求；如果暴力对每个数 `x` 不断查找 `x + 1, x + 2, ...`，即使放进 `HashSet`，最坏情况（如 `[1, 2, 3, ..., n]`）也会分别从 `1, 2, 3, ...` 重复向右数，退化成 $O(n^2)$。
  2. **瓶颈定位**：一段长度为 $L$ 的连续序列 `[a, a+1, ..., a+L-1]`，如果从中间元素 `a+1, a+2` 也启动向右枚举，会造成大量重复计算。
  3. **最优洞察**：**只从连续序列的“真正起点”出发向右计数！** 如何 $O(1)$ 判断 `x` 是不是起点？把所有数存入 `HashSet` 去重后，检查 `x - 1` 是否在集合中：如果 `x - 1` 存在，说明 `x` 一定属于某段更早开始的序列，直接跳过；**只有当 `!numSet.contains(x - 1)` 时**，才从 `x` 开始 `while (numSet.contains(curr + 1))` 向右数。
  4. **均摊 $O(n)$ 证明**：因为外层遍历去重后的 `numSet`，每个不同数字在外层被检查 1 次，且只可能被它所属那一段唯一的起点在内层 `while` 访问 1 次，总访问次数严格不超过 $2n$，因此时间复杂度为 $O(n)$。

- **最优解法（Java 17 · HashSet + 起点剪枝）**：

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        Set<Integer> numSet = new HashSet<>();
        for (int num : nums) {
            numSet.add(num);
        }

        int longest = 0;
        // 关键：遍历去重后的 numSet，绝不遍历原数组 nums（防重复起点退化为 O(n^2)）
        for (int num : numSet) {
            // 仅当 num - 1 不存在时，num 才是某段连续序列的最小起点
            if (!numSet.contains(num - 1)) {
                int curr = num;
                int streak = 1;
                while (numSet.contains(curr + 1)) {
                    curr++;
                    streak++;
                }
                longest = Math.max(longest, streak);
            }
        }
        return longest;
    }
}
```

- **追问/进阶解法（流式数据场景：哈希表端点区间合并法）**：
  - **面试官追问**：“如果数字不是一次性给齐，而是作为一个实时数据流不断到达，要求每来一个数就动态更新当前最长连续序列长度，怎么写？”
  - **核心思路**：维护 `Map<Integer, Integer> lenMap`，只需保证每段连续区间的**左右两个端点**保存该区间的总长度（区间内部元素仅保留任意占位值用于去重）。新来未出现过的数 `x` 时，查左邻 `left = lenMap.getOrDefault(x - 1, 0)` 和右邻 `right = lenMap.getOrDefault(x + 1, 0)`，合并后的新长度为 `curLen = left + right + 1`，只更新 `x`、左端点 `x - left`、右端点 `x + right` 三个位置即可，单次插入均摊 $O(1)$！

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        Map<Integer, Integer> lenMap = new HashMap<>();
        int longest = 0;
        for (int x : nums) {
            if (lenMap.containsKey(x)) {
                continue; // 重复元素直接跳过，避免重复累加长度
            }
            int left = lenMap.getOrDefault(x - 1, 0);
            int right = lenMap.getOrDefault(x + 1, 0);
            int curLen = left + right + 1;
            longest = Math.max(longest, curLen);

            lenMap.put(x, curLen);          // 写入当前值（同时作去重标记）
            lenMap.put(x - left, curLen);   // 更新合并后区间的最左端点
            lenMap.put(x + right, curLen);  // 更新合并后区间的最右端点
        }
        return longest;
    }
}
```

- **复杂度分析**：
  - **时间复杂度**：$O(n)$，建集合 $O(n)$，外层遍历集合与内层 `while` 扩展合计对每个唯一元素访问至多 2 次。
  - **空间复杂度**：$O(n)$，`HashSet`（或端点 `HashMap`）最多存储 $n$ 个不同元素。

- **易错点与边界条件**：
  1. **外层误遍历 `nums` 而非 `numSet`**：若输入包含 5 万个 `1` 加上 `2..50000`，每次遇到 `1` 都会触发完整的 `while` 扫描，时间直接退化为 $O(n^2)$ 超时（力扣已有专门卡该写法的用例）。
  2. **空数组与单元素数组**：`nums.length == 0` 必须返回 `0`，不要把 `longest` 错初始化为 `1`。
  3. **极端整型溢出边界**：本题值域 `[-10^9, 10^9]` 下 `num - 1` 与 `curr + 1` 安全；若面试放宽到 `Integer.MIN_VALUE` / `Integer.MAX_VALUE`，`Integer.MIN_VALUE - 1` 会回绕成 `Integer.MAX_VALUE`，此时需加保护 `num == Integer.MIN_VALUE || !numSet.contains(num - 1)` 并在 `while` 中限制 `curr < Integer.MAX_VALUE`。

- **同类题与大厂变式**：
  - **674. 最长连续递增序列**：要求原数组**连续子数组**且严格递增（不要求公差为 1）→ 一次遍历贪心计数，空间 $O(1)$，注意区分题意。
  - **300. 最长递增子序列**：保持原相对顺序但不必连续、不必公差为 1 → 动态规划 $O(n^2)$ 或耐心排序（贪心 + 二分）$O(n \log n)$。
  - **298. 二叉树最长连续序列**：在二叉树自顶向下路径中找公差为 1 的最长连续序列 → 前序 DFS 传递父节点值与当前连续长度。
  - **352. 将数据流变为多个不相交区间**：流式插入数字并实时输出所有连续区间 → `TreeMap<start, end>` 合并相邻区间，与本题进阶端点合并法一脉相承。

- **30 秒面试口述模板**：
  > “如果不允许 $O(n \log n)$ 排序、要求严格 $O(n)$，核心是用 `HashSet` 空间换时间，并消除重复枚举。先把所有数放入 `HashSet` 去重，然后**遍历集合而不是原数组**；对每个数 `x`，先判断 `x - 1` 是否在集合中：如果在，说明 `x` 不是连续段的起点，直接跳过；只有 `x - 1` 不存在时才从 `x` 开始不断查 `curr + 1` 统计长度。这样每个不同元素最多被访问两次，总时间 $O(n)$，空间 $O(n)$。”

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 两数之和 | 单趟 `HashMap<值, 下标>` | **先查 `target - x` 再存 `x`**，杜绝自己配自己 | P0（必秒杀） |
| 49 | 字母异位词分组 | `HashMap<规范化Key, List>` | 排序串或**带字母前缀频次串**作 Key，绝不用数组直接作 Key | P0（高频） |
| 128 | 最长连续序列 | `HashSet` + 起点剪枝 | **遍历 `Set`（非 `nums`）**，仅当 `x - 1` 不存在时向右数 | P0（必考细节） |
