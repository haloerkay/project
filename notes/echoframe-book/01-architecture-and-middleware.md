# 第 1 篇：EchoFrame 全局架构、启动全流程、17 张表与 7 大中间件从 0 到 1

> **本篇定位**：先把整座大楼的“结构施工图”和“建材原理”彻底立起来。读完本篇，你应该能合上文档、在白纸上画出 EchoFrame 的全部组件、启动顺序、核心表关系，并讲清为什么每个中间件非用不可。  
> **重点分级**：`★★★` 必须吃透并能脱稿讲清 ｜ `★★` 理解机制与取舍 ｜ `★` 建立全局认知，了解即可

---

## 1.1 全局系统架构与完整请求生命周期 `★★★`

### 1.1.1 物理部署与双入口拓扑
`EchoFrame`（内部 Maven 坐标 `com.orangecode:tianmu`）在架构上由**三大独立子系统**组成，你的学习范围严格聚焦在**业务后端**（`src/`）：

1. **业务后端单体服务（`src/`，主攻核心）**：单个 Spring Boot 3.5.4 进程内同时运行两个网络服务器：
   - **HTTP 服务器（内嵌 Tomcat，`:8101/api`）**：承载常规 REST 请求（注册登录、视频详情、互动三连、评论、上传会话、媒体流播放、搜索）。
   - **WebSocket 长连接服务器（内嵌 Netty 4.2，`:9101/ws/bulletScreen/{videoId}`）**：承载千人同房的实时弹幕双向通信。
2. **独立 Agent 服务（`agent/`，`:8201`，收缩为仅了解接口边界）**：负责 AI 反馈报告与个人记忆。**铁律：Agent 绝不直连业务 MySQL**，必须经由业务后端暴露的 `/api/internal/agent/**`（`agentbridge/`）或独立打包的只读桥接服务（`:8202`）获取数据。
3. **前端站点（`front/`，跳过）**：Vue 3 SPA，经 Nginx 统一反代 HTTP 与 WebSocket 流量。

```mermaid
flowchart TB
    subgraph ClientLayer["接入层"]
        Browser["浏览器 / 播放器"] --> Nginx["Nginx 反向代理\n/api → :8101 ｜ /ws → :9101"]
    end

    subgraph BizApp["EchoFrame Java 业务后端 (Spring Boot 3.5.4 · Java 17)"]
        direction TB
        subgraph HttpStack["HTTP 链路 (:8101/api)"]
            Filter["CORS Filter"] --> Int["JWTInterceptor\n(白名单/服务Token/SessionAuthentication)"]
            Int --> Ctrl["13 个 Controller\nUser/Video/Bullet/Comment/File/Media/Search..."]
            Ctrl --> AppSvc["现代领域层 application/ (JdbcTemplate)\nSessionAuth · VideoLookup · UploadSessions · BulletWindows · CreatorWorkspace"]
            Ctrl --> MpSvc["传统业务层 service/impl/ (MyBatis-Plus)\nUserService · VideoService · CommentService · Like/Coin/Favorite"]
        end

        subgraph WsStack["Netty 实时弹幕链路 (:9101)"]
            Boss["bossGroup (1线程)\nAccept 连接"] --> Worker["workerGroup (2*CPU)\n编解码/心跳/分片写出"]
            Worker --> MsgGrp["messageGroup (16线程)\nWebSocketHandler + DanmakuSendQueue"]
            MsgGrp --> Prep["preparationPool (16线程)\nJSON/鉴权/视频校验/发MQ"]
            MsgGrp --> Broad["RoomBatchBroadcaster\n按EventLoop分片 + 100ms/50条合并"]
            Broad --> Worker
        end

        subgraph AsyncStack["后台消费与同步常驻线程"]
            Cons["RocketMQConsumer (4线程)\n批量拉取50条"] --> Sched["BulletWriteScheduler (4线程)\n按videoId 20ms合并 · 单视频串行"]
            Sched --> Ingest["BulletIngestionService\nRC隔离 · 排序加锁 · 墓碑防重"]
            CanalC["CanalClient (后台守护线程)\n批次合并统计 · 删除顺序屏障"]
            Jobs["定时任务 (@Scheduled)\nUploadSessions.clean / sampleQueue / CommentWatchWorker"]
        end

        Bridge["agentbridge/ (/api/internal/agent/**)\n受 agent.bridge.enabled 控制"]
    end

    subgraph Middleware["数据与中间件基础设施"]
        MySQL[("MySQL 8 (InnoDB)\n17张核心表 · 唯一权威源")]
        Redis[("Redis 7 (Lettuce 4~8)\nToken / 验证码 / 热点Hash / 窗口缓存")]
        MQ["RocketMQ\nTopic: tianmu-topic"]
        CanalS["Canal Server 1.1.7\n伪装Slave拉取ROW Binlog"]
        ES[("Elasticsearch + IK\nvideo / user 倒排索引")]
        MinIO[("MinIO (S3)\ntianmu-upload 桶")]
    end

    Nginx --> Filter
    Nginx --> Boss
    AppSvc & MpSvc <--> MySQL
    AppSvc & MpSvc <--> Redis
    AppSvc <--> MinIO
    Ctrl <--> ES
    Prep -->|"异步发送 SEND_OK"| MQ --> Cons
    Ingest --> MySQL
    MySQL -. "Binlog" .-> CanalS -. "TCP拉取" .-> CanalC
    CanalC --> Redis
    CanalC --> ES
    CanalC -. "ACK前写预热队列" .-> Bridge
    Agent["独立 Agent 服务 (:8201)"] -. "HTTP + JWT/ServiceToken" .-> Bridge
```

