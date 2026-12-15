# 10｜操作系统、Linux I/O、Netty 与线上排错（可直接背诵版）

> 适用口径：Linux 5.x/6.x、JDK 17（兼顾 JDK 21 虚拟线程对比）、Spring Boot 3.5.4、Netty 4.2.0.Final；面向字节/阿里/美团/腾讯后端日常实习一面、二面。
> 源码基线：`EchoFrame`（Java 17，包名 `com.orangecode.tianmu`）与 `PaperPilot`（Python 3.11）；文中严格区分**源码事实**、**工程推断**与**改进建议**，避免过度承诺。

---

## 专题知识框架

```mermaid
flowchart TD
    Root["操作系统、Linux I/O、Netty 与线上排错"] --> OS["操作系统核心原理"]
    Root --> IO["Linux I/O 与零拷贝"]
    Root --> Netty["Netty 架构与工程实践"]
    Root --> Ops["Linux 线上排错实战"]

    OS --> OS1["进程 / 线程 / 协程与上下文切换"]
    OS --> OS2["用户态与内核态切换"]
    OS --> OS3["IPC、死锁四条件、进程状态与 CFS 调度"]
    OS --> OS4["虚拟内存、分页分段、缺页中断与置换"]

    IO --> IO1["五种 I/O 模型与同步异步区分"]
    IO --> IO2["select / poll / epoll 底层与 LT / ET"]
    IO --> IO3["零拷贝: mmap / sendfile / SG-DMA"]
    IO --> IO4["Page Cache、Direct I/O 与 fsync 落盘"]

    Netty --> N1["Reactor 三模型与 Boss/Worker 线程隔离"]
    Netty --> N2["核心组件、Pipeline 传播与 Sharable"]
    Netty --> N3["ByteBuf 池化、引用计数与粘包拆包"]
    Netty --> N4["背压水位线、心跳检测、优雅停机与调优"]

    Ops --> O1["CPU / 内存 / 死锁排查: top / vmstat / iostat / free / jstack"]
    Ops --> O2["网络排查: ss / lsof / tcpdump"]
    Ops --> O3["日志分析三剑客: grep / awk / sed"]
```

---

## 项目高频联动 Top 5

1. **聊到 Reactor 模型与 EventLoop 严禁阻塞** → 顺势引出 EchoFrame [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L88) 的四级线程隔离（`bossGroup(1)` → `workerGroup(2*CPU)` → 有界 `messageGroup(16)` → 有界 `preparationPool(16)`）及 [WebSocketHandler.submitPreparation()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L84-L109) 的异步卸载设计。
2. **聊到应用层零拷贝与 `ByteBuf` 引用计数防泄漏** → 顺势引出 [RoomBatchBroadcaster.Shard.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L94-L109) 单次构造帧 + `retainedDuplicate()` 共享广播 + `finally release()`，以及 [TimedDanmakuFrame.Stamp.channelRead()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/TimedDanmakuFrame.java#L21-L33) 拒绝兜底释放。
3. **聊到 Netty 背压、流量控制与慢连接治理** → 顺势引出 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L140) 的 `ChannelTrafficShapingHandler`、[DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L12-L71) 的连接/房间/全局三级准入，以及 [RoomBatchBroadcaster.ShardWrite.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L125-L129) 对 `!channel.isWritable()` 的观测与改进空间。
4. **聊到应用层心跳检测与优雅停机顺序** → 顺势引出 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L136) 配置 60 秒读空闲与 [WebSocketHandler.userEventTriggered()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L286-L288) 下发 `PingWebSocketFrame`，以及 [NettyService.destroy()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L146-L166) 先摘流、再排空业务池与冲刷批次、最后关 I/O 组的逆序停机。
5. **聊到死锁预防、协程调度与 `fsync` 落盘一致性** → 顺势引出 EchoFrame [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L47-L56) 升序加视频行锁降低循环等待风险，以及 PaperPilot [FairAgentScheduler.run_children()](../../paperpilot/src/research/agent_scheduler.py#L247-L308) 协程让渡槽位与 [vault_writer._write_durable()](../../paperpilot/src/research/vault_writer.py#L609-L629) 的 `fsync` + 原子 `replace` 落盘实践。

---

## 高频面试题精讲（按面试频率降序）

### Q1. 进程、线程和协程的区别是什么？各适合什么场景？（★★★）

- **【直接背诵版】**：
  三者是不同粒度的并发抽象，核心差异在**隔离级别与调度开销**。
  1. **进程**是**资源分配的基本单位**，拥有独立虚拟地址空间、页表、堆和文件描述符表；隔离性强但创建切换开销最大，适合强隔离与故障边界清晰的服务拆分。
  2. **线程**是 **CPU 调度的基本单位**，依附于进程共享堆和 FD，仅独享栈、PC 与寄存器；切换成本低于进程，但共享数据需同步且单线程默认栈约 1MB，适合多核并行计算与经典线程池模型。
  3. **协程**是**用户态轻量级执行单元**（如 Python `asyncio`、Go Goroutine、JDK 21 虚拟线程），切换无需陷入内核态，初始栈仅几 KB，单机可承载数万级并发，非常适合高并发 I/O 密集型场景。

- **【面试官追问与深挖】**：
  1. **线程到底共享哪些资源？哪些是私有的？**
     共享代码段、数据段、堆内存、打开的文件描述符（FD）、信号处理器及当前工作目录；私有的是线程 ID（TID）、调用栈、程序计数器（PC）、寄存器上下文、线程局部存储（TLS/`ThreadLocal`）以及各自的 `errno`。
  2. **协程切换比线程快，但如果协程里跑 CPU 密集死循环会怎样？**
     线程切换须陷入内核态由 OS 保存完整上下文；协程只需用户态切换少量寄存器或状态机帧（纳秒级）。但单线程协作式协程（如 Python `asyncio`）是非抢占的，一旦某协程长算或调用同步阻塞 I/O 不 `await`，整个事件循环都会被卡死，必须卸载到线程池或进程池。
  3. **Python 有 GIL，为什么多智能体编排还是用 `asyncio` 协程而不是多线程？**
     GIL 只制约字节码的多核 CPU 并行，而多智能体编排的瓶颈在 LLM 与工具网络 I/O 等待。`asyncio` 单事件循环既省去多线程锁竞争与切换，又让共享状态机（如调度队列、黑板状态）的协作原子性更容易保证。

- **【如何引到项目上】**：
  双项目恰好覆盖两种并发模型：EchoFrame 用 Java 多线程 + Netty 事件循环扛实时长连接；PaperPilot 用 Python `asyncio` 协程编排多智能体，由 [FairAgentScheduler](../../paperpilot/src/research/agent_scheduler.py#L46-L78) 在单事件循环中公平调度活跃协程槽位。

---

### Q2. Linux 的 5 种 I/O 模型是什么？同步/异步与阻塞/非阻塞怎么区分？（★★★）

- **【直接背诵版】**：
  一次网络读包含两阶段：**等数据到达内核缓冲区**，以及**从内核拷贝到用户空间**。Linux 五种 I/O 模型按两阶段是否阻塞区分：
  1. **阻塞 I/O（BIO）**：两阶段全阻塞，一连接一线程扩展性差。
  2. **非阻塞 I/O（NIO）**：阶段一轮询立即返回 `EAGAIN`，阶段二拷贝仍阻塞，忙轮询耗 CPU。
  3. **I/O 多路复用**：用 `select/poll/epoll` 单线程托管海量 FD，阶段一阻塞在多路复用调用，就绪后再 `read` 拷贝，是高并发网关主流。
  4. **信号驱动 I/O**：内核就绪发 `SIGIO` 通知，阶段二仍同步读取，TCP 场景少用。
  5. **异步 I/O（AIO / `io_uring`）**：两阶段全由内核完成并拷贝到用户态后再回调。
  辨析：**阻塞/非阻塞**看未就绪时是否挂起线程；POSIX 下**同步/异步**看第二阶段拷贝是否由应用线程亲自阻塞完成，故前四种都是同步 I/O，仅第五种是异步 I/O。

- **【面试官追问与深挖】**：
  1. **I/O 多路复用比 BIO 多了一次系统调用（`epoll_wait` + `read`），为什么高并发反而更快？**
     单连接上它并不比 BIO 延迟更低；它的核心胜势是**单线程即可托管上万长连接**，极大削减了 BIO 模式下海量阻塞线程带来的栈内存消耗和剧烈上下文切换。
  2. **Java NIO 和 Netty 属于哪种模型？为什么常说 Netty 是异步框架？**
     系统调用层在 Linux 上走的是 **I/O 多路复用（同步非阻塞）**；所谓异步是从**编程模型**说的——调用 `writeAndFlush()` 立即返回 `ChannelFuture`，真正读写由 EventLoop 异步推进并通过 Listener 回调通知。
  3. **早期 Linux POSIX AIO 为何少用？`io_uring` 解决了什么痛点？**
     `glibc` POSIX AIO 用用户态线程池模拟，内核原生 `libaio` 又基本只支持 `O_DIRECT` 磁盘文件。Linux 5.1 的 `io_uring` 通过用户/内核共享提交环（SQ）与完成环（CQ）统一支持网络与磁盘真异步，并支持批量提交减系统调用。

- **【如何引到项目上】**：
  EchoFrame 需要支撑大量观看端长连接常驻，[NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L104-L130) 通过 `NioEventLoopGroup` 和 `NioServerSocketChannel` 基于 I/O 多路复用承接 WebSocket，避免线程数随在线人数线性膨胀。

---

### Q3. `select`、`poll`、`epoll` 的底层原理与区别是什么？LT 和 ET 模式怎么选？（★★★）

- **【直接背诵版】**：
  三者都是 Linux I/O 多路复用调用，演进目标是消除**全量 FD 拷贝**和 **$O(n)$ 线性扫描**。
  1. **`select`**：用固定位图 `fd_set`，默认受限 `1024` 连接；每次调用全量拷贝到内核并 $O(n)$ 扫描，返回后用户态还要再遍历。
  2. **`poll`**：改用动态 `pollfd` 突破 1024 上限，但仍需全量拷贝和 $O(n)$ 轮询。
  3. **`epoll`**：内核维护 `eventpoll`，由**红黑树**（管理 `epoll_ctl` 注册的 FD，增删查 $O(\log n)$，避免重复拷贝）和**就绪双向链表 `rdllist`** 组成；FD 就绪时经 `ep_poll_callback` 直接挂入 `rdllist`，`epoll_wait` 只返回就绪句柄，复杂度降至 $O(k)$。
  触发模式：**LT（水平触发，默认）**缓冲区有数据就会重复通知，编程容错高；**ET（边缘触发）**仅状态变化通知一次，必须配非阻塞 FD 循环读写至 `EAGAIN`，通知更少但漏读会饿死连接。

- **【面试官追问与深挖】**：
  1. **为什么 `epoll` 存监控 FD 用红黑树而不用哈希表或数组？**
     连接数动态变化且可达数十万：数组增删与扩容拷贝重；哈希表存在极端冲突退化和 Rehash 延迟毛刺；红黑树内存紧凑、增删查稳定 $O(\log n)$，最适合内核长期稳态运行。
  2. **既然 ET 通知更少，为什么不是所有框架都强制用 ET？**
     ET 必须循环读到 `EAGAIN`，若大流量连接持续来包可能霸占线程导致其他连接饥饿（需限单次读次数/字节数）；且连接活跃度较高或业务本身是瓶颈时，LT 与 ET 吞吐差距不大。JDK NIO 默认 LT，Netty 原生 `EpollEventLoopGroup` 默认 ET 并做读循环限次。
  3. **连接很少且几乎全活跃时，`epoll` 一定比 `select` 快吗？**
     不一定。极少连接且全活跃时，`epoll` 维护红黑树和回调的额外开销可能与 `select` 持平甚至略慢；`epoll` 的优势集中在“海量连接中仅少量活跃”的互联网服务端场景。

- **【如何引到项目上】**：
  EchoFrame 为兼顾跨平台开发部署，在 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L47) 使用了标准 `NioEventLoopGroup`（Linux 下对应 `epoll` LT）；若部署在 Linux 高并发生产环境，可按系统条件切换 Netty 原生 `EpollEventLoopGroup` 减少对象封装与重复通知。

---

### Q4. 什么是零拷贝（Zero-Copy）？`mmap`、`sendfile`、SG-DMA 与 Netty 应用层零拷贝有什么区别？（★★★）

- **【直接背诵版】**：
  零拷贝不是一次不拷，而是**尽量减少内核态与用户态间冗余的 CPU 拷贝和上下文切换**。传统 `read + write` 需要 **4 次切换 + 4 次拷贝**（2 DMA + 2 CPU）。
  1. **OS 层 `mmap + write`**：内核 Page Cache 映射到用户态共享虚拟页，省 1 次 CPU 拷贝，变为 **4 切 + 3 拷**（适合中小文件或需修改内容，如 RocketMQ CommitLog）。
  2. **OS 层 `sendfile` + SG-DMA**：Linux 2.1 `sendfile` 全程不进用户态（2 切 + 3 拷）；Linux 2.4+ 结合网卡 Scatter-Gather DMA，CPU 只写描述符，网卡直接从 Page Cache 拉取，做到 **2 切 + 2 DMA + 0 次 CPU 拷贝**（如 Kafka、Nginx）。
  3. **Netty 应用层零拷贝**：侧重减少 JVM 内存拷贝，包括堆外 `DirectByteBuf`、`CompositeByteBuf` 逻辑组合、`slice()/retainedDuplicate()` 共享底层字节视图，以及 `DefaultFileRegion` 触发底层 `sendfile`。

- **【面试官追问与深挖】**：
  1. **为什么几个 GB 的超大文件不适合直接用 `sendfile` + Page Cache？**
     大文件走 Page Cache 会把系统原有热点页全挤出内存导致缓存命中率雪崩，且缓冲读缺页可能阻塞。Nginx 发超大文件通常会改用 **Direct I/O + 异步 I/O** 绕过 Page Cache，仅对中小热点静态文件开 `sendfile`。
  2. **`mmap` 有哪些工程隐患？**
     大文件映射占大量虚拟地址空间；文件被外部截断时访问映射页会直接触发 `SIGBUS` 杀掉进程；脏页落盘由内核调度，需显式 `msync()` 保一致；`munmap` 还会触发多核 TLB Shootdown 广播开销。
  3. **`CompositeByteBuf` 省了什么？有什么代价？**
     省去分配大数组并 `System.arraycopy` 的拷贝与 GC 压力，仅在内部维护组件数组与逻辑偏移；代价是随机按索引读需二分定位子组件，片段过多时随机寻址成本升高。

- **【如何引到项目上】**：
  EchoFrame 在高扇出弹幕广播中直接用到了 Netty 共享视图零拷贝：[RoomBatchBroadcaster.Shard.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L94-L109) 对同房间批次只编码一次并 `Unpooled.wrappedBuffer(payload)`，循环给每位观众调用 `frame.retainedDuplicate()` 共享底层字节数组，显著降低了广播拷贝与 GC 压力。

---

### Q5. Reactor 的三种线程模型是什么？Netty 如何实现主从 Reactor 多线程模型？（★★★）

- **【直接背诵版】**：
  Reactor 是基于 I/O 多路复用的事件驱动模型，按建连、读写与业务的拆分粒度分为三种：
  1. **单 Reactor 单线程**：单线程包揽 `select`、`accept`、读写和全部业务（早期 Redis 近似此模型）；无锁无切换，但无法利用多核，慢业务会卡死全站。
  2. **单 Reactor 多线程**：把耗时业务卸载到独立 Worker 线程池，但单 Reactor 仍独自处理所有连接的建连、编解码和网络读写，高并发下易成瓶颈。
  3. **主从 Reactor 多线程**：**MainReactor** 专职监听端口并 `accept` 新连接，派发给 **SubReactor 池**（多核多线程各自独立跑 `epoll` 读写循环），阻塞业务再交给独立业务线程池。
  Netty 中 `bossGroup` 充当 MainReactor、`workerGroup` 充当 SubReactor；新 `SocketChannel` 一旦注册到某个 `EventLoop` 便终身绑定，兼顾多核扩展与单连接无锁串行。

- **【面试官追问与深挖】**：
  1. **为什么 `bossGroup` 通常只配 1 个线程？什么时候需要设大于 1？**
     每个监听端口对应一条 `ServerSocketChannel`，而一条 Channel 在 Netty 里只绑定到一个 `EventLoop`。只监听单端口时设再多线程也只有 1 条在干活；只有服务端同时 `bind` 多个端口时调大 `bossGroup` 才有意义。
  2. **`workerGroup` 默认线程数是多少？怎么定？**
     默认 `Math.max(1, NettyRuntime.availableProcessors() * 2)`（可用 `-Dio.netty.eventLoopThreads` 覆盖），在非阻塞 I/O 与轻编解码间平衡 CPU 利用率与切换开销。
  3. **Reactor 和 Proactor 的本质区别是什么？**
     Reactor 是**同步事件通知**——内核通知“可读/可写”，应用自己执行 `read/write` 搬运数据；Proactor 是**异步完成通知**——内核完成数据读写到用户缓冲区后再回调通知（Windows IOCP、Linux `io_uring` 可实现真 Proactor）。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L48) 和 [run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L105-L129) 落地了 `bossGroup(1)` + `workerGroup(2*CPU)` 主从 Reactor，并进一步拆出 `messageGroup`（连接串行协调）和 `preparationPool`（阻塞 I/O），将网络读写与慢依赖彻底解耦。

