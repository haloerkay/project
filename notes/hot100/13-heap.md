# 专题十三：堆与 Top-K / 动态最值（Heap / PriorityQueue）

> **定位**：Java 后端面试绝对核心专题。215（第 K 大）几乎是字节/阿里/美团一面出现率最高的 Top 3 算法题；347 紧贴后端日志热词统计与分布式 Top-K；295 对顶堆则是困难题中代码最精炼、最容易拿满分的王牌设计题。

---

## 一、专题总览

### 1.1 核心思想与「题目特征 → 解题套路」识别表

堆（优先队列 `PriorityQueue`，本质是完全二叉树数组）的核心价值在于：**无需全量排序 $O(n \log n)$，就能在 $O(1)$ 内拿到动态集合的极值，并在 $O(\log k)$ 内完成增删维护**。

| 题目特征 / 关键词 | 识别信号 | 对应解题套路 | 代表题 |
| :--- | :--- | :--- | :--- |
| 静态数组求**第 K 大 / 第 K 小** | 只需单个第 K 位元素，允许原地修改数组 | **随机化三路快速选择**（均摊 $O(n)$，空间 $O(1)$） | 215 数组中的第K个最大元素 |
| 海量数据流 / 不可改原数组求 **Top-K 大** | 内存受限（$k \ll n$）、在线流式输入、分布式归并 | **大小为 K 的小顶堆**（时间 $O(n \log k)$，空间 $O(k)$） | 215 / 347 |
| 按**离散有限值域**（如频次 $\le n$）取前 K | 频次/分数范围上界已知且与 $n$ 同阶 | **哈希计数 + 桶排序**（严格 $O(n)$，不依赖比较） | 347 前 K 个高频元素 |
| 动态数据流实时查询**中位数 / 第 P 百分位数** | 不断 `add` 且频繁查中间切分点 | **对顶堆（左大顶堆 + 右小顶堆）**，单次插入 $O(\log n)$、查询 $O(1)$ | 295 数据流的中位数 |
| 合并 K 个有序序列 / 滑动窗口极值带删除 | K 路链表/数组归并、需要删除非堆顶元素 | **K 路最小堆** / **堆 + 延迟删除哈希表** | 23 合并 K 个升序链表 / 480 |

```mermaid
flowchart TD
    A["求 Top-K 或动态分位数"] --> B{"是静态单次查询还是动态流?"}
    B -- "静态数组单次求第 K 大" --> C["随机化三路快速选择: 均摊 O(n), 空间 O(1)"]
    B -- "按频次取前 K 且频次有上界 n" --> D["哈希表 + 桶排序: 严格 O(n)"]
    B -- "海量流式 Top-K (k << n)" --> E["大小为 K 的小顶堆: O(n log k), 空间 O(k)"]
    B -- "动态数据流实时查中位数" --> F["对顶堆: 左大顶堆 maxHeap <= 右小顶堆 minHeap"]
```

---

### 1.2 通用 Java 17 代码模板（直接背）

#### 模板 A：大小为 K 的小顶堆（求海量数据的 Top-K 最大值）
```java
// 求「前 K 大」用小顶堆：堆顶就是当前第 K 大的门槛，新元素超过门槛才替换
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
for (int num : nums) {
    if (minHeap.size() < k) {
        minHeap.offer(num);
    } else if (num > minHeap.peek()) {
        minHeap.poll();
        minHeap.offer(num);
    }
}
// 循环结束后：堆顶 minHeap.peek() 即为第 K 大，堆内 k 个元素即为前 K 大
```

#### 模板 B：对顶堆（动态维护数据流中位数）
```java
// 左半区大顶堆（存较小的一半），右半区小顶堆（存较大的一半）
// 恒定维持：maxHeap.size() == minHeap.size() 或 maxHeap.size() == minHeap.size() + 1
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// 插入中转套路（零边界 if-else，天然保证有序性 + 数量平衡）
void addNum(int num) {
    if (maxHeap.size() == minHeap.size()) {
        minHeap.offer(num);
        maxHeap.offer(minHeap.poll()); // 经右堆过滤后把最小者推给左堆
    } else {
        maxHeap.offer(num);
        minHeap.offer(maxHeap.poll()); // 经左堆过滤后把最大者推给右堆
    }
}
```

