# 专题四：滑动窗口（Sliding Window）

> 适用目标：2027-01-23 字节 / 阿里 / 美团 / 腾讯 Java 后端日常实习面试
> 覆盖 Hot100 题单：**3. 无重复字符的最长子串**、**438. 找到字符串中所有字母异位词**（共 2 题）

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

滑动窗口本质上是**维护一个连续子数组/子串区间 `[left, right]` 的同向双指针**。右指针 `right` 不断向右扩张探索新元素，左指针 `left` 在窗口“不满足合法条件”或“超过定长”时单调向右收缩。因为 `left` 和 `right` 都只增不减，整体只需线性时间 $O(n)$。

> **核心使用前提（单调性）**：窗口向右扩张时，目标性质必须单调变化（例如：非负元素之和单调递增、字符频次单调递增、不同字符种数单调递增）；一旦数组中存在**负数**导致扩张/收缩失去单调性（如 560 题），就不能用滑动窗口！

| 题目特征（读题关键词） | 窗口类型 | 核心解题套路 | 代表题 |
| :--- | :--- | :--- | :--- |
| 求**最长**合法子串/子数组（无重复、最多 K 种字符、最多翻转 K 个 0） | **不定长滑窗（求最长）** | `right` 入窗 → **非法时 `while` 收缩 `left`** 直到重新合法 → `while` **外面**更新最大长度 | 3. 无重复字符的最长子串 |
| 求**最短**合法子串/子数组（覆盖目标串、全正数和 $\ge target$） | **不定长滑窗（求最短）** | `right` 入窗 → **合法时 `while` 收缩 `left`** 压榨更短解 → `while` **里面**更新最小长度 | 76. 最小覆盖子串、209 |
| 求长度固定为 `k` 的子串/子数组统计（异位词、定长最大均值） | **定长滑窗** | `right` 入窗 → 若 `right >= k` 则 `right - k` 出窗 → 若 `right >= k - 1` 检验并记录答案 | 438. 找到字符串中所有字母异位词 |

### 1.2 通用 Java 17 代码模板

#### 模板 A：不定长滑动窗口（背诵一套通吃“求最长”与“求最短”）

```java
// 1. 不定长滑窗 —— 求【最长】合法子串（非法时收缩，出 while 后窗口必合法）
int left = 0, maxLen = 0;
for (int right = 0; right < n; right++) {
    // (1) 右端点入窗，更新窗口状态
    add(s.charAt(right));

    // (2) 只要窗口【不合法】，就不断收缩左端点
    while (isInvalid()) {
        remove(s.charAt(left));
        left++;
    }

    // (3) 此时 [left, right] 一定合法，更新最大长度
    maxLen = Math.max(maxLen, right - left + 1);
}
```

```java
// 2. 不定长滑窗 —— 求【最短】合法子串（合法时收缩，进 while 内不断刷新更短解）
int left = 0, minLen = Integer.MAX_VALUE;
for (int right = 0; right < n; right++) {
    // (1) 右端点入窗，更新窗口状态
    add(s.charAt(right));

    // (2) 只要窗口【已经合法】，先记录答案，再尝试收缩左端点找更短解
    while (isValid()) {
        minLen = Math.min(minLen, right - left + 1);
        remove(s.charAt(left));
        left++;
    }
}
```

#### 模板 B：定长滑动窗口（窗口大小固定为 `k`）

```java
// 窗口长度固定为 k，任意时刻当 right >= k - 1 时，当前窗口严格为 [right - k + 1, right]
if (n < k) {
    return emptyResult;
}
for (int right = 0; right < n; right++) {
    // (1) 右端点 right 入窗
    add(s.charAt(right));

    // (2) 当窗口长度超过 k（即 right >= k），移出最左侧元素 right - k
    if (right >= k) {
        remove(s.charAt(right - k));
    }

    // (3) 当窗口刚好凑满 k 个元素（即 right >= k - 1），判定并收集答案
    if (right >= k - 1) {
        if (checkWindow()) {
            ans.add(right - k + 1); // 当前窗口左端点下标
        }
    }
}
```

### 1.3 本专题高频踩坑清单

1. **左指针跳跃优化忘记取 `Math.max` 导致 `left` 倒退**：在 3 题用 `lastIndex[c]` 跳跃更新 `left` 时，若遇到已在当前窗口左侧的历史重复字符（如 `"abba"` 扫到末尾 `'a'`），直接 `left = lastIndex[c] + 1` 会让 `left` 往回跳，必须写 `left = Math.max(left, lastIndex[c] + 1)`。
2. **字符集范围审题不严导致数组越界**：仅小写字母可用 `int[26]` 配合 `c - 'a'`；如果包含大小写、数字、符号和空格（如 3 题、76 题），必须用 `int[128]`（ASCII）或 `HashMap<Character, Integer>`（Unicode），绝不能盲写 `c - 'a'`！
3. **定长滑窗漏判 `s.length() < p.length()`**：当文本串比模式串短时，直接初始化第一个长度为 `p.length()` 的窗口会触发 `StringIndexOutOfBoundsException`。
4. **求最长与求最短把更新答案的位置写反**：求最长必须在**非法收缩循环之外**更新；求最短必须在**合法收缩循环之内**更新。