---

### Q6. Netty 的核心组件有哪些？为什么 Netty 高性能？（★★★）

- **【直接背诵版】**：
  Netty 由六大核心组件协同运转：`ServerBootstrap/Bootstrap`（启动装配）、`EventLoopGroup/EventLoop`（绑定 `Selector` 与任务队列的事件循环）、`Channel`（异步 Socket 抽象）、`ChannelPipeline` 与 `ChannelHandler`（双向编解码与业务责任链）、`ByteBuf`（高效字节容器）及 `ChannelFuture/Promise`（异步回调结果）。
  高性能归结为六点：1）**I/O 多路复用 + 主从 Reactor** 支撑海量长连接；2）**无锁串行化**，单 `Channel` 绑定单 `EventLoop` 消除线程竞争；3）**应用层零拷贝**（`DirectByteBuf`、`CompositeByteBuf`、切片视图与 `FileRegion`）；4）借鉴 `jemalloc` 的 **池化内存分配**大幅压低 GC；5）**高性能数据结构**（无锁 MPSC 队列、`FastThreadLocal`、时间轮 `HashedWheelTimer`）；6）**灵活传输层调优**（TCP 参数与 Linux 原生 `Epoll`/`io_uring`）。

- **【面试官追问与深挖】**：
  1. **`FastThreadLocal` 为什么比 JDK `ThreadLocal` 快？**
     JDK `ThreadLocalMap` 用开放寻址哈希表，需算哈希并解冲突；`FastThreadLocal` 给每个实例分配全局自增整型 `index`，直接通过 `InternalThreadLocalMap` 数组下标 $O(1)$ 访问，无哈希冲突（需运行在 `FastThreadLocalThread` 上）。
  2. **`NioEventLoop` 既处理 `Selector` I/O 又跑任务队列，如何防止互相饿死？**
     通过 `ioRatio`（默认 50）：先记录本轮 I/O 耗时 $T_{\text{io}}$，再限制非 I/O 任务执行时长上限为 $T_{\text{io}} \times \frac{100 - \text{ioRatio}}{\text{ioRatio}}$，防止海量异步写任务彻底抢占网络读写。
  3. **业务线程调用 `writeAndFlush()` 为什么不会和 EventLoop 并发写乱？**
     写操作会检查 `executor.inEventLoop()`：若非当前 EventLoop 线程，则封装为 `WriteTask` 投递进该 EventLoop 的无锁 MPSC 任务队列，由 EventLoop 线程统一串行写出，无需对 Socket 加锁。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L133-L144) 通过 Pipeline 依次串联空闲检测、HTTP 聚合、WebSocket 协议升级、单连接限速、打点 Handler 与业务处理器，用插件化链路完成完整协议栈和可观测装配。

---

### Q7. 为什么 Netty 中绝不能在 `EventLoop` I/O 线程里执行耗时或阻塞业务？正确的隔离方式是什么？（★★★）