#### 模板 C：手写大顶堆建堆与下沉（面试官禁止用 `PriorityQueue` 时救命）
```java
// 0-indexed 数组：节点 i 的左孩子 2*i+1，右孩子 2*i+2，父节点 (i-1)/2
// 从最后一个非叶子节点 heapSize/2 - 1 自底向上下沉，建堆时间严格 O(n)
private void buildMaxHeap(int[] arr, int heapSize) {
    for (int i = heapSize / 2 - 1; i >= 0; i--) {
        siftDown(arr, i, heapSize);
    }
}

private void siftDown(int[] arr, int i, int heapSize) {
    while (true) {
        int left = 2 * i + 1;
        int right = 2 * i + 2;
        int largest = i;
        if (left < heapSize && arr[left] > arr[largest]) {
            largest = left;
        }
        if (right < heapSize && arr[right] > arr[largest]) {
            largest = right;
        }
        if (largest == i) {
            break;
        }
        swap(arr, i, largest);
        i = largest;
    }
}
```

---

### 1.3 本专题高频踩坑清单

1. **大顶堆比较器禁止写 `(a, b) -> b - a`**：当元素包含 `Integer.MIN_VALUE` 和正数时，`b - a` 会发生 `int` 溢出导致比较结果反转、堆结构彻底破坏。Java 17 中一律写 `Comparator.reverseOrder()`、`Integer.compare(b, a)` 或 `Comparator.comparingInt(a -> a[1])`。
2. **「前 K 大用小顶堆，前 K 小用大顶堆」切勿记反**：很多同学直觉上求最大就建大顶堆，结果把全部 $n$ 个元素都塞进堆里（空间 $O(n)$ 且时间退化到 $O(n \log n)$）。正确逻辑是**堆顶充当淘汰守门员**：留前 K 大就要随时踢掉 K+1 个里最小的，所以用小顶堆。
3. **215 快速选择遭遇海量重复元素 TLE**：普通的单路 Lomuto 划分或基础双路划分在面对全等数组（如 5 万个 `1`）时会退化成 $O(n^2)$。必须使用**随机选枢轴 + 三路荷兰国旗划分（`< pivot`、`== pivot`、`> pivot`）**，全等数组一遍 $O(n)$ 直接命中。
4. **`PriorityQueue` 不会监听堆内可变对象的键值变更**：如果把 `Map` 的 key 放入堆里按外部 `freq.get(key)` 排序，必须在所有频次统计**完全结束**后再入堆；切忌边遍历边改频次同时操作堆，更推荐把不可变二元组 `new int[]{num, count}` 存入堆，还能减少下沉时的哈希查找开销。
5. **中位数求均值防 `int` 相加溢出与整除**：`(maxHeap.peek() + minHeap.peek()) / 2` 会先做整数除法丢掉 `.5`；写成 `(maxHeap.peek() + minHeap.peek()) / 2.0` 虽然转成浮点，但若两数接近 `Integer.MAX_VALUE` 相加依然先溢出 `int`。最稳妥写法是 `((long) maxHeap.peek() + minHeap.peek()) / 2.0`。

---

## 二、逐题精讲

### 215. 数组中的第K个最大元素（中等 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `nums`（$1 \le k \le n \le 10^5$，$-10^4 \le nums[i] \le 10^4$），返回数组中排序后的第 `k` 个最大元素（注意重复元素各自占名次，如 `[3,2,3,1,2,4,5,5,6]` 第 4 大是 `4`），要求尽量设计 $O(n)$ 时间算法。
- **解题思路与洞察**：
  - **朴素暴力**：直接 `Arrays.sort(nums)` 取 `nums[n - k]`，时间 $O(n \log n)$，对不关心的另外 $n - 1$ 个元素的相对顺序做了大量无用功。
  - **思路一（小顶堆，适合流式与 $k \ll n$）**：维护一个容量不超过 `k` 的小顶堆，遍历数组时如果堆未满或当前值大于堆顶就替换入堆；遍历结束时堆内保留了全局最大的 `k` 个数，堆顶就是第 `k` 大，时间 $O(n \log k)$、空间 $O(k)$。
  - **思路二（随机化三路快速选择，面试最爱考的均摊 $O(n)$ 解）**：第 `k` 大等价于升序数组下标 `target = n - k`。借鉴快排的划分思想，随机选一个 `pivot`，但每次只进入包含 `target` 的那一侧区间，舍弃另一侧，期望总工作量为 $n + \frac{n}{2} + \frac{n}{4} + \dots = 2n = O(n)$。为了彻底免疫「大量重复元素导致退化 $O(n^2)$」的经典卡点用例，采用**荷兰国旗三路划分**：把区间划成 `< pivot`、`== pivot`、`> pivot` 三段，只要 `target` 落在相等区间 `[lt, gt]` 就直接秒返回！
