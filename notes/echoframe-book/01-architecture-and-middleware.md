# 第 1 篇：EchoFrame 全局架构、启动全流程、17 张表与 7 大中间件从 0 到 1

> **本篇定位**：先把整座大楼的“结构施工图”和“建材原理”立起来。读完本篇，你应该能合上文档、在白纸上画出 EchoFrame 的全部组件、启动顺序、核心表关系，并讲清为什么每个中间件各司其职。  
> **源码基线**：`EchoFrame` 远程基线 `c278e7e`（代码树 `694bf26`，Java 17 / Spring Boot 3.5.4 / 包名 `com.orangecode.tianmu`）  
> **重点分级**：`★★★` 必须吃透并能脱稿讲清 ｜ `★★` 理解机制与取舍 ｜ `★` 建立全局认知，了解即可

---

## 1.1 全局系统架构与完整请求生命周期 `★★★`

### 1.1.1 物理部署与双入口拓扑
`EchoFrame`（内部 Maven 坐标 `com.orangecode:tianmu`）在架构上由**三大独立子系统**组成，学习范围严格聚焦在**业务后端**（`src/`）：

1. **业务后端单体服务（`src/`，主攻核心）**：单个 Spring Boot 3.5.4 进程内同时运行两个网络服务器：
   - **HTTP 服务器（内嵌 Tomcat，`:8101/api`）**：承载常规 REST 请求（注册登录、视频详情、互动三连、评论、上传会话、媒体流播放、搜索）。
   - **WebSocket 长连接服务器（内嵌 Netty 4.2，`:9101/ws/bulletScreen/{videoId}`）**：承载同房观众的实时弹幕双向通信。
2. **独立 Agent 服务（`agent/`，`:8201`，收缩为仅了解接口边界）**：负责 AI 反馈报告与个人记忆。**架构边界：Agent 不直连业务 MySQL**，必须经由业务后端暴露的 `/api/internal/agent/**`（`agentbridge/`）或独立打包的只读桥接服务（`:8202`）获取数据。
3. **前端站点（`front/`，跳过）**：Vue 3 SPA，经 Nginx 统一反代 HTTP 与 WebSocket 流量。

```mermaid
flowchart TB
    subgraph ClientLayer["接入层"]
        Browser["浏览器 / 播放器"] --> Nginx["Nginx 反向代理\n/api -> :8101 | /ws -> :9101"]
    end

    subgraph BizApp["EchoFrame Java 业务后端 (Spring Boot 3.5.4 · Java 17)"]
        direction TB
        subgraph HttpStack["HTTP 链路 (:8101/api)"]
            Filter["CORS Filter"] --> Int["JWTInterceptor\n(白名单 / 服务Token / SessionAuthentication)"]
            Int --> Ctrl["13 个 Controller\nUser/Video/Bullet/Comment/File/Media/Search..."]
            Ctrl --> AppSvc["现代领域层 application/ (JdbcTemplate)\nSessionAuth · VideoLookup · UploadSessions · BulletWindows · CreatorWorkspace"]
            Ctrl --> MpSvc["传统业务层 service/impl/ (MyBatis-Plus)\nUserService · VideoService · CommentService · Like/Coin/Favorite"]
        end

        subgraph WsStack["Netty 实时弹幕链路 (:9101)"]
            Boss["bossGroup (1线程)\nAccept 连接"] --> Worker["workerGroup (2*CPU)\n编解码 / 心跳 / 分片写出"]
            Worker --> MsgGrp["messageGroup (16线程)\nWebSocketHandler + DanmakuSendQueue"]
            MsgGrp --> Prep["preparationPool (16线程)\nJSON / 鉴权 / 视频校验 / 发MQ"]
            MsgGrp --> Broad["RoomBatchBroadcaster\n按EventLoop分片 + 100ms/50条合并"]
            Broad --> Worker
        end

        subgraph AsyncStack["后台消费与同步常驻线程"]
            Cons["RocketMQConsumer (4线程)\n批量拉取50条"] --> Sched["BulletWriteScheduler (4线程)\n按videoId 20ms合并 · 单视频串行"]
            Sched --> Ingest["BulletIngestionService\nRC隔离 · 排序加锁 · 墓碑防重"]
            CanalC["CanalClient (后台线程)\n批次合并统计 · 删除顺序屏障"]
            Jobs["定时与事件任务\nUploadSessions.clean / sampleQueue / DanmakuMetrics / CommentWatchWorker"]
        end

        Bridge["agentbridge/ (/api/internal/agent/**)\n受 agent.bridge.enabled 控制"]
    end

    subgraph Middleware["数据与中间件基础设施"]
        MySQL[("MySQL 8 (InnoDB)\n17张核心表 · 权威数据源")]
        Redis[("Redis 7 (Lettuce 4~8)\nToken / 验证码 / 热点Hash / 窗口缓存")]
        MQ["RocketMQ\nTopic: tianmu-topic"]
        CanalS["Canal Server 1.1.7\n伪装Slave拉取ROW Binlog"]
        ES[("Elasticsearch + IK\nvideo / user 倒排索引")]
        MinIO[("MinIO (S3)\ntianmu-upload 桶")]
    end

    Nginx --> Filter
    Nginx --> Boss
    AppSvc <--> MySQL
    MpSvc <--> MySQL
    AppSvc <--> Redis
    MpSvc <--> Redis
    AppSvc <--> MinIO
    Ctrl <--> ES
    Prep -->|"异步发送 SEND_OK"| MQ
    MQ --> Cons
    Ingest --> MySQL
    MySQL -.->|"Binlog"| CanalS
    CanalS -.->|"TCP拉取"| CanalC
    CanalC --> Redis
    CanalC --> ES
    CanalC -.->|"ACK前写预热队列"| Bridge
    Agent["独立 Agent 服务 (:8201)"] -.->|"HTTP + JWT/ServiceToken"| Bridge
```