> [!IMPORTANT]
> **必须印在脑子里的“两阶段解耦”核心思想**：  
> 在 EchoFrame 中，**写 MySQL 是所有业务状态的唯一终点**。但为了兼顾实时性与高吞吐，系统把整条数据流切成了 **3 个异步边界**：
> 1. **弹幕实时广播 vs 落库持久化**（通过 RocketMQ 解耦）；
> 2. **MySQL 权威写入 vs Redis/ES 派生视图更新**（通过 Canal Binlog 解耦）；
> 3. **上传元数据事务 vs MinIO 大文件合并 I/O**（通过租约围栏把 MinIO 剥离出 DB 事务）。

---

### 1.1.2 进程启动全生命周期：从 `main()` 到对外服务 `★★`

很多同学读 Spring Boot 项目只看 Controller，面试官一问 *“你这个服务启动的时候做了哪些预热、起了哪些后台线程、停机时怎么保证不丢消息？”* 就答不上来。下面是 EchoFrame 真实的启动与停机顺序：

```mermaid
sequenceDiagram
    participant JVM as TianmuApplication.main()
    participant Spring as Spring 容器初始化 Bean
    participant Netty as NettyService (@PostConstruct)
    participant Runners as 4个 CommandLineRunner
    participant Sched as @EnableScheduling 定时任务

    JVM->>Spring: 1. 扫描 @MapperScan("com.orangecode.tianmu.mapper") 与全部 Bean
    Spring->>Spring: 2. 初始化基础设施 Bean：<br/>• DataSource (MySQL, rewriteBatchedStatements=true)<br/>• StringRedisTemplate (Lettuce 4~8) & Redisson<br/>• MinioClient (OkHttp: connect 5s / rw 60s / call 90s)<br/>• CanalConnector (连接 → subscribe(".*\\..*") → rollback未确认位点!)<br/>• BulletWriteScheduler (启动 4 个 danmaku-writer 守护线程)<br/>• RocketMQConsumer (prepareStart: 设批50/4线程/200ms拉取)
    Spring->>Netty: 3. @PostConstruct start() 另起 netty-starter 线程绑定 :9101
    Spring->>Runners: 4. 容器就绪后触发 CommandLineRunner：<br/>• FullSyncVideoToBloom → 全量 videoId 灌入本地布隆过滤器<br/>• FullSyncVideoToEs → 全量视频按 500/批同步到 ES<br/>• FullSyncUserToEs → 全量用户同步到 ES<br/>• CanalClient.run() → 启动后台线程死循环拉取 Binlog
    Spring->>Sched: 5. 周期任务生效：<br/>• NettyService.sampleQueue (每1s采样队列积压)<br/>• UploadSessions.clean (每60s清理过期分片与废弃合并对象)<br/>• CommentWatchWorker (开启时定时轮询值守队列)
```