- **最优解法（Java 17 · 解法一：迭代随机化三路快速选择，均摊 $O(n)$ 时间、$O(1)$ 空间）**：
```java
import java.util.Random;

class Solution {
    private final Random rand = new Random();

    public int findKthLargest(int[] nums, int k) {
        int n = nums.length;
        int target = n - k; // 第 k 大等价于升序后下标 n - k
        int left = 0, right = n - 1;

        while (left <= right) {
            // 随机选择枢轴，避免有序/逆序数组触发最坏 O(n^2)
            int pivot = nums[left + rand.nextInt(right - left + 1)];

            // 荷兰国旗三路划分，维持循环不变量：
            // [left, lt - 1]  严格 < pivot
            // [lt, i - 1]     等于 pivot
            // [gt + 1, right] 严格 > pivot
            int lt = left, i = left, gt = right;
            while (i <= gt) {
                if (nums[i] < pivot) {
                    swap(nums, lt++, i++);
                } else if (nums[i] > pivot) {
                    swap(nums, i, gt--);
                    // 注意：i 不自增，因为从 gt 换过来的元素还未检查
                } else {
                    i++;
                }
            }

            if (target < lt) {
                right = lt - 1;
            } else if (target > gt) {
                left = gt + 1;
            } else {
                // target 落在等于区 [lt, gt] 内，直接命中答案
                return pivot;
            }
        }
        return -1; // 题目保证 1 <= k <= n，不会执行到此
    }

    private void swap(int[] nums, int i, int j) {
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
}
```
- **追问/进阶解法（Java 17 · 解法二：大小为 K 的小顶堆，适合不可改原数组与流式数据）**：
```java
import java.util.PriorityQueue;

class Solution {
    public int findKthLargest(int[] nums, int k) {
        // 维护大小为 k 的小顶堆，堆顶始终是当前已见元素中的第 k 大
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(k);
        for (int num : nums) {
            if (minHeap.size() < k) {
                minHeap.offer(num);
            } else if (num > minHeap.peek()) {
                minHeap.poll();
                minHeap.offer(num);
            }
        }
        return minHeap.peek();
    }
}
```
  - **高频追问（手写堆不用 `PriorityQueue`）**：若面试官要求手写堆，复用上方模板 C 对原数组做 $O(n)$ 原地建大顶堆，再执行 `k - 1` 次「堆顶与堆尾交换 + `heapSize--` + `siftDown(0)`」，最后返回 `nums[0]`，时间 $O(n + k \log n)$、空间 $O(1)$。
- **复杂度分析**：
  - 随机化三路快速选择：期望时间复杂度 $O(n)$（最坏理论 $O(n^2)$ 但随机化下概率趋近于 0，全等数组严格 $O(n)$）；迭代写法空间复杂度 $O(1)$（若写成递归则为期望 $O(\log n)$ 栈空间）。
  - 小顶堆法：时间复杂度 $O(n \log k)$，每个元素至多触发一次大小为 `k` 的堆调整；空间复杂度 $O(k)$。
- **易错点与边界条件**：
  1. **三路划分中 `nums[i] > pivot` 分支误写 `i++`**：从 `gt` 交换过来的新元素尚未经过判断，若递增 `i` 会直接漏检导致划分错误；而 `nums[i] < pivot` 分支中 `lt <= i`，被换过来的 `nums[lt]` 必然是已扫描过的 `== pivot` 元素（或自身），所以可以安全 `i++`。
  2. **第 `k` 大与升序下标换算错位**：升序数组中第 1 大在 `n - 1`，第 `k` 大在 `n - k`（不是 `k - 1`，也不是 `n - k - 1`）。
  3. **随机枢轴忘记加偏移量 `left`**：`rand.nextInt(right - left + 1)` 返回的是 `[0, right - left]`，必须加上 `left` 才是当前子区间下标，否则死循环或越界。
