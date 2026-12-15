# 第 3 篇（EF-1 · ★★★ 最高优先级王牌）：Netty 高并发弹幕实时广播全链路深度解剖

> **对应简历靶子**：EF-1 —— 高并发弹幕广播（P0 核心王牌，目标等级 **L4**）  
> **为什么是整份简历第一王牌？** 大厂 Java 后端一面极爱问“高并发实时推送 + 线程隔离 + 零拷贝 + 背压流控”，而 EchoFrame 的弹幕模块刚刚在 2026-11 经历了从朴素 `ChannelGroup` 到 **四组线程池 + 滑动窗口保序 + EventLoop 分片批量广播** 的完整工程演进（对应 Commit `380ac1c` → `83600d1` → `f752796` → `4f89be0`）。吃透这一章，你能轻松接住面试官 5 层深挖！  
> **必看核心源码（共 4 个核心类）**：  
> - [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java)（L37–167）  
> - [WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java)（L27–302）  
> - [DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java)（L11–120）  
> - [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java)（L29–398）

---

## 3.1 架构演进对比：为什么朴素 WebSocket 广播必崩？ `★★★`

在面试时，最打动面试官的不是直接背结果，而是讲清**“朴素版本怎么崩的 → 每一步优化分别治了什么病”**：

| 维度 | 早期朴素版本（3 月初版 / `面试拷打`旧笔记） | 最新生产级演进（当前源码） | 解决的核心工程痛点 |
| :--- | :--- | :--- | :--- |
| **线程模型** | 业务查 Redis / MySQL / 发 MQ 直接跑在 Netty Worker I/O 线程 | 拆出 **Boss / Worker / `messageGroup` / `preparationPool`** 四组线程池 | 防止单次 Redis/MySQL 抖动阻塞 I/O 线程，导致同 EventLoop 上几百个连接集体超时断连 |
| **入站流控与保序** | 无队列限流；异步发送回调回来直接广播 | **`DanmakuSendQueue`**：三级准入（单连接 32 / 单房 512 / 全局 1024）+ **`asyncWindow=2`** 队头严格保序 | 防止恶意客户端刷屏 OOM；保证同一用户连发弹幕 A、B 时，A 绝不会被 B 超车 |
| **广播结构** | `ConcurrentMap<Long, ChannelGroup>` 逐条广播 | **`RoomBatchBroadcaster`**：按 **EventLoop 分片 `Shard`** + **`100ms / 50条 / 16KB`** 批量合并推送 | 1000 人房每秒 250 条上行从 **25 万次/s 写帧** 合并压缩为约 **5000 次/s 批量写帧**，且每个 EventLoop 无锁写自己名下连接 |
| **内存拷贝** | 每连接创建新 `TextWebSocketFrame` 拷贝字符串 | `Unpooled.wrappedBuffer(payload)` + **`frame.retainedDuplicate()`** 共享字节数组 + `finally release()` | 消除千人广播时的千倍内存拷贝与 GC 抖动，防止堆外内存泄漏 |
| **鉴权与防伪造** | 握手后无帧级校验或信任客户端 `userId`/`createTime` | 游客可只读；每条发送帧内置 `authorization` 复验在线态，**显式字段投影**并由服务端生成雪花 ID 与时间戳 | 封号/踢下线立即禁发弹幕；防止 Token 泄漏到 URL/日志/MQ |

---

## 3.2 四组线程池的“接力棒”全链路线程切换图 `★★★`

读懂 Netty 代码最大的秘诀，是时刻问自己：**“此刻这行代码跑在哪个线程里？”** 下面这张图精确标出了 1 条弹幕从进网卡到推给 1000 个观众经历的 **6 次线程切换**：

