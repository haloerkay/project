# 第 3 篇（EF-1 · ★★★ 最高优先级王牌）：Netty 高并发弹幕实时广播全链路深度解剖

> **对应简历靶子**：EF-1 —— 高并发弹幕广播（P0 核心王牌，目标等级 **L4**）  
> **源码基线**：`EchoFrame` 远程基线 `c278e7e`（代码树 `694bf26`）  
> **为什么是核心王牌？** 大厂 Java 后端一面极爱考察“高并发实时推送 + 线程隔离 + 零拷贝 + 背压流控”，EchoFrame 的弹幕模块完整实现了从朴素 `ChannelGroup` 到 **四组线程池 + 滑动窗口保序 + EventLoop 分片批量广播** 的架构演进。吃透本篇，能稳稳接住面试官 5 层深挖。  
> **必看核心源码（共 4 个核心类）**：  
> - [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L37-L167)  
> - [WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L27-L302)  
> - [DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L11-L120)  
> - [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L29-L398)

---

## 3.1 架构演进对比：为什么朴素 WebSocket 广播在高并发下难以支撑？ `★★★`

面试时，最打动面试官的不是直接背结论，而是讲清**“朴素版本为什么扛不住 → 每一步优化分别治了什么病 → 引入了什么新取舍”**：

| 维度 | 早期朴素版本（历史旧设计） | 最新源码实现（基线 `c278e7e` / `694bf26`） | 解决的核心工程痛点 |
| :--- | :--- | :--- | :--- |
| **线程模型** | 业务查 Redis / MySQL / 发 MQ 直接跑在 Netty Worker I/O 线程 | 拆出 **Boss / Worker / `messageGroup` / `preparationPool`** 四组线程池 | 防止单次 Redis/MySQL 抖动阻塞 I/O 线程，避免同 EventLoop 上大量连接集体超时 |
| **入站流控与保序** | 无队列限流；异步发送回调回来直接广播 | **`DanmakuSendQueue`**：三级准入（单连接 32 / 单房 512 / 全局 1024）+ **`asyncWindow=2`（默认值）** 队头保序 | 防止恶意客户端刷屏堆积 OOM；保证同一连接内先入队的弹幕不会因异步回调乱序被后发弹幕超车 |
| **广播结构** | `ConcurrentMap<Long, ChannelGroup>` 逐条广播 | **`RoomBatchBroadcaster`**：按 **EventLoop 分片 `Shard`** + 默认 **`100ms / 50条 / 16KB`** 批量合并推送 | 在 1,000 人单房、250 条/s 上行（理论扇出需求 25 万次/s）下大幅压缩每连接写帧次数；各 EventLoop 独占写名下连接，减少锁争抢 |
| **内存拷贝** | 每连接创建新 `TextWebSocketFrame` 拷贝字符串 | `Unpooled.wrappedBuffer(payload)` + **`frame.retainedDuplicate()`** 共享底层字节数组 + `finally release()` | 减少千人广播时的重复内存拷贝与 GC 抖动，同时按引用计数规范释放资源 |
| **鉴权与防伪造** | 握手后无帧级校验或信任客户端 `userId`/`createTime` | 游客可只读；每条发送帧内置 `authorization` 复验在线态，**显式字段投影**并由服务端生成雪花 ID 与时间戳 | 踢下线后及时禁发弹幕；避免 Token 泄漏到 URL、代理日志或 MQ 消息体 |

---

## 3.2 四组线程池的“接力棒”全链路线程切换图 `★★★`

读懂 Netty 代码最大的秘诀，是时刻问自己：**“此刻这行代码跑在哪个线程里？”** 下面这张图精确标出了 1 条弹幕从进网卡到推给同房观众经历的 **6 次线程切换**：