- **同类题与大厂变式**：
  - **912. 排序数组（中等 · 字节必手撕）**：把本题三路划分同时递归左右两侧即成工业级随机化三路快排，也可配合模板 C 写手写堆排序。
  - **973. 最接近原点的 K 个点（中等 · 美团/阿里高频）**：按欧氏距离平方 `x*x + y*y` 求前 K 小；用大小为 K 的**大顶堆**（$O(n \log k)$）或快速选择（$O(n)$），无需开平方避免浮点误差。
  - **剑指 Offer 40 / LCR 159. 库存管理 III（最小的 K 个数）**：与 215 完全对称，求前 K 小只需大顶堆或快速选择把前 `k` 个元素留在左半区即可。
  - **703. 数据流中的第 K 大元素（简单）**：215 的流式在线版本；由于每次 `add` 都要立刻查第 K 大，不能用快速选择，必须常驻一个大小为 K 的小顶堆。
- **30 秒面试口述模板**：
  > 「这道题有两种最经典的方案，取决于场景。如果是静态数组且允许原地修改，最优解是**随机化三路快速选择**：把第 `k` 大转成升序下标 `n - k`，每轮随机选枢轴做荷兰国旗三路划分，只往目标所在一侧收敛，既能做到均摊 $O(n)$ 时间、$O(1)$ 空间，又能彻底规避大量重复元素导致的退化。如果是流式海量数据或者不让改原数组，就用**大小为 `k` 的小顶堆**，$O(n \log k)$ 时间、$O(k)$ 空间拿下。您更希望我先手撕哪一种？」

---

### 347. 前 K 个高频元素（中等 · 面试频率 ★★★）

- **一句话题意**：给定整数数组 `nums`（$1 \le n \le 10^5$）和整数 `k`（$1 \le k \le$ 不同元素个数），返回出现频率前 `k` 高的元素（顺序任意，答案保证唯一），进阶要求时间复杂度必须**优于 $O(n \log n)$**。
- **解题思路与洞察**：
  - **朴素暴力**：先用 `HashMap` 统计频次（$O(n)$），再将所有 `(num, freq)` 放入列表按频次全量排序取前 `k` 个，时间 $O(n \log n)$，不满足进阶要求。
  - **核心瓶颈**：全量排序把第 `k+1` 到第 `m` 名之间的相对顺序也排了，而且基于比较的排序存在 $\Omega(m \log m)$ 下界。
  - **最优洞察一（桶排序，严格 $O(n)$）**：任何元素的出现次数都不可能超过数组长度 `n`，频次天然落在离散有限区间 `[1, n]`！建一个长度为 `n + 1` 的桶数组 `buckets`，令 `buckets[f]` 存放所有出现恰好 `f` 次的元素，最后从高到低倒序扫桶收满 `k` 个即可，直接打破比较排序下界，严格 $O(n)$！
  - **最优洞察二（小顶堆，$O(n \log k)$，大厂分布式场景必考）**：若频次上界极大或数据来自分布式多机流，桶数组会爆内存；此时用大小为 `k` 的小顶堆维护当前频率最高的 `k` 个二元组 `{num, count}`，仅占用 $O(k)$ 堆空间，且天然支持多节点局部 Top-K 归并。