```mermaid
sequenceDiagram
    participant C as 发送方浏览器
    participant W as ① workerGroup<br/>(发送方 Socket EventLoop)
    participant M as ② messageGroup<br/>(danmaku-business · 单连接协调器)
    participant P as ③ preparationPool<br/>(danmaku-prepare · 16线程阻塞池)
    participant MQ as RocketMQ Broker<br/>(Netty 异步客户端回调线程)
    participant F as ④ danmaku-room-flush<br/>(2线程定时刷盘器)
    participant RW as ⑤ workerGroup 各 Shard<br/>(1000名观众归属的 N 个 EventLoop)

    C->>W: TCP 帧到达 :9101
    W->>W: Pipeline 依次执行：<br/>IdleStateHandler(60s) → HttpCodec → WSProtocol<br/>→ TrafficShaping(1MB/s) → TimedDanmakuFrame.Stamp(打纳秒戳)
    W->>M: [切线程1] 移交绑定在 messageGroup 的 WebSocketHandler.channelRead0()
    M->>M: 校验 <=16KB → DanmakuSendQueue.offer() 申请 32/512/1024 配额<br/>→ drain(): 若 !preparing 且 active.size < 2，取槽位、置 preparing=true
    M->>P: [切线程2] submitPreparation() 投递到 preparationPool
    P->>P: 1. JSON.readTree() 严格解析(禁重复key/尾随token)<br/>2. SessionAuthentication.authenticate() 查 Redis 验在线态<br/>3. videos.requirePublished(room) 查 MySQL 验视频已发布<br/>4. 显式投影构造 SendBulletRequest + 生成雪花 bulletId + 服务端时间
    P->>MQ: producer.sendMessageAsync("tianmu-topic", payload) (非阻塞提交)
    P->>M: [切线程3] finally 调 finishSend(preparationDone=true)<br/>→ 置 preparing=false → 立刻 drain() 准备窗口内第 2 条！
    MQ-->>M: [切线程4] Broker 返回 SEND_OK → whenComplete 调 finishSend(outcome)
    M->>M: sends.complete(slot, outcome) → emitReady()<br/>按入队 FIFO 顺序执行队头 outcome → broadcasts.append(roomId, output)
    Note over M,F: 若 append() 触发 50条 或 16KB → 就在当前线程同步调 flush()<br/>若未满且无定时器 → 注册 100ms 定时任务到 danmaku-room-flush
    F-->>RW: [切线程5] 100ms 到期校验 generation 后 flush() 拼 {"type":5,"data":[...]}<br/>遍历 room.shards，向每个 shard.loop.execute(shard.write)
    RW->>RW: [切线程6] 各 EventLoop 独占遍历自己的 shard.channels<br/>frame.retainedDuplicate() 零拷贝写入各观众 Socket → finally frame.release()
```

> [!IMPORTANT]
> **为什么拆出 `messageGroup` 和 `preparationPool` 两层业务池，而不是合二为一？**  
> 仔细看 [NettyService.java:L81-87](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L87) 和 [WebSocketHandler.java:L71-110](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L71-L110)：
> - **`messageGroup`** 是 Netty 的 `DefaultEventExecutorGroup`（每个 Channel 固定绑死在其中的 **1 个单线程** 上），专门管该连接的 `preparing` 标志、`DanmakuSendQueue` 排空和回调汇总——因为单线程串行执行，连接级状态**零锁竞争**；
> - 如果直接把耗时的 Redis/MySQL 查询跑在 `messageGroup` 里，同一个 `messageGroup` 线程上绑定的其他几十条连接收到的入站帧和 MQ 回调会被全部卡住！
> - 因此把阻塞准备甩进**全连接共享的 `preparationPool`**（`ThreadPoolExecutor`, 16 线程, 有界队列 1024），做完立刻把结果丢回 `ctx.executor()`（`messageGroup`）——既消除了连接间互相阻塞，又保持了连接内的单线程协调简单性！

---

## 3.3 核心源码逐行深度拆解

### 3.3.1 `NettyService`：TCP 参数、Pipeline 顺序与优雅停机 `★★`
打开 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L104-L166)：

```java
// NettyService.java:105-122 TCP 核心参数
serverBootstrap.group(bossGroup, workerGroup)
        .channel(NioServerSocketChannel.class)
        .option(ChannelOption.SO_BACKLOG, 1024)       // TCP 全连接队列上限，防瞬时千人同时进房握手丢包
        .option(ChannelOption.SO_REUSEADDR, true)     // 允许重用 TIME_WAIT 端口，重启秒绑定
        .childOption(ChannelOption.TCP_NODELAY, true) // 禁用 Nagle 算法！实时弹幕小包不等待凑包，直发降延迟
        .childOption(ChannelOption.SO_KEEPALIVE, true)// 开启内核级 TCP 保活探测
        .childOption(ChannelOption.SO_RCVBUF, 1024 * 1024)
        .childOption(ChannelOption.SO_SNDBUF, 1024 * 1024)
```

