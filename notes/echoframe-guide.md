# EchoFrame 从 0 到 1 深度源码与后端架构学习手册

> **源码基线**：`EchoFrame` commit `8a93bae`（Java 17 / Spring Boot 3.5.4 / 包名沿用 `com.orangecode.tianmu`）  
> **学习范围**：聚焦 `EchoFrame/src/` Java 高并发业务后端核心（约 18 个关键类）与 `deploy/site/business-schema.sql`；跳过 `front/`，将 `agent/` 收缩至 `agentbridge/` 接口边界。  
> **定位说明**：本手册按**“业务痛点 → 中间件底层原理 → 整体架构与时序图 → 精确到行号的源码拆解 → 设计取舍与真实源码边界 → 故障推演与面试追问”**六步法组织，帮助你从零搭建完整的 Java 高并发后端知识体系。配合 [学习计划](../STUDY_PLAN.md) 与 [进度看板](../STUDY_PROGRESS.md) 推进 L0 → L4 验收。

---

## 目录

- [第 1 章：全局架构、17 张核心表与 6 大中间件原理速通](#第-1-章全局架构17-张核心表与-6-大中间件原理速通)
- [第 2 章（EF-5）：统一会话鉴权、热点缓存与高并发一键三连](#第-2-章ef-5统一会话鉴权热点缓存与高并发一键三连)
- [第 3 章（EF-1）：Netty 高并发弹幕实时广播全链路](#第-3-章ef-1netty-高并发弹幕实时广播全链路)
- [第 4 章（EF-2）：RocketMQ 异步削峰、按视频合并落库与窗口版本缓存](#第-4-章ef-2rocketmq-异步削峰按视频合并落库与窗口版本缓存)
- [第 5 章（EF-3）：基于 Canal Binlog 的异构数据最终一致（Redis + ES）](#第-5-章ef-3基于-canal-binlog-的异构数据最终一致redis--es)
- [第 6 章（EF-4）：MinIO 大文件分片直传、租约围栏合并与 Range 播放](#第-6-章ef-4minio-大文件分片直传租约围栏合并与-range-播放)
- [第 7 章：系统边界速览（`agentbridge/` 与评论值守队列）](#第-7-章系统边界速览agentbridge-与评论值守队列)
- [第 8 章：EchoFrame 与大厂后端八股总映射图](#第-8-章echoframe-与大厂后端八股总映射图)

---

# 第 1 章：全局架构、17 张核心表与 6 大中间件原理速通

## 1.1 系统定位：把 EchoFrame 看成一个“迷你 B 站”后端

`EchoFrame` 业务后端是一个**模块化单体 Spring Boot 服务**，启动入口为 [TianmuApplication.java](../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L7-L15)（开启了 `@EnableScheduling` 定时任务和 `@MapperScan`）。它同时对外开放 **2 个网络入口**（配置见 [application.yml](../EchoFrame/src/main/resources/application.yml#L43-L61)）：

1. **HTTP 入口（`:8101/api`）**：由内嵌 Tomcat + Spring MVC 承载，负责注册登录、视频列表与详情、一键三连、评论、分片上传、视频播放与搜索。
2. **WebSocket 入口（`:9101/ws/bulletScreen/{videoId}`）**：由内嵌的 **Netty 4.2** 独立服务器承载，专门抗高并发实时弹幕长连接与广播。

```mermaid
flowchart TB
    Client["用户浏览器 / 播放器"] -->|"HTTP :8101/api"| MVC["Spring Boot MVC\nJWTInterceptor + 13个Controller"]
    Client -->|"WebSocket :9101/ws/bulletScreen/{videoId}"| Netty["[EF-1] Netty 4.2 弹幕服务\n四组线程池 · 顺序窗口 · EventLoop分片广播"]

    MVC --> Auth["[EF-5] 鉴权 / 详情 / 三连\nSessionAuthentication · VideoServiceImpl"]
    MVC --> Upload["[EF-4] 分片上传与播放\nUploadSessions · MediaController"]
    MVC --> Search["[EF-3] 搜索入口\nSearchController"]

    Auth <-->|"权威读写 / rewriteBatchedStatements"| MySQL[("MySQL 8\n17张业务表")]
    Auth <-->|"在线Token / 热点Hash / 窗口缓存"| Redis[("Redis 7\nLettuce 池 4~8")]
    Upload <-->|"Presigned POST / composeObject / Range流"| MinIO[("MinIO\ntianmu-upload")]
    Upload <--> MySQL

    Netty -->|"异步发送 tianmu-topic (3s超时)"| MQ["[EF-2] RocketMQ\ntianmu-producer-group"]
    MQ -->|"批量拉取50 · 按视频20ms合并"| Consumer["[EF-2] 合并幂等落库\nRocketMQConsumer · BulletWriteScheduler · BulletIngestionService"]
    Consumer -->|"RC隔离 · 排序加锁 · 墓碑防重 · 递增bullet_revision"| MySQL

    MySQL -. "订阅6张表 Binlog (ROW)" .-> Canal["[EF-3] Canal 1.1.7\n批次合并统计 · 删除顺序屏障"]
    Canal -->|"仅存在时更新6项统计"| Redis
    Canal -->|"增量同步 user / video"| ES[("Elasticsearch + IK")]
    Search <--> ES
    Search -. "回查 publishedIds 过滤" .-> MySQL
    Canal -. "ACK前通知向量预热" .-> Bridge["agentbridge\n/api/internal/agent/**"]
```

### 读懂源码的两代分层风格（避免迷路）
通读 `EchoFrame/src/main/java/com/orangecode/tianmu/` 时会发现两类代码并存：
- **标准 CRUD 层（MyBatis-Plus）**：`controller/` → `service/impl/`（如 `UserServiceImpl`、`VideoServiceImpl`、`CommentServiceImpl`）→ `mapper/`。
- **高并发/强一致领域层（`JdbcTemplate` + `TransactionTemplate`）**：`application/`（如 `SessionAuthentication`、`UploadSessions`、`BulletWindows`、`DeletedBullets`、`CreatorWorkspace`）、`websocket/`、`consumer/`、`client/CanalClient`、`service/BulletIngestionService`。凡是涉及**精细行锁顺序、隔离级别控制、避免长事务、批量 JDBC 写入**的核心路径，作者全部绕开了 ORM 黑盒，直接手写精准 SQL。

---

## 1.2 六大核心中间件从 0 到 1 原理与项目落点

学开源项目最忌讳把“中间件原理”和“项目代码”割裂。下面按 **“它解决什么问题 → 核心底层机制 → 在 EchoFrame 中的具体用法”** 逐一打通：

### 1. MySQL 8（InnoDB 存储引擎）—— 唯一权威数据真相源
- **核心底层原理**：
  - **B+ 树索引**：InnoDB 主键采用**聚簇索引**（叶子节点存整行数据），普通索引为**二级索引**（叶子节点存主键值，查询非索引列需“回表”）；联合索引遵循**最左前缀匹配原则**。
  - **事务与隔离级别**：MySQL 默认是 `REPEATABLE READ (RR)`，通过 **MVCC（Undo Log 版本链 + ReadView）** 解决快照读幻读，并通过 **Next-Key Lock（行锁 + 间隙锁 Gap Lock）** 防止当前读幻读；而在 `READ COMMITTED (RC)` 下，每次普通 `SELECT` 生成新 ReadView，且**基本不加间隙锁**，并发写入时死锁概率大幅降低。
  - **Redo Log / Undo Log / Binlog**：Redo Log（物理页修改，WAL 机制）保崩溃恢复（Durability）；Undo Log 保回滚与 MVCC；Binlog（Server 层逻辑日志）供主从复制和 Canal 订阅。
- **在 EchoFrame 中的落地**：
  - JDBC 连接串开启了 `rewriteBatchedStatements=true`（[application.yml:7](../EchoFrame/src/main/resources/application.yml#L7)），让驱动把 `JdbcTemplate.batchUpdate()` 的 50 条 `INSERT` 改写为单条 `INSERT INTO bullet VALUES (...),(...),...`，大幅削减网络往返和日志刷盘开销。
  - 弹幕批量落库显式降级为 **`Isolation.READ_COMMITTED`**（[BulletIngestionService.java:31](../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L31)），避开 RR 下的间隙锁冲突。
  - 凡是并发敏感操作（三连扣币、分片合并、弹幕落库/删除），均利用 InnoDB 行锁（`FOR UPDATE` 或原子条件 `UPDATE`）与唯一索引约束兜底。

### 2. Redis 7 —— 内存级高速缓存与在线会话存储
- **核心底层原理**：
  - **单线程命令执行 + I/O 多路复用**：所有键值读写在内存中按单线程顺序执行，天然避免内部数据结构并发锁开销，单机可达 10 万级 QPS。
  - **数据结构选型**：`String` 适合单值（Token、验证码、JSON 整页快照）；`Hash` 适合对象属性（视频详情的 19 个字段，可按字段读取或批量覆写）。
  - **经典三大缓存难题**：
    - **穿透**（查库里根本不存在的 Key，请求直击 DB）→ 布隆过滤器或缓存空值；
    - **击穿**（单个热点 Key 过期的瞬间大量并发打到 DB）→ 互斥锁或逻辑过期/热度续期；
    - **雪崩**（大量 Key 同时过期或 Redis 宕机）→ 随机 TTL + 降级直读 DB。
- **在 EchoFrame 中的落地**：
  - 存 4 类数据：① 邮箱验证码（`key=email`, TTL 5 分钟）；② 在线 JWT（`key=userId`, 实现单点登录踢下线）；③ 热点视频 Hash（`videoDetails:{videoId}`, 播放量 `>=100` 晋升, TTL 3 天, 带 `sourceVersion`）；④ 弹幕全量/60s 窗口首页缓存（`video:{id}:bullets:v2` 与 `window:{bucket}`, TTL 10 分钟, 带 `bullet_revision` 版本号，Redis 故障时静默降级读 MySQL）。

### 3. Netty 4.2 —— 高性能异步事件驱动网络框架
- **核心底层原理**：
  - **从 BIO 到 Linux `epoll`**：传统 BIO 一个连接占一个线程，千人在线就炸；NIO + `epoll` 通过内核事件表 + 就绪链表（`epoll_wait`）只唤醒真正有数据的 Socket，单线程可轻松维护上万长连接。
  - **主从 Reactor 多线程模型**：
    - `Boss EventLoopGroup`（通常 1 线程）：只管 `accept` 建立新 TCP 连接，然后注册给 Worker；
    - `Worker EventLoopGroup`（默认 `CPU * 2` 线程）：每个 `Channel` 一旦绑定到某个 `EventLoop`，其生命周期内所有 Socket 读写都由这**同一个线程**串行执行，彻底消除 I/O 层锁竞争！
    - **黄金铁律**：绝不能在 Worker I/O 线程里做阻塞操作（查 MySQL、查 Redis、同步调 MQ），否则同一个 EventLoop 上挂载的几百个连接会全部卡死！必须甩给独立业务线程池。
  - **ChannelPipeline & ByteBuf 引用计数**：入站/出站数据像流水线一样经过编解码器、心跳处理器、业务处理器；`ByteBuf` 支持堆外直接内存与**引用计数（ReferenceCounted）**，调用 `frame.retainedDuplicate()` 广播给千个连接时只增加引用计数、共享底层字节数组（零拷贝），避免复制 1000 份内存。
  - **背压信号 `channel.isWritable()`**：每个 Channel 有写缓冲区高/低水位线（默认 64KB/32KB）；遇到慢连接（网络差读得慢），待发送队列积压超过高水位时 `isWritable()` 变为 `false`，用于监控或限流防 OOM。
- **在 EchoFrame 中的落地**：
  - `NettyService` 拆出 **4 组线程池**（Boss / Worker / `messageGroup` / `preparationPool`），用 `DanmakuSendQueue` 控单连接并发与有序性，用 `RoomBatchBroadcaster` 按 **EventLoop 分片** + `100ms/50条/16KB` 批量广播弹幕。

### 4. RocketMQ —— 异步削峰与解耦消息中间件
- **核心底层原理**：
  - **架构角色**：`NameServer`（无状态路由注册中心）、`Broker`（消息存储与转发，写入 `CommitLog` 顺序写盘 + `ConsumeQueue` 逻辑索引）、`Producer`（生产者）、`Consumer`（消费者组，同组内负载均衡消费）。
  - **消息可靠性（至少一次投递 At-Least-Once）**：生产者等待 Broker 返回 `SendStatus.SEND_OK` 才算投递成功；消费者必须显式返回 `CONSUME_SUCCESS` 才会推进消费位点（Offset），返回 `RECONSUME_LATER` 或调用 `sendMessageBack()` 会进入延迟重试队列（默认最多重试 16 次后进死信队列 DLQ）。
  - **工程推论**：因为网络超时、重试与 Rebalance 的存在，**RocketMQ 必然会出现重复消费**，业务消费端**必须实现幂等**！
- **在 EchoFrame 中的落地**：
  - 发弹幕时先异步投递 `tianmu-topic`（3s Broker 超时 + 4s Future 超时兜底），收到 `SEND_OK` 才广播；消费端批量拉取 50 条交 `BulletWriteScheduler` 按视频 20ms 合并落库，失败的个体经 `sendMessageBack` 重试，成功项与已提交项靠 `bullet_id` + `deleted_bullet` 保证严格幂等。

### 5. Canal 1.1.7 —— 基于 MySQL Binlog 的增量数据订阅组件
- **核心底层原理**：
  - **伪装 MySQL Slave**：Canal Server 向 MySQL 发送 `dump` 协议拉取 `ROW` 模式 Binlog（记录每行改前 `beforeColumns` 与改后 `afterColumns`），解析成结构化事件，供 Canal Client 拉取。
  - **拉取与确认语义**：`getWithoutAck(batchSize)` 拉取一批事件 → 业务处理完调 `ack(batchId)` 推进位点；中途异常调 `rollback(batchId)` 让下次从原位点重放。
  - **为什么优于业务双写？** 业务代码里“写完 MySQL 再写 Redis/ES”，只要应用宕机或下游超时就会出现 DB 成功但缓存/搜索漏更；而 Canal 订阅已提交的 Binlog，把同步职责彻底解耦，天然保证最终一致性且只感知**真正提交成功**的变更。
- **在 EchoFrame 中的落地**：
  - `CanalClient` 守护线程监听 6 张表（`user/video/video_stats/user_stats/bullet/comment`），对批次内的 `video_stats` 更新合并去重并设置删除顺序屏障，同步刷新 Redis 热点 Hash、ES 索引及 Agent 向量预热任务。

### 6. Elasticsearch + IK & MinIO —— 检索与对象存储担当
- **Elasticsearch + IK**：基于 Lucene **倒排索引**（词项 → 文档 ID 列表），配合中文 **IK 分词器**实现视频标题与用户昵称的高效模糊匹配；因为 ES 写入是近实时（默认 1s refresh）且经 Canal 异步同步，存在短暂延迟，`SearchController` 检索命中后会回查 MySQL 过滤状态。
- **MinIO（兼容 S3 协议）**：专门存视频、封面等大体积非结构化二进制文件，避免塞爆 MySQL 或占满应用服务器磁盘。支持 **Presigned POST** 客户端直传（流量不经应用服务器）、服务端零下载合并 **`composeObject`**、以及按字节偏移量读取的 **HTTP `Range`** 流式播放。

---

## 1.3 17 张核心数据库表设计精要

打开 [business-schema.sql](../EchoFrame/deploy/site/business-schema.sql#L1-L194)，不要死记字段，按 **5 个设计思想** 掌握全部 17 张表：

| 设计分组 | 涉及表名 | 关键行号 | 核心设计意图（面试怎么讲） |
| :--- | :--- | :--- | :--- |
| **1. 动静分离（冷热拆表）** | `user` + `user_stats`<br>`video` + `video_stats` | [L74-L132](../EchoFrame/deploy/site/business-schema.sql#L74-L132) | 标题/简介/头像等低频大字段放主表；`view_count`、`bullet_count`、`coin_count` 等高频计数器拆到窄表，减少主表行锁争抢与 Buffer Pool 脏页。重点关注 `video_stats.bullet_revision`（[L124](../EchoFrame/deploy/site/business-schema.sql#L124)）和 `user_stats.last_online_reward_date`（[L96](../EchoFrame/deploy/site/business-schema.sql#L96)）。 |
| **2. 唯一索引防并发重入** | `like`、`favorite`、`coin` | [L25-L31](../EchoFrame/deploy/site/business-schema.sql#L25-L31), [L42-L48](../EchoFrame/deploy/site/business-schema.sql#L42-L48), [L66-L72](../EchoFrame/deploy/site/business-schema.sql#L66-L72) | 三张表全部建立 `UNIQUE KEY (user_id, video_id)`，在数据库引擎层兜底拦截并发重复点赞/收藏/投币。 |
| **3. 弹幕双索引 + 墓碑防复活** | `bullet`、`deleted_bullet` | [L7-L17](../EchoFrame/deploy/site/business-schema.sql#L7-L17), [L163-L169](../EchoFrame/deploy/site/business-schema.sql#L163-L169) | `idx_bullet_video_playback(video_id, playback_time, bullet_id)` 精准支撑 60 秒窗口游标分页；`deleted_bullet` 只存 `bullet_id` + 64 位 SHA-256 `payload_hash`（不保留被删违规原文），阻止 MQ 重试复活已删弹幕。 |
| **4. 分布式上传租约表** | `upload_session`、`file` | [L50-L57](../EchoFrame/deploy/site/business-schema.sql#L50-L57), [L135-L152](../EchoFrame/deploy/site/business-schema.sql#L135-L152) | 用 `status`（`CHECK` 约束 `UPLOADING/MERGING/COMPLETE`）+ 单调递增 `fence` + `lease_until` 实现无长事务的并发安全分片合并；`size_bytes` 设 `CHECK (1..3GB)`。 |
| **5. 社区辅助与异步值守** | `category`、`comment`、`follow`、`user_video_history`、`comment_watch_plan`、`comment_watch_item` | [L19-L23](../EchoFrame/deploy/site/business-schema.sql#L19-L23), [L33-L40](../EchoFrame/deploy/site/business-schema.sql#L33-L40), [L59-L64](../EchoFrame/deploy/site/business-schema.sql#L59-L64), [L154-L194](../EchoFrame/deploy/site/business-schema.sql#L154-L194) | `user_video_history` 用复合主键 `(user_id, video_id)` + `ix_history_recent` 支持幂等续播；`comment_watch_item` 用 `reply_id UNIQUE` 保自动回复幂等。 |

---

# 第 2 章（EF-5）：统一会话鉴权、热点缓存与高并发一键三连

## 2.1 业务痛点：朴素 CRUD 会踩的 4 个雷
1. **纯 JWT 无法踢下线**：用户异地登录、改密码或被封号后，未过期的旧 JWT 依然有效。
2. **水平越权（IDOR）**：接口请求体携带 `userId`，若直接信前端参数，恶意用户改包就能帮别人投币或删视频。
3. **热点视频缓存穿透与脏读**：随机不存在的 `videoId` 打穿缓存直击 MySQL；创作者改完标题后，热点缓存未失效导致用户读到旧标题。
4. **高并发一键三连重复写入与硬币扣成负数**：两个并发请求同时通过 `exists()` 检查，或在余额剩 1 枚硬币时同时给两个视频投币，导致重复记录或 `coin_count = -1`。

## 2.2 核心执行流程图

```mermaid
sequenceDiagram
    participant C as 客户端
    participant I as JWTInterceptor
    participant Auth as SessionAuthentication
    participant R as Redis
    participant V as VideoServiceImpl
    participant DB as MySQL

    rect rgb(235, 245, 255)
        Note over C,R: 1. 统一鉴权与防越权 (HTTP & WS 共享 SessionAuthentication)
        C->>I: 请求 /api/video/tripleAction (Header: Authorization)
        I->>I: L46 removeAttribute 清空残留身份
        I->>Auth: L65 authenticate(token)
        Auth->>Auth: L14-19 剥 Bearer · 长度<=8192 · JwtUtil.parse 验签
        Auth->>R: L21 GET userId，精确比对 token.equals(redisVal)
        Auth-->>I: 返回 userId → L67 setAttribute(CurrentUser.ATTRIBUTE)
    end

    rect rgb(240, 250, 240)
        Note over C,DB: 2. 视频详情页 (防穿透 + 热点分级 + sourceVersion 校验)
        C->>V: videoDetail(videoId)
        V->>V: L201 BitMapBloomUtil.contains(videoId) 防穿透
        V->>DB: L206 查 video (确认 isDelete=0 & status=2)
        V->>DB: L210 UPDATE video_stats SET view_count=view_count+1
        V->>R: L213-214 校验 videoDetails:{id} 存在且 sourceVersion == updateTime
        alt 命中有效热点缓存
            R-->>V: L215-216 续期3天 → hotVideoDetail() 读 Hash + 实时查个人三连/关注
        else 未命中或版本变化
            V->>DB: L226 publicVideoDetail() 回源查详情
            V->>R: L242-264 若 viewCount>=100 写 Hash(含 sourceVersion) + 3天TTL
        end
    end

    rect rgb(255, 245, 235)
        Note over C,DB: 3. 一键三连 (@Transactional + 唯一键 + SQL原子扣币)
        C->>V: tripleAction(videoId, suppliedUserId)
        V->>V: L352 currentUser.requireMatchingUser() 防越权
        V->>DB: L364-368 查 hasLiked/hasFavorite/hasCoined (支持补齐式三连)
        V->>DB: L376-415 分别插入 like/favorite/coin (捕获 DuplicateKeyException 回滚)
        V->>DB: L417 UPDATE user_stats SET coin_count=coin_count-1 WHERE user_id=? AND coin_count>0
        V->>DB: L429 单条 SQL 合并更新 video_stats 统计
    end
```

## 2.3 必看源码逐段拆解

### ① 登录签发、CAS 密码无感升级与统一鉴权
- **[UserServiceImpl.java:L168-202](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L168-L202)**（密码登录）：
  - **L180-188**：新密码使用加随机盐的 PBKDF2（`PasswordHashes.encode`）。若命中旧版哈希（`PasswordHashes.legacy(stored)`），执行条件更新 `baseMapper.upgradePassword(userId, stored, replacement)`（SQL 带 `WHERE password = #{stored}`）。若更新返回 0 行（说明并发有请求改了密码），重新查库校验，绝不把并发改好的新密码覆盖掉！
  - **L197-198**：生成 JWT 后执行 `redis.opsForValue().set(userId, token, JWT_TIME_OUT, TimeUnit.DAYS)`，新登录直接覆盖旧 Token 实现**单点互踢**。
- **[JWTInterceptor.java:L45-72](../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L72)** & **[SessionAuthentication.java:L13-23](../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)**：
  - `JWTInterceptor` 由 [WebConfig.java:L15-18](../EchoFrame/src/main/java/com/orangecode/tianmu/config/WebConfig.java#L15-L18) 注册拦截 `/**`。先清空属性（L46），区分放行三类路径（`/api/media/`、Agent 服务 Token 路径、`excludePaths`），其余路径走 `SessionAuthentication.authenticate(token)`。
  - `SessionAuthentication` 校验长度上限 `8192`（防恶意超大 Header 耗 CPU 验签）、正则校验 `subject` 为正整数、最后 `token.equals(redis.get(subject))` 精确比对。失败返回 HTTP `401`。
- **[CurrentUser.java:L16-27](../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L16-L27)**：
  - `requireMatchingUser(suppliedUserId)` 强制核对前端参数与拦截器注入的 `ATTRIBUTE` 一致，彻底堵死水平越权。

### ② 视频详情热点缓存与事务提交后删缓存
- **[FullSyncVideoToBloom.java:L23-34](../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToBloom.java#L23-L34)** & **[VideoServiceImpl.java:L161](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L161)**：
  - 启动时通过 `CommandLineRunner` 全量预热 `videoId` 到本地 `BitMapBloomUtil`，投稿时增量 `add`。
- **[VideoServiceImpl.java:L198-306](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198-L306)**：
  - L201 布隆过滤器拦截不存在的 ID；L206 查库确认已发布；L210 原子自增 `view_count`；L213-214 校验 Redis Key 存在**且 `sourceVersion == video.updateTime.getTime()`**；L242 仅当 `viewCount >= 100` 才写入 Redis Hash 并设 3 天 TTL；`hotVideoDetail`（L270-306）只从 Hash 读公共字段，个人互动状态（三连、关注）仍按当前用户实时查询。
- **[CreatorWorkspace.java:L47, L120-127](../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L47)**（极精妙的缓存防脏读配合！）：
  - 创作者编辑/下架/删除视频时，用 `update_time = GREATEST(CURRENT_TIMESTAMP(3), TIMESTAMPADD(MICROSECOND, 1000, update_time))` **强制时间戳至少递增 1ms**（避免同一毫秒内两次修改导致 `sourceVersion` 不变！）；
  - 通过 `TransactionSynchronizationManager.registerSynchronization` 注册 **`afterCommit()`** 回调删除 `videoDetails:{videoId}`——绝不在事务未提交前删缓存（否则并发读会把未提交前的旧数据重新写回缓存）。

### ③ 一键三连的高并发事务保护
- **[VideoServiceImpl.java:L346-433](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L346-L433)**：
  - `@Transactional(rollbackFor = Exception.class)`：显式指定 `rollbackFor = Exception.class`（Spring 默认只对 `RuntimeException`/`Error` 回滚，遇到受检异常不会回滚）。
  - L364-368 预查 `hasLiked / hasFavorite / hasCoined` 支持“补齐式三连”，且仅在 `!hasCoined` 时预判硬币余额。
  - L376-415 分别插入三表，依赖 [business-schema.sql](../EchoFrame/deploy/site/business-schema.sql#L29) 的三组 `UNIQUE KEY (user_id, video_id)` 拦截并发穿透 `exists()` 的请求，捕获 `DuplicateKeyException` 转抛 `BusinessException("互动状态已变化，请刷新后重试")` 触发整单回滚。
  - L417-419 原子扣币：`UPDATE user_stats SET coin_count = coin_count - 1 WHERE user_id = ? AND coin_count > 0`。靠 InnoDB 行锁序列化同一用户的并发投币，影响行数为 0 时抛 `USER_COIN_ERROR` 回滚前面所有插入。

## 2.4 设计取舍与源码真实边界（面试深挖加分点！）

| 维度 | 当前实现 | 真实局限 / 进阶改进思路（主动讲出来极加分） |
| :--- | :--- | :--- |
| **热点详情页成本** | `videoDetail()` 在查 Redis 前仍查了一次 `video`（为拿 `updateTime` 核对 `sourceVersion`）并直接 `UPDATE video_stats.view_count + 1`（[L206-210](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L206-L210)） | 爆款视频万级 QPS 时，`video_stats` 单行行锁会成为瓶颈。改进：播放数改 Redis `INCR` 缓冲 + 定时/MQ 批量刷库（需权衡数秒延迟与宕机丢增量风险）；静态元数据靠 Canal + `afterCommit` 删缓存，热路径彻底不碰 DB。 |
| **本地布隆过滤器** | `BitMapBloomUtil` 存在单机 JVM 内存中（[FullSyncVideoToBloom.java:29](../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToBloom.java#L29)） | 多实例集群部署时，机器 A 新投稿写入本地布隆，机器 B 查详情会被误判不存在！改进：换用 Redisson 分布式布隆过滤器（`RBloomFilter`）或 RedisBloom 模块。 |
| **注册锁范围陷阱** | `UserServiceImpl.register()`（[L135](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L135)）外层 `@Transactional`，内层 `saveUserAndGenerateToken()` 用 `synchronized (account.intern())`（[L415-445](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L415-L445)），且 `user.email` 没建 `UNIQUE KEY` | 经典 Spring 坑：**锁在事务提交前释放**！线程 B 抢到锁时线程 A 尚未 commit，查库仍为空，且多机部署下 JVM 锁完全失效。改进：给 `user.email` 加数据库 `UNIQUE KEY` 兜底 + 分布式锁提到事务外部。 |

## 2.5 EF-5 故障推演与三层面试追问
1. **单点登录失效路径**：JWT 仍在有效期内，但用户在新设备重新登录刷新了 Redis，旧设备的请求会走到哪一行停止？如果此时需求改为“支持手机+PC 同时在线，但改密码全部踢下线”，Redis 结构怎么改？
2. **并发三连冲突**：两个完全相同的三连请求同时通过了 L364-366 的 `exists()`，后写入的一方数据库层会发生什么？为什么不直接删掉前面的 `exists()` 只留 `catch (DuplicateKeyException)`？
3. **跨视频抢 1 枚硬币**：用户只剩 1 枚硬币，同时给视频 A、视频 B 点三连，哪一步最终裁决成败？失败事务里此前已经成功插入的 `like`、`favorite`、`coin` 行如何处理？如果同类内部用 `this.tripleAction()` 调用，事务还会生效吗？

---

# 第 3 章（EF-1）：Netty 高并发弹幕实时广播全链路

## 3.1 业务痛点：朴素 WebSocket 广播为什么会在千人同房时雪崩？
1. **在 I/O 线程做业务查库/查缓存**：若在 Netty `workerGroup` 线程里直接查 Redis 鉴权、查 MySQL 校验视频、发 MQ，只要 Redis 或 MySQL 抖动 100ms，该 EventLoop 负责的几百条长连接会全部假死断连。
2. **传统 `ChannelGroup` 逐条广播**：1000 人房间每秒发 250 条弹幕 = 每秒 25 万次 `writeAndFlush`，如果不合并批次、且多个业务线程跨线程向同一批 Channel 写数据，会产生剧烈的线程上下文切换、事件队列竞争与 TCP 小包风暴。
3. **异步发送乱序与客户端刷屏打爆内存**：客户端连续发弹幕 A、B，如果全异步并发发 MQ，B 可能比 A 先收到 `SEND_OK` 导致屏幕上 B 跑在 A 前面；恶意客户端狂发超大帧或高频刷屏会撑爆服务端队列。

## 3.2 四组线程池隔离与完整线程切换时序图

`EchoFrame` 在 [NettyService.java](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L88) 中精心划出了 **4 组线程 + 1 组广播刷盘定时器**，各司其职：

| 线程池 / 执行器 | 源码位置 | 线程数与队列 | 唯一职责 |
| :--- | :--- | :--- | :--- |
| **`bossGroup`** | [NettyService:44](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44) | 1 个 NIO 线程 | 监听 `:9101` 接收新 TCP 连接 |
| **`workerGroup`** | [NettyService:46](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L46) | `CPU * 2` 个 NIO EventLoop | 编解码、心跳、流量整形、**按分片执行房间广播写回 Socket** |
| **`messageGroup`** (`danmaku-business`) | [NettyService:81-85](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L85) | 16 线程，每线程上限 1024 任务（满则拒并计数） | `WebSocketHandler` 绑定此组，作为每条连接的**单线程协调器**（管队列、状态、`preparing` 标志、触发排空） |
| **`preparationPool`** (`danmaku-prepare`) | [NettyService:86-87](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L86-L87) | 16 线程 + 有界队列 `ArrayBlockingQueue(1024)` | 执行所有**阻塞/耗时准备**：JSON 解析、Redis 鉴权、MySQL 视频校验、提交 RocketMQ 异步发送 |
| **`danmaku-room-flush`** | [RoomBatchBroadcaster:57-59](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L57-L59) | 2 个守护定时线程 | 驱动每房间 `100ms` 批量刷盘定时器与 `1000ms` 在线人数节流定时器 |

```mermaid
sequenceDiagram
    participant C as 播放器客户端
    participant W as workerGroup<br/>(Socket EventLoop)
    participant B as messageGroup<br/>(连接协调器)
    participant P as preparationPool<br/>(16线程业务准备)
    participant MQ as RocketMQ Broker
    participant RB as RoomBatchBroadcaster<br/>(房间缓冲 & 定时器)
    participant SW as 各接收者 EventLoop<br/>(Shard 分片)

    C->>W: 发送 TextWebSocketFrame (含 authorization/content)
    W->>W: Pipeline: Idle(60s)→HTTP→WS协议→限速1MB/s→打接收时间戳
    W->>B: 移交 WebSocketHandler.channelRead0 (L53)
    B->>B: 校验 <=16KB → DanmakuSendQueue.offer() 三级准入(32/512/1024)
    B->>P: drain() 取出槽位 (受 asyncWindow=2 限制) → submitPreparation()
    P->>P: 解析JSON → Redis鉴权 → MySQL查视频已发布 → 生成雪花bulletId
    P->>MQ: producer.sendMessageAsync("tianmu-topic", payload)
    P->>B: finally: finishSend(preparationDone=true) 释放 preparing 标志，可准备下一条
    MQ-->>B: Broker 返回 SEND_OK 回调 → finishSend(outcome) 切回协调器
    B->>B: sends.complete() → emitReady() 按入队顺序释放队头 outcome
    B->>RB: broadcasts.append(roomId, output) 加入房间 pending 队列
    Note over RB: 触发刷盘条件三选一：<br/>1. 达 50 条 (maxItems)<br/>2. 达 16KB (maxBytes)<br/>3. 首条入队满 100ms (windowMs)
    RB->>SW: flush() 拼接 {"type":5,"data":[...]} → 按 EventLoop 分片提交写任务
    SW->>SW: 各 EventLoop 遍历自己名下 channels，frame.retainedDuplicate() 零拷贝写出
    SW-->>C: 批量推送给房间内所有观众
```

## 3.3 必看源码逐段拆解

### ① Netty 启动参数、Pipeline 顺序与优雅停机 👉 [NettyService.java](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L104-L166)
- **TCP 参数调优（L108-113）**：`SO_BACKLOG=1024`（全连接队列）、`TCP_NODELAY=true`（禁用 Nagle 算法，降低实时弹幕小包延迟）、`SO_KEEPALIVE=true`、读写缓冲区各 `1MB`。
- **Pipeline 精准排布（L133-144）**：
  1. `IdleStateHandler(60, 0, 0, SECONDS)`：60 秒没收到客户端数据触发 `READER_IDLE` → `WebSocketHandler` 发出 `PingWebSocketFrame` 保活（[WebSocketHandler:286-287](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L286-L287)）；
  2. `HttpServerCodec` + `HttpObjectAggregator(65536)` + `WebSocketServerProtocolHandler("/ws/bulletScreen", ..., checkStartsWith=true)`：完成 HTTP 升级 WebSocket 握手；
  3. `ChannelTrafficShapingHandler(1MB/s, 1MB/s)`：单连接读写带宽整形防恶意灌水；
  4. `HANDOFF_TIMER`：记录帧在 I/O 线程到达的纳秒戳，用于精确观测 `WS_QUEUE` 排队延迟；
  5. `pipeline.addLast(executor, new WebSocketHandler(...))`：**核心一句！**把 `WebSocketHandler` 显式绑定到 `messageGroup` 上，使其不占用 Socket EventLoop。
- **优雅停机顺序（L147-166）**：先关 `serverChannel` 停接新连接 → 排空 `preparationPool`（最多等 5s，保证正在准备的任务能把结果交回协调器）→ `roomBroadcasts.close()` 刷出残留弹幕并关连接 → 依次关闭 `messageGroup` → `workerGroup` → `bossGroup`。

### ② 帧内鉴权、显式投影与单连接协调器 👉 [WebSocketHandler.java](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L52-L297)
- **游客可看、发弹幕逐帧鉴权（L138-151, L275-285）**：
  - 握手成功（`HandshakeComplete`）时校验 URL 正则 `/ws/bulletScreen/[1-9][0-9]{0,18}`，将 `roomId` 存进 `Channel.attr(ROOM)` 并加入广播房间——**游客无需 Token 即可接收公开弹幕**；
  - 因为浏览器原生 `WebSocket` API 无法自定义 HTTP `Authorization` 请求头，发送弹幕时把 Token 放在 JSON 帧的 `authorization` 字段，每次发送在 `preparationPool` 中调 `SessionAuthentication.authenticate()` 校验；
  - **L164-169 显式字段投影**：手动 `new SendBulletRequest()` 只拷贝业务字段，由服务端生成雪花 `bulletId` 和服务端 `createTime`，**杜绝客户端伪造时间戳或把 Token 泄漏进 MQ 和广播帧**！
- **防止错误提示超车广播（L264-271）**：`reply()` 显式切到 `ctx.channel().eventLoop().execute(...)` 写出，保证与广播帧在同一 EventLoop 上顺序出站。

### ③ 三级准入流控与单连接保序窗口 👉 [DanmakuSendQueue.java](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L11-L120)
- **三级配额防爆内存（L12, L25-54, L66-71）**：
  - 单连接上限 `MAX_PER_CONNECTION = 32`；
  - 单房间上限 `MAX_PER_ROOM = 512`（来自 `NettyService:39`）；
  - 进程全局上限 `MAX_OUTSTANDING = 1024`（来自 `NettyService:38`）；
  - 任一配额满立即返回 `Offer.REJECTED` 并回提示 `"弹幕发送过快，请稍后重试"`。
- **滑动窗口并发 + 队头严格保序（L57-112）**：
  - `pending`（等待准备队列）和 `active`（已发出在途窗口，上限 `asyncWindow = 2`，即单连接最多同时 2 条在等 MQ 确认）；
  - 即使第 2 条比第 1 条更早收到 MQ 的 `SEND_OK`，`complete()`（L80-88）只把回调挂到对应 `Send.outcome`，而 **`emitReady()`（L91-112）只消费队头 `active.peekFirst()`**：如果队头 `outcome == null`（第 1 条还没回来），立刻返回等待！等第 1 条回来后，循环一次性按顺序把第 1、第 2 条依次推给广播器并释放配额。
  - **断连不丢已发弹幕（L114-119）**：`close()` 只清空未提交的 `pending` 并归还配额；已经发出到 MQ 的 `active` 在途请求仍可按序完成广播。

### ④ EventLoop 分片零锁广播与批量刷盘 👉 [RoomBatchBroadcaster.java](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L70-L370)
这是整个 `EchoFrame` 最亮眼的并发代码，务必亲眼读懂这 **4 个绝招**：
1. **按 EventLoop 分片（`Shard`，L73-115, L141-175）**：
   - 每个 `Room` 内维护 `Map<EventLoop, Shard> shards`，同一个 EventLoop 上的所有房间观众归入同一个 `Shard`；
   - **`shard.channels` 只允许归属的那个 EventLoop 线程增删和遍历**（通过 `shard.loop.execute(...)` 投递 `join`/`leave`/`write`）！于是广播写数据时**完全不需要锁 `channels` 集合**，且把千个连接的写入均匀分散给 `CPU * 2` 个 I/O 线程并行执行！
2. **零拷贝广播（L94-109）**：
   - 每个 Shard 只需把批量 JSON 字节数组包装成 1 个 `TextWebSocketFrame(Unpooled.wrappedBuffer(payload))`，遍历 `channels` 时对每个连接执行 `channel.writeAndFlush(frame.retainedDuplicate())`（只加引用计数不拷贝字节），`finally` 里执行一次 `frame.release()` 释放初始引用，彻底杜绝堆外内存泄漏。
3. **三条件批量刷盘 + `generation` 防过期定时器（L207-244, L336-340）**：
   - 单条弹幕先拼进 `room.pending`，满足任一条件立刻 `flush(room)`：① 加新弹幕会超 `maxBytes (16KB)`（先刷旧批）；② 条数达 `maxItems (50)`；③ 首条入队后 `windowMs (100ms)` 定时器到期。
   - **细节杀招**：每次 `flush`/`discard` 都会自增 `++room.generation`（L337）；定时任务拿到 `synchronized(room)` 后先校验 `room.generation == generation`（L235），防止“条数已触发 flush 并开启新一轮批次时，上一轮刚过期的定时任务误把新批次提前刷掉”！
4. **在线人数 1s 防抖与慢连接背压观测（L125-138, L306-329, L358-366）**：
   - 观众频繁进出房间时，在线人数消息 `{"type":1,"data":N}` 通过 `scheduleOnline()` 合并为**最多每秒推送 1 次**；
   - `ShardWrite.write()` 在写入前检查 `!channel.isWritable()` 累计 `blocked` 计数，并在 `Broadcast.complete()` 里汇总全链路 10 段耗时，超阈值打结构化慢日志 `danmaku_slow`。

## 3.4 压测拐点解读与设计取舍
结合历史压测记录（[弹幕链路优化与压测记录.md](echoframe-history/弹幕链路优化与压测记录.md#L7-L30)，注意该实验含当时未提交改动，单机同跑客户端与中间件，不直接等同线上生产吞吐）：
- 单房 1,000 连接压测下，`250 条/s` 档位（持续 30s 共 7,500 条，理论下行投递需求 750 万次，实测全部送达与落库）10 个采样连接 P95 为 `420ms`；
- 升至 `300 条/s` 时全部送达但 P95 飙升至 `4,016ms`（排队开始积压）；
- 升至 `400 条/s` 时触发 `115` 次准入/任务拒绝与 16 连接断开——清晰体现了**有界队列 + 快速失败（Fail-Fast）保护系统不 OOM** 的工程取舍。

## 3.5 EF-1 故障推演与三层面试追问
1. **先发 MQ 还是先广播？**：当前流程是 **先异步发 MQ，收到 `SEND_OK` 才进 `RoomBatchBroadcaster`**。如果 Broker 实际收到了消息，但网络抖动导致 `RocketMQProducer` 4 秒超时回调失败，此时观众屏幕和 MySQL 数据库分别是什么状态？这种不一致能否接受，为什么？
2. **慢连接与背压**：房间里有 999 个高速观众和 1 个弱网慢连接（`channel.isWritable() == false`），因为同一个 `Shard` 的 EventLoop 在顺序遍历 `channels`，这个慢连接会阻塞其他 999 个人吗？持续积压会带来什么内存风险，如何改造保护？
3. **保序窗口代价**：`DanmakuSendQueue` 的 `asyncWindow = 2`，如果单连接发送的第 1 条弹幕在 MQ 侧慢了 3 秒，第 2 条 10ms 就回来了，第 2 条会怎样？如果业务能容忍微弱乱序，把 `asyncWindow` 调大或取消队头阻塞，会带来什么利弊？

---

# 第 4 章（EF-2）：RocketMQ 异步削峰、按视频合并落库与窗口版本缓存

## 4.1 业务痛点：为什么不能“MQ 来一条就 `INSERT` 一条”？
1. **MySQL 写入放大与热点视频行锁争抢**：热门视频每秒 250 条弹幕，如果 4 个消费线程并发逐条 `INSERT bullet` + `UPDATE video_stats SET bullet_count = bullet_count + 1`，不仅有 250 次独立事务刷盘开销，4 个线程还会疯狂争抢同一行 `video` / `video_stats` 排他锁，导致吞吐断崖下跌。
2. **毒丸消息拖垮整批**：批处理里只要混入 1 条非法消息（如视频已被删除或载荷冲突），整批事务回滚，如果直接返回 `RECONSUME_LATER`，另外 49 条正常弹幕也会反复重放甚至卡死队列。
3. **MQ 重试“复活”已被管理员删除的弹幕**：弹幕刚落库就被创作者删除，结果因网络抖动消费 ACK 丢失、MQ 重新投递同一条消息——如果只查 `bullet` 表有没有 `bullet_id`，发现不存在就会**把违规弹幕重新插回数据库**！
4. **历史弹幕一次性拉取过大 + 缓存与新弹幕竞态**：几万条弹幕不能一次全返回；分页如果每页都缓存 Redis，恶意传不同游标会制造无限 Key 打爆内存；如果查库中途有新弹幕写入，把旧查询结果写回 Redis 会造成长期脏缓存。

## 4.2 异步落库与历史窗口读完整链路图

```mermaid
flowchart LR
    subgraph Prod["生产端 (Netty 准备池)"]
        P["RocketMQProducer.sendMessageAsync\nBroker超时3s + Future.orTimeout 4s"]
    end

    subgraph MQ["RocketMQ (tianmu-topic)"]
        Q["Broker Queue"]
        Retry["延迟重试队列\n(sendMessageBack)"]
    end

    subgraph Cons["消费与按视频合并调度"]
        C["RocketMQConsumer\n4线程 · 批量拉取50 · pullInterval 200ms"]
        S["BulletWriteScheduler (4个writer线程)\n按 videoId 分队列 · 20ms 合并窗口\n单视频 queue.writing=true 串行写"]
        Deg["批失败捕获数据异常 → 逐条降级隔离"]
    end

    subgraph DB["MySQL (READ_COMMITTED)"]
        Lock["TreeSet 排序 FOR UPDATE 锁 video 行"]
        Idem["查 deleted_bullet 墓碑 + bullet 已有行"]
        Ins["JDBC batchUpdate (rewriteBatchedStatements)\n+ 原子递增 bullet_count & bullet_revision"]
    end

    subgraph Read["历史弹幕读 (BulletWindows)"]
        W["60s 桶 + LIMIT 501 游标分页\n仅缓存首页 (TTL 10m)\n查库前后双校验 bullet_revision"]
    end

    P --> Q --> C --> S --> Lock --> Idem --> Ins
    S -. "IllegalArgument / DataIntegrity" .-> Deg -. "单条失败" .-> Retry
    C -. "队列满/30s超时" .-> Q
    Ins -. "递增 bullet_revision" .-> W
```

## 4.3 必看源码逐段拆解

### ① 生产者双超时兜底与消费者精准部分重试
- **[RocketMQProducer.java:L22-40](../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22-L40)**：
  - `asyncSend(topic, message, callback, 3000)` 设 3s 发送超时，且仅当 `SendStatus.SEND_OK` 才完成 Future；
  - **L39 `outcome.orTimeout(4, TimeUnit.SECONDS)`**：防止客户端底层偶发丢失回调导致 `DanmakuSendQueue` 的准入名额永久泄漏！
- **[RocketMQConsumer.java:L40-93](../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L40-L93)**：
  - `prepareStart()` 定制 `DefaultMQPushConsumer`：单次消费批最大 50、单次拉取 50、消费线程 4 个、拉取间隔 `200ms`；
  - L66-76：把解码成功的批量提交给 `BulletWriteScheduler.submit(events)` 并阻塞等待 `CompletableFuture.allOf(...).get(30, SECONDS)`。**精准区分失败类型**：
    - 批内某几条写失败（如单条数据异常）→ 遍历 `failed` 调用 **`consumer.sendMessageBack(...)`** 送回延迟重试队列，全部送回成功后才返回 `CONSUME_SUCCESS`（正常消息无需重复消费！）；
    - 若写队列满（`RejectedExecutionException`）、等 30s 超时、或 `sendMessageBack` 本身失败 → 返回 **`RECONSUME_LATER`** 整批重试，绝不丢消息。

### ② 按视频 20ms 合并调度与毒丸隔离 👉 [BulletWriteScheduler.java](../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L26-L185)
- **原子准入（L60-82）**：总容量 `MAX_OUTSTANDING = 400`，单视频上限 `MAX_PER_VIDEO = 200`。先校验整批能否放得下，放不下直接抛 `RejectedExecutionException`（不放一半，保证原子准入）。
- **单视频串行 + 20ms 攒批（L84-107, L177-184）**：
  - 4 个 `danmaku-writer` 守护线程从 `videos`（`LinkedHashMap<Long, VideoQueue>`）取任务；
  - 若某视频 `queue.writing == true` 直接跳过——**保证任意时刻同一个 `videoId` 最多只有 1 个线程在写 MySQL**，把热门视频上的 `video` / `video_stats` 行锁竞争降到零！
  - 若 `pending.size() < 50` 且首条等待未满 `MERGE_NANOS (20ms)`，精准计算最小 `waitNanos` 休眠等待攒批；满 50 条或满 20ms 立即取出整批执行；释放时把仍有残留的队列重新放回 `LinkedHashMap` 尾部，兼顾多视频公平调度！
- **毒丸消息隔离（L138-151）**：整批调用 `ingestion.persistBatch(events)`；若捕获 `IllegalArgumentException` 或 `DataIntegrityViolationException`（整批事务已回滚），立刻降级为**逐条调用 `ingestion.persist(event)`**，好消息落库返回 `true`，坏消息返回 `false` 交给 `RocketMQConsumer` 单独处理。

### ③ `READ_COMMITTED` + 排序加锁 + 墓碑表幂等落库 👉 [BulletIngestionService.java](../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L132) & [DeletedBullets.java](../EchoFrame/src/main/java/com/orangecode/tianmu/application/DeletedBullets.java#L10-L22)
这是 MySQL 事务与并发的教科书级代码，务必细读以下 6 步：
1. **显式使用 `Isolation.READ_COMMITTED`（L31）**：避开 InnoDB 默认 RR 下的间隙锁，大幅降低批量 `INSERT` 与 `IN (...)` 查询的锁冲突与死锁概率。
2. **批内按 `bulletId` 去重与载荷冲突检测（L40-45）**：同批若出现相同 `bulletId`，用 `DeletedBullets.fingerprint()`（将 `video|user|base64(content)|base64(color)|Double.toHexString(position)` 算 SHA-256）核对载荷，一致则静默去重，不一致抛冲突异常。
3. **按 `videoId` 升序加排他锁（L47-56）**：用 `TreeSet<Long>` 排序后依次执行 `SELECT video_id FROM video WHERE video_id=? AND is_delete=0 FOR UPDATE`。注意 [CreatorWorkspace.deleteFeedback](../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86) 删除弹幕时也抢这把完全相同的 `video` 行锁！同一加锁顺序显著降低与删除/下架视频的交叉死锁风险。
4. **三道幂等与合法性校验（L59-86）**：
   - **查墓碑表 `deleted_bullet`（L60-61, L71-72）**：如果该 `bullet_id` 已被删除，且 `payload_hash` 与当前消息指纹一致 → **静默跳过（防止 MQ 重试把已删弹幕复活！）**；若指纹不同说明 ID 冲突，抛异常拒绝；
   - **查视频与用户存在性（L73-75）**；
   - **查 `bullet` 已有行（L63-64, L76-84）**：若数据库已有同 `bullet_id` 记录，逐字段核对 `video_id/user_id/content/color/playback_time`，完全一致则幂等跳过，否则抛冲突异常。
5. **批量写入 + 双检锁列类型探测（L88-103, L115-126）**：用 `volatile String timestampType` 双重检查锁兼容 `timestamp`/`datetime` 列，调用 `db.batchUpdate(sql, args)` 配合 JDBC `rewriteBatchedStatements=true` 一次刷盘落库。
6. **原子递增计数与缓存版本号（L106-110）**：先 `INSERT INTO video_stats ... ON DUPLICATE KEY UPDATE video_id=video_id` 兜底行存在，再执行 `UPDATE video_stats SET bullet_count = COALESCE(bullet_count,0)+?, bullet_revision = bullet_revision + 1 WHERE video_id = ?`。

### ④ 60 秒窗口游标分页与版本自洽缓存 👉 [BulletWindows.java](../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16-L34) & [BulletServiceImpl.java:L38-70](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L38-L70)
- **为什么不用 `LIMIT offset, 500`？**：深分页 `OFFSET` 会扫描并丢弃前面几万行；[BulletWindows.java:23](../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23) 使用联合索引 `idx_bullet_video_playback(video_id, playback_time, bullet_id)` 做 **Keyset 游标分页**（`playback_time > ? OR (playback_time = ? AND bullet_id > ?)`），多取 1 条（`LIMIT 501`）一次判断 `hasMore`。
- **只缓存第一页（L21, L29-30）**：`boolean first = afterTime == start && afterId == 0`。只缓存每个 60s 桶的首页（`video:{id}:bullets:window:{bucket}`, TTL 10 分钟），防止恶意传任意游标撑爆 Redis Key 空间。
- **查询前后双校验 `revision`（L20, L22, L30）**：
  - 读 Redis 时校验 `cached.version() == version`，不相等说明有新弹幕或删弹幕，自动穿透回库；
  - 查完 MySQL 准备回填 Redis 前，**再次调用 `revision(video) == version`**！如果查库期间刚好有新弹幕落库把 `bullet_revision` 推高了，本次直接放弃写缓存（只返回数据），**彻底杜绝“并发写把旧快照覆盖进 Redis 导致脏缓存存留 10 分钟”的经典竞态**！

## 4.4 EF-2 故障推演与三层面试追问
1. **区分两种“重复”的边界**：如果 RocketMQ 因消费 ACK 失败把同一条消息重新投递给消费者，系统如何保证不重复入库？但如果**用户网络抖动导致前端重试发了一次相同弹幕**（重新经过 `WebSocketHandler:L168` 生成了新的雪花 `bulletId`），当前架构能防重吗？如果要补齐客户端重试幂等，你会怎么设计？
2. **数据库提交成功但消费 ACK 失败**：`BulletIngestionService` 已经提交事务并递增 `bullet_revision`，但在 `RocketMQConsumer` 返回 `CONSUME_SUCCESS` 前进程崩溃。重启后 MQ 重投这 50 条消息，会发生什么？`bullet_count` 和 `bullet_revision` 会多加一次吗？（提示：看 `BulletIngestionService:L87`！）
3. **窗口读中途版本变化**：线程 A 在 `BulletWindows.read()` L20 读到 `version = 10`，接着去查 MySQL；此时线程 B 写入一条新弹幕把 `bullet_revision` 改成 `11`。线程 A 查完 MySQL 后走到 L30 会发生什么？如果删掉 L30 的二次 `revision(video) == version` 校验会有什么后果？

---

# 第 5 章（EF-3）：基于 Canal Binlog 的异构数据最终一致（Redis + ES）

## 5.1 业务痛点：四种“DB 与缓存/搜索一致性”方案对比（高频必考八股）

| 方案 | 做法 | 核心缺陷 |
| :--- | :--- | :--- |
| **1. 业务双写** | 写完 MySQL 后在业务代码里顺手写 Redis / ES | 强耦合；并发写时可能因网络乱序导致旧值覆盖新值；应用在 DB 提交后、写缓存前宕机直接丢同步。 |
| **2. 先删缓存再改 DB** | `DEL Redis → UPDATE DB` | 删完缓存、DB 还没更新完时，并发读把旧数据重新写回缓存，造成长期脏数据。 |
| **3. 延迟双删** | `DEL → UPDATE DB → sleep(500ms) → DEL` | 延迟时间玄学难定；阻塞业务线程或需额外异步定时任务；第二次删失败依然脏。 |
| **4. Canal 订阅 Binlog（EchoFrame 主选）** | 业务只写 MySQL；Canal 消费已提交 Binlog 异步更新 Redis / ES | **业务彻底解耦、只感知已提交变更、失败可按位点重放**；代价是存在毫秒~秒级异步最终一致延迟 + 增加 Canal 运维组件。 |

> **EchoFrame 的组合拳**：对**创作者主动修改/下架/删除视频**这类强敏感变更，采用 **`CreatorWorkspace` 事务 `afterCommit` 主动删缓存 + `sourceVersion` 版本兜底**；对**高频计数（播放/弹幕/点赞/评论）和全站 ES 索引**，交给 **`CanalClient` 异步同步**——把强一致和最终一致按业务敏感度分了级！

## 5.2 Canal 同步与批次屏障流程

```mermaid
flowchart TD
    DB[("MySQL Binlog\n(ROW 格式)")] --> Poll["CanalClient.process() 守护线程\ngetWithoutAck(batchSize=1000)"]
    Poll --> Empty{"batchId==-1 或空？"}
    Empty -- "是" --> Sleep["休眠 5s (IDLE_CHECK_INTERVAL)\n超 30s 发空 ack(-1) 心跳"]
    Empty -- "否" --> Loop["handleMessage() 遍历 entries\n过滤 6 张 MONITOR_TABLES"]
    Loop --> Barrier{"L212: 是 video 表事件\n或 video_stats 非 UPDATE？"}
    Barrier -- "是 (顺序屏障!)" --> Flush1["flushStats(latestStats)\n先刷出之前积攒的统计更新"]
    Barrier -- "否" --> IsStats{"L219: video_stats 的 UPDATE？"}
    IsStats -- "是" --> Coalesce["写入 latestStats.put(schema:videoId, cols)\n同批次多次更新自动合并为最新一条"]
    IsStats -- "否" --> Vec["L225-231: bullet/comment/video 变更\nACK 前通知 FeedbackVectorWork"]
    Vec --> Dispatch["INSERT/UPDATE/DELETE → 刷新 ES 索引"]
    Flush1 --> Dispatch
    Loop --> EndLoop["L240: 批次末尾 flushStats(latestStats)"]
    EndLoop --> Update["updateVideoStats():\n1. ES 局部更新 viewCount/bulletCount\n2. Redis 存在 videoDetails:{id} 时更新6计数+续期3天"]
    Update --> Ack{"全部成功？"}
    Ack -- "是" --> DoAck["canalConnector.ack(batchId)"]
    Ack -- "否 (抛异常)" --> Rollback["safeRollback(batchId) + 指数退避重连 (1s→60s)"]
```

## 5.3 必看源码逐段拆解

### ① 连接保活、拉取与回滚机制 👉 [CanalClient.java:L56-183](../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L56-L183)
- 监听 6 张表：`user`、`video`、`video_stats`、`user_stats`、`bullet`、`comment`（L56）。
- 启动即开独立后台线程死循环拉取（`batchSize = 1000`）；超过 30 秒无活跃发 `ack(-1)` 心跳保活（L82-86, L141-156）；异常时调用 `safeRollback(batchId)` 并按 `1s → 2s → 4s ... → 60s` 指数退避重试（L114-133）。

### ② 批次内统计合并与顺序屏障 👉 [CanalClient.java:L186-246](../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L186-L246)
- **为什么要合并？**：爆款视频 1 秒内可能有 100 次 `video_stats UPDATE` 落进同一个 Canal 批次（1000 条），如果逐条刷新 ES 和 Redis，会放大 100 倍下游写入压力。L219-223 用 `LinkedHashMap<String, List<Column>> latestStats` 按 `schema:videoId` 只保留该批次内**最新一次**的统计值！
- **为什么要设“顺序屏障”（L212-213）？**：假设同一批次里依次发生了 `video_stats UPDATE → video DELETE`（或 `video_stats DELETE`）。如果不提前 `flushStats(latestStats)`，把 `video_stats UPDATE` 拖到批次末尾（L240）才执行，就会出现**视频都删了，旧统计又去尝试更新或污染状态**的乱序问题！因此在遇到任何 `video` 表事件或 `video_stats` 非 `UPDATE` 事件时，必须立刻 `flushStats` 冲刷屏障。

### ③ Redis 热点更新、ES 回查过滤与真实源码缺陷审计
- **Redis 只更新已存在的热点 Key（[L358-384](../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L358-L384)）**：`if (stringRedisTemplate.hasKey(cacheKey))` 才把 6 项统计写回 Hash 并续期 3 天——冷门视频不会被 Canal 强行灌进 Redis。
- **ES 检索回查 MySQL 兜底（[SearchController.java:L92-111](../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L92-L111)）**：`searchVideo` 从 ES 查出候选列表后，L104 调 `videoLookup.publishedIds(...)` 回查 MySQL 过滤，**确保即使 Canal 同步有短暂延迟，下架或已删除的视频也绝不会泄漏到搜索结果页**！
- **🔥 硬核源码审计发现（面试官最爱听的真实洞察！）**：
  - 仔细对比 `CanalClient.java` 的异常处理：`updateVideoToRedis()`（[L382](../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L382)）和 `updateVideoToEs()`（[L409](../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L409)）捕获异常后**重新抛出了 `IllegalStateException`**，会触发外层 `safeRollback(batchId)` 保证不丢同步；
  - **但是** `insertUserToEs()`（L273）、`insertVideoToEs()`（L286）、`updateVideo()`（L313）、`updateUser()`（L343）、`updateUserStats()`（L433）、`deleteVideoToEs()`（L464）全都在 `catch` 里**只打日志没有重抛**！这意味着如果 ES 短暂抖动，这几类事件会被静默吞掉并依然 `ack(batchId)`，只能依赖下次重启全量任务 `FullSyncVideoToEs` 兜底修复。面试时能结合具体代码指出这个差异并提出“区分可重试网络异常重抛回滚 + 不可恢复脏数据入死信告警”的改进，立刻体现资深工程嗅觉！

## 5.4 EF-3 故障推演与三层面试追问
1. **乱序与顺序屏障**：假设同一个 Canal 批次内依次收到 `video_stats UPDATE (view=101)`、`video DELETE (id=5)`、`video INSERT (id=6)`。如果删掉 `CanalClient:L212` 的 `flushStats` 屏障，会发生什么？
2. **ES 写入局部失败**：在 `updateVideoStats()`（L352-355）中，如果 `updateVideoToEs()` 成功，但紧接着 `updateVideoToRedis()` 抛异常导致 Canal 回滚重放整个批次，重放时 ES 和 Redis 分别是幂等的吗？为什么？
3. **Redis 读改写覆盖风险**：看 `updateVideoToRedis()`（L362-375），它是先 `entries()` 读出整个 Hash，覆盖 6 个计数，再 `putAll()` 写回。如果此时刚好并发发生 `CreatorWorkspace.edit()` 删除了 `videoDetails:{id}`，这中间可能发生什么竞态？（提示：`hasKey` 返回 true 后 Key 被删，接着 `putAll` 把旧标题重新写回了一个残缺/过期 Hash！如何用 Lua 脚本或直接只 `HSET` 6 个字段在 Key 存在时原子更新来修复？）

---

# 第 6 章（EF-4）：MinIO 大文件分片直传、租约围栏合并与 Range 播放

## 6.1 业务痛点：大视频上传与播放的 4 个工程难题
1. **不能经业务后端转发大文件**：一个 3GB 视频如果先传到 Spring Boot 再转发 MinIO，Tomcat 线程、堆内存和双倍内网带宽会被瞬间打满。
2. **为什么选 Presigned POST 而不选 Presigned PUT？**：看 [UploadObjects.java:L23](../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L23) 里的神级注释——**S3 的 Presigned PUT 签名默认不强制校验 `Content-Length`**，恶意客户端拿到 5MiB 分片签名可以偷传一个 5GB 垃圾文件打爆存储！而 **Presigned POST Policy** 可以在服务端签名里死锁 `content-length-range = [size, size]` 与精确 `key`，由 MinIO 引擎层强制拒绝大小不符的分片。
3. **合并大文件绝不能长持 MySQL 事务**：MinIO 合并 600 个分片（3GB / 5MiB）可能需要几十秒甚至几分钟；如果把 `composeObject` 放进 `@Transactional`，MySQL 连接池会被迅速耗尽，行锁长时间阻塞。
4. **脱离事务后如何防止并发重复合并互相覆盖？**：用户双击“合并”按钮，或线程 A 合并卡顿 6 分钟后租约过期、线程 B 接手合并，此时线程 A 突然苏醒把文件覆盖了怎么办？

## 6.2 分片直传与租约围栏合并完整时序图

```mermaid
sequenceDiagram
    participant C as 前端客户端
    participant S as UploadSessions<br/>(短事务 timeout=5s)
    participant DB as MySQL<br/>(upload_session / file)
    participant O as UploadObjects
    participant M as MinIO

    Note over C,M: 阶段 1：初始化 / 断点续传与窗口签名
    C->>S: POST /file/uploads (fileHash, size<=3GB, type)
    S->>DB: 短事务: SELECT user FOR UPDATE 锁用户 → 查同hash复用 或 限并发<=3 → INSERT UPLOADING (24h过期)
    C->>S: GET /file/uploads/{id}/progress (续传查已完成分片)
    S->>M: listObjects("uploads/{id}/chunks/") 校验每片大小精确匹配
    C->>S: GET /file/uploads/{id}/urls?offset=0&limit=32
    S->>O: 生成 Presigned POST (15m TTL, 锁死 key 与 exact Content-Length)
    C->>M: 客户端直接并行 POST 上传 5MiB 分片 (流量不经后端!)

    Note over C,M: 阶段 2：无长事务的租约围栏合并 (Fenced Lease)
    C->>S: POST /file/uploads/{id}/merge
    S->>DB: 【短事务 1】FOR UPDATE 锁行 → UPDATE status='MERGING', fence=fence+1, lease_until=NOW()+5m
    Note over S,M: 此时已释放 DB 连接与行锁，绝不长持事务！
    S->>O: objects.compose(id, fence, request) (3分钟校验截止)
    O->>M: 逐片 statObject 校验大小 + 记 ETag → composeObject(matchETag) 生成 upload_{id}_{fence}.{ext}
    S->>DB: 【短事务 2】FOR UPDATE 校验 status='MERGING' && fence==myFence<br/>→ INSERT file → UPDATE status='COMPLETE', lease_until=NULL WHERE lease_until>NOW()
    alt 合并或提交异常
        S->>DB: catch: 仅当 fence 匹配且仍为 MERGING 时回退为 UPLOADING (绝不回滚 COMPLETE!)
    end
```

## 6.3 必看源码逐段拆解

### ① 上传策略与对象操作 👉 [UploadPolicy.java](../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L8-L25) & [UploadObjects.java](../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L11-L68)
- **边界硬约束（`UploadPolicy`）**：上限 `3GB`、单片 `5MiB`、单次签发 URL 窗口上限 `32`（防止一次性签发几百个链接）、仅允许 `mp4/mov/avi/webm`、32 位小写 MD5 `fileHash`。
- **防覆盖的对象命名与 ETag 校验（`UploadObjects:L42-58`）**：
  - 逐片 `statObject` 核对精确大小（总校验限时 3 分钟，防慢存储卡死），并在构造 `ComposeSource` 时绑定 **`.matchETag(stat.etag())`**（确保合并瞬间分片未被客户端偷偷替换）；
  - 合并后的目标对象命名为 **`upload_{id}_{fence}.{ext}`**（L53）——不同租约持有者拥有不同的单调递增 `fence` 号，即使旧合并者卡顿后延迟执行，写出的也是旧 `fence` 的孤儿对象，**绝不会覆盖新合并者的成品文件**！
  - `clean()`（L59-68）清理 `uploads/{id}/` 分片和所有非 `retainedPath` 的废弃合并对象。

### ② 两段短事务 + 租约围栏状态机 👉 [UploadSessions.java](../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L14-L98)
- **构造器（L19）**：`tx = new TransactionTemplate(transactions); tx.setTimeout(5);` — 编程式事务严格限制每段数据库事务超时 5 秒！
- **并发限流（`start()`, L30-43）**：先对 `user` 表加 `FOR UPDATE` 行锁，跨多实例序列化同一用户的创建请求；优先复用未过期的同文件会话实现**秒级断点续传**；否则限制同一用户未完成上传最多 3 个。
- **核心合并状态机（`merge()`, L56-84）**：
  - **短事务 1（L57-63）**：锁住 `upload_session`；若已 `COMPLETE` 直接幂等返回 `file_url`；否则仅当 `status = 'UPLOADING' OR lease_until < UTC_TIMESTAMP(6)` 时抢占租约：`status = 'MERGING', fence = fence + 1, lease_until = NOW() + 5 分钟`；抢不到说明别人正在合并，抛 `ACCESS_TOO_FREQUENTLY`。
  - **事务外 I/O（L67）**：执行 `objects.compose(id, fence, request)`。
  - **短事务 2（L68-77）**：重新 `FOR UPDATE` 锁行，核对 `status == 'MERGING' && current.fence == fence` → 写入 `file` 表 → 条件更新 `status = 'COMPLETE', file_url = ?, lease_until = NULL WHERE upload_id = ? AND lease_until > UTC_TIMESTAMP(6)`（若更新 0 行说明租约已过，整个短事务 2 回滚，刚刚插入的 `file` 记录也一并撤销！）。
  - **异常恢复（L78-83）**：只在 `WHERE upload_id=? AND fence=? AND status='MERGING'` 时才回退回 `UPLOADING`——**如果短事务 2 其实已提交成功只是响应在网络丢失，绝不会误把 `COMPLETE` 回退！**
- **发布归属校验（L85-88）**：`VideoServiceImpl.submit()` 在 [L96](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L96) 强制调用 `uploads.requireCompleted(owner, fileUrl)`，防止恶意用户拿别人的视频 URL 去投稿。
- **兜底垃圾清理（L89-98）**：`@Scheduled(fixedDelay = 60000)` 定时清理过期超 30 分钟且无活跃租约的上传分片和废弃合并对象。

### ③ HTTP `Range` 字节流播放与 WebP 缩略图 👉 [MediaController.java](../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L75-L195)
- **防未授权枚举**：无论是图片（L83-88）还是视频（L131-133），都必须校验对象路径在 MySQL 业务表中被有效引用（且视频必须是 `is_delete=0 && status=2` 已发布状态），拒绝任意文件名探测。
- **播放器拖动进度条（`video()`, L126-186）**：
  - 解析请求头 `Range: bytes=start-end`（兼容 `bytes=0-1023`、`bytes=1024-` 以及后缀范围 `bytes=-500`）；越界返回标准 **`416 Range Not Satisfiable`**（带 `Content-Range: bytes */{size}`）；
  - 合法 Range 请求调用 MinIO `GetObjectArgs.offset(start).length(contentLength)`，经 `StreamingResponseBody` 边读边流式写出，返回 **`206 Partial Content`** + `Accept-Ranges: bytes` + `Content-Range: bytes start-end/size`，内存占用恒定极低。

## 6.4 EF-4 故障推演与三层面试追问
1. **租约过期后的“僵尸合并者”推演**：线程 A 拿到 `fence = 1`（租约 5 分钟）开始合并，因网络卡顿耗时 6 分钟；第 5 分 10 秒时线程 B 抢占租约拿到 `fence = 2` 并成功合并提交为 `COMPLETE`（对象 `upload_x_2.mp4`）。第 6 分钟线程 A 完成 `composeObject` 后试图执行短事务 2，每一步会发生什么？两个合并出来的 MinIO 文件最终会怎样处理？
2. **为什么用 Presigned POST 而不是 PUT？**：从 S3 协议签名机制解释为什么 PUT 挡不住恶意传超大文件，POST Policy 怎么解决？
3. **短事务 2 成功提交但响应丢失**：假设网络抖动导致客户端没收到 `merge()` 的返回，此时 `catch` 里的 L80 回退 SQL 为什么不会把状态改回 `UPLOADING`？客户端重试 `merge()` 时会发生什么？

---

# 第 7 章：系统边界速览（`agentbridge/` 与评论值守队列）

按学习减法原则，只需掌握以下两个扩展边界（达到 L2 了解设计思想即可）：

1. **`agent/` 与 `src/` 的严格隔离（[AgentBridgeController.java](../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeController.java#L1-L59)、[CreatorPublicationController.java](../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/CreatorPublicationController.java#L1-L27)）**：
   - `agent/`（端口 `:8201`）是独立 Spring Boot 服务，**绝不直连业务 MySQL**，全部通过 `/api/internal/agent/**` HTTP 桥接接口交互（由 `agent.bridge.enabled=true` 控制，甚至可单独打包只读桥接 jar 运行在 `:8202`）。
   - **双层安全边界**：用户触发的查询/发布接口透传用户 JWT 经 `BusinessAuthentication` 复验；后台异步预热接口（如 `vector-work`）走独立服务间 Token（使用常量时间 `MessageDigest.isEqual` 防时序攻击）。
   - **写操作人机确认（HITL）**：Agent 生成的回复/弹幕草稿必须经前端用户确认后，才调用 `CreatorPublicationController` 复用业务后端的 `CommentService` 与 `BulletIngestionService` 写入。
2. **评论值守队列的无锁冲突抢占（`CommentWatch`）**：
   - 72 小时创作者评论值守计划由后台定时任务拉取待处理评论，SQL 使用 MySQL 8 的 **`SELECT ... FOR UPDATE SKIP LOCKED`**——多实例并发轮询时自动跳过其他实例已锁定的行，零阻塞抢占任务，并依靠 `comment_watch_item.reply_id UNIQUE` 保证重试发送不产生重复回复。

---

# 第 8 章：EchoFrame 与大厂后端八股总映射图

复习八股时，不要孤立背诵，直接用下表把**每个八股知识点锚定回 EchoFrame 的真实代码场景**：

| 高频八股专题 | EchoFrame 中的真实落地点 | 面试回答时可直接甩出的“源码细节” |
| :--- | :--- | :--- |
| **Spring 事务与失效** | `VideoServiceImpl.tripleAction`、`CreatorWorkspace`、`UploadSessions` | 显式 `rollbackFor=Exception.class`；`TransactionSynchronization.afterCommit` 事务提交后删缓存；编程式 `TransactionTemplate(timeout=5s)` 避开长事务；指出 `UserServiceImpl.register` 里 `@Transactional` 包 `synchronized` 的经典坑。 |
| **Java 并发与线程池** | `NettyService`、`DanmakuSendQueue`、`BulletWriteScheduler` | 有界队列 `ArrayBlockingQueue` + 自定义拒绝策略监控；滑动窗口保序；按 `videoId` 分组串行写消除下游 DB 锁竞争；`volatile` 双检锁探测列类型。 |
| **计网 / OS / Netty** | `NettyService`、`WebSocketHandler`、`RoomBatchBroadcaster`、`MediaController` | `epoll` 与主从 Reactor 隔离阻塞业务；`TCP_NODELAY`；60s 心跳；EventLoop 分片免锁写；`ByteBuf.retainedDuplicate()` 引用计数零拷贝；`isWritable()` 背压水位；HTTP `206 Range` 字节流播放。 |
| **MySQL 索引、MVCC 与锁** | `business-schema.sql`、`BulletIngestionService`、`VideoServiceImpl`、`CommentWatch` | 动静拆表；联合索引最左匹配与 `LIMIT 501` 游标分页；批量落库显式用 `READ_COMMITTED` 避开间隙锁；`TreeSet` 排序 `FOR UPDATE` 防死锁；`WHERE coin_count > 0` 原子扣减；`FOR UPDATE SKIP LOCKED`。 |
| **RocketMQ 可靠性与幂等** | `RocketMQProducer`、`RocketMQConsumer`、`BulletIngestionService`、`DeletedBullets` | `SEND_OK` + 4s Future 超时防准入泄漏；批消费部分失败精准 `sendMessageBack`；批回滚后毒丸逐条降级隔离；`bullet_id` + `deleted_bullet` SHA-256 墓碑防删除复活。 |
| **Redis 与缓存一致性** | `SessionAuthentication`、`VideoServiceImpl`、`BulletWindows`、`CanalClient`、`CreatorWorkspace` | JWT + Redis 单点踢下线；布隆过滤器防穿透（及集群升级方案）；热点分级与 `sourceVersion` 防脏读；查库前后双校验 `bullet_revision` 防并发脏回填；只缓首页防 Key 爆炸；Canal Binlog 合并统计与删除屏障。 |
| **对象存储与分布式租约** | `UploadPolicy`、`UploadSessions`、`UploadObjects` | Presigned POST vs PUT 的 `Content-Length` 安全差异；两段短事务 + `fence + lease_until` 租约围栏 + `upload_{id}_{fence}` 防僵尸合并者覆盖 + `matchETag`。 |

---

> **如何使用本手册通关**：不要一口气背完 8 章！对照 [STUDY_PLAN.md](../STUDY_PLAN.md)，每天只精读对应 1 章，顺手点开文中标注的 3~5 处行号亲眼核对源码，然后合上文档把章节末尾的 3 道追问口述给 Antigravity 验收，在 [STUDY_PROGRESS.md](../STUDY_PROGRESS.md) 里步步升级到 `L3/L4`。