- **【直接背诵版】**：
  核心原因是：**一条 `EventLoop` 是单线程事件循环，同时托管成百上千条活跃连接的网络读写、心跳定时与异步任务**。一旦在 `EventLoop` 中执行 JDBC 查库、同步 Redis、RPC 或发 MQ，只要下游抖动阻塞几百毫秒，该线程挂载的全部连接就会停摆——收发包积压、心跳超时断连、任务队列暴涨进而引发雪崩。
  正确隔离有两种方式：1）**Pipeline 绑独立执行器组**：通过 `pipeline.addLast(businessGroup, handler)` 自动把入站事件切到业务执行器运行；2）**显式提交有界业务线程池**：把阻塞 I/O 卸载到自定义有界 `ThreadPoolExecutor`，完成后再经 `ctx.executor()` 或 `channel.eventLoop().execute(...)` 切回保序写回。切记业务池**禁用 `CallerRunsPolicy`**，否则满载时会反噬卡死 I/O 线程。

- **【面试官追问与深挖】**：
  1. **只用 `DefaultEventExecutorGroup` 绑定业务 Handler，为什么还可能出现队头阻塞？**
     `DefaultEventExecutorGroup` 里每条连接静态绑定其中 1 条单线程执行器。若直接在该线程同步查库或等 MQ，虽然不堵 Socket `workerGroup`，但会堵死**同绑在该业务线程上的其他连接**，也阻塞本连接已完成回调的回写。
  2. **阻塞步骤丢进普通多线程池后，同一连接的消息乱序了怎么解决？**
     在连接层维护**有界保序队列 + 异步滑窗**：允许多条消息在窗口内并发准备和发 MQ，回调到达先写入对应槽位，仅当队头槽位完成时按 FIFO 依次派发广播或回复。
  3. **从业务线程回写响应时，为何有时要显式套一层 `channel.eventLoop().execute(...)`？**
     避免业务线程直接发起的内联错误响应插队跑在已提交给 `EventLoop` 的广播消息前面，确保单连接下所有出站帧按严格逻辑时序写出。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L80-L88) 做了两级解耦：`messageGroup` 隔离 Socket I/O，[WebSocketHandler.submitPreparation()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L84-L109) 再把鉴权、查库与发 MQ 卸载到有界 `preparationPool`，由 [DanmakuSendQueue.emitReady()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L91-L112) 窗口保序，且 [WebSocketHandler.reply()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L264-L271) 显式切回 `eventLoop` 写出。

---

### Q8. 什么是用户态与内核态？什么情况下会发生切换？为什么切换开销大？（★★★）

- **【直接背诵版】**：
  用户态与内核态是操作系统基于 CPU 硬件特权级做的安全隔离（x86 下内核态在 Ring 0 可操作硬件与全部内存，应用在受限的 Ring 3），防止业务 Bug 或恶意代码破坏系统。
  触发陷入内核态有三类入口：1）**系统调用（主动）**：应用通过 `syscall` 主动请求内核服务，如 `read`/`write`/`epoll_wait`/`futex`；2）**异常（同步被动）**：指令执行出错或需内核介入，如缺页中断、除零；3）**硬件中断（异步被动）**：网卡收包、磁盘完成或时钟周期触发的电信号。
  切换开销不仅包含**直接成本**（保存/恢复寄存器、切用户栈与内核栈、权限校验），更重的是**间接成本**——内核代码污染 CPU L1/L2 Cache，开启 KPTI 页表隔离后还带来额外页表切换与 TLB 损耗。

- **【面试官追问与深挖】**：
  1. **像 `System.currentTimeMillis()` 这种高频时间读取，每次都要陷入内核态吗？**
     现代 Linux **不需要**。内核通过 **vDSO** 把高精度时钟数据和只读读取函数直接映射到进程用户态地址空间，调用 `clock_gettime()`/`gettimeofday()` 直接在用户态读内存，避开系统调用。
  2. **Java 的 `synchronized` 竞争怎么会导致内核态 CPU（`sy`）飙升？**
     轻量级锁升级为重量级锁且自旋失败后，JVM 会调用 `futex` 系统调用挂起与唤醒线程，伴随频繁用户态/内核态切换和线程调度；缩小临界区、把 I/O 移出锁外能直接压低 `sy`。
  3. **高并发后端有哪些常见工程手段减少系统调用次数？**
     核心是**攒批（Batching）与用户态缓冲**：如日志异步批量刷盘、Netty 弹幕攒批合并写出、JDBC `rewriteBatchedStatements=true` 批量插入、以及 `io_uring` 共享环一次提交多条 I/O。

- **【如何引到项目上】**：
  EchoFrame 在高扇出弹幕推送中通过攒批压低系统调用频率：[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L46-L50) 按 `100ms / 50 条 / 16KB` 合并同房弹幕并在 [flush()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L247-L274) 整批写出，大幅减少了逐条推送带来的 `write` 系统调用开销。

---

### Q9. 什么是虚拟内存？分页、分段和段页式有什么区别？缺页中断是如何处理的？（★★★）

- **【直接背诵版】**：
  虚拟内存为每个进程提供**独立、连续且逻辑上可大于物理 RAM 的地址空间**，经 **MMU + 多级页表（x86-64 为 4 级，页默认 4KB）+ TLB 快表** 映射到物理帧，既保证进程隔离又支持按需分配与 Swap。
  三种管理方式：1）**分段**按逻辑模块划分、长度可变，易生**外部碎片**；2）**分页**固定 4KB 切分，消除外部碎片仅留少量内部碎片，最适合按需调页；3）**段页式**先分段再分页（Linux 用平坦段模式近似纯分页）。
  **缺页中断处理**：TLB 未命中且查页表发现有效位为 0 → 陷入内核 → 校验地址合法性（非法发 `SIGSEGV` 段错误）→ 合法则分**次缺页**（已在 Page Cache，只建映射）和**主缺页**（读盘/Swap，满时触发置换）→ 更新页表与 TLB 后返回用户态**重执行原指令**。

- **【面试官追问与深挖】**：
  1. **64 位系统为什么用 4 级页表而不用单级扁平页表？**
     单级页表需为全部虚拟地址空间预先分配连续映射表，64 位下内存开销是天文数字；多级页表利用地址使用的局部稀疏性，按需创建下级页表，极大节省内存（代价是 TLB Miss 时需多次访存做 Page Walk）。
  2. **什么是 2MB 大页（HugePage）？为什么低延迟服务常建议关闭透明大页（THP）？**
     2MB 大页比 4KB 页减少 512 倍页表项，能大幅提升 TLB 命中率；但 Linux 透明大页（THP）后台合并碎片（compaction）时会同步阻塞分配，引发数十毫秒 STW 毛刺，因此 Redis/MySQL/低延迟 JVM 多建议关闭 THP 或使用静态 HugePages。
  3. **`fork()` 为什么能瞬间派生大进程而不立即撑爆内存？**
     依赖虚拟内存的 **写时复制（COW）**：`fork()` 只复制页表并将可写页标为只读，父子共享物理页；仅当某方写入时才触发写保护缺页中断单独复制该 4KB 页。Redis `BGSAVE` 正基于此，但高写并发下仍可能触发大量 COW 致内存翻倍。