```mermaid
sequenceDiagram
    participant C as 发送方浏览器
    participant W as 1-workerGroup(发送方EventLoop)
    participant M as 2-messageGroup(单连接协调器)
    participant P as 3-preparationPool(16线程准备池)
    participant MQ as RocketMQ-Broker回调线程
    participant F as 4-danmaku-room-flush(2线程刷盘器)
    participant RW as 5-workerGroup各Shard(观众EventLoop)

    C->>W: TCP 帧到达 :9101
    W->>W: Pipeline 依次执行：Idle(60s) -> HttpCodec -> WSProtocol -> TrafficShaping(1MB/s) -> Stamp打纳秒戳
    W->>M: [切线程1] 移交绑定在 messageGroup 的 WebSocketHandler.channelRead0()
    M->>M: 校验<=16KB -> offer()申请 32/512/1024 配额 -> drain() 若!preparing且active<2则取槽位
    M->>P: [切线程2] submitPreparation() 投递到 preparationPool
    P->>P: 1.严格JSON解析 2.Redis验在线态 3.MySQL验视频已发布 4.投影构造事件+雪花bulletId
    P->>MQ: producer.sendMessageAsync("tianmu-topic", payload) 非阻塞提交
    P->>M: [切线程3] finally 调 finishSend(preparationDone=true) 复位preparing并继续drain()
    MQ-->>M: [切线程4] Broker 返回 SEND_OK -> whenComplete 回调 finishSend(outcome)
    M->>M: sends.complete(slot, outcome) -> emitReady() 按FIFO触发队头 -> broadcasts.append()
    Note over M,F: 若 append() 触达 50条 或 16KB 则同步 flush()\n否则首条弹幕注册 100ms 定时任务到 danmaku-room-flush
    F-->>RW: [切线程5] 100ms到期校验 generation 后 flush() 拼装批量帧，按 room.shards 分发给各 shard.loop
    RW->>RW: [切线程6] 各 EventLoop 独占遍历 shard.channels，retainedDuplicate() 写出后 finally release()
```

> [!IMPORTANT]
> **为什么拆出 `messageGroup` 和 `preparationPool` 两层业务池，而不是合二为一？**  
> 对照 [NettyService.java:L81-87](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L87) 与 [WebSocketHandler.java:L71-110](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L71-L110)：
> - **`messageGroup`** 是 Netty 的 `DefaultEventExecutorGroup`（每条 Channel 固定绑定在其中的 **1 个单线程**上），专门负责该连接的 `preparing` 标志、`DanmakuSendQueue` 排空和回调汇总——单线程串行执行让连接级状态管理非常简洁；
> - 如果直接把耗时的 Redis/MySQL 查询跑在 `messageGroup` 里，同一个 `messageGroup` 线程上绑定的其他几十条连接收到的入站帧和 MQ 回调会被一起卡住；
> - 因此把阻塞准备任务卸载到**全连接共享的 `preparationPool`**（`ThreadPoolExecutor`，默认 16 线程，有界队列 `ArrayBlockingQueue(1024)`），做完立刻通过 `ctx.executor().execute(...)` 交回 `messageGroup`——既减少了连接间阻塞传播，又维持了连接内的单线程协调语义。

---

## 3.3 核心源码逐行深度拆解

### 3.3.1 `NettyService`：TCP 参数、Pipeline 顺序与优雅停机 `★★`
打开 [NettyService.java:L104-166](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L104-L166)：

```java
// NettyService.java:105-122 TCP 核心参数
serverBootstrap.group(bossGroup, workerGroup)
        .channel(NioServerSocketChannel.class)
        .option(ChannelOption.SO_BACKLOG, 1024)       // TCP 全连接队列上限，缓解瞬时高并发建连溢出
        .option(ChannelOption.SO_REUSEADDR, true)     // 允许重用 TIME_WAIT 端口，重启快速绑定
        .childOption(ChannelOption.TCP_NODELAY, true) // 禁用 Nagle 算法，实时弹幕小包不等待凑包降延迟
        .childOption(ChannelOption.SO_KEEPALIVE, true)// 开启内核级 TCP 保活探测
        .childOption(ChannelOption.SO_RCVBUF, 1024 * 1024)
        .childOption(ChannelOption.SO_SNDBUF, 1024 * 1024)
```