> [!IMPORTANT]
> **必须印在脑子里的“三段异步解耦”核心思想**：  
> 在 EchoFrame 中，**MySQL 是所有业务状态的权威数据源**。为了兼顾实时性与写入吞吐，系统把关键数据流切成了 **3 个异步边界**：
> 1. **弹幕实时广播 vs 落库持久化**（通过 RocketMQ 解耦）；
> 2. **MySQL 权威写入 vs Redis/ES 派生视图更新**（通过 Canal Binlog 解耦）；
> 3. **上传元数据事务 vs MinIO 大文件合并 I/O**（通过租约围栏把 MinIO 剥离出 DB 事务）。

---

### 1.1.2 进程启动全生命周期：从 `main()` 到对外服务 `★★`

很多同学读 Spring Boot 项目只看 Controller，面试官一问 *“你这个服务启动的时候做了哪些预热、起了哪些后台线程、停机时怎么收尾？”* 就容易卡壳。下面是基于最新源码核对的真实启动与周期任务顺序（入口见 [TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L7-L16)）：

```mermaid
sequenceDiagram
    participant JVM as TianmuApplication.main
    participant Spring as Spring 容器初始化
    participant Netty as NettyService (@PostConstruct)
    participant Runners as 4个 CommandLineRunner
    participant Sched as @Scheduled 与 Ready 事件

    JVM->>Spring: 1. 扫描 @MapperScan("com.orangecode.tianmu.mapper") 与 @EnableScheduling
    Spring->>Spring: 2. 初始化基础设施 Bean：DataSource(rewriteBatchedStatements=true) / Redis(Lettuce 4~8)
    Spring->>Spring: 3. 初始化客户端：MinioClient(5s/60s/90s) / CanalConnector(connect->subscribe->rollback)
    Spring->>Spring: 4. 初始化弹幕后台：BulletWriteScheduler(4写线程) / RocketMQConsumer(批50·4线程·200ms)
    Spring->>Netty: 5. @PostConstruct start() 另起 netty-starter 线程绑定 :9101
    Spring->>Runners: 6. 容器就绪触发 4 个 CommandLineRunner：Bloom预热 / Video与User全量进ES / CanalClient拉取线程
    Spring->>Sched: 7. 定时任务生效：sampleQueue(1s) / DanmakuMetrics.report(30s) / UploadSessions.clean(60s)
    Spring->>Sched: 8. ApplicationReadyEvent 触发 CommentWatchWorker(开启时每5s轮询评论值守)
```

