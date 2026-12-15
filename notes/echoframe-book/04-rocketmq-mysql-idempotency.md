# 第 4 篇（EF-2 · ★★★ 最高优先级王牌）：RocketMQ 异步削峰、按视频合并落库与窗口版本缓存

> **对应简历靶子**：EF-2 —— 异步削峰与幂等落库（P0 核心王牌，目标等级 **L4**）  
> **源码基线**：`EchoFrame` 远程基线 `c278e7e`（代码树 `694bf26`）  
> **为什么是核心王牌？** 这一章把 **RocketMQ 可靠投递/部分失败重试 + 并发攒批调度 + MySQL `READ_COMMITTED` / 排序行锁 / 墓碑表幂等 + 游标分页与版本化缓存** 四大高频面试考点串在了一条真实代码链路里。  
> **必看核心源码（共 7 个文件）**：  
> - [RocketMQProducer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L17-L41)  
> - [RocketMQConsumer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L31-L119)  
> - [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L26-L209)  
> - [BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L18-L133)  
> - [DeletedBullets.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/DeletedBullets.java#L10-L23)  
> - [BulletWindows.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L12-L34) & [BulletServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L38-L71)

---

## 4.1 架构演进对比：为什么不能“MQ 来一条写一条”？ `★★★`

| 环节 | 朴素写法（容易出什么故障） | EchoFrame 工程实现 | 解决的核心痛点 |
| :--- | :--- | :--- | :--- |
| **生产端发送** | 同步发送阻塞线程，或异步发送不设外层超时 | `asyncSend(3s)` + **`CompletableFuture.orTimeout(4s)`** | 不阻塞准备池；即使 MQ SDK 丢回调也不会导致准入配额长期泄漏 |
| **消费端入库** | 消费线程来 1 条直接 `INSERT` 1 条 | 批量拉取 50 条 → **`BulletWriteScheduler` 按 `videoId` 20ms 攒批** + **同视频单活跃写（`queue.writing=true`）** | 把多条独立写入合并为单次 JDBC `batchUpdate`（配合 `rewriteBatchedStatements=true`），单实例内消除同视频多线程行锁互抢 |
| **毒丸消息处理** | 批内 1 条坏数据导致整批异常并返回 `RECONSUME_LATER`（其余好数据跟着反复重放） | 捕获 `IllegalArgumentException / DataIntegrityViolationException` 后**自动逐条降级隔离**；消费者仅对失败个体调 **`sendMessageBack()`** 后再返回 `CONSUME_SUCCESS` | 好消息正常落库前进位点，坏消息精准进入重试队列，避免单条坏消息阻塞整批消费进度 |
| **MySQL 锁与幂等** | 默认 `REPEATABLE_READ` 批量插容易间隙锁冲突；只查 `bullet` 表判重会复活已删弹幕 | 显式 **`READ_COMMITTED`** + `TreeSet` 排序 `FOR UPDATE` + **`bullet` 已有行载荷比对** + **`deleted_bullet` SHA-256 墓碑防复活** | 降低并发间隙锁与交叉加锁死锁概率；拦截同一事件 ID 的重投重复写入与删除后重放复活 |
| **历史弹幕读取** | `SELECT * FROM bullet` 一次全返，或缓存每页游标撑爆 Redis | **60 秒桶 + `LIMIT 501` 游标分页** + **只缓首页（TTL 10m）** + **查库前后双校验 `bullet_revision`** | 避免深分页慢查询与无限 Key 攻击；避免查库期间版本变化导致的旧快照回填覆写 |

---

## 4.2 从异步投递到版本化读缓存的全链路图 `★★★`

```mermaid
flowchart TB
    subgraph Stage1["1. 生产端 (Netty preparationPool)"]
        P["RocketMQProducer.sendMessageAsync\nBroker 超时 3s + Future.orTimeout 4s\n仅 SendStatus.SEND_OK 算成功"]
    end

    subgraph Stage2["2. RocketMQ Broker (tianmu-topic)"]
        MainQ["正常消息队列"]
        RetryQ["%RETRY% 延迟重试队列"]
    end

    subgraph Stage3["3. 消费与按视频合并调度"]
        C["RocketMQConsumer (4消费线程)\n每次拉取最多50条 · pullInterval 200ms"]
        S["BulletWriteScheduler (4个 danmaku-writer 线程)\n原子准入(全局400 / 单视频200)\n按 videoId 分组 · 20ms 攒批 · queue.writing 单视频串行"]
        Fallback["毒丸降级隔离\n捕获数据异常 -> 逐条 persist(event)"]
    end

    subgraph Stage4["4. MySQL 事务落库 (READ_COMMITTED)"]
        L1["1. 批内按 bulletId 去重 + 指纹冲突检查"]
        L2["2. TreeSet 升序 SELECT video ... FOR UPDATE"]
        L3["3. 查 deleted_bullet 墓碑表 (同指纹静默跳过，异指纹抛冲突)"]
        L4["4. 查 bullet 已有行 (全字段一致静默跳过，不一致抛冲突)"]
        L5["5. JDBC batchUpdate 写入 pending + 递增 bullet_count & bullet_revision"]
    end

    subgraph Stage5["5. 60s 窗口读与版本化缓存 (BulletWindows)"]
        R1["读 video_stats.bullet_revision -> version"]
        R2{"是首页且 Redis 缓存\nversion 匹配？"}
        R3["走 idx_bullet_video_playback\nLIMIT 501 游标分页查库"]
        R4{"仍为首页 且 二次校验\nrevision(video)==version？"}
        R5["写入 Redis (TTL 10m)"]
    end

    P --> MainQ
    MainQ --> C
    C --> S
    S --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    S -.->|"IllegalArgument / DataIntegrity"| Fallback
    Fallback -.->|"仅失败项 sendMessageBack"| RetryQ
    C -.->|"队列满 / 30s超时 -> RECONSUME_LATER"| MainQ
    L5 -.->|"bullet_revision + 1"| R1
    R1 --> R2
    R2 -- "是" --> Hit["直接返回缓存 Page"]
    R2 -- "否" --> R3
    R3 --> R4
    R4 -- "是" --> R5
    R4 -- "否 (查库期间有写入)" --> Skip["放弃写缓存，仅返回最新查库结果"]
```

---

## 4.3 核心源码逐行深度拆解

### 4.3.1 `RocketMQProducer` & `RocketMQConsumer`：可靠性与精准部分重试 `★★★`

先看生产者 [RocketMQProducer.java:L22-40](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22-L40)：
```java
public CompletableFuture<Void> sendMessageAsync(String topic, String message) {
    var outcome = new CompletableFuture<Void>();
    try {
        rocketMQTemplate.asyncSend(topic, message, new SendCallback() {
            @Override public void onSuccess(SendResult result) {
                // 严格校验 SEND_OK，不把 FLUSH_DISK_TIMEOUT / SLAVE_NOT_AVAILABLE 当成功
                if (result != null && result.getSendStatus() == SendStatus.SEND_OK) outcome.complete(null);
                else outcome.completeExceptionally(new IllegalStateException("Broker did not confirm send"));
            }
            @Override public void onException(Throwable failure) { outcome.completeExceptionally(failure); }
        }, 3000);
    } catch (RuntimeException failure) { outcome.completeExceptionally(failure); }
    // 防御性兜底：即便底层 SDK 丢回调，4s 强制超时，防止 DanmakuSendQueue 准入配额长期不释放
    return outcome.orTimeout(4, TimeUnit.SECONDS);
}
```

再看消费者 [RocketMQConsumer.java:L40-93](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L40-L93)：
```java
// L40-46: 覆盖默认单条监听，注册原生并发批量监听器
consumer.setConsumeMessageBatchMaxSize(BulletIngestionService.MAX_BATCH_SIZE); // 50
consumer.setPullBatchSize(BulletIngestionService.MAX_BATCH_SIZE);              // 50
consumer.setConsumeThreadMin(4); consumer.setConsumeThreadMax(4);
consumer.setPullInterval(200);
consumer.registerMessageListener((MessageListenerConcurrently) (messages, context) -> consume(consumer, messages, context));

// L66-76: 提交给调度器，阻塞等结果（最多 30s），再按每条结果精准决策
var committed = writes.submit(events);
CompletableFuture.allOf(committed.toArray(CompletableFuture[]::new)).get(30, TimeUnit.SECONDS);
for (int i = 0; i < committed.size(); i++) {
    if (!committed.get(i).join()) failed.add(validMessages.get(i));
}
// 只有当所有失败个体都成功 sendMessageBack 送回延迟队列后，才返回 CONSUME_SUCCESS
for (var message : failed) {
    consumer.sendMessageBack(message, context.getDelayLevelWhenNextConsume(), context.getMessageQueue().getBrokerName());
}
return CONSUME_SUCCESS;
```
> [!IMPORTANT]
> **理解这一步为什么高级**：RocketMQ 批量消费时，如果 50 条里第 17 条 JSON 损坏或视频已删，直接返回 `RECONSUME_LATER` 会把全部 50 条打回重试；这里通过 `sendMessageBack` 只把 `failed` 里的坏消息送进重试队列，再对整批返回 `CONSUME_SUCCESS`。而且若 `sendMessageBack` 自身抛出 `Exception`（L89-92），立刻改返 `RECONSUME_LATER` 保留原批——以消费端可幂等处理的重复投递，换取更低的消息丢失风险。

---

### 4.3.2 `BulletWriteScheduler`：按视频 20ms 攒批、单视频串行与毒丸隔离 `★★★`

打开 [BulletWriteScheduler.java:L26-185](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L26-L185)，它是一个用 `synchronized + wait/notifyAll` 手写的**多视频公平批处理调度器**：

```java
// L27-31 核心容量参数
private static final int WORKERS = 4;               // 4 个 danmaku-writer 写线程
private static final int MAX_BATCH = 50;            // 单批最大 50 条
private static final int MAX_PER_VIDEO = 200;       // 单视频在途上限 (4 * 50)
private static final int MAX_OUTSTANDING = 400;     // 全局在途上限 (8 * 50)
private static final long MERGE_NANOS = TimeUnit.MILLISECONDS.toNanos(20); // 20ms 合并窗口
```

**精妙的 3 段协作逻辑**：
1. **原子准入（`submit()`, L60-82）**：收到一批 `events` 后，先校验全局余量 `MAX_OUTSTANDING - outstanding` 和每个视频的 `MAX_PER_VIDEO - existing`——**全放得下才入队，放不下整批直接抛 `RejectedExecutionException`**（消费者捕获后返回 `RECONSUME_LATER` 反压，避免堆内存无界增长）。
2. **20ms 攒批 + 单视频串行写 + 公平轮转（`take()` & `release()`, L84-107, L177-184）**：
   - `take()` 遍历 `LinkedHashMap<Long, VideoQueue> videos`：
     - **核心减锁句（L90）**：`if (queue.writing || queue.pending.isEmpty()) continue;` — 只要该视频正在被某个 writer 线程写 MySQL，同进程内其他 3 个 writer 线程就跳过该视频去写别的视频。这样**单实例内 4 个线程可并行写 4 个不同视频，对同一个热门视频则串行落库**，显著降低 InnoDB 行锁争抢（注意：如果未来多实例部署消费者，跨进程并发仍由数据库 `video` 行 `FOR UPDATE` 协调）。
     - **精准攒批唤醒（L91-95, L104）**：若某视频积攒不足 50 条且队头等待未满 20ms，取所有待攒批视频里最小的 `remaining` 时间，执行 `TimeUnit.NANOSECONDS.timedWait(this, waitNanos)`，既不空转 CPU，又将攒批等待控在 20ms 左右。
     - **公平防饿死（L178-182）**：`release()` 时先 `videos.remove(videoId)`，若还有剩余 `pending`，再 `videos.put(videoId, queue)` 插回 `LinkedHashMap` 尾部，防止单个爆款视频长期占着头部位置饿死冷门视频。
3. **毒丸消息逐条降级隔离（`write()`, L128-156）**：
   - 优先整批调用 `ingestion.persistBatch(events)`，全成功返回 50 个 `true`；
   - 一旦捕获 `IllegalArgumentException | DataIntegrityViolationException`（说明批里有坏消息，整批事务已被 Spring 回滚），在仍持有 `queue.writing = true` 期间，立刻进入 L141-151 **逐条调用 `ingestion.persist(event)`**，给每条独立打标 `true/false`；
   - 若捕获的是其他 `RuntimeException`（如 MySQL 断连、锁等待超时），没必要逐条重试加剧数据库压力，直接整批返回 `false` 交给 MQ 延迟重试。

---

### 4.3.3 `BulletIngestionService` & `DeletedBullets`：6 道防线与墓碑防复活 `★★★`

打开 [BulletIngestionService.java:L28-132](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L132) 和 [DeletedBullets.java:L10-22](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/DeletedBullets.java#L10-L22)。

#### 为什么显式指定 `Isolation.READ_COMMITTED`（L28, L31）而不是用 MySQL 默认的 `REPEATABLE_READ`？
> [!IMPORTANT]
> **大厂 MySQL 高频考点**：
> - 在 InnoDB 默认的 `RR` 隔离级别下，事务中执行范围扫描、`IN (...)` 当前读、或者唯一键冲突检查时，InnoDB 会加 **Gap Lock（间隙锁）与 Next-Key Lock** 来防幻读——两个并发事务往相邻间隙批量 `INSERT` 弹幕，或与删除弹幕并发交叉时，更容易因间隙锁互等触发死锁；
> - 显式使用 **`READ_COMMITTED`** 后，InnoDB 关闭间隙锁（仅保留记录行锁），并发吞吐更高、间隙锁冲突骤降；而弹幕写入与删弹幕之间的并发协调，则由本方法显式获取的 **`SELECT video_id FROM video WHERE video_id=? AND is_delete=0 FOR UPDATE`** 串行化。

#### 落库 6 道严格防线逐行解析
1. **防线 1 — 批内去重与冲突检测（L40-45）**：用 `TreeMap<Long, SendBulletRequest>` 按 `bulletId` 去重；若同批里出现相同 `bulletId` 但指纹不同，立刻抛冲突异常。
2. **防线 2 — 按 `videoId` 升序加排他锁（L47-56）**：用 `TreeSet<Long>` 自动升序排序后逐个执行 `SELECT video_id FROM video WHERE video_id=? AND is_delete=0 FOR UPDATE`。注意 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86) 删除弹幕时也抢这把锁，**按相同顺序加锁可降低并发死锁概率**（严谨口径：降低风险，不承诺绝对无死锁）。
3. **防线 3 — 墓碑表防“删后复活”（L59-61, L71-72）**：
   - 删除弹幕时（[CreatorWorkspace.java:L92-97](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L92-L97)）先计算指纹 `DeletedBullets.fingerprint(video, sender, content, color, playbackTime)`（各字段 Base64 + `Double.toHexString` 拼接后算 64 位 SHA-256），写入 `deleted_bullet`，**不保留被删违规文本本身**（合规隐私设计），再删 `bullet` 并递增 `bullet_revision`。
   - MQ 重试把这条已删弹幕重新投递过来时，L71 查 `deleted_bullet` 命中：
     - **指纹相同** → 确认为同一被删事件的迟到重投，**`continue` 静默跳过**，避免已删弹幕复活；
     - **指纹不同** → 说明有人用同一个 `bullet_id` 伪造了不同载荷，抛 `conflict()` 拒绝。
4. **防线 4 — `bullet` 已有行幂等比对（L62-64, L76-84）**：若数据库已存在同 `bullet_id` 行，逐字段比对 `video_id/user_id/content/color/playback_time`——全一致说明是正常 MQ 重试，**`continue` 静默跳过**；任一字段不同抛冲突。
5. **防线 5 — 全员幂等时提前返回（L87）**：`if (pending.isEmpty()) return;` — 若整批全是重复消息，直接返回，**不误增 `bullet_count` 和 `bullet_revision`**。
6. **防线 6 — 批量写入 + 递增缓存版本号（L88-113）**：
   - `db.batchUpdate(sql, args)` 配合 `rewriteBatchedStatements=true` 批量落盘（并由双检锁 `timestampType()` L115-126 自动兼容 `datetime`/`timestamp` 列类型）；
   - `INSERT INTO video_stats ... ON DUPLICATE KEY UPDATE video_id=video_id` 兜底统计行存在；
   - `UPDATE video_stats SET bullet_count = COALESCE(bullet_count,0)+?, bullet_revision = bullet_revision + 1 WHERE video_id = ?`。

---

### 4.3.4 `BulletWindows`：60s 游标分页与“双校验版本号”缓存 `★★★`

打开 [BulletWindows.java:L16-34](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16-L34)（仅 34 行，每一行都是面试精华）：

```java
public Page read(long video, int bucket, double afterTime, long afterId) {
    double start = bucket * 60d, end = start + 60; // 按每 60 秒切一个播放窗口桶
    videos.requirePublished(video);
    long version = revision(video);                // 1. 读库前先拿当前 bullet_revision
    String key = "video:" + video + ":bullets:window:" + bucket;
    boolean first = afterTime == start && afterId == 0; // 只认窗口第一页

    if (first) try {
        String raw = redis.opsForValue().get(key);
        if (raw != null) {
            var cached = json.readValue(raw, Page.class);
            if (cached.version() == version) return cached; // 版本一致直接命中返回
        }
    } catch (Exception unavailable) { /* Redis 挂了静默降级读 MySQL */ }

    // 2. Keyset 游标分页（走联合索引 idx_bullet_video_playback），取 501 条判断 hasMore
    var rows = db.query(
        "SELECT bullet_id,user_id,content,playback_time FROM bullet "
      + "WHERE video_id=? AND playback_time>=? AND playback_time<? "
      + "AND (playback_time>? OR (playback_time=? AND bullet_id>?)) "
      + "ORDER BY playback_time,bullet_id LIMIT 501", ...);

    boolean more = rows.size() > 500;
    var items = List.copyOf(rows.subList(0, Math.min(500, rows.size())));
    var page = new Page(items, more, ..., version);

    // 3. 防竞态回填：只缓存第一页 + 回填前二次核对 revision(video) == version
    if (first && revision(video) == version) try {
        redis.opsForValue().set(key, json.writeValueAsString(page), Duration.ofMinutes(10));
    } catch (Exception unavailable) { /* 写缓存失败不影响返回 DB 数据 */ }
    return page;
}
```

#### 细品这 34 行代码里的 4 个大厂级设计：
1. **为什么不用 `OFFSET` 分页？** `LIMIT 500 OFFSET 5000` 会扫描前 5500 行再丢弃前 5000 行；Keyset 游标条件 `(playback_time > ? OR (playback_time = ? AND bullet_id > ?))` 每次都从 B+ 树精确定位起点，扫描行数受限于 ≤ 501。
2. **为什么多查 1 条（`LIMIT 501`）？** 省去昂贵的 `SELECT COUNT(*)`，拿到 501 条即知 `hasMore = true`，返回前 500 条并以第 500 条的 `(playbackTime, bulletId)` 作下一页游标。
3. **为什么只缓存第一页？** 防止客户端传入无穷多种 `(afterTime, afterId)` 游标在 Redis 中制造无限 Key 撑爆内存；而绝大多数视频单 60s 窗口弹幕数本就不超过 500 条，缓首页即可覆盖主要读取流量。
4. **为什么回填 Redis 前必须再查一次 `revision(video) == version`？**  
   设想：线程 A 拿到 `version=10` 去查 MySQL；查询中途消费者落库新弹幕把 `bullet_revision` 推进到 `11`；如果线程 A 不做二次校验，把 `version=10` 的旧页写回 Redis，会覆盖掉其他线程刚刚写入的 `version=11` 缓存，引发反复穿透抖动。二次校验直接跳过写旧缓存，仅返回本次结果给当前调用方。

---

## 4.4 必看边界区分与 EF-2 故障推演矩阵 `★★★`

> [!WARNING]
> **切记区分两个极易混淆的幂等范围（对照 [notes/engineering-review.md](../engineering-review.md#L8)）**：
> - **同一消息重投幂等（当前源码已覆盖）**：同一条弹幕在 [WebSocketHandler.java:L168](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L168) 只生成了 **1 个雪花 `bulletId`**；此后无论 MQ 重试多少次、或删弹幕后延迟重放，因 `bulletId` 不变，都能被 `BulletIngestionService` + `deleted_bullet` 幂等识别。
> - **客户端重新发起请求幂等（当前源码未覆盖！）**：如果客户端发完一条弹幕，在收到服务端确认前网络抖动，**客户端重新发起了一次相同文本请求**，服务端会再次执行 `WebSocketHandler:L168` 生成一个**新的雪花 `bulletId`**，会被当作两条独立弹幕写入！若需支持客户端重试幂等，必须额外引入 `(user_id, client_request_id)` 唯一约束与载荷比对（参见 `notes/engineering-review.md` 独立设计题）。

### EF-2 核心故障推演矩阵（L4 验收必备）

| 故障场景 | 触发位置与代码反应 | 客户端/广播可见状态 | 数据库持久状态 | 重试动作与残留风险 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Broker 已收消息但回调 4s 超时** | `RocketMQProducer:L39` `orTimeout(4s)` 触发失败回调 → 不广播 | 发送方收到错误提示，房间未实时广播 | 消费者仍会拉取并落库，刷新页面后弹幕可见 | 广播与落库解耦带来的短时视图差异；若客户端重试则会生成新 `bulletId` 造成重复落库。 |
| **2. DB 事务已提交，但消费端 ACK 失败或进程宕机** | `BulletIngestionService` 已 `COMMIT`，但 `RocketMQConsumer` 未能将 `CONSUME_SUCCESS` 送达 Broker | 房间此前已实时广播 | 弹幕已在 `bullet` 表落库，`bullet_count` 与 `bullet_revision` 已递增 | Broker 重投同一批消息 → `BulletIngestionService` L76-84 逐字段比对命中已有行后 `continue`，L87 `pending.isEmpty()` 直接返回，不重复插入、不重复加计数。 |
| **3. 50 条批次里第 10 条引用已删视频（毒丸）** | `persistBatch()` L73 抛 `IllegalArgumentException` → 整批回滚 → `BulletWriteScheduler` L138-151 逐条降级 `persist()` | 好弹幕正常可见，坏弹幕无法持久化 | 49 条好弹幕各自提交成功，第 10 条返回 `false` | `RocketMQConsumer` L73-75 仅对第 10 条调 `sendMessageBack` 进重试队列，整批返 `CONSUME_SUCCESS`；若 `sendMessageBack` 自身失败则返 `RECONSUME_LATER` 重放全批（靠幂等兜底）。 |
| **4. 弹幕落库后被删，随后收到迟到的 MQ 重投** | `CreatorWorkspace:L92-97` 删除时写 `deleted_bullet(bullet_id, payload_hash)` 并删 `bullet` | 已删弹幕从历史窗口消失 | 仅存 SHA-256 指纹，不保留被删原文 | 重投到达 `BulletIngestionService` L71-72：同指纹静默 `continue` 跳过（不复活）；异指纹抛 `conflict()` 拦截伪造。 |
| **5. `BulletWindows` 查库中途 `bullet_revision` 递增** | `read()` L20 拿 `version=10`，查库期间新弹幕把版本推到 `11` | 当次返回查库所得结果 | 数据库已更新至版本 `11` | L30 二次校验 `revision(video)==version` 不通过 → 放弃写 Redis，避免旧快照覆盖新版本缓存；下次请求按版本 `11` 回源刷新。 |
| **6. 写队列满（400/200）或 30s 等待超时** | `BulletWriteScheduler.submit()` 抛 `RejectedExecutionException` 或 `Consumer` L67 超时 | 实时广播不受直接阻塞 | 数据库避免被瞬时打垮 | `RocketMQConsumer` L77-82 递增指标并返回 `RECONSUME_LATER`，消息留在 Broker 等待退避重试。 |

---

## 4.5 面试 60 秒口述稿

> **场景：面试官问“高并发弹幕落库怎么抗住写入压力，又怎么保证 RocketMQ 重复消费和删除重放不出错？”**
>
> “弹幕写库和实时广播通过 RocketMQ 解耦。生产端 `RocketMQProducer` 异步发送设 3 秒 Broker 超时外加 4 秒 `CompletableFuture.orTimeout`，严格以 `SEND_OK` 为成功条件并防 SDK 丢回调泄漏配额。  
> 消费端不是来一条插一条：`RocketMQConsumer` 4 线程每次批拉 50 条交给 `BulletWriteScheduler`，调度器用有界容量（全局 400、单视频 200）做反压，按 `videoId` 分组攒批 20ms，并用 `queue.writing` 让同进程内同一视频串行落库、不同视频并行写；批写遇到数据异常自动逐条降级隔离毒丸，消费者只把失败个体 `sendMessageBack` 送进重试队列，其余正常 `CONSUME_SUCCESS`。  
> 落库事务 `BulletIngestionService` 显式用 `READ_COMMITTED` 避开 RR 间隙锁，按 `videoId` 升序对 `video` 行加 `FOR UPDATE` 降低死锁风险；幂等上结合 `bullet` 已有行全字段比对和 `deleted_bullet` 的 SHA-256 墓碑表，拦截同消息重投和删后重放复活，最后用 `rewriteBatchedStatements=true` 批量插入并递增 `bullet_revision`。读取历史弹幕走 60 秒窗口 `LIMIT 501` 游标分页，仅缓首页并在回填 Redis 前二次校验 `bullet_revision` 防旧快照覆盖。不过我也明确区分了边界：这套去重依赖服务端生成的 `bulletId`，覆盖的是 MQ 同消息重投，如果客户端超时重新发起新请求会生成新 ID，客户端重试幂等需要额外引入请求 ID 唯一约束。”

---

## 4.6 不能过度承诺的边界

1. **去重边界**：当前幂等只覆盖**同一事件 ID 的 MQ 重投与删后重放**，**不覆盖客户端重新发起请求的重试幂等**（[notes/engineering-review.md](../engineering-review.md#L8)）。
2. **锁与死锁边界**：`TreeSet` 按 `videoId` 升序加 `FOR UPDATE` + `READ_COMMITTED` 可**降低死锁概率**，但跨接口的锁顺序仍需整体审视，**不能承诺“绝对无死锁”**。
3. **单视频串行写的作用域**：`BulletWriteScheduler` 的 `queue.writing` 仅在**单 JVM 进程内**串行化同视频写入；多实例部署消费者时，跨实例同视频并发仍依赖 MySQL `video` 行 `FOR UPDATE` 协调。
4. **缓存与统计一致性**：`BulletWindows` 仅缓存每个 60 秒桶的第 1 页（TTL 10 分钟），且当 Redis 不可用时会静默降级直查 MySQL；此外未开启 `video_stats` 预创建时，首次写弹幕依赖 `ON DUPLICATE KEY UPDATE` 兜底。

---

## 4.7 EF-2 分层验收题（先脱稿作答，再展开核对）

1. **[L2 链路追踪]**：区分弹幕链路中的 4 个独立确认点：**① MQ 发送确认（`SEND_OK`）→ ② 房间广播写出 → ③ MySQL 事务提交 → ④ RocketMQ 消费确认（`CONSUME_SUCCESS`）**。它们分别发生在哪个类、哪个线程？
2. **[L3 故障推演]**：
   - 场景 1：50 条弹幕的批次里第 10 条引用了一个刚被删除的视频，从 `BulletWriteScheduler.write()` 到 `RocketMQConsumer.consume()` 完整会发生什么？另外 49 条好弹幕会丢或被重复投递吗？
   - 场景 2：一条弹幕刚落库就被创作者删了，3 秒后因消费 ACK 失败 MQ 重投了同一条消息，画出从删弹幕写墓碑到重投拦截的完整过程；为什么墓碑表要存 `payload_hash` 而不只存 `bullet_id`？
3. **[L4 深度思考]**：
   - 追问 1：为什么 `BulletIngestionService` 显式选 `READ_COMMITTED` 而不是 MySQL 默认的 `REPEATABLE_READ`？请从 InnoDB 间隙锁机制解释；同时说明为什么不能因为按 `videoId` 排序加锁就宣称“绝对无死锁”？
   - 追问 2：如果 `BulletWindows.read()` 在 `revision=10` 时查库，中途版本升为 `11`，它会怎么处理？如果系统未来要支持 1 个热门 60s 窗口有 2000 条弹幕、且第 2~4 页也很热，你会怎么安全地扩展分页缓存而不被无限游标打爆 Redis？

<details>
<summary>点击展开参考答案</summary>

1. **L2 参考要点**：
   - ① **`SEND_OK` 确认**：`RocketMQProducer.sendMessageAsync()`（L27），在 RocketMQ 异步客户端回调线程触发 `SendCallback.onSuccess`，通过 `whenComplete` 切回 `messageGroup`（`ctx.executor()`）。
   - ② **房间广播写出**：`RoomBatchBroadcaster.Shard.write()`（L94-109），由每个观众连接所属的 `workerGroup` EventLoop 线程完成 `writeAndFlush`。
   - ③ **MySQL 事务提交**：`BulletIngestionService.persistBatch()`（L31-36），运行在 `BulletWriteScheduler` 的 4 个 `danmaku-writer-*` 守护线程中。
   - ④ **`CONSUME_SUCCESS` 确认**：`RocketMQConsumer.consume()`（L76），运行在 RocketMQ 消费线程池（4 线程）中，且必须等待 `CompletableFuture.allOf` 全部完成并把失败项全部 `sendMessageBack` 后才返回。
2. **L3 参考要点**：
   - **场景 1（毒丸隔离）**：`persistBatch()` 在 L73 发现第 10 条视频不可用抛 `IllegalArgumentException`，Spring 回滚整批事务。`BulletWriteScheduler.write()` L138 捕获异常后保持 `queue.writing=true`，逐条调用 `persist(event)`：49 条好弹幕逐个事务提交成功并返回 `true`，第 10 条失败返回 `false`。回到 `RocketMQConsumer.consume()` L68-76，仅把第 10 条加入 `failed` 调 `sendMessageBack` 送进 `%RETRY%` 重试队列，然后返回 `CONSUME_SUCCESS`。另外 49 条不会丢失也不会被重投（除非 `sendMessageBack` 本身抛异常回退 `RECONSUME_LATER`，即便重放也会被幂等跳过）。
   - **场景 2（墓碑拦截）**：删弹幕时 `CreatorWorkspace.deleteFeedback()` L86 先对 `video` 行加 `FOR UPDATE`，L92-97 计算 `DeletedBullets.fingerprint(...)` 写入 `deleted_bullet`，删除 `bullet` 并更新 `bullet_count` 与 `bullet_revision + 1`。3 秒后重投消息进入 `BulletIngestionService`，同样先锁 `video` 行，L59-61 批量查 `deleted_bullet` 命中，L71-72 核对指纹一致后 `continue` 静默跳过，不插入也不递增统计。存 `payload_hash` 的原因：① 防同 ID 伪造篡改（若有人复用已删 `bullet_id` 塞入不同载荷，指纹不匹配直接抛冲突）；② 合规与隐私（不保留被删违规弹幕原文）。
3. **L4 参考要点**：
   - **追问 1**：`RR` 隔离级别下当前读、范围查询与唯一键冲突检查会产生 Gap Lock / Next-Key Lock 锁住索引间隙，高并发批量写与删除交错时易互相等待对方间隙锁导致死锁；`RC` 关闭间隙锁仅加记录锁，降低锁冲突。之所以不能承诺“绝对无死锁”，是因为系统内还存在其他业务事务（如稿件编辑、评论删改、统计更新等），若跨接口存在不同的加锁资源顺序或二级索引回表锁顺序交叉，理论上仍可能发生死锁，故应表述为“显著降低死锁风险”。
   - **追问 2**：L30 二次校验 `revision(video) == version`（`11 != 10`）失败，跳过 `redis.set` 避免旧页覆盖新缓存，直接把本次查库页返回。若未来热点窗口第 2~4 页也很热，不能直接把任意客户端游标 `(afterTime, afterId)` 当 Redis Key；可以改为**服务端定长页号切分（如按固定块 0~499、500~999 或按 15 秒更细时间桶 `bucket15s` 拆分）**，并设置最大缓存页数上限（如只缓前 4 页）+ 版本校验，既提升命中率又严格锁死 Redis Key 空间上界。

</details>
