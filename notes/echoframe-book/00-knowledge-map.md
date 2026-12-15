# 第 0 篇：EchoFrame 全景知识地图、40 天阅读路线与跨链路综合题

> **本篇定位**：翻开任何一篇源码教材之前，先花 10 分钟看懂整套 EchoFrame 的“总作战地图”。无论复习进度处于哪一天，随时回到本篇即可定位：**简历靶子 → 精确源码行号 → 中间件原理 → 高频八股 → 跨链路综合面试题**。  
> **源码基线**：`EchoFrame` 上游已重写历史至 `c278e7e`（与旧本地 `8a93bae` 共享完全相同的代码树 `694bf26`，所有源码行号保持一致；Java 17 / Spring Boot 3.5.4 / 包名 `com.orangecode.tianmu`）。  
> **严谨审查红线**：所有架构解读与面试话术严格对齐 [工程审查清单](../engineering-review.md) 与 [简历靶子清单](../../RESUME_TARGETS.md)，明确区分**源码事实**、**工程推断**与**改进建议**，严禁把上游历史实验写成个人实测，严禁做绝对化承诺。

---

## 0.1 全项目一图看懂：双入口 → 5 大链路 → 7 大中间件 → 高频八股

```mermaid
flowchart LR
    subgraph Entry["1. 双协议入口"]
        HTTP["HTTP REST (:8101/api)\nTomcat + JWTInterceptor"]
        WS["WebSocket (:9101/ws)\nNetty 4.2 长连接"]
    end

    subgraph Chains["2. 五大核心业务链路 (EF-1 ~ EF-5)"]
        EF5["EF-5 鉴权 / 热点缓存 / 一键三连\nSessionAuth · VideoServiceImpl · CreatorWorkspace"]
        EF1["EF-1 实时弹幕广播\nNettyService · WebSocketHandler\nDanmakuSendQueue · RoomBatchBroadcaster"]
        EF2["EF-2 异步削峰与幂等落库\nRocketMQProducer/Consumer · BulletWriteScheduler\nBulletIngestionService · DeletedBullets · BulletWindows"]
        EF3["EF-3 异构数据最终一致\nCanalConfig · CanalClient\nSearchController · VideoLookup"]
        EF4["EF-4 大文件分片直传与播放\nUploadPolicy · UploadSessions\nUploadObjects · MediaController"]
    end

    subgraph MW["3. 七大核心基础设施"]
        NettyMW["Netty 4.2"]
        MQMW["RocketMQ"]
        MySQLMW[("MySQL 8 InnoDB")]
        RedisMW[("Redis 7")]
        CanalMW["Canal 1.1.7"]
        ESMW[("Elasticsearch + IK")]
        MinIOMW[("MinIO S3")]
    end

    subgraph Bagu["4. 绑定大厂高频八股"]
        BNet["计网 / OS / Netty\nepoll · Reactor · 零拷贝 · 背压 · Range 206"]
        BJUC["Java / JUC / Spring\n线程池 · 滑动窗口 · AOP事务 · afterCommit · ArchUnit"]
        BDB["MySQL InnoDB\nB+树游标分页 · MVCC · RC vs RR间隙锁 · 行锁 · SKIP LOCKED"]
        BMQ["RocketMQ 可靠性\nSEND_OK · 批消费 · sendMessageBack · 毒丸 · 幂等边界"]
        BCache["缓存与搜索一致性\n穿透/击穿/雪崩 · 4种一致性 · Binlog ROW · NRT延迟 · Lua"]
        BDist["分布式与安全\nFencing Token围栏 · Presigned POST · PBKDF2 · 防越权"]
    end

    HTTP --> EF5
    HTTP --> EF3
    HTTP --> EF4
    WS --> EF1

    EF1 --> NettyMW
    EF1 -->|"SEND_OK 异步解耦"| MQMW
    MQMW --> EF2
    EF2 --> MySQLMW
    EF2 --> RedisMW
    EF5 --> MySQLMW
    EF5 --> RedisMW
    MySQLMW -.->|"Binlog ROW"| CanalMW
    CanalMW --> EF3
    EF3 --> RedisMW
    EF3 --> ESMW
    EF4 --> MySQLMW
    EF4 --> MinIOMW

    NettyMW --> BNet
    EF1 --> BJUC
    EF5 --> BJUC
    MQMW --> BMQ
    MySQLMW --> BDB
    RedisMW --> BCache
    CanalMW --> BCache
    ESMW --> BCache
    MinIOMW --> BDist
    EF4 --> BDist
    EF5 --> BDist
```