---

## 二、逐题精讲

### 3. 无重复字符的最长子串（中等 · 面试频率 ★★★）

- **一句话题意**：给定字符串 `s`（长度 $0 \le n \le 5 \times 10^4$，由英文字母、数字、符号和空格组成），找出其中**不含重复字符**的最长连续**子串**的长度。

- **解题思路与洞察**：
  1. **朴素暴力**：枚举所有起点 `i` 和终点 `j`，用 `HashSet` 判断子串 `[i, j]` 是否有重复字符，时间 $O(n^2)$（若每次重新校验甚至 $O(n^3)$）。
  2. **瓶颈定位**：当 `[left, right]` 合法，但新加入 `s[right + 1]` 产生重复字符 `c` 时，所有以 `[left, prevPos(c)]` 开头的子串都不可能再越过 `right + 1`，没必要把 `right` 回退重扫。
  3. **最优洞察（不定长滑窗）**：维护无重复字符的滑动窗口 `[left, right]`。每当 `right` 处字符 `c` 入窗导致 `count[c] > 1` 时，不断将 `left` 处字符移出窗口并 `left++`，直到 `count[c]` 降回 `1`；此时窗口一定合法，更新 `maxLen = Math.max(maxLen, right - left + 1)`。
  4. **进一步优化（左指针直接跳跃）**：若记录每个字符最近一次出现的下标 `lastIndex[c]`，当发现 `lastIndex[c] >= left` 时，`left` 可一步直接跳到 `lastIndex[c] + 1`，省去内层 `while` 循环逐个移动。

- **最优解法（Java 17 · 标准不定长滑窗模板，最通用不易错）**：

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        // 题目包含字母、数字、符号和空格，使用 ASCII 长度 128 的数组替代 HashMap
        int[] count = new int[128];
        int left = 0, maxLen = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            count[c]++;
            // 只要刚加入的字符导致窗口内出现重复，就持续收缩左边界
            while (count[c] > 1) {
                count[s.charAt(left)]--;
                left++;
            }
            // 此时 [left, right] 必然无重复字符
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

- **追问/进阶解法（记录上次下标 $O(1)$ 跳跃；若含中文/Unicode 换 `HashMap`）**：

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int[] lastIndex = new int[128];
        Arrays.fill(lastIndex, -1); // -1 表示尚未出现过
        int left = 0, maxLen = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            // 关键：仅当上次出现位置在当前窗口内（>= left）时才推进 left，防倒退
            if (lastIndex[c] >= left) {
                left = lastIndex[c] + 1;
            }
            lastIndex[c] = right;
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

> **面试追问补充**：若面试官问“如果输入包含中文、日文等非 ASCII 字符怎么办？”只需将 `int[128]` 替换为 `Map<Character, Integer> lastIndex = new HashMap<>()`，逻辑完全一致：`if (lastIndex.containsKey(c)) left = Math.max(left, lastIndex.get(c) + 1); lastIndex.put(c, right);`（若需支持 Emoji 代理对则用 `s.codePointAt` 遍历）。

- **复杂度分析**：
  - **时间复杂度**：$O(n)$，标准滑窗中 `left` 和 `right` 各最多遍历字符串一次；跳跃版严格单趟遍历 $n$ 次。
  - **空间复杂度**：$O(|\Sigma|)$，其中字符集大小 $|\Sigma| = 128$，为常数空间 $O(1)$（若用 `HashMap` 处理泛字符集则为 $O(\min(n, |\Sigma|))$）。

- **易错点与边界条件**：
  1. **跳跃版忘记防止 `left` 回退**：测试反例 `"abba"`，当 `right = 3`（`'a'`）时，`lastIndex['a'] = 0` 但此时 `left` 已经是 `2`；若直接写 `left = lastIndex['a'] + 1` 会回退成 `1`，错把 `"bba"` 算作长度 3。
  2. **空字符串与空格字符串**：`s = ""` 应返回 `0`；`s = " "`（单个空格）ASCII 码为 `32`，应返回 `1`——不能用 `s.trim()` 也不能假定仅小写字母。
  3. **跳跃版数组未初始化为 `-1`**：`int[]` 默认值为 `0`，如果直接判断 `lastIndex[c] >= left` 而不初始化为 `-1`，则当 `right = 0, left = 0` 时会误认为第 0 个字符之前在下标 0 出现过，导致 `left` 错误跳到 `1`！

