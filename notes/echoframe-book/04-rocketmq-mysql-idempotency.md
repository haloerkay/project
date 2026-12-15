# 第 4 篇（EF-2 · ★★★ 最高优先级王牌）：RocketMQ 异步削峰、按视频合并落库与窗口版本缓存

> **对应简历靶子**：EF-2 —— 异步削峰与幂等落库（P0 核心王牌，目标等级 **L4**）  
> **为什么是核心王牌？** 这一章把 **RocketMQ 可靠投递/部分失败重试 + 并发攒批调度 + MySQL `READ_COMMITTED` / 排序行锁 / 墓碑表幂等 + 游标分页与版本化缓存** 四大高频面试考点无缝串在了一条真实代码链路里！  
> **必看核心源码（共 6 个文件）**：  
> - [RocketMQProducer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java)（L17–41）  
> - [RocketMQConsumer.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java)（L31–119）  
> - [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java)（L26–209）  
> - [BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java)（L18–133）  
> - [DeletedBullets.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/DeletedBullets.java)（L10–23）  
> - [BulletWindows.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java)（L12–34） & [BulletServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java)（L38–71）

---

## 4.1 架构演进对比：为什么不能“MQ 来一条写一条”？ `★★★`

| 环节 | 朴素写法（会出什么灾难） | EchoFrame 工程实现 | 解决的核心痛点 |
| :--- | :--- | :--- | :--- |
| **生产端发送** | 同步发送阻塞线程，或异步发送不设外层超时 | `asyncSend(3s)` + **`CompletableFuture.orTimeout(4s)`** | 不阻塞准备池；即使 MQ SDK 丢回调也不会永久泄漏准入配额 |
| **消费端入库** | 消费线程来 1 条直接 `INSERT` 1 条 | 批量拉取 50 条 → **`BulletWriteScheduler` 按 `videoId` 20ms 攒批** + **同视频单活跃写（`queue.writing=true`）** | 把 50 次独立事务合并为 1 次 JDBC `batchUpdate`（配合 `rewriteBatchedStatements=true`），彻底消除同视频多消费线程的行锁互抢 |
| **毒丸消息处理** | 批内 1 条坏数据导致整批异常并返回 `RECONSUME_LATER`（49 条好数据跟着无限重放） | 捕获 `IllegalArgumentException / DataIntegrityViolationException` 后**自动逐条降级隔离**；消费者仅对失败个体调 **`sendMessageBack()`** 后再返回 `CONSUME_SUCCESS` | 好消息正常落库前进位点，坏消息精准进重试/死信队列，绝不堵塞管道 |
| **MySQL 锁与幂等** | 默认 `REPEATABLE_READ` 批量插容易间隙锁死锁；只查 `bullet` 表判重会复活已删弹幕 | 显式 **`READ_COMMITTED`** + `TreeSet` 排序 `FOR UPDATE` + **`bullet` 已有行载荷比对** + **`deleted_bullet` SHA-256 墓碑防复活** | 极大降低死锁风险；彻底杜绝 MQ 重复投递导致的重复写入与违规弹幕复活 |
| **历史弹幕读取** | `SELECT * FROM bullet` 一次全返，或缓存每页游标打爆 Redis | **60 秒桶 + `LIMIT 501` 游标分页** + **只缓首页（TTL 10m）** + **查库前后双校验 `bullet_revision`** | 防止深分页慢查询与无限 Key 攻击；杜绝查库期间有新弹幕写入导致的脏缓存覆写 |

---

## 4.2 从异步投递到版本化读缓存的全链路图 `★★★`