- **最优解法（Java 17 · 解法一：哈希表 + 桶排序，严格 $O(n)$ 时间）**：
```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        // 1. 统计每个元素的出现频次
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.merge(num, 1, Integer::sum);
        }

        // 2. 以频次作为桶下标（任意元素频次必在 [1, nums.length] 之间）
        @SuppressWarnings("unchecked")
        List<Integer>[] buckets = new List[nums.length + 1];
        for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
            int count = entry.getValue();
            if (buckets[count] == null) {
                buckets[count] = new ArrayList<>();
            }
            buckets[count].add(entry.getKey());
        }

        // 3. 从高频桶往低频桶倒序收集，满 k 个立即停止
        int[] res = new int[k];
        int idx = 0;
        for (int f = nums.length; f >= 1 && idx < k; f--) {
            if (buckets[f] != null) {
                for (int num : buckets[f]) {
                    res[idx++] = num;
                    if (idx == k) {
                        break;
                    }
                }
            }
        }
        return res;
    }
}
```
- **追问/进阶解法（Java 17 · 解法二：哈希表 + 大小为 K 的小顶堆，$O(n \log k)$）**：
```java
import java.util.Comparator;
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.merge(num, 1, Integer::sum);
        }

        // 堆中存二元组 [num, count]，按 count 建小顶堆，避免比较时重复查哈希表与减法溢出
        PriorityQueue<int[]> minHeap = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
        for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
            int num = entry.getKey();
            int count = entry.getValue();
            if (minHeap.size() < k) {
                minHeap.offer(new int[]{num, count});
            } else if (count > minHeap.peek()[1]) {
                minHeap.poll();
                minHeap.offer(new int[]{num, count});
            }
        }

        int[] res = new int[k];
        // 倒序填入还能顺便让结果按频次从高到低输出
        for (int i = k - 1; i >= 0; i--) {
            res[i] = minHeap.poll()[0];
        }
        return res;
    }
}
```
- **复杂度分析**：
  - 桶排序：时间复杂度 $O(n)$，建表、入桶、扫桶均为线性遍历；空间复杂度 $O(n)$，哈希表与长度为 `n + 1` 的桶数组均为 $O(n)$。
  - 小顶堆：时间复杂度 $O(n + m \log k) = O(n \log k)$（$m$ 为不同元素个数）；空间复杂度 $O(m + k) = O(n)$（哈希表占 $O(m)$，堆占 $O(k)$）。
- **易错点与边界条件**：
  1. **桶数组长度错开成 `nums.length`**：当整个数组全是同一个数（如 `[1, 1, 1]`）时，最大频次等于 `nums.length`，数组长度必须为 `nums.length + 1`（合法下标 `0..n`），否则 `buckets[count]` 直接抛出 `ArrayIndexOutOfBoundsException`。
  2. **同一频次桶内有多个元素**：不能假设每个频次只有一个数，因此 `buckets[f]` 必须是 `List<Integer>` 而不能是 `int[]`，且内层遍历桶元素时最好加 `if (idx == k) break;` 防越界（虽然本题保证答案唯一，但养成防御性习惯在变式题里能救命）。
  3. **Java 后端高频场景追问（100GB 日志找 Top 100 热词）**：单机内存放不下完整 `HashMap` 时，不能直接套本题内存解法——应先对词做 `hash(word) % M` 哈希分片写入 `M` 个小文件（保证相同词必在同一文件），逐个小文件在内存统计频次并维护全局大小为 100 的小顶堆，或用分布式 MapReduce 思路归并。
- **同类题与大厂变式**：
  - **692. 前K个高频单词（中等 · 字节/美团极高频）**：与 347 几乎一致，但增加了**频次相同时按字典序升序排**的硬性要求！小顶堆的比较器要反着写：频次小的放堆顶先淘汰；频次相同时字典序**大**的放堆顶先淘汰（`b.compareTo(a)`），最后倒序弹出即得正解。
  - **451. 根据字符出现频率排序（中等）**：输出整个重排后的字符串；完全复刻本题桶排序思路，从高频桶往低频桶逐个重复 `f` 次拼入 `StringBuilder`，严格 $O(n)$。
  - **215. 数组中的第K个最大元素（中等）**：把「按频次取 Top-K」退化成「按数值取第 K 大」，同样的快速选择 / 小顶堆双套路。
- **30 秒面试口述模板**：
  > 「这道题第一步先用 `HashMap` 做 $O(n)$ 频次统计，第二步有两种优于 $O(n \log n)$ 的取 Top-K 方案。如果单机内存充足、追求最优理论复杂度，我会用**桶排序**：因为频次不会超过数组长度 `n`，把频次当下标挂到长度为 `n+1` 的桶数组里，再从后往前收满 `k` 个，严格 $O(n)$。如果面试场景是超大规模数据流或需要分布式汇总，我会改用**大小为 `k` 的小顶堆**，时间 $O(n \log k)$，堆空间仅 $O(k)$。」

---

### 295. 数据流的中位数（困难 · 面试频率 ★★★）