**Pipeline 排布（[L133-144](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L133-L144)）必须按顺序理解**：
1. `IdleStateHandler(60, 0, 0, SECONDS)`：读空闲 60 秒触发 `IdleState.READER_IDLE` → [WebSocketHandler.userEventTriggered()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L286-L287) 发送 `PingWebSocketFrame` 探测死连接；
2. `HttpServerCodec` + `HttpObjectAggregator(65536)`：WebSocket 握手前是 HTTP `Upgrade` 请求，聚合完整 HTTP 报文（上限 64KB）；
3. `WebSocketServerProtocolHandler("/ws/bulletScreen", null, true, 65536, false, true)`：末尾参数 `checkStartsWith = true` 很关键——这样 `/ws/bulletScreen/1001` 才能按前缀匹配并触发 `HandshakeComplete` 事件；
4. `ChannelTrafficShapingHandler(1MB/s, 1MB/s)`：单连接读写流量整形，限制异常连接打满网卡；
5. `HANDOFF_TIMER`（`TimedDanmakuFrame.Stamp`）：给入站帧盖上 I/O 线程到达时间 `queuedAt`，用于精准度量从 Worker 到业务池的排队耗时；
6. `pipeline.addLast(executor, new WebSocketHandler(...))`：显式把 `WebSocketHandler` 绑定到 `messageGroup`。

**优雅停机顺序（`@PreDestroy`, [L146-166](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L146-L166)）——为什么不能倒着关？**
1. 先关 `serverChannel`（停止接收新连接）；
2. 关闭并等待 `preparationPool`（最多 5 秒）——此时 **`messageGroup` 必须保持存活**，让正在 `preparationPool` 执行的准备任务把结果交回协调器；
3. 调用 `roomBroadcasts.close()`（把房间内未满 100ms 窗口的残留弹幕最后 `flush` 出去，再通知各 EventLoop 关闭观众 Channel）；
4. 最后依次优雅关闭 `messageGroup` → `workerGroup` → `bossGroup`。

---

### 3.3.2 `WebSocketHandler`：安全细节与防乱序回复 `★★`
打开 [WebSocketHandler.java:L36-297](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L36-L297)，重点盯紧这 **4 处易被忽略的工程细节**：
1. **严格 JSON 反序列化防畸形载荷（L36-37）**：开启 `FAIL_ON_TRAILING_TOKENS` 和 `FAIL_ON_READING_DUP_TREE_KEY`，阻止尾随脏字节和重复 JSON Key 绕过校验。
2. **浏览器 WebSocket 无法带 `Authorization` 头的工程解法（L138-151, L275-285）**：
   - 把 Token 拼在 WebSocket URL（`ws://.../1001?token=xxx`）容易暴露在 Nginx 访问日志、浏览器历史和代理日志里；
   - EchoFrame 的做法：**握手 URL 只带 `videoId`**（游客也能连入接收公开弹幕）；发弹幕时将 `authorization` 放在私有的发送帧 JSON 内，在 `prepareSend` 中调用 `SessionAuthentication.authenticate()`，然后 **L164-169 显式构造干净的 `SendBulletRequest` 投影对象**，不把 `authorization` 透传到 RocketMQ 或广播帧。
3. **`reply()` 为什么显式切回 `ctx.channel().eventLoop().execute(...)`？（L264-271）**：
   - 注释指出：*`An inline reply must not overtake a broadcast already queued on the socket loop.`* 房间广播是通过 `shard.loop.execute(...)` 排在 Socket EventLoop 任务队列里的，若错误提示直接跨线程 `ctx.writeAndFlush()` 可能产生插队乱序；统一提交到 `eventLoop` 可保持单连接出站顺序一致。
4. **连接断开时的清理（`handlerRemoved`, L292-297）**：调用 `sends.close()` 释放未提交的 `pending` 配额，用 `attr(ROOM).getAndSet(null)` 幂等离开房间，防止重复 `leave()` 扣减在线人数。

---

