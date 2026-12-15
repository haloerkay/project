# 02｜JUC 与 Java 并发编程（可直接背诵版）

> 适用口径：JDK 17（兼顾 JDK 8 经典差异）、Spring Boot 3.5、Netty 4.2、RocketMQ 4.x/5.x；面向字节/阿里/美团/腾讯后端日常实习一面、二面。
> 源码基线：`EchoFrame`（Java 17，包名 `com.orangecode.tianmu`）与 `PaperPilot`（Python 3.11）；文中严格区分**源码事实**、**工程推断**与**改进建议**。

---

## 专题知识框架

```mermaid
flowchart TD
    Root["JUC 与 Java 并发编程"] --> Base["线程基础与协作"]
    Root --> Memory["内存模型与无锁原语"]
    Root --> Lock["锁机制与 AQS 体系"]
    Root --> Pool["线程池与异步编排"]
    Root --> Tool["容器、调度与上下文治理"]

    Base --> B1["生命周期 6 状态与创建方式"]
    Base --> B2["sleep vs wait 与中断机制"]
    Base --> B3["死锁四条件、排查与饥饿死锁"]

    Memory --> M1["JMM 三特性与 happens-before"]
    Memory --> M2["volatile 与内存屏障 / MESI"]
    Memory --> M3["CAS、ABA、LongAdder 与伪共享"]

    Lock --> L1["synchronized Monitor 与锁升级\n(JDK 15+ 默认禁用偏向锁)"]
    Lock --> L2["AQS 核心: state + CLH 队列 + LockSupport"]
    Lock --> L3["ReentrantLock / ReadWriteLock / StampedLock"]
    Lock --> L4["CountDownLatch / CyclicBarrier / Semaphore"]

    Pool --> P1["ThreadPoolExecutor 7 参数与执行流程"]
    Pool --> P2["拒绝策略、线程数估算与优雅停机"]
    Pool --> P3["CompletableFuture 编排与 ForkJoinPool"]

    Tool --> T1["BlockingQueue 选型与背压"]
    Tool --> T2["ThreadLocal / InheritableThreadLocal / TTL"]
    Tool --> T3["ScheduledExecutorService vs HashedWheelTimer"]
```

---

## 项目高频联动 Top 5