> [!TIP]
> **面试加分细节**：留意 [CanalConfig.java:55-58](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L55-L58) 启动时为什么要调一次 `connector.rollback()`？  
> 因为如果上次进程崩溃前拉了一批 Binlog 还没来得及 `ack`，重启后调用 `rollback()` 可以显式回退到最后一次已 `ack` 的位点，防止跳过崩溃前未处理完的数据！同样，[NettyService.java:147-166](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L147-L166) 的 `@PreDestroy` 停机顺序也极为讲究（第 3 篇详解）。

---

### 1.1.3 核心配置文件逐项解密（[application.yml](../../EchoFrame/src/main/resources/application.yml#L1-L89)） `★★`

| 配置项 | 默认值 | 为什么这样配（源码级作用） |
| :--- | :--- | :--- |
| `spring.datasource.url` | `...&rewriteBatchedStatements=true` | **极其关键！** MySQL JDBC 驱动默认 `batchUpdate` 仍是逐条发网络包；开启此参数后驱动会把 50 条 `INSERT` 拼成单条多值 `INSERT VALUES (...),(...)`，实测批量写入性能提升数倍。 |
| `mybatis-plus.global-config.db-config.logic-delete-field` | `isDelete` (1删 / 0正常) | MyBatis-Plus 查询自动拼 `WHERE is_delete = 0`；但注意 **`JdbcTemplate` 手写 SQL 不会自动拼**，所以 `BulletIngestionService`/`UploadSessions`/`CreatorWorkspace` 全部显式写了 `AND is_delete = 0`！ |
| `spring.data.redis.lettuce.pool` | `min-idle=4, max-active=8, max-wait=5s` | 生产调优提醒：高并发场景下 8 个连接配合 Netty 16 个准备线程可能产生短暂排队，面试可讨论连接池大小与压测瓶颈。 |
| `netty.danmaku-business-threads` | `16` | 同时控制 `messageGroup` 和 `preparationPool` 的线程数。 |
| `netty.danmaku-async-window` | `2` | 单条 WebSocket 连接允许同时处于“等待 MQ 确认”状态的弹幕滑动窗口大小。 |
| `netty.danmaku-batch.*` | `window-ms=100, max-items=50, max-bytes=16384` | 房间批量广播的三大刷盘触发阈值。 |
| `agent.bridge.enabled` | `false` | 默认关闭内部 Agent 桥接端点，最小暴露面原则；开启后才注册 `agentbridge` 控制器。 |

---

## 1.2 源码包结构地图与架构防循环依赖设计 `★★`

`EchoFrame/src/main/java/com/orangecode/tianmu/` 共 189 个 Java 类，但真正承担核心工程逻辑的只有 **6 大功能块**：

```text
com.orangecode.tianmu
├── TianmuApplication.java          # 启动入口
├── config/ (7)                     # WebConfig(注册JWT拦截器)、CanalConfig、MinioConfig、RedissonConfig、ThreadPoolConfig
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
├── mapper/ (12) + model/ (36)      # MyBatis-Plus Mapper + Entity/DTO/VO/ES 文档模型
├── common/ & exception/ & utils/   # DanmakuMetrics(分阶段延迟监控)、JwtUtil、BitMapBloomUtil、GlobalExceptionHandler
└── agentbridge/ (27) ★隔离边界     # /api/internal/agent/** 桥接接口 (只读或人工确认发布)
```

> [!TIP]
> **亮点设计：用 `VideoLookup` + ArchUnit 消灭循环依赖**  
> 在传统 Spring 项目里，`VideoService` 要调 `LikeService`/`BulletService` 组装详情页，而 `LikeService`/`BulletService` 又要调 `VideoService` 查视频是否存在，极易形成循环依赖（靠 `@Lazy` 打补丁治标不治本）。  
> EchoFrame 专门抽出了只读边界类 [VideoLookup.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/VideoLookup.java#L10-L40)（只依赖 `VideoMapper`，提供 `requirePublished`、`lockPublished`、`publishedIds`），并在测试 `BusinessArchitectureTest` 中用 **ArchUnit** 硬编码架构规则：**禁止 `Like/Coin/Favorite/BulletServiceImpl` 依赖 `VideoService`**！这是一个非常漂亮的 DDD/模块边界面试谈资。

---

## 1.3 17 张核心数据库表关系图与索引精解 `★★★`

打开 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L1-L194)，所有表统一使用 **InnoDB + `utf8mb4_bin`**（注意 `_bin` 二进制排序规则区分大小写，且支持 Emoji 弹幕/评论）。