- **【如何引到项目上】**：
  理解虚拟内存与内核页缓存后，分析本地存储一致性会明确区分“写进 Page Cache”和“真实落盘”：PaperPilot 的 [vault_writer._write_durable()](../../paperpilot/src/research/vault_writer.py#L609-L629) 写完临时文件必须显式 `os.fsync()` 刷脏页，再 `os.replace()` 与 `_fsync_directory()`，降低掉电丢数据风险。

---

### Q10. 产生死锁的 4 个必要条件是什么？操作系统和工程实践中如何预防、避免与排查死锁？（★★★）

- **【直接背诵版】**：
  死锁指多个执行单元互相持有对方所需资源并无限等待。它必须同时满足 **4 个必要条件**：1）**互斥**（资源独占）；2）**占有并等待**（拿一个等另一个）；3）**不可剥夺**（不能强抢已占资源）；4）**循环等待**（形成闭环等待链）。
  工程应对分四路：1）**预防**（破坏条件之一）：最常用**全局按固定顺序加锁**破坏循环等待，或用带超时的 `tryLock(timeout)` 失败主动放锁回退；2）**避免**：银行家算法动态校验安全序列，开销大少用于通用 OS；3）**检测与恢复**：如 MySQL InnoDB 靠 wait-for graph 判环后回滚 undo 最小的事务，并配锁等待超时兜底；4）**排查**：Java 用 `jstack -l <pid>`，MySQL 查 `SHOW ENGINE INNODB STATUS`。

- **【面试官追问与深挖】**：
  1. **代码里已经按主键 ID 升序加锁了，为什么不能说“绝不会死锁”？**
     有序加锁只约束了当前这一条代码路径；若系统存在其他并发事务路径（如先锁用户表再锁视频表，或二级索引回表锁与间隙锁交叉），仍可能形成跨路径循环等待。因此严谨表述是**显著降低循环等待风险**，线上仍需靠超时和幂等重试兜底。
  2. **什么是 `jstack` 查不出来的“饥饿死锁”？**
     固定线程池或有限并发槽位中，所有父任务都同步阻塞等待同池子任务完成，子任务却全排在队列里拿不到槽位；此时线程全是 `WAITING` 态，`jstack` 不会报 `Java-level deadlock`。解法是父子隔离池，或父挂起前主动释放槽位。
  3. **MySQL 死锁与 Java 线程锁死锁在恢复上有何差异？**
     Java `synchronized`/无超时 `Lock` 死锁不会自动解除，线程永久挂死直到重启；InnoDB 默认开启死锁检测，通常毫秒级回滚代价较小的事务，应用捕获异常后做幂等重试即可恢复。

- **【如何引到项目上】**：
  双项目各有一例典型实践：EchoFrame [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L47-L56) 用 `TreeSet` 按 `video_id` 升序加 `FOR UPDATE` 行锁降低批量落库间的循环等待风险；PaperPilot [FairAgentScheduler.run_children()](../../paperpilot/src/research/agent_scheduler.py#L260-L308) 在父协程等子任务前主动释放 `_active` 槽位，避免有限槽位下的父子互等饥饿死锁。

---

### Q11. Netty `ByteBuf` 的内存模型、池化原理以及引用计数防内存泄漏机制是什么？（★★★）

- **【直接背诵版】**：
  `ByteBuf` 替代 JDK `ByteBuffer`，最大改进是用独立的 `readerIndex` 和 `writerIndex` 取代单一 `position`，划出“可丢弃 / 可读 / 可写”三段，免去手动 `flip()` 且支持自动扩容。按内存位置分 **HeapByteBuf**（堆内，GC 管但 I/O 多一次拷贝）和 **DirectByteBuf**（堆外，零堆内拷贝、减 GC，I/O 默认）。
  为降低频繁申请堆外内存的成本，Netty 4 默认使用借鉴 `jemalloc` 的 **`PooledByteBufAllocator`**：通过多线程分区的 `PoolArena` 降锁竞争，下辖大块 `PoolChunk`（4MB/16MB）与小对象页 `PoolSubpage`，并配线程私有无锁缓存 `PoolThreadCache`。
  内存回收依靠**引用计数 `ReferenceCounted`**（`retain()` +1、`release()` -1，归 0 回收），遵循“**谁最后消费谁释放**”；并内置基于虚引用的 `ResourceLeakDetector` 在压测期定位泄漏堆栈。

- **【面试官追问与深挖】**：
  1. **`SimpleChannelInboundHandler` 和 `ChannelInboundHandlerAdapter` 释放机制有何不同？**
     `SimpleChannelInboundHandler` 在 `channelRead()` 的 `finally` 里自动调用 `ReferenceCountUtil.release(msg)`，因此不能直接把原 `ByteBuf` 异步交到别的线程（除非先 `retain()` 或提取为普通对象）；`ChannelInboundHandlerAdapter` 不自动释放，截断消息或下游传递抛异常时必须手动 `release()`。
  2. **`ResourceLeakDetector` 四个级别怎么选？**
     `DISABLED`（关闭）、`SIMPLE`（默认，约 1% 抽样，仅报泄漏不记轨迹，适合线上）、`ADVANCED`（抽样并记录最近访问堆栈）、`PARANOID`（全量检测记完整堆栈，开销极高，仅用于单测和压测回归）。
  3. **`Unpooled.wrappedBuffer()`、`slice()` 和 `retainedDuplicate()` 的区别？**
     `wrappedBuffer` 直接包装字节数组零拷贝；`slice()` 切出可读区视图共享底层但**不加引用计数**；`retainedDuplicate()` 复制独立读写指针并同时把引用计数 **+1**，适合把同一帧安全地广播写给多个 `Channel`。

- **【如何引到项目上】**：
  EchoFrame 在三条链路守住了引用计数：1）[TimedDanmakuFrame.Stamp.channelRead()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/TimedDanmakuFrame.java#L21-L33) 在业务池拒绝时立刻 `timed.release()`；2）[WebSocketHandler](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L27-L69) 继承 `SimpleChannelInboundHandler` 自动释放入站帧；3）[RoomBatchBroadcaster.Shard.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L94-L108) 循环 `frame.retainedDuplicate()` 并在 `finally` 中 `frame.release()`。

---

### Q12. 线上排查高 CPU、内存飙升、Full GC 或服务卡死的 Linux + JVM 常用排查命令链路是什么？（★★★）

- **【直接背诵版】**：
  线上排障遵循“**先定系统资源大类，再钻进程线程和堆栈**”四步链路：
  1. **系统全景体检**：`uptime` 看 Load Average 对比核数，`vmstat 1` 看运行队列 `r`、上下文切换 `cs` 及 `us/sy/wa`，`iostat -xz 1` 看磁盘 `%util` 与 `await`。
  2. **CPU 飙高四步法**：`top` 找高 CPU PID → `top -Hp <pid>` 找高 CPU 线程 TID → `printf "%x\n" <tid>` 转 16 进制 → `jstack <pid> | grep -A 30 <hex_tid>` 定位代码行（若热点是 `GC Thread`，本质是频繁 GC 而非死循环）。
  3. **内存与 Full GC**：`free -h` 重点看 `available` 而非 `free` → `jstat -gcutil <pid> 1000` 看老年代与 FGC 频次 → 必要时 `jmap -histo` 或摘流后 `jmap -dump` 用 MAT 分析堆快照。
  4. **卡死与锁竞争**：间隔 5 秒连抓 3 次 `jstack -l <pid>`，比对长期 `BLOCKED`/`WAITING` 的线程簇定位死锁或慢依赖。

- **【面试官追问与深挖】**：
  1. **线上为什么慎用 `jmap -dump:live` 或 `jmap -histo:live`？**
     `:live` 会**强制触发一次 Full GC（STW）**，大堆下停顿可达数秒甚至触发网关摘流与级联超时。线上应先摘流，或依赖启动参数 `-XX:+HeapDumpOnOutOfMemoryError` 自动留证，平时用 Arthas/async-profiler 低开销采样。
  2. **`free -h` 中 `free` 只剩几十 MB，说明快 OOM 了吗？**
     不一定。Linux 会用空闲内存做 `buff/cache`（Page Cache）加速读写，需要时大多可即时回收；真正衡量剩余可用内存应看 **`available`** 列。
  3. **进程 CPU 高但主要是 `sy`（内核态）飙升，通常查什么？**
     常见诱因是过多上下文切换（线程数远超核数或剧烈锁竞争引发高频 `futex`）、未攒批的高频小包系统调用，或内存紧张触发 `kswapd`/THP 整理；可配合 `pidstat -w 1` 与 `perf top` 定位内核热点。

- **【如何引到项目上】**：
  除 Linux/JVM 命令外，EchoFrame 在应用层内置了细粒度定位埋点：[NettyService.sampleQueue()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L54-L62) 每秒采样队列深度，[DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L18-L97) 按 23 个阶段周期输出 P50/P95/P99 与各类拒绝计数，能第一时间定界慢在队列、鉴权、MQ 还是广播写出。

---

### Q13. Netty 的背压机制、高低水位线与写队列 OOM 如何控制？（★★★）

- **【直接背诵版】**：
  Netty 中快生产遇上慢消费时，TCP 发送缓冲区写满后，未发出的数据会积压在每条连接的 `ChannelOutboundBuffer`（无界链表）中，极易撑爆堆外内存导致 OOM。
  Netty 内置的背压机制是**高低水位线 `WriteBufferWaterMark`**（默认低水位 `32KB`、高水位 `64KB`）：1）待发字节超 64KB 时，`channel.isWritable()` 变 `false` 并触发 `channelWritabilityChanged`；2）待发字节回落至 32KB 以下才恢复 `true`（双阈值防抖动）。
  业务层必须在写前主动判断 `channel.isWritable()` 落地处置策略：实时弱一致推送（如弹幕/行情）直接**降级丢弃**，持续不可写可主动断连；强一致代理/网关则调 `setAutoRead(false)` 停读上游，借 TCP 接收窗口归零将背压反传给上游。同时入站配合有界准入与流量整形双管齐下。

- **【面试官追问与深挖】**：
  1. **配了 `WRITE_BUFFER_WATER_MARK` 但业务不查 `isWritable()`，Netty 会自动限流或丢包吗？**
     **不会！** 水位线只是状态信号；只要业务继续无脑调 `writeAndFlush()`，`ChannelOutboundBuffer` 仍会继续无限挂载直至 OOM，必须由业务代码响应可写状态。
  2. **除了出站背压，入站突发流量（刷屏/热点房）如何流控？**
     采用**分层有界准入**：1）传输层挂 `ChannelTrafficShapingHandler` 限单连接带宽并限制单帧字节上限；2）业务入口做连接、房间、全局三级在途额度限制，超限快速拒绝；3）业务线程池坚持有界队列防堆内存堆积。
  3. **为什么 Netty 不把 `ChannelOutboundBuffer` 做成定长数组满就抛异常？**
     不同业务语义不同：IM 私聊/支付网关需要暂停上游读取等恢复，而千人直播间宁可丢弃个别慢观众的弹幕也不能拖垮全房。把“状态感知”与“处置策略”解耦能兼容两类需求。

- **【如何引到项目上】**：
  EchoFrame 入站做了多层硬限流：[NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L140) 配了 `ChannelTrafficShapingHandler(1MB/s)`，[DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L12-L71) 强制单连接 32 / 单房 512 / 全局 1024 三级准入；出站侧 [RoomBatchBroadcaster.ShardWrite.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L125-L129) 目前只统计 `!channel.isWritable()` 用于监控告警，尚未自动跳过或踢掉持续不可写慢连接，这是我复盘规划的优先改进点。

---

### Q14. 进程间通信（IPC）有哪些方式？各自的原理、优缺点与适用场景？（★★）

- **【直接背诵版】**：
  进程虚拟地址空间相互隔离，跨进程通信需依赖内核 IPC，核心有 6 种：
  1. **管道（Pipe / FIFO）**：内核环形缓冲半双工字节流；匿名管道限血缘进程（如 Shell `|`），命名管道可用于任意本机进程，存在拷贝且无消息边界。
  2. **消息队列**：内核结构化消息链表，按类型读取且不依赖进程存活，但有拷贝开销、不适合大块数据。
  3. **共享内存（`shmget`/`mmap`）**：多进程映射同一物理页，**免内核中转拷贝、本机最快**；缺点是内核不管同步，必须配信号量/互斥锁。
  4. **信号量**：内核计数器，专做多进程同步与互斥，不传业务数据。
  5. **信号（Signal）**：唯一**异步通知机制**（如 `SIGTERM`/`SIGKILL`），仅传有限编号。
  6. **Socket**：跨主机 TCP/UDP 通用通信，本机还可用高速 **Unix Domain Socket** 绕过网络协议栈。

- **【面试官追问与深挖】**：
  1. **Unix Domain Socket（UDS）和走 `127.0.0.1` 的本机 TCP 有何区别？**
     走 `127.0.0.1` 仍需完整 TCP/IP 协议栈封装、校验和与状态机；UDS 直接通过内核缓冲按文件路径交换数据，省去协议栈与三次握手开销，延迟更低且支持文件权限控制（Docker、MySQL 本地常用）。
  2. **`kill -9`（`SIGKILL`）和 `kill -15`（`SIGTERM`）有何区别？为何严禁发版直接 `kill -9`？**
     `SIGTERM` 可被进程捕获触发优雅停机（摘流、排空、刷盘）；`SIGKILL` 由内核强杀无法拦截，极易造成在途请求截断、内存缓冲丢失和锁/租约残留。
  3. **既然共享内存最快，分布式系统为什么仍以 Socket/中间件为主？**
     共享内存局限于单机物理内存无法横向扩展，且缺乏持久化与强隔离契约，某进程越界写坏共享区会波及同机其他进程。

- **【如何引到项目上】**：
  EchoFrame 各服务与中间件全部经 TCP Socket 通信；而本地多 worker 的 PaperPilot 采用“SQLite 持久化队列 + 租约围栏”作为跨 worker 协调通道（[S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L5-L28)），以可控成本换取崩溃可恢复的写入一致性。

---

### Q15. 什么是上下文切换（Context Switch）？进程切换与线程切换的区别是什么？如何排查过多切换？（★★）

- **【直接背诵版】**：
  上下文切换是 CPU 从当前任务切到另一任务时，保存旧现场（PC、通用寄存器、栈指针、内核栈等）到 PCB/TCB 并加载新现场的过程。
  核心区别在**是否切换虚拟地址空间**：1）**进程切换**必须更换页目录寄存器 `CR3`，导致 **TLB 快表大面积失效**与 CPU Cache 冷启动，综合开销可达数微秒至数十微秒；2）**同进程线程切换**共享页表与地址空间，无需换 `CR3`，开销低得多。
  按诱因分为**自愿切换**（等 I/O、等锁、`sleep` 主动让出）和**非自愿切换**（时间片耗尽或被高优抢占）。线上用 `vmstat 1` 看 `cs` 总量，再用 `pidstat -w 1` 拆分 `cswch/s`（自愿）与 `nvcswch/s`（非自愿）定界根因。

- **【面试官追问与深挖】**：
  1. **`pidstat -w 1` 中 `cswch/s` 高 vs `nvcswch/s` 高分别说明什么？**
     `cswch/s`（自愿）高多为高频阻塞唤醒，如剧烈锁竞争或慢 I/O；`nvcswch/s`（非自愿）高说明就绪线程远超 CPU 核数在猛抢时间片，常见于线程池配过大跑重计算或容器 CPU 配额限流。
  2. **CPU 的 PCID 技术如何缓解进程切换开销？**
     支持 PCID 后，TLB 表项带 12 位进程上下文标签，更换 `CR3` 时无需全量清空 TLB；原进程切回时若表项仍在即可直接命中，明显减轻进程切换和 KPTI 的 TLB 惩罚。
  3. **Java 开发中哪些习惯最容易制造过多上下文切换？**
     一是线程数远超有效并发需求；二是粗粒度重量级锁包住耗时逻辑；三是大量线程在循环里 `Thread.sleep(1)` 短轮询。

- **【如何引到项目上】**：
  EchoFrame 在弹幕广播里靠“按 EventLoop 分片”减少切换：[RoomBatchBroadcaster.flush()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L266-L272) 按 `Shard` 将同属一个 `EventLoop` 的所有成员合为一次 `shard.loop.execute(...)` 投递，避免了逐连接反复跨线程唤醒。

---

### Q16. Netty 的心跳检测（`IdleStateHandler`）原理是什么？如何区分读空闲、写空闲和全空闲？（★★）

- **【直接背诵版】**：
  TCP 自带的 `SO_KEEPALIVE` 默认空闲 **2 小时**才探测，无法发现应用层假死且常被中间 NAT/LB 提前静默拆链，因此长连接必须用应用层心跳。
  Netty 通过 **`IdleStateHandler(readerIdleTime, writerIdleTime, allIdleTime, unit)`** 区分三类空闲：**`READER_IDLE`**（久未收到数据，服务端查失联）、**`WRITER_IDLE`**（久未写出数据，客户端发心跳）、**`ALL_IDLE`**（读写均空闲）。
  底层并不单开线程，而是复用当前 `Channel` 的 **`EventLoop` 定时队列**：每次读完成更新 `lastReadTime`，写完成更新 `lastWriteTime`；定时任务到期时重算剩余时间 `nextDelay`，若超时则向下游触发 `IdleStateEvent`，由业务 Handler 的 `userEventTriggered()` 发 Ping、累计超时或关闭连接。

- **【面试官追问与深挖】**：
  1. **10 万长连接都挂 `IdleStateHandler`，定时器不会压垮 CPU 吗？**
     连接分散在 `2 * CPU` 个 EventLoop 的二叉堆 `scheduledTaskQueue` 上，且每次读写只更新时间戳不频繁取消重建任务，等原定时到期再惰性顺延 `nextDelay`，大幅削减堆调整开销。
  2. **服务端触发 `READER_IDLE` 时，该直接 `ctx.close()` 还是先发 Ping？**
     对只看不发的 WebSocket 观众端，首次读空闲直关会误杀正常观看用户；更稳妥的做法是先发 `PingWebSocketFrame`（浏览器自动回 `Pong`）并累加失联计数，连续 2~3 次无响应再 `ctx.close()` 回收僵尸连接。
  3. **`IdleStateHandler` 放在 Pipeline 什么位置？放错会怎样？**
     必须放在消费并终结消息的业务 Handler 之前（通常放最前或编解码后）；若放到业务 Handler 后面，因收不到读事件更新 `lastReadTime` 会持续误报读空闲。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L136) 开头配置了 60 秒 `IdleStateHandler`，在 [WebSocketHandler.userEventTriggered()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L286-L288) 收到 `READER_IDLE` 时主动下发 `PingWebSocketFrame`。我复盘也记录了增强点：当前未统计连续未收 Pong 次数来主动 `close()`，后续可补 miss 计数治理半开僵尸连接。

---

### Q17. TCP 粘包与拆包的原因是什么？Netty 如何解决？（★★）

- **【直接背诵版】**：
  TCP 是**面向字节流、无消息边界**的传输协议，所谓粘包和拆包本质是应用层消息边界在流中丢失了。四大常见诱因：1）单次写入超过 **MSS** 被拆段；2）开启 **Nagle 算法**合并短时小包；3）接收缓冲区积压多条消息被一次读出；4）接收缓冲剩余不足导致单条被截成两半。
  根本解法是**在应用层协议显式定义消息边界**，Netty 提供四类解码器：1）`FixedLengthFrameDecoder`（定长，简单但浪费带宽）；2）`LineBasedFrameDecoder` / `DelimiterBasedFrameDecoder`（分隔符，需正文转义）；3）**`LengthFieldBasedFrameDecoder`**（自定义二进制/RPC 协议首选，消息头写长度按字节精确切帧）；4）内置分帧的标准协议解码器（HTTP、WebSocket、Protobuf 变长头）。

- **【面试官追问与深挖】**：
  1. **UDP 存在粘包拆包吗？**
     UDP **无粘包问题**，因为其首部自带 16 位长度字段，内核按独立数据报交付；但单包超 MTU 会引发 IP 分片，丢一片整包作废，因此 UDP 应用仍需控单包大小（通常 <= 1472B）。
  2. **`LengthFieldBasedFrameDecoder` 的 4 个关键参数与防攻击边界？**
     `lengthFieldOffset`（长度字段偏移）、`lengthFieldLength`（长度字段字节数）、`lengthAdjustment`（长度补偿修正）、`initialBytesToStrip`（解码后剥离头字节数）；必须配 `maxFrameLength`，防恶意构造超大长度撑爆内存。
  3. **WebSocket 为什么直接交付完整 `TextWebSocketFrame`？仍需防什么？**
     RFC 6455 帧头自带 FIN 分片标志与 Payload Length 长度，Netty 的 `WebSocketFrameDecoder` 自动完成分帧与重组；但仍需在协议层和业务层限制最大单帧体积，防御合法巨帧攻击。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L137-L139) 用 `HttpServerCodec` + `HttpObjectAggregator(65536)` 完成 HTTP 握手聚合，升级后由 `WebSocketServerProtocolHandler`（限单帧 64KB）按 RFC 6455 分帧，再在 [WebSocketHandler.channelRead0()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L58) 二次限单条弹幕 <= 16KB。

---

### Q18. 操作系统的页面置换算法有哪些？什么是颠簸（Thrashing）和 Linux OOM Killer？（★★）

- **【直接背诵版】**：
  物理内存满且发生缺页时，OS 按置换算法淘汰旧页：
  1. **OPT（最佳置换）**：淘汰未来最久不用的页，理论最优但不可实现，仅作基准。
  2. **FIFO**：淘汰驻留最久的页，违背局部性且存在 **Belady 异常**（多给帧缺页反而变多）。
  3. **LRU**：淘汰最久未访问的页，贴合局部性但硬件精确维护成本高。
  4. **Clock / 二次机会（Linux 近似 LRU）**：扫描访问位给二次机会；Linux 实际维护 **Active / Inactive 双 LRU 链表**，兼顾热点驻留与抗大文件扫描污染。
  **颠簸（Thrashing）**指并发工作集远超物理内存，系统忙于疯狂换入换出 Swap，吞吐骤降。**OOM Killer** 则是内存与 Swap 枯竭且缓存不可再回收时，内核按 `oom_score` 强杀高分进程（`SIGKILL`）以保全宿主机，容器超限极常见。

- **【面试官追问与深挖】**：
  1. **线上 Java 进程突然凭空消失且无 JVM OOM 日志，如何确认是不是 OOM Killer 干的？**
     查 `dmesg -T | grep -i -E "killed process|oom"`，若出现 `Out of memory: Killed process <pid> (java)` 即实锤。容器内常见原因是只按限额配 `-Xmx`，漏算 Metaspace、线程栈、CodeCache 和 Netty 堆外直接内存（通常建议 `-Xmx` 控在容器限额的 60%~75%）。
  2. **为什么高并发后端（Redis/ES/低延迟 Java）常建议关 Swap 或调低 `vm.swappiness`？**
     磁盘比内存慢数个数量级，一旦 JVM 热点堆页被换出 Swap，一次普通 GC 扫描就会引发大量磁盘主缺页，STW 从几十毫秒飙到几十秒导致服务假死。
  3. **Linux 双 LRU 链表怎么防止顺序扫大文件把热点缓存全冲掉？**
     新文件页先入 `Inactive` 链表，只有淘汰前**再次被命中**才晋升 `Active`；只读一次的冷大文件页很快从 `Inactive` 淘汰，保护了 `Active` 热点页。

- **【如何引到项目上】**：
  规划 EchoFrame 容器内存时，我重点核对了 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L112-L113) 的 1MB Socket 缓冲与 Netty `DirectByteBuf` 堆外分配：它们均不在 `-Xmx` 内却计入容器 RSS，部署必须配 `-XX:MaxDirectMemorySize` 并预留非堆预算以降低 OOM Killer 风险。