### 3.3.3 `DanmakuSendQueue`：三级准入 + 滑动窗口保序内存推演 `★★★`
打开 [DanmakuSendQueue.java:L11-120](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L11-L120)，看核心数据结构：
```java
private static final int MAX_PER_CONNECTION = 32;  // 单连接上限
// Limits 中：globalLimit = 1024, roomLimit = 512, window = 2 (默认 asyncWindow=2)
private final ArrayDeque<Frame> pending = new ArrayDeque<>(); // 已准入、等待准备的帧
private final ArrayDeque<Send> active = new ArrayDeque<>();   // 正在准备或等待 MQ 确认的在途帧 (<= window)
```

#### 手工状态推演：用户连续发了 3 条弹幕（M1、M2、M3），且 M2 比 M1 更早收到 MQ `SEND_OK`
| 步骤 | 发生事件 | `pending` 队列 | `active` 队列（窗口=2） | `preparing` | 实际广播/输出动作 |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | 收到 M1，`offer(M1)` → 返回 `START` → `drain()` | `[]` | `[M1(outcome=null)]` | `true` | M1 送进 `preparationPool` 准备并异步发 MQ |
| 2 | M1 准备完毕发出 MQ，`finally` 置 `preparing=false`；收到 M2，`offer(M2)` → `drain()` | `[]` | `[M1(null), M2(null)]` | `true` | M2 送进 `preparationPool` 并发出 MQ（窗口满=2） |
| 3 | 收到 M3，`offer(M3)` → `active.size()==2` 返回 `QUEUED` | `[M3]` | `[M1(null), M2(null)]` | `false` | M3 在 `pending` 排队，不发起 MQ 发送 |
| 4 | **M2 的 MQ 回调先返回**，调用 `complete(M2, broadM2)` | `[M3]` | `[M1(null), M2(broadM2)]` | `false` | `emitReady()` 检查队头 `active.peekFirst()` 是 **M1（outcome 仍为 null）** → 直接 return，M2 等待队头完成，避免超车 |
| 5 | **M1 的 MQ 回调返回**，调用 `complete(M1, broadM1)` | `[M3]` | `[M1(broadM1), M2(broadM2)]` | `false` | `emitReady()` 的 `while(true)` 连续弹出队头：**先执行 `broadM1` 释放配额，紧接着弹出 M2 执行 `broadM2` 释放配额** |
| 6 | `finishSend` 末尾调 `drain()` | `[]` | `[M3(null)]` | `true` | 窗口释放出空位，立即取出 `pending` 里的 M3 进入准备 |

> [!TIP]
> **亮点细节（[DanmakuSendQueue.java:L91-112](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L91-L112)）**：`emitReady()` 在调用 `first.outcome.run()` 时**刻意不持有 `synchronized (this)` 锁**（只在窥视和弹出队头时短暂加锁，并用布尔标记 `emitting` 保证同一时刻仅一个线程在排空），避免了在持锁状态下调用下游 `RoomBatchBroadcaster` 形成锁嵌套死锁。

---

### 3.3.4 `RoomBatchBroadcaster`：EventLoop 分片、零拷贝与 `generation` 防竞态 `★★★`
打开 [RoomBatchBroadcaster.java:L70-370](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L70-L370)，重点吃透这 **4 段核心源码**：

#### 1. 房间内按 EventLoop 分片的数据结构（L70-92）
```java
private static final class Room {
    final Map<Channel, Shard> members = new HashMap<>();       // 查某个连接属于哪个分片
    final Map<EventLoop, Shard> shards = new LinkedHashMap<>();// 核心：按 EventLoop 分片
    final List<Pending> pending = new ArrayList<>();           // 待刷盘的弹幕批次
    int bytes = ENVELOPE_BYTES;                                // 当前批次字节数（预留 {"type":5,"data":[ ]}）
    long generation;                                           // 批次代际号，防过期定时器误刷
    ScheduledFuture<?> timer;                                  // 100ms 批量刷盘定时器
    ScheduledFuture<?> onlineTimer;                            // 1000ms 在线人数防抖定时器
}
private static final class Shard {
    final EventLoop loop;
    final Set<Channel> channels = new LinkedHashSet<>(); // 约束：仅由 this.loop 线程读写，免跨线程锁竞争
    int viewers;                                         // 受 room 锁保护的调度计数
}
```
假设房间有 1,000 名观众、机器 8 核（`workerGroup` 有 16 个 EventLoop）：
- 1,000 个连接均匀分布在 16 个 `Shard` 中，每个 `Shard` 约 62 个连接；
- `flush(room)` 时，主线程只需向这 16 个 `EventLoop` 各投递 **1 个 `Runnable`**（`shard.loop.execute(() -> shard.write(payload, batch))`）；
- 随后 16 个 I/O 线程**并行、独占无锁**地遍历各自名下的连接写出帧，相比传统 `ChannelGroup` 在单线程内循环逐连接跨线程投递，大幅降低了任务提交和锁争用开销。