1. **聊到线程池参数、队列与拒绝策略** → 顺势引出 EchoFrame [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L88) 用有界 `ArrayBlockingQueue<>(1024)` 隔离弹幕鉴权/查库与 Socket I/O，以及 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L27-L57) 的固定 4 线程写库调度与外层准入控制。
2. **聊到 `CompletableFuture` 异步编排与超时兜底** → 顺势引出 [RocketMQProducer.sendMessageAsync()](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22-L40) 将 `SendCallback` 桥接为 `CompletableFuture` 并加 `orTimeout(4s)`，以及 [RocketMQConsumer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L66-L70) 用 `allOf().get(30s)` 等待批量落库。
3. **聊到 `synchronized` 锁粒度、`volatile` 与 CAS / `LongAdder`** → 顺势引出 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L216-L243) 房间级细粒度锁、[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L115-L126) 的 `volatile` + DCL 懒加载，以及 [DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L31-L70) 用 `LongAdder` 扛高频计数、`AtomicLong` CAS 做慢日志限流。
4. **聊到 `ThreadLocal` 内存泄漏与线程串号** → 顺势引出 EchoFrame 为何**没有手写静态 `ThreadLocal`**，而是让 [JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L68) 写 `HttpServletRequest` attribute、[CurrentUser.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L10-L20) 通过 Spring 请求代理读取，将线程上下文生命周期托管给 Spring MVC `RequestContextHolder` 自动清理。
5. **聊到死锁预防与有限并发槽位防饥饿** → 顺势引出 EchoFrame [BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L47-L56) 按 `video_id` 升序加行锁降低循环等待风险（并主动申明不能据此承诺绝对无死锁），以及 PaperPilot [FairAgentScheduler.run_children()](../../paperpilot/src/research/agent_scheduler.py#L247-L308) 在父任务等待子任务前释放并发槽位避免父子互等饥饿死锁。

---

## 高频面试题精讲（按面试频率降序）

### Q1. 线程池的 7 大核心参数、任务执行流程与 4 种拒绝策略是什么？（★★★）

- **【直接背诵版】**：
  线程池通过复用固定规模的线程来降低频繁创建销毁的开销，并控制并发度防止系统雪崩。`ThreadPoolExecutor` 有 **7 个核心参数**：`corePoolSize`（核心线程数）、`maximumPoolSize`（最大线程数）、`keepAliveTime` 与 `unit`（非核心线程空闲存活时间及单位）、`workQueue`（阻塞等待队列）、`threadFactory`（自定义线程命名和守护属性）、`handler`（拒绝策略）。
  任务提交后的执行流程分四步：1）当前运行线程数小于 `corePoolSize`，优先新建核心线程执行；2）核心线程已满，尝试 `offer` 进 `workQueue` 排队；3）队列也满且线程数小于 `maximumPoolSize`，新建非核心线程**直接执行当前刚提交的任务**；4）线程数和队列全满，触发拒绝策略。
  JDK 内置 4 种拒绝策略：`AbortPolicy`（默认，直接抛 `RejectedExecutionException`）、`CallerRunsPolicy`（回退给提交者线程执行，形成天然背压）、`DiscardPolicy`（静默丢弃新任务）、`DiscardOldestPolicy`（丢弃队头最旧任务再重试提交）。

- **【面试官追问与深挖】**：
  1. **底层 `ctl` 字段是怎么同时维护状态和线程数的？**
     `ctl` 是一个 `AtomicInteger`，用高 3 位表示线程池 5 种状态（`RUNNING`、`SHUTDOWN`、`STOP`、`TIDYING`、`TERMINATED`），低 29 位表示有效工作线程数（理论上限 $2^{29}-1 \approx 5.36$ 亿），通过一次 CAS 原子更新两个维度，避免状态与计数不一致。
  2. **核心线程在空闲时一定会常驻不回收吗？空闲线程如何复用？**
     默认常驻，除非调用 `allowCoreThreadTimeOut(true)`。复用本质是 `Worker.runWorker()` 里的 `while` 循环不断调用 `getTask()`：未超核心数时调用 `workQueue.take()` 阻塞等待，超过核心数或开启超时回收时调用 `workQueue.poll(keepAliveTime, unit)`，超时返回 `null` 后线程自然退出循环销毁。
  3. **队列满创建非核心线程时，为什么不先执行队头任务？这会带来什么影响？**
     源码 `execute()` 直接把刚进来的 `command` 作为 `firstTask` 传给 `addWorker(command, false)`，减少一次入队出队开销；副作用是线程池**不保证任务绝对按提交顺序执行**，后提交的任务可能比队列里的早执行。
  4. **在 Netty I/O 线程中能用 `CallerRunsPolicy` 吗？**
     一般不能。如果把阻塞型业务提交到业务线程池并配置 `CallerRunsPolicy`，一旦队列满就会反过来在 Netty `EventLoop` 线程同步执行耗时逻辑，直接卡死该 EventLoop 上挂载的所有连接心跳与读写。

- **【如何引到项目上】**：
  在 EchoFrame 中，[NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L88) 用有界 `ArrayBlockingQueue<>(1024)` 的 `preparationPool` 隔离弹幕鉴权/查库与 I/O 线程；另审查发现 [ThreadPoolConfig.uploadThreadPool()](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/ThreadPoolConfig.java#L15-L25) 配了 `DiscardPolicy`（当前未注入），建议关键链路避免静默丢弃。

---

### Q2. 为什么阿里规范禁止使用 `Executors` 创建线程池？核心线程数与最大线程数怎么估算？（★★★）

- **【直接背诵版】**：
  禁止直接用 `Executors` 工厂方法，核心原因是它屏蔽了队列容量和最大线程数等关键保护边界，高并发下极易触发 OOM 或线程数打爆。具体来说：1）`newFixedThreadPool` 和 `newSingleThreadExecutor` 默认使用无界 `LinkedBlockingQueue`（容量 `Integer.MAX_VALUE`），任务生产大于消费时会无限堆积直至堆内存 OOM；2）`newCachedThreadPool` 和 `newScheduledThreadPool` 允许最大线程数为 `Integer.MAX_VALUE`，突发流量会创建海量线程，耗尽栈内存和 CPU 上下文切换开销。因此生产中应手写 `ThreadPoolExecutor`，显式指定有界队列、带业务前缀的 `ThreadFactory` 和明确的拒绝策略。
  线程数估算先看业务类型：CPU 密集型一般设 $N_{\text{cpu}} + 1$（减少上下文切换，+1 弥补偶发页缺失）；I/O 密集型可按经验公式 $N_{\text{cpu}} \times (1 + \frac{WT}{ST})$ 或初期 $2 N_{\text{cpu}}$ 起步，但**公式只能给初值**，上线前必须结合压测监控队列深度、CPU 利用率、RT 与下游数据库连接池上限来动态微调。

- **【面试官追问与深挖】**：
  1. **线程数设太大具体会带来哪些问题？**
     每个线程默认占用约 1MB 栈空间（`-Xss`），线程过多直接触发 `OutOfMemoryError: unable to create native thread`；同时大量线程就绪会导致操作系统频繁上下文切换（保存/恢复寄存器、污染 CPU L1/L2 Cache），有效吞吐反而下降。
  2. **下游是 MySQL（连接池 20），上游业务线程池设成 200 合理吗？**
     不合理。如果这 200 个线程都强依赖数据库连接，180 个线程会在获取连接时阻塞空等，白占内存还放大排队延迟；线程池规模必须和下游瓶颈资源（DB 连接池、RPC 限流阈值）协同设计。
  3. **动态线程池（如美团 DynamicTP）底层是怎么做到运行时修改参数的？**
     `ThreadPoolExecutor` 原生提供了 `setCorePoolSize()`、`setMaximumPoolSize()` 和 `setKeepAliveTime()`；原生 `LinkedBlockingQueue` 的 `capacity` 是 `final` 的，动态线程池通常会自定义可修改容量的 `ResizableCapacityLinkedBlockQueue`，再结合配置中心推送和告警阈值实现实时调参。

- **【如何引到项目上】**：
  EchoFrame 里有三种典型实践：[NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L48) 的 `workerGroup` 设为 `2 * CPU`、`preparationPool` 用有界队列；[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L27-L57) 虽用 `newFixedThreadPool(4)`，但只提交 4 个常驻循环并由外层 `MAX_OUTSTANDING=400` 控上限；而 [SendMailUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/SendMailUtil.java#L13-L17) 直接向 `newFixedThreadPool(5)` 持续提交任务，建议改造为有界池。

---

### Q3. `synchronized` 的底层实现原理是什么？锁升级过程及 JDK 15+ 废弃偏向锁的原因？（★★★）

- **【直接背诵版】**：
  `synchronized` 是 JVM 内置的可重入悲观锁，底层依赖 `ObjectMonitor` 监视器实现。字节码层面，同步代码块用 `monitorenter`/`monitorexit` 加解锁（含异常表保底释放）；同步方法则在方法表标记 `ACC_SYNCHRONIZED`。
  为减少内核态互斥开销，JDK 1.6 在对象头 Mark Word 中引入**无锁 → 偏向锁 → 轻量级锁 → 重量级锁**的升级路径：1）**偏向锁**：无竞争时 CAS 写入线程 ID，同线程重入只比对 ID；2）**轻量级锁**：轻微交替竞争时撤销偏向，线程栈创建 `Lock Record` 并 CAS 指向它；3）**重量级锁**：真实多线程并发竞争失败后膨胀，Mark Word 指向堆外 `ObjectMonitor`，线程进入 `_cxq`/`_EntryList` 挂起切换内核态。
  注意：**JDK 15（JEP 374）起默认禁用并废弃偏向锁**，JDK 17 下默认直接走“无锁 → 轻量级锁 → 重量级锁”。

- **【面试官追问与深挖】**：
  1. **JDK 15 为什么默认禁用并废弃偏向锁？**
     第一，偏向锁最初是给 JDK 1.0 时代 `Vector`/`Hashtable` 等单线程频繁同步的遗留集合优化的，现代应用多用 `ArrayList`/`ConcurrentHashMap`，真正需要同步的代码通常就是多线程竞争场景；第二，偏向锁撤销（Revoke）必须在全局安全点（STW）暂停持锁线程，高并发下撤销成本远超收益，且大幅增加了 JVM 同步子系统的维护复杂度。
  2. **`ObjectMonitor` 内部核心结构是什么？竞争时线程怎么流转？**
     核心字段包括 `_owner`（当前持锁线程）、`_recursions`（重入次数）、`_cxq`（单向栈，刚竞争失败的线程先 CAS 入栈）、`_EntryList`（等待获取锁的队列）、`_WaitSet`（调用 `wait()` 释放锁后进入的集合）。释放锁时按默认策略从 `_EntryList` 或 `_cxq` 唤醒继任者，这也是 `synchronized` 默认非公平的原因之一（新来线程会先插队自旋抢锁）。
  3. **JVM 还有哪些针对 `synchronized` 的编译期/运行期优化？**
     **锁消除**（JIT 逃逸分析发现锁对象未逃逸出当前线程，直接消除加锁，如方法内的 `StringBuffer`）、**锁粗化**（把循环内连续对同一对象的加解锁合并为循环外一次加锁）、**自适应自旋**（重量级锁竞争时先短暂自旋，根据历史自旋成功率动态决定是否继续自旋，避免盲目切内核态）。
  4. **调用对象的 `hashCode()` 对偏向锁有什么影响？**
     计算 Identity HashCode 后，31 位哈希值会写入 Mark Word，挤占偏向线程 ID 的存储空间：未锁定状态下算过 hashCode 就无法再进入偏向态；已偏向状态下算 hashCode 会立即触发偏向撤销并膨胀为重量级锁（轻量级锁则可把原 Mark Word 暂存进栈帧 `Displaced Mark Word`）。

- **【如何引到项目上】**：
  EchoFrame 有正反两例：[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L216-L243) 只锁单个 `Room` 实例缩小粒度；而 [UserServiceImpl.saveUserAndGenerateToken()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L415-L445) 用了 `synchronized (account.intern())`，我复盘指出它存在常量池共享锁风险且多实例下失效，集群仍需 DB 唯一约束兜底。

---

### Q4. `volatile` 的作用是什么？底层如何通过内存屏障与缓存一致性协议保证可见性和禁止指令重排？（★★★）

- **【直接背诵版】**：
  `volatile` 是 Java 提供的轻量级同步修饰符，它有两个核心语义：**保证跨线程可见性**和**禁止指令重排序**，但**不保证复合操作的原子性**（如 `count++` 仍是读-改-写三步）。
  底层实现分两层：1）**JVM 内存屏障层**：遵循 JMM 规范，编译器在 `volatile` 写之前插入 `StoreStore` 屏障、写之后插入 `StoreLoad` 屏障，在 `volatile` 读之后插入 `LoadLoad` 和 `LoadStore` 屏障，防止普通读写与 `volatile` 读写跨屏障重排；2）**CPU 硬件指令层**：在 x86 架构（TSO 内存模型）下，HotSpot 会为 `volatile` 写生成带 `lock` 前缀的汇编指令（如 `lock addl $0x0,(%rsp)`）。该指令既充当全能屏障禁止重排，又会强制把当前 CPU 核心的 Store Buffer 刷回缓存/主存，并借助 **MESI 缓存一致性协议**通过总线嗅探使其他 CPU 核心中该变量的缓存行失效（置为 Invalid），从而保证其他线程下一次读取必然拿到最新值。

- **【面试官追问与深挖】**：
  1. **为什么双重检查锁定（DCL）单例必须给引用加上 `volatile`？**
     `instance = new Singleton()` 分三步：1 分配内存、2 执行构造初始化对象、3 将引用指向内存地址。如果不加 `volatile`，JIT 或 CPU 可能把 2 和 3 重排，导致线程 B 在外层判空 `instance != null` 时拿到一个**半初始化对象**（字段还是零值），引发空指针或脏状态。
  2. **有了 MESI 缓存一致性协议，为什么还需要 `volatile`？**
     两个原因：第一，编译器和 CPU 会把高频访问的变量直接缓存在寄存器里或重排指令，根本不读内存；第二，现代 CPU 为隐藏写延迟在核心和 L1 Cache 之间加了异步的 **Store Buffer** 和 **Invalidate Queue**，普通写入不会立刻同步出去，`lock` 前缀指令会排空 Store Buffer 并确保失效消息落地。
  3. **32 位 JVM 下 `long`/`double` 的非原子性协定与 `volatile` 有关系吗？**
     JMM 允许 32 位 JVM 将未加 `volatile` 的 64 位 `long`/`double` 读写拆成两次 32 位操作（可能出现高低位撕裂），加上 `volatile` 则强制要求 64 位读写原子性；在当今主流 64 位 HotSpot JVM 上，普通 `long`/`double` 读写也已实现原子性，但可见性仍需 `volatile`。

- **【如何引到项目上】**：
  EchoFrame 的 [BulletIngestionService.timestampType()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L115-L126) 正是标准的 `volatile` + DCL 实战：将数据库列类型懒加载到 [private volatile String timestampType](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L22)，局部变量读一次减少重复屏障开销，保证跨线程安全发布。

---

### Q5. `ReentrantLock` 和 `synchronized` 的区别是什么？公平锁、非公平锁与 `Condition` 如何实现？（★★★）

- **【直接背诵版】**：
  两者都是可重入的独占悲观锁，在 JDK 1.6 锁优化后常规并发下吞吐差距已经很小，核心区别在**实现层次与灵活性**上：
  1. **底层实现**：`synchronized` 是 JVM 关键字，基于 C++ `ObjectMonitor`；`ReentrantLock` 是 JDK 层面基于 AQS（Java 代码 + CAS + `LockSupport`）实现的类。
  2. **锁释放方式**：`synchronized` 在退出同步块或抛异常时自动释放；`ReentrantLock` 必须在 `try-finally` 中手动 `unlock()`，否则易造成永久死锁。
  3. **高级能力**：`ReentrantLock` 支持**响应中断**（`lockInterruptibly()`）、**尝试非阻塞或超时获取锁**（`tryLock(timeout)`）、**可选公平/非公平模式**，以及通过 `newCondition()` 创建**多个条件等待队列**精准唤醒；`synchronized` 仅支持非公平模式，且一个对象只有一个 `WaitSet`。
  因此常规同步优先用简洁安全的 `synchronized`；需要超时防死锁、可中断取消、公平排队或多条件精准通知时选 `ReentrantLock`。

- **【面试官追问与深挖】**：
  1. **公平锁和非公平锁在 AQS 源码里只差哪一行？为什么默认选非公平？**
     在 `FairSync.tryAcquire()` 里，当 `state == 0` 时会先调用 `!hasQueuedPredecessors()` 检查 AQS 同步队列里有没有比自己排得更早的线程，没有才 CAS 抢锁；而 `NonfairSync`（默认）不管队列里有没有人直接尝试 CAS 抢锁，失败才老实入队。非公平锁吞吐量更高，因为刚释放锁的瞬间新到达的线程正在 CPU 上运行，直接拿锁省去了“唤醒队头线程 → 操作系统调度 → 上下文切换”的开销，但代价是极端高竞争下队列中线程可能饥饿。
  2. **`Condition` 是如何实现多条件精准唤醒的？和 `Object.wait()` 有何异同？**
     每个 `ConditionObject` 维护自己独立的单向条件等待队列（`firstWaiter`/`lastWaiter`）。调用 `await()` 会先释放当前持有的全部重入锁，封装节点入条件队列并 `park`；调用 `signal()` 会把该条件队列的队头节点转移回 AQS 的同步阻塞队列参与抢锁。因此生产者-消费者场景可以用 `notFull` 和 `notEmpty` 两个 `Condition` 分别唤醒对方，避免 `notifyAll()` 引发的“惊群”和无效锁竞争。
  3. **`ReentrantLock` 可重入是怎么计数的？释放漏调一次会怎样？**
     每次重入将 AQS 的 `state` 加 1，每次 `unlock()` 减 1；只有减到 0 才真正清除 `exclusiveOwnerThread` 并唤醒后继节点。如果加锁 2 次只解锁 1 次，`state` 仍为 1，其他线程将永远阻塞。

- **【如何引到项目上】**：
  EchoFrame 的 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L60-L107) 目前用 `synchronized` + `wait/notifyAll` 协调 4 个写线程，逻辑简单；复盘发现单 `WaitSet` 广播唤醒会惊醒全部空闲写线程，若未来线程规模扩大，建议改为 `ReentrantLock` + `Condition` 精准唤醒。

---

### Q6. AQS（`AbstractQueuedSynchronizer`）的核心原理是什么？`state`、CLH 队列与独占/共享模式如何协作？（★★★）

- **【直接背诵版】**：
  AQS 是 JUC 绝大多数同步器（`ReentrantLock`、`Semaphore`、`CountDownLatch`、`ReentrantReadWriteLock`）的抽象底座，采用**模板方法模式**把“锁语义判定”和“线程排队阻塞”解耦。
  它的核心由三部分组成：1）**状态变量 `volatile int state`**：代表共享资源状态，具体含义由子类定义（例如 `ReentrantLock` 里表示重入次数，`Semaphore` 里表示剩余许可数，`CountDownLatch` 里表示倒计时）；2）**FIFO 双向同步队列（CLH 变体）**：未抢到资源的线程被封装成 `Node` 通过 CAS 尾插进双向链表排队；3）**底层挂起唤醒原语**：借助 `LockSupport.park()` 和 `unpark()` 阻塞和唤醒节点线程。
  AQS 支持**独占模式**（同一时刻仅一线程持有，子类覆写 `tryAcquire`/`tryRelease`）和**共享模式**（允许多个线程同时持有，子类覆写 `tryAcquireShared`/`tryReleaseShared`，释放或获取成功有剩余资源时会向后传播唤醒多个后继共享节点）。

- **【面试官追问与深挖】**：
  1. **为什么 AQS 入队时采用尾插法，但唤醒后继节点时遇到 `next == null` 要从 `tail` 向前遍历找？**
     节点 CAS 尾插分为三步：`node.prev = oldTail` → `CAS(tail, oldTail, node)` → `oldTail.next = node`。这三步不是整体原子的，在第二步成功、第三步还没执行完的瞬间，`prev` 指针已经稳定连通，但 `oldTail.next` 暂时还是 `null`。所以从 `tail` 沿 `prev` 反向遍历一定不会漏掉刚入队的节点。
  2. **头节点 `head` 是什么角色？为什么队列里要放一个虚拟哨兵节点？**
     `head` 始终代表“当前已经拿到锁的线程节点”（或初始化时的空哨兵节点），真正排队等唤醒的从 `head.next` 开始。放一个哨兵头节点可以统一入队、出队和前驱检查逻辑，不需要每次判空特殊处理。
  3. **JDK 17 中的 AQS 和 JDK 8 相比内部结构有什么变化？**
     核心思想完全一致（`state` + 双向 FIFO 队列 + `LockSupport`），但 JDK 14+（包括 JDK 17）对 `Node` 做了精简重构：不再用单一 `Node` 加 `waitStatus`（如 `SIGNAL=-1`）硬撑，而是拆出了 `ExclusiveNode`、`SharedNode`、`ConditionNode` 子类，状态改为 `WAITING(1)`、`CANCELLED(0x80000000)`、`COND(2)` 位标志，代码更清晰且减少了字段占用。

- **【如何引到项目上】**：
  在 EchoFrame 中，封面图动态缩略图转码需要拉起本地 FFmpeg 进程，非常耗 CPU 和内存，[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L21) 使用了基于 AQS 共享模式的 `new Semaphore(2)`，配合 [tryAcquire(3, TimeUnit.SECONDS)](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L43-L53) 把并发转码进程严格限制在 2 个以内，超时直接降级返回 `null` 回退原图，防止图片突发请求打爆机器 CPU。

---

### Q7. `ThreadLocal` 的底层原理是什么？为什么会发生内存泄漏？线程池场景下如何正确使用？（★★★）

- **【直接背诵版】**：
  `ThreadLocal` 提供**线程局部隔离变量**，让同一份变量在每个线程里拥有独立副本，从而避免并发共享竞争。
  底层关键在于**数据存在 `Thread` 自己身上，而不是 `ThreadLocal` 里**：每个 `Thread` 对象维护一个 `ThreadLocal.ThreadLocalMap threadLocals` 属性；这个 Map 内部是一个 `Entry[]` 数组，以 `ThreadLocal` 实例作为 Key、业务对象作为 Value，采用**开放寻址法（线性探测）**解决哈希冲突，初始容量 16、负载阈值 2/3。
  **内存泄漏的根本原因**是 `Entry` 继承了 `WeakReference<ThreadLocal<?>>`：Key 是弱引用，Value 却是强引用。当外部不再持有该 `ThreadLocal` 强引用时，下次 GC 会回收 Key 使其变为 `null`，但 Value 仍挂在 `当前线程 → threadLocals → Entry → Value` 这条强引用链上。在 Tomcat 等线程池场景中，核心线程长期存活不销毁，如果不主动清理，这些 `Key == null` 的 Value 就会滞留堆中导致内存泄漏，更严重的是线程复用时可能把上一个用户的上下文串给下一个请求。
  **最佳实践**：声明为 `private static final`，并在 `try-finally` 块中强制调用 `threadLocal.remove()`。

- **【面试官追问与深挖】**：
  1. **既然弱引用不能彻底解决内存泄漏，为什么 Key 还要设计成弱引用而不是强引用？**
     这是“两害相权取其轻”的兜底设计。如果 Key 是强引用，一旦业务忘掉 `remove()`，即便外部把 `ThreadLocal` 引用置空，Key 和 Value 都永远无法被回收；做成弱引用后，至少 Key 能被 GC 回收变为 `null`，而 `ThreadLocalMap` 在后续执行 `get()`、`set()`、`remove()` 时会触发启发式清理（`expungeStaleEntry`），顺手擦除 `Key == null` 的过期 `Entry`。
  2. **`ThreadLocalMap` 为什么不用拉链法，而用开放寻址法？哈希增量 `0x61c88647` 有什么讲究？**
     一般单线程里的 `ThreadLocal` 数量较少，开放寻址法直接用扁平数组存储，省去链表节点对象头内存、局部性更好；`0x61c88647` 是黄金分割数相关的斐波那契散列魔数，在长度为 $2^n$ 的数组上连续累加取模能极其均匀地散列槽位，大幅降低线性探测冲突率。
  3. **如果父线程把对象放进 `ThreadLocal`，子线程或线程池任务能读到吗？**
     普通 `ThreadLocal` 完全读不到；`InheritableThreadLocal` 仅在 `new Thread()` 创建子线程那一刻浅拷贝父线程的 `inheritableThreadLocals`，对已提前创建并复用的线程池无效（详见 Q18）。

- **【如何引到项目上】**：
  EchoFrame 没有手写容易漏 `remove()` 的静态 `ThreadLocal`，而是由 [JWTInterceptor.preHandle()](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L68) 先清理再写 `HttpServletRequest` 属性，[CurrentUser.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L10-L20) 注入 Spring 请求代理读取，把 `ThreadLocal` 生命周期托管给 Spring MVC `RequestContextHolder` 自动回收。

---

### Q8. CAS 的底层原理是什么？存在哪些问题及对应解法？（★★★）

- **【直接背诵版】**：
  CAS（Compare-And-Swap）是乐观无锁原语，含三个操作数：**内存位置 V、预期原值 A、新值 B**——仅当 V 等于 A 时才原子更新为 B，否则失败返回由上层决定重试或放弃。
  Java 中原子类和 AQS 通过 `Unsafe`（JDK 9+ 更推荐 `VarHandle`）调用本地方法，在 x86 上落为 `lock cmpxchg` 指令，优先借助缓存锁（MESI 锁单个缓存行）保证多核原子性。
  CAS 有三大经典缺陷及解法：1）**ABA 问题**（值 A→B→A 导致误判）→ 用 `AtomicStampedReference` 加版本号或 `AtomicMarkableReference` 加标记；2）**高竞争自旋开销大** → 热点计数换 `LongAdder` 分段写，或限次自旋转阻塞；3）**仅保单变量原子** → 多字段封装为不可变对象并用 `AtomicReference` 整体替换。

- **【面试官追问与深挖】**：
  1. **什么场景下 ABA 问题真的会造成严重 Bug？**
     纯数值累加通常不敏感，但在**无锁栈/链表**等指针结构中非常致命：线程 1 准备把栈顶 A 换成 B（因为看到 `A.next = B`），期间线程 2 弹出 A 和 B、把 B 释放又重新压回 A（此时 `A.next = C`），线程 1 醒来看到栈顶还是 A 便 CAS 成功，导致栈顶指向了已被释放的悬空节点 B。
  2. **JDK 9+ 的 `VarHandle` 相比 `Unsafe` 有什么优势？**
     `Unsafe` 属于非标准内部 API 且绕过类型/边界检查易导致 JVM 崩溃；JDK 9 引入的 `VarHandle` 是强类型、安全且标准化的变量句柄，不仅支持 `compareAndSet`，还提供了 `getOpaque`、`getAcquire`/`setRelease` 等细粒度内存序控制，JDK 17 内部众多 JUC 类已逐步迁移到 `VarHandle`。
  3. **现代多核 CPU 执行 `lock cmpxchg` 一定会锁住整条内存总线吗？**
     不会。现代处理器（P6 架构以后）如果操作的数据完整落在单个 64 字节缓存行内，会优先使用**缓存锁（Cache Locking）**，通过 MESI 协议仅独占该缓存行，不影响其他核访问别的内存地址；只有数据跨缓存行或位于不可缓存内存区域时才会回退为总线锁。

- **【如何引到项目上】**：
  EchoFrame 里有两处非常贴切的 CAS 实战：一是 [DanmakuMetrics.allowSlowLog()](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L62-L70)，用 `AtomicLong lastSlowLog.compareAndSet(previous, now)` 实现无锁的 1 秒慢日志限流，高并发下同时只有 1 个线程 CAS 成功打日志，其余线程直接跳过不自旋；二是 [RoomBatchBroadcaster.close()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L374-L376)，用 `AtomicBoolean.compareAndSet(false, true)` 保证停机清理逻辑幂等且仅执行一次。而高频写计数则避免用单 `AtomicLong` 自旋，改用了 `LongAdder`。

---

### Q9. 什么是 JMM（Java 内存模型）？它解决什么问题？`happens-before` 有哪些核心规则？（★★★）

- **【直接背诵版】**：
  JMM（Java 内存模型）不是 JVM 堆/栈物理分区，而是**规范多线程读写共享变量行为的抽象契约**，用来屏蔽不同 CPU（如 x86 与 ARM）和编译器优化差异，保障**原子性、可见性、有序性**。它将内存抽象为主内存和线程私有工作内存（对应寄存器、Store Buffer 和各级缓存），规定共享变量修改必须同步回主内存才能被其他线程感知。
  为了降低心智负担，JMM 对外提供 **`happens-before`（先行发生）** 承诺——只要 A `happens-before` B，A 的结果就对 B 可见。核心规则包括：1）程序顺序规则；2）监视器锁规则（解锁先于后续加锁）；3）`volatile` 规则（写先于后续读）；4）线程启动 `start()` 与终止 `join()` 规则；5）线程中断规则；6）传递性规则（A hb B 且 B hb C ⇒ A hb C）。

- **【面试官追问与深挖】**：
  1. **把 JMM 和 JVM 运行时数据区混为一谈是大忌，二者怎么一句话区分？**
     JVM 运行时数据区描述的是**内存物理划分**（堆、方法区、虚拟机栈、本地方法栈、PC 寄存器）；JMM 描述的是**多线程交互的可见性与重排序规范**，主内存大致对应堆和方法区中的共享变量，工作内存大致对应线程栈帧加 CPU 寄存器/缓存。
  2. **什么是“安全发布”（Safe Publication）？`final` 字段在 JMM 中有特殊内存语义吗？**
     安全发布指确保其他线程看到对象引用时，对象构造方法已经彻底完成。除了 `volatile`、`synchronized`、`static` 静态初始化块外，JMM 对 **`final` 字段**有专门的重排序规则：禁止把构造方法内对 `final` 域的写入重排到构造方法之外（只要构造中不把 `this` 逸出），因此不可变对象的 `final` 字段天然跨线程安全可见。
  3. **传递性规则在日常并发里有什么经典应用？**
     经典场景是“普通变量写 + `volatile` 标志位写”：线程 A 先写 `data = 42` 再写 `volatile ready = true`，线程 B 读到 `ready == true` 后再读 `data`。按程序顺序 `data写 hb ready写`，按 volatile 规则 `ready写 hb ready读`，按程序顺序 `ready读 hb data读`，由传递性可推得 `data写 hb data读`，所以 `data` 不加 `volatile` 也一定可见（类似 `ConcurrentHashMap` / AQS 中大量利用这个“捎带”效应）。

- **【如何引到项目上】**：
  EchoFrame 的弹幕房间广播 [RoomBatchBroadcaster.Broadcast](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L276-L308) 很好地体现了安全发布与 happens-before 传递性：每个广播批次封装成字段大多为 `final` 的 `Broadcast` 对象交给多个 Netty `EventLoop` 分片异步写入，每个分片完成时调用 `blocked.addAndGet(...)` / `failed.addAndGet(...)`，最后通过 `remaining.decrementAndGet() == 0` 汇合；由于原子变量操作建立了跨线程 happens-before 链，最后一个归零的线程读取 `blocked.get()`、`failed.get()` 与 `dispatchDone` 都能保证看到各分片的完整写入结果。

---

### Q10. `CompletableFuture` 的核心原理、常用编排 API 与避坑要点有哪些？（★★★）

- **【直接背诵版】**：
  `CompletableFuture` 是 JDK 8 引入的异步编排工具，同时实现了 `Future` 和 `CompletionStage` 接口，解决了老版 `Future.get()` 只能阻塞轮询、无法链式回调和组合多个异步任务的痛点。
  底层结构非常精巧：内部维护一个 `volatile Object result` 存放结果（正常值、封装的 `AltResult` 异常或 `NIL` 占位），以及一个 `volatile Completion stack`（**Treiber 无锁栈**，通过 CAS 头插挂载所有依赖当前结果的后续回调节点）。一旦任务完成写入 `result`，就会弹出栈中回调链并按顺序触发下游节点，从而把异步依赖串成一张 DAG（有向无环图）。
  常用编排 API 可按四类记忆：1）创建：`supplyAsync`（有返回值）、`runAsync`（无返回值）；2）串行转换：`thenApply`、`thenAccept`、`thenCompose`（扁平化嵌套 Future）；3）并行聚合：`thenCombine`（合并两个结果）、`allOf`（等待全部完成）、`anyOf`（任一完成即返回）；4）异常与超时：`exceptionally`、`handle`、`whenComplete`，以及 JDK 9+ 新增的 `orTimeout()` / `completeOnTimeout()`。

- **【面试官追问与深挖】**：
  1. **`thenApply` 和 `thenApplyAsync` 执行回调的线程有什么区别？**
     不带 `Async` 的版本（如 `thenApply`、`whenComplete`）：如果注册回调时前置任务**已经完成**，就由当前调用线程直接同步执行；如果尚未完成，则由**完成前置任务的那个线程**顺手执行。带 `Async` 的版本则会强制提交给线程池异步执行——若未传自定义 `Executor`，默认进入全局共享的 `ForkJoinPool.commonPool()`。
  2. **使用 `CompletableFuture` 最容易踩的 3 个生产坑是什么？**
     第一，**不传自定义线程池**，I/O 阻塞任务把 `ForkJoinPool.commonPool()`（默认线程数 `CPU - 1`）占满，连累全进程并行流和其他异步任务；第二，**父子任务共用同一个有界线程池且父任务调用 `.get()`/`.join()`**，高并发下所有线程都被父任务占住等子任务，子任务却在队列里排不到线程，形成**线程池死锁**；第三，**忘记处理异常或加超时**，异常被吞进 Future 对象里不暴露，或下游丢回调导致调用方永久挂起。
  3. **`allOf()` 返回 `CompletableFuture<Void>`，如何优雅获取全部子任务的结果？**
     先对所有子 Future 调用 `CompletableFuture.allOf(list.toArray(CompletableFuture[]::new)).get(timeout, unit)` 等待整体完成，再遍历原 `list` 调用每个子 Future 的 `.join()`（此时均已完成不会阻塞）收集结果。

- **【如何引到项目上】**：
  EchoFrame 的 [RocketMQProducer.sendMessageAsync()](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22-L40) 将 `SendCallback` 转为 `CompletableFuture` 并加 `orTimeout(4s)` 兜底回调丢失（注：超时时 Broker 仍可能已接收）；[WebSocketHandler.send()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L192-L212) 在 `whenComplete` 中切回 `ctx.executor()`；[RocketMQConsumer.consume()](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L66-L70) 则用 `allOf().get(30s)` 等待批量落库。

---

### Q11. 产生死锁的四个必要条件是什么？工程中如何预防、排查与避免“线程饥饿死锁”？（★★★）

- **【直接背诵版】**：
  死锁指多个线程互持对方所需锁资源并无限等待。它必须同时满足四个必要条件：1）**互斥**（资源独占）；2）**占有且等待**（持锁同时等新锁）；3）**不可剥夺**（已获资源不能强抢）；4）**循环等待**（形成首尾等待环）。
  工程预防核心是破坏后三个条件：最常用是**按统一全局顺序加锁**（如按 ID 升序破坏循环等待）；其次是**带超时抢锁**（`tryLock(timeout)` 失败则回退释放已持锁）与缩小锁粒度。
  线上排查首选 `jstack <pid>` 或 `jcmd <pid> Thread.print` 查看 `Found one Java-level deadlock`，或用 Arthas `thread -b` 定位阻塞源。另外还需警惕有界池里“父任务占槽位等子任务”造成的**线程饥饿死锁**。

- **【面试官追问与深挖】**：
  1. **按业务 ID 升序加锁就能承诺系统“绝对无死锁”吗？**
     **不能**。按固定顺序加锁只是降低了当前代码路径上的循环等待风险；在真实数据库与多业务场景里，其他并发事务可能通过不同二级索引路径反序访问行锁、间隙锁（Gap Lock）冲突、或者不同层（应用锁 + DB 锁 + 连接池）嵌套持有资源，依然可能形成环路。因此只能说“显著降低竞争与死锁风险”，并始终保留超时/重试兜底。
  2. **什么是“线程饥饿死锁”（Thread Starvation Deadlock），比普通互斥死锁更隐蔽在哪？**
     在有界线程池或有限并发槽位中，父任务占住执行槽位后同步等待子任务完成，而子任务需要向**同一个池子**申请槽位才能启动；高并发下所有槽位都被父任务占满，子任务永远得不到调度，系统彻底卡死。因为不涉及 `ObjectMonitor` 或 `ReentrantLock` 循环等待，`jstack` 的自动死锁检测甚至报不出来！
  3. **死锁、活锁和饥饿有什么区别？**
     死锁是线程全部进入 `BLOCKED`/`WAITING` 彻底不动；活锁是线程都在运行（`RUNNABLE`）但彼此礼让重试、状态反复切换却无法推进（如冲突退避不加随机抖动）；饥饿是某个线程因优先级低或非公平锁长期抢不到资源而一直等待。

- **【如何引到项目上】**：
  双项目各有经典案例：EchoFrame [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L47-L56) 用 `TreeSet` 按 `video_id` 升序加 `FOR UPDATE` 锁，与 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86-L88) 保持统一顺序以降低死锁风险（不承诺绝对无死锁）；PaperPilot [FairAgentScheduler.run_children()](../../paperpilot/src/research/agent_scheduler.py#L247-L308) 在父任务等待子任务前主动释放并发槽位，规避有限槽位下的父子饥饿死锁。

---

### Q12. Java 线程有哪几种状态（生命周期）？线程创建有哪几种方式，各自有什么区别？（★★★）

- **【直接背诵版】**：
  在 `Thread.State` 枚举中，Java 线程有 **6 种状态**：1）`NEW`（已 `new Thread()` 但尚未调用 `start()`）；2）`RUNNABLE`（涵盖操作系统层面的**就绪 Ready** 和**运行中 Running**，以及等待网络/磁盘 I/O 时在 JVM 视角的运行态）；3）`BLOCKED`（竞争 `synchronized` 监视器锁失败时的阻塞态）；4）`WAITING`（无限期等待其他线程显式唤醒，如 `Object.wait()`、`Thread.join()`、`LockSupport.park()`）；5）`TIMED_WAITING`（带超时时间的等待，如 `Thread.sleep(ms)`、`wait(ms)`、`parkNanos()`）；6）`TERMINATED`（`run()` 执行完毕或未捕获异常退出，不能二次 `start()`）。
  常见创建或提交线程任务的 4 种写法：继承 `Thread`、实现 `Runnable`、实现 `Callable` + `FutureTask`（支持返回值和抛出受检异常）、以及使用**线程池**提交任务。本质上在 JVM 里创建线程的方式只有构建 `Thread` 并调用 `start()`，推荐使用实现 `Runnable`/`Callable` 配合线程池的方式，避免单继承限制并实现线程复用与生命周期管控。

- **【面试官追问与深挖】**：
  1. **调用 `ReentrantLock.lock()` 没抢到锁时，线程处于 `BLOCKED` 还是 `WAITING`？**
     处于 **`WAITING`**（如果是 `tryLock(timeout)` 则是 `TIMED_WAITING`），而不是 `BLOCKED`！因为 `BLOCKED` 在 Java 中专指等待进入 `synchronized` 监视器锁，而 `ReentrantLock` 底层通过 AQS 调用 `LockSupport.park()` 挂起线程。排查 `jstack` 时这是极容易看错的细节。
  2. **直接调用 `thread.run()` 和调用 `thread.start()` 有什么区别？**
     直接调用 `run()` 只是在当前调用线程里执行一个普通 Java 方法，不会创建新操作系统线程；调用 `start()` 会经过本地方法 `start0()` 向操作系统申请创建内核线程，并在新线程里回调 `run()`。对同一个 `Thread` 对象重复调用 `start()` 会抛出 `IllegalThreadStateException`。
  3. **守护线程（Daemon Thread）和用户线程的区别？使用守护线程有什么风险？**
     当 JVM 中所有用户线程全部结束时，不管守护线程有没有执行完，JVM 都会直接退出（`finally` 块都未必有机会执行）。因此 I/O 落盘或事务收尾类任务如果设为守护线程，必须配合 `@PreDestroy` 等优雅停机钩子显式等待收尾。

- **【如何引到项目上】**：
  EchoFrame 在线程创建与属性管理上有清晰分工：[NettyService.start()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L90-L101) 启动独立的具名线程 `netty-starter` 异步绑定端口，并在捕获 `InterruptedException` 时恢复中断标记；而 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L50-L56) 通过自定义 `ThreadFactory` 将 4 个落库工作线程统一命名为 `danmaku-writer-1..4` 并设为守护线程，同时在 `@PreDestroy` 的 `close()` 中做停机清理，既方便 `jstack` 排障又不阻塞进程退出。

---

### Q13. `Thread.sleep()` 和 `Object.wait()` 有什么区别？为什么 `wait()`/`notify()` 必须在 `synchronized` 中且用 `while` 判断？（★★★）

- **【直接背诵版】**：
  两者都让线程暂停，但核心区别在四点：1）**所属类**：`sleep()` 是 `Thread` 静态方法，`wait()` 是 `Object` 实例方法；2）**是否放锁（最关键）**：`sleep()` 抱着锁睡觉不释放任何锁，`wait()` 会**立刻释放当前对象监视器锁**并进入 `_WaitSet`；3）**唤醒方式**：`sleep(ms)` 到点自醒，无参 `wait()` 需其他线程对同对象调 `notify()`/`notifyAll()` 后再重新抢锁；4）**前提**：`wait()`/`notify()` 必须在 `synchronized` 内调用，否则抛 `IllegalMonitorStateException`。
  `wait()` 必须配 `synchronized` 是为防止**唤醒丢失**（刚判断完条件还没挂起就被提前 `notify`）；必须用 `while` 而非 `if` 是为防操作系统**虚假唤醒**及重新抢锁期间条件再次失效。

- **【面试官追问与深挖】**：
  1. **什么叫操作系统层面的虚假唤醒（Spurious Wakeup）？**
     底层 POSIX `pthread_cond_wait` 在多核调度或信号处理等极端情况下，允许在没有任何线程调用 `signal`/`broadcast` 时也从等待中返回；另外即使是被 `notifyAll()` 正常唤醒，多个等待线程里第一个抢到锁的线程可能就把队列里的唯一元素取走了，第二个线程拿到锁时条件已不再成立，所以必须 `while` 循环重检条件。
  2. **`notify()` 和 `notifyAll()` 有什么区别？什么情况下用 `notify()` 会引发死锁？**
     `notify()` 随机唤醒 `_WaitSet` 中的一个线程，`notifyAll()` 唤醒全部。在多生产者-多消费者共用同一把锁的模型下，如果消费者消费完调用 `notify()`，可能刚好唤醒了另一个同类型的消费者而非生产者，结果所有消费者发现队列为空继续 `wait()`、所有生产者又因队列满或没被唤醒全部卡死，造成“假死锁”。
  3. **`Thread.yield()` 和 `Thread.sleep(0)` 有什么区别？**
     `yield()` 只是给操作系统调度器一个“愿意让出当前 CPU 时间片”的提示，不保证生效，且通常优先让给同优先级或更高优先级线程，同样不释放锁；`sleep(0)` 在部分平台会触发一次调度器重选，但现代并发更推荐用 JUC 显式同步原语而不是靠 `yield`/`sleep` 碰运气。

- **【如何引到项目上】**：
  EchoFrame 的弹幕合并写入调度器 [BulletWriteScheduler.take()](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L84-L107) 就是 `synchronized` + `while` + `wait()` 的教科书级应用：在 `synchronized` 方法内用 `while (!closed)` 循环检查是否有视频攒够 `MAX_BATCH`（50 条）或超过 20ms 合并窗口；条件未满足时，无待写任务就 `wait()`、有窗口剩余就调用 `TimeUnit.NANOSECONDS.timedWait(this, waitNanos)` 精准等待并释放锁，从而让生产者 `submit()` 能够立刻获取锁写入新弹幕并调用 `notifyAll()` 唤醒工作线程。

---

### Q14. `CountDownLatch`、`CyclicBarrier` 和 `Semaphore` 的原理与适用场景有何区别？（★★★）

- **【直接背诵版】**：
  三者都是 JUC 线程协作工具，核心区别在**用途、底层与复用性**：
  1. **`CountDownLatch`（倒计时门闩）**：让线程等待另外 N 个操作完成。基于 AQS 共享模式，`state` 初始化为 N，`countDown()` 减 1，`await()` 阻塞直到归零放行；**一次性不可重置**，常用于服务启动初始化或并行调用聚合。
  2. **`CyclicBarrier`（循环栅栏）**：让一组 N 个线程互相等待，全部到齐后一起继续（可配 `barrierAction`）。基于 `ReentrantLock` + `Condition` 实现，**可循环复用**，适合多阶段分批并行计算。
  3. **`Semaphore`（信号量）**：限制同一时刻访问资源的并发线程上限。基于 AQS 共享模式，`state` 存可用许可数，`acquire()` 扣减、`release()` 归还，支持公平/非公平，常用于并发限流与池化保护。

- **【面试官追问与深挖】**：
  1. **`CountDownLatch` 某个子线程抛异常忘了 `countDown()` 会怎样？怎么防御？**
     `state` 永远降不到 0，主线程调用无参 `await()` 会无限期挂起。防御双保险：子线程必须在 `finally` 块里执行 `countDown()`，同时主线程永远优先使用带超时的 `await(timeout, unit)`，超时后打告警并走降级逻辑。
  2. **`CyclicBarrier` 等待过程中如果有一个线程被中断或超时，其他线程会怎么样？**
     屏障会进入“破损状态”（`generation.broken = true`），并唤醒所有其他正在 `await()` 的线程，直接抛出 `BrokenBarrierException`，避免其余线程傻等；需要调用 `reset()` 才能恢复使用。
  3. **`Semaphore` 的 `release()` 可以在未 `acquire()` 时调用吗？会带来什么隐患？**
     可以，JUC 的 `Semaphore` 不强校验调用者是否先获取过许可，直接调用 `release()` 会让 `state` 凭空增大，导致实际并发上限被撑破！因此务必像加锁一样记录 `boolean acquired = semaphore.tryAcquire(...)`，仅当 `acquired == true` 时才在 `finally` 中 `release()`。

- **【如何引到项目上】**：
  EchoFrame 在动态生成视频封面 WebP 缩略图时，需要调用本地 FFmpeg 进程转码，CPU 开销极大，[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L21) 与 [get()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L41-L54) 用 `new Semaphore(2)` 把同时运行的 FFmpeg 并发数卡死在 2 个；代码严格先记录 `boolean acquired = slots.tryAcquire(3, TimeUnit.SECONDS)`，并在 `finally` 中判断 `if (acquired) slots.release()` 防止许可泄漏或超发，同时外层还用 `ConcurrentHashMap<String, CompletableFuture<byte[]>> pending` 合并同一个封面 key 的并发请求（single-flight），避免重复转码。

---

### Q15. `LongAdder` 为什么在高并发写场景下比 `AtomicLong` 性能更好？它有哪些局限性？（★★）

- **【直接背诵版】**：
  `LongAdder` 是 JDK 8 引入的高并发累加器，核心思想是**空间换时间 + 分段写分散热点**。
  `AtomicLong` 所有线程都用 CAS 争抢同一个 `volatile long value`，高并发写下自旋失败率极高且多核缓存行频繁失效。`LongAdder`（继承 `Striped64`）则维护一个 `base` 变量和按需扩容（上限为 CPU 核心数）的 `Cell[]` 数组：无竞争直接改 `base`；一旦竞争就按线程探针哈希分散到各自 `Cell` 槽位独立 CAS 累加，且每个 `Cell` 带 `@Contended` 防伪共享；最后 `sum()` 时再合并 `base` 和所有 `Cell`。
  **三大局限**：1）`sum()` 过程不加锁，返回的是**最终一致近似值**而非强一致瞬时快照；2）只做加减统计，**不支持 `compareAndSet`**；3）`Cell[]` 加填充更占内存，低并发下反而略逊于 `AtomicLong`。

- **【面试官追问与深挖】**：
  1. **低并发场景下 `LongAdder` 一定比 `AtomicLong` 快吗？**
     不一定。在低竞争场景下两者性能几乎持平，甚至 `AtomicLong` 因对象更小、不涉及 `Cell` 探测和 `sum()` 遍历而略占优势；只有在**多线程高并发频繁写、低频读**（如监控指标、QPS 统计）场景下，`LongAdder` 吞吐优势才是指数级的。
  2. **`LongAdder` 的 `Cell[]` 数组最大能扩容到多大？扩容并发冲突怎么处理？**
     最大扩容上限是 `NCPU`（当前机器可用 CPU 核心数，向上取 2 的幂），因为同一瞬间物理并发执行的线程数不会超过核心数，再扩没有意义。数组初始化和扩容时通过 `Striped64` 中的 `volatile int cellsBusy` 自旋标记位（CAS 0 → 1）实现轻量互斥。
  3. **需要做“序列号生成”或“抢占式限流标志”时，能用 `LongAdder` 替代 `AtomicLong` 吗？**
     绝对不行。序列号生成必须保证每次 `incrementAndGet()` 返回全局唯一且严格递增的值，限流标记需要强一致的 `compareAndSet`；这类场景必须用 `AtomicLong`。

- **【如何引到项目上】**：
  EchoFrame 的弹幕可观测性指标类 [DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L31-L37) 非常精准地体现了两者的分工：`frames`、`recipients`、`rejected`、`mqFailed` 等高频并发递增的计数器全部用 `LongAdder`，每 30 秒日志汇报时才低频调用 `.sum()` 读取；而需要精确原子比对时间窗口的慢日志采样阀 `lastSlowLog` 则明确选用了 `AtomicLong` 配合 [compareAndSet(previous, now)](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L62-L70)。

---

### Q16. `ReentrantReadWriteLock` 的底层实现原理是什么？有哪些局限（写饥饿、锁降级）？（★★）

- **【直接背诵版】**：
  `ReentrantReadWriteLock` 基于 AQS 实现，遵循**“读读共享、读写互斥、写写互斥”**，适合读多写少场景。
  底层巧妙地把 32 位 `int state` **按高/低 16 位拆分**：高 16 位记录所有线程的读锁总次数（上限 65535），低 16 位记录当前线程的写锁重入次数；单线程各自的读锁重入次数则由 `ThreadLocalHoldCounter` 记录。
  **核心规则与局限**：1）**支持锁降级（写锁 → 读锁）**：先拿写锁再拿读锁再放写锁，确保修改后能立刻安全读到自己写入的数据；2）**禁止锁升级（读锁 → 写锁）**：持读锁直接抢写锁会自我死锁；3）**写饥饿与读 CAS 瓶颈**：非公平下大量读请求易让写线程等待，且每次加解读写都要 CAS 改 `state` 仍有缓存竞争；4）仅写锁支持 `Condition`。

- **【面试官追问与深挖】**：
  1. **锁降级具体有什么用？为什么不能直接释放写锁后再去拿读锁？**
     典型场景是本地缓存更新：线程 A 持写锁刷新完缓存后，如果直接释放写锁再申请读锁，在“释放写锁 → 拿到读锁”的缝隙里，线程 B 可能抢到写锁再次修改缓存，导致线程 A 随后读到的不是自己刚刚刷新的数据。先获取读锁再释放写锁，就能无缝衔接地感知自己写入的数据，同时还能立刻放行其他并发读线程。
  2. **非公平模式下 `ReentrantReadWriteLock` 怎么缓解写线程饥饿？**
     在 `NonfairSync.readerShouldBlock()` 中调用了 `apparentlyFirstQueuedIsExclusive()`：只要发现 AQS 等待队列里的第一个有效等待节点是**写线程**，新来的非重入读线程就会主动阻塞入队，不再插队抢读锁，从而给队头写线程让路。
  3. **读线程极多时，`ReentrantReadWriteLock` 性能还会有瓶颈吗？**
     会有。因为每一次读锁加解锁都要对全局唯一的 `state` 高 16 位执行 CAS 操作，在多核极高读并发下依然会引起严重的缓存行乒乓（Cache Line Bouncing）。如果要消除读操作对 `state` 的写开销，就要看 `StampedLock` 的乐观读或不可变快照（COW / `volatile` 指针替换）。

- **【如何引到项目上】**：
  EchoFrame 的本地布隆过滤器 [BitMapBloomUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L16-L25) 属于读多写少形态，当前 `contains()` 未加锁而 `add()` 用了 `synchronized`。复盘发现无同步读写底层位数组仍有可见性隐患，建议后续按需改为 `ReentrantReadWriteLock` 或基于 `AtomicLongArray` 的并发安全位图。

---

### Q17. `StampedLock` 的三种模式是什么？相比 `ReadWriteLock` 有何优势与坑点？（★★）

- **【直接背诵版】**：
  `StampedLock` 是 JDK 8 新增的高性能读写锁，最大亮点是引入了**无锁的乐观读（Optimistic Reading）**，把读多写少场景的读吞吐推向极致。它提供三种访问模式，每次获取锁都会返回一个 `long` 类型的邮戳（`stamp`，0 表示失败）：
  1. **写锁（`writeLock`）**：独占排他，返回非 0 `stamp`，释放时传入对应 `stamp`。
  2. **悲观读锁（`readLock`）**：共享读，与写锁互斥，类似 `ReadWriteLock` 读锁。
  3. **乐观读（`tryOptimisticRead`）**：**完全不加锁、不修改任何共享状态**，仅仅读取当前版本号 `stamp`；业务读取完共享字段到局部变量后，调用 `validate(stamp)` 检查期间有没有发生过写操作——若为 `true` 直接使用结果，若为 `false` 说明被写线程打断，再降级申请悲观读锁重读即可。
  相比 `ReentrantReadWriteLock`，它避免了读锁频繁 CAS 更新 `state` 导致的 CPU 缓存一致性风暴，且**支持通过 `tryConvertToWriteLock(stamp)` 从读锁/乐观读尝试升级为写锁**。

- **【面试官追问与深挖】**：
  1. **`StampedLock` 底层是基于 AQS 实现的吗？它的 `state` 怎么设计的？**
     **不是**，它独立实现了 CLH 变体队列与 `volatile long state`。64 位 `state` 的低 8 位中：第 8 位（`128`）表示写锁占用，低 7 位（`0~126`）表示悲观读锁计数（超限溢出存入额外字段 `readerOverflow`）；高 56 位作为写版本号（每次写锁释放都会递增），因此 `tryOptimisticRead()` 只做一次 `volatile` 读，零写竞争。
  2. **使用 `StampedLock` 有哪 3 个必须牢记的“大坑”？**
     第一，**完全不可重入**！同一线程持写锁后再调 `writeLock()` 会直接自我死锁；第二，**不支持 `Condition` 条件变量**；第三，**JDK 8 中存在经典的中断 CPU 100% Bug**：当线程阻塞在不可中断的 `readLock()`/`writeLock()` 上时，如果收到 `interrupt()`，底层 `Unsafe.park()` 立刻返回且不退出循环，导致自旋空转打满 CPU（JDK 8 必须改用 `readLockInterruptibly()`/`writeLockInterruptibly()` 规避；**JDK 11+ 已修复该自旋 Bug**，但不可重入限制依然存在）。
  3. **乐观读读取到的对象字段如果正在被写线程修改，会不会读到撕裂的脏数据导致抛异常？**
     可能会！在 `validate(stamp)` 校验通过前，乐观读代码段里读到的是一致性未保证的快照，因此**乐观读临界区内只应做“把字段拷贝到局部变量”等无副作用操作**，绝对不能在 `validate()` 之前做指针解引用（可能 NPE）、除法（可能除零）或修改外部状态。

---

### Q18. `InheritableThreadLocal` 和阿里 `TransmittableThreadLocal (TTL)` 如何解决跨线程上下文透传？（★★）

- **【直接背诵版】**：
  普通 `ThreadLocal` 跨线程会丢失上下文，常见两层演进方案：
  1. **`InheritableThreadLocal`（JDK 原生）**：把数据存在 `Thread.inheritableThreadLocals`，在父线程 **`new Thread()` 创建子线程那一刻**把父线程映射浅拷贝给子线程。致命短板是**在线程池中失效**——核心线程早已创建并复用，提交新任务不会触发 `new Thread()`，既透传不到新值又会串读旧值。
  2. **`TransmittableThreadLocal`（阿里 TTL）**：专为线程池设计，通过 `TtlRunnable`/Agent 装饰执行 **CRR 三段式流程**：**提交任务时 `Capture`** 捕获调用线程快照 → **工作线程执行前 `Replay`** 回放并备份原上下文 → **`finally` 里 `Restore`** 还原现场，兼顾透传与线程复用隔离。

- **【面试官追问与深挖】**：
  1. **使用 `InheritableThreadLocal` 时，如果在父子线程共享了同一个可变对象（如 `HashMap`），会有什么问题？**
     `InheritableThreadLocal` 的默认 `childValue()` 只是**浅拷贝引用**。父子线程拿到的是堆里同一个 `HashMap` 实例，若一方并发修改会导致线程安全问题或数据串扰；如果需要隔离，应存不可变对象或重写 `childValue()` 做深拷贝。
  2. **除了 TTL，还有没有更干净、无魔法的跨线程传递上下文方案？**
     **显式传参（不可变上下文对象）**。在异步事件驱动架构（如 Netty、`CompletableFuture` 多级回调）里，与其依赖隐式 `ThreadLocal` 再引入 Agent/装饰器兜底，直接把只读上下文对象（如 Java `record`）封装进任务或回调闭包中传递，依赖关系清晰、无内存泄漏风险、无线程池串染隐患，且性能开销为零。
  3. **JDK 21 的 `ScopedValue` 相比 `ThreadLocal` 有什么革命性变化？**
     `ScopedValue`（JDK 21 预览，后续版本演进）专为虚拟线程（Virtual Threads）设计：它是**不可变的、结构化作用域绑定**的（离开 `where(...).run(...)` 作用域自动解绑，天然不会忘记 `remove()` 泄漏），且父虚拟线程通过 `StructuredTaskScope` 派生百万子虚拟线程时可直接共享只读快照，无需像 `InheritableThreadLocal` 那样逐线程拷贝 Map。

- **【如何引到项目上】**：
  EchoFrame 弹幕发送跨越 `preparationPool`、MQ 回调线程和 Netty 业务执行器，[WebSocketHandler.send()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L184-L201) 不依赖隐式 `ThreadLocal` 透传，而是显式构造不可变 `SendTiming` 与投影后的 `SendBulletRequest` 随回调传递，从设计上规避了线程池复用场景的上下文串染风险。

---

### Q19. `ScheduledExecutorService` 的底层原理是什么？`scheduleAtFixedRate` 和 `scheduleWithFixedDelay` 有什么区别？（★★）

- **【直接背诵版】**：
  `ScheduledThreadPoolExecutor` 继承自 `ThreadPoolExecutor`，核心是把阻塞队列换成 **`DelayedWorkQueue`**——一个基于数组实现的**二叉最小堆**（按到期时间排序，堆顶最早触发，增删复杂度 $O(\log N)$），并结合 Leader-Follower 模式减少多余线程唤醒。
  两种周期调度 API 的本质区别在**周期起算点**：
  1. **`scheduleAtFixedRate`（固定频率）**：从**上次任务开始时间**加 `period` 算下次触发；若执行超时不会并发重叠，而是在本次结束后立刻追赶执行下一次。
  2. **`scheduleWithFixedDelay`（固定延迟）**：从**上次任务结束时间**加 `delay` 才触发下次，保证两次执行间必有固定缓冲间隔，更适合依赖外部 I/O 的后台轮询。

- **【面试官追问与深挖】**：
  1. **使用 `ScheduledExecutorService` 最容易踩的两个线上“静默炸弹”是什么？**
     第一，**未捕获异常会静默终止后续所有周期调度**！如果周期任务里抛出未捕获的 `RuntimeException`，`ScheduledFutureTask` 会把异常吃进 Future 里且不再重新入堆，之后定时任务悄无声息停摆，也不打印错误日志——因此任务体最外层必须 `try-catch (Throwable / RuntimeException)`；第二，**高频取消任务导致内存堆积**——调用 `future.cancel(false)` 默认只是标记取消，任务仍留在最小堆里直到到期才被移除，必须显式调用 `executor.setRemoveOnCancelPolicy(true)` 立即从堆中摘除。
  2. **为什么不推荐使用古老的 `java.util.Timer`？**
     `Timer` 内部只有**单线程**执行所有任务：一旦某个任务耗时过长，后面所有任务全部漂移延迟；更致命的是只要任意一个任务抛出未捕获异常，这个唯一后台线程就会直接终止，导致整个 `Timer` 上注册的所有定时任务全部瘫痪。
  3. **`ScheduledThreadPoolExecutor` 的最大线程数参数为什么实际上不起作用？**
     因为它的 `DelayedWorkQueue` 是**无界自动扩容数组堆**（初始 16，每次扩容 50%），队列永远不会满，按照 `ThreadPoolExecutor` 流程永远不会触发创建非核心线程，所以实际并发线程上限就是 `corePoolSize`。

- **【如何引到项目上】**：
  EchoFrame 里有两处把 `ScheduledExecutorService` 的最佳实践落到了源码里：1）弹幕房间批量广播器 [RoomBatchBroadcaster.newScheduler()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L56-L63) 手动创建 `ScheduledThreadPoolExecutor(2, ...)`，专门开启了 `setRemoveOnCancelPolicy(true)`（因为满 50 条提前刷新会高频 `timer.cancel(false)`，不开就会堆内存膨胀）和 `setExecuteExistingDelayedTasksAfterShutdownPolicy(false)` 保证优雅停机；2）评论巡检工作器 [CommentWatchWorker.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L21-L57) 选择了 `scheduleWithFixedDelay(..., 0, 5, TimeUnit.SECONDS)` 避免慢请求堆积追赶，并在任务体内外两层 `try-catch (RuntimeException)`，防止单次拉取或模型异常导致定时调度静默中断。

---

### Q20. 时间轮 `HashedWheelTimer` 的原理是什么？和 `ScheduledThreadPoolExecutor` 相比各适合什么场景？（★★）

- **【直接背诵版】**：
  `HashedWheelTimer`（如 Netty 时间轮）是专为**海量、低精度定时任务**设计的数据结构，用于替代最小堆在几十万任务下的 $O(\log N)$ 堆锁竞争瓶颈。
  它形如时钟表盘：底层是长度 $2^n$ 的环形数组（默认 512 槽），每槽挂双向链表；由单个 Worker 线程每隔固定 `tickDuration`（默认 100ms）拨动一格。新任务按延迟算出槽位和剩余圈数 `remainingRounds`，以近似 **$O(1)$** 先写入无锁 MPSC 队列，待滴答时挂载；指针扫过槽位时，圈数为 0 则触发，否则减 1。
  **选型对比**：`ScheduledThreadPoolExecutor` 精度高、多线程执行，适合千级以内高精度业务调度；`HashedWheelTimer` 增删 $O(1)$ 内存紧凑，适合十万级连接超时、心跳与分布式锁续期，但**回调严禁阻塞**。

- **【面试官追问与深挖】**：
  1. **使用 Netty `HashedWheelTimer` 最大的禁忌是什么？**
     绝对不能在定时任务的 `run()` 回调里执行耗时或阻塞 I/O 操作！因为时间轮只有**单个 Worker 线程**负责推进刻度并执行到期任务，一个慢任务会把整个表盘卡住，导致后面所有槽位的定时任务集体漂移超时。正确做法是到期回调里只做极轻量的状态标记，耗时逻辑立即投递到业务线程池异步执行。
  2. **如果有一个延迟 24 小时的任务放进 `tickDuration = 100ms` 的单层时间轮，会有什么问题？怎么解决？**
     单层时间轮里该任务的 `remainingRounds` 会非常大，每次指针扫过该槽位都要空转遍历减 1，造成大量无效空推进；另外空转期间即使完全没任务，Worker 线程也会每隔 100ms 醒来一次。业界（如 Kafka `TimingWheel`）的解决方案是**多层时间轮（Hierarchical Timing Wheel）**（类似时/分/秒表盘，大跨度任务先放高层轮，快到期时降级落入低层轮）并结合 `DelayQueue` 推进有任务的槽位消除空转。
  3. **为什么 Netty 时间轮的新增任务不直接挂到槽位链表，而是先放进 `MpscQueue`？**
     因为业务线程是多线程并发添加任务的，如果直接操作槽位链表就需要加锁；改用多生产者单消费者无锁队列（`MpscQueue`）缓冲后，所有槽位链表的增删遍历全部由单个 Worker 线程封闭操作，无需任何锁竞争。

- **【如何引到项目上】**：
  EchoFrame 底层依赖的 Netty 4.2 和 Redisson 3.21 用时间轮管理海量连接超时和锁续期；而在业务层 [RoomBatchBroadcaster.newScheduler()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L56-L63) 中，每个活跃房间最多挂 1 个 100ms 定时器，任务量按房间数有界，因此选用 `ScheduledThreadPoolExecutor` 配 `setRemoveOnCancelPolicy(true)` 更精准可控。

---

### Q21. 线程池如何实现优雅关闭（`shutdown` vs `shutdownNow`）？任务抛未捕获异常会怎样？（★★）

- **【直接背诵版】**：
  优雅关闭的目标是**停接新任务、排空在途任务、超时兜底强停**。两个关闭方法区别在于：1）**`shutdown()`** 将池状态置为 `SHUTDOWN`，拒收新任务，但会跑完正在执行和队列中已排队的全部任务；2）**`shutdownNow()`** 置为 `STOP`，直接清空队列并返回未执行任务列表，同时向所有工作线程发 `interrupt()`。标准三步曲是：`shutdown()` → `awaitTermination(timeout, unit)` → 超时或被中断时再 `shutdownNow()` 并恢复中断标志。
  异常处理上：`execute()` 抛未捕获异常会交给 `UncaughtExceptionHandler` 并**销毁当前工作线程再补新线程**；`submit()` 则会把异常封装进 `FutureTask`，**不调 `future.get()` 就会被静默吞掉**。

- **【面试官追问与深挖】**：
  1. **`shutdown()` 和 `shutdownNow()` 会阻塞调用线程直到所有任务结束吗？**
     不会！它们都只是修改状态并发起关闭动作就**立刻返回**。如果想让主线程（或 Spring `@PreDestroy`）真正等待任务排空后再退出进程，必须紧跟着调用 `awaitTermination(timeout, unit)`。
  2. **上下游存在多个联动线程池时，关闭顺序搞反了会怎样？**
     如果先把下游消费者/回调池关掉，上游仍在运行的任务在收尾交接时提交回调就会大面积触发 `RejectedExecutionException` 甚至丢弃状态通知。正确顺序必须是**沿数据流从上游入口到下游出口逐级关闭**：先关接入端口停止新请求 → 排空预处理/生产池 → 最后关闭回调与底层 I/O 池。
  3. **工程上如何避免 `submit()` 吞异常和异常导致频繁新建线程？**
     第一，在任务最外层（或包装类 `Runnable`）统一 `try-catch` 打日志与监控上报，避免异常直接穿透销毁工作线程；第二，给 `ThreadFactory` 配置 `UncaughtExceptionHandler` 兜底 `execute()` 异常；第三，如果用 `submit()` 拿到 `Future`，必须在合适的位置 `.get()` 或改用 `CompletableFuture.exceptionally()`/`whenComplete()` 消费异常。

- **【如何引到项目上】**：
  EchoFrame 在优雅关闭顺序上做了非常细致的编排：[NettyService.destroy()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L146-L166) 严格按“关闭 `serverChannel` 停新连接 → `preparationPool.shutdown()` 并 `awaitTermination(5s)` 超时才 `shutdownNow()` → `roomBroadcasts.close()` 刷空各房间缓冲 → 依次优雅关闭 `messageGroup`、`workerGroup`、`bossGroup`”的顺序停机，源码注释明确指出先停 `preparationPool` 是为了保留 `messageGroup` 承接在途准备任务的交接结果；同时 [BulletWriteScheduler.close()](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L190-L208) 在停机时会把队列中尚未落库的任务统一 `complete(false)` 通知上游消费端触发重试，再执行 `workers.shutdownNow()`。

---

### Q22. 为什么不能用 `Thread.stop()` 停止线程？Java 中断机制如何正确配合？（★★）

- **【直接背诵版】**：
  `Thread.stop()`（已废弃，JDK 20+ 直接抛 `UnsupportedOperationException`）会暴力抛出 `ThreadDeath` 并**立即释放该线程持有的所有监视器锁**，导致临界区写到一半的数据处于损坏的半成品状态并立刻暴露给其他线程。
  Java 采用**协作式中断机制**安全停线程：外部调 `thread.interrupt()` 置位中断标志，目标线程在安全点自行退出。具体分两种场景：1）线程阻塞在 `sleep`/`wait`/`join`/`take` 等可中断方法时，会被唤醒、**清除中断标志为 `false`**并抛 `InterruptedException`；2）运行态线程需在循环中定期检查 `Thread.currentThread().isInterrupted()`。
  铁律：捕获 `InterruptedException` 若无法上抛，必须立刻调用 `Thread.currentThread().interrupt()` 恢复标志位，防止上层框架感知不到停机信号。

- **【面试官追问与深挖】**：
  1. **`isInterrupted()` 和静态方法 `Thread.interrupted()` 有什么区别？**
     `thread.isInterrupted()` 是实例方法，只查询目标线程的中断标志，**不清除**；`Thread.interrupted()` 是静态方法，查询**当前线程**的中断标志后会**顺手把它重置为 `false`**。面试和日常写代码极易把这两个弄混。
  2. **对处于 `synchronized` 阻塞（`BLOCKED` 状态）或传统阻塞 Socket I/O 中的线程调用 `interrupt()`，会立刻抛 `InterruptedException` 吗？**
     **不会！** `synchronized` 等待锁不可中断，仅设置中断标志位，线程会继续等锁（需要可中断锁要选 `ReentrantLock.lockInterruptibly()`）；传统阻塞式 `InputStream.read()` 也不会响应 `interrupt()`，通常需要关闭底层 `Socket` 或改用 NIO `InterruptibleChannel` 才能唤醒退出。
  3. **在线程池任务里捕获 `InterruptedException` 忘了恢复中断位有什么后果？**
     当线程池执行 `shutdownNow()` 想优雅停机时，如果业务代码把 `InterruptedException` 吃掉了又没恢复标志位，外层循环或线程池的 `Worker` 就会以为一切正常继续往下跑，最终导致停机超时卡死。

- **【如何引到项目上】**：
  EchoFrame 在所有阻塞等待处都严格遵守了协作式中断规范：消费端 [RocketMQConsumer.consume()](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L83-L85) 和封面缩略图 [MediaThumbnails.get()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L38) 在捕获 `InterruptedException` 后第一时间执行 `Thread.currentThread().interrupt()` 恢复中断位；后台巡检任务 [CommentWatchWorker.review()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L46-L48) 则在外部模型调用返回后主动检查 `if (Thread.currentThread().isInterrupted()) return;`，确保停机信号能及时安全退出而不继续写入半成品结果。

---

### Q23. JUC 常见 `BlockingQueue` 的核心区别与工程选型？（★★）

- **【直接背诵版】**：
  `BlockingQueue` 是线程池与生产消费模型的核心缓冲，常见 4 种实现区别如下：
  1. **`ArrayBlockingQueue`**：固定长度数组、**强制有界**；内部用**单把 `ReentrantLock`** 加双 `Condition`（支持公平）。内存连续零节点分配 GC，适合有界背压与低抖动场景。
  2. **`LinkedBlockingQueue`**：单向链表，默认容量 `Integer.MAX_VALUE`（**生产必传上限**）；采用 **`putLock`/`takeLock` 读写双锁分离**，入队出队可并行，高吞吐下竞争更小。
  3. **`SynchronousQueue`**：**零容量直交队列**，`put` 必须配对 `take` 一手交货，分公平队列与非公平栈两种模式，用于要求低排队延迟的直接扩容/拒绝场景。
  4. **`DelayQueue` / `PriorityBlockingQueue`**：底层为无界二叉最小堆，按到期时间或优先级出队，使用时需在上游做好容量限流防 OOM。

- **【面试官追问与深挖】**：
  1. **同样是有界队列，`ArrayBlockingQueue` 和指定容量的 `LinkedBlockingQueue` 怎么选？**
     高并发吞吐优先（生产消费都极频繁且节点小）倾向选有界 `LinkedBlockingQueue`，读写双锁能显著降低锁冲突；追求内存固定预分配、极低 GC 抖动或需要严格 FIFO 公平访问时选 `ArrayBlockingQueue`。
  2. **`BlockingQueue` 四组入队/出队 API（`add`/`offer`/`put`/`offer(timeout)`）行为有什么区别？**
     - 抛异常组：`add` / `remove` / `element`（满或空直接抛异常）；
     - 返回特殊值组：`offer` / `poll` / `peek`（失败返回 `false` 或 `null`，`ThreadPoolExecutor` 入队正是用非阻塞 `offer`）；
     - 一直阻塞组：`put` / `take`（满或空挂起线程）；
     - 超时等待组：`offer(e, time, unit)` / `poll(time, unit)`（超时返回 `false`/`null`，`ThreadPoolExecutor` 回收空闲非核心线程正是用带超时的 `poll`）。
  3. **为什么 `ConcurrentLinkedQueue` 不是 `BlockingQueue`？它怎么保证线程安全？**
     `ConcurrentLinkedQueue` 是基于 CAS 无锁实现的无界非阻塞队列（Michael-Scott 算法），队列为空时 `poll()` 立即返回 `null` 而不阻塞线程，适合不希望挂起线程、由外层事件循环驱动的高并发场景（如 Netty 内部任务队列的演进思路）。

- **【如何引到项目上】**：
  EchoFrame 中可以看到两种有界阻塞队列的清晰使用：在弹幕准备线程池 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L86-L87) 中选用了固定预分配的有界 `ArrayBlockingQueue<>(1024)`，与全局准入预算 `MAX_OUTSTANDING = 1024` 一一对齐，明确控制背压上限并减少队列节点 GC；而在 [ThreadPoolConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/ThreadPoolConfig.java#L21) 中则使用了显式指定容量的 `LinkedBlockingQueue<>(5000)`，避免了默认无参构造 `Integer.MAX_VALUE` 带来的堆溢出隐患。

---

### Q24. 什么是伪共享（False Sharing）？`@Contended` 注解如何通过缓存行填充解决它？（★）

- **【直接背诵版】**：
  伪共享是多核 CPU 下的隐蔽性能陷阱：**两个逻辑无关的变量恰好落在同一个 CPU 缓存行（主流 64 字节）中**。因为 MESI 协议按缓存行同步，核心 1 修改变量 X 会导致核心 2 中包含变量 Y 的整条缓存行失效，迫使核心 2 读写无关变量 Y 时反复回 L3/主存拉取，引发“缓存行乒乓”导致吞吐骤降。
  核心解法是**缓存行填充（Padding）**，让热点写变量独占缓存行：早期靠手动补 7 个 `long`（如 Disruptor），JDK 8 起提供 **`@Contended`** 注解（JDK 17 位于 `jdk.internal.vm.annotation.Contended`），JVM 会自动在其前后填充约 128 字节隔离相邻热点。

- **【面试官追问与深挖】**：
  1. **JDK 源码里有哪些核心类用到了 `@Contended`？业务代码能直接用吗？**
     JDK 内部在 `Striped64.Cell`（`LongAdder`/`LongAccumulator` 底层）、`Thread` 类里的 `threadLocalRandomSeed`/`Probe` 字段、以及 `ConcurrentHashMap.CounterCell`（高并发 `size` 统计）都使用了 `@Contended`。默认情况下，JVM 只对引导类路径下的 JDK 内部类生效，**用户业务类想生效必须显式添加 JVM 启动参数 `-XX:-RestrictContended`**（且在 JDK 17 模块化下还需 `--add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED`）。
  2. **为什么 JVM 的 `@Contended` 默认填充 128 字节而不是 64 字节？**
     因为现代 Intel 等处理器存在 **Spatial Prefetcher（空间相邻缓存行预取器）**，读取一个 64 字节缓存行时往往会顺带把相邻的下一个 64 字节缓存行也预取进 L2 缓存；填充 128 字节（两倍缓存行宽度）可以更稳妥地避免相邻行预取引起的连带伪共享。

- **【如何引到项目上】**：
  EchoFrame 的弹幕统计类 [DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L32-L36) 一次性声明了十几个相邻的高频写计数器（`frames`、`recipients`、`rejected` 等），全都选用了 `LongAdder` 而非普通 `AtomicLong`——这不仅借助了 `Cell[]` 分段减缓单点 CAS 竞争，还直接吃到了 `Striped64.Cell` 上 JVM 内置 `@Contended` 缓存行隔离的红利，避免多个线程修改不同 `Cell` 时发生伪共享拖慢指标打点。

---

### Q25. `LockSupport.park()` / `unpark()` 底层原理是什么？和 `wait()` / `notify()` 有什么区别？（★）

- **【直接背诵版】**：
  `LockSupport` 是 AQS、线程池与 `CompletableFuture` 等 JUC 组件的底层阻塞基石，采用**“二元许可（Permit）”模型**：每个线程底层绑定一个 C++ `Parker` 对象，内含最大值为 1 的计数器。调 `unpark(t)` 将许可置 1（不可累加）并唤醒目标线程；调 `park()` 若许可为 1 则消费归 0 并立即返回，若为 0 则挂起。
  相比 `wait()`/`notify()` 它有四大优势：1）**无需先持 `synchronized` 锁**；2）**支持先 `unpark` 后 `park`**，不会唤醒丢失；3）**可按目标 `Thread` 精准唤醒**；4）**响应中断不抛 `InterruptedException`**，仅直接返回并保留中断标志，交给上层同步器灵活处理。

- **【面试官追问与深挖】**：
  1. **`park(Object blocker)` 传的 `blocker` 参数有什么实际作用？**
     `blocker` 用来记录“当前线程是被哪个同步对象阻塞的”（存储在 `Thread.parkBlocker` 字段中）。线上排查卡死执行 `jstack` 时，线程栈会清晰打印出 `parking to wait for <0x...> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)`，极大提升排障效率；无参 `park()` 则无法在 dump 里直接看出在等哪把锁。
  2. **既然 `park()` 遇到中断不会抛异常，如果上层写了 `while` 循环调 `park()` 但忘了处理中断标志会发生什么？**
     只要线程的中断标志位一直为 `true`，每次调用 `LockSupport.park()` 都会**立刻返回而不阻塞**！如果循环里不检查并清除中断标志（`Thread.interrupted()`），就会陷入 CPU 100% 空转死循环（这正是 JDK 8 中 `StampedLock` 中断 Bug 的直接根源）。

---

### Q26. `ForkJoinPool` 的工作窃取（Work-Stealing）算法原理是什么？为什么 `CompletableFuture` 慎用默认 `commonPool`？（★）

- **【直接背诵版】**：
  `ForkJoinPool` 面向 **CPU 密集型可拆分计算（分治）**，也是并行流与无参 `CompletableFuture` 的默认池，核心是**工作窃取（Work-Stealing）**算法：每个工作线程维护自己的双端队列 `WorkQueue`，本线程从队列**头部（LIFO）**压入/弹出刚拆出的子任务（利于缓存局部性）；空闲线程则从其他忙碌线程队列的**尾部（FIFO）**窃取大块任务，一头一尾大幅降低竞争并均衡多核负载。
  **慎用 `ForkJoinPool.commonPool()` 的原因**：全 JVM 共用该静态池且默认线程数仅 **`CPU - 1`**，一旦把慢 SQL、RPC 等阻塞 I/O 丢进去，很快就会把公共线程全占满，拖垮同进程所有其他异步任务和并行流。

- **【面试官追问与深挖】**：
  1. **为什么工作线程操作自己队列用 LIFO，而其他线程窃取时用 FIFO？**
     分治递归拆分时，越早压进队列（靠近队尾）的任务粒度越大，越晚拆出（靠近队头）的子任务粒度越小。本线程从队头 LIFO 执行小任务能最大化利用缓存局部性并迅速完成；空闲线程从队尾 FIFO 窃取大任务，一次窃取就能拿走一大块计算量，减少后续频繁窃取的通信与同步开销。
  2. **`ForkJoinPool` 遇到必须阻塞的操作时，JDK 提供了什么机制防止线程数耗尽？**
     提供了 `ManagedBlocker` 接口（配合 `ForkJoinPool.managedBlock()`）：当工作线程进入受控阻塞前，池子会感知到并行度不足并临时补偿创建一个新的工作线程维持活跃并行度（直到上限 `maxPoolSize`）。但业务层常规的 JDBC/HTTP 阻塞 I/O 不会自动实现 `ManagedBlocker`，所以**I/O 密集型异步编排的铁律依然是传入独立的自定义 `ThreadPoolExecutor`**。

- **【如何引到项目上】**：
  在 EchoFrame 中，所有涉及外部 I/O（Redis 鉴权、视频状态查询、RocketMQ 发送、MySQL 落库）的异步流程都刻意**避开了 `ForkJoinPool.commonPool()`**：准备阶段走独立的 `preparationPool`，MQ 回调在 [WebSocketHandler.send()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L194-L212) 里使用非异步版 `confirmation.whenComplete(...)` 并立刻 `ctx.executor().execute(...)` 切回 Netty 绑定的业务执行器，既避免任务误入公共 `ForkJoinPool` 引发跨模块互相拖垮，又把连接状态修改收敛在单一执行器上。

---

### Q27. 并发编程中有哪些消除或降低锁竞争的核心设计套路？（含单机锁与分布式锁边界）（★）

- **【直接背诵版】**：
  并发优化通常遵循**四层递进套路**：
  1. **消除共享（零锁）**：优先用不可变对象（`final`/`record`），或将可变集合**线程封闭**在单线程/Netty `EventLoop` 中读写，从根源消除锁。
  2. **无锁与分段**：状态位切换用 CAS，高频计数用 `LongAdder` 分散热点，读多写少用不可变快照或 COW。
  3. **细化锁粒度与范围**：按业务 Key 拆锁，把序列化、网络 I/O 等耗时逻辑全部移出临界区，锁内只做纯内存状态变更。
  4. **认清单机锁边界**：`synchronized`/`ReentrantLock` 仅在单 JVM 内有效；多实例部署下，防重、扣减余额与防覆盖必须落到 **DB 唯一约束、条件更新/行锁或带租约围栏的分布式协调**。

- **【面试官追问与深挖】**：
  1. **为什么把 JSON 序列化或远程调用放在 `synchronized` 锁外面收益巨大？**
     临界区执行时间越长，锁竞争概率和等待队列长度呈非线性放大（阿姆达尔定律）。像先在锁外完成 JSON 编码和字节长度校验、进锁后只做几微秒的列表追加和指针交换，能把同一把锁的并发承载能力提升一个数量级。
  2. **用 `synchronized (key.intern())` 做按业务 Key 细粒度加锁，为什么线上一般不推荐？**
     主要有三大隐患：第一，`String.intern()` 指向全局共享的字符串常量池，业务上不同模块如果凑巧拿了相同内容的字符串加锁会产生意外死锁或互斥；第二，大量动态业务 Key 持续 `intern()` 会推高字符串常量表负载甚至引发 Full GC 压力；第三，单机锁无法防多实例并发。单机细粒度锁更推荐用 Guava `Striped<Lock>` 分段锁或维护带自动回收的弱引用锁映射，跨实例则依赖 DB 约束或分布式锁。

- **【如何引到项目上】**：
  EchoFrame 的弹幕广播模块 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L83-L109) 和 [append()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L213-L243) 几乎集齐了前三条套路：先把 `JSONUtil.toJsonStr` 和 UTF-8 编码挪到锁外执行；进锁只锁单个 `room` 对象保护缓冲区；最重的成员连接集合 `Shard.channels` 甚至完全不加锁，而是通过 `shard.loop.execute(...)` 线程封闭在对应的 Netty `EventLoop` 单线程内读写。同时对比 [UserServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L417) 遗留的 `synchronized (account.intern())`，我能清楚区分单机锁的优化技巧与集群下必须依靠数据库唯一索引兜底的工程边界。