---

## 0.2 总对照表：简历靶子 EF-1~5 × 核心源码 × 中间件 × 八股专题 × 教材篇目

> 使用方式：在复习某一靶子或准备某一类八股时，直接从下表跳转对应教材与精确源码行号。

| 简历靶子与优先级 | 目标等级 | 必看核心源码（精确锚点） | 关联中间件 | 绑定核心八股专题 | 对应教材篇目 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **全局地基**（架构/启动/17表） | 基础必通 | [TianmuApplication](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L7-L16)、[application.yml](../../EchoFrame/src/main/resources/application.yml#L1-L89)、[business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L1-L194)、[VideoLookup](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/VideoLookup.java#L10-L41)、[BusinessArchitectureTest](../../EchoFrame/src/test/java/com/orangecode/tianmu/BusinessArchitectureTest.java#L8-L16) | 全部 7 大中间件 | Spring 启动周期、JDBC 批重写、数据库动静拆表与联合索引、ArchUnit 防循环依赖 | [第 1 篇：全局架构与 7 大中间件](01-architecture-and-middleware.md) |
| **EF-5 统一鉴权与互动防重**（`P0`） | **L4** | [PasswordHashes](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/PasswordHashes.java#L15-L62)、[UserServiceImpl](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L134-L202)、[JWTInterceptor](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L80)、[SessionAuthentication](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)、[CurrentUser](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L16-L27)、[VideoServiceImpl](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198-L433)、[CreatorWorkspace](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L40-L127) | MySQL、Redis | PBKDF2 与常量时间比对、JWT+Redis 在线态、布隆过滤器、Spring `@Transactional` 与 `afterCommit`、唯一索引与条件更新防超扣、热点行竞争 | [第 2 篇：鉴权、热点缓存与三连](02-auth-cache-and-triple-action.md) |
| **EF-1 高并发弹幕广播**（`P0 王牌`） | **L4** | [NettyService](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L37-L167)、[WebSocketHandler](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L52-L297)、[DanmakuSendQueue](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L11-L120)、[RoomBatchBroadcaster](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L70-L397) | Netty、RocketMQ、Redis、MySQL | Linux `epoll`、主从 Reactor、四组线程池隔离、滑动窗口保序、EventLoop 分片免锁写、`ByteBuf` 引用计数零拷贝、高低水位线背压 | [第 3 篇：Netty 高并发弹幕广播](03-netty-danmaku-broadcast.md) |
| **EF-2 异步削峰与幂等落库**（`P0 王牌`） | **L4** | [RocketMQProducer](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22-L40)、[RocketMQConsumer](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L40-L93)、[BulletWriteScheduler](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L26-L185)、[BulletIngestionService](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L132)、[DeletedBullets](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/DeletedBullets.java#L10-L22)、[BulletWindows](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16-L34) | RocketMQ、MySQL、Redis | RocketMQ `SEND_OK` / 批拉 / `sendMessageBack`、毒丸隔离、InnoDB `READ_COMMITTED` vs `REPEATABLE_READ` 间隙锁、排序加锁、墓碑表幂等、Keyset 游标分页与版本缓存 | [第 4 篇：RocketMQ 削峰与幂等落库](04-rocketmq-mysql-idempotency.md) |
| **EF-3 异构数据最终一致**（`P0`） | **L4** | [CanalConfig](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L44-L61)、[CanalClient](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L56-L468)、[SearchController](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L57-L126)、[VideoEs](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/VideoEs.java#L13-L89)、[FullSyncVideoToEs](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToEs.java#L27-L54) | MySQL Binlog、Canal、Redis、ES | Binlog ROW 格式与 CDC 位点回滚、4 种缓存一致性并发交错模型、批次合并与删除顺序屏障、ES 倒排索引/IK/NRT 延迟、Redis Lua 原子脚本 | [第 5 篇：Canal Binlog 与 Redis/ES 一致性](05-canal-redis-es-consistency.md) |
| **EF-4 大文件分片直传**（`P1`）+ 扩展边界 | **L3+** | [UploadPolicy](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L8-L25)、[FileController](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/FileController.java#L8-L26)、[UploadObjects](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L19-L68)、[UploadSessions](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L18-L98)、[MediaController](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L39-L196)、[MediaThumbnails](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L16-L90)、[CommentWatch](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatch.java#L165-L260) | MinIO、MySQL | S3 Presigned POST vs PUT 安全差异、两段短事务防长事务、DDIA Fencing Token 租约围栏、`matchETag`、HTTP `206/416 Range` 流式播放、Singleflight、`FOR UPDATE SKIP LOCKED` | [第 6 篇：MinIO 分片直传与 Range 播放](06-minio-chunked-upload-and-range.md) |

---

## 0.3 推荐阅读路线（配合 40 天投递计划：2026-12-15 → 2027-01-23）

> **节奏说明**：距离 **2027-01-23** 投递共 **40 天**（如果按更早的 2027-01-08 25 天冲刺目标执行，可参照 [STUDY_PLAN.md](../../STUDY_PLAN.md) 的压缩止损版，把下表第 1~12 天压缩至 7 天并保持 4 个 P0 模块优先）。每天遵循 **“读半篇/1 篇教材（30 min）→ 亲眼核对源码行号（15 min）→ 合书口述 60s 稿 + 答分层验收题（20 min）→ 联动八股与 Hot100”** 闭环。

| 40 天阶段 | 建议天数 | 对应 EchoFrame 教材篇目 | 目标等级与最小验收产物 |
| :--- | :---: | :--- | :--- |
| **阶段 A：搭骨架 + 攻破 EF-5** | Day 1–3 | [00 知识地图](00-knowledge-map.md) → [第 1 篇](01-architecture-and-middleware.md) → [第 2 篇（EF-5）](02-auth-cache-and-triple-action.md) | 画出双入口拓扑与 17 张表关系；完成 EF-5 源码核对、两张并发三连时间线与 4 处审计，EF-5 达 **L3→L4** |
| **阶段 B：攻克弹幕王牌 EF-1** | Day 4–6 | [第 3 篇（EF-1）](03-netty-danmaku-broadcast.md)（上：四池与 Handler；下：队列保序与分片广播） | 脱稿画出 6 次线程切换图、推演 `asyncWindow=2` 乱序回调、`generation` 竞态与慢连接故障，EF-1 达 **L4** |
| **阶段 C：攻克落库王牌 EF-2** | Day 7–9 | [第 4 篇（EF-2）](04-rocketmq-mysql-idempotency.md)（上：MQ 与调度器；下：事务墓碑与窗口缓存） | 区分 4 个独立确认点与“同消息重投 vs 客户端重试”边界；推演毒丸隔离、墓碑拦截与版本变化，EF-2 达 **L4** |
| **阶段 D：吃透一致性 EF-3** | Day 10–11 | [第 5 篇（EF-3）](05-canal-redis-es-consistency.md) | 脱稿对比 4 种缓存一致性模型；讲清批内合并、顺序屏障、搜索回查与 Lua 改造方案，EF-3 达 **L4** |
| **阶段 E：收口大文件 EF-4 + 边界** | Day 12–13 | [第 6 篇（EF-4）](06-minio-chunked-upload-and-range.md) | 推演僵尸合并者 `fence=1` vs `fence=2`、Presigned POST 安全差异与 HTTP 206/416；扫清 `agentbridge/` 与 `SKIP LOCKED`，EF-4 达 **L3→L4** |
| **阶段 F：EchoFrame 跨链路小模拟** | Day 14 | 回到本篇 `0.4` 10 道跨链路综合题 | 45 分钟模拟拷打：60 秒项目串讲 + 随机抽 4 道跨链路综合题脱稿作答，暴露盲区立刻回翻对应章节 |
| **阶段 G：PaperPilot 阶段与穿插复验** | Day 15–26 | 主攻 `paperpilot/`，每 3 天回看 EchoFrame 1 篇的“60 秒口述稿 + 边界红线” | 防止学 Python 项目时把 Java 源码细节遗忘；保持 4 个 P0 靶子始终可脱稿 |
| **阶段 H：独立设计题加练 + 通用八股** | Day 27–33 | 结合 [工程审查](../engineering-review.md) 做《客户端重试幂等》完整设计；对照第 6 篇八股总表扫盲 | 产出含时序图、表结构、故障矩阵的独立设计方案（明确区分“已有源码”与“个人设计未实现”） |
| **阶段 I：简历定稿 + 两轮全真模拟** | Day 34–40 | 逐条核对 [RESUME_TARGETS.md](../../RESUME_TARGETS.md) 与每篇“不能过度承诺的边界” | 删去未达 L3 的内容，完成 2 轮全真 60 分钟模拟面试，**2027-01-23 稳妥投递** |

---

## 0.4 10 道大厂最爱问的 EchoFrame 跨链路综合题（含高分答题要点）

> **刷题方法**：遮住要点先自己口述 90 秒，再对照高分要点检查是否踩中“源码锚点 + 故障推演 + 工程边界”三要素。

### 题 1（EF-1 × EF-2）：一条弹幕发出后，客户端看到“发送失败”，但刷新页面后弹幕却出现了——为什么？如果用户此时又点了一次重发会怎样？
- **精准定位**：发生在 [RocketMQProducer.java:L22-40](../../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22-L40) 与 [WebSocketHandler.java:L192-239](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L192-L239) 的异步边界：Broker 实际已经接收并持久化了消息，但网络抖动导致 `SendCallback` 超过 4 秒触发 `orTimeout(4s)`。
- **可见性与持久性分离**：`sendOutcome()` 收到 `failure != null` 时不会调用 `broadcast()`，仅给发送方回写错误提示；但另一端 `RocketMQConsumer` 依然拉到这条消息并成功写入 MySQL，刷新页面走 `BulletWindows` 就能读出来。
- **用户重发的真实后果（关键边界）**：客户端重新发起请求会再次进入 `WebSocketHandler:L168` 生成一个**新的雪花 `bulletId`**，当前基于 `bulletId` 的幂等逻辑只覆盖 MQ 同消息重投，**无法拦截客户端重新发起的重复请求**，因此数据库会多出一条重复弹幕。
- **改进思路**：在协议层引入客户端生成的 `clientRequestId`，数据库建立 `(user_id, client_request_id)` 唯一约束配合载荷指纹校验，才能完整覆盖客户端重试幂等。

### 题 2（EF-1 × EF-2 × EF-3）：从观众按下回车发弹幕，到“实时推屏 → 落库 → 历史窗口可见 → 搜索页弹幕数更新”，经过了哪几个异步边界？延迟分别来自哪里？
- **边界 1（Netty 内部准备与 MQ 确认）**：`workerGroup` → `messageGroup` → `preparationPool`（Redis 验权 + MySQL 查发布 + 异步发 MQ）→ 等 `SEND_OK` → `RoomBatchBroadcaster` 默认 100ms/50 条/16KB 攒批广播。
- **边界 2（MQ 消费与按视频合并落库）**：`RocketMQConsumer` 200ms 间隔批拉 50 条 → `BulletWriteScheduler` 按 `videoId` 20ms 攒批 → `BulletIngestionService` 批量入库并递增 `video_stats.bullet_count` 与 `bullet_revision`。
- **边界 3（历史弹幕读缓存一致性）**：落库把 `bullet_revision` 加 1 后，`BulletWindows` 下次读取先查库拿最新 `version`，发现 Redis 首页缓存 `cached.version != version` 立即回源查库并双校验回填，因此历史弹幕在 DB 提交后即可见。
- **边界 4（Canal → Redis/ES 统计同步）**：MySQL 产生 `video_stats` ROW Binlog → Canal 拉取并在批次内合并 `latestStats` → 刷新 Redis 热点 Hash 计数与 ES `video` 索引（叠加 ES 默认 1 秒 `refresh` NRT 延迟）。

### 题 3（EF-2 × EF-5 × EF-3）：创作者删除了一条违规弹幕，同时后台正好有该弹幕的 MQ 重试和观众在读历史弹幕窗口，系统如何协调这三路并发？
- **写删互斥防并发乱序**：[CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86) 与 [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L52) 对同一个 `video_id` 均先抢 `SELECT ... FROM video WHERE video_id=? AND is_delete=0 FOR UPDATE`，使同一视频的弹幕入库与删弹幕在数据库行锁上串行化。
- **防 MQ 重投复活**：删除事务在删 `bullet` 之前先把 `DeletedBullets.fingerprint(...)`（64 位 SHA-256，不留违规原文）写入 `deleted_bullet`；迟到的 MQ 重投到达 `BulletIngestionService` L71-72 时查墓碑表，同指纹静默跳过，异指纹抛冲突。
- **防历史窗口读脏缓存**：删除事务同时执行 `bullet_revision = bullet_revision + 1` 并推进 `video.update_time`、注册 `afterCommit` 删 `videoDetails:{id}`；观众读 `BulletWindows` 发现 `bullet_revision` 变更自动穿透缓存不再看到已删弹幕。
- **边界提醒**：有序加锁可显著降低死锁概率但不能承诺绝对无死锁；且 `afterCommit` 删缓存即便抖动失败，也有 `sourceVersion` 和 `bullet_revision` 兜底。

### 题 4（EF-5 × EF-3）：创作者修改视频标题并保存的瞬间，正好有一个 Canal 批次在刷新该视频的播放量统计，可能发生什么竞态？怎么兜底和修复？
- **竞态链路**：`CanalClient.updateVideoToRedis()`（[L361-376](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L361-L376)）先 `hasKey` 再 `entries()` 读出含旧标题的整张 Hash Map；此时 `CreatorWorkspace.edit()` 提交新标题并在 `afterCommit()` 删除了 `videoDetails:{id}`；紧接着 Canal 执行 `putAll()`，把含旧标题的旧 Map 复活回 Redis。
- **当前源码的兜底**：`CreatorWorkspace.edit()`（[L47](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L47)）既把已发布稿件改为 `status=1`，又通过 `GREATEST(..., TIMESTAMPADD(MICROSECOND, 1000, update_time))` 强制推进了 `update_time`；后续 `VideoServiceImpl.videoDetail()`（[L207, L214](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L207-L214)）校验状态和 `sourceVersion` 不匹配，会拦截或穿透回源覆盖旧缓存。
- **修复方案**：把 `updateVideoToRedis()` 改为单条原子 **Redis Lua 脚本**（`if EXISTS == 1 then HSET 6个统计字段 + EXPIRE end`），免去 `HGETALL` 与整张 Map 回写，消除复活已删 Key 的竞态。

### 题 5（EF-5 × EF-3 × EF-4）：创作者逻辑删除了一个视频（`is_delete=1`），它还会从“视频详情页、站内搜索、视频流播放、弹幕发送”这 4 个入口泄露出数据吗？
- **视频详情页（EF-5）**：虽然单机布隆过滤器无法删除旧 ID，但 `VideoServiceImpl.videoDetail()`（[L207](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L207)）会回查 MySQL 校验 `isDelete == 0 && status == 2`，直接抛 `VIDEO_NOT_FOUND_ERROR`。
- **站内搜索（EF-3）**：源码中逻辑删除走 `UPDATE` 不会触发 `CanalClient.deleteVideoToEs()`，且 ES 还有 NRT 延迟，但 `SearchController.searchVideo()`（[L104](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L104)）调用 `videoLookup.publishedIds()` 回查 MySQL 过滤，已删视频不会返回。
- **视频流播放（EF-4）**：`MediaController.video()`（[L131-133](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L131-L133)）每次请求都校验 `video` 表存在 `is_delete=0 && status=2` 的对应记录，否则直接返 HTTP 404（注意：若已有连接正在传输当前 Range 块则本次流不受打断，下一块 Range 即 404）。
- **实时弹幕发送（EF-1/EF-2）**：`WebSocketHandler.prepareSend()`（[L159](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L159)）调 `videos.requirePublished(room)`，消费端 `BulletIngestionService`（[L52, L73](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L52)）锁 `video` 行校验 `is_delete=0`，两道关口都会拦截写入。

### 题 6（EF-5 × EF-1）：同一个登录用户在 HTTP 接口和 Netty WebSocket 弹幕两个入口分别如何验权？如果用户异地登录或被踢下线，旧连接还能发弹幕吗？
- **统一组件复用**：HTTP 的 [JWTInterceptor](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L65) 与 Netty 的 [WebSocketHandler.prepareSend()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L142) 共用 [SessionAuthentication.authenticate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)，先做 HS256 验签，再用 `token.equals(redis.opsForValue().get(userId))` 精确比对在线态。
- **踢下线即时生效**：新设备登录会在 Redis 以同一 `userId` 覆写旧 Token；旧设备即便已建立了 WebSocket 长连接（握手 URL 不带 Token，允许游客只读接收公开弹幕），只要再次尝试**发弹幕**，每条发送帧内置的 `authorization` 在 `preparationPool` 复验在线态就会失败，返回 `LOGIN_MESSAGE`（“登录已失效，请重新登录”）。
- **安全边界**：握手与业务帧分离避免了 Token 进入 URL 和代理日志；`WebSocketHandler:L164-169` 显式字段投影确保 `authorization` 不会泄漏进 RocketMQ 或广播帧；HTTP 写接口由 `CurrentUser.requireMatchingUser()` 防水平越权。

### 题 7（EF-5 × EF-1 × EF-2 × EF-3）：如果 EchoFrame 从当前的“单机单体”扩容为“3 台业务实例集群部署”，哪些地方会立刻出问题，分别怎么改造？
- **问题 1 — 单机内存布隆过滤器（`BitMapBloomUtil`）**：节点 A 新投稿只写 A 本地内存，请求路由到 B/C 会误判不存在 → 改为 **Redisson `RBloomFilter`** 或 RedisBloom 共享位图。
- **问题 2 — 单机房间广播表（`RoomBatchBroadcaster`）**：观众分散在 3 台 Netty，节点 A 收到弹幕只能广播给 A 上的连接 → 引入 **Redis Pub/Sub**（按房间订阅/发布）或按 `roomId` 一致性哈希路由 + 跨机消息总线。
- **问题 3 — 单进程同视频串行调度（`BulletWriteScheduler`）与注册 JVM 锁（`UserServiceImpl.register`）**：`queue.writing` 仅单机生效，多实例并发写同视频靠 MySQL `video` 行 `FOR UPDATE` 仍保正确但锁争抢加重（可考虑 RocketMQ 按 `videoId` 哈希路由队列减少跨机同视频并发）；注册的 `synchronized(account.intern())` 跨机失效，必须补 `user.email UNIQUE KEY` + Redisson 分布式锁外置事务。
- **问题 4 — 单实例 Canal Client 与定时清理任务**：多实例同时启 `CanalClient` 会冲突抢位点（Canal 单 destination 通常单活跃消费或走集群模式/独立同步服务）；`UploadSessions.clean()` 和 `CommentWatch` 本身依赖 DB 锁/条件更新，但仍建议用分布式调度或独立任务节点降低重复扫描。

### 题 8（EF-1 × EF-4 × 通用并发）：EchoFrame 里有哪 3 处刻意把耗时的外部 I/O 剥离出了核心线程或数据库事务？拆离后分别引入了什么新并发问题，代码又怎么兜底的？
- **案例 1（Netty I/O 与阻塞业务剥离）**：`NettyService` 将 Redis/MySQL/MQ 调用从 `workerGroup` 和 `messageGroup` 拆到 `preparationPool`。新问题是异步回调可能乱序与配额泄漏；兜底靠 `DanmakuSendQueue` 的 `asyncWindow=2` 队头保序 + `RocketMQProducer` 4 秒 `orTimeout` 强制收口。
- **案例 2（数据库事务与 MinIO 大文件合并剥离）**：`UploadSessions.merge()` 把耗时的 `composeObject` 拆到两段 5 秒 `TransactionTemplate` 短事务之外。新问题是僵尸合并者超时苏醒并发覆盖；兜底靠递增 `fence` + `upload_{id}_{fence}.{ext}` 存储隔离 + 短事务 2 核对状态/围栏/租约 + 定时任务回收孤儿对象。
- **案例 3（MySQL 写入与 Redis/ES 同步剥离）**：业务写入仅提交 MySQL，派生视图由 `CanalClient` 异步追平。新问题是同步延迟与局部乱序；兜底靠强敏感变更走 `afterCommit` + `sourceVersion`、Canal 批内顺序屏障，以及搜索入口 `SearchController` 回查 MySQL `publishedIds`。

### 题 9（EF-5 × EF-2）：爆款视频达到高并发访问时，系统里真正最先打满 MySQL 的瓶颈点在哪里？如何改造并评估改造代价？
- **首要瓶颈定位**：[VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L204-L217) 在判断 Redis 热点缓存之前，每次访问都先查一次 `video` 表，并同步执行 `UPDATE video_stats SET view_count = view_count + 1`——上万 QPS 集中争抢 `video_stats` 同一行的行排他锁，极易拖垮连接池。
- **次要瓶颈定位**：弹幕高频发送期间，`WebSocketHandler.prepareSend()`（[L159](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L159)）每条弹幕都在查一次 MySQL `videos.requirePublished(room)`，同时 `BulletWindows.read()`（[L20, L30](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L20)）每次读窗口都先查一次 `video_stats.bullet_revision`。
- **改进方案与工程代价**：① 播放量改为 Redis `INCR` 缓冲 + 定时批量聚合回写 MySQL（代价：几秒展示延迟及 Redis 异常丢窗口内计数的风险）；② `video` 已发布状态与 `bullet_revision` 可加极短 TTL 本地/Redis 缓存配合 Canal/主动失效（代价：下架或新弹幕出现短暂可见性窗口，需要结合业务容忍度权衡）。

### 题 10（EF-1 压测 × 工程方法论）：如果面试官拿“你们弹幕压测 P95 420ms、25 万次/秒、零丢包”来追问压测细节，怎么回答既专业又不踩红线？
- **先主动校准口径（展现工程师严谨度）**：明确说明该组数据出自**上游 2026-11-14 的单机历史实验记录**（含当时未提交改动，单机同跑服务端与压测端、直连未过 Nginx），**非本人实测**；并主动纠正两个常见误述——“25 万次/秒”是 `250 条/s × 1,000 连接` 的**理论下行扇出需求**而非实测瞬时网络吞吐，也不能说成“绝对零丢包”，准确表述为“在该次 30 秒发送 + 10 秒核对的短时实验中，250 档与 300 档全部落库送达，10 连接采样 P95 分别为 420ms 与 4,016ms”。
- **再用数据讲清瓶颈拐点**：从 250 档（420ms）到 300 档（4,016ms）进入队列排队拐点，400 档出现 115 次任务拒绝与 16 次断连，说明有界队列和准入限流按预期发挥了 Fail-Fast 保护作用，避免内存无界膨胀。
- **最后给出“如果让我设计生产级压测会怎么做”**：独立压测机经过 Nginx/SLB 压测、开启全量连接延迟采样、延长压测时长观察 GC/堆外内存/慢连接背压，以及结合 [DanmakuMetrics](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L18-L23) 的 25 个分阶段直方图定位具体耗时段（Redis 连接池 `max-active=8`、`preparationPool` 16 线程、`DB_VIDEO_LOCK` 等）。