#### 2. 引用计数零拷贝写出（L94-109）
```java
void write(byte[] payload, Broadcast batch) {
    // Unpooled.wrappedBuffer 零拷贝包装 byte[]，初始 refCnt = 1
    var frame = new TextWebSocketFrame(Unpooled.wrappedBuffer(payload));
    var completion = batch == null ? null : new ShardWrite(batch);
    try {
        for (Channel channel : channels) {
            if (completion == null) {
                // 在线人数广播不关心写回调，用 voidPromise() 省去 ChannelPromise 对象分配
                channel.writeAndFlush(frame.retainedDuplicate(), channel.voidPromise());
            } else {
                // 每写一个连接 retainedDuplicate() 使 refCnt + 1，写完 Netty 自动 release 减 1
                completion.write(channel, frame);
            }
        }
    } finally {
        frame.release(); // 释放本方法持有的初始引用 (refCnt - 1)，全部写出后 refCnt 归 0 回收
        if (completion != null) completion.finish();
    }
}
```
> **面试细节**：`channel.voidPromise()` 和 `frame.retainedDuplicate()` + `finally frame.release()` 是 Netty 高性能调优的经典组合——既减少小对象 GC 压力，又能确保循环中途抛异常时正确释放本方法持有的初始引用，降低 `ByteBuf` 内存泄漏风险。

#### 3. 三阈值合并刷盘 + `generation` 防过期定时器（L216-243）
```java
synchronized (room) {
    int separator = room.pending.isEmpty() ? 0 : 1; // 逗号分隔符字节
    // 阈值 1：如果加上这条会超 16KB，先把旧批刷出去，保证单帧不超限
    if (room.bytes + separator + bytes > limits.maxBytes()) flush(room);
    room.bytes += bytes + (room.pending.isEmpty() ? 0 : 1);
    room.pending.add(new Pending(json, ...));
    // 阈值 2：满 50 条或满 16KB 立即刷
    if (room.pending.size() >= limits.maxItems() || room.bytes >= limits.maxBytes()) {
        flush(room);
    } else if (room.timer == null) {
        // 阈值 3：本批首条弹幕进来时启动 100ms 兜底定时器，记下当前 generation
        long generation = ++room.generation;
        room.timer = scheduler.schedule(() -> {
            synchronized (room) {
                // 关键校验：只有代际号未变化才刷，防止上一轮刚过期的定时器误刷下一轮新批次
                if (!room.disposed && room.generation == generation) flush(room);
            }
        }, limits.windowMs(), TimeUnit.MILLISECONDS);
    }
}
```
**为什么必须有 `generation`？** 设想：第 1 批在 `t=0ms` 注册了 `100ms` 定时器（`gen=1`）；在 `t=99.9ms` 时定时器触发准备抢 `synchronized(room)` 锁；同一时刻第 50 条弹幕到达抢先拿到锁调了 `flush(room)`（`discard` 将 `gen` 递增到 `2` 并调 `cancel(false)`，但拦不住已在等锁的线程）；紧接着第 51 条弹幕进入 `pending`；此时旧定时任务拿到锁——**如果没有 `room.generation == generation` 校验，它就会立刻把刚进来的 1 条新批次提前误刷出去**。