> [!TIP]
> **源码锚点与面试加分细节**：
> - [MinioConfig.minioClient()](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/MinioConfig.java#L22-L31)：显式配置 OkHttp 超时 `connect 5s / read 60s / write 60s / call 90s`，避免对象存储网络抖动无限期挂死线程。
> - [CanalConfig.canalConnector()](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L44-L61)：启动时依次执行 `connect()` → `subscribe(filter)` → `rollback()`，将上次进程异常退出前已拉取但未 `ack` 的 Binlog 位点回退至最后已确认位置，避免重启跳漏未完成批次。
> - [NettyService.destroy()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L146-L166) 与 [CommentWatchWorker.start()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L32-L36)：`CommentWatchWorker` 仅在 `tianmu.comment-watch.enabled=true` 时注册，并通过 `ApplicationReadyEvent` 启动 2 个守护线程；Netty 停机顺序也有严格依赖（详见第 3 篇）。

---

### 1.1.3 核心配置文件逐项解密（[application.yml](../../EchoFrame/src/main/resources/application.yml#L1-L89)） `★★`

| 配置项 | 默认值 | 为什么这样配（源码级作用） |
| :--- | :--- | :--- |
| `spring.datasource.url` | `...&rewriteBatchedStatements=true` | **关键调优参数**：MySQL JDBC 驱动默认 `batchUpdate` 仍逐条发网络包；开启后驱动会把多条同构 `INSERT` 重写为多值 `INSERT VALUES (...),(...)`，大幅减少网络往返次数（具体倍率受网络 RTT 与批大小影响）。 |
| `mybatis-plus.global-config.db-config.logic-delete-field` | `isDelete` (1 删 / 0 正常) | MyBatis-Plus 查询会自动拼 `WHERE is_delete = 0`；但 **`JdbcTemplate` 手写 SQL 不会自动拼**，因此 `BulletIngestionService`、`UploadSessions`、`CreatorWorkspace` 均显式写了 `AND is_delete = 0`。 |
| `spring.data.redis.lettuce.pool` | `min-idle=4, max-active=8, max-wait=5000ms` | 源码事实是最大 8 连接；高并发场景下配合 Netty 16 个准备线程可能出现连接排队，面试可结合压测讨论连接池扩容取舍。 |
| `netty.danmaku-business-threads` | `16` | 同时控制 `messageGroup` 和 `preparationPool` 的线程数（[NettyService.java:L73-88](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L73-L88)）。 |
| `netty.danmaku-async-window` | `2` | 单条 WebSocket 连接允许同时处于“等待 MQ 确认”状态的弹幕滑动窗口大小（默认值 2，可配置）。 |
| `netty.danmaku-batch.*` | `window-ms=100, max-items=50, max-bytes=16384` | 房间批量广播的三大可配置默认刷盘阈值（[RoomBatchBroadcaster.java:L46-48](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L46-L48)）。 |
| `agent.bridge.enabled` | `false` | 默认关闭内部 Agent 桥接端点，遵循最小暴露面原则；开启后才注册 `agentbridge` 相关控制器。 |

---

## 1.2 源码包结构地图与架构防循环依赖设计 `★★`

`EchoFrame/src/main/java/com/orangecode/tianmu/` 经实测共有 **185 个 Java 文件**，核心工程逻辑集中在 **6 大功能块**：

```text
com.orangecode.tianmu (共 185 个 .java 文件)
├── TianmuApplication.java          # 启动入口 (@EnableScheduling + @MapperScan)
├── config/ (7)                     # WebConfig(注册JWT拦截器)、CanalConfig、MinioConfig、RedissonConfig、ThreadPoolConfig...
├── interceptor/ (1)                # JWTInterceptor (统一HTTP鉴权门卫)
├── application/ (19) ★现代高并发核  # SessionAuthentication、CurrentUser、PasswordHashes、VideoLookup、
│                                   # BulletWindows、DeletedBullets、UploadPolicy、UploadSessions、UploadObjects、
│                                   # CreatorWorkspace、DailyOnlineReward、CommentWatch*、MediaThumbnails
├── controller/ (13)                # HTTP REST 入口 (User/Video/Bullet/Comment/File/Media/Search/CreatorWorkspace...)
├── service/ & service/impl/ (25)   # BulletIngestionService(弹幕事务批量落库) + MyBatis-Plus 业务服务(VideoServiceImpl等)
├── websocket/ (5)    ★★★核心王牌   # NettyService、WebSocketHandler、DanmakuSendQueue、RoomBatchBroadcaster、TimedDanmakuFrame
├── producer/ (1)     ★★★核心王牌   # RocketMQProducer
├── consumer/ (2)     ★★★核心王牌   # RocketMQConsumer、BulletWriteScheduler
├── client/ (1)       ★★★核心王牌   # CanalClient (Binlog 异步同步 Redis/ES/Agent)
├── job/ (3)                        # 启动全量同步：FullSyncVideoToBloom、FullSyncVideoToEs、FullSyncUserToEs
├── esdao/ (2)                      # VideoEsDao、UserEsDao
├── mapper/ (12) + model/ (40)      # MyBatis-Plus Mapper + Entity/DTO/VO/ES 文档模型
├── common/(6) constants/(8) exception/(3) utils/(8)  # DanmakuMetrics、JwtUtil、BitMapBloomUtil、GlobalExceptionHandler
└── agentbridge/ (28) ★隔离边界     # /api/internal/agent/** 桥接接口 (只读或人工确认发布)
```

> [!TIP]
> **亮点设计：用 `VideoLookup` + ArchUnit 约束消灭服务层循环依赖**  
> 在传统 Spring 项目里，`VideoService` 需要调用 `LikeService`/`BulletService` 组装详情页，而 `LikeService`/`BulletService` 又要调 `VideoService` 查视频是否存在，容易形成循环依赖。  
> EchoFrame 抽出了只读边界类 [VideoLookup.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/VideoLookup.java#L10-L41)（仅依赖 `VideoMapper`，提供 `requireExists`、`requirePublished`、`lockPublished`、`lockExisting`、`publishedIds`），并在 [BusinessArchitectureTest.java](../../EchoFrame/src/test/java/com/orangecode/tianmu/BusinessArchitectureTest.java#L8-L16) 中用 **ArchUnit** 写死了架构单测规则：禁止 `LikeServiceImpl` / `CoinServiceImpl` / `FavoriteServiceImpl` / `BulletServiceImpl` 依赖 `VideoService`，同时禁止 `FollowServiceImpl` 依赖 `UserService`。

---

## 1.3 17 张核心数据库表关系图与索引精解 `★★★`

打开 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L1-L194)，所有业务表统一使用 **InnoDB + `utf8mb4_bin`**（`_bin` 二进制排序规则区分大小写，并完整支持 4 字节 Emoji 弹幕/评论；`upload_session` 与 `deleted_bullet` 的 ASCII 哈希/UUID 列显式使用 `ascii_bin` 减小索引体积）。

```mermaid
erDiagram
    user ||--|| user_stats : "1对1 动静分离"
    user ||--o{ video : "投稿 idx_video_owner"
    video ||--|| video_stats : "1对1 动静分离与bullet_revision"
    category ||--o{ video : "分类"
    user ||--o{ upload_session : "分片上传租约 fence与lease_until"
    upload_session ||--o| file : "合并完成后落库"
    video ||--o{ bullet : "弹幕 idx_bullet_video_playback"
    video ||--o{ deleted_bullet : "已删弹幕墓碑 SHA-256指纹"
    video ||--o{ comment : "评论树 parent_comment_id"
    video ||--o{ like : "uq_like_user_video"
    video ||--o{ favorite : "uq_favorite_user_video"
    video ||--o{ coin : "uq_coin_user_video"
    user ||--o{ user_video_history : "PK user_id与video_id"
    video ||--o| comment_watch_plan : "72h评论值守计划"
    comment_watch_plan ||--o{ comment_watch_item : "reply_id UNIQUE"
```

### 重点表索引设计拆解（为什么每个索引都长这样？）
1. **`bullet` 表的两个联合索引**（[business-schema.sql:L15-16](../../EchoFrame/deploy/site/business-schema.sql#L15-L16)）：
   - `idx_bullet_video_created(video_id, create_time)`：服务于创作者管理页按发送时间倒序查最新弹幕，以及 Agent 按时间段做弹幕统计分析。
   - `idx_bullet_video_playback(video_id, playback_time, bullet_id)`：**专为播放窗口游标分页定制**。`WHERE video_id=? AND playback_time>=? AND playback_time<? ORDER BY playback_time, bullet_id LIMIT 501` 能够按索引顺序扫描，避免 `filesort`；将 `bullet_id` 放在第三列保证同一播放毫秒有多条弹幕时翻页游标稳定有序。
2. **互动三表的联合唯一键**（[L29](../../EchoFrame/deploy/site/business-schema.sql#L29)、[L46](../../EchoFrame/deploy/site/business-schema.sql#L46)、[L70](../../EchoFrame/deploy/site/business-schema.sql#L70)）：
   - `UNIQUE KEY (user_id, video_id)`：把 `user_id` 放第一列既防同一用户重复互动，又能通过最左前缀支持“查某用户点赞/收藏/投币过的所有视频”。
3. **`upload_session` 的两个索引与两个 `CHECK` 约束**（[L148-151](../../EchoFrame/deploy/site/business-schema.sql#L148-L151)）：
   - `ix_upload_owner(owner_id, file_hash, created_at)`：快速定位同用户同文件哈希的未过期会话实现断点续传。
   - `ix_upload_cleanup(expires_at, cleaned_at)`：定时清理任务每分钟只扫过期未清理的前 3 条，避免扫全表。
   - `CHECK (status IN ('UPLOADING','MERGING','COMPLETE'))` 与 `CHECK (size_bytes BETWEEN 1 AND 3221225472)`：把状态域与 3GB 上限不变量下沉到数据库约束层。
4. **主键选型**：除 `category`（自增 `INT`）和 `upload_session`（`CHAR(36)` ASCII UUID）外，业务主键均采用 **64 位雪花算法 `BIGINT`**（`IdUtil.getSnowflake`），趋势递增（对 InnoDB B+ 树页分裂更友好），且无需先插 DB 就能在 Netty 准备池提前生成 `bullet_id` 贯穿全链路作事件幂等键。

---

## 1.4 七大中间件从 0 到 1 原理深度教材 `★★★`

> **阅读建议**：这一节把 EchoFrame 背后的 7 个中间件讲到**能直接支撑大厂一面八股**的深度。每节均按「① 解决什么痛点 → ② 底层核心原理 → ③ 在 EchoFrame 里怎么用」展开，并严格区分**源码事实**与**工程建议**。

### 1. MySQL InnoDB：索引、MVCC、锁机制与三类日志
- **为什么需要理解它？** EchoFrame 的高并发写（一键三连、弹幕批落库、创作者删弹幕、并发分片合并）全部压在 MySQL InnoDB 上，面试官高频追问隔离级别、间隙锁与死锁风险。
- **底层核心原理**：
  1. **B+ 树与聚簇索引**：InnoDB 磁盘数据按 16KB 页组织；主键 B+ 树叶子节点存整行记录（聚簇索引），二级索引叶子节点存索引列 + 主键值。查询列全在二级索引内叫**覆盖索引**（免回表），否则需按主键回查聚簇索引（回表）。
  2. **MVCC（多版本并发控制）**：每行记录隐含 `trx_id` 和 `roll_pointer`（指向 Undo Log 历史版本链）。普通 `SELECT`（快照读）不加锁，而是基于 **ReadView**（记录活跃事务 ID 列表）沿版本链读取对本事务可见的最新版本。
     - **RC（Read Committed）**：**每条 `SELECT` 语句**重新生成 ReadView → 可见其他事务刚提交的数据，但加锁上基本只加记录锁（Record Lock），关闭了用于防幻读的间隙锁（Gap Lock）。
     - **RR（Repeatable Read，MySQL 默认）**：**事务第一次 `SELECT`** 生成 ReadView 并复用到底；但在当前读（`SELECT ... FOR UPDATE`、`UPDATE`、`DELETE`）时会加 **Next-Key Lock（行锁 + 间隙锁）** 锁住索引区间，高并发批量插入或交错删除时更容易因间隙锁互等触发死锁。
  3. **三类核心日志**：
     - **Undo Log（InnoDB 层）**：记录反向逻辑操作，支撑事务回滚与 MVCC 快照读；
     - **Redo Log（InnoDB 层，WAL 预写日志）**：记录物理页修改，先顺序写日志再异步刷脏页，支撑崩溃恢复与持久性；
     - **Binlog（MySQL Server 层）**：记录逻辑变更（Canal 依赖 **ROW 模式**记录改前/改后行镜像），通过**两阶段提交（2PC）**保持 Redo Log 与 Binlog 逻辑一致，供主从复制和 CDC 订阅。
- **在 EchoFrame 的直接映射**：
  - [BulletIngestionService.java:L28-56](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L56) 显式采用 **`Isolation.READ_COMMITTED`** 减少间隙锁争用，并用 `TreeSet` 按 `videoId` 升序加 `FOR UPDATE` 降低并发死锁概率；
  - [VideoServiceImpl.java:L417-419](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L417-L419) 用 `UPDATE ... WHERE coin_count > 0` 触发当前读 + 排他行锁防硬币超扣；
  - [CommentWatch.java:L166, L240](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatch.java#L166) 用 `FOR UPDATE SKIP LOCKED` 跳过已被其他事务锁住的行，实现无阻塞任务队列。

### 2. Redis：高性能单线程模型、持久化与缓存三大难题
- **底层核心原理**：
  1. **为什么这么快？** ① 纯内存操作；② 核心命令执行采用**单线程 + I/O 多路复用（epoll）**，省去多线程锁竞争与上下文切换（Redis 6+ 仅将网络 I/O 读写解析多线程化，命令执行仍是单线程）；③ 高效数据结构（`SDS`、`listpack`/`hashtable`、`skiplist`）。
  2. **持久化（RDB vs AOF）**：RDB 定期 `fork` 子进程生成二进制快照（恢复快，可能丢快照间隔内数据）；AOF 追加写命令日志（`everysec` 通常最多丢约 1 秒数据，支持 Rewrite 压缩）；生产常开启混合持久化。
  3. **过期删除与内存淘汰**：惰性删除 + 定期随机抽查；达到 `maxmemory` 按淘汰策略（如 `allkeys-lru` / `volatile-lru`）驱逐 Key。
  4. **三大缓存经典问题与应对**：
     - **缓存穿透**（查不存在的 ID）→ 布隆过滤器或缓存空对象短 TTL；
     - **缓存击穿**（单热点 Key 过期瞬间高并发回源）→ 热点续期（EchoFrame 命中即续期 3 天）或互斥锁重建；
     - **缓存雪崩**（大批 Key 同时过期或 Redis 宕机）→ 随机打散 TTL + 异常降级查 DB（`BulletWindows` 与 `BulletServiceImpl` 均在 `catch` 内降级直查 MySQL）。
- **在 EchoFrame 的直接映射**：单点登录在线态（`String`）、热点视频详情（`Hash` + `sourceVersion`）、弹幕窗口首页缓存（`String JSON` + `bullet_revision`）。

### 3. Linux I/O 多路复用（`epoll`）与 Netty 架构原理
- **为什么传统 BIO 难撑长连接？** BIO 下 1 个 TCP 连接绑定 1 个线程（每线程默认约 1MB 栈空间），海量长连接会迅速消耗内存和 CPU 上下文切换开销。
- **Linux `select / poll / epoll` 演进**：
  - `select` / `poll`：每次系统调用都需要拷贝全量 fd 集合并在内核 $O(N)$ 轮询（`select` 还有默认 1024 上限）；
  - **`epoll`（红黑树 + 就绪链表）**：`epoll_ctl` 只在建连/断连时维护红黑树；网卡中断回调将就绪 fd 挂入就绪链表；`epoll_wait` 只返回活跃 fd，就绪分发复杂度接近 $O(1)$。
- **Netty 核心四大基石**：
  1. **主从 Reactor 模型**：`BossGroup` 专职 `accept` 连接；`WorkerGroup` 每个 `EventLoop` 独占一个 `Selector` 和任务队列，一条 Channel 生命周期内固定绑定在同一个 EventLoop 上。
  2. **ChannelPipeline 责任链**：入站事件从头到尾，出站事件从尾到头；通过 `addLast(eventExecutorGroup, handler)` 将阻塞业务剥离出 I/O 线程。
  3. **ByteBuf 零拷贝与引用计数**：支持堆外直接内存与读/写双指针；`Unpooled.wrappedBuffer(byte[])` 包装字节数组避免二次拷贝，`retainedDuplicate()` 共享底层缓冲仅递增 `refCnt`，`finally` 中 `release()` 归零回收。
  4. **高/低水位线与背压**：出站缓冲超过高水位（默认 64KB）时 `channel.isWritable()` 变 `false`，回落至低水位（32KB）恢复 `true`，用于感知慢连接。

### 4. RocketMQ 核心原理：存储、可靠性、重试与幂等
- **核心架构**：`NameServer`（无状态路由注册中心）；`Broker` 收到消息后**顺序追加写入 `CommitLog`**，异步构建各 Topic/Queue 的轻量索引 **`ConsumeQueue`**。
- **为什么 PushConsumer 本质是“长轮询拉取”？** `DefaultMQPushConsumer` 底层仍由客户端发 Pull 请求，Broker 无消息时挂起等待（长轮询），有消息立即返回——兼顾实时性与消费端流控（EchoFrame 设置 `pullBatchSize = 50`、`pullInterval = 200ms`）。
- **可靠性与重复消费**：
  - 生产端：`asyncSend` 等待 Broker 返回 `SendStatus.SEND_OK`；
  - 消费端：落库后再返回 `CONSUME_SUCCESS`。若落库成功但 ACK 丢失，Broker 会重投该批消息——**分布式 MQ 提供“至少一次（At-Least-Once）”投递语义，重复处理必须靠消费端幂等兜底**；
  - 部分失败重投：批内局部失败可调用 `consumer.sendMessageBack(msg, delayLevel, brokerName)` 仅将失败消息送入 `%RETRY%` 重试队列。

### 5. Canal 1.1.7：基于 Binlog 的 CDC（变更数据捕获）
- **工作原理（3 步）**：① Canal Server 伪装成 MySQL Slave 向 Master 发 `dump` 协议；② Master 推送 `ROW` 格式 Binlog（含已提交事务的行级前/后镜像）；③ Canal Server 解析为 Protobuf `Entry`/`RowChange`，Client 通过 `getWithoutAck` → 处理 → `ack` / `rollback` 推进位点。
- **核心价值**：将业务写入与 Redis/ES 异步同步解耦，并按 Binlog 提交顺序消费（详见第 5 篇）。

### 6. Elasticsearch + IK：全文检索与近实时（NRT）
- **倒排索引与 IK 分词**：MySQL `LIKE '%关键词%'` 无法利用 B+ 树最左前缀，只能全表扫描；ES 通过分词器构建 `Term → [DocID + 词频 + 位置]` 倒排索引并结合 BM25 打分实现毫秒级检索。
  - **源码事实**：[VideoEs.java:L67](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/VideoEs.java#L67) 与 [UserEs.java:L45](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/UserEs.java#L45) 当前均配置 `analyzer = "ik_smart", searchAnalyzer = "ik_smart"`。
  - **工程优化建议**：中文搜索场景通常建议建索引时用 `ik_max_word`（细粒度切词提升召回率）、搜索时用 `ik_smart`（粗粒度切词兼顾相关性）。
- **近实时（NRT）延迟**：文档先写内存 Buffer，默认每隔 1 秒 `refresh` 生成不可变 Segment 才可被搜到，叠加 Canal 传输耗时必然存在短暂滞后——这也是 [SearchController.java:L104](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L104) 回查 MySQL `publishedIds` 的原因。

### 7. MinIO（S3 协议）：对象存储、预签名机制与 HTTP Range
- **为什么大视频不放 MySQL 或应用本地盘？** 大 BLOB 会挤占 InnoDB Buffer Pool 并拖慢主从同步；本地盘无法多实例共享。对象存储以扁平 `Bucket + ObjectKey` 承载海量流媒体。
- **Presigned PUT vs Presigned POST**：`Presigned PUT` 在 S3 协议下不强制锁死 `Content-Length`；`Presigned POST` 通过服务端签名的 `PostPolicy` 强制锁定 `key` 与 `["content-length-range", size, size]`，字节数不符即被 MinIO 拒绝。
- **服务端合并 `composeObject` 与 HTTP `Range`**：`composeObject` 在 MinIO 服务端直接拼接分片（配合 `matchETag` 防篡改）；播放端发 `Range: bytes=start-end`，服务端流式返回 **`206 Partial Content`** 实现拖动播放（详见第 6 篇）。

---

## 1.5 面试 60 秒口述稿

> **场景：面试官让你“先整体介绍一下 EchoFrame 的技术架构和核心难点”。**
>
> “EchoFrame 是一个面向视频播放和实时互动场景的社区后端系统，基于 Java 17 和 Spring Boot 3.5.4，单进程同时提供 `:8101` 的 HTTP 业务接口和 `:9101` 的 Netty WebSocket 弹幕长连接入口。  
> 整个系统的核心设计思路是围绕 MySQL 作为权威数据源，拆出**三条异步解耦边界**：第一条是实时弹幕链路，Netty 通过 Boss、Worker、单连接业务协调池和共享准备池隔离 I/O 与阻塞操作，收到 RocketMQ 的 `SEND_OK` 后按 EventLoop 分片批量广播，消费端按视频 20ms 合并落库并通过 `READ_COMMITTED` 和墓碑表处理重投幂等；第二条是异构数据同步，核心改稿走事务 `afterCommit` 删缓存加版本校验，高频统计和 ES 搜索索引通过 Canal 订阅 Binlog 异步刷新，搜索结果再回查 MySQL 过滤未发布视频；第三条是 3GB 内大文件上传，采用 MinIO Presigned POST 客户端直传，并用两段 5 秒短事务加递增围栏号把耗时的对象合并剥离到数据库事务外执行。  
> 同时模块边界上我们抽出了 `VideoLookup` 配合 ArchUnit 防止服务循环依赖，AI Agent 侧不直连业务库，全部通过受控的 `agentbridge` HTTP 接口交互。”

---

## 1.6 不能过度承诺的边界

1. **单体进程与横向扩展边界**：当前 EchoFrame 业务服务在源码上是单体部署形态（内存布隆过滤器 `BitMapBloomUtil`、单机内存房间表 `RoomBatchBroadcaster`、单进程 `BulletWriteScheduler` 单视频串行锁）。面试时应坦诚说明哪些机制仅在单实例内生效，若水平扩容多节点需要如何演进（Redisson 布隆过滤器、Redis Pub/Sub 或 MQ 广播跨机路由、仍靠 DB 行锁兜底）。
2. **启动全量任务边界**：`FullSyncVideoToEs`、`FullSyncUserToEs`、`FullSyncVideoToBloom` 均在启动时一次性 `list()` 全表加载，仅适合中小规模数据；海量数据下需改为分批游标同步或离线任务。
3. **中间件原理与源码事实区分**：不要把教材里的最佳配置说成源码已实现（例如源码中 `VideoEs`/`UserEs` 实际均为 `ik_smart` 而非 `ik_max_word`；Redis 连接池默认 `max-active=8`），明确区分**源码现状**与**优化建议**。

---

## 1.7 第 1 篇分层验收题（先脱稿作答，再展开核对）

1. **[L2 启动与架构追踪]**：EchoFrame 业务后端启动时，除了监听 `:8101` 和 `:9101`，还自动启动了哪 4 个 `CommandLineRunner`、哪 3 个 `@Scheduled` 任务以及 1 个条件启动的 `ApplicationReadyEvent` 后台工作器？
2. **[L3 设计动机与表结构]**：为什么要把 `video` 与 `video_stats` 做 1:1 动静拆表？`VideoLookup` 配合 `BusinessArchitectureTest` 解决了什么架构问题？`idx_bullet_video_playback(video_id, playback_time, bullet_id)` 为什么把 `bullet_id` 放到第三列？
3. **[L4 跨中间件综合取舍]**：对比 InnoDB 的 `READ_COMMITTED` 与 `REPEATABLE_READ` 在锁机制上的差异，说明为什么弹幕批落库显式指定 `READ_COMMITTED`；并解释为什么 MinIO 上传选 `Presigned POST` 而不是 `Presigned PUT`。

<details>
<summary>点击展开参考答案</summary>

1. **L2 参考要点**：
   - **4 个 `CommandLineRunner`**：`FullSyncVideoToBloom`（灌入本地布隆过滤器）、`FullSyncVideoToEs`（视频按 500/批同步 ES）、`FullSyncUserToEs`（用户按 500/批同步 ES）、`CanalClient`（另起后台线程循环拉取 Binlog）。
   - **3 个 `@Scheduled`**：`NettyService.sampleQueue`（1s 采样弹幕业务池与准备池积压）、`DanmakuMetrics.report`（30s 上报分阶段延迟直方图）、`UploadSessions.clean`（60s 清理过期上传会话与孤儿对象）。
   - **1 个 `ApplicationReadyEvent`**：`CommentWatchWorker.start`（仅当 `tianmu.comment-watch.enabled=true` 时注册，每 5s 轮询评论值守分析与回复发送）。
2. **L3 参考要点**：
   - **动静拆表**：`video` 存低频变更的标题/简介/URL/状态，`video_stats` 存高频更新的播放/点赞/弹幕/投币计数与 `bullet_revision`；拆表避免高频更新统计把静态元数据行的行锁拖住，也便于缓存分层与 Canal 针对 `video_stats` 单独做批次合并。
   - **`VideoLookup` + ArchUnit**：将“校验视频是否存在/已发布、加行锁、批量过滤已发布 ID”下沉到仅依赖 `VideoMapper` 的只读组件 `VideoLookup`，配合 `BusinessArchitectureTest` 强制禁止 `Like/Coin/Favorite/BulletServiceImpl` 反向依赖 `VideoService`，从根源阻断循环依赖。
   - **第三列 `bullet_id`**：同一个播放时间点（`playback_time`）可能同时存在多条弹幕，仅用 `playback_time > ?` 做游标会漏掉同时间戳后续弹幕；把唯一递增主键 `bullet_id` 放进联合索引第三列，才能支撑 `(playback_time > ? OR (playback_time = ? AND bullet_id > ?)) ORDER BY playback_time, bullet_id LIMIT 501` 稳定翻页且免 `filesort`。
3. **L4 参考要点**：
   - **`RC` vs `RR`**：`RR` 下当前读（`FOR UPDATE`、唯一键检查等）会加 Next-Key Lock（行锁 + 间隙锁）以防幻读，高并发批量写弹幕与删除弹幕交叉时易出现间隙锁互等死锁；`RC` 关闭间隙锁只保留记录锁，再通过按 `videoId` 升序对 `video` 行加显式 `FOR UPDATE` 协调写入与删除，降低锁冲突与死锁概率（但不能宣称绝对无死锁）。
   - **`Presigned POST` vs `PUT`**：S3 协议中 `Presigned PUT` 不强制把 `Content-Length` 纳入签名校验，恶意客户端拿到小分片链接可能上传远超预期的脏数据；`Presigned POST` 在签名的 `PostPolicy` 中声明 `["eq","$key",key]` 和 `["content-length-range", size, size]`，MinIO 服务端会在接收时强制校验精确字节长度。

</details>

> 全部过关后，继续翻开 **[第 2 篇（EF-5）：统一鉴权、热点缓存与高并发一键三连](02-auth-cache-and-triple-action.md)**！
