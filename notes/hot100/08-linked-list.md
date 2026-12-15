# 08. 链表专题（Hot100 共 14 题 · Java 17 版）

> **大厂面试定位**：链表是字节、阿里、美团、腾讯 **Java 后端日常实习手撕代码最高频** 的专题之一。链表题不考偏门算法，专考 **指针操作基本功、边界防御意识（空链/单节点/断链成环）以及工程化数据结构设计（如 LRU）**。本专题 14 题几乎覆盖了 95% 的面试原题与组合变式，务必做到 **默写无 Bug、一遍过用例**。

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

链表不支持 $O(1)$ 随机下标访问，但支持 **$O(1)$ 原地修改指向**。几乎所有链表题都是三大原子动作的组合：
1. **定位节点**：快慢指针（找中点、判环、找入环口）、固定间距双指针（倒数第 $N$ 个、相交对齐）。
2. **安全改链**：引入虚拟头节点（`dummy`）统一头节点逻辑，改 `next` 前先暂存后继防断链，拆链后及时把新尾置 `null` 防成环。
3. **分治与结构复合**：有序合并（归并排序、多路最小堆）、辅助映射（`HashMap` + 双向链表实现 $O(1)$ 定位与淘汰）。

| 题目特征 / 面试信号 | 首选解题套路 | 核心技巧要点 | 代表题号 |
| :--- | :--- | :--- | :--- |
| 头节点可能被删除、交换、翻转或动态生成 | **虚拟头节点（Dummy Node）** | `dummy.next = head`，最终返回 `dummy.next`，彻底消灭头节点特判 | 21, 2, 19, 24, 25, 148 |
| 找中点、判环、找环入口、前后半段对比 | **快慢指针（Floyd 判圈）** | `fast` 走 2 步、`slow` 走 1 步；注意 `fast = head` 与 `fast = head.next` 的奇偶落点差异 | 234, 141, 142, 148 |
| 找倒数第 $N$ 个节点、两链对齐找交点 | **双指针间距/交叉补偿** | 快指针先走 $N$ 步，或走完己链换走对方链抵消长度差 | 160, 19 |
| 整链反转、两两交换、每 $K$ 个一组翻转 | **三指针迭代反转 / 区间断链重接** | `prev/curr/next` 局部反转；分组翻转靠 `pre/start/end/next` 四指针定界 | 206, 234, 24, 25 |
| 单链排序（要求 $O(n \log n)$） | **链表归并排序** | 快慢找中点断链 + 递归/自底向上步长翻倍归并 | 148 |
| $K$ 条有序链表合并、多路外部归并 | **最小堆 / 分治二路归并** | 堆大小恒为 $\le k$，弹一个推一个；或两两配对分治合并 | 21, 23 |
| 节点含随机指针深拷贝 | **HashMap 映射 / 原地交错拆分** | `A -> A' -> B -> B'` 交错挂接省去哈希表，拆链必须复原原链表 | 138 |
| 要求 $O(1)$ 查询、插入、更新顺序与淘汰 | **HashMap + 哨兵双向链表** | Map 管 $O(1)$ 寻址，双向链表管 $O(1)$ 挪位与尾淘汰，节点必须存 `key` | 146 |

---

### 1.2 通用 Java 17 代码模板（可直接背诵）

> **力扣默认单链表节点定义**（提交时无需重复定义，但白板手撕时需自己写出）：
> ```java
> class ListNode {
>     int val;
>     ListNode next;
>     ListNode() {}
>     ListNode(int val) { this.val = val; }
>     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
> }
> ```

#### 模板 1：迭代反转整条链表（206 / 234 / 25 底层算子）

```java
private ListNode reverse(ListNode head) {
    ListNode prev = null;
    ListNode curr = head;
    while (curr != null) {
        ListNode next = curr.next; // 1. 暂存后继，防止断链
        curr.next = prev;          // 2. 反转指向
        prev = curr;               // 3. prev 后移
        curr = next;               // 4. curr 后移
    }
    return prev; // 新头节点
}
```

#### 模板 2：快慢指针找中点（区分上中点 vs 下中点）

```java
// 场景 A：找【左中点 / 上中点】（用于 234 回文、148 归并切半，保证 2 节点时停在第 1 个节点，避免死循环）
// 偶数长度 [1,2,3,4] -> 返回 2；奇数长度 [1,2,3] -> 返回 2
private ListNode findLeftMid(ListNode head) {
    if (head == null) return null;
    ListNode slow = head;
    ListNode fast = head.next; // 等价于 fast=head 且条件为 fast.next!=null && fast.next.next!=null
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}

// 场景 B：找【右中点 / 下中点】（用于 876 链表的中间结点）
// 偶数长度 [1,2,3,4] -> 返回 3；奇数长度 [1,2,3] -> 返回 2
private ListNode findRightMid(ListNode head) {
    ListNode slow = head;
    ListNode fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

#### 模板 3：有序链表二路归并（21 / 148 / 23 底层算子）

```java
private ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            curr.next = l1;
            l1 = l1.next;
        } else {
            curr.next = l2;
            l2 = l2.next;
        }
        curr = curr.next;
    }
    curr.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

#### 模板 4：带头尾哨兵的双向链表骨架（146 LRU / 460 LFU 底层算子）

```java
static class DNode {
    int key, val;
    DNode prev, next;
    DNode() {}
    DNode(int key, int val) { this.key = key; this.val = val; }
}

// 初始化哨兵：head.next = tail; tail.prev = head;
// 插入到头部（注意顺序：先连新节点两端，再改旧首节点 prev，最后改 head.next）
private void addToHead(DNode head, DNode node) {
    node.prev = head;
    node.next = head.next;
    head.next.prev = node;
    head.next = node;
}

// O(1) 摘除任意非哨兵节点（无需判空！）
private void removeNode(DNode node) {
    node.prev.next = node.next;
    node.next.prev = node.prev;
    node.prev = null;
    node.next = null;
}
```

---

### 1.3 本专题高频踩坑清单

1. **断链与成环（死循环 / MLE / TLE 首号杀手）**：修改 `curr.next` 前忘记保存 `next` 导致后半段丢失；或递归反转（206）漏写 `head.next = null`、归并排序（148）切半漏写 `slow.next = null`，直接导致链表成环或无限递归 `StackOverflowError`。
2. **头节点处理失误**：在会改变头节点的题（19、24、25、148）中未用 `dummy` 节点，或者用了 `dummy` 却在结尾手滑 `return head;`（此时 `head` 可能已被删除或沉到了链尾），务必固定习惯 **`return dummy.next;`**。
3. **快慢指针起点与判空顺序搞混**：
   - 循环条件必须是 `fast != null && fast.next != null`，颠倒顺序必抛 `NullPointerException`。
   - **142 找入环口** 必须 `slow = head; fast = head;` 同起点，否则 $F = 2S$ 推导失效。
   - **148 归并切半** 必须让 2 节点链表切成 `1 + 1`（用 `fast = head.next`），否则切成 `2 + 0` 必栈溢出。
4. **极端退化输入未覆盖**：空链表 `head == null`、单节点 `head.next == null`、两节点链表、`lists = []` 或 `lists = [null]`（`new PriorityQueue<>(0, ...)` 会抛 `IllegalArgumentException`）、LRU 的 `capacity = 1` 以及重复 `put` 已有 `key`。
5. **原地操作后忘记恢复原链表结构**：234 回文链表反转后半段后提前 `return false` 漏掉复原，或 138 原地交错拆分时漏掉还原 `curr.next`，不仅可能不通过判题机校验，在真实后端多线程读场景下更会引发灾难性数据破坏。

---

## 二、逐题精讲（共 14 题）

### 160. 相交链表（简单 · 面试频率 ★★★）

- **一句话题意**：给定两个无环单链表的头节点 `headA` 和 `headB`，找出并返回它们相交的起始节点（按节点引用地址相同判定）；若不相交返回 `null`，要求不破坏链表结构且尽量做到 $O(m + n)$ 时间、$O(1)$ 空间。
- **解题思路与洞察**：
  1. **朴素思路**：遍历 `headA` 把所有节点存入 `HashSet`，再遍历 `headB` 找第一个存在于集合中的节点，时间 $O(m + n)$，但空间需要 $O(m)$。
  2. **瓶颈在哪里**：空间花在了“记住走过的节点”，本质原因是两条链交点之前的非公共段长度 $a$ 和 $b$ 不同，同步向后走无法同时抵达交点。
  3. **消除长度差的最优洞察**：让指针 `pA` 走完 A 链后立刻切到 B 链头继续走，指针 `pB` 走完 B 链后立刻切到 A 链头继续走。设公共段长度为 $c$：
     - **若相交**：`pA` 走 $a + c + b$ 步，`pB` 走 $b + c + a$ 步，二者**必然在交点处精确相遇**。
     - **若不相交**（$c = 0$）：`pA` 走 $m + n$ 步、`pB` 走 $n + m$ 步后**同时变为 `null`**，循环自然终止并返回 `null`。
- **最优解法（Java 17）**：
```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        if (headA == null || headB == null) {
            return null;
        }
        ListNode pA = headA;
        ListNode pB = headB;
        // 相交时在交点相遇；不相交时在走完 m + n 步后同时为 null 退出
        while (pA != pB) {
            pA = (pA == null) ? headB : pA.next;
            pB = (pB == null) ? headA : pB.next;
        }
        return pA;
    }
}
```
  - **追问/进阶思路（长度差对齐法 & 带环扩展）**：
    - **长度差对齐法**：先分别遍历求得 `lenA` 和 `lenB`（顺便比较尾节点是否相同，若尾节点不同可直接判不相交），让长链先走 `|lenA - lenB|` 步，再同步前进找第一个相同引用节点。同样 $O(m+n)$ 时间、$O(1)$ 空间。
    - **大厂高频追问——“如果两个链表本身可能带环，怎么判相交？”**：先用 142 题分别求入环点 `loop1`、`loop2`：
      1. 都无环：直接套用本题；
      2. 一个有环一个无环：不可能相交（单链表每个节点只有一个 `next`）；
      3. 都有环：若 `loop1 == loop2`，交点在入环前或就在入环点，把 `loop1` 当终点退化为无环相交；若 `loop1 != loop2`，从 `loop1.next` 绕环一圈看能否碰到 `loop2`，碰到则相交（返回 `loop1` 或 `loop2` 均可），否则不相交。