---

### Q19. 进程的状态转换有哪些？僵尸进程与孤儿进程有什么区别？如何清理僵尸进程？（★★）

- **【直接背诵版】**：
  进程有五种核心状态：**创建（New）→ 就绪（Ready）→ 运行（Running）→ 阻塞（Blocked，Linux 细分为可中断睡眠 `S` 和不可中断睡眠 `D`）→ 终止（Terminated）**；注意阻塞事件就绪后必须**先回就绪态排队**，不能直接跳回运行态。
  1. **孤儿进程**：父进程先退出，子进程被 `init`（PID 1）或 subreaper 自动收养并负责善后，**通常无害**。
  2. **僵尸进程（`Z` / `<defunct>`）**：子进程已死，但父进程未调 `wait()`/`waitpid()` 读取退出码，导致内核 `task_struct` 和 PID 无法释放；大量积压会打满 `pid_max` 使系统无法新建进程。
  **清理**：对僵尸进程 `kill -9` **无效**（它已退出），必须由父进程回收，或重启/杀掉失职父进程让 PID 1 接管清理。

- **【面试官追问与深挖】**：
  1. **什么是 `D` 状态（不可中断睡眠）？为什么 `kill -9` 也杀不死？**
     进程正深度等待底层关键硬件 I/O（如坏道盘、断连 NFS）时，为防打断破坏内核一致性，内核会屏蔽含 `SIGKILL` 在内的所有信号，直到硬件超时或恢复才响应。
  2. **Docker 容器为什么常推荐加 `--init`（使用 `tini` 做 PID 1）？**
     普通 Java/Shell 进程顶替 PID 1 后既不会自动收割孤儿僵尸子进程，还常忽略 `SIGTERM` 导致 `docker stop` 干等 10 秒才强杀；`tini` 能正确转发停机信号并收割僵尸进程。
  3. **一条命令怎么快速找出线上所有僵尸或 `D` 状态进程？**
     `ps -eo pid,ppid,stat,comm | awk '$3 ~ /^[ZD]/'`，直接列出 PID、父进程 PPID 与状态，顺着 PPID 即可定位漏 `wait()` 的父服务。