```mermaid
flowchart TB
    subgraph Stage1["① 生产端 (Netty preparationPool)"]
        P["RocketMQProducer.sendMessageAsync\nBroker 超时 3s + Future.orTimeout 4s\n仅 SendStatus.SEND_OK 算成功"]
    end

    subgraph Stage2["② RocketMQ Broker (tianmu-topic)"]
        MainQ["正常消息队列"]
        RetryQ["%RETRY% 延迟重试队列"]
    end

    subgraph Stage3["③ 消费与按视频合并调度"]
        C["RocketMQConsumer (4消费线程)\n每次拉取最多50条 · pullInterval 200ms"]
        S["BulletWriteScheduler (4个 danmaku-writer 线程)\n原子准入(全局400 / 单视频200)\n按 videoId 分组 · 20ms 攒批 · queue.writing 单视频串行"]
        Fallback["毒丸降级隔离\n捕获数据异常 → 逐条 persist(event)"]
    end

    subgraph Stage4["④ MySQL 事务落库 (READ_COMMITTED)"]
        L1["1. 批内按 bulletId 去重 + 指纹冲突检查"]
        L2["2. TreeSet 升序 SELECT video ... FOR UPDATE"]
        L3["3. 查 deleted_bullet 墓碑表 (同指纹静默跳过，异指纹抛冲突)"]
        L4["4. 查 bullet 已有行 (全字段一致静默跳过，不一致抛冲突)"]
        L5["5. JDBC batchUpdate 写入 pending + 递增 bullet_count & bullet_revision"]
    end

    subgraph Stage5["⑤ 60s 窗口读与版本化缓存 (BulletWindows)"]
        R1["读 video_stats.bullet_revision → version"]
        R2{"是首页且 Redis 缓存\nversion 匹配？"}
        R3["走 idx_bullet_video_playback\nLIMIT 501 游标分页查库"]
        R4{"仍为首页 且 二次校验\nrevision(video)==version？"}
        R5["写入 Redis (TTL 10m)"]
    end

    P --> MainQ --> C --> S
    S --> L1 --> L2 --> L3 --> L4 --> L5
    S -. "IllegalArgument / DataIntegrity" .-> Fallback -. "仅失败项 sendMessageBack" .-> RetryQ
    C -. "队列满 / 30s超时 → RECONSUME_LATER" .-> MainQ
    L5 -. "bullet_revision + 1" .-> R1
    R1 --> R2
    R2 -- "是" --> Hit["直接返回缓存 Page"]
    R2 -- "否" --> R3 --> R4
    R4 -- "是" --> R5
    R4 -- "否 (查库期间有写入!)" --> Skip["放弃写缓存，仅返回最新查库结果"]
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
    // 防御性兜底：即便底层 SDK 丢回调，4s 强制超时，保证 DanmakuSendQueue 准入配额绝不永久泄漏！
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

// L66-76: 提交给调度器，阻塞等结果（最多 30s），再按每条结果精准决策！
var committed = writes.submit(events);
CompletableFuture.allOf(committed.toArray(CompletableFuture[]::new)).get(30, TimeUnit.SECONDS);
for (int i = 0; i < committed.size(); i++) {
    if (!committed.get(i).join()) failed.add(validMessages.get(i));
}
// 只有当所有失败个体都成功 sendMessageBack 送回延迟队列后，才返回 CONSUME_SUCCESS！
for (var message : failed) {
    consumer.sendMessageBack(message, context.getDelayLevelWhenNextConsume(), context.getMessageQueue().getBrokerName());
}
return CONSUME_SUCCESS;
```
> [!IMPORTANT]
> **理解这一步为什么高级**：RocketMQ 批量消费时，如果 50 条里第 17 条 JSON 损坏或视频已删，直接返回 `RECONSUME_LATER` 会把全部 50 条打回重试；而这里通过 `sendMessageBack` 只把 `failed` 里的坏消息送进重试队列，再对整批返回 `CONSUME_SUCCESS`。而且如果 `sendMessageBack` 自身因网络异常抛出 `Exception`（L89-92），立刻改返 `RECONSUME_LATER` 保留原批，**宁可重复消费（有幂等兜底），也绝不丢消息**！

---

### 4.3.2 `BulletWriteScheduler`：按视频 20ms 攒批、单视频串行与毒丸隔离 `★★★`

打开 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L26-L185)，它本质上是一个用 `synchronized + wait/notifyAll` 手写的**多视频公平批处理调度器**：

```java
// L27-31 核心容量参数
private static final int WORKERS = 4;               // 4 个 danmaku-writer 写线程
private static final int MAX_BATCH = 50;            // 单批最大 50 条
private static final int MAX_PER_VIDEO = 200;       // 单视频在途上限 (4 * 50)
private static final int MAX_OUTSTANDING = 400;     // 全局在途上限 (8 * 50)
private static final long MERGE_NANOS = TimeUnit.MILLISECONDS.toNanos(20); // 20ms 合并窗口
```