- **复杂度分析**：时间复杂度 $O(m + n)$，每个指针最多遍历两条链表各一次；空间复杂度 $O(1)$，只使用两个指针变量。
- **易错点与边界条件**：
  1. **切链条件写成 `pA.next == null` 会死循环**：当两条不相交链表长度不同时，若在 `pA.next == null` 时就跳过 `null` 直接切向另一链头，则 `pA` 与 `pB` 永远无法同时等于 `null`，陷入无限循环；必须在 `pA == null` 时切链，把末尾 `null` 当作一个共享哨兵节点。
  2. **误比值而非比地址**：条件必须是引用比较 `pA != pB`，绝对不能写 `pA.val != pB.val`，不同节点完全可以有相同数值。
  3. **空链表与首节点即相交**：任一链为 `null` 时需返回 `null`；若 `headA == headB`，`while (pA != pB)` 不执行直接返回 `headA`，天然兼容。
- **同类题与大厂变式**：
  - **1650. 二叉树的最近公共祖先 III**：节点带 `parent` 指针，向上回溯到根的路径就是两条单链表，与本题 **100% 同构**，用双指针交叉走完即得 LCA。
  - **142. 环形链表 II**：把本题两个链表尾部相接（A 尾连 B 头），求交点即退化为找入环点，二者在数学结构上相通。
  - **大厂变式（两个可能有环单链表求第一个相交节点）**：在 142 + 160 的基础上分类讨论，是字节/腾讯一面进阶题。
- **30 秒面试口述模板**：
  > “这题暴力用 `HashSet` 记录一条链节点需要 $O(m)$ 额外空间，要做到 $O(1)$ 空间，核心是消除两条链交点之前的长度差。我用双指针 `pA` 和 `pB` 分别从 `headA`、`headB` 出发，谁走到 `null` 就切到另一条链的头继续走。这样两条路线总长都是 $a + b + c$，如果相交一定在交点相遇；如果不相交，走完 $m + n$ 步后会同时变成 `null` 退出循环。时间 $O(m+n)$，空间 $O(1)$。”

---

### 206. 反转链表（简单 · 面试频率 ★★★）

- **一句话题意**：给定单链表头节点 `head`，将整条链表原地反转，返回反转后的新头节点。
- **解题思路与洞察**：
  1. **朴素思路**：把节点装进栈或数组再倒序重连，时间 $O(n)$、空间 $O(n)$，在面试中不合格。
  2. **最优迭代洞察**：反转本质是把每个节点的 `next` 从指向后继改为指向前驱。由于改写 `curr.next = prev` 会立刻覆盖原本通往后面的唯一通道，所以每一步只需多用一个临时变量 `next` 提前存好后继，然后三指针 `prev`、`curr`、`next` 同步右移即可，全程原地 $O(1)$ 空间。
  3. **递归视角洞察**：把 `reverseList(head.next)` 当成黑盒，它负责把 `head` 后面的整条子链反转好并返回最终新头 `newHead`；回溯到当前层时，`head.next` 恰好成了已反转子链的尾节点，只需执行 `head.next.next = head` 让它指回自己，并立刻置 `head.next = null` 断开旧指向。
- **最优解法（Java 17 · 迭代版）**：
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode next = curr.next; // 1. 暂存后继节点，防止断链
            curr.next = prev;          // 2. 反转当前节点指针
            prev = curr;               // 3. prev 前移
            curr = next;               // 4. curr 前移
        }
        // 循环结束时 curr == null，prev 恰好指向原链尾（新链头）
        return prev;
    }
}
```
- **追问/进阶解法（Java 17 · 递归版，面试高频追问手写）**：
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        // 递归出口：空链表或只剩最后一个节点，直接返回作为反转后的新头
        if (head == null || head.next == null) {
            return head;
        }
        // 递：反转 head 之后的子链表，newHead 始终是原链表的尾节点
        ListNode newHead = reverseList(head.next);
        // 归：让原后继节点反向指向自己，并断开原正向连接防止成环
        head.next.next = head;
        head.next = null;
        return newHead;
    }
}
```
- **复杂度分析**：迭代版时间 $O(n)$、空间 $O(1)$；递归版时间 $O(n)$、空间 $O(n)$（递归调用栈深度为链表长度 $n$，超长链表存在栈溢出风险）。
- **易错点与边界条件**：
  1. **递归版漏写 `head.next = null`**：原头节点和第二个节点之间会形成双向 2 节点环（`n1 <-> n2`），遍历打印结果时直接死循环。
  2. **迭代版顺序写反**：必须先保存 `next = curr.next` 再改 `curr.next = prev`，且 `prev = curr` 必须在 `curr = next` 之前。
  3. **空链表与单节点**：迭代版在 `head == null` 时不进循环返回 `null`，单节点反转后 `head.next = null` 返回 `head`；递归版必须同时判 `head == null || head.next == null`，少判 `head == null` 会空指针。
- **同类题与大厂变式**：
  - **92. 反转链表 II**：只反转第 `left` 到 `right` 区间——在 `left - 1` 处定界，用头插法一趟穿针引线或截断复用本题。
  - **25. K 个一组翻转链表**：以 $K$ 为粒度循环调用本题，外加 `pre/start/end/next` 四指针维护组间衔接。
  - **234. 回文链表**：找到中点后调用本题反转后半段，再双指针比对并复原。
- **30 秒面试口述模板**：
  > “反转链表我优先写 $O(1)$ 空间的迭代法：维护 `prev` 和 `curr` 两个指针，初始分别指向 `null` 和 `head`，每轮循环先用 `next` 暂存 `curr.next` 防止断链，再把 `curr.next` 指向 `prev`，随后两指针同步右移，最后返回 `prev`。如果需要递归版本，也可以后序回溯做 `head.next.next = head` 再把 `head.next` 置空防成环，只是递归会多消耗 $O(n)$ 栈空间。”

---

### 234. 回文链表（简单 · 面试频率 ★★）

- **一句话题意**：给定单链表头节点 `head`，判断该链表是否为回文结构（正序与倒序节点值序列完全相同），进阶要求 $O(n)$ 时间、$O(1)$ 空间。
- **解题思路与洞察**：
  1. **朴素思路**：遍历链表把节点值拷贝进 `ArrayList`，再用左右双指针向中间夹逼比对，时间 $O(n)$，空间 $O(n)$。
  2. **为什么能压到 $O(1)$ 空间**：单链表不能从尾向前遍历，但如果我们只**原地反转后半段链表**，就能用两个指针分别从表头和反转后的后半段表头同时向后走，逐节点比对数值。
  3. **关键工程细节（复原链表）**：反转操作会破坏调用方传入的链表，面试官通常会明确要求“不能改变输入链表”，因此比对结束后必须**再次反转后半段接回前半段尾部**，且中途发现不相等时**不能提前 `return false`**，必须记录布尔结果、走完复原流程后再返回。
- **最优解法（Java 17 · 找中点 + 反转后半 + 复原）**：
```java
class Solution {
    public boolean isPalindrome(ListNode head) {
        if (head == null || head.next == null) {
            return true;
        }
        // 1. 快慢指针找到前半段尾节点（奇数长度时包含正中间节点）
        ListNode firstHalfEnd = endOfFirstHalf(head);
        // 2. 原地反转后半段链表
        ListNode secondHalfStart = reverseList(firstHalfEnd.next);

        // 3. 双指针比对前后两半（不能中途 return，否则跳过复原步骤）
        ListNode p1 = head;
        ListNode p2 = secondHalfStart;
        boolean result = true;
        while (p2 != null) {
            if (p1.val != p2.val) {
                result = false;
                break;
            }
            p1 = p1.next;
            p2 = p2.next;
        }

        // 4. 复原后半段链表，保证不破坏入参结构
        firstHalfEnd.next = reverseList(secondHalfStart);
        return result;
    }

    private ListNode endOfFirstHalf(ListNode head) {
        ListNode fast = head;
        ListNode slow = head;
        // 偶数 [1,2,2,1] -> slow 停在第 2 个节点；奇数 [1,2,3,2,1] -> slow 停在 3
        while (fast.next != null && fast.next.next != null) {
            fast = fast.next.next;
            slow = slow.next;
        }
        return slow;
    }

    private ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        return prev;
    }
}
```
  - **追问/进阶要点（并发场景取舍）**：
    - 面试官常追问：“你这个 $O(1)$ 解法在多线程环境下安全吗？”
    - 标准回答：**不安全**。原地反转期间链表结构暂时被修改，如果其他线程并发读取同一条链表会读到断裂或倒序数据；在并发读场景下要么加锁阻塞读（性能差），要么放弃 $O(1)$ 空间改用 $O(n)$ 拷贝到数组比对。能主动点出这个工程 Trade-off 非常加分。
- **复杂度分析**：时间复杂度 $O(n)$，找中点、反转、比对、复原均只扫描半条链表，合计常数遍；空间复杂度 $O(1)$，全部指针原地操作。
- **易错点与边界条件**：
  1. **比对循环的终止条件必须是 `p2 != null`**：奇数长度时前半段（含中间节点）比后半段多 1 个节点，且我们没有刻意断开 `firstHalfEnd.next`（反转后原后半段首节点即成了尾节点，其 `next` 为 `null`），以较短的后半段 `p2` 为准刚好比完所有对称位。
  2. **发现不匹配直接 `return false` 导致未复原**：一定要先 `result = false; break;`，在循环外统一执行 `firstHalfEnd.next = reverseList(secondHalfStart);`。
  3. **单节点与两节点退化**：单节点 `head.next == null` 提前返回 `true`；两节点 `[1, 2]` 时 `endOfFirstHalf` 停在第 1 个节点，`secondHalfStart` 是第 2 个节点，比对 1 次且正常复原。