- **同类题与大厂变式**：
  - **159. 至多包含两个不同字符的最长子串**：把 3 题的“不能重复”放宽为“至多 2 种字符” → 维护 `distinct` 计数，当 `distinct > 2` 时收缩 `left`。
  - **340. 至多包含 K 个不同字符的最长子串**：159 题的泛化版本（字节高频），逻辑完全一致。
  - **424. 替换后的最长重复字符**：允许最多替换 `k` 个字符使子串全相同 → 维护窗口内历史最高频字符次数 `maxFreq`，当 `right - left + 1 - maxFreq > k` 时左移一步。
  - **1004. 最大连续 1 的个数 III**：允许最多把 `k` 个 `0` 翻成 `1` → 等价于求“至多包含 `k` 个 `0` 的最长子数组”，直接套不定长滑窗模板。

- **30 秒面试口述模板**：
  > “这题求无重复字符的最长连续子串，具备天然单调性，用不定长滑动窗口维护 `[left, right]`。因为题目包含字母、数字、符号和空格，我用长度为 128 的 `int` 数组记录窗口内各 ASCII 字符频次。右指针每纳入一个字符 `c`，只要 `count[c] > 1` 就不断把左边界字符移出窗口并右移 `left`，直到消除重复，再更新最大长度。这样左右指针各走一遍，时间 $O(n)$、空间 $O(1)$；还可以用数组记录最近下标让 `left` 一步跳到 `Math.max(left, lastIndex[c] + 1)` 进一步优化常数。”

---

### 438. 找到字符串中所有字母异位词（中等 · 面试频率 ★★★）

- **一句话题意**：给定两个仅包含小写字母的字符串 `s` 和 `p`，找出 `s` 中所有是 `p` 的字母异位词（长度相等且各字母出现次数相同）的子串，返回它们的**起始下标列表**。

- **解题思路与洞察**：
  1. **朴素暴力**：枚举 `s` 中每个长度为 `p.length()` 的子串，分别排序或统计频次与 `p` 比较，时间 $O(n \cdot m \log m)$ 或 $O(n \cdot m)$（$m = |p|$），当 $n, m \le 3 \times 10^4$ 时超时。
  2. **瓶颈定位**：相邻两个定长窗口 `[i, i + m - 1]` 和 `[i + 1, i + m]` 之间有 $m - 1$ 个字符完全重叠，反复重新统计整段子串是纯浪费。
  3. **最优洞察（定长滑窗 + 频次数组）**：
     - 窗口长度严格固定为 `pLen`！窗口每次右移一格时，只需 $O(1)$ 将新进入的字符频次 `+1`、移出的旧左端字符频次 `-1`，再用 `Arrays.equals(sCount, pCount)`（耗时 $O(26)$）判定是否匹配。
     - **进阶优化（`diff` 差值计数法）**：若面试官追问“字符集不是 26 个字母而是 1 万个 Unicode 字符怎么办？”，每次 `Arrays.equals` 的 $O(|\Sigma|)$ 不可接受。可以只维护一个差值数组 `count[c] = 窗口频次 - p 频次` 和变量 `diff`（记录 `count` 中**非零元素的个数**）：每次滑入/滑出字符时 $O(1)$ 增量维护 `diff`，只要 `diff == 0` 即完全匹配，彻底消除 $O(|\Sigma|)$ 比较开销！

- **最优解法（Java 17 · 解法一：定长滑窗 + `Arrays.equals`，面试极稳首选）**：

```java
class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> ans = new ArrayList<>();
        int sLen = s.length(), pLen = p.length();
        if (sLen < pLen) {
            return ans;
        }

        int[] pCount = new int[26];
        int[] sCount = new int[26];
        for (int i = 0; i < pLen; i++) {
            pCount[p.charAt(i) - 'a']++;
        }

        for (int right = 0; right < sLen; right++) {
            // 1. 右端字符入窗
            sCount[s.charAt(right) - 'a']++;
            // 2. 窗口长度超过 pLen 时，移出左侧过期字符
            if (right >= pLen) {
                sCount[s.charAt(right - pLen) - 'a']--;
            }
            // 3. 窗口长度刚好为 pLen 时，比对频次数组
            if (right >= pLen - 1 && Arrays.equals(sCount, pCount)) {
                ans.add(right - pLen + 1);
            }
        }
        return ans;
    }
}
```

- **追问/进阶解法（单数组 + `diff` 差值计数，单步严格 $O(1)$ 判定）**：

