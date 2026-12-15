# 专题十二：栈与单调栈（Stack & Monotonic Stack）

> **定位**：Java 后端日常实习笔试与一面/二面最高频的基础数据结构专题之一。普通栈考**嵌套与就近匹配**（如表达式解析、括号匹配），单调栈考**线性时间内寻找左右最近更大/更小元素**（如每日温度、柱状图最大矩形、接雨水）。

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

栈的本质是 **LIFO（后进先出）**，它在算法题中解决两类核心问题：
1. **延迟处理与嵌套回溯**：遇到左边界（如 `(`、`[`）先挂起当前上下文入栈，等内层结束后遇到右边界再弹出恢复外层现场。
2. **单调性淘汰冗余候选（单调栈）**：如果两个元素满足 `i < j` 且在未来查询中 `j` 永远比 `i` 更优（例如找右侧第一个更大值时 `nums[j] >= nums[i]`），那么 `i` 就彻底失效，可以直接出栈丢弃。每个元素最多入栈、出栈各一次，从而把暴力 $O(n^2)$ 降维到均摊 $O(n)$。

| 题目特征 / 关键词 | 识别信号 | 对应解题套路 | 代表题 |
| :--- | :--- | :--- | :--- |
| 成对出现、嵌套合法、就近抵消 | 括号、HTML 标签、路径化简、相邻重复删除 | **配对消去栈**（遇左压对应右，遇右校验弹栈） | 20 有效的括号 |
| $O(1)$ 查询栈内最值 / 历史快照 | 在常规栈操作外附加 `getMin` / `getMax` | **同步辅助栈** 或 **单栈差值编码（`long`）** | 155 最小栈 |
| 多层嵌套结构展开 / 表达式求值 | `k[encoded]`、带括号的四则运算、语法树展开 | **双栈保存上下文（计数栈 + 前缀栈）** 或 **递归下降** | 394 字符串解码 |
| 找右侧/左侧**第一个更大（或更小）**元素 | 下一个更大温度、下一个更大元素、股票跨度 | **单调栈（存下标）**：找更大用递减栈，找更小用递增栈 | 739 每日温度 |
| 以当前元素为最值向**左右两边**扩张求最值区间 | 最大矩形面积、子数组最小值之和、接雨水 | **单调递增栈 + 左右哨兵 `0`**（出栈瞬间同时锁定左右边界） | 84 柱状图中最大的矩形 |

```mermaid
flowchart LR
    A["看到栈相关题型"] --> B{"是否涉及左右最近更大/更小?"}
    B -- "否: 嵌套/配对/最值查询" --> C["普通栈 / 辅助栈 / 双栈上下文"]
    B -- "是: 单侧最近极值" --> D["单调栈存下标: 找更大用递减栈, 找更小用递增栈"]
    B -- "是: 双侧扩张求区间面积或贡献" --> E["单调递增栈 + 左右哨兵 0: 弹栈时同步结算 left 与 right"]
```

---

### 1.2 通用 Java 17 代码模板（直接背）

#### 模板 A：单调递减栈（求右侧第一个严格更大的元素距离）
```java
// 栈底 -> 栈顶：对应数组值单调不增（严格递减或非递增）
// 一旦遇到更大值，说明栈顶找到了「右侧第一个更大元素」，立刻弹栈结算
int n = nums.length;
int[] ans = new int[n];
Deque<Integer> stack = new ArrayDeque<>(); // 永远优先存下标

for (int i = 0; i < n; i++) {
    while (!stack.isEmpty() && nums[i] > nums[stack.peek()]) {
        int prev = stack.pop();
        ans[prev] = i - prev; // 若要值则填 nums[i]，若要下标则填 i
    }
    stack.push(i);
}
```

#### 模板 B：单调递增栈 + 左右哨兵 `0`（求每个元素作为最小值能向左右扩张的最大宽度）
```java
// 在数组首尾各补一个 0：
// 左哨兵 padded[0] = 0：提前入栈且永不弹出，省去栈空判断
// 右哨兵 padded[n + 1] = 0：强迫所有合法柱子在循环结束前全部弹栈结算
int n = heights.length;
int[] padded = new int[n + 2];
System.arraycopy(heights, 0, padded, 1, n);

Deque<Integer> stack = new ArrayDeque<>();
stack.push(0);
int maxArea = 0;

for (int i = 1; i < padded.length; i++) {
    // 必须用严格小于 <，确保左哨兵 0 永远不会被右哨兵 0 弹出
    while (padded[i] < padded[stack.peek()]) {
        int h = padded[stack.pop()];
        int left = stack.peek();      // 左侧第一个小于等于 h 的位置
        int width = i - left - 1;     // 开区间 (left, i) 的长度
        maxArea = Math.max(maxArea, h * width);
    }
    stack.push(i);
}
```