- **同类题与大厂变式**：
  - **143. 重排链表**（字节/美团极高频）：把 $L_0 \to L_1 \to \dots \to L_n$ 重排为 $L_0 \to L_n \to L_1 \to L_{n-1} \dots$——与本题前两步完全相同（找中点 + 断链 + 反转后半），第三步改为交替穿插合并。
  - **2130. 链表最大孪生和**：偶数长度链表求首尾对称节点和的最大值——找中点 + 反转后半 + 双指针同步求和，套路与本题一模一样。
  - **876. 链表的中间结点**：单纯考察快慢指针找中点的奇偶落点选择。
- **30 秒面试口述模板**：
  > “要做到 $O(1)$ 空间判断回文链表，我分四步走：先用快慢指针找到前半段的尾节点，然后原地反转后半段链表，接着用双指针分别从头和后半段新头同步比对节点值，最后无论结果真假，再把后半段反转回来复原原链表。整体时间 $O(n)$、空间 $O(1)$；顺便提一句，如果在高并发读场景下不允许修改共享链表，实际工程里还是会权衡改用 $O(n)$ 拷贝数组。”

---

### 141. 环形链表（简单 · 面试频率 ★★★）

- **一句话题意**：给定单链表头节点 `head`，判断链表中是否存在环（某个节点的 `next` 指向前面出现过的节点），返回 `true` 或 `false`。
- **解题思路与洞察**：
  1. **朴素思路**：遍历链表并把每个节点放进 `HashSet`，遇到已存在节点就说明有环，时间 $O(n)$，空间 $O(n)$。
  2. **最优洞察（Floyd 判圈算法 / 龟兔赛跑）**：设慢指针 `slow` 每次走 1 步、快指针 `fast` 每次走 2 步，同时从 `head` 出发。
     - 若无环：`fast` 会率先抵达 `null`，循环结束返回 `false`。
     - 若有环：当 `slow` 进入环后，两指针都在环内循环，`fast` 相对 `slow` 每步净追近 **1 步**，距离每次严格减 1，绝对不可能越过 `slow`，因此慢指针走不到一圈二者必然重合。
- **最优解法（Java 17）**：
```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        if (head == null || head.next == null) {
            return false;
        }
        ListNode slow = head;
        ListNode fast = head;
        // 必须先判 fast != null 再判 fast.next != null，确保 fast.next.next 安全
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                return true;
            }
        }
        return false;
    }
}
```
  - **追问/进阶要点（面试官必问：“为什么步长选 2 和 1，选 3 和 1 行不行？”）**：
    - **结论**：若两指针都从 `head` 同时出发，步长选 3 和 1 **也能相遇**，但工程和算法上都更差。
    - **数学原因**：设入环前长度为 $a$、环长为 $L$。当 `slow` 刚到入环口时，`fast` 已多走 $2a$ 步（距离差为偶数），之后每步相对速度为 2，同余方程 $2a + 2k \equiv 0 \pmod L$ 恒有解（因为 $\gcd(2, L)$ 必整除 $2a$）。
    - **为什么仍坚决选 2 和 1**：① 步长 3 每次迭代需判空三次（`fast`、`fast.next`、`fast.next.next`）；② 环内可能多绕几圈才相遇；③ 若初始两指针错开 1 步（如 `fast = head.next`），偶数环下奇数初始距 + 偶数速度差会**永远错开死循环**；④ 2 和 1 的步长才能直接衔接 142 题的简洁入环点推导公式。
- **复杂度分析**：时间复杂度 $O(n)$（无环时走 $n/2$ 步；有环时 `slow` 进环前走 $a$ 步，进环后最多走 $L - 1$ 步必相遇，总计 $\le n$ 步）；空间复杂度 $O(1)$。
- **易错点与边界条件**：
  1. **先判相遇再移动指针**：如果一开始 `slow = head; fast = head;`，在 `while` 内必须**先移动再比较 `if (slow == fast)`**，否则第一轮还没走就误判有环。
  2. **`while` 判空条件遗漏或顺序写反**：写成 `fast.next != null && fast != null` 当 `fast` 为 `null` 时立刻 `NullPointerException`；只写 `fast.next != null` 也会在偶数无环链最后一步崩掉。
  3. **单节点自环 vs 单节点无环**：`head.next == head` 时首行 `head.next == null` 为假，进入循环第一步 `slow == fast == head` 正确返回 `true`；单节点无环则在首行直接返回 `false`。
- **同类题与大厂变式**：
  - **142. 环形链表 II**：不仅判环，还要返回入环的第一个节点——在相遇后再引入从 `head` 出发的同速指针。
  - **202. 快乐数**：把“各位数字平方和”映射看成隐式单链表的 `next` 指针，判是否会陷入不包含 1 的死循环，直接套用 Floyd 判圈做到 $O(1)$ 空间。
  - **287. 寻找重复数**：将长度 $n + 1$、值域 $[1, n]$ 的数组看作 `i -> nums[i]` 的静态链表，找重复数完全等价于找环入口。
- **30 秒面试口述模板**：
  > “判断链表有没有环，最优是 Floyd 快慢指针：`slow` 每次走 1 步、`fast` 每次走 2 步，都从 `head` 出发。如果没有环，`fast` 会先碰到 `null`；如果有环，进环后 `fast` 相对 `slow` 每步缩短 1 的距离，不会跳过，慢指针走不到一圈就会相遇。时间 $O(n)$，空间 $O(1)$。”

---

### 142. 环形链表 II（中等 · 面试频率 ★★★）

- **一句话题意**：给定单链表头节点 `head`，若存在环则返回链表开始入环的第一个节点；若无环则返回 `null`，要求 $O(1)$ 空间且不修改链表。
- **解题思路与洞察（Floyd 数学推导，面试官几乎 100% 追问证明！）**：
  1. **直观建模**：设表头到入环口距离为 $a$，入环口顺时针到首次相遇点距离为 $b$，相遇点继续顺时针回到入环口距离为 $c$，环周长 $L = b + c$。

```mermaid
flowchart LR
    H["head (起点)"] -->|"距离 a"| E["entry (入环口)"]
    E -->|"顺时针距离 b"| M["meet (首次相遇点)"]
    M -->|"顺时针距离 c"| E
```

  2. **为什么慢指针在环内绝不会走满一圈？** 当 `slow` 刚抵达入环口时，`fast` 已在环内，两者顺时针距离 $d < L$；由于相对速度为 1，最多再走 $d < L$ 步必相遇，故 `slow` 走过的总距离就是 $S = a + b$。
  3. **核心等式推导**：首次相遇时，快指针走了慢指针的两倍路程，同时比慢指针在环里多绕了 $n$ 圈（$n \ge 1$）：
     $$F = 2S \implies a + b + nL = 2(a + b) \implies a = nL - b = (n - 1)L + (L - b) = (n - 1)L + c$$
  4. **结论落地**：这个等式说明——**从表头走到入环口的距离 $a$，恰好等于从相遇点绕环 $(n - 1)$ 圈再走 $c$ 步回到入环口的距离**！因此首次相遇后，派一个新指针 `ptr` 从 `head` 出发，与 `slow` 每次各走 1 步，二者**首次重合的节点就是入环口**。
- **最优解法（Java 17）**：
```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        // 阶段一：Floyd 快慢指针寻找首次相遇点
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                // 阶段二：ptr 从 head 出发，与 slow 同速前进，由 a = (n-1)L + c 必在入环口相遇
                ListNode ptr = head;
                while (ptr != slow) {
                    ptr = ptr.next;
                    slow = slow.next;
                }
                return ptr;
            }
        }
        return null;
    }
}
```
- **复杂度分析**：时间复杂度 $O(n)$，阶段一慢指针最多走 $a + L$ 步，阶段二 `ptr` 严格走 $a$ 步，总计不超过 $2n$ 步；空间复杂度 $O(1)$。
- **易错点与边界条件**：
  1. **快慢指针起始位置错位**：若模仿某些写法把 `fast` 初始化为 `head.next`，则 $F = 2S$ 的关系被破坏（变成差 1 步），阶段二从 `head` 出发会差一位永远对不上！两指针**必须同时从 `head` 出发**。
  2. **整条链表就是一个大环（$a = 0$，入环口即 `head`）**：此时阶段一首次相遇就在 `head`，阶段二 `ptr = head` 直接满足 `ptr == slow`，循环 0 次立即返回 `head`，逻辑严密。
  3. **单节点自环与无环退化**：单节点自环时第一步 `slow == fast == head`，返回 `head`；无环时 `while` 退出直接返回 `null`。
- **同类题与大厂变式**：
  - **287. 寻找重复数**（Hot100 原题，大厂极高频）：数组长度 $n + 1$、元素在 $[1, n]$，把 `idx -> nums[idx]` 当成链表指针，重复值就是多个前驱指向的入环口，直接照搬本题代码。
  - **160. 相交链表**：把本题的入环口断开，其实就变成了两条链找第一个公共节点。
  - **大厂追问（求环的长度 $L$）**：在阶段一相遇后，固定 `fast` 不动，让 `slow` 单步绕环计数直到再次等于 `fast`，步数即环长 $L$。
- **30 秒面试口述模板**：
  > “这题分两阶段：第一阶段用快慢指针从 `head` 同起点出发找首次相遇点，如果快指针先到 `null` 就无环。第二阶段相遇后，新开一个指针 `ptr` 从 `head` 出发，和 `slow` 每次各走 1 步，它们再次相遇的位置就是入环口。原理是设环前长为 $a$、入环到相遇为 $b$、余环为 $c$，由 $2(a+b)=a+b+n(b+c)$ 化简得 $a=(n-1)L+c$，所以两边同速走必定恰好在入环口汇合。时间 $O(n)$，空间 $O(1)$。”

---

### 21. 合并两个有序链表（简单 · 面试频率 ★★★）