**Pipeline 排布（L133-144）必须按顺序理解（顺序错了直接无法握手或阻塞 I/O！）**：
1. `IdleStateHandler(60, 0, 0, SECONDS)`：读空闲 60 秒触发 `IdleState.READER_IDLE` → `WebSocketHandler.userEventTriggered`（L286-287）发出 `PingWebSocketFrame` 探测死连接；
2. `HttpServerCodec` + `HttpObjectAggregator(65536)`：WebSocket 建立前是一次 HTTP `Upgrade` 请求，需聚合完整 HTTP 报文（最大 64KB）；
3. `WebSocketServerProtocolHandler("/ws/bulletScreen", null, true, 65536, false, true)`：末尾参数 `checkStartsWith = true` 非常关键——这样 `/ws/bulletScreen/1001` 才能匹配前缀并触发 `HandshakeComplete` 事件；
4. `ChannelTrafficShapingHandler(1MB/s, 1MB/s)`：单连接读写流量整形，挡住异常客户端打满网卡；
5. `HANDOFF_TIMER`（`TimedDanmakuFrame.Stamp`）：给入站帧盖上 I/O 线程到达时间 `queuedAt`，用来精准度量从 Worker 到业务池的排队耗时；
6. `pipeline.addLast(executor, new WebSocketHandler(...))`：显式把 `WebSocketHandler` 绑定到 `messageGroup`。

**优雅停机顺序（`@PreDestroy`, L147-166）——为什么不能倒着关？**
1. 先关 `serverChannel`（停止接收新连接）；
2. 关闭并等待 `preparationPool`（最多 5 秒）——此时 **`messageGroup` 必须还活着**，这样正在 `preparationPool` 执行的准备任务才能把结果交回协调器；
3. 调用 `roomBroadcasts.close()`（把房间里未满 100ms 的残留弹幕最后 `flush` 出去，再通知各 EventLoop 关掉所有观众 Channel）；
4. 最后依次优雅关闭 `messageGroup` → `workerGroup` → `bossGroup`。

---

### 3.3.2 `WebSocketHandler`：安全细节与防乱序回复 `★★`
打开 [WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L52-L297)，重点盯紧这 **4 处易被忽略的工程细节**：
1. **严格 JSON 反序列化防攻击（L36-37）**：开启 `FAIL_ON_TRAILING_TOKENS` 和 `FAIL_ON_READING_DUP_TREE_KEY`（禁止畸形尾随字节和重复 JSON Key 绕过鉴权检查）。
2. **浏览器 WebSocket 无法带 `Authorization` 头的工程解法（L138-151, L275-285）**：
   - 很多教程把 Token 拼在 WebSocket URL 里（`ws://.../1001?token=xxx`），这会导致 Token 暴露在 Nginx 访问日志、浏览器历史和代理日志里！
   - EchoFrame 的做法：**握手 URL 只带 `videoId`**（游客也能连进来听公开弹幕）；发弹幕时把 `authorization` 放在私有的 JSON 帧里，在 `prepareSend` 里调 `SessionAuthentication.authenticate()`，然后 **L164-169 显式创建干净的 `SendBulletRequest` 投影对象**，绝不透传 `authorization` 字段到 RocketMQ 或广播帧！
3. **`reply()` 为什么要显式切回 `ctx.channel().eventLoop().execute(...)`？（L264-271）**：
   - 注释写得极透彻：*`An inline reply must not overtake a broadcast already queued on the socket loop.`* 因为房间广播是通过 `shard.loop.execute(...)` 排在 Socket EventLoop 队列里的，如果单发错误提示直接调 `ctx.writeAndFlush()` 跨线程插队，可能出现乱序；统一排进 `eventLoop` 队列就保证了单连接出站绝对有序！
4. **连接断开时的清理（`handlerRemoved`, L292-297）**：调用 `sends.close()` 释放未提交的 `pending` 配额，用 `attr(ROOM).getAndSet(null)` 幂等离开房间，防止重复调用 `leave()` 导致在线人数扣两次。