- **一句话题意**：设计数据结构 `MedianFinder`，支持动态添加整数 `addNum(int num)`（$-10^5 \le num \le 10^5$，总调用次数 $\le 5 \times 10^4$）以及随时返回当前全部元素的中位数 `findMedian()`（偶数个时取中间两数平均值）。
- **解题思路与洞察**：
  - **朴素暴力**：用数组存所有数，每次 `findMedian()` 排序需 $O(n \log n)$；或每次 `addNum()` 用二分插入维护有序数组，数组搬移仍需 $O(n)$，在 $5 \times 10^4$ 次调用下最坏达 $O(n^2)$。
  - **核心瓶颈**：求中位数根本不需要知道整个有序序列的完整顺序，我们**只关心正中间那 1 个（或 2 个）元素**！
  - **最优洞察（对顶堆）**：把有序数据流从正中间一刀劈成两半——
    - 左半区（较小的一半）放进**大顶堆 `maxHeap`**，堆顶是左半区最大值；
    - 右半区（较大的一半）放进**小顶堆 `minHeap`**，堆顶是右半区最小值。
    - 始终维护两条铁律：① **顺序铁律**：`maxHeap.peek() <= minHeap.peek()`；② **平衡铁律**：`maxHeap.size()` 要么等于 `minHeap.size()`，要么恰好比 `minHeap.size()` 多 `1`。
    - 这样 `findMedian()` 永远只需 $O(1)$ 看两个堆顶！而 `addNum()` 用**先塞对方堆过滤、再把对方堆顶转交己方堆**的中转写法，无需繁琐地分类讨论 `num` 落在哪一侧，天然同时满足两条铁律！

```mermaid
flowchart LR
    subgraph Left["左半区: 大顶堆 maxHeap (较小的一半)"]
        L1["堆顶 = 左半区最大值"]
    end
    subgraph Right["右半区: 小顶堆 minHeap (较大的一半)"]
        R1["堆顶 = 右半区最小值"]
    end
    L1 -- "恒满足 maxHeap.peek() <= minHeap.peek()" --> R1
```

- **最优解法（Java 17 · 对顶堆中转写法，零边界漏洞）**：
```java
import java.util.Comparator;
import java.util.PriorityQueue;

class MedianFinder {
    // 左半区：大顶堆，存较小的一半，size == minHeap.size() 或 minHeap.size() + 1
    private final PriorityQueue<Integer> maxHeap;
    // 右半区：小顶堆，存较大的一半
    private final PriorityQueue<Integer> minHeap;

    public MedianFinder() {
        // 用 Comparator.reverseOrder() 替代 (a, b) -> b - a，彻底规避 int 减法溢出
        this.maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        this.minHeap = new PriorityQueue<>();
    }

    public void addNum(int num) {
        if (maxHeap.size() == minHeap.size()) {
            // 两堆等大 -> 目标让 maxHeap 多 1 个
            // 先丢进 minHeap 筛选出右半区最小者，再转交 maxHeap，保证左堆所有数 <= 右堆所有数
            minHeap.offer(num);
            maxHeap.offer(minHeap.poll());
        } else {
            // maxHeap 比 minHeap 多 1 个 -> 目标让两堆恢复等大
            // 先丢进 maxHeap 筛选出左半区最大者，再转交 minHeap
            maxHeap.offer(num);
            minHeap.offer(maxHeap.poll());
        }
    }

    public double findMedian() {
        if (maxHeap.size() > minHeap.size()) {
            return maxHeap.peek();
        }
        // 转 long 再相加除 2.0，防止两数逼近 Integer.MAX_VALUE 时 int 加法溢出
        return ((long) maxHeap.peek() + minHeap.peek()) / 2.0;
    }
}
```
- **追问/进阶要点（力扣官方两大经典 Follow-up，大厂二面常问）**：
  1. **进阶一：如果数据流中所有整数都在 `[0, 100]` 范围内，如何优化？**
     - 改用 `int[101] buckets` 统计每个值出现次数 + `int total` 记录总数。`addNum(num)` 只需 `buckets[num]++; total++;` 严格 $O(1)$；`findMedian()` 从 `0` 扫到 `100` 累计前缀计数，找到第 `(total + 1) / 2` 和第 `(total + 2) / 2` 个数取平均，严格 $O(101) = O(1)$ 时间与 $O(1)$ 空间！
  2. **进阶二：如果数据流中 99% 的整数都在 `[0, 100]` 范围内，如何优化？**
     - `[0, 100]` 仍用 `int[101]` 桶数组；对 `< 0` 的离群值记录 `lessCount`（若极端情况下中位数可能落在 `< 0` 区间，则外挂一个 `TreeMap<Integer, Integer>` 存离群值频次）；对 `> 100` 的离群值记录 `greaterCount`（同理可外挂 `TreeMap`）。因为 99% 数据落桶内，中位数几乎 100% 落在 `[0, 100]`，查询依然 $O(1)$ 且大幅节省内存！