- **一句话题意**：将两个升序单链表 `list1` 和 `list2` 合并为一个新的升序单链表，新链表应通过拼接给定的两个链表的所有节点组成。
- **解题思路与洞察**：
  1. **朴素思路**：把所有节点值收集到数组排序后重新建链表，时间 $O((m+n)\log(m+n))$、空间 $O(m+n)$，完全浪费了输入原本有序的性质。
  2. **最优迭代洞察（归并排序的 Merge 步骤）**：两条链本身有序，每次全局最小元素只可能在 `list1` 或 `list2` 的当前表头产生。引入虚拟头节点 `dummy` 与游标 `curr`，每次比较 `list1.val` 与 `list2.val`，把较小节点直接挂到 `curr.next` 上并推进对应指针；当任意一条链耗尽时，另一条链的剩余部分天然有序，**只需一步 `curr.next = ...` 整体接入**，连循环都省了。
  3. **递归视角洞察**：问题天然具备子结构——谁的头节点小，谁就是最终结果的新头，它的 `next` 指向“去掉自己后剩余两条链的合并结果”。
- **最优解法（Java 17 · 迭代版，空间 $O(1)$）**：
```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(-1);
        ListNode curr = dummy;

        while (list1 != null && list2 != null) {
            // 使用 <= 保证相同元素优先取 list1，满足排序稳定性
            if (list1.val <= list2.val) {
                curr.next = list1;
                list1 = list1.next;
            } else {
                curr.next = list2;
                list2 = list2.next;
            }
            curr = curr.next;
        }
        // 直接接上未遍历完的那条剩余链表
        curr.next = (list1 != null) ? list1 : list2;
        return dummy.next;
    }
}
```
- **追问/进阶解法（Java 17 · 递归版）**：
```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        if (list1 == null) return list2;
        if (list2 == null) return list1;

        if (list1.val <= list2.val) {
            list1.next = mergeTwoLists(list1.next, list2);
            return list1;
        } else {
            list2.next = mergeTwoLists(list1, list2.next);
            return list2;
        }
    }
}
```
- **复杂度分析**：迭代版时间 $O(m + n)$（每步消耗一个节点）、空间 $O(1)$；递归版时间 $O(m + n)$、空间 $O(m + n)$（最坏递归栈深 $m + n$，超长链表建议用迭代）。
- **易错点与边界条件**：
  1. **忘记推进 `curr = curr.next`**：挂完较小节点后若不后移 `curr`，下一轮会直接覆盖上一次挂接的节点。
  2. **收尾漏接剩余链表**：`while` 退出时一定还有最多一条链表非空，必须执行 `curr.next = (list1 != null) ? list1 : list2;`，不能漏掉。
  3. **单条或两条链表均为空**：`list1 == null && list2 == null` 时 `while` 不进入，`curr.next = null`，返回 `dummy.next` 即 `null`，无需额外特判。
- **同类题与大厂变式**：
  - **23. 合并 K 个升序链表**：把二路合并推广到 $K$ 路，借助最小堆或两两分治归并调用本题。
  - **148. 排序链表**：链表归并排序的合并阶段直接复用本题。
  - **88. 合并两个有序数组**：数组版归并，为避免额外空间与元素搬移，要改成**从后往前双指针填充**。
  - **大厂真题变式（合并两个有序链表并去重）**：每次挂接前比较 `candidate.val != curr.val`（注意跳过虚拟头 `curr != dummy`），相等则丢弃。
- **30 秒面试口述模板**：
  > “这题就是归并排序的合并阶段。我用虚拟头节点 `dummy` 简化表头处理，维护尾指针 `curr`，循环比较 `list1` 和 `list2` 的当前节点值，把更小的原地接到 `curr.next` 并推进指针。任一条链走完后，把另一条剩余部分直接接到 `curr.next` 即可。迭代版时间 $O(m+n)$，空间 $O(1)$，比递归更安全不会栈溢出。”

---

### 2. 两数相加（中等 · 面试频率 ★★）

- **一句话题意**：给定两个非空单链表 `l1` 和 `l2`，分别按**逆序**（个位在表头）表示两个非负整数，每个节点存一位数字（0~9），返回它们之和的逆序链表形式。
- **解题思路与洞察**：
  1. **为什么不能转成整数相加再建链？** 链表长度可达 100 位，远超 `int`（10 位）和 `long`（19 位）的表示范围，强转必然溢出。
  2. **模拟竖式加法最优洞察**：链表本身已经贴心地按低位到高位排列，正好符合小学列竖式从个位加起的顺序！
  3. **统一循环简化代码**：维护进位 `carry` 和结果链游标 `curr`，把循环条件设为 `while (l1 != null || l2 != null || carry != 0)`——短链缺位自动补 `0`，且把最高位额外进位（如 `999 + 1 = 1000`）也天然囊括进同一个循环，代码零冗余。
- **最优解法（Java 17）**：
```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        int carry = 0; // 进位值，只能是 0 或 1

        // 任一链表未走完，或还有残余进位时继续生成节点
        while (l1 != null || l2 != null || carry != 0) {
            int x = (l1 != null) ? l1.val : 0;
            int y = (l2 != null) ? l2.val : 0;
            int sum = x + y + carry;

            carry = sum / 10;
            curr.next = new ListNode(sum % 10);
            curr = curr.next;

            if (l1 != null) l1 = l1.next;
            if (l2 != null) l2 = l2.next;
        }
        return dummy.next;
    }
}
```
- **复杂度分析**：时间复杂度 $O(\max(m, n))$，最多循环 $\max(m, n) + 1$ 次；空间复杂度 $O(1)$（不计存放返回值所必需的输出链表空间）。
- **易错点与边界条件**：
  1. **忘记处理最高位残留进位**：如 `[9, 9, 9] + [1]`，两条链都走到 `null` 后 `carry` 仍为 `1`，若循环条件漏了 `|| carry != 0` 且循环外也没补节点，就会少掉最高位的 `1`。
  2. **短链提前为 `null` 后直接访问 `.next`**：推进指针前必须分别判断 `if (l1 != null)` 和 `if (l2 != null)`，否则长度不等时立刻抛 `NullPointerException`。
  3. **误图省事转 `long`**：100 位十进制数连 `long` 都装不下（除非 `BigInteger`，但面试手撕绝不能用 `BigInteger` 糊弄大数加法）。
- **同类题与大厂变式**：
  - **445. 两数相加 II**（高频变式）：高位在链表头（正序存储）——若允许修改原链，先反转两条链→复用本题→反转结果；若**禁止修改原链**，用两个 `Deque` 栈存节点值再倒出相加并使用头插法构建结果链。
  - **415. 字符串相加**：完全相同的大数竖式加法思维，只是载体从单链表换成了字符串倒序双指针。
  - **大厂真题变式（36 进制或 K 进制链表相加）**：只需把代码里的 `10` 替换成基数 `base` 即可，逻辑完全不变。
- **30 秒面试口述模板**：
  > “由于数字最长有 100 位会超出 `long`，不能转成整数，直接模拟竖式逐位相加。正好题目是逆序存储、个位在表头，我用 `dummy` 构建结果链并维护进位 `carry`，循环条件写成 `l1 != null || l2 != null || carry != 0`，短链缺位补 0，同时顺手把最高位额外进位统一处理掉。时间 $O(\max(m, n))$，额外空间 $O(1)$。”

---

### 19. 删除链表的倒数第 N 个结点（中等 · 面试频率 ★★★）

- **一句话题意**：给定单链表头节点 `head` 和整数 `n`（$1 \le n \le \text{链表长度}$），删除链表的倒数第 `n` 个节点，并返回新头节点；进阶要求**一趟扫描**完成。
- **解题思路与洞察**：
  1. **朴素思路**：第一遍遍历统计长度 `L`，第二遍走到第 `L - n` 个节点（待删节点的前驱）执行删除，需要扫描两趟。
  2. **一趟扫描的最优洞察（固定间距双指针）**：单链表删除节点必须停在**待删节点的前驱**。如果让 `fast` 和 `slow` 都从 `dummy` 出发，先让 `fast` 领先 `n` 步，然后两指针同速右移直到 `fast` 抵达**最后一个节点**（即 `fast.next == null`），此时 `slow` 落后尾节点正好 `n` 步——也就是精确停在**倒数第 `n + 1` 个节点（待删节点的前驱）**！
  3. **为什么必须加 `dummy`？** 当 `n == 链表长度`（删除原头节点）时，没有 `dummy` 就不存在前驱节点，必须写大量分支特判；加了 `dummy` 后，删头节点和删中间节点代码 100% 统一。
- **最优解法（Java 17）**：
```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        // 引入虚拟头节点，彻底消除删除头节点（n == length）的特判
        ListNode dummy = new ListNode(0, head);
        ListNode fast = dummy;
        ListNode slow = dummy;

        // 1. fast 先走 n 步，拉开与 slow 的固定间距 n
        for (int i = 0; i < n; i++) {
            // 防御性判断：若面试中未保证 n <= 链表长度，可防 NPE
            if (fast.next == null) {
                return head;
            }
            fast = fast.next;
        }

        // 2. 双指针同速前进，当 fast 停在尾节点时，slow 恰好在待删节点的前驱
        while (fast.next != null) {
            fast = fast.next;
            slow = slow.next;
        }

        // 3. 删除目标节点
        slow.next = slow.next.next;
        return dummy.next;
    }
}
```
- **复杂度分析**：时间复杂度 $O(L)$，只对链表进行一次完整扫描；空间复杂度 $O(1)$，仅使用常量指针。
- **易错点与边界条件**：
  1. **间距差 1 步（Off-by-one）**：记住两种配套写法绝不能混用——
     - **推荐写法**：`fast` 先走 **`n` 步**，循环条件 **`fast.next != null`**（停在尾节点）；
     - 另一种写法：`fast` 先走 **`n + 1` 步**，循环条件 **`fast != null`**（停在 `null`）。两种混写必错位 1 格！
  2. **删除头节点后返回了 `head`**：当 `[1]` 删除倒数第 1 个节点或 `[1, 2]` 删除倒数第 2 个节点时，`head` 本身就是被删节点，必须返回 `dummy.next`！
  3. **`n` 越界防御**：力扣保证 $1 \le n \le L$，但大厂面试常主动追问“如果 `n` 大于链表长度怎么处理”，在 `for` 循环中加上 `if (fast.next == null) return head;` 即可优雅防御。