- **【如何引到项目上】**：
  EchoFrame 主链路虽不频繁 fork 子进程，但若视频平台扩展外部转码进程（如 FFmpeg）或上容器部署，我会在规范里要求异步消费子进程流并 `waitFor()` 回收，同时容器启用 `--init`，避免积压僵尸进程。

---

### Q20. 操作系统常见进程/CPU 调度算法有哪些？Linux CFS（完全公平调度器）的核心思想是什么？（★★）

- **【直接背诵版】**：
  经典调度算法包括：1）**FCFS**（先来先服务，有大任务护航效应）；2）**SJF/SRTF**（短作业优先，平均周转最短但长任务可能饥饿）；3）**优先级调度**（需用优先级继承防优先级反转）；4）**时间片轮转 RR**（兼顾交互，时间片太小切换开销爆表）；5）**多级反馈队列 MLFQ**（动态升降级兼顾响应与吞吐）。
  Linux 默认普通调度器是 **CFS（完全公平调度器，Linux 6.6+ 演进为 EEVDF）**：为每个任务维护按 `nice` 权重折算的**虚拟运行时间 `vruntime`**（权重越高涨得越慢），全部就绪任务按 `vruntime` 放入一棵**红黑树**，每次直接选最左节点（`vruntime` 最小，带缓存指针 $O(1)$ 取）运行，在相对公平与 $O(\log n)$ 调度开销间取得平衡。

- **【面试官追问与深挖】**：
  1. **睡眠很久的任务刚被唤醒，`vruntime` 极小，会不会一直霸占 CPU？**
     不会。CFS 唤醒重入红黑树时会将其 `vruntime` 修正为 `max(原值, min_vruntime - 补偿阈值)`，既照顾 I/O 交互任务快速响应，又防止其长期饿死其他计算任务。
  2. **K8s 宿主机 CPU 仅 30%，容器内服务却周期性卡顿几十毫秒，怎么排查？**
     极可能是 **CFS Bandwidth Throttling（CPU 配额限流）**：CFS 按 100ms 周期发配额（如 2 核 = 200ms），多线程若前 20ms 烧完配额，余下 80ms 会被强行挂起。查 `/sys/fs/cgroup/cpu.stat` 的 `nr_throttled` 和 `throttled_usec` 即可确诊。
  3. **Linux 6.6 把 CFS 演进为 EEVDF 改进了什么？**
     CFS 缺乏显式延迟敏感度表达；EEVDF 引入虚拟截止时间（Virtual Deadline）与请求时间片，优先调度已具备资格且截止时间最早的短突发任务，进一步改善尾延迟。

- **【如何引到项目上】**：
  EchoFrame 在 [RoomBatchBroadcaster.append()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L230-L241) 与 [DanmakuMetrics.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L20) 特意拆出了 `FLUSH_TIMER_LAG`（定时实际触发减理论到期）与 `FLUSH_TIMER_LOCK`，线上出现抖动时能快速区分是应用锁争抢还是 OS CPU 调度/GC 停顿。

---

### Q21. Netty `ChannelPipeline` 的事件传播机制、`ChannelHandler` 的 `@Sharable` 与线程安全注意事项？（★★）

- **【直接背诵版】**：
  `ChannelPipeline` 是每条 `Channel` 独享的双向链表，头尾固定为 `HeadContext`（对接底层 Socket）和 `TailContext`（兜底释放未消费消息并打异常日志）。
  事件传播分双向：1）**Inbound 入站**（`channelRead`、`userEventTriggered`、`exceptionCaught`）从 **`Head → Tail`** 顺行，须显式 `ctx.fireXxx()` 传递；2）**Outbound 出站**（`write`、`flush`、`close`）从 **`Tail → Head`** 逆行。
  两个高频坑点：第一，**`ctx.writeAndFlush()` 从当前节点往前找 Outbound，`ctx.channel().writeAndFlush()` 从 `Tail` 走完整出站链**，若编码器排在后面用错前者会跳过编码；第二，只有**无连接级可变状态（或内部严格线程安全）**的 Handler 才能标 `@ChannelHandler.Sharable` 单例复用，否则多连接并发读写成员字段必出串号 Bug。

- **【面试官追问与深挖】**：
  1. **出站 `writeAndFlush()` 失败时，`exceptionCaught` 能自动捕获吗？**
     默认不能。`exceptionCaught` 属于入站链；出站失败结果封装在返回的 `ChannelFuture` 里，必须挂 `ChannelFutureListener`（如 `FIRE_EXCEPTION_ON_FAILURE` 或自定义监听器）才能可靠感知。
  2. **把非 `@Sharable` 的 Handler 单例加入两条连接会怎样？**
     `ChannelPipeline.addLast()` 校验 `checkMultiplicity()` 发现重复添加且无 `@Sharable`，直接抛出 `ChannelPipelineException` 阻止启动或建连。
  3. **WebSocket 握手完成后，为什么不用手动移除 Pipeline 里的 HTTP 编解码器？**
     Netty 的 `WebSocketServerHandshaker` 会在握手成功瞬间动态改造当前 `Pipeline`——移除 `HttpObjectAggregator` 并把 HTTP 编解码器替换为 WebSocket 帧编解码器，支持运行时热插拔。

- **【如何引到项目上】**：
  EchoFrame 给出了清晰的对照实现：[TimedDanmakuFrame.Stamp](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/TimedDanmakuFrame.java#L18-L34) 无连接级字段，故标 `@ChannelHandler.Sharable` 并在 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L52) 全局复用；[WebSocketHandler](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L32-L35) 持有连接私有 `sends` 队列与 `preparing` 标记，每次 `initChannel` 必须单独 `new`。

---

### Q22. 线上排查网络故障（端口占用、大量 `TIME_WAIT`/`CLOSE_WAIT`、丢包抓包）常用哪些 Linux 命令？（★★）

- **【直接背诵版】**：
  线上网络排查按“**端口与 FD → TCP 状态 → 内核队列丢包 → 抓包实锤**”四步展开：
  1. **连接状态统计（优先 `ss` 替代 `netstat`）**：`ss -s` 看汇总，`ss -tanp` 查各状态连接及进程，`ss -lnt` 核对监听端口 `Recv-Q / Send-Q` 是否打满全连接队列。
  2. **端口占用与 FD 泄漏**：`lsof -i :9101` 查占用进程，`lsof -p <pid> | wc -l` 对比 `ulimit -n` 排查 `Too many open files`。
  3. **协议栈丢包**：`netstat -s` 或 `nstat -az` 重点看 `ListenOverflows`/`ListenDrops`（全连接溢出）、`TCPSynRetrans` 和 `TcpRetransSegs`（重传）。
  4. **抓包定责**：`tcpdump -i any host <ip> and port 9101 -nn -w cap.pcap`，导回 Wireshark 实锤 RST、重传或零窗口（ZeroWindow）。

- **【面试官追问与深挖】**：
  1. **大量 `CLOSE_WAIT` vs 大量 `TIME_WAIT` 分别是什么根因？怎么治？**
     **大量 `CLOSE_WAIT`** 几乎一定是**本端程序漏关连接**（对端发 `FIN` 后本端迟迟未调 `close()`，常见于漏关响应流或业务线程卡死），必须修代码；**大量 `TIME_WAIT`** 多由主动短连接高频建连耗尽临时端口所致，首选改长连接/连接池复用，其次扩临时端口范围或谨慎开客户端 `tcp_tw_reuse`（Linux 4.12+ 已移除高危 `tcp_tw_recycle`）。
  2. **为什么高并发机器强烈推荐 `ss` 而不是 `netstat`？**
     `netstat` 逐行解析 `/proc/net/tcp` 文本，十万连接下会卡顿数秒；`ss` 走内核 Netlink（`tcp_diag`）直读 Socket 哈希表，毫秒级返回。
  3. **线上执行 `tcpdump` 必守哪些安全规范？**
     必须带精确 `host`/`port` 过滤、加 `-nn` 禁用 DNS 反向解析、配 `-c <包数>` 或 `-C <MB>` 控大小，绝不把大抓包文件直接写进吃紧的系统根盘。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L108-L113) 设了 `SO_BACKLOG = 1024`，压测若遇建连超时，我会先用 `ss -lnt` 核对 9101 端口 `Send-Q` 是否被系统 `net.core.somaxconn` 截断，再用 `netstat -s | grep -i listen` 验证是否发生全连接队列溢出。

---

### Q23. 什么是磁盘 I/O 中的 Page Cache、Buffered I/O、Direct I/O 与 `fsync` 落盘机制？（★★）