```java
class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> ans = new ArrayList<>();
        int sLen = s.length(), pLen = p.length();
        if (sLen < pLen) {
            return ans;
        }

        // count[i] 表示当前窗口内字母 i 的数量减去 p 中字母 i 的数量
        int[] count = new int[26];
        for (int i = 0; i < pLen; i++) {
            count[s.charAt(i) - 'a']++;
            count[p.charAt(i) - 'a']--;
        }

        // diff 记录当前还有多少种字母的频次差不为 0
        int diff = 0;
        for (int c : count) {
            if (c != 0) {
                diff++;
            }
        }
        if (diff == 0) {
            ans.add(0);
        }

        // 窗口每次右移一格：移出 i，加入 i + pLen
        for (int i = 0; i < sLen - pLen; i++) {
            int outIdx = s.charAt(i) - 'a';
            if (count[outIdx] == 1) {
                diff--; // 即将从 1 变 0，消除一处差异
            } else if (count[outIdx] == 0) {
                diff++; // 即将从 0 变 -1，新增一处差异
            }
            count[outIdx]--;

            int inIdx = s.charAt(i + pLen) - 'a';
            if (count[inIdx] == -1) {
                diff--; // 即将从 -1 变 0，消除一处差异
            } else if (count[inIdx] == 0) {
                diff++; // 即将从 0 变 1，新增一处差异
            }
            count[inIdx]++;

            if (diff == 0) {
                ans.add(i + 1);
            }
        }
        return ans;
    }
}
```

- **复杂度分析**：
  - 记 $n = |s|, m = |p|, \Sigma = 26$。
  - **解法一（双数组 `Arrays.equals`）**：时间 $O(m + n \cdot \Sigma) = O(n)$，空间 $O(\Sigma) = O(1)$（不计返回值）。
  - **解法二（`diff` 差值法）**：时间 **$O(n + m + \Sigma)$**，每次滑动彻底省去扫描 $\Sigma$ 的步骤，即使大字符集下也严格线性；空间 $O(\Sigma) = O(1)$。

- **易错点与边界条件**：
  1. **`s.length() < p.length()` 未特判**：例如 `s = "a", p = "ab"`，必须直接返回空列表，否则初始化首个窗口时必然下标越界。
  2. **记录起点下标算错**：当窗口右端点为 `right`、长度为 `pLen` 时，左端点起点下标为 **`right - pLen + 1`**（而非 `right - pLen`）；进阶版中移除 `i`、加入 `i + pLen` 后，新窗口左端点为 **`i + 1`**。
  3. **`diff` 维护顺序与相同字符同时进出**：进阶版中必须**先依据旧值调整 `diff`，再修改 `count`**（或先改 `count` 再判新值是否变成 `0` / 刚离开 `0`）。只要保持顺序一致，即使移出和移入的是同一个字符（`outIdx == inIdx`），`diff` 也会一加一减精准抵消。

- **同类题与大厂变式**：
  - **567. 字符串的排列**：判断 `s2` 是否包含 `s1` 的排列 → 与本题完全同源，找到第一个满足匹配的位置直接 `return true`。
  - **30. 串联所有单词的子串**：把“字符”换成长度均为 `wordLen` 的“单词” → 按起始偏移量 `0 .. wordLen - 1` 拆成 `wordLen` 组独立的定长滑窗 + `HashMap` 计数。
  - **76. 最小覆盖子串**：从“定长严格匹配”升级为“不定长至少覆盖” → 使用 `need / window + valid` 计数收缩左边界。

- **30 秒面试口述模板**：
  > “异位词等价于长度等于 `p.length()` 且 26 个字母频次完全一致，所以这是标准的**定长滑动窗口**。先特判 `s` 比 `p` 短的情况，然后维护 `pCount[26]` 和 `sCount[26]`，右指针每向右滑一格就把新字符频次加 1，窗口超过 `pLen` 就把 `right - pLen` 处字符频次减 1；当窗口满 `pLen` 时比较两个数组相等就记录起点 `right - pLen + 1`。如果要把单步比较从 $O(26)$ 进一步优化到严格 $O(1)$，可以用一个差值数组加非零计数 `diff` 来增量维护差异字母种数。”

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 3 | 无重复字符的最长子串 | 不定长滑窗（`int[128]`） | 字符超频就 `while` 左缩，**出 `while` 更新最大长度**；跳跃版防 `left` 倒退 | P0（必考高频） |
| 438 | 找到字符串中所有字母异位词 | 定长滑窗（`int[26]` / `diff`） | 特判 `sLen < pLen`，窗口满 `pLen` 比较频次，起点 **`right - pLen + 1`** | P0（高频） |