- **同类题与大厂变式**：
  - **2095. 删除链表的中间节点**：同为删除特定位置节点，同样需要停在待删节点前驱，用 `dummy` + 快慢指针一次扫描完成。
  - **61. 旋转链表**：将链表向右旋转 `k` 个位置——本质是找到倒数第 `k % len` 个节点的前驱并断链重接（或先首尾成环再在 `len - k % len` 处断开）。
  - **1721. 交换链表中的节点**：交换正数第 `k` 个与倒数第 `k` 个节点的值——顺手在 `fast` 走完前 `k` 步时记录正数第 `k` 个节点，同步推进找到倒数第 `k` 个节点。
- **30 秒面试口述模板**：
  > “为了只遍历一趟且不特判删头节点，我先挂一个 `dummy` 节点，让 `fast` 和 `slow` 都从 `dummy` 出发。先让 `fast` 领先走 `n` 步，然后两指针同步前进直到 `fast` 停在最后一个节点，此时 `slow` 正好停在倒数第 `n` 个节点的前驱位置，执行 `slow.next = slow.next.next` 后返回 `dummy.next`。时间 $O(L)$，空间 $O(1)$。”

---

### 24. 两两交换链表中的节点（中等 · 面试频率 ★★）

- **一句话题意**：给定单链表头节点 `head`，两两交换其中相邻的节点，并返回交换后的头节点；要求不能只修改节点内部的 `val`，必须真正交换节点本身。
- **解题思路与洞察**：
  1. **为什么它是 25 题的热身**：本题本质就是 **K = 2 的 K 个一组翻转链表**，但因为每组只有两个节点，不需要通用反转循环，可以直接用 3 行指针重连完成。
  2. **核心不变式（维护前驱 `prev`）**：引入 `dummy`，令 `prev` 始终指向**当前待交换的一对节点 `(first, second)` 的前驱**。只要后面至少还剩两个节点（`prev.next != null && prev.next.next != null`），就局部把 `prev -> first -> second -> nextPair` 改写成 `prev -> second -> first -> nextPair`，然后把 `prev` 更新到新尾部 `first`，进入下一对。
  3. **递归直觉**：把 `head` 和 `head.next` 这一对交换好，让原 `head` 指向 `swapPairs(head.next.next)` 的结果，再把 `newHead.next = head`，代码极简。
- **最优解法（Java 17 · 迭代版，空间 $O(1)$）**：
```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        ListNode dummy = new ListNode(0, head);
        ListNode prev = dummy;

        // 必须同时保证后面至少存在两个节点
        while (prev.next != null && prev.next.next != null) {
            ListNode first = prev.next;
            ListNode second = prev.next.next;

            // 三步改链：prev -> second -> first -> nextPair
            first.next = second.next;
            second.next = first;
            prev.next = second;

            // 推进 prev 到已交换这组的尾节点（即原 first）
            prev = first;
        }
        return dummy.next;
    }
}
```
- **追问/进阶解法（Java 17 · 递归版）**：
```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        // 剩余 0 个或 1 个节点，无需交换
        if (head == null || head.next == null) {
            return head;
        }
        ListNode newHead = head.next;
        head.next = swapPairs(newHead.next);
        newHead.next = head;
        return newHead;
    }
}
```
- **复杂度分析**：迭代版时间 $O(n)$、空间 $O(1)$；递归版时间 $O(n)$、空间 $O(n)$（递归栈深度 $n/2$）。
- **易错点与边界条件**：
  1. **忘记保存前驱 `prev` 导致组间断链**：新手常只交换 `first` 和 `second`，却忘了把上一组的尾节点（`prev.next`）改指向新的组头 `second`，导致结果丢节点。
  2. **三步改链顺序出错导致死循环或断链**：如果先写 `second.next = first`，就会丢失原本的 `second.next`（下一组起点）；必须先连 `first.next = second.next`，再 `second.next = first`，最后 `prev.next = second`（或者提前用变量存 `nextPair`）。
  3. **奇数长度与空/单节点链表**：奇数长度时最后一个落单节点满足 `prev.next != null && prev.next.next == null`，自动退出循环保持原位不动。
- **同类题与大厂变式**：
  - **25. K 个一组翻转链表**：把本题的固定步长 2 推广为任意正整数 `k`，大厂高频升级考法。
  - **328. 奇偶链表**：同样是按相邻奇偶位重连指针，将所有奇数位节点串在一起、偶数位节点串在一起再拼接。
  - **2074. 反转偶数长度组的节点**：按组长 `1, 2, 3, ...` 分组，仅对实际长度为偶数的组做反转，考验分组定界能力。
- **30 秒面试口述模板**：
  > “两两交换本质是维护每对节点的前驱 `prev`，初始指向 `dummy`。只要 `prev` 后面还有至少两个节点 `first` 和 `second`，就先让 `first.next` 指向 `second.next` 保住后续链表，再 `second.next = first`，最后 `prev.next = second` 完成本对翻转，接着把 `prev` 移到 `first` 处理下一对。时间 $O(n)$，空间 $O(1)$。”

---

### 25. K 个一组翻转链表（困难 · 面试频率 ★★★）

- **一句话题意**：给定单链表头节点 `head` 和正整数 `k`，每 `k` 个节点一组进行原地翻转并返回新头节点；若最后剩余节点总数不足 `k` 个，则保持原有顺序不翻转。
- **解题思路与洞察（`dummy / pre / end / next` 四指针法，大厂 Hard 首选必背！）**：
  1. **为什么很多人写 25 题容易写乱？** 因为试图在“翻转当前组”的同时“探查后面够不够 `k` 个”，一旦不够还要再翻回去，代码极其脆弱。
  2. **最清晰的分段四步走（先探路、再断链、后翻转、再缝合）**：引入 `dummy`，每轮只维护待翻转组的前驱 `pre` 与尾节点 `end`：
     - **Step 1（探路）**：`end` 从 `pre` 出发走 `k` 步；如果中途变成 `null`，说明剩余不足 `k` 个，直接 `break` 结束！
     - **Step 2（存档与断链）**：记下当前组起点 `start = pre.next` 和下一组起点 `next = end.next`，然后执行 `end.next = null` 把当前组彻底切下来变成一条独立的子链表。
     - **Step 3（复用 206 翻转）**：对 `[start, end]` 调用标准 `reverse(start)`，翻转后 `end` 变新头、`start` 变新尾。
     - **Step 4（无缝接回并重置）**：`pre.next = end`（即 `reverse(start)` 返回值）接上前半段，`start.next = next` 接上后半段；最后把 `pre` 和 `end` 同时移到新尾 `start`，完美开启下一轮！

```mermaid
flowchart LR
    subgraph Before["翻转前"]
        P1["pre"] --> S1["start"]
        S1 --> M1["..."]
        M1 --> E1["end"]
        E1 --> N1["next"]
    end
    subgraph After["翻转并重接后"]
        P2["pre"] --> E2["end (新头)"]
        E2 --> M2["..."]
        M2 --> S2["start (新尾 / 下一轮 pre)"]
        S2 --> N2["next"]
    end
```

- **最优解法（Java 17 · `dummy / pre / end / next` 迭代版）**：
```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        if (head == null || k <= 1) {
            return head;
        }
        ListNode dummy = new ListNode(0, head);
        ListNode pre = dummy; // 当前待翻转组的前驱
        ListNode end = dummy; // 当前待翻转组的尾节点

        while (end.next != null) {
            // 1. end 向后走 k 步探路，检查剩余节点是否足够 k 个
            for (int i = 0; i < k && end != null; i++) {
                end = end.next;
            }
            if (end == null) {
                break; // 剩余不足 k 个，保持原顺序直接退出
            }

            // 2. 记录本组起点 start 与下一组起点 next
            ListNode start = pre.next;
            ListNode next = end.next;

            // 3. 断尾独立翻转当前 k 个节点
            end.next = null;
            pre.next = reverse(start); // 翻转后原 end 为新头，原 start 为新尾

            // 4. 缝合下一组，并将 pre、end 同步重置为本组新尾 start
            start.next = next;
            pre = start;
            end = pre;
        }
        return dummy.next;
    }

    private ListNode reverse(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        return prev;
    }
}
```
  - **追问/进阶变式（字节跳动高频真题：“改为从链表尾部开始每 K 个一组翻转，头部不足 K 个保持原样”）**：
    - **思路 A（最直观）**：先整链反转 → 调用本题 25 题 → 再整链反转。时间 $O(n)$，空间 $O(1)$，面试极稳。
    - **思路 B（更优雅少翻两遍）**：先遍历一遍算总长度 `len`，计算头部跳过个数 `skip = len % k`，让 `pre` 先走 `skip` 步停在第一个需要翻转的组的前驱，后面剩余长度恰好是 `k` 的整数倍，直接跑本题 `while` 循环即可！面试讲出思路 B 极其亮眼。
- **复杂度分析**：时间复杂度 $O(n)$，每个节点被 `end` 探路访问 1 次、被 `reverse` 访问 1 次，总访问次数严格 $\le 2n$；空间复杂度 $O(1)$，只用固定个指针。
- **易错点与边界条件**：
  1. **探路 `for` 循环漏判 `end != null`**：当最后一组不足 `k` 个时，`end` 在中途变为 `null`，若循环条件只写 `i < k`，下一次 `end = end.next` 直接空指针崩溃。
  2. **缝合后忘记同步重置 `end = pre`**：翻转完后 `end` 已经跑到这组的**头部**了，如果不把 `end` 重置回 `start`（即新的 `pre`），下一轮 `end` 会从旧组头出发导致无限死循环！
  3. **`k == 1` 或 `k > 链表长度` 或整除边界**：`k <= 1` 提前返回 `head`；`k > length` 时首轮探路即 `end == null` 触发 `break` 完整返回原链；恰好整除时 `start.next == null`、`end = start`，下轮 `while (end.next != null)` 优雅退出。
- **同类题与大厂变式**：
  - **24. 两两交换链表中的节点**：本题 `k = 2` 的特例。
  - **92. 反转链表 II**：只翻转单个指定区间 `[left, right]`，同样可用 `pre / start / end / next` 断链翻转再缝合，模板完全复用！
  - **字节真题变式（从尾部开始 K 个一组翻转）**：先算 `len % k` 跳过前缀，剩余部分完全复用本题。
