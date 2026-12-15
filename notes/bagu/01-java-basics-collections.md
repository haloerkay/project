# 01. Java 基础与集合高频八股（可直接背诵版）

> **适用口径**：主流生产版本 **JDK 17**（文中涉及 JDK 6/7/8/9/11/18+ 演进差异处均已明确标注），结合 Spring Boot 3.5.4 与 EchoFrame 真实源码（`EchoFrame/`，包名 `com.orangecode.tianmu`，tree `694bf26`）。  
> **使用方式**：面试前按 `★★★ -> ★★ -> ★` 顺序脱稿口述【直接背诵版】，再自我拷打【面试官追问与深挖】，最后用【如何引到项目上】把话题自然拉进自己的源码主场。

---

## 专题知识框架

```mermaid
flowchart TD
    Root["Java 基础与集合核心体系 (JDK 17)"]

    Root --> Lang["一、语言核心与面向对象"]
    Root --> ListQueue["二、线性与有序集合"]
    Root --> MapSet["三、哈希、红黑树与并发集合"]
    Root --> Safety["四、迭代器安全与工具类陷阱"]

    Lang --> OOP["OOP 特性 / 接口 vs 抽象类 / 值传递"]
    Lang --> Obj["== / equals / hashCode 契约与深浅拷贝"]
    Lang --> StrBox["String 不可变与常量池 / 包装类缓存"]
    Lang --> Adv["异常与 try-with-resources / 泛型擦除"]
    Lang --> Dyn["反射 / JDK 与 CGLIB 动态代理 / JDK 17 record"]

    ListQueue --> ArrList["ArrayList (1.5倍扩容) vs LinkedList"]
    ListQueue --> DequePQ["ArrayDeque (循环数组) / PriorityQueue (小顶堆)"]
    ListQueue --> COW["CopyOnWriteArrayList (读无锁写复制)"]

    MapSet --> HM["HashMap (扰动 / 2倍扩容 / 树化8与64 / 并发风险)"]
    MapSet --> CHM["ConcurrentHashMap (JDK7分段锁 vs JDK8 CAS+synchronized / size计数 / 禁null)"]
    MapSet --> LHM["LinkedHashMap (插入序 vs 访问序 LRU)"]
    MapSet --> TM["TreeMap & TreeSet (红黑树 / Comparable vs Comparator)"]
    MapSet --> HS["HashSet & EnumMap & EnumSet"]

    Safety --> Fail["fail-fast (modCount) vs fail-safe (快照/弱一致)"]
    Safety --> UtilTrap["Arrays.asList / subList / List.of / toArray 陷阱"]
    Safety --> StreamSer["Stream 与 Lambda 原理 / Serializable 演进"]
```

---

## 项目高频联动 Top 5

1. **聊到 `TreeMap` / `TreeSet` 排序**：面试官问“红黑树集合你在项目里真用过吗？”→ 引出 EchoFrame 弹幕批量落库时，用 `TreeSet<Long>` 将批次涉及的 `videoId` 升序排列后再依次 `SELECT ... FOR UPDATE` 加行锁，并用 `TreeMap<Long, Integer>` 同序更新 `video_stats`，降低并发竞争与死锁风险（[BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L40-L56)）。
2. **聊到 `ConcurrentHashMap` 与 `HashMap` 线程安全**：面试官追问“高并发长连接下房间和连接怎么存？”→ 引出 EchoFrame 用外层 `ConcurrentHashMap<Long, Room>` 的 `compute()` / `computeIfPresent()` 管理房间生命周期，房间内普通 `HashMap` 收敛在 `synchronized (room)` 锁内，投递侧按 Netty `EventLoop` 分片无锁遍历（[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L32-L169)）。
3. **聊到 `LinkedHashMap` 与 LRU / 公平调度**：面试官问“除了手写 LRU，项目里用过 `LinkedHashMap` 吗？”→ 举两个真实案例：`MediaThumbnails` 用 `accessOrder=true` 实现 16MiB 字节预算 LRU 缩略图缓存（[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L22-L50)），`BulletWriteScheduler` 用插入有序 `LinkedHashMap` 摘除重插队尾实现多视频防饥饿轮询（[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L44-L184)）。
4. **聊到反射、动态代理与 Spring AOP**：面试官问“JDK 代理和 CGLIB 区别？`@Transactional` 啥时候失效？”→ 引出 EchoFrame 中 `BulletIngestionService.persist()` 同类调用 `persistBatch()` 的代理边界，以及全项目显式配 `rollbackFor = Exception.class` 的事务习惯（[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L32)）。
5. **聊到 `Collections`/`Arrays` 陷阱与 `try-with-resources`**：面试官问“`subList` 内存泄漏和流未关闭怎么避坑？”→ 引出 `BulletWindows.read()` 用 `List.copyOf(rows.subList(...))` 切断原列表引用（[BulletWindows.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L26)），以及 `MediaController` 流式传输 MinIO 对象时用 `try-with-resources` 自动释放 `GetObjectResponse`（[MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L108-L115)）。

---

## 高频必背核心题（★★★）

### Q1. `HashMap` 的底层数据结构是什么？JDK 1.7 和 JDK 1.8 有哪些核心变化？（★★★）

- **【直接背诵版】**：
  `HashMap` 在 JDK 1.8 及之后底层是**数组 + 链表 + 红黑树**，目标是把增删查均摊复杂度控制在 $O(1)$，并在极端冲突下用红黑树兜底 $O(\log n)$。和 JDK 1.7 相比有四点核心变化：1. **引入红黑树**，解决 JDK 1.7 纯链表冲突严重时退化为 $O(n)$ 的问题；2. **链表由头插法改为尾插法**，避免多线程扩容反转链表形成环导致死循环；3. **扰动函数简化**，由 4 次位运算简化为 1 次 `h ^ (h >>> 16)`；4. **扩容重定位优化**，不再重算 hash，仅看 `(e.hash & oldCap)` 新增高位是 0 还是 1，直接决定留在原槽位还是迁到 `原下标 + oldCap`。

- **【面试官追问与深挖】**：
  1. **为什么不用 AVL 树或 B+ 树代替红黑树？** AVL 树是严格平衡树（左右子树高度差 $\le 1$），插入删除旋转代价大，而 `HashMap` 读写都很频繁，红黑树只保证最长路径不超过最短路径 2 倍，综合性能更优；B+ 树面向磁盘页减少 I/O，内存中节点扇出大反而浪费空间。
  2. **红黑树退化成链表的阈值是多少？为什么不是 8 而是 6？** 退化阈值 `UNTREEIFY_THRESHOLD = 6`；中间留出 7 作为缓冲带，防止节点数在 8 附近反复增删时频繁触发“树化与退化”的性能抖动。
  3. **JDK 1.8 中 `HashMap` 数组的初始化时机是什么？** 懒加载机制，无参构造仅设置负载因子 `0.75`，`table` 为 `null`，直到首次 `put()` 才通过 `resize()` 初始化默认容量 16 的数组。