#### 4. 在线人数节流（L358-366）与慢连接可观测（L125-138, L306-329）
- **在线人数防抖**：`scheduleOnline()` 保证即使 1 秒内大量观众集中进房，房间内也只会在 1000ms 后合并广播 **1 次** `{"type":1,"data":N}`，防止进房风暴冲击下行带宽。
- **慢连接监控与 10 段延迟打点**：`ShardWrite.write()` 检查 `if (!channel.isWritable()) blocked++;`，等所有分片写完后 `Broadcast.complete()` 统计 `ws_queue_ms`、`send_order_wait_ms`、`auth_ms`、`video_ms`、`mq_ms`、`batch_wait_ms`、`broadcast_write_ms` 等细粒度耗时，超 1 秒限频输出 `danmaku_slow` 结构化慢日志（限频逻辑见 [DanmakuMetrics.allowSlowLog()](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L62-L70)）。

---

## 3.4 上游历史压测数据解读与 4 大故障推演矩阵 `★★★`

### 上游历史压测记录口径（[弹幕链路优化与压测记录.md](../echoframe-history/弹幕链路优化与压测记录.md#L3-L30)）
> [!WARNING]
> **严谨口径声明（对齐 [notes/engineering-review.md](../engineering-review.md#L25)）**：  
> 以下数据来自**上游 2026-11-14 历史实验记录**（Windows 单机同跑压测端与业务端、Docker 跑中间件、WebSocket 直连未经过 Nginx，且**包含当时未提交到远端的改动**），**并非本人复现或实测结果**，也不能直接等同于当前远端任意提交的实测上限。简历与面试中只能按上游公开条件引用，**禁止写成个人实测，禁止宣称“零丢包”或把“25 万次/秒理论扇出需求”写成“实测网络吞吐”**。

- **实验条件**：单房 1,000 个连接（其中 20 个发送端），每档持续发送 30 秒，停止发送后等待 10 秒核对落库与送达情况，延迟从 10 个接收连接采样。

| 尝试发送速率 | 30s 尝试总数 | 理论下行扇出需求 | 历史记录落库/送达情况 | 10 连接采样 P95 | 断连/拒绝 | 工程瓶颈解读 |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 150 条/s | 4,500 | 15 万次/s | 全部落库与送达 | 207 ms | 0 | 批量合并收益明显区间 |
| **250 条/s** | **7,500** | **25 万次/s** | **7,500 落库 / 750 万投递** | **420 ms** | **0** | 该次短时测试中 P95 < 1s 的最高档位 |
| 300 条/s | 9,000 | 30 万次/s | 9,000 落库 / 900 万投递 | **4,016 ms** | 0 | 延迟显著攀升的排队拐点（队列积压但尚未触顶拒绝） |
| 400 条/s | 12,000 | 40 万次/s | 6,745 落库 / 669 万送达 | **10,797 ms** | 16 断连 / 115 次拒绝 | 触发有界队列与准入拒绝（Fail-Fast 保护进程不 OOM） |

### 4 大故障推演矩阵（L4 验收必备）
| 故障场景 | 代码如何反应 | 客户端可见现象 | 数据库状态 | 残留风险与改进思路 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Broker 已收消息但回调 4s 超时** | `RocketMQProducer` 4s `orTimeout` 触发 `failure != null` → `sendOutcome` 不调 `broadcast()`，回写错误提示 | 发送方看到“暂不可用”，**屏幕未广播** | **消费者实际会消费并落库**，刷新页面后弹幕会出现 | 异步最终一致边界：牺牲实时屏幕一致性，换取“仅在收到 `SEND_OK` 确认后才进入广播”的保守语义。 |
| **2. 单连接网络极差（慢连接）** | `ShardWrite` 记录 `nonWritable++`，但当前源码**仍会继续调用 `channel.writeAndFlush()`** | 慢连接写缓冲持续膨胀；同 Shard 其他高速连接仍正常写出 | 不受影响 | 若慢连接长时间不读，Netty 出站缓冲有 OOM 风险。改进：`!channel.isWritable()` 时**丢弃非关键弹幕帧**或连续超限主动断开重连。 |
| **3. 发送者刚发完弹幕就关闭网页** | `handlerRemoved` 调 `sends.close()` 清空 `pending`，但保留 `active` 中已发 MQ 的槽位 | 同房其他观众**仍按序收到已提交 MQ 的弹幕** | 正常落库 | 符合预期，不中断已提交槽位的有序发布。 |
| **4. 瞬时洪峰打满 `MAX_OUTSTANDING=1024`** | `DanmakuSendQueue.offer()` 返回 `REJECTED` → `mqAdmissionRejected++` | 立即回错误“弹幕发送过快，请稍后重试” | 不受冲击 | Fail-Fast 保护进程稳定；如需多节点 Netty 横向扩展，跨机房间广播需引入 **Redis Pub/Sub 或 RocketMQ 广播/分区路由**。 |

---

## 3.5 面试 60 秒口述稿

> **场景：面试官问“详细介绍一下 EchoFrame 的高并发弹幕广播是怎么设计的？”**
>
> “弹幕模块基于 Netty 4.2 实现 WebSocket 长连接，核心设计围绕**线程隔离、连接内保序和分片批量广播**展开。  
> 首先线程模型拆成了四层：Boss 接连接，Worker 负责 I/O 编解码和心跳；业务侧拆出单连接绑定的 `messageGroup` 和 16 线程共享的 `preparationPool`，把 JSON 严格解析、Redis 在线态校验、MySQL 视频校验和异步发 RocketMQ 卸载到共享准备池，避免阻塞 I/O 或拖慢同线程上的其他连接。  
> 其次在入站流控和保序上，`DanmakuSendQueue` 做了单连接 32、单房 512、全局 1024 三级准入，并配了默认 `asyncWindow=2` 的滑动窗口，即便后发弹幕的 MQ `SEND_OK` 先回来，也会等待队头完成后按 FIFO 顺序进入广播。  
> 最后在广播层，`RoomBatchBroadcaster` 把房间成员按所属 `EventLoop` 拆成 `Shard`，默认按 `100ms / 50条 / 16KB` 合并成批量帧并带 `generation` 代际号防过期定时器误刷，刷盘时给每个 `EventLoop` 只提交一个任务，由各自 I/O 线程独占遍历连接并通过 `retainedDuplicate()` 共享底层字节缓冲写出。上游在单机 1,000 连接历史实验里测到 250 条/秒档（理论扇出 25 万次/秒）10 连接采样 P95 为 420ms，300 条/秒档进入排队拐点 P95 升至 4,016ms，我也重点复盘了慢连接只监控未丢弃以及单机房间表跨节点扩展两个边界。”

---

## 3.6 不能过度承诺的边界

1. **压测数据归属与口径**：上述 `250 条/s`、`P95 420ms`、`300 档 4016ms` 是**上游历史含未提交改动版本**的单机短时记录，**不是本人实测**；**25 万次/秒**是理论下行扇出需求，不能说成实测网络吞吐；不能宣称“零丢包”。
2. **广播与落库彼此独立**：收到 `SEND_OK` 进入广播并不代表 MySQL 已经落库（落库在异步消费端完成）；反之回调超时未广播也不代表未落库（Broker 可能已接收并被消费者写入）。
3. **慢连接与多机部署现状**：当前源码对 `!channel.isWritable()` 仅做指标计数而未实施背压丢帧/断连；当前 `RoomBatchBroadcaster` 是单机内存房间表，尚不支持多实例 Netty 集群跨机广播。

---

## 3.7 EF-1 分层验收题（先脱稿作答，再展开核对）

1. **[L2 线程切换]**：画出一条弹幕从进入 `:9101` 端口到广播给同房观众的完整线程切换路径，标出 `workerGroup`、`messageGroup`、`preparationPool`、`danmaku-room-flush` 各自承担的职责。
2. **[L3 并发保序与零拷贝]**：
   - ① 如果用户连续发 M1、M2，M2 的 MQ 回调先返回，`DanmakuSendQueue` 怎么保证 M2 不会先于 M1 进入广播？
   - ② `RoomBatchBroadcaster` 的 `Shard` 为什么能做到无跨线程锁遍历 `channels`？`frame.retainedDuplicate()` 和 `finally frame.release()` 少写其中一个会引发什么问题？
   - ③ `room.generation` 解决了什么具体的并发定时竞态？
3. **[L4 故障与架构演进]**：
   - ① 当前 `RoomBatchBroadcaster` 是单机内存维护房间连接，如果要部署 **3 台 Netty 集群**，怎么实现“连在机器 A 的用户发弹幕，连在机器 B 和 C 的同房间观众也能实时收到”？
   - ② 遇到慢连接导致 `channel.isWritable() == false` 时，当前代码只做了监控计数，你会如何改造避免堆外内存被打爆？

<details>
<summary>点击展开参考答案</summary>

1. **L2 参考要点**：
   - `workerGroup`（发送方 EventLoop）：执行 `IdleStateHandler` → `HttpServerCodec` / `HttpObjectAggregator` → `WebSocketServerProtocolHandler` → `ChannelTrafficShapingHandler` → `TimedDanmakuFrame.Stamp` 盖纳秒时间戳。
   - `messageGroup`（单连接协调器）：执行 `WebSocketHandler.channelRead0()`，校验帧 ≤16KB、`DanmakuSendQueue.offer()` 申请配额、`drain()` 取槽位，并接收准备完成与 MQ 回调、按序调用 `RoomBatchBroadcaster.append()`。
   - `preparationPool`（16 线程阻塞池）：执行严格 JSON 解析、Redis 在线态验权、MySQL 视频发布校验、显式投影构造 `SendBulletRequest` 与雪花 `bulletId`，并调用 `producer.sendMessageAsync()`。
   - `danmaku-room-flush`（2 线程定时刷盘器）：100ms 窗口到期后核对 `generation`，拼装批量帧并分发给各 `Shard` 的 `EventLoop`。
   - `workerGroup`（观众所属各 Shard EventLoop）：各自独占遍历 `shard.channels` 零拷贝写出帧。
2. **L3 参考要点**：
   - ① `DanmakuSendQueue` 将 M1、M2 按入队顺序放入 `active` 队列（窗口默认 2）。M2 先回调时只把 `M2.outcome` 赋值，`emitReady()` 检查队头 `active.peekFirst()` 是 M1 且 `M1.outcome == null`，直接返回；待 M1 回调到达后，`while(true)` 先弹出执行 M1，再连续弹出执行 M2。
   - ② `Shard.channels` 规定只允许在 `shard.loop.execute(...)` 对应的单个 EventLoop 线程内增删和遍历，因此单线程封闭免锁。`retainedDuplicate()` 少写会导致第 1 个连接写完就把 `refCnt` 减到 0 回收，后续连接触发 `IllegalReferenceCountException`；`finally frame.release()` 少写会导致 `write()` 持有的初始引用永不归零，引发 `ByteBuf` 内存泄漏。
   - ③ 解决“定时任务刚触发准备抢锁，却被满 50 条/16KB 的同步 `flush` 抢先刷走并开启新批次，旧定时任务拿到锁后把新批次提前误刷”的竞态。`discard()` 每次递增 `room.generation`，定时器回调内校验 `room.generation == generation` 不符即放弃。
3. **L4 参考要点**：
   - ① 方案一（中小规模）：引入 **Redis Pub/Sub**，以 `danmaku:room:{videoId}` 为频道；每台 Netty 仅在本地有观众进入某房间时 `SUBSCRIBE` 该频道，有弹幕收到 MQ `SEND_OK` 时 `PUBLISH` 到频道，各节点收到后投递给本机 `RoomBatchBroadcaster`（注意需区分发送节点避免重复广播，或统一经 Pub/Sub 下发）。方案二（超大规模大房间）：引入独立网关路由层 + RocketMQ 广播/分片推送，或按 `roomId` 一致性哈希把同房连接尽量路由到同一组网关以降低跨机扇出。
   - ② 在 `ShardWrite.write()` 中检查 `!channel.isWritable()`：针对非关键的实时弹幕帧可直接丢弃（跳过本次 `writeAndFlush` 并打点计数）以保内存；同时给每条连接维护连续不可写计数或不可写持续时长，若连续超过阈值（如连续 3 秒或 N 次不可写），主动调用 `channel.close()` 断连释放缓冲，让客户端走断线重连与历史窗口拉取恢复。

</details>