- **【直接背诵版】**：
  Linux 默认文件读写走 **Buffered I/O（经由内核 Page Cache）**：1）读时优先命中 Page Cache 免盘并触发预读；2）写时数据进 Page Cache 标为**脏页**即返回成功，由内核后台异步刷盘，吞吐高但**机器突然断电会丢未刷脏页**。
  强一致落盘须调 **`fsync(fd)`**（刷数据页 + inode 元数据）或 **`fdatasync(fd)`**（仅刷数据与必要元数据）；新建或 `rename` 替换文件后，还需对**父目录 FD 做 `fsync`** 防止目录项变更回退。
  **Direct I/O（`O_DIRECT`）**则绕过 Page Cache 直接在用户态缓冲与磁盘间 DMA，避免双份缓存和污染系统 Cache（如 InnoDB 自带 Buffer Pool 常配 `O_DIRECT`），代价是缓冲区与长度须按磁盘扇区对齐。

- **【面试官追问与深挖】**：
  1. **只是应用进程被 `kill -9` 崩溃，已 `write()` 进 Page Cache 的脏页会丢吗？**
     **单纯应用进程崩溃不会丢**，脏页已托管给内核，只要宿主机不断电、内核不 Panic，后台仍会刷盘；真正让 Page Cache 脏页丢失的是机器断电或系统宕机。
  2. **安全更新本地状态文件，为何不能直接覆盖写而要“临时文件 + `fsync` + `rename`”？**
     直接覆盖写到一半崩溃会留下半截损坏文件；同卷写临时文件 → `fsync` 刷内容 → `rename`/`os.replace` 原子换目录项 → 父目录 `fsync`，能让读者要么看到完整旧版、要么看到完整新版。
  3. **高频数据库为何不每条事务单独 `fsync`，而用 Group Commit？**
     单次磁盘 `fsync` 耗时百微秒至数毫秒，远慢于内存写；Group Commit 把并发多事务的 WAL 日志合并为一次顺序 `fsync`，在持久化保障与 IOPS 吞吐间做最佳折中。

- **【如何引到项目上】**：
  PaperPilot 的 [vault_writer._write_durable()](../../paperpilot/src/research/vault_writer.py#L609-L629) 完整落地了这套 POSIX 落盘原语（临时文件 → `flush` → `os.fsync` → `os.replace` → `_fsync_directory`），同时 [S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L62) 也明确区分了单文件原子性与多文件 bundle 恢复可见窗口的边界。

---

### Q24. Netty 优雅停机（Graceful Shutdown）应该怎么做？停机顺序不对会出什么事故？（★）

- **【直接背诵版】**：
  生产发布严禁直接 `kill -9`，须通过 `@PreDestroy` / ShutdownHook 按**“先摘入口 → 再排空业务 → 冲刷内存缓冲 → 逆序停底层 I/O”**四步优雅停机：
  1. **关监听端口**：先 `serverChannel.close().syncUninterruptibly()` 停止接新连接并配合网关摘流。
  2. **排空业务池**：对异步准备池执行 `shutdown()` → `awaitTermination(timeout)` → 超时再 `shutdownNow()`。
  3. **冲刷攒批缓冲并关活跃连接**：把内存中待刷批次立即 `flush()` 发出，通知各分片关闭连接。
  4. **逆依赖关 Netty 组**：依次调用业务 `EventExecutorGroup` → `workerGroup` → `bossGroup` 的 `shutdownGracefully()`。
  若顺序反了（先关 `workerGroup` 再关业务池），在途回调、最后一批冲刷与 `handlerRemoved` 切回 Socket 线程时会大量抛 `RejectedExecutionException`，造成客户端丢帧与异常刷屏。

- **【面试官追问与深挖】**：
  1. **`shutdownGracefully(quietPeriod, timeout, unit)` 两个时间参数分别管什么？**
     默认静默期 `quietPeriod = 2s`、总超时 `timeout = 15s`。连续 2 秒无新善后任务提交即立即停止；若仍有任务提交则继续执行并重置静默计时，但总耗时不超过 15 秒，防失控任务拖死停机。
  2. **K8s 滚动发布时，应用写了优雅停机为何还偶发 502？**
     K8s 摘除 Endpoint 路由与向容器发 `SIGTERM` 是**并行**的。如果应用瞬间关监听而路由未同步完，新流量会撞 `Connection Refused`；标准方案是在 `preStop` Hook 里先 `sleep 5~10s` 等全网摘流，再放行应用停机，并确保 `terminationGracePeriodSeconds` 足够大。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.destroy()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L146-L166) 与 [RoomBatchBroadcaster.close()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L374-L397) 严格执行逆序关停：关 `serverChannel` → 等 `preparationPool` 最多 5s → 冲刷房间残余批次并关连接 → 依次优雅关闭 `messageGroup`、`workerGroup`、`bossGroup`。

---

### Q25. Netty 常见 TCP 参数（`SO_BACKLOG`、`TCP_NODELAY`、`SO_REUSEADDR`、`SO_RCVBUF/SNDBUF`）的作用与调优坑点？（★）

- **【直接背诵版】**：
  Netty `ServerBootstrap` 中 `.option()` 作用于监听父 `ServerSocketChannel`，`.childOption()` 作用于已建连子 `SocketChannel`，核心四项参数：
  1. **`SO_BACKLOG`（父）**：TCP 全连接队列长度请求值，实际取 `min(backlog, net.core.somaxconn)`，突发建连高时偏小会导致握手后丢连。
  2. **`SO_REUSEADDR`（父）**：设为 `true` 允许端口存在 `TIME_WAIT` 旧连接时快速重启绑定，避免 `Address already in use`。
  3. **`TCP_NODELAY`（子）**：设为 `true` 禁用 Nagle 算法，实时通信与 RPC 必开，防止和 Delayed ACK 叠加触发 40ms/200ms 延迟毛刺。
  4. **`SO_RCVBUF` / `SO_SNDBUF`（子）**：内核收发缓冲大小，决定单连接吞吐，但高连接数下**切忌盲目设固定大值**。

- **【面试官追问与深挖】**：
  1. **高并发万级长连接下，把 `SO_RCVBUF`/`SO_SNDBUF` 固定设为 1MB 有什么隐患？**
     第一，显式 `setsockopt` 固定缓冲会**关闭 Linux 内核的自动缓冲区调优（`tcp_moderate_rcvbuf`）**；第二，万级连接乘以 MB 级缓冲会让内核网络内存剧烈膨胀。高并发网关通常交由内核按 `tcp_rmem`/`tcp_wmem` 弹性伸缩。
  2. **代码配了 `SO_BACKLOG = 1024`，为什么 `ss -lnt` 看到的 `Send-Q` 还是 128？**
     受限于宿主/容器的 `net.core.somaxconn`（旧内核默认 128，新内核多为 4096）；同时半连接队列还受 `tcp_max_syn_backlog` 限制，调优必须应用参数和 `sysctl` 内核参数同步配齐。
  3. **开了 `SO_KEEPALIVE = true` 就能省掉应用层心跳吗？**
     不能。它默认 2 小时探测且无法感知应用层线程死锁导致的假死，只能作底层最后兜底，应用层 `IdleStateHandler` 不可替代。

- **【如何引到项目上】**：
  EchoFrame 在 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L108-L113) 正确区分了父子选项（父：`SO_BACKLOG=1024`、`SO_REUSEADDR=true`；子：`TCP_NODELAY=true`、`SO_KEEPALIVE=true`、`SO_RCVBUF/SNDBUF=1MB`）；同时我复盘指出，若未来单机承载万级长连接，应评估去掉固定 1MB 缓冲交给内核弹性伸缩。

---

### Q26. Linux 日志分析与线上排查高频文本三剑客（`grep` / `awk` / `sed`）及组合实战怎么用？（★）

- **【直接背诵版】**：
  面对线上数 GB 大日志，文本流三剑客配合管道是最快的排障利器：
  1. **`grep`（行检索）**：`-E` 扩展正则、`-n` 带行号、`-C 5` 打印前后 5 行堆栈上下文、`-c` 计数、`-v` 排除干扰、`zgrep` 直接查 `.gz` 归档。
  2. **`awk`（列切分与聚合）**：按 `-F` 分隔取列，用内置关联数组单遍完成分组计数、求和与求均值，再接 `sort -nr | head -n 20` 秒出 TOP 报错接口、异常 IP 或最慢房间。
  3. **`sed`（行号与时间段截取）**：先 `grep -n` 定位行号，再用 `sed -n '10500,10800p' app.log` 或时间正则截取故障窗口。
  安全铁律：**禁止直接 `cat` 超大日志**，实时看用 `tail -f` / `less +F`，高负载机扫全量加 `nice`/`ionice` 防抢业务磁盘和 CPU。

- **【面试官追问与深挖】**：
  1. **给 Nginx 日志（第 7 列 URL，最后一列耗时），一条命令查耗时 > 1s 的 Top 10 URL？**
     `awk '$NF > 1.0 {cnt[$7]++} END {for (u in cnt) print cnt[u], u}' access.log | sort -nr | head -n 10`。利用 `$NF` 取末列，单遍流式哈希计数再只对聚合结果排序，开销极低。
  2. **统计频次为什么推荐 `awk` 哈希聚合，而不是 `sort | uniq -c | sort -nr`？**
     全量先 `sort` 是 $O(N \log N)$ 且吃大量内存与临时磁盘；`awk` 关联数组只需单遍 $O(N)$ 聚合，最后仅对少量去重 Key 排序，千万行日志下快一个数量级。
  3. **`df -h` 显示磁盘 100%，但 `du -sh /*` 加起来不大，怎么一条命令揪出元凶？**
     往往是大日志文件已被 `rm` 删除但进程仍握着 FD 未释放磁盘块；执行 `lsof +L1` 或 `lsof | grep deleted` 即可定位进程并重启或释放句柄。

- **【如何引到项目上】**：
  EchoFrame 在 [RoomBatchBroadcaster.Broadcast.complete()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L317-L327) 输出结构化 `key=value` 慢日志 `danmaku_slow`（且限频每秒 1 条防打爆磁盘）；线上用 `grep "danmaku_slow" app.log | awk ... | sort -nr | head` 即可迅速聚合最慢热点房间并拆解各段耗时。

---

### Q27. Linux 中 `epoll` 的空轮询 Bug、`io_uring` 与虚拟线程（JDK 21）对高并发 I/O 架构的影响是什么？（★）