---

## 一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | 线程池 7 参数、流程与拒绝策略 | `core → queue → max(直跑新任务) → reject`；`ctl` 高 3 位状态低 29 位线程数；4 策略默认 `Abort`，IO 线程禁用 `CallerRuns`。 |
| **Q2** | 为何禁用 `Executors` 与线程数估算 | `Fixed/Single` 无界队列 OOM，`Cached/Scheduled` 无界线程打爆栈；CPU `N+1`，IO `N*(1+WT/ST)` 起步再靠压测与下游连接池校准。 |
| **Q3** | `synchronized` 底层与锁升级 | `monitorenter/exit` + `ObjectMonitor`；无锁 → 偏向 → 轻量 → 重量；**JDK 15+ 默认禁用偏向锁**（STW 撤销成本高）。 |
| **Q4** | `volatile` 原理与内存屏障 | 可见性 + 禁重排，**不保复合原子性**；写前 `StoreStore` 写后 `StoreLoad`，x86 落 `lock` 前缀刷 Store Buffer + MESI 缓存行失效。 |
| **Q5** | `ReentrantLock` vs `synchronized` | 底层 AQS vs JVM Monitor；Lock 需手动 `finally` 解锁，换取可中断、超时 `tryLock`、可选公平和多 `Condition` 精准唤醒。 |
| **Q6** | AQS 核心原理 | `volatile int state` + 双向 FIFO CLH 变体队列 + `LockSupport`；独占 vs 共享传播；尾插 `next` 可能滞后故从 `tail` 沿 `prev` 找继任者。 |
| **Q7** | `ThreadLocal` 原理与内存泄漏 | 数据存在 `Thread.threadLocals`（开放寻址，魔数 `0x61c88647`）；Key 弱引用 GC 后变 `null` 但 Value 强引用滞留核心线程，务必 `finally remove()`。 |
| **Q8** | CAS 原理与三大缺陷 | `Unsafe`/`VarHandle` 落 CPU `lock cmpxchg`（优先缓存锁）；ABA 用版本号 `AtomicStampedReference`，高竞争自旋换 `LongAdder`，多字段封装不可变对象。 |
| **Q9** | JMM 与 `happens-before` | 规范跨平台原子/可见/有序性的抽象模型（非运行时内存区）；`happens-before` 7+1 规则配传递性，不可变 `final` 域保安全发布。 |
| **Q10** | `CompletableFuture` 原理与避坑 | `volatile result` + Treiber 无锁回调栈；同步回调由完成线程跑，异步必传自定义线程池；`allOf` 聚合 + `orTimeout` 兜底，防父子同池死锁。 |
| **Q11** | 死锁四条件、预防与饥饿死锁 | 互斥/占有等待/不可剥夺/循环等待；有序加锁仅**降低**风险不能承诺绝对无死锁；父占槽位等子任务会引发 `jstack` 查不出的饥饿死锁。 |
| **Q12** | 线程 6 状态与创建方式 | `NEW / RUNNABLE / BLOCKED(专指synchronized) / WAITING(含ReentrantLock) / TIMED_WAITING / TERMINATED`；优先 `Runnable/Callable` + 线程池。 |
| **Q13** | `sleep` vs `wait` 与 `while` 范式 | `sleep` 抱锁睡，`wait` 放锁进 `_WaitSet`；`wait` 必须在 `synchronized` 防唤醒丢失，必须用 `while` 防虚假唤醒与条件重变。 |
| **Q14** | `CountDownLatch` / `CyclicBarrier` / `Semaphore` | Latch 一次性等待 N 件事（AQS 共享）；Barrier 互相等待可复用（Lock+Condition）；Semaphore 控并发许可数，`release` 前必判 `acquired`。 |
| **Q15** | `LongAdder` vs `AtomicLong` | `base + Cell[]` 分段写 + `@Contended` 防伪共享，高并发写完胜；代价是 `sum()` 非强一致快照、不支持 CAS 且更占内存。 |
| **Q16** | `ReentrantReadWriteLock` 原理与局限 | 32 位 `state` 高 16 读低 16 写；读读共享读写互斥；支持写→读降级，**禁止读→写升级（会死锁）**；高读并发仍有 `state` CAS 竞争。 |
| **Q17** | `StampedLock` 三模式与坑点 | 写锁 / 悲观读 / 无锁乐观读（`tryOptimisticRead` + `validate`）；**不可重入、无 `Condition`**、JDK 8 中断会 CPU 100%（JDK 11+ 修复）。 |
| **Q18** | `InheritableThreadLocal` 与 TTL | ITL 仅在 `new Thread()` 浅拷贝，线程池失效；TTL 用提交时 Capture → 执行前 Replay → 结束 Restore；异步链路更推荐显式传不可变对象。 |
| **Q19** | `ScheduledExecutorService` 原理与坑 | 二叉最小堆 `DelayedWorkQueue`（$O(\log N)$）+ Leader-Follower；`FixedRate` 按开始算、`FixedDelay` 按结束算；任务内必 `try-catch` 且开 `setRemoveOnCancelPolicy(true)`。 |
| **Q20** | `HashedWheelTimer` vs 最小堆 | 环形槽数组 + 双向链表 + 单 Worker 滴答，增删 $O(1)$ 适合海量低精度定时；**回调严禁阻塞**，跨度极大需多层时间轮。 |
| **Q21** | 线程池优雅停机与异常处理 | `shutdown` 跑完存量、`shutdownNow` 清队列并中断；三步 `shutdown → awaitTermination → shutdownNow`；`submit` 不 `get()` 会吞异常。 |
| **Q22** | 为什么禁 `stop()` 与中断机制 | `stop()` 暴力放锁破坏共享数据一致性；应协作式 `interrupt()`；捕获 `InterruptedException` 会清中断位，不能上抛时必须重新 `interrupt()`。 |
| **Q23** | `BlockingQueue` 选型对比 | `Array` 单锁固定内存、`Linked` 双锁高吞吐（必设上限防 OOM）、`Synchronous` 零缓冲直交、`Delay` 最小堆定时。 |
| **Q24** | 伪共享与 `@Contended` | 无关热点变量同落 64B 缓存行致 MESI 乒乓失效；`@Contended` 填充 128B 隔离，用户类需加 `-XX:-RestrictContended`。 |
| **Q25** | `LockSupport.park/unpark` 原理 | 每线程关联 `Parker` 二元许可（上限 1）；无需锁、支持先 `unpark` 后 `park`、精准唤醒、传 `blocker` 助 `jstack` 排障、中断不抛异常但会立即返回。 |
| **Q26** | `ForkJoinPool` 窃取与公共池坑 | 每线程独立双端队列，自用 LIFO 窃取 FIFO；`commonPool` 默认 `CPU-1` 线程，严禁往里塞阻塞 I/O 拖垮全进程。 |
| **Q27** | 降锁竞争套路与单机锁边界 | 不可变/线程封闭（零锁）→ CAS/`LongAdder` → 耗时操作移锁外 + 细粒度锁；JUC 锁仅单机有效，集群必靠 DB 约束或租约围栏兜底。 |