---

### 3.3.3 `DanmakuSendQueue`：三级准入 + 滑动窗口保序内存推演 `★★★`
打开 [DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L11-L120)，看它的核心数据结构：
```java
private static final int MAX_PER_CONNECTION = 32;  // 单连接上限
// Limits 中：globalLimit = 1024, roomLimit = 512, window = 2 (默认 asyncWindow=2)
private final ArrayDeque<Frame> pending = new ArrayDeque<>(); // 已准入、等待准备的帧
private final ArrayDeque<Send> active = new ArrayDeque<>();   // 正在准备或等待 MQ 确认的在途帧 (<= window)
```

#### 手工状态推演：用户连续发了 3 条弹幕（M1、M2、M3），且 M2 比 M1 更早收到 MQ `SEND_OK`！
| 步骤 | 发生事件 | `pending` 队列 | `active` 队列（窗口=2） | `preparing` | 实际广播/输出动作 |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | 收到 M1，`offer(M1)` → 返回 `START` → `drain()` | `[]` | `[M1(outcome=null)]` | `true` | M1 送进 `preparationPool` 准备并异步发 MQ |
| 2 | M1 准备完毕发出 MQ，`finally` 置 `preparing=false`；收到 M2，`offer(M2)` → `drain()` | `[]` | `[M1(null), M2(null)]` | `true` | M2 也送进 `preparationPool` 并发出 MQ（窗口满=2！） |
| 3 | 收到 M3，`offer(M3)` → `active.size()==2` 返回 `QUEUED` | `[M3]` | `[M1(null), M2(null)]` | `false` | M3 乖乖在 `pending` 排队，不发起 MQ 发送 |
| 4 | **M2 的 MQ 回调先回来了！** 调用 `complete(M2, broadM2)` | `[M3]` | `[M1(null), M2(broadM2)]` | `false` | `emitReady()` 偷看队头 `active.peekFirst()` 是 **M1（outcome 仍为 null）** → **直接 return，M2 按兵不动，绝不超车！** |
| 5 | **M1 的 MQ 回调回来了！** 调用 `complete(M1, broadM1)` | `[M3]` | `[M1(broadM1), M2(broadM2)]` | `false` | `emitReady()` 的 `while(true)` 连续弹出队头：**先执行 `broadM1` 释放配额，紧接着弹出 M2 执行 `broadM2` 释放配额！** |
| 6 | `finishSend` 末尾调 `drain()` | `[]` | `[M3(null)]` | `true` | 窗口空出来了，立刻把 `pending` 里的 M3 取出送去准备！ |

> [!TIP]
> **亮点细节（L90-112）**：注意 `emitReady()` 执行 `first.outcome.run()` 时**刻意没有持有 `synchronized (this)` 锁**（只在读队头和移除队头时短暂加锁，并用布尔标记 `emitting` 保证同一时刻只有一个线程在排空），避免了在锁内调用下游 `RoomBatchBroadcaster` 引发死锁！

---

### 3.3.4 `RoomBatchBroadcaster`：EventLoop 分片、零拷贝与 `generation` 防竞态 `★★★`
打开 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L70-L370)，重点吃透这 **4 段核心源码**：

#### 1. 房间内按 EventLoop 分片的数据结构（L70-92）
```java
private static final class Room {
    final Map<Channel, Shard> members = new HashMap<>();       // 查某个连接属于哪个分片
    final Map<EventLoop, Shard> shards = new LinkedHashMap<>();// 核心：按 EventLoop 分片！
    final List<Pending> pending = new ArrayList<>();           // 待刷盘的弹幕批次
    int bytes = ENVELOPE_BYTES;                                // 当前批次字节数（预留 {"type":5,"data":[ ]}）
    long generation;                                           // 批次代际号，防过期定时器误刷
    ScheduledFuture<?> timer;                                  // 100ms 批量刷盘定时器
    ScheduledFuture<?> onlineTimer;                            // 1000ms 在线人数防抖定时器
}
private static final class Shard {
    final EventLoop loop;
    final Set<Channel> channels = new LinkedHashSet<>(); // 铁律：只由 this.loop 线程读写，零锁竞争！
    int viewers;                                         // 受 room 锁保护的调度计数
}
```
想象房间里有 1,000 名观众，机器是 8 核（`workerGroup` 有 16 个 EventLoop）：
- 1,000 个连接均匀分布在 16 个 `Shard` 里，每个 `Shard` 约 62 个连接；
- `flush(room)` 时，主逻辑只需向这 16 个 `EventLoop` 各提交 **1 个 `Runnable`**（`shard.loop.execute(() -> shard.write(payload, batch))`）；
- 随后 16 个 I/O 线程**并行、无锁**遍历各自名下的 62 个 Channel 写出数据！相比传统 `ChannelGroup` 在单个线程里循环 1,000 次跨线程投递，性能与锁开销天差地别！