**精妙的 3 段协作逻辑**：
1. **原子准入（`submit()`, L60-82）**：收到一批 `events` 后，先检查总容量 `MAX_OUTSTANDING - outstanding` 和每个涉及视频的 `MAX_PER_VIDEO - existing`——**全放得下才入队，放不下整批直接抛 `RejectedExecutionException`**（消费者捕获后返回 `RECONSUME_LATER` 做背压，绝不把堆内存撑爆）。
2. **20ms 攒批 + 单视频串行写 + 公平轮转（`take()` & `release()`, L84-107, L177-184）**：
   - `take()` 遍历 `LinkedHashMap<Long, VideoQueue> videos`：
     - **核心防锁冲突句（L90）**：`if (queue.writing || queue.pending.isEmpty()) continue;` — 只要该视频正在被某个 writer 线程写 MySQL，其他 3 个 writer 线程绝不碰这个视频，去写别的视频！这样 **4 个线程可以同时并发写 4 个不同视频，但对同一个热门视频永远串行写**，InnoDB 行锁零争抢！
     - **精准攒批唤醒（L91-95, L104）**：如果某视频积攒不足 50 条且队头等待未满 20ms，记录所有待攒批视频里最小的 `remaining` 时间，执行 `TimeUnit.NANOSECONDS.timedWait(this, waitNanos)`，既不空转 CPU，又保证延迟严格控在 20ms 内。
     - **公平防饿死（L178-182）**：`release()` 时先 `videos.remove(videoId)`，如果还有剩余 `pending`，再 `videos.put(videoId, queue)` 插回 `LinkedHashMap` 尾部，防止某一个超级爆款视频永远霸占排在前面的位置饿死冷门视频！
3. **毒丸消息逐条降级隔离（`write()`, L133-155）**：
   - 优先整批调用 `ingestion.persistBatch(events)`，全成功返回 50 个 `true`；
   - 一旦捕获 `IllegalArgumentException | DataIntegrityViolationException`（说明批里有坏消息，整批事务已被 Spring 回滚），在仍持有 `queue.writing = true` 期间，立刻进入 L141-151 **逐条调用 `ingestion.persist(event)`**，给每条独立打标 `true/false`；
   - 如果捕获的是其他 `RuntimeException`（如 MySQL 断连、死锁超时），没必要逐条重试加剧数据库雪崩，直接整批返回 `false` 交给 MQ 延迟重试。

---

### 4.3.3 `BulletIngestionService` & `DeletedBullets`：6 道防线与墓碑防复活 `★★★`