---

### 1.3 本专题高频踩坑清单

1. **弃用 `java.util.Stack`，统一用 `Deque<T> stack = new ArrayDeque<>()`**：`Stack` 继承自古老的 `Vector`，每个方法都带 `synchronized` 锁开销且设计陈旧；`ArrayDeque` 基于循环数组，无锁且缓存友好。注意 `ArrayDeque` 不允许存入 `null`，且统一只用 `push / pop / peek` 栈语义接口，切勿混用 `add / poll` 队列方法导致方向写反。
2. **单调栈一律存「下标」而不是「元素值」**：存了下标就能通过 `nums[idx]` $O(1)$ 取值，同时还能计算距离 `i - prev` 或宽度 `i - left - 1`；如果只存值，遇到重复元素或距离计算立刻抓瞎。
3. **单调栈中严格不等号（`<` / `>`）与非严格不等号（`<=` / `>=`）的边界语义**：在 739 中求「严格更高温度」必须用 `>`；在 84 哨兵模板中必须用严格 `<`，否则遍历到右哨兵 `0` 时会把左哨兵 `0` 也弹出导致 `stack.peek()` 触发 `NullPointerException`。
4. **数值溢出与多位数解析**：155 差值法中 `Integer.MAX_VALUE - Integer.MIN_VALUE` 会直接 `int` 溢出，必须全程用 `long`；394 字符串解码中倍数 `k` 可能是两位数甚至三位数（如 `100[a]`），必须用 `num = num * 10 + (c - '0')` 累计，且入栈后必须及时归零。
5. **循环结束后的「栈内残余元素」处理**：写完主循环一定要问自己：留在栈里没被弹出的元素怎么处理？在 20 中残余意味着未闭合左括号（返回 `false`）；在 739 中残余对应默认值 `0` 无需处理；在 84 中必须借助右哨兵强制清空结算，否则会漏算答案。

---

## 二、逐题精讲

### 20. 有效的括号（简单 · 面试频率 ★★★）

- **一句话题意**：给定只包含 `'('`、`')'`、`'{'`、`'}'`、`'['`、`']'` 的字符串 `s`（$1 \le |s| \le 10^4$），判断左右括号是否按正确类型与顺序完全闭合。
- **解题思路与洞察**：
  - **朴素暴力**：反复在字符串中查找并替换 `"()"`、`"[]"`、`"{}"`，直到无法消去为止，每次扫描加新建字符串，最坏时间复杂度 $O(n^2)$。
  - **核心瓶颈**：内层括号总是「后出现、先闭合」，每次从头扫描浪费大量重复遍历。
  - **最优洞察**：用栈天然契合「后进先出」的就近匹配规律。一个小技巧是**遇到左括号时直接压入它期望匹配的右括号**，这样遇到右括号时只需一行 `stack.isEmpty() || stack.pop() != c` 就能完成校验，省去额外的 `HashMap` 查找与多层 `if-else` 分支；同时奇数长度字符串可直接剪枝返回 `false`。