#### 2. 引用计数零拷贝写出（L94-109）
```java
void write(byte[] payload, Broadcast batch) {
    // Unpooled.wrappedBuffer 零拷贝包装 byte[]，初始 refCnt = 1
    var frame = new TextWebSocketFrame(Unpooled.wrappedBuffer(payload));
    var completion = batch == null ? null : new ShardWrite(batch);
    try {
        for (Channel channel : channels) {
            if (completion == null) {
                // 在线人数广播不关心写回调，用 voidPromise() 省掉 ChannelPromise 对象分配！
                channel.writeAndFlush(frame.retainedDuplicate(), channel.voidPromise());
            } else {
                // 每写一个连接 retainedDuplicate() 让 refCnt + 1，写完 Netty 自动 release 减 1
                completion.write(channel, frame);
            }
        }
    } finally {
        frame.release(); // 释放本方法的初始引用 (refCnt - 1)，全部写出后 refCnt 归 0 回收
        if (completion != null) completion.finish();
    }
}
```
> **面试杀手锏**：`channel.voidPromise()` 和 `frame.retainedDuplicate()` + `finally frame.release()` 都是 Netty 高性能调优的经典写法——既省 GC 对象分配，又确保异常中断时绝不发生 `ByteBuf` 内存泄漏！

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
                // 关键校验：只有代际号没变才刷，防止上一轮刚过期的定时器误刷下一轮新批次！
                if (!room.disposed && room.generation == generation) flush(room);
            }
        }, limits.windowMs(), TimeUnit.MILLISECONDS);
    }
}
```
**为什么必须有 `generation`？** 设想：第 1 批在 `t=0ms` 注册了 `100ms` 定时器（`gen=1`）；在 `t=99.9ms` 时定时器刚好到期触发，准备抢 `synchronized(room)` 锁；同一微秒第 50 条弹幕到达抢先拿到锁调了 `flush(room)`（`discard` 把 `gen` 递增到 `2` 并取消定时器，但 `cancel(false)` 拦不住已在等锁的线程！）；紧接着第 51 条弹幕到达放进 `pending`；此时之前卡在锁外的旧定时任务终于拿到锁——**如果没有 `room.generation == generation` 校验，它就会立刻把刚进来 1 条的新批次误刷出去！**

#### 4. 在线人数节流（L358-366）与慢连接可观测（L125-138, L306-329）
- **在线人数防抖**：`scheduleOnline()` 保证即便 1 秒内涌入 500 人进房，房间内也只会在 1000ms 后广播 **1 次** `{"type":1,"data":N}`，防止进房风暴把带宽打满。
- **慢连接监控**：`ShardWrite.write()` 检查 `if (!channel.isWritable()) blocked++;`，等所有分片写完后 `Broadcast.complete()` 统计 10 段细粒度耗时（`ws_queue_ms`、`auth_ms`、`video_ms`、`mq_ms`、`batch_wait_ms`、`broadcast_write_ms` 等），超阈值输出 `danmaku_slow` 结构化慢日志，直接定位瓶颈在哪一段！

---

## 3.4 压测拐点剖析与 4 大故障推演矩阵 `★★★`

### 历史压测数据的工程解读（[弹幕链路优化与压测记录.md](../echoframe-history/弹幕链路优化与压测记录.md#L19-L30)）
> 口径声明：该实验由作者于 2026-11-14 在单机（含当时未提交改动）运行，单房 1,000 连接、20 个发送端，发 30 秒停 10 秒核对，10 个接收端采样 P95。

| 尝试发送速率 | 30s 总数 | 理论下行扇出需求 | 实际落库/送达 | P95 延迟 | 断连/拒绝 | 瓶颈归因 |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 150 条/s | 4,500 | 15 万次/s | 全部送达与落库 | 207 ms | 0 | 批量合并效应最佳区 |
| **250 条/s** | **7,500** | **25 万次/s** | **全部送达与落库** | **420 ms** | **0** | P95 < 1s 下的最高实测档位 |
| 300 条/s | 9,000 | 30 万次/s | 全部送达与落库 | **4,016 ms** | 0 | 进入排队拐点（队列开始积压，但未触顶拒绝） |
| 400 条/s | 12,000 | 40 万次/s | 6,745 落库 / 669 万送达 | **10,797 ms** | 16 断连 / 115 次拒绝 | 触发有界队列与准入拒绝（Fail-Fast 保护进程不 OOM） |

### 4 大故障推演矩阵（L4 验收必备）
| 故障场景 | 代码如何反应 | 客户端可见现象 | 数据库状态 | 残留风险 / 改进思路 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Broker 已收消息但回调 4s 超时** | `RocketMQProducer` 4s `orTimeout` 触发 `failure != null` → `sendOutcome` 不调 `broadcast()`，回写错误提示 | 发送方看到“暂不可用”，**屏幕没广播** | **但消费者实际会消费并落库！** 刷新页面后弹幕会出现 | 典型异步最终一致边界：牺牲实时屏幕一致性换取“绝不假装未发送成功却乱广播”。 |
| **2. 单连接网络极差（慢连接）** | `ShardWrite` 记录 `nonWritable++`，但目前**仍会调用 `channel.writeAndFlush()`** | 慢连接写缓冲持续膨胀；同 Shard 其他高速连接仍正常写出，不阻塞其发送 | 不受影响 | 若慢连接持续不读，Netty 写缓冲有 OOM 风险。改进：`!channel.isWritable()` 时**对慢连接丢弃非关键弹幕帧**或连续超限主动断开重连！ |
| **3. 发送者刚发出弹幕就关闭网页** | `handlerRemoved` 调 `sends.close()` 清空 `pending`，但保留 `active` 中已发 MQ 的槽位 | 其他 999 个观众**依然按序收到该弹幕** | 正常落库 | 符合预期，不丢已提交弹幕。 |
| **4. 瞬时洪峰打满 `MAX_OUTSTANDING=1024`** | `DanmakuSendQueue.offer()` 返回 `REJECTED` → `mqAdmissionRejected++` | 立即回错误“弹幕发送过快，请稍后重试” | 不受冲击 | Fail-Fast 保住后端不雪崩；如需横向扩展多节点 Netty，房间广播需引入 **Redis Pub/Sub 或 RocketMQ 广播模式** 跨机转发！ |

---

## 3.5 EF-1 验收自测题（L2 → L4 必过关）
1. **[L2 线程切换]**：画出一条弹幕从进入 `:9101` 端口到广播给 1000 个观众的完整线程切换图，标出 `workerGroup`、`messageGroup`、`preparationPool`、`danmaku-room-flush` 各自干了什么。
2. **[L3 并发保序与零拷贝]**：
   - ① 如果用户连续发 M1、M2，M2 的 MQ 回调先返回，`DanmakuSendQueue` 怎么保证 M2 不会比 M1 先广播？
   - ② `RoomBatchBroadcaster` 的 `Shard` 为什么能做到无锁遍历 `channels`？`frame.retainedDuplicate()` 和 `finally frame.release()` 少写其中一个会出什么灾难？
   - ③ `room.generation` 解决了什么具体的并发定时竞态？
3. **[L4 故障与架构演进]**：
   - ① 当前 `RoomBatchBroadcaster` 是单机内存维护房间连接，如果未来业务增长到单机扛不住、需要部署 **3 台 Netty 集群**，怎么实现“连在机器 A 的用户发弹幕，连在机器 B 和 C 的同房间观众也能实时收到”？
   - ② 遇到慢连接导致 `channel.isWritable() == false` 时，当前代码只做了监控计数，你会怎么改造避免堆外内存被打爆？