- **复杂度分析**：`addNum` 时间复杂度 $O(\log n)$（最多 3 次堆操作：2 次 `offer` + 1 次 `poll`）；`findMedian` 时间复杂度 $O(1)$；空间复杂度 $O(n)$，两个堆合计存储数据流中所有 $n$ 个元素。
- **易错点与边界条件**：
  1. **中转方向写反导致破坏大小有序性**：当两堆等大、目标让 `maxHeap` 变大时，必须先 `minHeap.offer(num)` 再把 `minHeap.poll()` 给 `maxHeap`！如果反过来直接 `maxHeap.offer(num)`，一旦 `num` 比 `minHeap.peek()` 还大，就会出现「左堆顶 > 右堆顶」的灾难性错误。
  2. **比较器溢出与平均值整除**：大顶堆切忌 `(a, b) -> b - a`；偶数个元素求均值切忌 `(a + b) / 2`（整数除法会截断 `.5`）和 `(a + b) / 2.0`（大数相加先溢出 `int`），必须 `((long) a + b) / 2.0`。
  3. **只有 1 个元素时调用 `findMedian()`**：首次 `addNum(x)` 时两堆都空（`0 == 0`），`x` 先进 `minHeap` 立刻被弹出塞进 `maxHeap`，此时 `maxHeap.size() == 1 > minHeap.size() == 0`，`findMedian()` 直接返回 `maxHeap.peek()`，不会对空的 `minHeap` 调用 `peek()`。
- **同类题与大厂变式**：
  - **480. 滑动窗口中位数（困难 · 字节/腾讯压轴）**：在 295 基础上增加了「窗口滑出时删除任意旧元素」；Java `PriorityQueue.remove(obj)` 是 $O(n)$ 会超时，标解是**对顶堆 + 延迟删除哈希表（`HashMap<Integer, Integer> delayed`）**，额外记录两堆的逻辑有效大小 `smallSize` / `largeSize`，仅当待删元素浮到堆顶时才真正 `poll()` 清理（`prune`）。
  - **502. IPO（困难）**：启动资金有限条件下最多做 `k` 个项目求最大资本；按所需启动资金排序（或小顶堆），把当前买得起的项目利润全部推入大顶堆，贪心取利润最大者。
  - **23. 合并 K 个升序链表（困难）**：维护大小为 `k` 的小顶堆，每次弹出最小头节点并将其 `next` 补入堆，时间 $O(N \log k)$。
- **30 秒面试口述模板**：
  > 「动态求中位数不需要全量有序，只需要快速拿到正中间的一到两个元素，所以最优解是**对顶堆**。我用大顶堆 `maxHeap` 存较小的一半，用小顶堆 `minHeap` 存较大的一半，始终保持左堆元素全小于等于右堆，且左堆数量等于右堆或比右堆多 1。为了不写一堆容易错的大小判断，插入时我采用**跨堆中转**：要给左堆加人就先丢进右堆过滤再把右堆顶挪给左堆，反之亦然。这样插入 $O(\log n)$、查中位数 $O(1)$。如果数据集中在 `[0, 100]`，还可以进一步优化成 $O(1)$ 的桶计数。」

---

## 三、专题一页纸速记表

| 题号 | 题名 | 核心方法 | 一句话记忆锚点 | 复刷优先级 |
| :--- | :--- | :--- | :--- | :--- |
| 215 | 数组中的第K个最大元素 | 随机化三路快选 / 小顶堆 | 静态选三路快选防全等退化；流式选大小为 K 的小顶堆守门槛 | P0（面试 Top 3 必背） |
| 347 | 前 K 个高频元素 | 哈希表 + 桶排序 / 小顶堆 | 频次不超 `n` 直接开 `n+1` 桶倒序收；大数据流改大小 K 小顶堆 | P0（高频后端场景） |
| 295 | 数据流的中位数 | 对顶堆（大顶堆 + 小顶堆） | 左大右小控差值 $\le 1$，插入先丢对方堆中转再弹顶回己方 | P0（困难高性价比必背） |