- **最优解法（Java 17）**：
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public boolean isValid(String s) {
        int n = s.length();
        // 奇数长度必然无法两两配对，直接剪枝
        if ((n & 1) == 1) {
            return false;
        }
        Deque<Character> stack = new ArrayDeque<>(n);
        for (int i = 0; i < n; i++) {
            char c = s.charAt(i);
            if (c == '(') {
                stack.push(')');
            } else if (c == '[') {
                stack.push(']');
            } else if (c == '{') {
                stack.push('}');
            } else {
                // 遇到右括号：若栈已空（右括号多余）或栈顶不匹配，直接失败
                if (stack.isEmpty() || stack.pop() != c) {
                    return false;
                }
            }
        }
        // 循环结束必须栈空，否则存在未闭合的左括号
        return stack.isEmpty();
    }
}
```
  - **追问/进阶要点（工程扩展性）**：若面试官追问「如果括号种类动态可配置（比如新增 `<>` 或自定义开闭标签）怎么写？」——使用 `Map<Character, Character>`（右括号 -> 左括号）配合配置注入，将匹配规则与主逻辑解耦；若追求极致零装箱性能，可用 `char[] stack = new char[n]` 加 `int top = 0` 替代 `ArrayDeque<Character>`。
- **复杂度分析**：时间复杂度 $O(n)$，每个字符仅入栈或出栈一次；空间复杂度 $O(n)$，最坏情况全是左括号需全部入栈。
- **易错点与边界条件**：
  1. **只含左括号（如 `"(("`）**：循环里每次都合法入栈，最后如果忘记检查 `stack.isEmpty()` 直接 `return true` 会判错。
  2. **右括号先于左括号出现（如 `")("` 或 `"]"`）**：在 `stack.pop()` 前未先判断 `stack.isEmpty()` 会直接抛出 `NoSuchElementException`。
  3. **交叉嵌套误用计数器（如 `"([)]"`）**：仅用 3 个整型计数器统计每种括号数量无法检测顺序交叉，只有单一种类括号（只有 `(` 和 `)`）时才可用 $O(1)$ 空间计数器替代栈。
- **同类题与大厂变式**：
  - **32. 最长有效括号（困难 · 字节高频）**：求最长的合法括号子串长度而非整体判断；栈底预置 `-1` 作为「最后一个未匹配右括号下标」哨兵，每次匹配成功用 `i - stack.peek()` 更新最大长度。
  - **921. 使括号有效的最少添加（中等）**：只有 `(` 和 `)` 且允许插入补全；无需栈，用 `leftNeed` / `rightNeed` 两个计数器 $O(1)$ 空间一次遍历解决。
  - **678. 有效的括号字符串（中等 · 阿里/美团常考）**：引入通配符 `*`（可当左/右/空）；用双栈分别存 `(` 和 `*` 的下标，或维护左括号数量的可能区间 `[minOpen, maxOpen]` 做到 $O(1)$ 空间。
  - **1047. 删除字符串中的所有相邻重复项（简单）**：配对规则改为相邻相同字符抵消；直接用 `StringBuilder` 模拟栈顶消去即可。
- **30 秒面试口述模板**：
  > 「这道题核心考察栈的后进先出特性。首先我会判一下字符串长度如果是奇数就直接返回 false。然后遍历字符串，为了代码更简洁，每遇到左括号就把对应的期望右括号压栈；遇到右括号时，检查栈是否为空或者栈顶弹出的字符是否相等。遍历结束后只要栈为空就说明全部匹配成功，整体时间和空间复杂度都是 $O(n)$。」

---

### 155. 最小栈（中等 · 面试频率 ★★★）

- **一句话题意**：设计一个支持 `push`、`pop`、`top` 以及在**常数时间 $O(1)$** 内检索最小元素 `getMin` 的栈（$-2^{31} \le val \le 2^{31} - 1$，所有操作最多 $3 \times 10^4$ 次，保证在非空栈上调用 `pop`/`top`/`getMin`）。
- **解题思路与洞察**：
  - **朴素暴力**：`getMin()` 时遍历整个栈找最小值，单次 $O(n)$，不满足题目要求的 $O(1)$。
  - **核心瓶颈**：仅用一个变量 `min` 记录全局最小值，当最小值本身被 `pop()` 弹出后，无法 $O(1)$ 恢复「次小值」。
  - **最优洞察（同步辅助栈）**：栈的修改只发生在栈顶，元素 `x` 在栈中存活期间，它下方的所有元素固定不变，因此**每个栈深度对应的历史最小值也是固定不变的**。开一个与数据栈同步入栈/出栈的 `minStack`，栈顶永远维护当前前缀的最小值，所有操作严格 $O(1)$。
  - **进阶洞察（差值编码法）**：面试官常追问「能否不开辅助栈，只用单栈实现？」——在栈中不存原值，改为存**当前值与旧最小值的差值 `diff = val - min`**，另用成员变量 `min` 维护当前最小值。若 `diff < 0`，说明新入栈元素刷新了最小值，出栈时即可通过 `oldMin = curMin - diff` 逆推出旧最小值！
- **最优解法（Java 17 · 解法一：同步辅助栈，面试首选）**：
```java
import java.util.ArrayDeque;
import java.util.Deque;

class MinStack {
    private final Deque<Integer> dataStack;
    private final Deque<Integer> minStack;

    public MinStack() {
        this.dataStack = new ArrayDeque<>();
        this.minStack = new ArrayDeque<>();
    }

    public void push(int val) {
        dataStack.push(val);
        // 同步压入当前栈内最小值，保证两栈高度始终一致
        int curMin = minStack.isEmpty() ? val : Math.min(val, minStack.peek());
        minStack.push(curMin);
    }

    public void pop() {
        dataStack.pop();
        minStack.pop();
    }

    public int top() {
        return dataStack.peek();
    }

    public int getMin() {
        return minStack.peek();
    }
}
```
- **追问/进阶解法（Java 17 · 解法二：单栈差值法，防 `int` 溢出）**：
```java
import java.util.ArrayDeque;
import java.util.Deque;

class MinStack {
    // 必须使用 Long：当 val = Integer.MAX_VALUE 且 min = Integer.MIN_VALUE 时，val - min 会溢出 int
    private final Deque<Long> diffStack;
    private long min;

    public MinStack() {
        this.diffStack = new ArrayDeque<>();
    }

    public void push(int val) {
        if (diffStack.isEmpty()) {
            diffStack.push(0L);
            min = val;
        } else {
            long diff = (long) val - min;
            diffStack.push(diff);
            // diff < 0 说明 val 成为新的最小值，更新 min
            if (diff < 0) {
                min = val;
            }
        }
    }

    public void pop() {
        long diff = diffStack.pop();
        // 若 diff < 0，说明弹出的是当时的 newMin；由 diff = newMin - oldMin 反推 oldMin = newMin - diff
        if (diff < 0) {
            min = min - diff;
        }
    }

    public int top() {
        long diff = diffStack.peek();
        // diff < 0 表示栈顶就是当前 min；否则原值 = min + diff
        return diff < 0 ? (int) min : (int) (min + diff);
    }

    public int getMin() {
        return (int) min;
    }
}
```
  - **Java 后端加分点**：写完差值法后可主动向面试官点破一个底层事实——在 Java 中 `Deque<Long>` 存的是 24 字节的装箱 `Long` 对象，从真实 JVM 堆内存占用上看其实比同步辅助栈并不省太多，但差值法体现了「用符号位编码状态变化」的信息压缩思想。
- **复杂度分析**：两种解法所有操作（`push` / `pop` / `top` / `getMin`）时间复杂度均为严格 $O(1)$；空间复杂度均为 $O(n)$（差值法省去了额外辅助栈结构，若不计存储元素本身的栈空间则额外辅助空间为 $O(1)$）。
- **易错点与边界条件**：
  1. **差值法的 `int` 减法溢出（最高频挂点）**：样例 `push(2147483647)` 后紧跟 `push(-2147483648)`，若写成 `int diff = val - min` 会发生符号翻转，导致后续 `top()` 和 `pop()` 全错；必须先强转 `(long) val - min` 且栈类型为 `Deque<Long>`。
  2. **非同步辅助栈的重复最小值陷阱**：若采用「只有更小才压入 `minStack`」的优化写法，入栈判断必须是 `val <= minStack.peek()`（不能漏等号），否则压入两个 `0` 弹出一个 `0` 后 `minStack` 就提前把 `0` 弹没了；同时 Java 中 `Integer` 比较必须用 `.equals()` 或拆箱成 `int`，禁止直接 `dataStack.peek() == minStack.peek()`（超过 `[-128, 127]` 缓存区间会比引用地址返回 `false`！）。
  3. **栈被弹空后再次 `push`**：差值法在 `diffStack.isEmpty()` 分支会正确重置 `min = val` 并压入 `0L`，切勿在构造函数里给 `min` 设魔数导致首次 `push` 算错差值。
- **同类题与大厂变式**：
  - **716. 最大栈（困难 · 字节/LinkedIn 经典）**：在支持 `peekMax()` 的基础上增加 `popMax()`（要求弹出栈中最大元素，即使它不在栈顶）；单靠辅助栈无法 $O(\log n)$ 删中间元素，需用「双向链表 + `TreeMap<Integer, List<Node>>`」实现所有操作 $O(\log n)$。
  - **剑指 Offer 59-II / LCR 184. 队列的最大值（中等 · 美团/腾讯常考）**：把最小栈换成「最大队列」；使用普通队列 + 单调递减双端队列（`Deque`）维护队头最大值，均摊 $O(1)$。
  - **232. 用栈实现队列（简单）**：双栈倒腾思想（输入栈 + 输出栈），均摊 $O(1)$ 完成队头出队。
- **30 秒面试口述模板**：
  > 「最小栈要让 `getMin` 做到 $O(1)$，核心问题是弹出当前最小值后怎么快速恢复次小值。工程上最稳妥的是同步辅助栈方案：维护一个 `minStack`，每次 `push` 同步压入当前前缀最小值，`pop` 时一起弹，逻辑清晰且零溢出风险。如果要求压缩辅助栈空间，还可以用单栈差值法，栈里存 `val - min`，靠差值的正负号标记最小值是否被刷新，并注意用 `long` 避免 `Integer.MIN_VALUE` 相关的减法溢出。」

---

### 394. 字符串解码（中等 · 面试频率 ★★★）

- **一句话题意**：给定按 `k[encoded_string]` 规则编码的合法字符串 `s`（$1 \le |s| \le 30$，$1 \le k \le 300$，支持任意层嵌套，输出长度不超过 $10^5$），返回解码后的原始字符串。
- **解题思路与洞察**：
  - **朴素暴力**：反复扫描找到最内层的 `k[...]` 替换展开，再重新从头扫描，嵌套很深时会产生大量无谓扫描和字符串拷贝。
  - **核心瓶颈**：遇到 `'['` 时，当前已经拼好的前缀字符串和刚读到的倍数 `k` 还不能立即使用，必须等内层嵌套全部解码完成后才能拼接。
  - **最优洞察**：用**双栈（计数栈 `countStack` + 字符串前缀栈 `strStack`）**保存外层现场。顺序扫描字符：读数字累乘到 `curNum`；遇字母追加到 `curStr`；遇 `'['` 把外层的 `(curNum, curStr)` 压栈并重置；遇 `']'` 弹出重复次数 `repeat` 和外层前缀 `prev`，把 `curStr` 重复拼接到 `prev` 尾部并令 `curStr = prev`。一层套一层，天然从内向外展开！
- **最优解法（Java 17 · 解法一：双栈迭代，无递归爆栈风险）**：
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public String decodeString(String s) {
        Deque<Integer> countStack = new ArrayDeque<>();
        Deque<StringBuilder> strStack = new ArrayDeque<>();
        StringBuilder curStr = new StringBuilder();
        int curNum = 0;

        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                // 处理多位数（如 100[a]）
                curNum = curNum * 10 + (c - '0');
            } else if (c == '[') {
                // 保存当前外层的倍数与已拼接前缀，进入新一层
                countStack.push(curNum);
                strStack.push(curStr);
                curNum = 0;
                curStr = new StringBuilder();
            } else if (c == ']') {
                // 结束当前层：取出倍数和外层前缀，把当前层字符串重复追加到外层前缀后
                int repeat = countStack.pop();
                StringBuilder prev = strStack.pop();
                for (int r = 0; r < repeat; r++) {
                    prev.append(curStr);
                }
                curStr = prev;
            } else {
                curStr.append(c);
            }
        }
        return curStr.toString();
    }
}
```
- **追问/进阶解法（Java 17 · 解法二：递归下降解析，代码极简）**：
```java
class Solution {
    private int idx;

    public String decodeString(String s) {
        this.idx = 0; // 每次调用重置全局游标，防止同一实例多次调用污染状态
        return dfs(s);
    }

    private String dfs(String s) {
        StringBuilder sb = new StringBuilder();
        int num = 0;
        while (idx < s.length()) {
            char c = s.charAt(idx++);
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            } else if (c == '[') {
                String inner = dfs(s);
                for (int r = 0; r < num; r++) {
                    sb.append(inner);
                }
                num = 0; // 必须清零，否则后续同级数字会拼接错误
            } else if (c == ']') {
                return sb.toString();
            } else {
                sb.append(c);
            }
        }
        return sb.toString();
    }
}
```
- **复杂度分析**：设解码后字符串长度为 $S$，输入长度为 $n$。时间复杂度 $O(S + n)$，解码出的每个结果字符最多被构造/拷贝常数层（若极端嵌套如 `2[2[2[a]]]` 则是输出长度与嵌套深度的叠加，总体受限于 $O(S)$ 级别）；空间复杂度 $O(S)$，双栈/递归栈保存各层中间 `StringBuilder` 内容。
- **易错点与边界条件**：
  1. **只处理个位数字**：写成 `curNum = c - '0'` 会在 `"10[a]"` 或 `"100[leetcode]"` 上直接错成 0 倍或 1 倍，必须用 `curNum = curNum * 10 + (c - '0')`。
  2. **拼接顺序写反**：遇到 `']'` 时必须把 `curStr` 重复追加到 `prev` 后面（`prev.append(curStr)`），而不是在 `curStr` 后面追加 `prev`；否则 `"a2[c]"` 会错解成 `"cca"`。
  3. **`curNum` / `curStr` 忘记重置**：遇到 `'['` 后未把 `curStr = new StringBuilder()` 重新实例化（若直接 `setLength(0)` 会把刚压入栈里的同一个对象引用也清空！），或递归法里拼接完忘记 `num = 0`。
- **同类题与大厂变式**：
  - **726. 原子的数量（困难 · 字节/谷歌高频）**：解析化学式如 `"K4(ON(SO3)2)2"` 统计每种原子个数；与本题结构几乎完全一致，只是把字符串栈换成 `Map<String, Integer>` 频次表栈，且倍数字在 `')'` 之后读取。
  - **224. 基本计算器（困难 · 字节极高频）**：带 `+`、`-` 和括号的表达式求值；遇到 `'('` 把当前累计结果 `res` 和符号 `sign` 压栈，遇 `')'` 弹出恢复并累加，思想与本题双栈完全同源。
  - **227. 基本计算器 II（中等）**：无括号但含 `*`、`/` 优先级；单栈存待相加的各项数值，遇到 `*`、`/` 直接和栈顶即时计算后再压回。
  - **385. 迷你语法分析器（中等）**：解析嵌套整数列表 `"[123,[456,[789]]]"`；同样是双套路（栈或递归下降）的经典语法解析题。
- **30 秒面试口述模板**：
  > 「这道题是典型的嵌套结构解析，最稳妥的是用双栈迭代，避免嵌套过深爆栈。我维护一个数字栈存倍数、一个 `StringBuilder` 栈存外层前缀，同时用 `curNum` 和 `curStr` 记录当前层状态。扫描到数字就按十进制累加，遇到左括号就把外层状态压栈并新建当前层，遇到右括号就弹栈把当前层重复拼接到外层前缀后。这样一次线性扫描就能从内向外完成解码，也可以顺带用递归下降写成同样的状态转移。」

---

### 739. 每日温度（中等 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `temperatures`（$1 \le n \le 10^5$，$30 \le T_i \le 100$），返回数组 `answer`，其中 `answer[i]` 表示第 `i` 天之后需要等待多少天才会出现**严格更高**的温度；若之后不再升温则为 `0`。
- **解题思路与洞察**：
  - **朴素暴力**：对每一天 `i` 向后枚举 `j = i + 1 .. n - 1` 直到找到第一个 `T[j] > T[i]`，最坏（单调递减数组）时间复杂度 $O(n^2)$，面对 $10^5$ 数据直接超时。
  - **核心瓶颈**：向右找第一个更大值时，相邻天数重复扫描了大量中间更低温度的区间。
  - **最优洞察（单调递减栈）**：维护一个从栈底到栈顶对应温度**单调不增**的下标栈，栈里存的都是「还没等到升温的日子」。当第 `i` 天到来且 `T[i] > T[stack.peek()]` 时，栈顶这一天终于等到了右侧**第一个**更高温度，立刻弹出并记录 `ans[prev] = i - prev`，循环直到栈空或栈顶温度 $\ge T[i]$，最后把 `i` 压栈等待属于它的升温日。
- **最优解法（Java 17 · 解法一：单调递减栈，面试标准解）**：
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] ans = new int[n];
        // 单调栈存下标：栈底到栈顶温度单调不增
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            // 必须是严格大于 >：温度相等不算更高
            while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {
                int prevDay = stack.pop();
                ans[prevDay] = i - prevDay;
            }
            stack.push(i);
        }
        // 最终留在栈里的下标之后都没有更高温度，ans 默认值本就是 0
        return ans;
    }
}
```
- **追问/进阶解法（Java 17 · 解法二：倒序跳跃法，额外空间 $O(1)$）**：
  - 面试官常追问：「能不能不用栈，在只用返回数组 `ans` 的前提下做到 $O(1)$ 额外空间且依然保持 $O(n)$ 时间？」
  - 思路：从右往左计算 `ans[i]`。比较 `j = i + 1`：若 `T[j] > T[i]` 直接得解；否则如果 `ans[j] == 0`，说明 `j` 右边连比 `T[j]` 大的都没有，更不可能有比 `T[i]` 大的，直接得 `0`；否则说明区间 `(j, j + ans[j])` 全都 $\le T[j] \le T[i]$，直接令 `j += ans[j]` 跳过去！
```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] ans = new int[n];
        for (int i = n - 2; i >= 0; i--) {
            int j = i + 1;
            while (true) {
                if (temperatures[j] > temperatures[i]) {
                    ans[i] = j - i;
                    break;
                } else if (ans[j] == 0) {
                    ans[i] = 0;
                    break;
                }
                // 直接跳过 (j, j + ans[j]) 中所有 <= temperatures[j] 的日子
                j += ans[j];
            }
        }
        return ans;
    }
}
```
- **复杂度分析**：
  - 单调栈：时间复杂度 $O(n)$，每个下标最多入栈和出栈各一次；空间复杂度 $O(n)$，最坏单调递减时全入栈。
  - 倒序跳跃法：时间复杂度均摊 $O(n)$（每条跳跃边 `j -> j + ans[j]` 在整个遍历过程中至多被跳过一次，后续更靠左的元素要么停在 `i`，要么从 `i` 一步跨过 `j`）；除返回数组外额外空间复杂度 $O(1)$。
- **易错点与边界条件**：
  1. **严格大于写成 `>=`**：例如 `[73, 73, 75]`，若写成 `>=` 会把第 0 天错判成等 1 天，实际上相等温度不算升温，必须严格 `>`。
  2. **栈里存了温度值而非下标**：存温度值后根本算不出天数差 `i - prevDay`，且无法定位要填 `ans` 的哪个位置。
  3. **单元素数组（`n == 1`）**：单调栈法入栈一次结束返回 `[0]`；倒序跳跃法循环条件 `i = n - 2 >= 0` 不进入，同样安全返回 `[0]`，切忌把倒序起点错写成 `n - 1` 导致 `j = i + 1` 越界。
- **同类题与大厂变式**：
  - **496. 下一个更大元素 I（简单）**：在无重复数组 `nums2` 中找每个元素右侧第一个更大值，再按 `nums1` 查询；单调递减栈把映射写入 `HashMap` 即可。
  - **503. 下一个更大元素 II（中等 · 美团/阿里常考）**：数组变成**循环数组**；将遍历长度扩成 `2 * n` 并对下标取模 `i % n`，且仅在 `i < n` 时入栈。
  - **901. 股票价格跨度（中等）**：改为流式在线查询「向左连续小于等于今天价格的天数」；单调递减栈存 `{price, span}`，弹出时累加跨度。
  - **42. 接雨水（困难 · 字节必刷）**：单调递减栈找「左右两侧第一个更高的墙」，弹栈时以凹槽底部为基准**按行横向**累加蓄水面积（与双指针按列累加形成双解法）。
- **30 秒面试口述模板**：
  > 「这道题本质是求数组里每个元素右侧第一个严格更大的元素位置，属于最标准的单调栈场景。我维护一个存下标的单调递减栈：遍历到第 `i` 天时，只要今天温度高于栈顶那一天，就说明栈顶找到了答案，弹栈记录下标差 `i - prev`，循环结束后把 `i` 入栈。每个元素至多进出栈一次，时间 $O(n)$、空间 $O(n)$。如果需要省掉栈空间，还可以利用已算出的 `ans` 数组倒序跳跃，做到 $O(1)$ 额外空间。」

---

### 84. 柱状图中最大的矩形（困难 · 面试频率 ★★★）

- **一句话题意**：给定非负整数数组 `heights`（$1 \le n \le 10^5$，$0 \le heights[i] \le 10^4$），表示宽度为 `1` 的相邻柱子高度，求柱状图中能勾勒出的最大矩形面积。
- **解题思路与洞察**：
  - **朴素暴力**：方法一枚举左右边界 `[l, r]` 维护区间最小值，耗时 $O(n^2)$；方法二换个视角——**固定每根柱子 `mid` 的高度 `h = heights[mid]` 作为矩形高**，向左右各扫描找到第一个严格矮于 `h` 的柱子 `left` 和 `right`，宽度为 `right - left - 1`，单次最坏仍需 $O(n)$，总耗时 $O(n^2)$。
  - **核心瓶颈**：视角二把面积问题彻底转化成了「对每根柱子，同时找**左侧第一个更小**与**右侧第一个更小**的下标」，正是单调栈的主场！
  - **最优洞察（单调递增栈 + 左右哨兵 `0`）**：维护一个从栈底到栈顶高度**单调不减**的下标栈。当遇到更矮的柱子 `i`（`heights[i] < heights[stack.peek()]`）时，栈顶柱子 `mid` 立刻被「右侧第一个更矮柱子 `i`」截断；而 `mid` 弹栈后暴露出的**新栈顶**恰好就是它左侧最近的矮柱 `left`！一次弹栈同时拿齐左右边界，面积即 `heights[mid] * (i - left - 1)`。在数组首尾各加一个高度为 `0` 的哨兵，左哨兵让栈永不为空，右哨兵逼迫所有柱子全部弹栈结算，代码极其优雅。
- **最优解法（Java 17 · 解法一：单调递增栈 + 左右哨兵 `0`，面试首选）**：
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        // 前后各加一个高度为 0 的哨兵，自动初始化为 0
        int[] padded = new int[n + 2];
        System.arraycopy(heights, 0, padded, 1, n);

        Deque<Integer> stack = new ArrayDeque<>(n + 2);
        stack.push(0); // 左哨兵预先入栈，保证循环内 stack.peek() 永不为空
        int maxArea = 0;

        for (int i = 1; i < padded.length; i++) {
            // 严格小于时弹栈结算，同时保证左哨兵 0 永远不会被右哨兵 0 弹出
            while (padded[i] < padded[stack.peek()]) {
                int h = padded[stack.pop()];
                int left = stack.peek();
                int width = i - left - 1;
                maxArea = Math.max(maxArea, h * width);
            }
            stack.push(i);
        }
        return maxArea;
    }
}
```
- **追问/进阶解法（Java 17 · 解法二：零拷贝虚拟哨兵，避免额外 $O(n)$ 数组拷贝）**：
  - 面试官可能追问：「原数组很大时不想拷贝出一个新数组 `padded`，怎么改？」——循环多走一步到 `i == n` 令虚拟高度 `curH = 0`，弹栈后若栈空则令左边界 `left = -1`。
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        Deque<Integer> stack = new ArrayDeque<>(n);
        int maxArea = 0;

        // i == n 时充当虚拟右哨兵，高度为 0，强制清空栈内所有柱子
        for (int i = 0; i <= n; i++) {
            int curH = (i == n) ? 0 : heights[i];
            while (!stack.isEmpty() && curH < heights[stack.peek()]) {
                int h = heights[stack.pop()];
                // 若弹空则说明左侧没有更矮柱子，左边界视为虚拟下标 -1
                int left = stack.isEmpty() ? -1 : stack.peek();
                int width = i - left - 1;
                maxArea = Math.max(maxArea, h * width);
            }
            stack.push(i);
        }
        return maxArea;
    }
}
```
- **复杂度分析**：时间复杂度 $O(n)$，每根柱子最多入栈一次、出栈结算一次；空间复杂度 $O(n)$，单调栈最坏（严格递增柱状图）存储全部下标（哨兵数组法额外多一次 $O(n)$ 数组拷贝，零拷贝法省去数组拷贝但栈仍为 $O(n)$）。
- **易错点与边界条件**：
  1. **相等高度柱子的正确性疑惑与 `<` vs `<=` 陷阱**：例如 `[2, 2]`，用严格 `<` 时第二个 `2` 弹出算得宽度 1（偏小），但紧接着第一个 `2` 弹出时左边界是 `0`、右边界是 `3`，算得完整宽度 `2`，因此**最左侧的等高柱子一定能拿到完整最大宽度**，最终 `maxArea` 绝对正确！更关键的是，哨兵法如果误写成 `<=`，当 `i` 走到右哨兵 `0` 时 `0 <= 0` 会把左哨兵 `0` 弹出，紧接着 `stack.peek()` 直接空指针崩溃。
  2. **忘记右哨兵导致递增数组漏算**：比如 `[1, 2, 3, 4]` 全程没有触发 `while` 弹栈，如果没有末尾 `0` 哨兵强制清算，循环结束直接返回 `0`！
  3. **宽度公式差 1（Off-by-one）**：`left` 和 `i` 分别是左右第一个更矮柱子，矩形本身不包含这两端，因此宽度是开区间 `(left, i)` 的元素个数 `i - left - 1`，而不是 `i - left`。本题最大面积 $10^5 \times 10^4 = 10^9$，不会超出 `int` 上限，但若题目把高度上限放宽到 $10^9$ 则需用 `long`。
- **同类题与大厂变式**：
  - **85. 最大矩形（困难 · 字节/阿里高频）**：在 `0/1` 二维矩阵中求全 `1` 的最大矩形面积；逐行累加每个位置向上的连续 `1` 高度 `heights[j]`，每一行直接调用本题 84 的单调栈函数即可，总时间 $O(mn)$。
  - **907. 子数组的最小值之和（中等 · 字节极高频）**：求所有连续子数组最小值之和；同样用单调递增栈找每个元素作为最小值的左右扩张边界，贡献为 `arr[mid] * (mid - left) * (right - mid)`——**注意去重**：为了防止相同最小值被重复计入，一侧必须用严格 `<`，另一侧用非严格 `<=`！
  - **1856. 子数组最小乘积的最大值（中等）**：求「子数组最小值 × 子数组和」的最大值；84 题的直接套壳，把宽度乘高度替换成前缀和区间和乘高度，注意全程用 `long` 再取模。
  - **42. 接雨水（困难）**：与 84 并称单调栈双壁——84 是「单调递增栈找左右更矮柱子」围矩形，42 是「单调递减栈找左右更高墙」蓄雨水。
- **30 秒面试口述模板**：
  > 「这道题的切入点是换个视角：枚举每根柱子作为矩形的最终高度，那么它能向右和向左扩张的极限就是左右两边第一个严格更矮的柱子。为了 $O(n)$ 一次找出左右边界，我维护一个单调递增的下标栈，并在数组首尾加两个高度为 0 的哨兵。每当新柱子严格矮于栈顶时，栈顶柱子的右边界就是当前下标 `i`，弹栈后的新栈顶就是左边界，直接算出宽度 `i - left - 1` 更新最大面积。首尾哨兵分别解决了判空和末尾清算，整体时间和空间都是 $O(n)$。」

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 20 | 有效的括号 | 配对消去栈 | 奇数长度先剪枝，遇左压对应右，结尾必须栈空 | P1（热身必过） |
| 155 | 最小栈 | 同步辅助栈 / 单栈差值法 | 辅助栈同步记前缀最小；差值法存 `val - min` 且全程用 `long` | P0（高频设计题） |
| 394 | 字符串解码 | 双栈上下文 / 递归下降 | 遇 `[` 压倍数与前缀并重置，遇 `]` 弹栈重复拼回外层 | P0（高频工程模拟） |
| 739 | 每日温度 | 单调递减栈 / 倒序跳跃 | 栈存下标，遇严格更大温度就弹栈算下标差 `i - prev` | P0（单调栈母题） |
| 84 | 柱状图中最大的矩形 | 单调递增栈 + 左右哨兵 `0` | 固定柱高找左右最近更矮，严用 `<` 防弹空左哨兵，宽 `i - left - 1` | P0（困难压轴必背） |