- **30 秒面试口述模板**：
  > “这题我用 `dummy` 配合 `pre`、`end`、`start`、`next` 四个指针迭代实现，空间 $O(1)$。每轮先让 `end` 从 `pre` 向后走 `k` 步探路，如果中途碰到 `null` 说明不够 `k` 个直接 `break`；够 `k` 个就记下 `start = pre.next` 和 `next = end.next`，把 `end.next` 断开，调用标准反转函数翻转这一段，再把 `pre.next` 接向新头、`start.next` 接回 `next`，最后把 `pre` 和 `end` 都移到 `start` 进入下一组。时间 $O(n)$，空间 $O(1)$。”

---

### 138. 随机链表的复制（中等 · 面试频率 ★★★）

- **一句话题意**：给定一个长度为 $n$ 的单链表，每个节点除了 `next` 指针外还有一个指向链表中任意节点或 `null` 的 `random` 指针；构造并返回该链表的**深拷贝**（所有节点均为新创建对象，且原链表不能被破坏）。
- **解题思路与洞察**：
  1. **难点在哪里**：普通单链表顺序遍历就能顺手创建新节点，但这里 `curr.random` 可能指向**后面还没创建出来的节点**，或者指向**前面已创建过的节点（甚至自己）**，如何根据原节点 $O(1)$ 找到它对应的拷贝节点？
  2. **直观解法（HashMap 映射）**：第一遍遍历只创建新节点并建立 `Map<原节点, 新节点>` 映射；第二遍遍历直接把 `copy.next = map.get(curr.next)` 和 `copy.random = map.get(curr.random)` 全部接好。时间 $O(n)$，空间 $O(n)$。
  3. **进阶最优洞察（原地交错拆分，空间压到 $O(1)$）**：面试官一定会追问“能不能不用 `HashMap`，做到 $O(1)$ 额外空间？”——把每个拷贝节点**直接挂在对应原节点的正后方**（`A -> A' -> B -> B' -> C -> C'`），就用物理紧邻关系替代了哈希映射！于是任何原节点 `x` 对应的拷贝节点就是 `x.next`，`curr.next.random` 只需指向 `curr.random.next`！最后把奇偶两条链拆开并完整复原原链表即可。
- **最优解法（Java 17 · 原地交错三步法，额外空间 $O(1)$）**：
```java
/*
// 力扣题目给定的 Node 定义：
class Node {
    int val;
    Node next;
    Node random;

    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
*/
class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) {
            return null;
        }

        // 第 1 步：原地交错复制节点，构造 A -> A' -> B -> B' -> C -> C'
        for (Node curr = head; curr != null; curr = curr.next.next) {
            Node copy = new Node(curr.val);
            copy.next = curr.next;
            curr.next = copy;
        }

        // 第 2 步：借助交错位置，为拷贝节点连接 random 指针
        for (Node curr = head; curr != null; curr = curr.next.next) {
            if (curr.random != null) {
                curr.next.random = curr.random.next;
            }
        }

        // 第 3 步：奇偶拆分出新链表，并必须完整复原原链表！
        Node newHead = head.next;
        for (Node curr = head; curr != null; curr = curr.next) {
            Node copy = curr.next;
            curr.next = copy.next; // 复原原节点的 next（指向下一个原节点）
            copy.next = (curr.next != null) ? curr.next.next : null; // 连接下一个拷贝节点
        }
        return newHead;
    }
}
```
- **追问/进阶解法（Java 17 · HashMap 两次遍历法，面试首选保底写法）**：
```java
class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) {
            return null;
        }
        Map<Node, Node> map = new HashMap<>();
        // 第 1 遍：建立 原节点 -> 新节点 映射
        for (Node curr = head; curr != null; curr = curr.next) {
            map.put(curr, new Node(curr.val));
        }
        // 第 2 遍：统一连接 next 与 random（HashMap.get(null) 返回 null，天然兼容空指针）
        for (Node curr = head; curr != null; curr = curr.next) {
            Node copy = map.get(curr);
            copy.next = map.get(curr.next);
            copy.random = map.get(curr.random);
        }
        return map.get(head);
    }
}
```
- **复杂度分析**：原地交错法时间 $O(n)$（遍历三次）、额外空间 $O(1)$（不计返回链表）；HashMap 法时间 $O(n)$、额外空间 $O(n)$。
- **易错点与边界条件**：
  1. **第 2 步忘记判空 `curr.random != null`**：`random` 指针可以为 `null`，直接访问 `curr.random.next` 必抛 `NullPointerException`。
  2. **第 3 步拆分后忘记复原原链表**：力扣判题机会严格校验原链表是否被修改，必须执行 `curr.next = copy.next;` 还原原链结构，不能只抽新链不管旧链。
  3. **单节点且 `random` 指向自身**：如 `A.random = A`，交错后 `A -> A' -> null`，第 2 步 `A'.random = A.random.next = A'` 指向自己；第 3 步 `curr.next = null`，`copy.next = null`，原链与新链完全独立无误。
- **同类题与大厂变式**：
  - **133. 克隆图**（Clone Graph）：把带随机指针的链表推广到一般有环无向图深拷贝——本质也是 `Map<Node, Node>` + DFS/BFS（此时无法再原地交错，必须用哈希表防死循环）。
  - **430. 扁平化多级双向链表**：节点除了 `prev/next` 还带 `child` 指针，考验多指针链表的就地拼接与断链。
- **30 秒面试口述模板**：
  > “这道题直觉解法是用 `HashMap` 存原节点到新节点的映射，遍历两遍就能把 `next` 和 `random` 全接上，时间和空间都是 $O(n)$。如果要优化到 $O(1)$ 额外空间，可以用原地交错三步法：先在每个原节点后面紧挨着插入它的拷贝节点，这样任何原节点 `x` 的拷贝就是 `x.next`；第二遍直接让 `curr.next.random = curr.random.next`；第三遍把两条交错链表拆开并完整复原原链表。时间 $O(n)$，额外空间 $O(1)$。”

---

### 148. 排序链表（中等 · 面试频率 ★★★）

- **一句话题意**：给定单链表头节点 `head`，按升序排列并返回排序后的链表；要求时间复杂度 $O(n \log n)$，进阶要求常数级 $O(1)$ 空间复杂度。
- **解题思路与洞察**：
  1. **为什么链表排序首选归并排序（而不是快排/堆排）？**
     - 堆排序依赖数组随机下标 `2i + 1`，单链表做不了；
     - 快速排序在链表上做划分写起来繁琐且最坏退化到 $O(n^2)$；
     - **归并排序**对链表是天作之合：找中点只需快慢指针 $O(n)$，合并两条有序链表更是**原地 $O(1)$ 空间改指针**（不像数组归并还要开 $O(n)$ 临时数组），且稳定保证 $O(n \log n)$！
  2. **自顶向下归并（$O(\log n)$ 栈空间）**：快慢指针找左中点 → 断链切成左右两半 → 递归排序 → 复用 21 题二路归并。
  3. **自底向上归并核心要点（进阶 $O(1)$ 空间）**：消除递归栈！先求总长度 `length`，再让子链步长 `step` 按 `1, 2, 4, 8, ...` 翻倍；每轮用 `split(curr, step)` 从左到右依次切出相邻两段 `head1` 和 `head2`，合并后挂回 `prev` 并把 `prev` 移到合并尾部，整轮只需常数个指针！
- **最优解法（Java 17 · 自顶向下归并排序，面试最稳妥首选）**：
```java
class Solution {
    public ListNode sortList(ListNode head) {
        // 0 个或 1 个节点天然有序
        if (head == null || head.next == null) {
            return head;
        }

        // 1. 快慢指针找左中点（fast 必须从 head.next 出发，确保 2 节点链表切成 1+1！）
        ListNode slow = head;
        ListNode fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        ListNode rightHead = slow.next;
        slow.next = null; // 2. 必须断开左右两半，否则无限递归！

        // 3. 分治递归排序左右半链
        ListNode left = sortList(head);
        ListNode right = sortList(rightHead);

        // 4. 合并两条有序链表
        return merge(left, right);
    }

    private ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }
        curr.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```
- **追问/进阶解法（Java 17 · 自底向上迭代归并，真正 $O(1)$ 空间）**：
  - **自底向上 4 个核心要点**：① 先统计长度 `length`；② 外层 `step` 从 `1` 开始倍增（`step <<= 1`）直到 `step >= length`；③ 内层按 `step` 连续 `split` 两段并断尾；④ `merge` 接在 `prev.next` 后把 `prev` 推进到新尾部。
```java
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        // 1. 统计链表长度
        int length = 0;
        for (ListNode p = head; p != null; p = p.next) {
            length++;
        }

        ListNode dummy = new ListNode(0, head);
        // 2. 步长 step 按 1, 2, 4, 8 ... 翻倍，自底向上两两归并
        for (int step = 1; step < length; step <<= 1) {
            ListNode prev = dummy;      // 当前轮已归并部分的尾节点
            ListNode curr = dummy.next; // 当前轮尚未处理的起点

            while (curr != null) {
                ListNode head1 = curr;
                ListNode head2 = split(head1, step); // 切出前 step 个节点，返回下一段起点
                curr = split(head2, step);           // 再切出 step 个节点，返回剩余链表起点

                prev.next = merge(head1, head2);
                // 将 prev 推进至本次归并结果的尾节点
                while (prev.next != null) {
                    prev = prev.next;
                }
            }
        }
        return dummy.next;
    }

    // 保留从 head 起最多 n 个节点并断尾，返回第 n + 1 个节点（不足则返回 null）
    private ListNode split(ListNode head, int n) {
        if (head == null) {
            return null;
        }
        for (int i = 1; i < n && head.next != null; i++) {
            head = head.next;
        }
        ListNode next = head.next;
        head.next = null; // 必须断链，保证 merge 正常终止
        return next;
    }

    private ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }
        curr.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```