```mermaid
erDiagram
    user ||--|| user_stats : "1:1 动静分离"
    user ||--o{ video : "投稿 (idx_video_owner)"
    video ||--|| video_stats : "1:1 动静分离 + bullet_revision"
    category ||--o{ video : "分类"
    user ||--o{ upload_session : "分片上传租约 (fence/lease_until)"
    upload_session ||--o| file : "合并完成后落库"
    video ||--o{ bullet : "弹幕 (idx_bullet_video_playback)"
    video ||--o{ deleted_bullet : "已删弹幕墓碑 (SHA-256指纹)"
    video ||--o{ comment : "评论树 (parent_comment_id)"
    video ||--o{ like : "uq_like_user_video"
    video ||--o{ favorite : "uq_favorite_user_video"
    video ||--o{ coin : "uq_coin_user_video"
    user ||--o{ user_video_history : "PK(user_id,video_id)"
    video ||--o| comment_watch_plan : "72h评论值守计划"
    comment_watch_plan ||--o{ comment_watch_item : "reply_id UNIQUE"
```

### 重点表索引设计拆解（为什么每个索引都长这样？）
1. **`bullet` 表的两个联合索引**（[L15-16](../../EchoFrame/deploy/site/business-schema.sql#L15-L16)）：
   - `idx_bullet_video_created(video_id, create_time)`：服务于创作者管理页按发送时间倒序查最新弹幕，以及 Agent 按时间段做弹幕统计分析。
   - `idx_bullet_video_playback(video_id, playback_time, bullet_id)`：**专为播放窗口游标分页量身定制！** `WHERE video_id=? AND playback_time>=? AND playback_time<? ORDER BY playback_time, bullet_id LIMIT 501` 完全走索引有序扫描（`Using index condition`，无 `filesort`！），且把 `bullet_id` 放在第三列保证同一播放毫秒有多条弹幕时分页游标绝对稳定不漏不重。
2. **互动三表的联合唯一键**（[L29](../../EchoFrame/deploy/site/business-schema.sql#L29)、[L46](../../EchoFrame/deploy/site/business-schema.sql#L46)、[L70](../../EchoFrame/deploy/site/business-schema.sql#L70)）：
   - `UNIQUE KEY (user_id, video_id)`：把 `user_id` 放第一列既防同一用户重复互动，又能顺便支持“查询某用户点赞/收藏/投币过的所有视频”（最左前缀匹配）。
3. **`upload_session` 的两个索引 + 两个 `CHECK` 约束**（[L148-151](../../EchoFrame/deploy/site/business-schema.sql#L148-L151)）：
   - `ix_upload_owner(owner_id, file_hash, created_at)`：极速定位同用户同文件哈希的未过期会话实现断点续传。
   - `ix_upload_cleanup(expires_at, cleaned_at)`：定时清理任务每分钟只扫过期未清理的 3 条，绝不扫全表。
   - `CHECK (status IN ('UPLOADING','MERGING','COMPLETE'))` 与 `CHECK (size_bytes BETWEEN 1 AND 3221225472)`：把业务不变量下沉到数据库约束层。
4. **主键选型**：除 `category`（自增 `INT`）和 `upload_session`（`CHAR(36)` ASCII UUID）外，业务主键全部采用 **64 位雪花算法 `BIGINT`**（`IdUtil.getSnowflake`），趋势递增（对 InnoDB B+ 树页分裂友好），且无需插入 DB 就能提前在 Netty 准备池生成 `bullet_id` 贯穿全链路做幂等键！

---

## 1.4 七大中间件从 0 到 1 原理深度教材 `★★★`

> **阅读建议**：这一节把 EchoFrame 背后的 7 个中间件讲到**能直接答大厂一面八股**的深度。每一节都按「① 解决什么痛点 → ② 底层核心原理 → ③ 在 EchoFrame 里怎么用」展开。

### 1. MySQL InnoDB：索引、MVCC、锁机制与三类日志
- **为什么需要理解它？** EchoFrame 的高并发写（一键三连、每秒 250 条弹幕批落库、创作者删弹幕、并发分片合并）全部压在 MySQL InnoDB 上，面试官 100% 会顺着代码追问事务隔离级别和锁。
- **底层核心原理**：
  1. **B+ 树与聚簇索引**：InnoDB 磁盘数据按 16KB 页组织；主键 B+ 树的叶子节点直接存整行记录（聚簇索引），二级索引叶子节点存索引列 + 主键值。如果查询列全在二级索引里叫**覆盖索引**（不用回表），否则需按主键再查一次聚簇索引（回表）。
  2. **MVCC（多版本并发控制）**：每行记录隐含 `trx_id`（最后修改它的事务 ID）和 `roll_pointer`（指向 Undo Log 里的历史版本链表）。普通 `SELECT`（快照读）不加锁，而是生成一个 **ReadView**（记录当前活跃事务 ID 列表），沿着 Undo Log 版本链找到对本事务可见的最新版本。
     - **RC（Read Committed）**：**每条 `SELECT` 语句**都重新生成新的 ReadView → 能看到其他事务刚刚提交的数据（无不可重复读保护），但**只在主键/唯一索引记录上加行锁（Record Lock），基本不加间隙锁（Gap Lock）**。
     - **RR（Repeatable Read，MySQL 默认）**：**整个事务第一次 `SELECT`** 时生成一次 ReadView 并复用到底 → 同一事务内多次快照读结果一致；但在当前读（`SELECT ... FOR UPDATE`、`UPDATE`、`DELETE`）时会加 **Next-Key Lock（行锁 + 间隙锁）** 锁住索引区间防幻读，高并发批量写入时极易因间隙锁互相等待引发死锁！
  3. **三类核心日志**：
     - **Undo Log（InnoDB 层）**：记录反向操作，负责事务回滚和 MVCC 历史版本读取；
     - **Redo Log（InnoDB 层，WAL 预写日志）**：记录物理数据页的修改，先顺序写 Redo Log 再异步刷脏页（Checkpoint），宕机重启靠它重放保**持久性（Durability）**；
     - **Binlog（MySQL Server 层）**：记录逻辑变更（Canal 依赖 **ROW 模式**，明确记下每一行改前改后的所有列值），靠**两阶段提交（2PC）**保证 Redo Log 与 Binlog 逻辑一致，供主从复制和 Canal 订阅。
- **在 EchoFrame 的直接映射**：
  - `BulletIngestionService` 显式用 **`Isolation.READ_COMMITTED`** 躲开 RR 间隙锁，并用 `TreeSet` 按 `videoId` 升序加 `FOR UPDATE` 降低与删弹幕的死锁概率；
  - `VideoServiceImpl.tripleAction` 用 `UPDATE ... WHERE coin_count > 0` 触发当前读 + 排他行锁防超扣；
  - `CommentWatch` 用 `FOR UPDATE SKIP LOCKED` 跳过已被其他事务锁住的行，实现无阻塞任务队列。

### 2. Redis：高性能单线程模型、持久化与缓存三大难题
- **底层核心原理**：
  1. **为什么这么快？** ① 纯内存操作；② 核心命令执行采用**单线程 + I/O 多路复用（epoll）**，省去多线程锁竞争与上下文切换（Redis 6+ 仅将网络包读写/解析多线程化，命令执行仍是单线程）；③ 高效底层数据结构（`SDS` 动态字符串、`listpack`/`hashtable` 实现的 Hash、`skiplist` 实现的 ZSet）。
  2. **持久化（RDB vs AOF）**：RDB 是定时 `fork` 子进程做内存二进制快照（恢复快，但可能丢上次快照后的数据）；AOF 记录每条写命令追加日志（`everysec` 最多丢 1 秒，支持 AOF Rewrite 瘦身）；生产常开 RDB+AOF 混合持久化。
  3. **过期删除与内存淘汰**：惰性删除（访问时发现过期再删）+ 定期随机抽查删除；内存达到 `maxmemory` 时按淘汰策略（如 `allkeys-lru` / `volatile-lru`）驱逐 Key。
  4. **三大缓存经典问题与应对**：
     - **缓存穿透**（查根本不存在的 ID，缓存和 DB 都查不到）→ 布隆过滤器（极小内存判断“一定不存在”或“可能存在”）或缓存空对象短 TTL；
     - **缓存击穿**（某热点 Key 过期瞬间大量请求打穿到 DB）→ 热点续期（EchoFrame 命中即续期 3 天）或互斥锁重建；
     - **缓存雪崩**（大面积 Key 同时过期或 Redis 不可用）→ 随机打散 TTL + 客户端异常降级直查 DB（EchoFrame 的 `BulletWindows` 和 `BulletServiceImpl` 均在 `catch` 里静默降级读 MySQL）。
- **在 EchoFrame 的直接映射**：单点登录在线态（`String`）、热点视频详情（`Hash` + `sourceVersion`）、弹幕窗口首页缓存（`String JSON` + `bullet_revision` 版本号）。

### 3. Linux I/O 多路复用（`epoll`）与 Netty 架构原理
- **为什么传统 BIO 撑不住弹幕长连接？**  
  BIO（阻塞 I/O）要求 1 个 TCP 连接绑定 1 个 Java 线程（每个线程默认占 ~1MB 栈内存），1 万个观众在线就需要 1 万个线程，光是内存和 CPU 上下文切换就会把 4 核服务器直接打死。
- **Linux `select / poll / epoll` 演进**：
  - `select` / `poll`：每次都要把全部几千个文件描述符（fd）从用户态拷贝到内核态，内核再 $O(N)$ 轮询一遍找谁有数据，连接数一多 CPU 直接空转打满（且 `select` 有 1024 上限）。
  - **`epoll`（红黑树 + 就绪链表）**：`epoll_ctl` 只在连接建立/断开时把 fd 注册进内核红黑树；网卡收到数据触发硬中断，内核回调函数直接把就绪 fd 挂进就绪链表；`epoll_wait` 只返回真正活跃的少数连接，复杂度降至 $O(1)$！
- **Netty 核心四大基石**：
  1. **主从 Reactor 模型**：`BossGroup` 专职 `accept` 连接；`WorkerGroup` 的每个 `EventLoop` 内部独占一个 `Selector`（底层在 Linux 用 `epoll`）和任务队列，**一条 Channel 一生只绑死在一个 EventLoop 上**，所有 I/O 回调天然线程安全。
  2. **ChannelPipeline 责任链**：入站事件从头到尾（解码 → 业务处理），出站事件从尾到头（编码 → 写 Socket）；通过在 `addLast(eventExecutorGroup, handler)` 指定独立线程池，把耗时的 Redis/MySQL/MQ 调用剥离出 I/O 线程。
  3. **ByteBuf 零拷贝与引用计数**：Netty 的 `ByteBuf` 用读/写双指针替代 JDK `ByteBuffer` 的 `flip()`，支持堆外直接内存（减少 JVM 堆到内核缓冲区的一次拷贝）；`Unpooled.wrappedBuffer(byte[])` 零拷贝包装数组，`retainedDuplicate()` 共享底层内存只递增引用计数 `refCnt`，写完 `release()` 归零回收。
  4. **高/低水位线与背压**：写缓冲区积压超过高水位（默认 64KB）时 `channel.isWritable()` 变 `false`，降到低水位（32KB）恢复 `true`，用来感知慢连接防止堆外内存 OOM。

### 4. RocketMQ 核心原理：存储、可靠性、重试与幂等
- **核心架构**：`NameServer`（无状态集群，存 Broker 路由表）；`Broker` 收到消息后**顺序追加写入 `CommitLog`**（机械/SSD 盘顺序写速度逼近内存），异步构建各 Topic/Queue 的轻量索引 **`ConsumeQueue`**（存 CommitLog 偏移量、大小、Tag 哈希）。
- **为什么推模式（PushConsumer）本质是“长轮询拉取”？**  
  `DefaultMQPushConsumer` 底层依然是客户端主动向 Broker 发 Pull 请求，但 Broker 没消息时会挂起请求一段时间（长轮询），有新消息立刻返回——既保证了实时性，又能由消费端按自身消费能力控速（如 EchoFrame 设置 `pullBatchSize = 50`、`pullInterval = 200ms`）。
- **可靠性与重复消费**：
  - 生产端：`asyncSend` 注册回调等待 Broker 返回 `SendStatus.SEND_OK`（代表已按配置刷盘/同步主从）；
  - 消费端：先落库再 ACK（返回 `CONSUME_SUCCESS`）。若落库成功但返回 ACK 前网络断了或进程挂了，Broker 没收到确认就会把同一批消息重新投递给同组其他消费者——因此**消息队列在分布式下只能保“至少一次（At-Least-Once）”，精确一次必须靠消费端幂等实现**！
  - 部分失败重投：当批量拉取 50 条里只有 1 条失败时，直接返回 `RECONSUME_LATER` 会让全部 50 条重放；调用 `consumer.sendMessageBack(msg, delayLevel, brokerName)` 可以只把那 1 条送进 `%RETRY%group` 延迟重试队列，其余 49 条正常推进位点。

### 5. Canal 1.1.7：基于 Binlog 的 CDC（变更数据捕获）
- **工作原理（3 步）**：
  1. Canal Server 配置成伪装的 MySQL Slave，向 MySQL Master 发送 `dump` 协议；
  2. MySQL Master 推送 `ROW` 格式的 Binlog 二进制流（只含**已提交事务**的每行变更前/后镜像）；
  3. Canal Server 解析成 Protobuf `Entry`/`RowChange` 供 Canal Client 拉取（`getWithoutAck` → 业务消费 → `ack` / `rollback`）。
- **核心价值**：把业务代码从 Redis/ES 同步泥潭里彻底解放出来，且变更按 Binlog 提交顺序严格有序，天然适配“热点统计刷新 + 搜索索引同步 + 下游事件触发”。

### 6. Elasticsearch + IK：全文检索与近实时（NRT）
- **倒排索引（Inverted Index）**：MySQL 的 `LIKE '%关键词%'` 无法利用 B+ 树最左前缀，只能全表扫描；ES 在写入文档时通过 **IK 分词器**（`ik_max_word` 细粒度建索引、`ik_smart` 粗粒度搜索）把标题拆成词项（Term），建立 `Term → [DocID 列表 + 词频 + 位置]` 的倒排表，毫秒级完成模糊匹配与 BM25 相关性打分。
- **近实时（NRT）延迟**：文档写入 ES 后先进入内存 Buffer，默认每隔 1 秒 `refresh` 生成不可变 Segment 才可被搜索，加上 Canal 异步传输耗时，ES 必然存在短暂状态滞后——这就是 EchoFrame 在 `SearchController` 里必须回查 MySQL `publishedIds` 的根本原因。

### 7. MinIO（S3 协议）：对象存储、预签名机制与 HTTP Range
- **为什么视频不放 Tomcat 本地盘或 MySQL？** MySQL 存大 BLOB 会撑爆 Buffer Pool 拖垮事务和主从同步；应用本地盘无法在多实例间共享。对象存储（MinIO/OSS/S3）以扁平 `Bucket + ObjectKey` 管理海量文件，天然支持分片直传、高吞吐流式读取和生命周期清理。
- **Presigned PUT vs Presigned POST（高频安全考点！）**：
  - `Presigned PUT` 把签名拼在 URL 查询参数里，浏览器直传时 S3 协议**不会强制把 `Content-Length` 锁进签名范围**，恶意用户拿到 5MiB 签名可以往里塞 5GB 垃圾；
  - `Presigned POST` 通过服务端签名的 Base64 `Policy` 表单明确锁死 `["content-length-range", size, size]` 和 `["eq", "$key", key]`，MinIO 接收上传时如果字节数差 1 个字节都会直接拒绝！
- **服务端零下载合并 `composeObject`**：不需要后端把 600 个 5MiB 分片下载到 JVM 再拼接上传，直接通知 MinIO 服务端内部把多个分片按顺序组合成目标对象（配合 `matchETag` 防分片被篡改）。
- **HTTP `Range` 协议（RFC 9110）**：浏览器 `<video>` 拖动进度条时，会发请求头 `Range: bytes=10485760-15728639`；服务端只从 MinIO 读取这段偏移量字节流，返回状态码 **`206 Partial Content`**、响应头 `Accept-Ranges: bytes` 和 `Content-Range: bytes start-end/totalSize`，实现秒级拖动播放。

---

> **第 1 篇过关自检**：合上文档，试着回答这 3 个全局问题——
> 1. EchoFrame 业务后端启动时，除了监听 `:8101` 和 `:9101`，还自动起了哪几个常驻后台线程/预热任务？
> 2. 为什么要把 `video` 和 `video_stats` 拆表？`VideoLookup` 是为了解决什么架构问题？
> 3. 弹幕落库为什么要显式用 `READ_COMMITTED`？MinIO 为什么用 Presigned POST 而不用 PUT？
>
> 全都答上来后，继续翻开 **[第 2 篇（EF-5）：统一鉴权、热点缓存与高并发一键三连](02-auth-cache-and-triple-action.md)**！