- **【如何引到项目上】**：
  EchoFrame 构建评论树时用两个 `HashMap` 分别索引顶级评论和子评论，把嵌套查父节点压成线性遍历加 $O(1)$ 查表（[CommentServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CommentServiceImpl.java#L151-L175)）。

---

### Q2. 详细说说 `HashMap` 的 `put()` 流程，以及扰动函数、负载因子 0.75、树化阈值 8 与 64 分别是怎么来的？（★★★）

- **【直接背诵版】**：
  `put()` 核心流程分五步：1. 对 key 算扰动哈希 `(h = key.hashCode()) ^ (h >>> 16)`（`null` 为 0）；2. 若 `table` 为空先 `resize()` 初始化 16 槽位；3. 用 `(n - 1) & hash` 定位下标，空槽直接插入新 `Node`；4. 槽位非空时，先比对头节点，相等则覆写，若为 `TreeNode` 走红黑树插入，否则遍历链表尾插，链长达到 8 调 `treeifyBin()`（表长 `< 64` 优先扩容，`>= 64` 才树化）；5. 插入新节点后若 `++size > threshold`（`capacity * 0.75`）就 2 倍扩容。参数依据：负载因子 `0.75` 是空间与冲突的折中；该系数下按泊松分布，单个桶链长到 8 的概率不到千万分之一，因此用 8 树化、64 防小表误树化。

- **【面试官追问与深挖】**：
  1. **扰动函数为什么把高 16 位右移异或到低 16 位？** 容量较小时 `(n - 1) & hash` 只用低几位，高位不参与容易扎堆冲突；高 16 位异或低 16 位能把高位特征混入低位，且异或结果 0/1 概率各 50%，比与/或更均衡。
  2. **负载因子设成 0.5 或 1.0 会怎样？** 0.5 冲突少但一半空间浪费且扩容频繁；1.0 空间利用率高但冲突大增、查询变慢；0.75 在 $\ln 2 \approx 0.693$ 附近兼顾两者。
  3. **已知要存 100 个元素，初始化 `HashMap` 容量该传多少？** 不能传 100（`tableSizeFor(100) = 128`，阈值 `96 < 100` 仍会扩容）；应按 `(int)(expectedSize / 0.75f) + 1` 传 134（向上取 256）；JDK 19 起官方已提供 `HashMap.newHashMap(100)`。

- **【如何引到项目上】**：
  EchoFrame 在热点视频详情回填 Redis Hash 时用 `HashMap` 组装 18 个字段（[VideoServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L243-L260)）；我复核源码时发现这里超过默认阈值 12，显式传容量 32 可避免一次扩容（改进建议）。

---

### Q3. `HashMap` 为什么容量必须是 2 的幂次？扩容机制具体是怎样的？（★★★）

- **【直接背诵版】**：
  容量强制为 2 的幂次有三个原因：1. **位运算替代取模更高效**，当容量 $n = 2^k$ 时，`hash % n` 等价于 `(n - 1) & hash`，省去除法开销；2. **保证散列均匀**，$n - 1$ 的二进制低位全为 `1`，如果容量不是 2 的幂（如 15 减 1 为 `1110`），最低位恒为 0，所有奇数槽位永远无法命中，浪费空间并加剧冲突；3. **让 JDK 1.8 扩容搬迁极快**，容量翻倍为 `oldCap << 1` 后掩码只是高位多一位 `1`，节点只需按 `(e.hash & oldCap) == 0` 拆成低位与高位两组，分别留在原下标 `j` 或移至 `j + oldCap`，无须重算 hash。

- **【面试官追问与深挖】**：
  1. **构造时传入非 2 次幂容量（如 17），`HashMap` 怎么处理？** 通过 `tableSizeFor(cap)` 对 `cap - 1` 依次右移 1、2、4、8、16 位并按位或，把最高有效位以下全填为 1，再加 1 得到大于等于 `cap` 的最小 2 次幂（17 变成 32）。
  2. **JDK 1.8 扩容拆分链表如何保持原相对顺序？** 维护 `loHead`/`loTail` 和 `hiHead`/`hiTail` 两对指针尾插分流，遍历完直接挂到 `newTab[j]` 和 `newTab[j + oldCap]`，避免了 JDK 1.7 头插反转链表导致的成环问题。
  3. **容量达到上限 `MAXIMUM_CAPACITY`（`1 << 30`）后继续 `put` 会怎样？** `resize()` 会直接将 `threshold` 置为 `Integer.MAX_VALUE` 后返回，不再扩容，新元素继续挂入现有桶。

---

### Q4. `HashMap` 为什么不是线程安全的？JDK 1.7 和 JDK 1.8 分别会出现什么并发问题？（★★★）

- **【直接背诵版】**：
  `HashMap` 的读写和扩容全都没有加锁或 `volatile` 同步，多线程并发写会破坏内部结构：1. **JDK 1.7 最典型的是并发扩容死循环**，由于采用头插法搬迁链表，两个线程同时扩容可能把相邻节点 `next` 指针互相指向形成环形链表，后续 `get()` 命中该桶就会死循环打满 CPU；2. **JDK 1.8 改尾插消除了链表成环，但仍有三大并发隐患**：一是**数据覆盖**，两线程同时往同一空槽或链表尾部写入导致前一次写入丢失；二是 **`++size` 非原子**导致元素计数偏小；三是并发扩容或树旋转破坏指针，导致读到半迁移数据、抛 `ConcurrentModificationException` 甚至结构损坏。多线程写必须用 `ConcurrentHashMap` 或外层加锁。

- **【面试官追问与深挖】**：
  1. **只读不写的多线程场景可以用 `HashMap` 吗？** 可以，前提是该 Map 经由安全发布（如存入 `final` 字段、`static` 初始化块或经同步屏障发布）之后再也不发生任何修改，否则仍有可见性风险。
  2. **JDK 1.8 改尾插后，并发写 `HashMap` 真的不会再导致 CPU 飙升吗？** 并非如此：链表迁移不再成环，但如果并发修改触发红黑树旋转，仍可能破坏 `TreeNode` 父子指针引发死循环或 `ClassCastException`，因此严禁多线程并发写 `HashMap`。

- **【如何引到项目上】**：
  EchoFrame 广播模块用外层 `ConcurrentHashMap<Long, Room>` 管房间，把房间内普通 `HashMap<Channel, Shard>` 严格收敛在 `synchronized (room)` 内访问，兼顾安全与性能（[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L32-L75)、[join()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L141-L169)）。

---

### Q5. `ConcurrentHashMap` 的底层实现原理是什么？JDK 1.7 和 JDK 1.8 有什么区别？（★★★）

- **【直接背诵版】**：
  `ConcurrentHashMap` 是高并发首选线程安全 Map，JDK 1.8 对 JDK 1.7 做了架构级重构：1. **锁粒度细化到单桶**：JDK 1.7 采用 `Segment`（继承 `ReentrantLock`）分段锁，默认 16 段，并发度受段数限制；JDK 1.8 废弃 `Segment`，直接用 `Node[]` 数组，空槽写入靠 **`CAS`**，哈希冲突时仅用 **`synchronized` 锁住当前桶头节点**，并发度随扩容线性提升。2. **数据结构升级**：由分段数组加链表升级为“数组 + 链表 + 红黑树（`TreeBin` 封装）”。3. **读全程无锁**：依靠 `table` 和 `Node.val`/`next` 的 `volatile` 保证可见性。4. **多线程协助扩容**：已迁移槽位放入 `ForwardingNode`，其他写线程撞见会分领一段步长（最小 16 槽位）帮忙并发迁移。

- **【面试官追问与深挖】**：
  1. **JDK 1.8 为什么把 `ReentrantLock` 换成 `synchronized`？** 一是 JDK 6 后 `synchronized` 经过轻量级锁、锁消除等优化，低竞争下开销已不输 `ReentrantLock`；二是无需为每个桶额外维护继承 AQS 的锁对象，显著节省内存。
  2. **红黑树旋转时，无锁 `get()` 为什么不会读错？** 树桶头部放的是 `TreeBin` 代理节点，内部同时维护红黑树和双向链表及读写状态位；写线程改树结构时读线程可退化遍历双向链表，保证读始终无锁且安全。
  3. **`compute()` / `computeIfAbsent()` 使用时有什么死锁坑？** 切忌在 lambda 回调里递归修改同一个 `ConcurrentHashMap`；若新旧 key 落到同一槽位，JDK 8 会直接死循环/死锁，JDK 9+ 检测到则抛 `IllegalStateException("Recursive update")`。

- **【如何引到项目上】**：
  EchoFrame 两处核心路径都用了 `ConcurrentHashMap` 原子方法：`RoomBatchBroadcaster` 用 `compute()` / `computeIfPresent()` 原子管理房间建毁（[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L141-L200)）；`MediaThumbnails` 用 `putIfAbsent()` 合并同缩略图并发生成请求防重复跑 ffmpeg（[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L23-L40)）。

---

### Q6. `ConcurrentHashMap` 的 `size()` 是怎么计算的？为什么 key 和 value 都不能为 `null`？（★★★）

- **【直接背诵版】**：
  这两个问题都围绕高并发语义展开：1. **`size()` 的分段计数原理**：JDK 1.7 最多无锁汇总 2 次各段 `count`（比对 `modCount` 判稳），不稳才锁全段求和；JDK 1.8 借鉴 `LongAdder` 思想，维护 `baseCount` 与 `CounterCell[]` 数组，写线程先 CAS 改 `baseCount`，冲突则按线程探针哈希分散到某个 `CounterCell` 累加，调用 `size()` 时直接求和返回**弱一致近似值**（超 `int` 上限用 `mappingCount()`）。2. **禁止 `null` key/value 的原因**：为了**消除并发二义性**——并发下 `get(k)` 返回 `null` 时，无法区分是“key 不存在”还是“value 本身为 `null`”，因为再调 `containsKey(k)` 之间可能已被别的线程修改，无法保证原子语义。

- **【面试官追问与深挖】**：
  1. **`CounterCell` 为什么加 `@Contended` 注解？** 为了消除**伪共享（False Sharing）**——防止多个 CPU 核心并发修改落在同一 64 字节缓存行内的相邻 `CounterCell` 导致缓存行频繁失效，该注解通过字节填充让对象独占缓存行。
  2. **还有哪些常见集合禁止 `null`？** 并发集合如 `ConcurrentSkipListMap`、`ConcurrentLinkedQueue`、`ArrayBlockingQueue`，队列 `ArrayDeque`（`null` 表示队列为空），以及 JDK 9+ 不可变工厂 `List.of()`/`Map.of()`/`Set.of()` 均禁止 `null`。

- **【如何引到项目上】**：
  EchoFrame 统计高频弹幕吞吐与失败打点时，正是选用与 `ConcurrentHashMap` 分段计数同源的 `LongAdder`，避免单点 `AtomicLong` 高并发 CAS 自旋开销（[DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L32-L36)）。

---

### Q7. `==`、`equals()` 和 `hashCode()` 的区别是什么？为什么重写 `equals()` 必须重写 `hashCode()`？（★★★）

- **【直接背诵版】**：
  先区分三者职责：1. **`==`** 对基本类型比数值，对引用类型比对象内存地址；2. **`equals()`** 默认在 `Object` 中等价于 `==`，重写后用于比较对象的逻辑内容；3. **`hashCode()`** 返回 `int` 哈希码，供 `HashMap`/`HashSet` 等哈希集合快速定位槽位。Java 强制约定：**若 `a.equals(b)` 为 `true`，则 `a.hashCode()` 必须等于 `b.hashCode()`**（反之不必然，因为哈希碰撞允许不同对象同码）。如果只重写 `equals()` 不重写 `hashCode()`，两个逻辑相等的新建对象会沿用默认地址哈希算出不同桶下标，放入 `HashMap`/`HashSet` 后根本走不到 `equals()` 比对，直接导致去重失效或用等值 key 查不到数据。

- **【面试官追问与深挖】**：
  1. **把可变对象放进 `HashMap` 做 key，之后修改参与 `hashCode()` 的字段会怎样？** 哈希码变了但节点还留在旧桶，后续既 `get` 不到也 `remove` 不掉，造成事实上的逻辑内存泄漏，因此 key 应选 `String`/`Long`/`record` 等不可变类型。
  2. **`Objects.equals(a, b)` 比 `a.equals(b)` 好在哪？** 实现为 `(a == b) || (a != null && a.equals(b))`，先短路相同引用又避免 `a == null` 抛 NPE。
  3. **Java 17 `record` 和 Lombok `@Data` 生成 `equals`/`hashCode` 有何注意？** `record` 自动基于全部组件生成；`@Data` 默认 `callSuper = false`，类有继承时若忽略父类字段容易引发比较 Bug。

- **【如何引到项目上】**：
  EchoFrame 全局使用雪花 `Long` ID，权限校验与弹幕幂等载荷比对统一用 `Objects.equals()` 防 NPE 和 `==` 坑（[LikeServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/LikeServiceImpl.java#L110-L111)、[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L80-L81)）。

---

### Q8. `String` 为什么被设计成不可变？`String`、`StringBuilder`、`StringBuffer` 有什么区别？（★★★）

- **【直接背诵版】**：
  `String` 类本身是 `final`，底层数组 `private final`（JDK 8 是 `char[]`，JDK 9+ 改为 `byte[]` + `byte coder` 编码标记以省内存）且不暴露修改入口，因此严格不可变。这样设计有四大收益：1. **支撑字符串常量池复用**省内存；2. **安全缓存 `hash` 值**，适合做 `HashMap` key；3. **天然线程安全**无需加锁；4. **安全性**，防文件路径、SQL、类名在校验后被篡改。三者对比：`String` 不可变，频繁拼接产生大量临时对象；`StringBuilder` 可变且无锁，单线程性能最高，是局部拼接首选；`StringBuffer` 方法加了 `synchronized`，线程安全但吞吐略低。

- **【面试官追问与深挖】**：
  1. **`+` 号拼接一定比 `StringBuilder` 慢吗？** 单行拼接并不慢：JDK 8 编译为单个 `StringBuilder.append()`，JDK 9+ 改用 `invokedynamic` 调 `StringConcatFactory` 一次算总长分配拷贝；但**循环体内用 `+=`** 每轮仍可能建新对象，必须在循环外显式建 `StringBuilder`。
  2. **JDK 9 的 Compact Strings 省了多少内存？** 服务端大量字符串是纯 ASCII/JSON 键，以前 `char` 固定占 2 字节，JDK 9+ 对 `LATIN1` 字符仅占 1 字节，堆占用接近减半；含中文时自动切回 `UTF16`（2 字节）。
  3. **反射能强改 `String` 底层数组吗？** JDK 8 开 `setAccessible(true)` 可改（会污染常量池极危险）；JDK 17 强封装下未显式配置 `--add-opens` 直接抛 `InaccessibleObjectException`。

- **【如何引到项目上】**：
  EchoFrame 生成 6 位验证码时显式指定 `new StringBuilder(6)`（[RandomCodeUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/RandomCodeUtil.java#L15-L23)）；弹幕合帧广播则用基于 `StringBuilder` 的 `StringJoiner` 拼接批量 JSON 帧（[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L252-L261)）。

---

### Q9. 讲讲 Java 字符串常量池与 `String.intern()` 的原理，以及 `new String("abc")` 创建了几个对象？（★★★）

- **【直接背诵版】**：
  字符串常量池（StringTable）是 JVM 复用字面量的哈希表缓存。1. **位置演进**：JDK 6 在永久代（PermGen），容易引发永久代 OOM；从 JDK 7 起移至**堆内存（Heap）**，JDK 8+ 永久代改为元空间（Metaspace）后常量池依然留在堆里，便于 GC 及时回收。2. **`new String("abc")` 建几个对象**：若常量池此前无 `"abc"`，建 **2 个对象**（常量池字面量 + 堆中 `new` 实例）；若池中已有，只建 **1 个堆对象**。3. **`intern()` 演进**：JDK 7+ 调用 `s.intern()` 时，池中已有直接返回池引用；若无，不再像 JDK 6 那样复制对象，而是**直接把堆对象 `s` 的引用记入常量池并返回**，减少重复分配。

- **【面试官追问与深挖】**：
  1. **`String a = "ab"; String b = "a" + "b"; a == b` 是 `true` 吗？含变量呢？** 前者 `true`，编译期常量折叠直接指向常量池 `"ab"`；若 `String x = "a"; String c = x + "b";`，`c` 在运行期于堆中动态生成，`a == c` 为 `false`（除非 `x` 被 `final` 修饰为编译期常量）。
  2. **线上随意对高基数字符串调用 `intern()` 有什么风险？** StringTable 底层是固定桶数的 `Hashtable`（JDK 8+ 默认 60013 桶），把 UUID 或弹幕内容大量 `intern()` 会造成严重哈希冲突，拖慢查找并拉长 GC 扫描耗时。

---

### Q10. `ArrayList` 的底层原理和扩容机制是什么？和 `LinkedList` 有什么区别？（★★★）

- **【直接背诵版】**：
  `ArrayList` 底层是连续的 `Object[]` 动态数组，实现 `RandomAccess` 接口，特点是**随机访问 $O(1)$、尾部均摊插入 $O(1)$、中间增删需搬移元素为 $O(n)$**。扩容分三步：1. 无参构造时先指向空数组，**首次 `add()` 才懒初始化为容量 10**；2. 空间不足时按 **1.5 倍**扩容（`oldCap + (oldCap >> 1)`）；3. 通过 `Arrays.copyOf()` 调底层 `System.arraycopy()` 完成拷贝。对比 `LinkedList`：后者是双向链表，按索引查需 $O(n)$，中间插入也要先 $O(n)$ 寻址；且每个 `Node` 额外占对象头与前后指针，CPU 缓存局部性远不如数组。因此工程上绝大多数列表选 `ArrayList`，纯队列/栈选 `ArrayDeque`。

- **【面试官追问与深挖】**：
  1. **`ArrayList` 会自动缩容吗？** 不会；`remove()` 和 `clear()` 只把对应槽位置 `null` 辅助 GC，不缩小底层数组；需要释放大数组内存时需手动调用 `trimToSize()`。
  2. **预估容量构造 `new ArrayList<>(size)` 的收益是什么？** 已知结果集大小时一次分配到位，可避免多次 1.5 倍扩容引发的数组拷贝与废弃数组 GC。
  3. **`LinkedList` 尾插一定比 `ArrayList` 快吗？** 未必；数据量大且预分配容量时，`ArrayList` 顺序写连续内存极吃 CPU Cache，而 `LinkedList` 每次都要 `new Node` 分配堆对象并加剧 Young GC，实测常更慢。

- **【如何引到项目上】**：
  EchoFrame 在批消费与合帧热路径中均按已知大小预分配 `new ArrayList<>(size)`（[RocketMQConsumer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L51-L52)、[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L253)），而 FIFO 队列统一选 `ArrayDeque` 而非 `LinkedList`（[DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L57-L58)）。

---

### Q11. 反射的原理是什么？为什么反射慢？动态代理（JDK 动态代理 vs CGLIB）有什么区别，和 Spring AOP 是什么关系？（★★★）

- **【直接背诵版】**：
  反射是在运行期通过 `Class` 元数据动态获取类结构、构造对象和调用方法，是 Spring、MyBatis 等框架的基石。反射较慢主要是因为跳过编译期静态绑定需查元数据与校验访问权限、存在基本类型拆装箱与 `Object[]` 参数包装开销，且阻碍 JIT 内联。动态代理是 AOP 的实现载体：1. **JDK 动态代理**基于接口（`Proxy.newProxyInstance` + `InvocationHandler`），运行期生成实现目标接口的代理类，前提是目标类必须实现接口；2. **CGLIB 动态代理**基于继承，用 ASM 生成目标类的子类重写非 `final` 方法，靠 `FastClass` 索引绕过反射调用，但不能代理 `final` 类或 `final`/`private`/`static` 方法。Spring AOP（如 `@Transactional`）就是为 Bean 生成代理对象来统一织入切面逻辑。

- **【面试官追问与深挖】**：
  1. **Spring Boot 默认走 JDK 代理还是 CGLIB？** Spring Framework 默认有接口走 JDK 代理、无接口走 CGLIB；但 **Spring Boot 2.x/3.x 默认 `spring.aop.proxy-target-class=true`，优先走 CGLIB**，减少按具体实现类注入时的类型报错。
  2. **JDK 对高频反射调用做了哪些优化？** JDK 8~17 采用 Inflation 机制：同一方法反射调用超 15 次后动态生成字节码访问器替代本地 JNI 调用；JDK 18（JEP 416）进一步基于 `MethodHandle` 重写了反射底层。
  3. **为什么同类内部 `this.method()` 自调用会导致 `@Transactional` 失效？** 事务切面织入在代理对象上，`this.` 直接进入目标对象原方法绕过了代理；通常靠拆 Bean、注入代理对象或显式给外层入口加事务解决。

- **【如何引到项目上】**：
  EchoFrame 中 `BulletIngestionService.persist()` 同类直接调用 `persistBatch()`，源码给内外两方法都标了 `@Transactional(isolation = READ_COMMITTED, rollbackFor = Exception.class)`（[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L32)）——若外层漏标，单条降级落库就会因绕过 AOP 代理而丢失事务。

---

### Q12. 讲讲 Java 的泛型机制和类型擦除，以及由此带来的限制和桥接方法？（★★★）

- **【直接背诵版】**：
  Java 泛型本质是**编译期参数化类型检查 + 类型擦除**，目的是把类型转换错误提前拦在编译期。编译成字节码后，泛型参数会被擦除为上界（无限定 `<T>` 擦为 `Object`，`<T extends Number>` 擦为 `Number`），并在取值处自动插入 `checkcast` 强转，这样做是为了兼容 JDK 5 之前的旧字节码。这带来三个常见限制：1. 不能用基本类型（必须用包装类）；2. 运行期不能 `new T()`、`new T[]` 或 `instanceof List<String>`；3. 静态成员不能引用类泛型参数 `T`。此外，子类重写泛型父类方法时因擦除后签名不同，编译器会自动生成**桥接方法（Bridge Method）**转发调用以维持多态。

- **【面试官追问与深挖】**：
  1. **既然擦除了，Jackson `TypeReference<T>` 或 MyBatis-Plus `ServiceImpl<M, T>` 怎么在运行期拿到真实类型？** 擦除的是局部变量实例类型，但类继承泛型父类或实现泛型接口的元数据会保存在 `.class` 文件的 `Signature` 属性中，通过子类/匿名子类配合反射 `getGenericSuperclass()` 强转 `ParameterizedType` 即可提取。
  2. **`? extends T` 和 `? super T` 有何区别？什么是 PECS 原则？** PECS 即 **Producer Extends, Consumer Super**：`? extends T` 适合只读（能安全读出 `T`，不能写入非 `null` 元素）；`? super T` 适合写入（能安全写入 `T` 及其子类，读出只能用 `Object` 接）。

- **【如何引到项目上】**：
  EchoFrame 的统一响应 `BaseResponse<T>`、泛型分页 `CreatorWorkspace.Page<T>` 以及 `BulletServiceImpl extends ServiceImpl<BulletMapper, Bullet>` 均基于泛型，其中 MyBatis-Plus 正是靠读取子类 `Signature` 反射拿到 `Bullet.class`（[BaseResponse.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/BaseResponse.java#L12-L24)、[BulletServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L20)）。

---

### Q13. 面向对象三大特性是什么？接口（`interface`）和抽象类（`abstract class`）有什么区别？（★★★）

- **【直接背诵版】**：
  面向对象三大特性是**封装、继承、多态**：封装隐藏内部状态只暴露受控契约，继承实现代码复用，多态通过父类引用指向子类实现、在运行期经虚方法表（vtable）动态分派提升扩展性。接口与抽象类的区别主要在四点：1. **设计语义不同**：抽象类表达 **`is-a`**（共享骨架与状态），接口表达 **`can-do`**（跨类行为契约）；2. **继承限制不同**：类只能单继承抽象类，但可多实现接口；3. **成员与构造不同**：抽象类可有构造方法与普通实例字段，接口无构造方法且字段默认 `public static final`；4. **方法演进**：JDK 8 起接口支持 `default`/`static` 方法，JDK 9 起支持 `private` 辅助方法，但仍不能存实例状态。工程中优先用组合和接口。

- **【面试官追问与深挖】**：
  1. **重载（Overload）和重写（Override）的区别是什么？** 重载在同一类内，同名不同参，属**编译期静态分派**，仅改返回值不算重载；重写在父子类间，签名一致且遵循“两同两小一大”（返回值与受检异常更窄、权限更宽），属**运行期动态分派**。
  2. **类实现两个接口且包含同名 `default` 方法会怎样？** 编译报菱形冲突，实现类必须显式重写该方法，内部可用 `InterfaceA.super.foo()` 指定委托对象或重写逻辑。

- **【如何引到项目上】**：
  EchoFrame 清晰区分了契约与骨架：业务层用接口 `BulletService` 暴露契约、实现类继承 `ServiceImpl` 复用 CRUD（[BulletService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletService.java#L11)）；Netty 弹幕处理器继承抽象类 `SimpleChannelInboundHandler` 复用自动释放帧模板，广播器则实现 `AutoCloseable` 统一关停（[WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L27)、[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L29)）。

---

### Q14. Java 异常体系是怎么划分的？Checked 异常和 Unchecked 异常有什么区别？`try-with-resources` 的底层原理是什么？（★★★）

- **【直接背诵版】**：
  异常根类 `Throwable` 分两大支：1. **`Error`** 是 JVM 级严重错误（如 `OOM`、`StackOverflowError`），业务代码通常不捕获；2. **`Exception`** 分为 **Checked（受检异常）** 和 **Unchecked（`RuntimeException` 及子类）**——前者（如 `IOException`、`SQLException`）编译期强制捕获或 `throws`，表达可预见的外部故障；后者（如 `NPE`、业务异常）不强制声明，避免接口签名污染。**`try-with-resources`（JDK 7+）**要求资源实现 `AutoCloseable`，退出块时按声明逆序自动调用 `close()`；编译器脱糖后做了异常抑制处理：若业务与 `close()` 都抛异常，保留业务主异常并将关闭异常挂到 `addSuppressed()`，避免传统 `try-finally` 吞掉根因异常。

- **【面试官追问与深挖】**：
  1. **为什么业务自定义异常普遍继承 `RuntimeException`？** 一是免去层层声明 `throws` 并兼容 Lambda；二是 Spring `@Transactional` 默认**只对 `RuntimeException` 和 `Error` 自动回滚**，受检异常需显式配 `rollbackFor = Exception.class`。
  2. **`finally` 中写 `return` 会有什么后果？** `try` 返回基本类型时，`finally` 仅改局部变量不影响返回值；但如果在 `finally` 里直接写 `return`，会覆盖 `try`/`catch` 的返回值甚至直接吞掉未捕获的异常，生产代码严禁在 `finally` 中 `return`。

- **【如何引到项目上】**：
  EchoFrame 定义了继承 `RuntimeException` 的 `BusinessException` 配合 `@RestControllerAdvice` 统一兜底（[BusinessException.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/exception/BusinessException.java#L10-L34)、[GlobalExceptionHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/exception/GlobalExceptionHandler.java#L21-L34)）；在流式读取 MinIO 音视频和转码缩略图时规范使用 `try-with-resources` 防流句柄泄漏（[MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L108-L115)、[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L61-L76)）。

---

### Q15. `LinkedHashMap` 的底层原理是什么？怎么用它实现一个 LRU 缓存？（★★★）

- **【直接背诵版】**：
  `LinkedHashMap` 继承自 `HashMap`，节点 `Entry` 额外增加了 `before`/`after` 指针把所有元素串成**双向链表**，并通过重写 `newNode`、`afterNodeAccess` 等钩子在保持 $O(1)$ 查找的同时维护顺序。它有两种模式：默认 `accessOrder = false` 按**插入顺序**；设为 `true` 按**访问顺序**，每次 `get()` 或覆写 `put()` 命中节点都会将其移到链表尾部，链表头部就是**最近最少使用（LRU）**的元素。实现 LRU 只需传入 `accessOrder = true` 并重写 `removeEldestEntry()` 返回 `size() > capacity`（或在外部按字节上限从头淘汰）。注意它**非线程安全**，访问模式下连 `get()` 都会改链表，并发使用必须加锁。

- **【面试官追问与深挖】**：
  1. **加全局 `synchronized` 的 `LinkedHashMap` 做 LRU 高并发下有什么瓶颈？工业级怎么优化？** 读操作也必须抢全局互斥锁；生产级 Caffeine 采用 W-TinyLFU 淘汰策略，并用环形读缓冲异步批处理访问记录，大幅降低读锁竞争且命中率更高。
  2. **插入顺序模式下重复 `put` 同一个已有 key，节点顺序会变吗？** 不会，覆写 value 不改位置；若想把该 key 轮转到队尾，必须先 `remove(key)` 再重新 `put(key, value)`。

- **【如何引到项目上】**：
  EchoFrame 把两种模式都用上了：`MediaThumbnails` 用 `accessOrder=true` 实现 **16MiB 字节预算**的本地缩略图 LRU（[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L22-L50)）；`BulletWriteScheduler` 用插入序 `LinkedHashMap` 在写完一批后摘除重插队尾，实现多视频轮询防饥饿（[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L44-L184)）。

---

### Q16. 什么是 `fail-fast` 和 `fail-safe` 机制？遍历集合时删除元素为什么会抛 `ConcurrentModificationException`？怎么安全删除？（★★★）

- **【直接背诵版】**：
  这是集合迭代器面对结构修改的两种策略：1. **`fail-fast`（快速失败）**用于 `java.util` 非线程安全集合（`ArrayList`/`HashMap`），内部维护修改次数 `modCount`，建迭代器时存快照 `expectedModCount`，每次 `next()` 前比对两者，只要集合被外部 `add`/`remove` 改过就立即抛 `ConcurrentModificationException`（CME）——**哪怕单线程 `for-each` 里调 `list.remove()` 也会立刻触发**；2. **`fail-safe`（安全失败）**用于 `java.util.concurrent` 集合（`CopyOnWriteArrayList`/`ConcurrentHashMap`），遍历快照数组或弱一致视图，不抛 CME 但可能漏看遍历后的新写入。安全删除应使用 **`Iterator.remove()`**、JDK 8+ **`Collection.removeIf()`** 或倒序索引删。

- **【面试官追问与深挖】**：
  1. **为什么单线程 `for-each` 删除倒数第二个元素时有时没抛 CME？** 删完倒数第二个后 `size` 减 1，下轮 `hasNext()` 判断 `cursor != size` 恰好为 `false` 直接退出循环，绕过了 `next()` 的校验，属于侥幸漏报，代码本身依然错误。
  2. **`ArrayList.removeIf()` 比循环 `Iterator.remove()` 强在哪？** `Iterator.remove()` 每删一个都要整体左移数组，最坏 $O(n^2)$；`removeIf()` 先用 `BitSet` 一趟标记待删位，再一趟紧凑搬移保留元素，严格 $O(n)$。

- **【如何引到项目上】**：
  EchoFrame 中两种安全删除写法都有实际落地：`MediaThumbnails` 淘汰最旧缩略图缓存用 `iterator.remove()`（[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L46-L48)）；`BulletWriteScheduler.close()` 清理空闲视频队列则直接用 `videos.values().removeIf(queue -> !queue.writing)`（[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L203)）。

---

## 高频进阶核心题（★★）

### Q17. `TreeMap` 和 `TreeSet` 的底层原理是什么？`Comparable` 和 `Comparator` 有什么区别？（★★）

- **【直接背诵版】**：
  `TreeMap` 底层基于**红黑树**，按 key 动态维护有序性，查找、插入、删除均为 $O(\log n)$，并支持 `subMap`/`ceilingKey` 等范围查询；`TreeSet` 底层直接封装了一个 `TreeMap`（value 固定存静态占位对象 `PRESENT`）。排序依靠两个接口：1. **`Comparable`** 在 `java.lang` 包，由元素类自己实现 `compareTo()` 定义默认自然顺序；2. **`Comparator`** 在 `java.util` 包，作为外部策略传入 `compare()` 灵活切换多套排序规则，符合开闭原则且**优先级高于 `Comparable`**。注意点：`TreeMap`/`TreeSet` 判重依据是**比较返回 `0`**而非 `equals()`，且默认自然排序下不允许 `null` key。

- **【面试官追问与深挖】**：
  1. **红黑树如何保证复杂度稳定在 $O(\log n)$？** 借助根黑、叶黑、红不相邻、同黑高四条约束，保证最长路径不超过最短路径 2 倍，树高控制在 $2\log_2(n+1)$ 内；插入最多 2 次旋转、删除最多 3 次旋转即可恢复平衡。
  2. **`TreeMap` 在什么情况下可以放 `null` key？** 构造时显式传入能处理 `null` 的外部 `Comparator`（例如 `Comparator.nullsFirst(Comparator.naturalOrder())`），即可避免默认调用 `key.compareTo()` 抛 NPE。

- **【如何引到项目上】**：
  EchoFrame 弹幕批写核心 `BulletIngestionService.writeBatch()` 用 `TreeMap` 按 `bulletId` 去重，再把 `videoId` 收入 `TreeSet<Long>` 严格升序加 `SELECT ... FOR UPDATE` 行锁，并用 `TreeMap<Long, Integer>` 同序更新 `video_stats`，降低并发批写与删除互锁的冲突与死锁风险（有序加锁降低风险，不承诺无死锁，[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L40-L56)、[L69-L110](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L69-L110)）。

---

### Q18. `CopyOnWriteArrayList` 的底层原理、适用场景与核心缺点是什么？（★★）

- **【直接背诵版】**：
  `CopyOnWriteArrayList` 基于**写时复制（Copy-On-Write）**实现线程安全，内部维护 `volatile Object[] array`。1. **读无锁**：直接读当前数组，高并发读吞吐极高；2. **写加锁复制**：执行 `add`/`set`/`remove` 时加互斥锁（JDK 8 用 `ReentrantLock`，JDK 11+ 改为 `synchronized`），整块复制出新数组并完成修改，再把 `array` 引用原子切到新数组，不阻塞正在读旧数组的线程。它仅适合**读极多、写极少且规模较小**的场景（如监听器列表、配置白名单）。两大缺点很突出：一是每次写都整数组拷贝，内存占用翻倍且易触发频繁 GC；二是**弱一致性**，读线程和迭代器可能看到旧快照。

- **【面试官追问与深挖】**：
  1. **既然每次写都复制新数组，为什么写操作还要加锁？** 不加锁的话，两个线程同时拷贝同一份旧数组各自修改再回写 `array` 引用，后写者会直接覆盖先写者的改动，导致丢失更新。
  2. **遍历 `CopyOnWriteArrayList` 时能调用 `iterator.remove()` 吗？** 不能，它的 `COWIterator` 直接抛 `UnsupportedOperationException`，因为迭代器绑定的是只读历史数组快照。

- **【如何引到项目上】**：
  面试官常问“弹幕房成员表为何不用 `CopyOnWriteArrayList`？”——千级连接频繁进出若整数组拷贝会产生明显 GC 压力；EchoFrame 在 `RoomBatchBroadcaster` 中按 Netty `EventLoop` 分片，每个 `Shard` 内的 `LinkedHashSet<Channel>` 仅由对应单线程 `EventLoop` 读写，既无锁也无全量拷贝（[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L83-L109)）。

---

### Q19. 包装类的缓存机制与自动拆装箱有哪些坑？（★★）

- **【直接背诵版】**：
  自动装箱底层调用 `Wrapper.valueOf()`，自动拆箱调用 `xxxValue()`。JDK 为小数值内置了缓存池：1. `Byte`/`Short`/`Long` 固定缓存 **`[-128, 127]`**；2. `Integer` 默认缓存 `[-128, 127]`，上限可用 `-XX:AutoBoxCacheMax` 调大；3. `Character` 缓存 `[0, 127]`，`Boolean` 缓存 `TRUE`/`FALSE`；4. **`Float` 与 `Double` 没有缓存**。开发高频踩坑有三处：一是用 `==` 比较包装类，超过 127 变 `false`，必须用 `equals()`/`Objects.equals()`；二是包装类为 `null` 时参与算术或三目运算自动拆箱直接炸 NPE；三是循环里频繁无意识装箱增加 GC，以及 64 位雪花 `Long` ID 直出前端 JS（`Number` 精度上限 `2^53 - 1`）丢精度。

- **【面试官追问与深挖】**：
  1. **`Integer a = 1; Long b = 1L; a.equals(b)` 和 `b.equals(1)` 分别返回什么？** 全是 `false`！两者的 `equals()` 都会先做同类型 `instanceof` 检查，跨类型直接失败；且 `b.equals(1)` 会把字面量 `1` 装箱成 `Integer`。
  2. **三目运算符 `Integer r = flag ? nullInt : 0;` 为什么隐蔽？** 因为一侧是 `Integer`、一侧是基本类型 `int`，编译器会先把 `nullInt` 自动拆箱成 `int` 再整体装箱回 `Integer`，一旦 `flag` 为 `true` 直接抛 NPE！

- **【如何引到项目上】**：
  EchoFrame 主键均是远超 127 的雪花 `Long` ID，业务比对统一走 `Objects.equals()`（[LikeServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/LikeServiceImpl.java#L110-L111)），并在 Jackson 全局配置将 `Long`/`long` 统一序列化为字符串防前端丢精度（[JsonConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/JsonConfig.java#L18-L24)）。

---

### Q20. 深拷贝和浅拷贝有什么区别？在 Java 中如何实现深拷贝？`BeanUtils.copyProperties` 是深拷贝还是浅拷贝？（★★）

- **【直接背诵版】**：
  核心区别在于如何处理内部引用类型字段：1. **浅拷贝**会创建新外层对象，基本类型拷贝值，但引用类型只复制**内存地址**，源对象与副本共享内部可变子对象（如 `List`、`Date`），修改一侧会互相影响；默认 `Object.clone()` 以及 Spring `BeanUtils`、Hutool `BeanUtil.copyProperties` 全部都是**浅拷贝**。2. **深拷贝**会递归复制全部可变子对象，使两者内存隔离。工程实现深拷贝优先推荐**拷贝构造器/静态工厂**或编译期零反射的 **MapStruct**；对象图深且追求少写代码时可用 **Jackson/Kryo 序列化反序列化**；逐层重写 `Cloneable` 繁琐易漏，一般不推荐。

- **【面试官追问与深挖】**：
  1. **为什么 `String`、`LocalDateTime` 在浅拷贝中通常不受污染？** 因为它们是不可变对象，任一方重赋值只会修改引用指向，无法改动原对象内容；而老式 `java.util.Date` 可变（有 `setTime`），浅拷贝共享仍有风险。
  2. **为什么生产尽量不用 Apache Commons `BeanUtils.copyProperties`？** Apache 版本反射与类型转换校验极重，性能明显劣于缓存了属性描述器的 Spring `BeanUtils`；高并发热点路径则更推荐编译期生成代码的 MapStruct。

- **【如何引到项目上】**：
  EchoFrame 拼装评论 VO 时使用 Hutool `BeanUtil.copyProperties()`（[CommentServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CommentServiceImpl.java#L161-L170)），复制的是扁平标量字段，同时为每个顶级评论单独 `new ArrayList<>()` 初始化 `children`，避免可变集合共享。

---

### Q21. `Collections` 和 `Arrays` 工具类有哪些常见面试陷阱？（`Arrays.asList`、`subList`、`toArray`、`List.of` 等）（★★）

- **【直接背诵版】**：
  集合工具类高频踩坑主要有四个：1. **`Arrays.asList()`** 返回内部定长视图类，**调用 `add`/`remove` 抛 `UnsupportedOperationException`**，且与原数组共享底层内存；传入 `int[]` 等基本类型数组会被当成只含 1 个数组元素的 `List<int[]>`。2. **`ArrayList.subList()`** 返回原列表的视图（`SubList`），不能强转 `ArrayList`，原列表结构修改后再碰子列表会抛 CME，且长期持有子列表会阻止原大列表 GC 造成内存泄漏。3. **`List.of()`/`Map.of()`/`Set.of()`（JDK 9+）** 返回真正不可变集合且**禁 `null`**，而 `Collections.unmodifiableList()` 只是只读壳，原列表被改视图也会跟着变。4. **`toArray()`** 无参返回 `Object[]`，推荐 `toArray(new T[0])` 或 JDK 11+ `toArray(T[]::new)`。

- **【面试官追问与深挖】**：
  1. **为什么 `list.toArray(new String[0])` 比 `list.toArray(new String[list.size()])` 更推荐？** 并发集合下 `size()` 到 `toArray()` 间长度可能变动；且现代 OpenJDK 对 `new T[0]` 做了 JIT 优化，省去了预分配数组先清零再覆写的开销。
  2. **`Collections.emptyList()` 和 `List.of()` 有何异同？** 两者都返回复用的不可变空列表单例、零额外分配；`List.of()` 语法更统一，扩展到非空不可变集合时统一禁止 `null`。

- **【如何引到项目上】**：
  EchoFrame 分页裁剪时用 `List.copyOf(rows.subList(0, Math.min(500, rows.size())))` 切断 `subList` 对原大列表的强引用（[BulletWindows.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L26)），消费端用 `toArray(CompletableFuture[]::new)`（[RocketMQConsumer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L67)）；而 `JWTInterceptor` 混用了 `Arrays.asList` 与 `List.of` 做白名单（[JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L22-L58)），改用 `Set.of` 可把查找从 $O(n)$ 降到 $O(1)$ 并防止误改（改进建议）。

---

### Q22. `HashSet` 的底层实现是什么？`HashMap`、`Hashtable`、`Collections.synchronizedMap` 和 `ConcurrentHashMap` 怎么对比？（★★）

- **【直接背诵版】**：
  `HashSet` 底层其实就是包装了一个 `HashMap<E, Object>`，所有元素存成 key，value 统一复用同一个静态占位对象 `PRESENT`，因此去重完全依赖 `hashCode()` 与 `equals()`，允许 1 个 `null`。四种常见 Map 对比：1. **`HashMap`** 非线程安全，允许 1 个 `null` key 和多个 `null` value，单线程最快；2. **`Hashtable`** 遗留类，全方法加整表 `synchronized`，禁 `null`，性能差已淘汰；3. **`Collections.synchronizedMap()`** 靠装饰器给单方法加互斥锁，是否允许 `null` 看底层 Map，但**复合操作和遍历仍须调用方手动加锁**；4. **`ConcurrentHashMap`** 在 JDK 8 用 `CAS + synchronized` 桶锁、读无锁且内置原子复合操作，并发吞吐最高，但禁 `null`。

- **【面试官追问与深挖】**：
  1. **`Collections.synchronizedMap(new LinkedHashMap<>(...))` 适合直接做并发 LRU 吗？** 仅靠 `removeEldestEntry` 尚可，但若要同步维护缓存总字节数并循环淘汰多条记录，单方法锁无法保护复合临界区，仍需外部显式加同一把锁。
  2. **高并发下想要线程安全的 `Set` 怎么建？** 推荐 `ConcurrentHashMap.newKeySet()`（支持无锁读和细粒度写），读极多写极少小集合可选 `CopyOnWriteArraySet`。

- **【如何引到项目上】**：
  EchoFrame 按需求精确选型：跨房间并发路由用 `ConcurrentHashMap`（[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L32)）；而需联动更新 `cachedBytes` 与 `LinkedHashMap` LRU 顺序的缩略图缓存，则用外层 `synchronized (cache)` 包住整个复合临界区（[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L22-L50)）。

---

### Q23. 为什么队列和栈不推荐用 `Stack` 和 `LinkedList`，而推荐 `ArrayDeque`？`PriorityQueue` 的底层原理是什么？（★★）

- **【直接背诵版】**：
  弃用老组合有两个原因：1. **`Stack`** 继承自遗留类 `Vector`，方法全加粗粒度 `synchronized` 性能差，且暴露了按索引任意增删的方法，破坏了栈封装；2. **`LinkedList`** 每次入队都要新建 `Node` 对象，内存开销大且节点离散分布，CPU 缓存命中率低。**`ArrayDeque`** 底层是 2 次幂容量的**循环数组**，头尾指针靠位运算回绕、满时 2 倍扩容，无节点对象开销且 Cache 友好，头尾操作均摊 $O(1)$，是 JDK 官方推荐的栈/双端队列首选（禁 `null`）。**`PriorityQueue`** 底层是**数组实现的二叉最小堆**，入队上浮与出队下沉均为 $O(\log n)$、`peek()` $O(1)$，非线程安全，直接遍历无序，只有依次 `poll()` 才有序。

- **【面试官追问与深挖】**：
  1. **`PriorityQueue` 的扩容策略和 `ArrayList` 一样吗？** 不一样：当前容量 `< 64` 时翻倍再加 2（`oldCap * 2 + 2`），容量 `>= 64` 时按 1.5 倍扩容。
  2. **并发场景常用阻塞队列怎么选？** `ArrayBlockingQueue`（有界数组、单把锁）、`LinkedBlockingQueue`（可选有界链表、读写分离两把锁）、`PriorityBlockingQueue`（线程安全优先队列）、`DelayQueue`（底层基于 `PriorityQueue` 实现延迟触发）。

- **【如何引到项目上】**：
  EchoFrame 两条高频弹幕队列均未用 `LinkedList`，而是统一用 `ArrayDeque`：`DanmakuSendQueue` 用 `pending`/`active` 做单连接保序窗口（[DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L57-L58)），`BulletWriteScheduler` 用它缓冲各视频待落库批次（[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L36-L40)）。

---

### Q24. 为什么 Java 只有值传递，没有引用传递？（★★）

- **【直接背诵版】**：
  Java 规范明确规定：**所有参数传递都是按值传递（Pass by Value）**，没有 C++ 那种传变量别名的引用传递。常见误解来自引用类型：1. **传基本类型**时，形参得到数值副本，方法内修改不影响外部实参；2. **传引用类型**时，形参得到的是**对象堆地址（引用）的一份副本**——因为形参和实参指向堆中同一个对象，方法内调 setter 改内部属性时外部可见；但如果方法内把形参重新 `new` 指向别的对象，改的只是形参手里的地址副本，外部实参指向原封不动。

- **【面试官追问与深挖】**：
  1. **为什么把 `String` 或 `Integer` 传进方法做拼接或加 1，外部值不变？** 它们是不可变对象，方法内赋值本质是创建新对象并改写形参的地址副本，并未修改原对象内部状态。
  2. **一个方法需要返回多个值时，Java 里怎么写最规范？** 优先用 Java 17 `record` 定义轻量不可变返回载体，避免靠传入可变集合或单元素数组“偷带”出参破坏可读性。

---

### Q25. 谈谈 `final`、`static` 的语义，以及 Java 17 的 `record`、`sealed` 等新特性在工程里怎么用？（★★）

- **【直接背诵版】**：
  先说基础关键字：1. **`final`** 修饰类不可继承、方法不可重写、变量不可重新赋值（引用类型是**地址不可变但对象内容仍可变**）；在 JMM 并发模型中，`final` 字段构造写入禁止重排到构造器外，可保障安全发布可见性。2. **`static`** 成员属于类本身，静态块在 `<clinit>` 类初始化阶段由 JVM 保证线程安全地仅执行一次。再说 **Java 17（LTS）核心特性**：一是 **`record`**，隐式 `final` 不可变数据载体，自动生成全参构造（支持紧凑构造器做参数校验）、访问器和 `equals`/`hashCode`/`toString`；二是 **`sealed`** 密封类配合 `permits` 限定子类型集合，加上 **`instanceof` 模式匹配**和 **`switch` 箭头表达式**，让状态分发更安全简洁。

- **【面试官追问与深挖】**：
  1. **`record` 可以继承类或实现接口吗？能声明普通实例字段吗？** `record` 隐式继承 `java.lang.Record` 且为 `final`，不能继承其他类也不能被继承，但**可以实现接口**；体内仅允许声明静态字段，不能额外加非静态实例字段。
  2. **JDK 8 升级到 JDK 17 还有哪些关键底层收益？** 包括 JDK 9 Compact Strings 降内存、模块化强封装、默认 GC 切为 G1 并引入低延迟 ZGC、精准定位空指针的 Helpful NPE，以及移除 CMS 与永久代。

- **【如何引到项目上】**：
  EchoFrame 基于 Java 17，多处用 `record` 紧凑构造器兜底参数校验（如 [RoomBatchBroadcaster.Limits](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L37-L43)），并用 `instanceof` 模式匹配和 `switch` 箭头表达式分派 Netty 握手与心跳事件（[WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L55-L68)、[L274-L288](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L274-L288)）。

---

## 加分区分度题（★）

### Q26. `Stream` 流与 Lambda 表达式的底层实现原理是什么？使用 `Stream` 和 `parallelStream` 有哪些注意事项？（★）

- **【直接背诵版】**：
  Lambda 并非匿名内部类语法糖：1. **底层原理**：编译期把 Lambda 体编成当前类的私有静态方法，调用处生成 **`invokedynamic`** 指令，运行期首次执行由 `LambdaMetafactory` 动态生成实现类（无捕获状态的 Lambda 直接复用单例），减少类加载与对象分配。2. **`Stream` 特点**：惰性求值（中间操作只搭流水线，遇终端操作才单遍执行）、不改原数据源、消费一次即关闭。3. **避坑要点**：`Collectors.toMap()` 遇重复 key 默认抛异常且 **value 禁 `null`**；**`parallelStream`** 全局共享 **`ForkJoinPool.commonPool()`**，严禁在并行流里做 DB/HTTP 等阻塞 IO，以免拖死整个进程的公共池任务。

- **【面试官追问与深挖】**：
  1. **为什么 Lambda 访问外部局部变量时要求其为 `final` 或 `effectively final`？** Lambda 捕获的是栈上局部变量的值副本，方法返回后栈帧销毁而 Lambda 对象可能仍在堆中存活，禁止修改可避免副本与原变量语义分裂。
  2. **JDK 16 的 `stream.toList()` 和 `collect(Collectors.toList())` 有何区别？** `stream.toList()` 返回**不可修改列表**（允许 `null`，但调用 `add`/`sort` 抛 `UnsupportedOperationException`）；`Collectors.toList()` 当前实现返回可变 `ArrayList`。

- **【如何引到项目上】**：
  EchoFrame 在评论装配中用 `Collectors.toMap(User::getUserId, Function.identity())` 建用户索引（主键唯一且非空不会冲突，[CommentServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CommentServiceImpl.java#L147-L148)），`DanmakuMetrics` 也用 `Arrays.stream` 初始化分阶段直方图（[DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L28-L30)）。

---

### Q27. `Enum` 枚举的底层实现原理是什么？为什么说枚举是实现单例的最佳方式？`EnumMap` 和 `EnumSet` 为什么快？（★）

- **【直接背诵版】**：
  `enum` 编译后是一个继承 `java.lang.Enum` 的 `final` 类，每个常量都是 `public static final` 实例并在 `<clinit>` 中初始化，构造器默认 `private`。它是最佳单例实现有三大理由：1. **类加载天然线程安全**；2. **防反射攻击**，`Constructor.newInstance()` 源码直接拦截 `ENUM` 类抛异常；3. **防反序列化破坏**，反序列化走 `Enum.valueOf()` 按名返回已有常量而非新建实例。专属集合极快的原因：**`EnumMap`** 直接用 `Object[]` 按枚举 `ordinal()` 下标定位，零哈希计算无冲突；**`EnumSet`** 用单个 `long`（$\le 64$ 项）或 `long[]` 位图，集合运算全靠 CPU 位运算。

- **【面试官追问与深挖】**：
  1. **枚举落库应该存 `ordinal()` 还是自定义 `code`/`name()`？** 严禁存 `ordinal()`，只要后续在中间增删重排枚举项就会导致历史数据含义全乱，必须存显式业务 `code` 或稳定 `name()`。
  2. **`EnumMap` 允许 `null` key 或 `null` value 吗？** key 禁止 `null`（取 `ordinal()` 直接 NPE）；value **允许 `null`**（内部用静态哨兵 `NULL` 区分存了 `null` 和空槽）。

- **【如何引到项目上】**：
  EchoFrame 用 `ErrorCode` 枚举统一收口错误码（[ErrorCode.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/ErrorCode.java#L6-L67)），并在 `DanmakuMetrics` 中直接借鉴 `EnumMap` 思路：用 `Histogram[]` 按 `stage.ordinal()` 下标 $O(1)$ 写入各阶段延迟直方图，免去哈希查找开销（[DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L18-L44)）。

---

### Q28. Java 序列化（`Serializable`）的原理是什么？`serialVersionUID` 和 `transient` 有什么作用？为什么分布式系统里很少直接用 JDK 原生序列化？（★）

- **【直接背诵版】**：
  JDK 序列化要求类实现标记接口 `Serializable`，经 `ObjectOutputStream`/`ObjectInputStream` 将对象图编解码为字节流。两个关键概念：1. **`serialVersionUID`** 是类结构版本指纹，不显式声明时编译器会按类成员自动计算，日后增减字段会导致旧数据反序列化抛 `InvalidClassException`，因此必须显式固定；2. **`transient`** 修饰的字段与 `static` 字段均不参与默认序列化，如 `ArrayList` 的 `elementData` 就加了 `transient` 并自定义 `writeObject` 只序列化有效 `size` 个元素。分布式系统很少用 JDK 原生序列化，是因为**无法跨语言、体积大性能差、反序列化 Gadget 漏洞安全风险高**，生产主流改用 JSON、Protobuf 或 Kryo。

- **【面试官追问与深挖】**：
  1. **子类实现了 `Serializable`，但父类未实现，反序列化时会怎样？** 父类字段不被序列化，还原时会调用**父类无参构造器**初始化父类部分；若父类没有可访问无参构造，直接抛 `InvalidClassException`。
  2. **JDK 14 新增的 `@Serial` 注解有什么用？** 类似 `@Override`，在编译期校验 `serialVersionUID`、`writeObject` 等序列化相关成员的修饰符和签名是否规范，防止手误失效。

- **【如何引到项目上】**：
  EchoFrame 实体类 `Bullet` 保留了 `Serializable` 并用 JDK 14+ `@Serial` 校验固定 `serialVersionUID`（[Bullet.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/entity/Bullet.java#L19-L58)），但跨网络、RocketMQ 和 Redis 缓存传输均采用跨语言可读的 JSON（[WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L187)、[BulletServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L45-L59)）。

---

## 一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | `HashMap` 底层结构与 JDK 7/8 变化 | JDK 8 数组+链表+红黑树；头插改尾插消环、扰动简化、扩容按 `hash & oldCap` 分流、退化阈值 6 防抖动 |
| **Q2** | `HashMap` `put()` 流程与 0.75/8/64 | 扰动算桶 -> 懒初始化 16 -> 冲突覆写或尾插 -> 链长 8 且表长 $\ge 64$ 才树化；0.75 下泊松分布链长 8 概率 $<10^{-7}$ |
| **Q3** | `HashMap` 为何容量 2 次幂及扩容 | `(n-1) & hash` 替代取模且掩码低位全 1 分布均匀；2 倍扩容按高位 bit 拆成原位或 `原位+oldCap`，免重算 hash |
| **Q4** | `HashMap` 非线程安全表现 | JDK 7 并发扩容头插成环死循环；JDK 8 仍有同槽写入覆盖、`++size` 丢失、并发迁移破坏与 CME |
| **Q5** | `ConcurrentHashMap` JDK 7 vs 8 原理 | JDK 7 `Segment` 分段锁（`ReentrantLock`）；JDK 8 `CAS` 空槽 + `synchronized` 锁桶头 + 红黑树 `TreeBin` + `ForwardingNode` 协助扩容 |
| **Q6** | `CHM` `size()` 计算与禁 `null` 原因 | `baseCount` + `CounterCell[]` 仿 `LongAdder` 分段累加返回弱一致近似值；禁 `null` 消除并发下“不存在 vs 值为 null”二义性 |
| **Q7** | `==` / `equals` / `hashCode` 契约 | `==` 比值/地址，`equals` 比内容；`equals` 相等必推出 `hashCode` 相等，否则哈希集合分错桶去重和查找全失效 |
| **Q8** | `String` 不可变与三者对比 | JDK 9+ `final byte[] + coder` 省内存；不可变支撑常量池/缓存 hash/线程安全/防篡改；`StringBuilder` 局部拼接首选 |
| **Q9** | 字符串常量池位置与 `intern()` | JDK 7+ 常量池移至堆中；`new String("abc")` 建 1 或 2 个对象；JDK 7+ `intern()` 池无则存堆引用不复制对象 |
| **Q10** | `ArrayList` 扩容 vs `LinkedList` | 懒初始化 10、1.5 倍扩容、`System.arraycopy`；数组 Cache 局部性远胜链表，随机查 $O(1)$，队列优先用 `ArrayDeque` |
| **Q11** | 反射原理与 JDK/CGLIB 动态代理 | 反射运行期查元数据+拆装箱+难内联；JDK 代理基于接口，CGLIB 基于继承子类（Spring Boot 2/3 默认）；`this` 自调绕代理 |
| **Q12** | 泛型与类型擦除 | 编译期检查+擦除至上界（无界擦 `Object`），自动插强转和桥接方法；子类 `Signature` 保留泛型元数据；PECS 原则 |
| **Q13** | OOP 特性与接口 vs 抽象类 | 封装/继承/多态；抽象类 `is-a` 单继承有状态构造器，接口 `can-do` 多实现无实例字段（JDK 8 `default`/JDK 9 `private`） |
| **Q14** | 异常体系与 `try-with-resources` | `Throwable` 分 `Error`/`Exception`（Checked vs Unchecked）；`try-with-resources` 逆序自动 `close()` 并保留主异常、抑制关闭异常 |
| **Q15** | `LinkedHashMap` 原理与 LRU | `HashMap` + 双向链表维护插入序/访问序（`accessOrder=true`）；重写 `removeEldestEntry` 实现 LRU；`get` 改链表并发必加锁 |
| **Q16** | `fail-fast` vs `fail-safe` 与安全删除 | `fail-fast` 靠 `modCount != expectedModCount` 抛 CME（单线程 `for-each` 删也会炸）；`fail-safe` 走快照/弱一致；删用 `Iterator.remove` 或 `removeIf` |
| **Q17** | `TreeMap` / `TreeSet` 与比较接口 | 红黑树增删查 $O(\log n)$，判重看比较返回 0 非 `equals`；`Comparable` 内部自然序、`Comparator` 外部定制序优先；EchoFrame 用 `TreeSet` 有序加行锁 |
| **Q18** | `CopyOnWriteArrayList` 原理与缺点 | 读无锁读 `volatile` 数组，写加锁整数组复制替换引用；仅适读极多写极少小集合，缺点是内存 GC 开销大+弱一致性 |
| **Q19** | 包装类缓存与自动拆装箱陷阱 | 整型默认缓存 `[-128, 127]`（`Float`/`Double` 无缓存）；包装类比值禁 `==` 用 `Objects.equals`；防 `null` 拆箱 NPE 与前端 `Long` 丢精度 |
| **Q20** | 深浅拷贝与 `BeanUtils` | 浅拷贝共享内部可变引用（`clone`/`BeanUtils.copyProperties` 均为浅拷贝）；深拷贝推拷贝构造/MapStruct/序列化 |
| **Q21** | `Collections` / `Arrays` 常用陷阱 | `Arrays.asList` 定长且基本类型数组变单元素；`subList` 是视图易 CME/漏内存需 `List.copyOf`；`List.of` 禁 `null`；`toArray(T[]::new)` |
| **Q22** | `HashSet` 与四大 Map 对比 | `HashSet` 底层即 `HashMap` 存 `PRESENT`；单线程 `HashMap`，高并发 `ConcurrentHashMap`，弃用 `Hashtable`，`synchronizedMap` 复合操作仍需外锁 |
| **Q23** | `ArrayDeque` 与 `PriorityQueue` | 弃 `Stack`（继承 `Vector` 重锁）和 `LinkedList`，栈/队列首选循环数组 `ArrayDeque`；`PriorityQueue` 为数组小顶堆，`poll()` 才有序 |
| **Q24** | Java 只有值传递 | 基本类型传值副本，引用类型传地址副本；方法内可改对象属性，但重指 `new` 对象不影响外部实参 |
| **Q25** | `final`/`static` 与 Java 17 特性 | `final` 不可变/JMM 安全发布；`static` 类加载初始化一次；Java 17 `record` 不可变载体、`sealed` 密封类、`instanceof`/`switch` 模式匹配 |
| **Q26** | `Stream` 与 Lambda 底层及坑点 | Lambda 走 `invokedynamic` + `LambdaMetafactory` 惰性生成；`Stream` 惰性单遍消费；`toMap` 禁重 key/`null` value；`parallelStream` 共享公共池禁阻塞 IO |
| **Q27** | `Enum` 底层与 `EnumMap`/`EnumSet` | 编译为继承 `Enum` 的 `final` 类，单例防并发/反射/反序列化；`EnumMap` 数组下标直取、`EnumSet` `long` 位图极快；落库禁存 `ordinal()` |
| **Q28** | Java 序列化与 `transient` | 显式固定 `serialVersionUID` 防版本异常，`transient`/`static` 不参与默认序列化；原生序列化跨语言差/慢/不安全，分布式多用 JSON/Protobuf |