- **复杂度分析**：自顶向下法时间 $O(n \log n)$、空间 $O(\log n)$（递归栈深度）；自底向上法时间 $O(n \log n)$（外层 $\lceil \log_2 n \rceil$ 轮，每轮总访问 $O(n)$）、空间 $O(1)$。
- **易错点与边界条件**：
  1. **自顶向下找中点把 `fast` 写成 `head` 导致 2 节点链表死循环**：当只剩 `[2, 1]` 时，若 `fast = head`，一轮后 `slow` 跑到 `1`、`fast` 跑到 `null`，于是 `rightHead = slow.next = null`，左半段还是 `[2, 1]`，无限递归直到 `StackOverflowError`！必须用 `fast = head.next` 让 `slow` 停在 `2` 上，切出 `[2]` 和 `[1]`。
  2. **切半后漏写 `slow.next = null`**：不显式断链的话，左半段递归仍然会一路扫到链表末尾，同样死循环。
  3. **自底向上 `curr` 起点写成 `head` 而非 `dummy.next`**：经过 `step = 1` 这一轮归并后，原来的 `head` 很可能已经不是最小元素、不再是整条链的新头了，下一轮必须从 `dummy.next` 重新开始！
- **同类题与大厂变式**：
  - **21. 合并两个有序链表**：本题的底层 Merge 算子。
  - **147. 对链表进行插入排序**：$O(n^2)$ 链表排序基础练习，适合考察维护有序区尾指针 `lastSorted` 的剪枝技巧。
  - **大厂高频真题（排序奇升偶降链表，字节/美团经典）**：奇数位递增、偶数位递减的链表要求 $O(n)$ 排序——拆成奇偶两条链（类似 328）+ 反转偶链（206）+ 合并两有序链（21），时间 $O(n)$ 比本题更快！
- **30 秒面试口述模板**：
  > “链表排序要做到稳定 $O(n \log n)$，最合适的是归并排序，因为链表合并两段有序链只需要 $O(1)$ 原地改指针。自顶向下写法是快慢指针找左中点——注意 `fast` 从 `head.next` 出发防止两节点死循环——断链后递归排序左右两半再合并，空间是 $O(\log n)$ 递归栈。如果面试要求严格 $O(1)$ 空间，可以改成自底向上迭代归并：先算总长度，步长按 `1, 2, 4...` 翻倍，每轮两两切分合并接回 `dummy` 链表。”

---

### 23. 合并 K 个升序链表（困难 · 面试频率 ★★★）

- **一句话题意**：给定一个链表数组 `lists`，包含 `k` 条已按升序排列的单链表，请将所有链表合并为一个升序单链表并返回其头节点。
- **解题思路与洞察**：
  1. **朴素思路**：顺次把第 1 条和第 2 条合并、结果再和第 3 条合并……设总节点数为 $N$、每条平均长 $N/k$，第 1 条链的节点会被反复扫描 $k - 1$ 次，总时间退化为 $O(kN)$，在 $k$ 很大时直接超时。
  2. **瓶颈在哪里**：每次要从 `k` 个当前表头中选最小值，暴力扫一遍找最小要 $O(k)$。
  3. **两条等价最优破局思路（时间同为 $O(N \log k)$）**：
     - **方案 A（最小堆 / 多路归并）**：用 `PriorityQueue` 维护 `k` 条链表当前的表头节点，堆顶永远是全局最小节点！每次 $O(\log k)$ 弹出最小节点接到结果链，并立刻把它的 `next` 推进堆里。堆大小始终 $\le k$，而且天然适合**磁盘大文件多路外部归并 / LSM-Tree Compaction** 等流式后端场景！
     - **方案 B（分治二路归并）**：像归并排序一样把 `k` 条链表两两配对合并，每合并一轮链表数量减半，总共只需 $\lceil \log_2 k \rceil$ 轮，每个节点只参与 $\log k$ 次合并，总时间也是 $O(N \log k)$，且无堆操作的额外常数。
- **最优解法（Java 17 · 方案 A：最小堆 `PriorityQueue`，面试最推荐）**：
```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists == null || lists.length == 0) {
            return null;
        }
        // 使用 Integer.compare 避免 a.val - b.val 潜在溢出
        PriorityQueue<ListNode> pq = new PriorityQueue<>(
            lists.length,
            (a, b) -> Integer.compare(a.val, b.val)
        );
        // 仅将非空链表的头节点加入最小堆
        for (ListNode head : lists) {
            if (head != null) {
                pq.offer(head);
            }
        }

        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        while (!pq.isEmpty()) {
            ListNode minNode = pq.poll();
            curr.next = minNode;
            curr = curr.next;
            // 弹出一个节点，就补充该链表的下一个节点进入堆
            if (minNode.next != null) {
                pq.offer(minNode.next);
            }
        }
        return dummy.next;
    }
}
```
- **追问/进阶解法（Java 17 · 方案 B：分治二路归并）**：
```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists == null || lists.length == 0) {
            return null;
        }
        return mergeRange(lists, 0, lists.length - 1);
    }

    private ListNode mergeRange(ListNode[] lists, int left, int right) {
        if (left == right) {
            return lists[left];
        }
        int mid = left + ((right - left) >>> 1);
        ListNode l1 = mergeRange(lists, left, mid);
        ListNode l2 = mergeRange(lists, mid + 1, right);
        return mergeTwo(l1, l2);
    }

    private ListNode mergeTwo(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }
        curr.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```
  - **进阶亮点**：如果面试官追问“分治法怎么把 $O(\log k)$ 栈空间也省掉？”，答：**自底向上两两原地配对**——外层 `interval = 1, 2, 4, ...`，内层 `lists[i] = mergeTwo(lists[i], lists[i + interval])`，最终返回 `lists[0]`，额外空间严格 $O(1)$！
- **复杂度分析**：设链表总节点数为 $N$、链表条数为 $k$。最小堆法时间 $O(N \log k)$（每个节点进堆出堆各 1 次）、空间 $O(k)$；分治归并法时间 $O(N \log k)$、空间 $O(\log k)$（自底向上迭代分治可压至 $O(1)$）。
- **易错点与边界条件**：
  1. **`lists.length == 0` 直接传入 `new PriorityQueue<>(0, ...)` 会抛 `IllegalArgumentException`**：Java 的 `PriorityQueue` 初始容量必须 $\ge 1$，因此函数入口必须先判断 `if (lists == null || lists.length == 0) return null;`。
  2. **`lists` 中混杂 `null` 链表**：例如 `[null, [1, 3], null]`，入堆前必须判断 `if (head != null)`，否则 `PriorityQueue.offer(null)` 直接抛 `NullPointerException`。
  3. **比较器写 `a.val - b.val` 的潜在溢出习惯**：虽本题值域 $[-10^4, 10^4]$ 不会溢出，但在 Java 面试中一律养成写 `Integer.compare(a.val, b.val)` 的习惯，彻底杜绝大整数相减溢出隐患。
- **同类题与大厂变式**：
  - **21. 合并两个有序链表**：本题 $k = 2$ 的基础版。
  - **378. 有序矩阵中第 K 小的元素**：把矩阵的 $n$ 行看作 $n$ 条升序链表，直接用最小堆做多路归并弹出第 $k$ 个元素（或值域二分）。
  - **632. 最小区间**：给 $k$ 个升序列表找覆盖每条列表至少一个元素的最小区间——本质也是最小堆维护 $k$ 路当前指针 + 动态跟踪当前堆内最大值！
  - **373. 查找和最小的 K 对数字**：同理用最小堆做多路归并，每次弹出 `(i, j)` 后推进 `(i, j + 1)`。
- **30 秒面试口述模板**：
  > “合并 K 条有序链表如果顺序两两合并会导致前几条链被反复扫 $k$ 遍、退化到 $O(kN)$。最优有两种 $O(N \log k)$ 做法：一种是用最小堆维护每条链表的当前头节点，堆大小不超过 $k$，每次弹出全局最小节点接到结果链再把它的 `next` 入堆，非常适合数据库多路外部归并场景，空间 $O(k)$；另一种是分治两两归并，每轮链数减半共 $\log k$ 轮，递归栈 $O(\log k)$（迭代配对还能做到 $O(1)$ 空间）。我这里先写结构更简洁的最小堆版本。”

---

### 146. LRU 缓存（中等 · 面试频率 ★★★）

- **一句话题意**：（大厂 Java 后端手撕 TOP 1）设计并实现一个满足最近最少使用（Least Recently Used）缓存淘汰策略的数据结构 `LRUCache`，支持 `LRUCache(int capacity)` 初始化，且 `get(int key)` 和 `put(int key, int value)` 的平均时间复杂度均必须为 **$O(1)$**。
- **解题思路与洞察**：
  1. **为什么单一数据结构办不到？**
     - 仅用 `HashMap`：查询和写入是 $O(1)$，但哈希表无序，找不到“最久未使用”的 key；
     - 仅用链表/队列：能按访问时间维护顺序，但查找 key 需要 $O(n)$ 线性扫描。
  2. **核心复合结构（`HashMap` + 手写哨兵双向链表）**：
     - **`HashMap<Integer, Node>`**：负责按 `key` 在 $O(1)$ 时间内直接定位到链表里的对应节点对象；
     - **双向链表（按访问时间排序）**：靠近虚拟头 `head` 是**最近使用（MRU）**，靠近虚拟尾 `tail` 是**最久未使用（LRU）**。命中 `get` 或更新 `put` 时，直接 $O(1)$ 摘除节点并移到 `head` 后；容量溢出时，直接 $O(1)$ 删除 `tail.prev`！
  3. **两个必被面试官追问的“为什么”**：
     - **为什么必须是双向链表而不是单向链表？** 删除/挪动中间节点时，必须拿到前驱 `node.prev` 才能 $O(1)$ 断链，单向链表找前驱需要 $O(n)$。
     - **为什么链表节点 `Node` 里必须同时存 `key` 和 `value`？** 当容量满、淘汰尾部节点 `lru = tail.prev` 时，必须同步把它从 `HashMap` 中删掉，即调用 `cache.remove(lru.key)`——不存 `key` 就找不到它在 Map 里的位置！