打开 [BulletIngestionService.java:L28-132](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L132) 和 [DeletedBullets.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/DeletedBullets.java#L10-L22)。

#### 为什么显式指定 `Isolation.READ_COMMITTED`（L31）而不是用 MySQL 默认的 `REPEATABLE_READ`？
> [!IMPORTANT]
> **大厂 MySQL 面试满分考点**：
> - 在 InnoDB 默认的 `RR` 隔离级别下，事务中执行范围扫描、`IN (...)` 当前读、或者唯一键冲突检查时，InnoDB 会加 **Gap Lock（间隙锁）和 Next-Key Lock** 来防幻读——两个并发事务各自往相邻间隙批量 `INSERT` 弹幕，或与删除弹幕并发交叉时，极易产生**间隙锁互相等待死锁**！
> - 显式降级为 **`READ_COMMITTED`** 后，InnoDB 关闭了间隙锁（仅保留记录行锁），并发吞吐更高、死锁概率骤降；而弹幕写入与删弹幕之间的并发协调，则由本方法显式获取的 **`SELECT video_id FROM video WHERE video_id=? FOR UPDATE`** 来精确串行化！

#### 落库 6 道严格防线逐行解析
1. **防线 1 — 批内去重与冲突检测（L40-45）**：用 `TreeMap<Long, SendBulletRequest>` 按 `bulletId` 去重；如果同批里两个相同 `bulletId` 但内容指纹不同，立刻抛冲突异常。
2. **防线 2 — 按 `videoId` 升序加排他锁（L47-56）**：用 `TreeSet<Long>` 自动升序排序后逐个执行 `SELECT video_id FROM video WHERE video_id=? AND is_delete=0 FOR UPDATE`。注意 [CreatorWorkspace.deleteFeedback](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86) 删除弹幕时也抢这把完全一样的锁，**同一加锁顺序降低多视频并发交叉死锁风险**（注意：严谨表述为“降低锁冲突与死锁风险”，因为跨接口的其他锁顺序仍需整体审视，不要绝对化承诺“绝对无死锁”）。
3. **防线 3 — 墓碑表防“删后复活”（L59-61, L71-72）**：
   - 先看删弹幕时发生了什么（[CreatorWorkspace.java:L92-97](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L92-L97)）：管理员/作者删除弹幕时，先算出指纹 `DeletedBullets.fingerprint(video, sender, content, color, playbackTime)`（各字段 Base64 + `Double.toHexString` 拼接后算 64 位 SHA-256），写入 `deleted_bullet`，**不保留被删违规文本本身**（合规隐私设计！），再删 `bullet` 并递增 `bullet_revision`。
   - 当 MQ 重试把这条已删弹幕重新投递过来时，L71 查 `deleted_bullet` 命中：
     - **指纹相同** → 确认为同一条被删事件的迟到重投，**`continue` 静默跳过**，绝不让违规弹幕复活！
     - **指纹不同** → 说明有人用同一个 `bullet_id` 伪造了不同载荷，抛 `conflict()` 拒绝！
4. **防线 4 — `bullet` 已有行幂等比对（L62-64, L76-84）**：若数据库已存在同 `bullet_id` 行，逐字段比对 `video_id/user_id/content/color/playback_time`——全一致说明是正常 MQ 重试，**`continue` 静默跳过**；任一字段不同抛冲突！
5. **防线 5 — 全员幂等时提前返回（L87）**：`if (pending.isEmpty()) return;` — 如果整批 50 条全是重复消息，直接返回，**绝不误加 `bullet_count` 和 `bullet_revision`**！
6. **防线 6 — 批量写入 + 递增缓存版本号（L88-113）**：
   - `db.batchUpdate(sql, args)` 配合 `rewriteBatchedStatements=true` 一次落盘；
   - `INSERT INTO video_stats ... ON DUPLICATE KEY UPDATE video_id=video_id` 兜底统计行存在；
   - `UPDATE video_stats SET bullet_count = COALESCE(bullet_count,0)+?, bullet_revision = bullet_revision + 1 WHERE video_id = ?`。

---

### 4.3.4 `BulletWindows`：60s 游标分页与“双校验版本号”缓存 `★★★`

打开 [BulletWindows.java:L16-34](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16-L34)（仅 34 行，每一行都是面试精华！）：

```java
public Page read(long video, int bucket, double afterTime, long afterId) {
    double start = bucket * 60d, end = start + 60; // 按每 60 秒切一个播放窗口桶
    videos.requirePublished(video);
    long version = revision(video);                // ① 读库前先拿当前 bullet_revision
    String key = "video:" + video + ":bullets:window:" + bucket;
    boolean first = afterTime == start && afterId == 0; // 只认窗口第一页！

    if (first) try {
        String raw = redis.opsForValue().get(key);
        if (raw != null) {
            var cached = json.readValue(raw, Page.class);
            if (cached.version() == version) return cached; // 版本一致直接命中返回
        }
    } catch (Exception unavailable) { /* Redis 挂了静默降级读 MySQL! */ }

    // ② Keyset 游标分页（走联合索引 idx_bullet_video_playback），取 501 条判断 hasMore
    var rows = db.query(
        "SELECT bullet_id,user_id,content,playback_time FROM bullet "
      + "WHERE video_id=? AND playback_time>=? AND playback_time<? "
      + "AND (playback_time>? OR (playback_time=? AND bullet_id>?)) "
      + "ORDER BY playback_time,bullet_id LIMIT 501", ...);

    boolean more = rows.size() > 500;
    var items = List.copyOf(rows.subList(0, Math.min(500, rows.size())));
    var page = new Page(items, more, ..., version);

    // ③ 核心防竞态：只缓存第一页 + 回填前二次核对 revision(video) == version！
    if (first && revision(video) == version) try {
        redis.opsForValue().set(key, json.writeValueAsString(page), Duration.ofMinutes(10));
    } catch (Exception unavailable) { /* 写缓存失败不影响返回 DB 数据 */ }
    return page;
}
```

#### 细品这 34 行代码里藏着的 4 个大厂级设计：
1. **为什么不用 `OFFSET` 分页？** `LIMIT 500 OFFSET 5000` 会把前 5500 行全扫出来再扔掉 5000 行；游标条件 `(playback_time > ? OR (playback_time = ? AND bullet_id > ?))` 每次都从 B+ 树精确定位起点，扫描行数恒定 ≤ 501！
2. **为什么多查 1 条（`LIMIT 501`）？** 省掉一次昂贵的 `SELECT COUNT(*)`，拿到 501 条就说明 `hasMore = true`，返回前 500 条并把第 500 条的 `(playbackTime, bulletId)` 当作下一页游标！
3. **为什么只缓存第一页？** 防止客户端传无数种不同的 `(afterTime, afterId)` 游标，在 Redis 里制造无限 Key 撑爆内存；且 95% 以上视频的单个 60s 窗口弹幕数本就不超 500 条，缓首页已覆盖绝大部分流量。
4. **为什么回填 Redis 前必须再查一次 `revision(video) == version`？**  
   设想：线程 A 拿到 `version=10` 去查 MySQL；就在此时消费者落库了新弹幕把 `bullet_revision` 改成 `11`；如果线程 A 不做二次校验，把 `version=10` 的旧页写进 Redis，虽然下次读 `version=11` 会穿透不命中，但它会覆盖掉别的线程刚刚写入的 `version=11` 最新缓存，导致缓存反复穿透抖动！二次校验直接消灭了这种旧写覆盖新写的竞态。

---

## 4.4 必看边界区分与 EF-2 故障推演矩阵 `★★★`

> [!WARNING]
> **切记区分两个极易混淆的概念（面试官必杀追问！）**：
> - **MQ 同消息重投幂等（当前已完美实现）**：同一条弹幕在 `WebSocketHandler:L168` 只生成了 **1 个雪花 `bulletId`**；此后无论 MQ 重试多少次、还是被管理员删后重放，因为 `bulletId` 不变，都能被 `BulletIngestionService` + `deleted_bullet` 100% 幂等识别。
> - **客户端重试幂等（当前未覆盖的边界！）**：如果客户端发完一条弹幕，在收到服务端确认前网络断了，**前端自动重发了同一段文本**，服务端会再次进入 `WebSocketHandler:L168` 生成一个**全新的雪花 `bulletId`**，此时会被当作两条不同的弹幕落库！  
>   *(这就是 [notes/engineering-review.md](../engineering-review.md) 里把“客户端重试幂等（引入 `(user_id, client_request_id)` 唯一约束 + 载荷比对）”列为首选独立设计题的原因！)*

### EF-2 验收自测题（L2 → L4 必过关）
1. **[L2 链路追踪]**：区分弹幕链路中的 4 个独立确认点：**① MQ 发送确认（`SEND_OK`）→ ② 房间广播写出 → ③ MySQL 事务提交 → ④ RocketMQ 消费确认（`CONSUME_SUCCESS`）**。它们分别发生在哪个类、哪个线程？
2. **[L3 故障推演]**：
   - 场景 1：50 条弹幕的批次里第 10 条引用了一个刚被删除的视频，从 `BulletWriteScheduler.write()` 到 `RocketMQConsumer.consume()` 完整会发生什么？另外 49 条好弹幕会丢或被重复投递吗？
   - 场景 2：一条弹幕刚落库就被创作者删了，3 秒后因消费 ACK 失败 MQ 重投了同一条消息，画出从删弹幕写墓碑到重投拦截的完整过程；为什么墓碑表要存 `payload_hash` 而不只存 `bullet_id`？
3. **[L4 深度思考]**：
   - 追问 1：为什么 `BulletIngestionService` 显式选 `READ_COMMITTED` 而不是 MySQL 默认的 `REPEATABLE_READ`？请从 InnoDB 间隙锁机制解释。
   - 追问 2：如果 `BulletWindows.read()` 在 `revision=10` 时查库，中途版本升为 `11`，它会怎么处理？如果系统未来要支持 1 个热门 60s 窗口有 2000 条弹幕、且第 2~4 页也很热，你会怎么安全地扩展分页缓存而不被无限游标打爆 Redis？