- **【直接背诵版】**：
  从经典坑点到新一代演进分三层把握：
  1. **JDK NIO `epoll` 空轮询 Bug**：部分 Linux 内核下远端异常 RST 会导致 `Selector.select()` 无就绪事件却立即返回 0，外层死循环瞬间打满 CPU 100%。Netty 的兜底机制是统计连续空返回次数，达到阈值（默认 `512`）后**新建 `Selector` 迁移全部 `Channel`** 并关闭旧 `Selector`。
  2. **`io_uring`（Linux 5.1+）**：用户态与内核态共享提交环（SQ）与完成环（CQ），统一支持网络与磁盘真异步并批量提交减系统调用，Netty 4.2 已原生集成支持。
  3. **JDK 21 虚拟线程（Project Loom）**：M:N 用户态轻量级线程，阻塞 I/O 自动卸载载体线程，极大简化常规业务 CRUD/RPC 并发编程；但需要精细内存池化、应用层零拷贝与背压控制的底层网关短期内仍离不开 Netty。

- **【面试官追问与深挖】**：
  1. **JDK 21 虚拟线程最著名的坑是什么？哪些场景不适合用？**
     最著名的是 **载体线程固定（Pinning）**：JDK 21 下虚拟线程在 `synchronized` 同步块或 JNI 内阻塞 I/O 时无法卸载载体线程，会饿死 `ForkJoinPool`（JDK 21 建议换 `ReentrantLock`，**JDK 24 JEP 491** 已解除 `synchronized` Pinning）。此外，它不适合 CPU 密集计算，也忌滥用重量级 `ThreadLocal` 缓存大对象。
  2. **Netty 原生 `EpollEventLoopGroup` 相比 JDK NIO 除 ET 模式外还有什么收益？**
     通过 JNI 直连系统调用，省去 JDK `Selector` 每次 `select` 包装 `HashSet` 与迭代器产生的短命对象，GC 压力更低，且开放了 `SO_REUSEPORT`、`TCP_FASTOPEN` 等 Linux 原生特性。

- **【如何引到项目上】**：
  EchoFrame 基于 Java 17 + Netty 4.2.0.Final（[pom.xml](../../EchoFrame/pom.xml#L27-L29)、[pom.xml](../../EchoFrame/pom.xml#L128-L132)），通过 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L48) 的 NIO Reactor 承接实时长连接；得益于 Netty 4.2 基线，未来在 Linux 5.10+ 生产节点也保留了向原生 Epoll 或 `io_uring` 平滑演进的能力。

---

## 一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | 进程、线程、协程的区别 | 进程分资源（独立地址空间），线程是 CPU 调度单位（共享堆/FD），协程用户态切换（几 KB 栈、无内核切，忌 CPU 死循环卡事件循环）。 |
| **Q2** | Linux 五种 I/O 模型与同步/异步 | 读分“等就绪 + 内核拷用户”两阶段；POSIX 下前 4 种（BIO/NIO/多路复用/信号驱动）均属同步，仅 AIO/`io_uring` 属异步。 |
| **Q3** | `select`/`poll`/`epoll` 与 LT/ET | `select` 限 1024 + 全量拷贝扫描，`poll` 去上限仍 $O(n)$，`epoll` 靠**红黑树 $O(\log n)$ + 就绪链表 `rdllist` $O(k)$ + 回调**；LT 容错高，ET 配非阻塞循环读至 `EAGAIN`。 |
| **Q4** | 零拷贝（OS 层 vs Netty 层） | 传统 4 切 4 拷；`mmap` 4 切 3 拷；`sendfile+SG-DMA` 2 切 2 DMA（0 CPU 拷）；Netty 侧重 `DirectByteBuf`/`CompositeByteBuf`/`retainedDuplicate`/`FileRegion`。 |
| **Q5** | Reactor 三模型与 Netty 主从模型 | 单线程 → 多线程（拆业务）→ 主从多线程（Main `accept`，Sub 池管读写）；Netty `bossGroup(1)` + `workerGroup(2*CPU)`，一 Channel 绑一 EventLoop。 |
| **Q6** | Netty 核心组件与高性能原因 | Bootstrap/EventLoop/Channel/Pipeline/ByteBuf/Future；多路复用 + 无锁串行 + 零拷贝 + jemalloc 池化 + `FastThreadLocal`/MPSC/时间轮 + `ioRatio`。 |
| **Q7** | 为何业务严禁阻塞 `EventLoop` | 单 EventLoop 托管海量连接，一阻塞全卡死；用独立 `EventExecutorGroup` + 有界业务池卸载，**禁用 `CallerRunsPolicy`**，切回 `eventLoop` 保序写出。 |
| **Q8** | 用户态与内核态切换 | Ring 3 ↔ Ring 0；系统调用/异常/硬中断触发；开销含寄存器与栈切换 + Cache/TLB 污染（KPTI）；常用攒批与 vDSO 降频。 |
| **Q9** | 虚拟内存、分页分段与缺页中断 | MMU + 4 级页表 + TLB；分页消外部碎片（4KB）；缺页分非法 `SIGSEGV`、Minor（建映射）、Major（读盘/置换）；`fork` 靠写时复制 COW。 |
| **Q10** | 死锁四条件、预防与排查 | 互斥/占有等待/不可剥夺/循环等待；有序加锁**降低**风险但不承诺绝无死锁；`jstack` 查互斥死锁，父子同池占槽位会引发查不出的饥饿死锁。 |
| **Q11** | `ByteBuf` 池化与引用计数防泄漏 | 读写双指针免 `flip`；`PoolArena → PoolChunk → PoolSubpage + PoolThreadCache`；`retain/release` 谁最后消费谁放，压测开 `ResourceLeakDetector` 抓漏。 |
| **Q12** | Linux + JVM 线上排障命令链 | `uptime/vmstat/iostat` 定瓶颈；高 CPU 走 `top → top -Hp → printf %x → jstack`；内存看 `free` 的 `available` + `jstat`，线上慎用 `:live` 触发 STW。 |
| **Q13** | Netty 背压、高低水位与防 OOM | `ChannelOutboundBuffer` 无界链表易被慢连接撑爆；默认 `32KB/64KB` 双水位防抖，**必须业务主动判 `isWritable()`** 做丢弃/停读/断连，配入口有界准入。 |
| **Q14** | 进程间通信（IPC）6 种方式 | 管道/FIFO、消息队列、**共享内存（最快，需配锁/信号量）**、信号量、信号（唯一异步，`kill -15` 优雅/`kill -9` 强杀）、Socket（跨机 + 本机 UDS）。 |
| **Q15** | 上下文切换与进程/线程切换差异 | 进程切 `CR3` 换页表致 TLB/Cache 失效开销大，同进程线程共享页表开销小；`vmstat` 看 `cs`，`pidstat -w` 分自愿 `cswch`（锁/IO）与非自愿 `nvcswch`（抢 CPU）。 |
| **Q16** | `IdleStateHandler` 心跳检测原理 | 替代 2 小时 `SO_KEEPALIVE`；挂在 EventLoop 定时队列按 `lastRead/WriteTime` 惰性重算；`READER_IDLE` 下发 Ping 并建议累加未响应次数防僵尸连接。 |
| **Q17** | TCP 粘包拆包原因与 Netty 解法 | TCP 字节流无消息边界（MSS/Nagle/缓冲区节奏）；用定长、分隔符、**`LengthFieldBasedFrameDecoder`（配 `maxFrameLength`）** 或 WebSocket 原生帧边界。 |
| **Q18** | 页面置换、颠簸与 OOM Killer | OPT/FIFO（Belady 异常）/LRU/Clock（Linux Active+Inactive 双 LRU 抗扫描）；工作集超内存致颠簸；容器要给堆外留余量防 `dmesg` 报 OOM Killer。 |
| **Q19** | 进程状态、僵尸与孤儿进程 | 五态（Linux 睡眠分 `S` 和不可中断 `D`）；孤儿被 PID 1 收养无害；僵尸 `Z` 占 PID 且 **`kill -9` 杀不死**，需父 `wait()` 或重启父进程；容器加 `--init`。 |
| **Q20** | CPU 调度与 Linux CFS（EEVDF） | FCFS/SJF/优先级/RR/MLFQ；CFS 按权重折算 `vruntime` 入红黑树，总选最左最小运行（6.6+ 演进 EEVDF）；容器毛刺常查 `cpu.stat` `nr_throttled`。 |
| **Q21** | `Pipeline` 传播与 `@Sharable` | Inbound `Head→Tail`，Outbound `Tail→Head`；`ctx.write` 从当前往前找、`channel.write` 从 Tail 走全链；有连接级成员变量的 Handler 严禁加 `@Sharable`。 |
| **Q22** | 网络排错：`ss`/`lsof`/`tcpdump` | `ss -tanp/-lnt` 替代 `netstat`；大量 `CLOSE_WAIT` 查本端漏关，大量 `TIME_WAIT` 改长连接；`lsof` 查端口/FD 泄漏；`tcpdump` 必加过滤和包数限制。 |
| **Q23** | Page Cache、Direct I/O 与 `fsync` | Buffered I/O 写脏页快但掉电可能丢；强一致落盘需“临时文件 → `fsync` → 原子 `replace` → 父目录 `fsync`”；InnoDB 自管缓冲常用 `O_DIRECT`。 |
| **Q24** | Netty 优雅停机与停机顺序 | 摘流关 `serverChannel` → 排空业务池 → 刷出内存残余批次并关连接 → 逆序 `shutdownGracefully`（业务组 → Worker → Boss）；K8s 配 `preStop sleep`。 |
| **Q25** | Netty 关键 TCP 参数与调优坑 | `SO_BACKLOG` 受 `somaxconn` 截断；`SO_REUSEADDR` 助快重启；实时通信必开 `TCP_NODELAY` 避 Nagle+Delayed ACK 毛刺；高连接数慎固定超大收发缓冲。 |
| **Q26** | 日志三剑客：`grep`/`awk`/`sed` | `grep -n/-C` 找异常上下文，`sed -n 'a,bp'` 切大文件窗口，`awk` 单遍哈希聚合配 `sort -nr | head` 算 TOP；`lsof +L1` 查已删未释放占盘大文件。 |
| **Q27** | `epoll` 空轮询、`io_uring` 与虚拟线程 | 空轮询达 512 次重建 `Selector` 迁移连接；`io_uring` 共享 SQ/CQ 实现真异步减系统调用；虚拟线程解放阻塞业务（JDK 21 注意 `synchronized` Pinning），底层网关仍需 Netty。 |