```mermaid
flowchart LR
    M["HashMap (key 映射 Node)"] -.->|"O(1) 直接定位"| N2["Node (k2, v2)"]
    H["head 哨兵"] <--> N1["Node MRU (最近使用)"]
    N1 <--> N2
    N2 <--> N3["Node LRU (最久未使用)"]
    N3 <--> T["tail 哨兵"]
```

- **最优解法（Java 17 · 手写双向链表 + HashMap，面试禁止调用 `LinkedHashMap`！）**：
```java
class LRUCache {

    // 双向链表节点：必须同时存 key 和 value（淘汰尾节点时要靠 key 反向删除 Map）
    private static class Node {
        int key;
        int value;
        Node prev;
        Node next;

        Node() {}

        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<Integer, Node> cache;
    // 虚拟头尾哨兵：head.next 为最近使用(MRU)，tail.prev 为最久未使用(LRU)
    private final Node head;
    private final Node tail;

    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.cache = new HashMap<>(capacity);
        this.head = new Node();
        this.tail = new Node();
        this.head.next = this.tail;
        this.tail.prev = this.head;
    }

    public int get(int key) {
        Node node = cache.get(key);
        if (node == null) {
            return -1;
        }
        // 命中缓存：移至链表头部表示最新访问
        moveToHead(node);
        return node.value;
    }

    public void put(int key, int value) {
        Node node = cache.get(key);
        if (node != null) {
            // Key 已存在：覆盖 value 并移至头部，不会触发容量淘汰
            node.value = value;
            moveToHead(node);
            return;
        }

        // Key 不存在：新建节点插入头部并存入 Map
        Node newNode = new Node(key, value);
        cache.put(key, newNode);
        addToHead(newNode);

        // 超出容量：淘汰尾部最久未使用节点，并同步从 Map 移除
        if (cache.size() > capacity) {
            Node lru = removeTail();
            cache.remove(lru.key);
        }
    }

    // 头插到哨兵 head 之后（注意顺序：先连 node 两端，再改旧首节点 prev，最后改 head.next）
    private void addToHead(Node node) {
        node.prev = head;
        node.next = head.next;
        head.next.prev = node;
        head.next = node;
    }

    // 摘除任意非哨兵节点（有头尾哨兵护航，彻底无需判空）
    private void removeNode(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        node.prev = null;
        node.next = null;
    }

    private void moveToHead(Node node) {
        removeNode(node);
        addToHead(node);
    }

    private Node removeTail() {
        Node lru = tail.prev;
        removeNode(lru);
        return lru;
    }
}
```
- **追问/进阶要点（Java 后端面试深度加分项！）**：
  1. **JDK 标准库实现原理**：Java 的 `LinkedHashMap(capacity, 0.75f, true)`（第三个参数 `accessOrder = true`）底层正是 `HashMap` + 双向链表，重写 `removeEldestEntry(Map.Entry<K, V> eldest) { return size() > capacity; }` 即可 5 行实现 LRU；**但面试手撕必须默认手写双向链表，切勿偷懒直接继承 `LinkedHashMap`**。
  2. **多线程高并发改造如何做？**
     - 基础版：对 `get` / `put` 加 `ReentrantLock`（注意：`get` 也改链表指针，属于写操作，不能用普通 `ReadWriteLock` 的读锁！）；
     - 进阶版：参考 `ConcurrentHashMap` 分段思想，按 key 哈希分片成 $N$ 个独立 LRU 桶减少锁竞争；
     - 工业界顶配：**Caffeine（W-TinyLFU）** 使用 `ConcurrentHashMap` + 无锁环形缓冲区 `RingBuffer` 异步批量回放读事件，把 `get` 变成近乎无锁；**Redis** 则不做全局双向链表（太耗指针内存），而是给每个对象记 24-bit LRU 时间戳，淘汰时随机采样 5 个 key 淘汰最老的**近似 LRU**。
  3. **带过期时间（TTL）的 LRU 如何设计？**：在 `Node` 增加 `expireAt` 字段，采用 **惰性删除**（`get` 时发现过期则删除并返回 `-1`）+ **定时/定期清理**（优先队列按过期时间排序或后台定时抽样清理），与 Redis 过期策略同源。
- **复杂度分析**：`get` 和 `put` 均摊时间复杂度严格 $O(1)$（哈希查找 $O(1)$ + 双向链表指针改写 $O(1)$）；空间复杂度 $O(\text{capacity})$，Map 与链表最多存储 `capacity` 个有效节点（插入瞬间最多 `capacity + 1`）。
- **易错点与边界条件**：
  1. **`addToHead` 指针赋值顺序写错导致丢链**：如果先把 `head.next = node` 写在 `head.next.prev = node` 之前，原来的第一个节点就彻底丢失且 `node.prev` 被错改！牢记先挂好 `node.prev` 和 `node.next`，再改 `head.next.prev = node`，最后才改 `head.next = node`。
  2. **`put` 已存在 key 时错误触发淘汰或新建重复节点**：必须先查 `cache.get(key)`，若已存在只更新 `node.value` 并 `moveToHead(node)` 直接 `return`，绝不能创建新节点导致链表里残留幽灵旧节点！
  3. **`capacity == 1` 与删除尾节点顺序**：当 `capacity == 1` 时，新 `put` 节点先 `addToHead` 变成 `head <-> newNode <-> oldNode <-> tail`，再 `removeTail()` 删掉 `oldNode`，此时头尾哨兵保证 `head.next` 和 `tail.prev` 绝不为空，没有任何特殊分支。
- **同类题与大厂变式**：
  - **460. LFU 缓存**（字节/腾讯高频 Hard 追问）：按访问频次淘汰，频次相同淘汰最久未使用——用 `Map<Integer, Node>` + `Map<Integer, DoublyLinkedList>`（每个频次挂一条双向链表）+ 维护全局 `minFreq`，同样做到 $O(1)$。
  - **1206. 设计跳表**：Redis ZSet 底层核心链表复合结构，考察多层索引链表的设计。
  - **大厂真题变式（线程安全 LRU / 带 TTL 的 LRU）**：在手写本题的基础上，结合锁粒度设计、惰性过期与定时清理展开作答。
- **30 秒面试口述模板**：
  > “LRU 要求 `get` 和 `put` 都是 $O(1)$，单一数据结构满足不了，我采用 `HashMap` 加手写带头尾哨兵的双向链表：`HashMap` 实现 $O(1)$ 按 key 定位节点，双向链表按访问时间维护顺序，头部放最近使用、尾部放最久未使用。注意节点里必须同时存 `key` 和 `value`，这样淘汰尾节点时才能 $O(1)$ 反向从 `HashMap` 删除；用头尾哨兵可以把增删改链的所有空指针特判消灭干净。`get` 和 `put` 均摊时间都是 $O(1)$，空间 $O(\text{capacity})$。”

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :---: |
| **160** | 相交链表 | 双指针交叉补偿 | 走完自己的路再去走对方的路，`pA == null` 时切链（别写 `pA.next == null`） | P0 |
| **206** | 反转链表 | 三指针迭代 / 后序递归 | 迭代存 `next` 防断链；递归 `head.next.next = head` 后必置 `head.next = null` | P0 |
| **234** | 回文链表 | 快慢找中点 + 反转后半 + 复原 | 找左中点、反转后半、`p2 != null` 比对，中途不等别直接 return 记得先复原 | P1 |
| **141** | 环形链表 | Floyd 快慢指针 | 同从 `head` 出发，`fast` 走 2 `slow` 走 1，先移动再判相等，判空先 `fast` 后 `fast.next` | P0 |
| **142** | 环形链表 II | Floyd 两阶段推导 | 首次相遇后新指针从 `head` 与 `slow` 同速走，由 $a=(n-1)L+c$ 必在入环口汇合 | P0 |
| **21** | 合并两个有序链表 | Dummy + 二路归并 | 谁小挂谁，循环结束直接把非空残链整条挂到 `curr.next` | P0 |
| **2** | 两数相加 | Dummy + 竖式模拟 | 逆序天然从个位加起，条件 `l1!=null \|\| l2!=null \|\| carry!=0` 统一吃掉最高位进位 | P1 |
| **19** | 删除链表的倒数第 N 个结点 | Dummy + 固定间距双指针 | 同从 `dummy` 出发，`fast` 先走 `n` 步再同步走到 `fast.next == null`，`slow` 停在待删前驱 | P0 |
| **24** | 两两交换链表中的节点 | Dummy + 前驱三步改链 | 维护前驱 `prev`，顺序：`first.next=second.next` → `second.next=first` → `prev.next=second` | P1 |
| **25** | K 个一组翻转链表 | `dummy/pre/end/next` 四指针 | 先探路 `k` 步防不足，再存 `start/next` 断尾翻转，接回后**重置 `pre = start; end = pre`** | P0 |
| **138** | 随机链表的复制 | HashMap / 原地交错拆分 | `A->A'->B->B'` 交错免哈希，`curr.next.random = curr.random.next`，拆分必复原原链 | P0 |
| **148** | 排序链表 | 自顶向下/自底向上归并 | 找左中点 `fast = head.next` 防 2 节点死循环，必断 `slow.next = null`；$O(1)$ 用倍增步长 `split` | P0 |
| **23** | 合并 K 个升序链表 | 最小堆 / 分治二路归并 | 堆大小 $\le k$ 弹一个补其 `next`，入口防空数组和 `null` 链；分治每轮链数减半同为 $O(N\log k)$ | P0 |
| **146** | LRU 缓存 | HashMap + 哨兵双向链表 | 节点必存 `key` 供淘汰删 Map；`put` 命中只更新挪头不淘汰；头尾哨兵消灭空判 | P0 |

> **复刷策略建议**：**P0（11 题）** 必须在白板/无补全编辑器下达到 **10 分钟内 0 Bug 一次写对**（尤其 **25、142、148、23、146** 是字节/阿里/美团/腾讯日常实习二面手撕常客）；**P1（3 题）** 重点掌握与同类变式（如 143 重排链表、445 两数相加 II）的迁移组合。
