# 大厂后端高频八股（可直接背诵版）· 专题 08：分布式系统、Canal、ES、MinIO 与基础组件

> **适用目标**：字节 / 阿里 / 美团 / 腾讯【后端日常实习】（Java 17 / Spring Boot 3 / MySQL 8 / Elasticsearch 8 / MinIO / Canal 主流口径）  
> **配套项目**：`EchoFrame`（Java 实时弹幕与视频社区，源码基线 `commit 8a93bae`） & `PaperPilot`（Python 递归多智能体与知识库，源码基线 `commit dcfb236`）  
> **使用说明**：每道题先背熟【直接背诵版】（约 160~290 字口语化结构答案，40~55 秒可直接脱口复述），再用【面试官追问与深挖】应对二连/三连拷打，最后借【如何引到项目上】切回读透的源码。文中严格区分**源码事实**与**工程审计/待实现设计**，避免绝对化表述。

---

## 一、专题知识框架

```mermaid
flowchart TD
    Root["分布式系统、搜索与对象存储全景 (Q1-Q27)"]

    Root --> Dist["分布式理论、事务与一致性"]
    Root --> Gov["高可用治理、限流与基础组件"]
    Root --> Sync["CDC 同步 (Canal) 与搜索引擎 (ES)"]
    Root --> Obj["对象存储 (MinIO/S3) 与媒体流"]
    Root --> Infra["网络路由、RPC 与底层算法"]

    Dist --> D1["CAP / BASE 与 Raft 共识\n(Q1, Q24)"]
    Dist --> D2["分布式事务全谱系\n2PC/3PC · TCC · 本地消息表 · MQ事务 · Saga (Q2, Q19)"]
    Dist --> D3["接口幂等与客户端重试设计\n唯一键 / Token / 状态机 / 乐观锁 (Q3)"]
    Dist --> D4["租约 Lease + Fencing Token 围栏\n与多文件崩溃一致性 (Q5, Q25)"]
    Dist --> D5["分布式 ID (Snowflake)\n64 位结构与时钟回拨 (Q4)"]

    Gov --> G1["限流 4 算法与 Redis+Lua\n固定/滑动窗口 · 漏桶 · 令牌桶 (Q6)"]
    Gov --> G2["熔断三态机与降级策略\nClosed / Open / Half-Open (Q7)"]
    Gov --> G3["超时、重试退避与防风暴\n指数退避 + Jitter + 预算上限 (Q27)"]

    Sync --> S1["Canal 原理与位点安全\n伪装 Slave · ROW · ACK/rollback (Q8)"]
    Sync --> S2["Canal 批内合并与删除顺序屏障\n热点统计减压与异常审计 (Q20)"]
    Sync --> S3["ES 倒排索引 · IK 分词 · 分片路由\nTerm/FST · ik_max_word/ik_smart (Q9, Q18, Q23)"]
    Sync --> S4["ES 写入 NRT 与深分页\nrefresh/translog/flush · search_after (Q10, Q11)"]
    Sync --> S5["ES 与 MySQL 同步及回查过滤\n增量同步 + 权威源可见性兜底 (Q12)"]

    Obj --> O1["分片上传与断点续传架构\n对象 I/O 与 DB 事务解耦 (Q15)"]
    Obj --> O2["Presigned POST vs PUT 安全差异\nPolicy 强制锁 key 与长度 (Q16)"]
    Obj --> O3["HTTP Range 流式拖动播放\n206 / 416 / Content-Range (Q17)"]
    Obj --> O4["对象存储 vs 文件系统/HDFS\n直传与代理权衡 (Q26)"]

    Infra --> I1["一致性哈希与虚拟节点\n抗扩缩容雪崩与倾斜 (Q13)"]
    Infra --> I2["布隆过滤器原理与误判率\nm/k 权衡与不能删除原因 (Q14)"]
    Infra --> I3["负载均衡 (L4/L7) 与 RPC 基础\nLVS/Nginx · 代理/序列化/服务发现 (Q21, Q22)"]
```

---

## 二、项目高频联动 Top 5

1. **租约 + 递增围栏号（Fencing Token）双项目共鸣 → 分布式锁/并发写入杀手锏**：面试官问“锁过期旧写者醒来覆盖新数据怎么办”，同时亮出 **EchoFrame** [`UploadSessions.merge()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L84)（5 分钟租约 + 单调 `fence` + 围栏隔离目标对象名 `upload_{id}_{fence}`）与 **PaperPilot** [`VaultWriteQueue.claim_writer()`](../../paperpilot/src/research/vault_write_queue.py#L776-L816) + [`run_fenced()`](../../paperpilot/src/research/vault_write_queue.py#L951-L976)（`lease_generation` 递增围栏 + SQLite `BEGIN IMMEDIATE` 持锁发布）。
2. **Canal 批内合并 + 删除顺序屏障 + 回查过滤 → EchoFrame 异构数据同步**：从 Binlog ROW 同步切入，讲清 [`CanalClient.handleMessage()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L186-L246) 在 1000 条批内用 `LinkedHashMap` 合并 `video_stats` 热点统计，遇 `video` 表事件先刷盘作为**删除顺序屏障**，再衔接 [`SearchController.searchVideo()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L92-L111) 回查 MySQL 过滤未发布/已下架视频，并诚实点出 `CanalClient` 部分异常吞没审计项。
3. **分片直传 + Presigned POST + HTTP Range 播放 → EchoFrame 完整媒体链路**：串起 [`UploadObjects.sign()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L21-L29) 弃 PUT 选 **POST Policy** 锁死分片大小、[`UploadSessions.merge()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L77) 把 MinIO 合并 I/O 移出 DB 事务、以及 [`MediaController.video()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L126-L191) 验发布态后按 `Range` 返 **206 / 416** 流式透传。
4. **接口幂等边界与独立设计 → EchoFrame 消费去重 vs 客户端重试设计**：先亮出源码已实现的 [`BulletIngestionService.writeBatch()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L37-L87)（`bullet_id` 去重 + 载荷指纹比对 + `deleted_bullet` 墓碑表）和 [`VideoServiceImpl.tripleAction()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L375-L423)（唯一索引 + 条件扣减），再主动界定**当前 `bullet_id` 由服务端生成，尚未覆盖客户端超时重试**，引出“客户端 `requestId` + 唯一键 + 故障矩阵”的独立设计方案。
5. **失败分类驱动的熔断降级 → PaperPilot 工具可用性防雪崩**：讲完经典三态熔断器后，切入 [`tool_availability.py`](../../paperpilot/src/research/tool_availability.py#L66-L237) 如何将外部故障确定性分为**触发 `circuit_open=True` 的永久/配额/认证故障**与**仅降级切源的 429/403/TLS 故障**，并在 [`agent_graph.py`](../../paperpilot/src/research/agent_graph.py#L3327-L3382) 中短路后续调用，同时客观说明它属单次任务内快速熔断，区别于微服务带半开探测的全局熔断器。

---

## 三、高频面试题精讲（按面试频率从高到低）

### Q1. CAP 定理与 BASE 理论是什么？工程上为什么不能同时满足 CA？实际中间件如何取舍？（★★★）

- **【直接背诵版】**：CAP 定理指出，分布式数据系统在**一致性（C，读到最新写）**、**可用性（A，非故障节点必给非错响应）**和**分区容错性（P，网络断联仍可运行）**中最多满足两项。真实网络必然发生丢包和分区，**P 是工程必选项**，因此分区发生时只能在 **CP 与 AP** 间二选一：
  1. **CP 路线**：宁可拒绝少数派写请求也要保强一致，典型如 ZooKeeper、Etcd、Raft 共识组。
  2. **AP 路线**：允许节点继续响应但短暂返回旧值，典型如 DNS、Eureka、默认异步复制的 Redis 主从。
  3. **BASE 理论**：是对 AP 的工程化补充，即**基本可用（Basically Available）**、**软状态（Soft State）**和**最终一致性（Eventual Consistency）**，也是高并发互联网业务的主流折中。
- **【面试官追问与深挖】**：
  1. **没有发生网络分区时，系统能同时满足 C 和 A 吗？（PACELC 理论）**
     - 可以。PACELC 补充指出：分区（P）时在 A 与 C 间选；**无分区（E）时则在低延迟（L）与强一致（C）间选**。比如 MySQL 默认异步复制是 PA/EL，同步等从库会抬高正常延迟。
  2. **Nacos、ZooKeeper、Elasticsearch 分别偏向 CP 还是 AP？**
     - ZooKeeper 基于 ZAB 协议，选主期间不可写，偏向 **CP**；Nacos 临时实例用 Distro 走 **AP**、持久化实例用 Raft 走 **CP**；ES 主副写入需 quorum 确认，但检索受 `refresh_interval` 影响呈近实时最终一致。
  3. **MySQL 单机算 CA 系统吗？**
     - 单机不存在网络分区通常不套用 CAP；进入主从复制后，异步复制偏 AP（切主可能丢未同步事务），半同步复制向 CP 靠拢但在超时退化时仍会牺牲强一致。

---

### Q2. 分布式事务有哪些经典方案？2PC、TCC、本地消息表、MQ 事务消息、Saga 怎么选？（★★★）

- **【直接背诵版】**：分布式事务分**刚性强一致**和**柔性最终一致**两类，按一致性、吞吐与代码侵入度选型：
  1. **2PC（XA / Seata AT）**：协调者分准备和提交两阶段锁资源。XA 强一致但长锁吞吐低；Seata AT 靠一阶段提交 + `undo_log` 补偿换性能。
  2. **TCC（Try-Confirm-Cancel）**：业务拆为资源预留、确认、取消三接口，不长占 DB 行锁，适合**高并发资金/库存**，但代码侵入重，须处理空回滚、幂等和悬挂。
  3. **本地消息表 / RocketMQ 事务消息**：把本地 DB 变更与发消息绑定为原子语义（同库消息表或半消息 + 回查），下游靠消费幂等重试达成最终一致，是**异步高并发首选**。
  4. **Saga**：长流程拆成多个本地事务，失败逆序补偿，适合跨系统长链路，但无隔离性易脏读。
- **【面试官追问与深挖】**：
  1. **TCC 里的“空回滚”和“防悬挂”分别指什么？怎么解决？**
     - **空回滚**：Try 超时未到却先触发 Cancel，不能把未预留资源多加回去；**悬挂**：Cancel 完成后迟到的 Try 才到并永久冻结资源。解法是建**事务控制表**记录 `(xid, branch_id, status)`：Cancel 见无 Try 先插 `CANCELED` 态直接返，迟到 Try 见 `CANCELED` 直接拒。
  2. **本地消息表和 RocketMQ 事务消息怎么取舍？**
     - 本地消息表不绑定特定 MQ 特性但增加业务库写与扫表负担；RocketMQ 事务消息把半消息状态托管给 Broker 并定时回调 `checkLocalTransaction`，业务库更干净，但依赖 Broker 高可用。
  3. **Seata AT 模式怎么防不同全局事务并发改同一行？**
     - 一阶段提交前向 TC 申请**全局锁（Global Lock）**，二阶段回滚靠 `undo_log` 的 `beforeImage` 校验并反向 SQL 还原；但跨非 Seata 托管的普通 SQL 写仍可能引发脏写。
- **【如何引到项目上】**：EchoFrame 跨 MySQL 与 ES/Redis 不用 2PC，而是以 MySQL 为事实源靠 Canal 最终一致同步（[CanalClient.process()](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L88-L109)）；大文件合并把 MinIO I/O 移出事务，靠租约与围栏两段短事务协调（[UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L77)）。

---

### Q3. 接口幂等性怎么设计？唯一键、Token、状态机、乐观锁适用什么场景？客户端重试与 MQ 重投有何区别？（★★★）

- **【直接背诵版】**：幂等指同一请求执行一次与多次对持久状态结果一致，生产有四种通用方案：
  1. **数据库唯一索引 / 防重表**：用 `(user_id, video_id)` 或 `(user_id, request_id)` 唯一约束兜底**新增类**接口，是最硬核的防线。
  2. **Token 机制**：先领一次性 Token 存 Redis，提交时用 **Lua 原子校验并删除**，专防前端表单连点。
  3. **状态机约束**：`UPDATE ... SET status='PAID' WHERE id=? AND status='UNPAID'`，靠单向状态前置条件保护**更新类**接口。
  4. **版本号乐观锁**：`WHERE id=? AND version=?` 防并发覆盖。
  特别要区分**MQ 重投**（同事件 ID）与**客户端超时重试**（若 ID 在服务端生成，重试会拿新 ID 造成重复入库），后者必须由客户端透传稳定 `requestId` 并配合服务端幂等表识别。
- **【面试官追问与深挖】**：
  1. **Token 机制“先删 Token 再做业务”还是“先做业务再删 Token”？**
     - 一般**先 Lua 原子删 Token 再做业务**，防并发双请求穿透；代价是业务偶发超时需重刷 Token。若要求原请求可重试并复用结果，应改用幂等表状态机（`PROCESSING / SUCCEEDED / FAILED`）。
  2. **客户端用同一 `requestId` 却篡改了载荷怎么办？**
     - 幂等表必须同时存 `payload_hash`：同 `(user_id, request_id)` 且哈希一致才复用结果，哈希不一致直接返冲突错误（如 409）。
  3. **先 `SELECT` 不存在再 `INSERT` 为什么防不住并发重复？**
     - 并发请求会同时查到“不存在”再双双插入；必须依赖数据库**唯一约束**兜底，捕获 `DuplicateKeyException` 后按幂等语义查回结果。
- **【如何引到项目上】**：EchoFrame 已落地唯一键三连防重（[VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L375-L423)）与弹幕 `bullet_id`+载荷指纹+`deleted_bullet` 墓碑去重（[BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L40-L86)），PaperPilot 用 `UNIQUE(vault_scope, idempotency_key)+command_hash` 拒碰撞（[VaultWriteQueue.enqueue()](../../paperpilot/src/research/vault_write_queue.py#L666-L685)）。同时我们审计出 EchoFrame 弹幕 `bulletId` 目前由服务端生成（[WebSocketHandler](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L165-L170)），因此把客户端 `requestId` 重试幂等作为独立设计候选（未合入代码）。

---

### Q4. 分布式 ID 怎么生成？雪花算法（Snowflake）64 位结构是什么？时钟回拨怎么解决？（★★★）

- **【直接背诵版】**：分布式 ID 核心要满足**全局唯一、趋势递增（减少 InnoDB B+ 树页分裂）、高吞吐**。主流方案有 DB 号段（Leaf-Segment）、Redis `INCR` 和 **Snowflake 雪花算法**。雪花算法本地无锁生成 64 位 `long` 整数，分四段：
  1. **1 位符号位**：恒为 `0`，保证正数。
  2. **41 位毫秒时间戳**：相对自定义纪元可用约 **69 年**，保证趋势递增。
  3. **10 位机器标识**：常拆为 5 位 `datacenterId` + 5 位 `workerId`，支持 **1024 个节点**。
  4. **12 位毫秒内序列号**：单机每毫秒最多产 **4096 个 ID**。
  它不依赖中心存储，但强依赖本机时钟，工程重点是处理**时钟回拨**与多机 `workerId` 撞号。
- **【面试官追问与深挖】**：
  1. **机器 NTP 校时发生时钟回拨怎么办？**
     - 分级治理：**小幅回拨（如 <= 5~10ms）**短暂等待时钟追平；**中幅回拨**启用备用 `workerId` 或预留回拨计数位（如 2 位回拨位）；**大幅回拨**直接拒绝发号并告警摘除节点，防生成重复 ID。
  2. **K8s 容器频繁重建，10 位 `workerId` 怎么防冲突？**
     - 禁止硬编码。启动时向 **ZK 临时顺序节点 / Etcd 租约 / DB 分配表**动态申请并续租，下线回收；还可定期把最大时间戳写回 ZK，重启比对防关机期回拨。
  3. **为什么不用随机 UUIDv4 当 MySQL 主键？**
     - UUIDv4 完全随机且占 16~36 字节，导致 InnoDB 聚簇索引频繁随机插页与页分裂、二级索引膨胀；若必须用 UUID，应选按时间戳排序的 **UUIDv7**。
- **【如何引到项目上】**：EchoFrame 在弹幕发号（[WebSocketHandler](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L168)）、三连（[VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L372-L410)）和文件落库（[UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L72)）均用 Hutool 雪花 ID；审计已明确 [SnowflakeConstant](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/SnowflakeConstant.java#L6-L10) 目前写死 `1,1`，水平扩多机必须改动态租约分配。

---

### Q5. 什么是租约（Lease）与递增围栏号（Fencing Token）？为什么分布式锁过期会产生“僵尸写者”，存储侧如何拦截？（★★★）

- **【直接背诵版】**：**租约（Lease）**是带 TTL 的排他所有权，靠心跳续期、宕机到期释放防死锁。但仅有租约挡不住**“僵尸写者（Zombie Writer）”**：客户端 A 持锁后遭遇 **Full GC STW 或网络卡顿**超过租约 TTL，协调者把锁发给客户端 B；随后 A 苏醒仍以为自己持锁并向存储层发写，就会把 B 的新数据静默覆盖。标准解法是 **Fencing Token（单调递增围栏号）**：
  1. **发锁即递增**：协调者每次颁发新租约，把严格递增的版本号（`fence = fence + 1`）一并给持锁者。
  2. **写入必携号**：执行器写存储或提交元数据时必须带上该围栏号。
  3. **存储侧原子拦截**：由存储层原子校验围栏号，只放行匹配当前或更大围栏的写入，直接拒绝过期旧写者。
- **【面试官追问与深挖】**：
  1. **下游存储（如普通对象存储或本地文件系统）本身不支持校验围栏号怎么办？**
     - 两种办法：① **路径围栏隔离**，把 `fence` 编进目标对象名（如 `upload_{id}_{fence}`），新旧写者互不覆盖，再在元数据 DB 里按 `WHERE fence = ?` 原子切指针；② **短事务护航**，把关键线性化步骤放在控制面 DB 独占事务内校验围栏再执行。
  2. **用了 Redisson 看门狗自动续期，还会出现僵尸写者吗？**
     - 依然会！看门狗在同进程跑后台线程，整进程 Full GC STW 或网络断联时续期同样失效，锁易主后恢复仍可能发出过期写请求。
  3. **续租心跳失败时执行器该怎么做？**
     - 必须立即 **Fail-Fast 中止写入**，不继续推进后续步骤，残留的孤儿文件交由异步回收清理。
- **【如何引到项目上】**：这是双项目共同亮点：**EchoFrame** 合并分片用 DB 5 分钟租约 + 递增 `fence` + 围栏隔离对象名 `upload_{id}_{fence}`（[UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L83)、[UploadObjects.compose()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L52-L56)）；**PaperPilot** 用 SQLite `lease_generation` + [`VaultWriter._fenced()`](../../paperpilot/src/research/vault_writer.py#L777-L792) / [`run_fenced()`](../../paperpilot/src/research/vault_write_queue.py#L951-L976) 双验 Writer 与 Job 租约阻断僵尸发布。

---

### Q6. 限流的四种经典算法是什么？分布式场景下如何用 Redis + Lua 落地？（★★★）

- **【直接背诵版】**：限流靠拒流或排队保护服务不被突发流量打垮，四大经典算法分别是：
  1. **固定窗口**：按时间片计数，实现简单、空间 `O(1)`，但窗口交界处前后半段打满会涌入 **2 倍临界突发**。
  2. **滑动窗口**：细分时间片或记录时间戳动态剔除过期请求，缓解临界突刺，但用 ZSet 存每条请求时高 QPS 内存开销大。
  3. **漏桶（Leaky Bucket）**：请求入桶后以**绝对恒定速率**流出，擅长平滑流量整形，但不允许合法短时突发。
  4. **令牌桶（Token Bucket）**：按恒定速率放令牌（设上限），拿令牌放行，兼顾均值限速与受控突发，是网关首选。
  分布式限流须把共享状态存 Redis，用 **Lua 脚本**把“算补令牌/清窗口 + 判超限 + 写回并设 TTL”打包单线程原子执行，防并发超放。
- **【面试官追问与深挖】**：
  1. **Redis + Lua 实现令牌桶需要后台线程持续加令牌吗？**
     - 不需要！采用**惰性补桶**：只存 `tokens` 和 `last_refill_ts` 两个字段，每次请求进 Lua 时按 `(now - last_refill_ts) * rate` 现场补算并与桶容量取小，空间严格 `O(1)`。
  2. **滑动窗口用 Redis ZSet 的具体命令和瓶颈是什么？**
     - Lua 内 `ZREMRANGEBYSCORE` 删过期 → `ZCARD` 判限流 → 未超则 `ZADD key now uniqueId` + `EXPIRE`。高 QPS 下成员数暴涨占内存，生产高并发常用**分桶计数**或令牌桶替代。
  3. **单机限流与分布式限流怎么搭配？**
     - 保护单机线程池用本地限流（零 RTT）；限制全局账号或共享 DB 总量用 Redis 分布式限流，并配 Redis 不可用时降级回本地兜底限流。
- **【如何引到项目上】**：EchoFrame 在点赞/收藏防刷用 Redisson + Lua 落地了固定窗口分布式限流（[CounterUtil.incrAndGetCounter()](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/CounterUtil.java#L40-L90)、[LikeServiceImpl.crawlerLikeDetect()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/LikeServiceImpl.java#L129-L139)，1 分钟窗、80 秒 TTL）；消除边界突刺可直接把该 Lua 升级为惰性令牌桶。

---

### Q7. 熔断与降级有什么区别？熔断器三态机如何流转？触发策略有哪些？（★★★）

- **【直接背诵版】**：**熔断**侧重**故障隔离与快速失败**——下游持续超时或报错时主动跳闸断开调用，防止拖死自身线程池引发级联雪崩；**降级**侧重**保核心舍边缘的有损兜底**——返回缓存旧值、空数据或备用源保障主链路可用。经典熔断器维护**三态状态机**：
  1. **Closed（闭合）**：正常放行并滑动统计慢调用比例、异常比例或异常数，超阈值且达到最小请求数后切到 Open。
  2. **Open（打开）**：在熔断冷却期内直接短路走降级，不再请求下游。
  3. **Half-Open（半开）**：冷却结束后仅放行少量探测请求；探测成功达标则恢复 Closed，失败则立刻退回 Open 继续冷却。
- **【面试官追问与深挖】**：
  1. **Sentinel 的三种熔断策略是什么？为什么要配“最小请求数”？**
     - 分别是**慢调用比例**、**异常比例**和**异常数**。必须配 `minRequestAmount`（如 5 或 10），否则低流量下 1 次偶发超时就出现 100% 异常比例导致误熔断。
  2. **Half-Open 状态瞬间涌入高并发怎么防把下游再次打挂？**
     - 通过 CAS 原子计数或信号量严格限定半开探测名额（如 1~5 个），抢不到名额的并发请求在探测结果出来前继续短路降级。
  3. **业务参数错误（4xx）应不应该计入熔断统计？**
     - 不应该！熔断只统计反映依赖故障的超时、连接失败、5xx 或配额耗尽，业务异常须加入 `ignoreExceptions`，防止错参流量把健康服务打熔断。
- **【如何引到项目上】**：**PaperPilot** 通过 [`classify_tool_availability()`](../../paperpilot/src/research/tool_availability.py#L66-L197) 将全后端不可用、额度耗尽、认证失败标为 `circuit_open=True`，将瞬时 429/单源 403/TLS 标为降级并由 [`classify_fallback_backend_alerts()`](../../paperpilot/src/research/tool_availability.py#L200-L237) 记录切源；[`agent_graph.py`](../../paperpilot/src/research/agent_graph.py#L3327-L3382) 短路已开路工具并在全工具不可用时提前终止（[L3763-L3775](../../paperpilot/src/research/agent_graph.py#L3763-L3775)）（注：属单次任务内快速熔断，不含半开定时探测）。

---

### Q8. Canal 的底层原理是什么？它是如何伪装成 MySQL Slave 解析 Binlog 的？ACK 与 Rollback 如何保位点不丢？（★★★）

- **【直接背诵版】**：Canal 是基于 MySQL 增量日志的 CDC 同步组件，核心原理是**伪装成 MySQL 从库（Slave）**实现业务零侵入同步：
  1. **伪装建连拉流**：Canal Server 向 MySQL Master 发送 `dump` 协议，Master 收到后按 Binlog 位点持续推送二进制日志流。
  2. **解析 ROW 格式**：生产要求 `binlog_format=ROW`（记录每行改前改后完整列值，避免 `STATEMENT` 函数歧义），Canal 解析表名、事件类型与列值后暂存内存 RingBuffer。
  3. **手动位点控制**：Client 调 `getWithoutAck(batchSize)` 批量拉取并拿到 `batchId`，先写下游（ES/Redis/MQ），**整批成功后才 `ack(batchId)` 推进位点**；异常则 `rollback(batchId)` 回退到上次确认位点重投。
- **【面试官追问与深挖】**：
  1. **Canal 消费语义是 At-Least-Once 还是 Exactly-Once？重启会发生什么？**
     - 属于 **At-Least-Once**。若写完 ES/Redis 后、`ack` 前进程宕机，重启会重放同一批事件，因此**下游写入必须幂等**（按主键快照覆盖或版本号过滤旧值）。
  2. **为什么 MySQL `binlog_row_image` 建议设为 `FULL` 而非 `MINIMAL`？**
     - `MINIMAL` 仅记改动列和主键，同步 ES 重建宽表时缺未改字段易把其它列覆盖成 `null`；`FULL` 单事件自包含全列映像，同步端更稳健。
  3. **Canal 服务端单点故障怎么防？位点存哪？**
     - 生产部署 **Canal Server 集群 + ZooKeeper** 做主备抢锁，消费位点持久化在 ZK；大流量下常由 Canal 直推 RocketMQ/Kafka，再让多实例消费者组水平消费。
- **【如何引到项目上】**：EchoFrame 在 [`CanalConfig.canalConnector()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L45-L61) 启动建连订阅并先 `rollback()` 复位未确认批次；[`CanalClient.process()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L88-L134) 按 1000 条拉批执行 `getWithoutAck → handleMessage → ack`，异常时 `safeRollback` 并做 1s~60s 指数退避，空闲 30s 发 `ack(-1)` 保活。

---

### Q9. Elasticsearch 为什么检索这么快？倒排索引底层是如何配合的？（★★★）

- **【直接背诵版】**：ES 基于 Lucene，核心是用**倒排索引（Inverted Index）**把“逐行扫全文”变成“按词项直取文档集合”，由三层结构紧密协作：
  1. **Posting List（倒排列表）**：每个词项（Term）对应有序文档 ID 集合，采用 **FOR 增量压缩**和 **Roaring Bitmap** 极度省内存，多条件 `AND/OR` 靠跳表或位图高速交并。
  2. **Term Dictionary（词项词典）**：有序存所有 Term 及其指向磁盘 Posting List 的偏移量，按块组织并用二分定位。
  3. **Term Index（词项索引，FST）**：把词项前缀压缩成极小的 **FST（有限状态转换器）常驻内存**，先在内存中瞬间锁定磁盘 Term Dictionary 的块偏移，再借助 OS Page Cache 极少寻址即可拿到文档列表。
- **【面试官追问与深挖】**：
  1. **为什么 MySQL B+ 树不适合全文检索？**
     - B+ 树按整列前缀排序，仅支持最左匹配（`LIKE 'abc%'`），`%keyword%` 会退化全表扫；倒排索引先分词建词项映射，把任意关键词匹配压到对数级查找。
  2. **`text` 和 `keyword` 字段有什么区别？为何排序聚合不能直接用 `text`？**
     - `text` 会分词建倒排，默认关闭 `fielddata` 防把海量词项灌进 JVM 堆 OOM；`keyword` 不分词且默认开启磁盘列存 **Doc Values（靠 OS Page Cache 加速）**，专供精确过滤、排序和聚合。
  3. **Filter 和 Query 上下文有什么性能差别？**
     - `Query` 要算 BM25 相关性得分且不缓存；`Filter` 只判是非不算分，且 Lucene 会把高频 Filter 结果以 Bitset 缓存在 **Filter Cache** 中复用。
- **【如何引到项目上】**：EchoFrame 将视频标题和用户昵称建进 ES（[VideoEs.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/VideoEs.java#L67-L68)、[UserEs.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/UserEs.java#L45-L46)）；审计时我发现 `VideoEs` 的 `coverUrl`、`fileUrl` 现为 `FieldType.Text`，无需分词，改为 `Keyword(index=false)` 可节省倒排开销。

---

### Q10. Elasticsearch 写入与近实时（NRT）原理是什么？`refresh`、`translog`、`flush` 与段合并起什么作用？（★★★）

- **【直接背诵版】**：ES 写完文档默认约 **1 秒后可搜**（近实时 NRT），靠四段流水线在吞吐、可见性与持久性间取得平衡：
  1. **写内存缓冲与预写日志**：新文档先写内存 **`indexing buffer`**（暂不可搜），同步追加 **`translog`**（类似 redo log，防宕机丢数）。
  2. **Refresh（变可搜）**：默认每 **1 秒**将 buffer 构建为不可变 **Segment（段）**写入 **OS Page Cache**（不调用昂贵 `fsync`），随后清空 buffer，文档立即可被检索。
  3. **Flush（真落盘）**：`translog` 超 512MB 或每 30 分钟触发，先 refresh，再把所有段强制 **`fsync` 刷盘**写新提交点，清空旧 `translog`。
  4. **Segment Merge（段合并）**：后台把零碎小段合并为大段，并**物理清除**此前打在 `.del` 中的删除/更新旧文档，压低句柄与查询开销。
- **【面试官追问与深挖】**：
  1. **ES 删除和更新的底层是怎么做的？为何 Segment 不可变？**
     - Segment 不可变免锁、压缩高、极友好 OS Cache。**删除**只在 `.del` 记墓碑、查询过滤；**更新**是“旧文档标删 + 写新版本文档”，空间要到后台 **Segment Merge** 才真正回收。
  2. **大批量导数到 ES 时为什么要调优 `refresh_interval` 和副本数？**
     - 临时设 `refresh_interval=-1`、副本数 `0`，可避免每秒产生海量小段引发剧烈段合并 I/O 及主副双倍建索引成本，导完再恢复。
  3. **`translog.durability` 选 `request` 还是 `async`？**
     - 默认 `request` 每次请求 `fsync` 最安全但 I/O 重；可重放的日志或 CDC 索引可改 `async`（默认 5s 刷盘）换更高写吞吐，代价是宕机可能丢数秒数据。

---

### Q11. Elasticsearch 如何解决深分页问题？`from + size` 为什么会爆内存？`scroll` 与 `search_after` 有何区别？（★★★）

- **【直接背诵版】**：ES 是多分片分布式检索，用 **`from + size`** 深分页（如 `from=10000, size=10`）时，协调节点须向**每个分片都拉取前 `from + size` 条文档**汇总进内存做全局排序，再截断丢弃前面海量数据，内存与带宽随页码线性飙升，因此默认设 **`index.max_result_window = 10000`** 硬上限拦截。两种标准替代方案：
  1. **`search_after`（实时向后翻页首选）**：拿上一页末条文档的**排序值数组**当游标续查，要求排序字段组合**全局唯一**（常加 `_id`/主键防平局），配合 **PIT（Point in Time）** 锁快照防翻页抖动；缺点是不支持随机跳页。
  2. **`scroll`（离线导出专用）**：建历史快照上下文持续拉批，**严禁用于 C 端高并发**，因为未释放快照会锁死旧 Segment 阻断段合并、耗爆内存与磁盘。
- **【面试官追问与深挖】**：
  1. **产品经理坚持要“随机跳到第 500 页”怎么办？**
     - 从业务收益对齐，多数搜索引擎都在产品层**截断最大可翻页数**（如限前 100 页）并引导细化过滤词；后台全量导出改走异步任务（`search_after + PIT`）。
  2. **`search_after` 不加 PIT 会出什么问题？**
     - 翻页间隙若有新文档写入或排序值变动，会导致记录在两页交界处**重复或漏掉**；PIT 能在保活期内锁定查询时的段视图快照。
  3. **为什么 `search_after` 不能只按 `create_time` 排序？**
     - 同毫秒多条文档时间相同会破坏边界游标唯一性，必须叠加唯一字段（如 `video_id` 或 `_shard_doc`）保证严格全序。
- **【如何引到项目上】**：EchoFrame 目前搜索用默认 `CriteriaQuery`（[SearchController.searchVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L92-L111)）；若演进为高并发瀑布流，我会切为 **`sort(score/createTime, videoId) + search_after + PIT`** 并设最大翻页深度上限。

---

### Q12. Elasticsearch 与 MySQL 的数据如何同步？存在延迟或状态不一致时如何兜底过滤？（★★★）

- **【直接背诵版】**：MySQL 到 ES 同步有三条主流演进路径：
  1. **业务同步双写**：写完 MySQL 顺手写 ES，强耦合且 ES 抖动直接拖垮写接口，仅适合极简原型。
  2. **MQ 异步双写**：落库后发 MQ 解耦主链路，但业务仍要侵入发消息逻辑并防发丢。
  3. **Canal/Debezium 订阅 Binlog（生产主流）**：异步解析行变更刷 ES，**业务零侵入**且保单表顺序，配合启动或离线任务做**全量初始化 + 定时对账**。
  因异步同步和 ES 1 秒 `refresh` 天然存在延迟窗口，遇到**已下架、删除或未过审数据被搜出**的风险时，标准兜底策略是**“ES 负责全文召回候选 ID，查询侧批量回查权威源（MySQL/实时缓存）做最终可见性过滤”**。
- **【面试官追问与深挖】**：
  1. **全量导入与增量 Canal 切换时，怎么防止旧全量盖掉新增量？**
     - 先开 Canal 订阅再跑全量分页导入；写 ES 时携带 MySQL `update_time` 或单调版本号（`version_type=external`），让旧全量无法覆盖新增量，最后跑主键对账。
  2. **回查过滤掉太多记录导致一页凑不够 20 条怎么办？**
     - 把 `status`、`is_delete` 也同步进 ES 做前置 Filter，回查只挡极短延迟窗内的漏网记录；同时可适度**过召回（如要 20 条查 25~30 条）**过滤后截断。
  3. **增量更新时直接用 `esDao.save()` 全量写文档有什么隐患？**
     - 若构造对象未填齐所有字段，全量覆盖会把缺省字段直接置空；局部变更应使用 ES **Partial Update**。
- **【如何引到项目上】**：EchoFrame 落地了“ES 召回 + MySQL 权威源回查”：[`SearchController.searchVideo()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L100-L108) 批量调 [`VideoLookup.publishedIds()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/VideoLookup.java#L35-L40) 过滤 `is_delete=0 AND status=2`。审计也定位了两处改进项：[`FullSyncVideoToEs.run()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToEs.java#L35-L40) 只填了 `id/title`，[`CanalClient.updateVideo()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L308-L329) 全量 `save` 未带统计字段，改为 Partial Update 更稳妥。

---

### Q13. 一致性哈希的原理是什么？为什么普通哈希取模在扩缩容时会引发缓存雪崩？虚拟节点解决了什么问题？（★★★）

- **【直接背诵版】**：普通取模 `hash(key) % N` 在节点数 `N` 变化时，约 `(N-1)/N` 的 Key 映射失效，导致海量缓存同时打穿回源引发雪崩。**一致性哈希**通过构建 `0 ~ 2^32 - 1` 闭合哈希环解决这一痛点：
  1. **顺时针归属**：用同一哈希函数把节点与 Key 映射到环上，Key 沿环**顺时针遇到的第一个节点**即其归属。
  2. **局部迁移**：增删一个节点仅影响它逆时针紧邻的那一小段区间，其余节点缓存不受波及。
  3. **虚拟节点防倾斜**：物理节点少时分布极易不均且单点宕机易压垮下一个邻居；为每台物理机映射 **100~200 个虚拟节点**打散在环上，既平滑负载均衡、分散宕机冲击，还能按硬件配置设权重。
- **【面试官追问与深挖】**：
  1. **虚拟节点数是不是越多越好？**
     - 不是。单物理节点配 100~200 个（如 Dubbo 默认 160）即可将标准差压至 5% 内；过多会增大路由表内存、节点上下线重建耗时及查找缓存未命中开销。
  2. **Java 怎么实现带虚拟节点的一致性哈希？**
     - 用 `TreeMap<Long, Node>` 存虚拟节点哈希到真实节点映射（选 MurmurHash/FNV1_32 防聚集）；路由时 `tailMap(hash)` 取首项，若空则取 `firstKey()` 绕回环头。
  3. **Redis Cluster 为什么用 16384 哈希槽而不用一致性哈希？**
     - 哈希槽引入固定粒度逻辑层，扩缩容可精确按槽搬迁，且 Gossip 心跳只需 2KB 位图即可广播整集群槽归属，比动态虚拟节点环更简单可控。

---

### Q14. 布隆过滤器的底层原理是什么？误判率受哪些参数影响，为什么不支持直接删除？（★★★）

- **【直接背诵版】**：布隆过滤器是**极省内存的概率型集合判重结构**，核心由 **`m` 位二进制数组**和 **`k` 个独立哈希函数**构成：
  1. **写入与判定规则**：写入时将 `k` 个哈希下标全置 `1`；查询时**只要任一位为 `0` 则元素一定不存在**；全为 `1` 则大概率存在，但可能被其他元素叠加置 `1` 引发**假阳性误判（False Positive）**。
  2. **误判率参数权衡**：取决于位宽 `m`、元素量 `n` 和哈希数 `k`；最优 `k ≈ (m/n)ln2` 下，**1% 误判率每元素仅需约 9.6 bit**（千万级数据约 12MB）。
  3. **为什么不能直接删除**：多个元素共享位下标，直接清 `0` 会导致其他已存在元素被误判为不存在。
- **【面试官追问与深挖】**：
  1. **业务有数据删除或下架，布隆怎么演进？**
     - ① 后台按有效全集**定时重建新布隆原子切换**（最省内存）；② **计数布隆**（1 bit 变 4 bit 计数，内存涨 4 倍）；③ **布谷鸟过滤器**（存短指纹支持删除）。
  2. **新数据应该在数据库事务内加入布隆吗？**
     - 不能！事务回滚会留脏位抬高误判，应在 `afterCommit` 回调或 Canal Binlog 消费后异步加入。
  3. **多机部署用本地内存布隆有什么坑？**
     - 节点 A 新投稿只写 A 本地内存，流量打到节点 B 会误拦截；集群须用共享方案（如 **Redisson `RBloomFilter`** 或 **RedisBloom**）。
- **【如何引到项目上】**：EchoFrame 启动由 [`FullSyncVideoToBloom.run()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToBloom.java#L23-L34) 预热 [`BitMapBloomUtil`](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L11-L25) 挡详情穿透；审计明确指出当前 Hutool JVM 本地布隆仅适单机，多节点需迁 Redisson `RBloomFilter` 并定期重建。

---

### Q15. 大文件分片上传与断点续传的完整架构怎么设计？合并阶段为什么绝不能把对象存储 I/O 放进数据库事务里？（★★）

- **【直接背诵版】**：大文件上传采用**“元数据控制面走业务服务 + 分片数据面直传对象存储”**的四步架构：
  1. **初始化与续传复用**：前端传文件 Hash 与大小；服务端验合法性与并发配额，若存在未过期同会话直接复用。
  2. **查进度与窗口签发**：查询已落盘分片下标跳过已传分片，按窗口（如 32 片）分批签发短时上传凭证。
  3. **并行直传分片**：客户端按固定块（如 5MB）并发直传 MinIO/S3，单片失败只重传该片。
  4. **事务外合并解耦**：**严禁把耗时秒级的对象 `stat/compose` 网络 I/O 放进 DB 事务**，否则会霸占连接池、长持行锁并拖垮业务库；应拆成**短事务抢租约与围栏 → 事务外校验合并 → 短事务验围栏提交终态**。
- **【面试官追问与深挖】**：
  1. **合并前为什么逐片校验 `size` 和 `ETag`？**
     - 防止少片、截断片或在校验与合并间隙分片被篡改；通过 `statObject` 核大小并带 `matchETag` 给对象存储，保证合并输入与校验字节严格一致。
  2. **中断上传残留的孤儿分片和失败产物怎么回收？**
     - 靠定时清理任务 + 对象存储生命周期规则：只清理过过期时间且超过安全缓冲期（所有签发凭证与合并租约均失效）的前缀，并严格保留正式 `retainedUrl`。
  3. **S3 原生 Multipart Upload 与 MinIO `composeObject` 有何差异？**
     - 原生 Multipart 通用标准；`composeObject` 可把独立分片拼向自定义围栏路径 `upload_{id}_{fence}` 防旧租约覆写，但上限 10000 源片且需自管分片回收。
- **【如何引到项目上】**：EchoFrame 在 [`UploadPolicy`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L10-L24)（3GB/5MB/32 窗）、[`FileController`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/FileController.java#L14-L25)、[`UploadSessions.merge()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L84)（事务外调 [`UploadObjects.compose()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L42-L58) 设 3 分钟超时与 `matchETag`）及 [`UploadSessions.clean()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L89-L98) 完整落地了这套解耦架构。

---

### Q16. S3 / MinIO 的 Presigned PUT 和 Presigned POST 有什么安全差异？为什么直传大文件更推荐 Presigned POST Policy？（★★）

- **【直接背诵版】**：两者都让浏览器直传对象存储，但服务端约束能力差一个量级：
  1. **Presigned PUT 的安全盲区**：S3 预签名 PUT URL 默认**不把 `Content-Length` 纳入签名头**，恶意客户端拿到给 5MB 分片签发的 URL，可直接硬塞数 GB 垃圾数据打爆存储容量与带宽账单。
  2. **Presigned POST Policy 的硬约束**：由服务端私钥签发表单 Policy 文档，在对象存储网关侧**强制锁死精确 `key`**（杜绝路径穿越）、精确 **`content-length-range`（上下界相等锁死分片字节数）**、允许 MIME 类型和短 TTL（如 15 分钟），越界直接拒收。
- **【面试官追问与深挖】**：
  1. **直传对象存储还有哪些必备安全防线？**
     - ① 对象 Key 永远由服务端生成，绝不信任客户端文件名；② 临时分片前缀禁匿名公网读，发布后才受控暴露；③ 限制单用户并发活跃上传会话数防刷空洞任务。
  2. **若业务必须走 S3 原生 `UploadPart`（仅支持 PUT）怎么防刷？**
     - 缩短凭证 TTL、前置接口配额限流、分片完成后核对 `ListParts` 大小，并配桶生命周期自动清理未完成分片。
- **【如何引到项目上】**：EchoFrame 的 [`UploadObjects.sign()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L21-L29) 专门弃 PUT 用 `PostPolicy`（15 分钟过期、`addEqualsCondition("key", key)` + `addContentLengthRangeCondition(size, size)`），并在 [`UploadSessions.start()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L34-L40) 锁用户行限并发最多 3 个上传。

---

### Q17. HTTP Range 请求（206 / 416）原理是什么？视频拖拽播放（Seek）如何实现且避免拖垮服务器？（★★）

- **【直接背诵版】**：HTTP Range 是按字节区间分片拉取资源的标准协议，支撑视频 Seek 拖动与断点续传，核心三步：
  1. **声明支持**：服务端响应头返回 `Accept-Ranges: bytes`。
  2. **按需发区间**：播放器按视频索引算出目标字节段，带请求头 `Range: bytes=start-end`（支持开放尾 `bytes=start-` 或后缀 `bytes=-N`）。
  3. **206 流式返回或 416 拒绝**：区间合法时，只按 `offset` 和 `length` 从底层存储读取对应字节流式写回，返 **`206 Partial Content`**、精确 `Content-Length` 及 **`Content-Range: bytes start-end/total`**；若越界或非法则返 **`416 Range Not Satisfiable`** 并带 `Content-Range: bytes */total`。
- **【面试官追问与深挖】**：
  1. **应用服务器代理转发大视频流，为什么严禁读进 `byte[]` 再返回？**
     - 大块视频直接进 JVM 堆会瞬间引爆 Full GC 甚至 OOM；必须用 `StreamingResponseBody` 配合流拷贝把单请求内存压在固定小缓冲区内。
  2. **MP4 起播慢和 `moov` 有什么关系？**
     - MP4 元数据索引 `moov` 若在文件尾，播放器得先拉尾部才能解析关键帧；转码开启 **`faststart` 将 `moov` 置顶**，配合 Range 即可秒开。
  3. **为何要拒绝恶意多段 Range（`bytes=0-1, 1-2...`）？**
     - 多段 `multipart/byteranges` 易触发 CPU 与 I/O 放大攻击，视频播放只放行单一连续区间，其余返 416 即可。
- **【如何引到项目上】**：EchoFrame 的 [`MediaController.video()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L126-L191) 先验正则与 MySQL 已发布态（`is_delete=0, status=2`），再解析单一 `Range` 区间（含后缀范围），越界返 `416`，合法则按 `offset/length` 从 MinIO 流式透传返 `206` 与 `Content-Range`。

---

### Q18. Elasticsearch 中文分词（IK 分词器）中 `ik_max_word` 和 `ik_smart` 有什么区别？索引和查询阶段如何搭配？（★★）

- **【直接背诵版】**：ES 默认 `standard` 分词按单字切中文精度差，因此中文业务标配 **IK 分词器**，它有两种模式：
  1. **`ik_max_word`（细粒度最全切分）**：穷尽词典里所有可能词语组合（如“中华人民共和国”切出“中华人民共和国/中华人民/中华/人民/共和国”等），**召回率最高**但索引体积更大。
  2. **`ik_smart`（粗粒度最简切分）**：按最大匹配做不重叠切分（如“中华人民共和国”只切出整词），**精准度高、省空间**但易漏召回子词。
  工程黄金搭配是**“索引时用 `ik_max_word` 保查全，查询时用 `ik_smart` 保查准”**，在召回率与精准度间取得最优平衡。
- **【面试官追问与深挖】**：
  1. **为什么查询阶段通常不也用 `ik_max_word`？**
     - 查询词过度细切（如搜“清华大学”切出“大学”）会拉入大量无关噪声文档，既拉低 BM25 相关度又放大倒排合并计算。
  2. **新词/热词加进 IK 扩展词典后，存量老数据能立刻搜到吗？**
     - 不能！扩展词典热更新只对**新写入文档**生效，历史文档须通过 `_update_by_query` 或“建新索引 + `_reindex` + Alias 原子切换”重建。
  3. **搜索框拼音补全与前缀联想怎么做？**
     - 结合 `pinyin` 插件 + `edge_ngram` 或基于 FST 的 `completion suggester`，用多字段 `fields` 分别服务主检索与联想。
- **【如何引到项目上】**：EchoFrame 在 [`VideoEs.java`](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/VideoEs.java#L67-L68) 与 [`UserEs.java`](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/UserEs.java#L45-L46) 已接入 IK；审计发现当前索引与查询均为 `ik_smart`，升级建索引 `analyzer` 为 `ik_max_word` 可显著提升长标题子词召回率。

---

### Q19. 2PC 的阻塞缺陷是什么？3PC 做了哪些改进，为什么生产中依然很少用 3PC？（★★）

- **【直接背诵版】**：**2PC（两阶段提交）**有三大缺陷：一是**同步阻塞**，参与者从回复 Prepare 到收到 Commit 期间全程占锁；二是**协调者单点阻塞**，协调者在 Prepare 后宕机会让参与者无限挂起；三是**部分提交脑裂**，Commit 发一半挂掉会导致数据不一致。**3PC** 把 Prepare 拆为 **`CanCommit`（不锁资源探活）+ `PreCommit`（锁资源预提交）+ `DoCommit`**，并在两端加入**超时机制**（参与者进入 PreCommit 后超时收不到指令默认自动提交）。但生产极少用 3PC，因为**网络分区时协调者发出的 Abort 若丢包未达，分区内参与者超时自动提交反而会直接破坏强一致性**，且多一轮 RTT 延迟。
- **【面试官追问与深挖】**：
  1. **TiDB / Spanner 这类分布式数据库怎么解决 2PC 协调者单点问题？**
     - 采用 **Percolator / 2PC + Raft/Paxos 共识组**：每个分片和元数据本身都由多副本共识托管消除单点，并以 Primary Lock 状态作为全局提交裁决点。
  2. **InnoDB 内部两阶段提交（redo prepare + binlog + commit）和外部 XA 是一回事吗？**
     - 思想同源但层次不同：前者是单机协调引擎层与 Server 层日志无网络分区；后者跨多库受网络抖动和长锁拖累大得多。

---

### Q20. Canal 同步高并发热点统计表时如何避免把 ES 和 Redis 打挂？批内合并为什么要加“删除顺序屏障”？（★★）

- **【直接背诵版】**：播放量、弹幕数等高频计数表会产生密集 `UPDATE` Binlog，逐条同步会对 ES（频繁重建文档触发段合并）和 Redis 造成剧烈写放大。高效解法分两步：
  1. **批内合并（Batch Coalescing）**：在一次 `getWithoutAck(1000)` 批次内，用 `Map<videoId, latestColumns>` 把同视频的多次统计更新折算为**仅保留最后一次快照**统一刷下游，大幅压缩写流量。
  2. **删除/变更顺序屏障（Ordered Barrier）**：若批内先发生“视频 1 统计更新”，紧接着“视频 1 被删除”，延迟刷统计会造成删除后旧统计复活或异常；因此一旦遇到主表变更或非 `UPDATE` 统计事件，**必须先 `flushStats()` 刷清积压统计**再执行后续事件，严守因果顺序。
- **【面试官追问与深挖】**：
  1. **为什么只在单个 Batch 内合并，而不跨批攒 10 秒？**
     - 跨批内存缓存会打乱 Canal 原生 `batchId` 的 ACK/rollback 边界，宕机丢数据或位点难对齐；批内合并在整批刷完才 `ack`，崩溃直接整批重放最稳健。
  2. **批次中途失败回滚重投，统计数会不会被重复加两遍？**
     - 不会！前提是下游采用 Binlog ROW 携带的**绝对值快照覆写**而非增量 `INCRBY`，重放天然幂等。
  3. **Canal 消费里遇到异常能 `catch` 后只打日志不抛出吗？**
     - 绝对不行！吞异常会让外层继续 `ack(batchId)` 导致静默丢同步；临时基础设施异常必须重抛触发回滚重试，不可恢复脏数据才落死信告警。
- **【如何引到项目上】**：EchoFrame 的 [`CanalClient.handleMessage()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L186-L246) 正用 `LinkedHashMap` 合并 `video_stats` 并在 L212-L213 设 `video` 表顺序屏障；同时审计指出 [`updateVideoToEs`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L386-L411) / [`updateVideoToRedis`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L358-L384) 会抛异常回滚，但 [`insertVideoToEs`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L279-L289) / [`deleteVideoToEs`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L460-L467) 吞了异常且 Redis 更新非原子，线上应统一抛错并改单条 Lua。

---

### Q21. 常见的负载均衡算法有哪些？四层负载均衡（LVS）和七层负载均衡（Nginx）核心区别是什么？（★★）

- **【直接背诵版】**：常见负载均衡算法包括**轮询/加权轮询**（按算力配权）、**随机/加权随机**、**最少连接**（适合请求耗时差异大）、**源 IP / 一致性哈希**（保会话或本地缓存命中）和 **P2C（随机选两台挑低载）**。四层与七层的核心区别在工作层级与开销：
  1. **四层 LB（LVS）**：工作在**传输层（IP + 端口）**，仅改包头/MAC 不拆 HTTP 内容，单机可扛数十万~百万并发，适合作最外层入口。
  2. **七层 LB（Nginx / Envoy）**：工作在**应用层（HTTP/gRPC）**，须终结 TCP/TLS 并解析报文，可按 URL、Header、Cookie 做精细路由、灰度与限流，吞吐低于 LVS 但功能强大。
  大厂经典架构是 **DNS → 四层 LVS → 七层 Nginx → 业务集群** 逐层接力。
- **【面试官追问与深挖】**：
  1. **LVS 的 NAT、DR、TUN 模式中为何 DR 性能最高？**
     - NAT 进出流量全经 LVS 易成出口瓶颈；**DR（Direct Routing）模式**下 LVS 只改目标 MAC 转发给同网段后端，后端直接用 VIP 把响应发回客户端，有效避开 LVS 出口瓶颈。
  2. **权重 `5:1:1` 时 Nginx 的平滑加权轮询怎么防局部毛刺？**
     - 每轮给各节点加静态权重、选当前权重最大者并将其减去总权重，把连续 5 次打 A 均匀交错打散。
  3. **服务端 LB（Nginx）与客户端 LB（Dubbo / Spring Cloud LoadBalancer）怎么选？**
     - 服务端 LB 对外透明但多一跳代理；内部高频微服务间 RPC 选客户端 LB，本地查注册中心直连少一跳延迟、无中心单点。

---

### Q22. RPC 的核心原理与一次完整调用链路是什么？RPC 和 HTTP（REST）有何区别？（★★）

- **【直接背诵版】**：**RPC（远程过程调用）**旨在让远程调用像调本地方法一样透明，完整链路含五环：
  1. **动态代理**：消费端注入接口代理，拦截方法封装请求。
  2. **服务发现与负载均衡**：从注册中心（Nacos/ZK）订阅提供者列表并选点。
  3. **序列化与编解码**：用二进制协议（Protobuf/Hessian2）序列化，并加魔数、长度头防 TCP 粘包拆包。
  4. **网络传输**：基于 **Netty 长连接**异步发送，靠 `requestId + Future` 关联回包。
  5. **服务端反射执行**：解码分发给业务线程池执行并原路写回。
  相比 **HTTP/1.1 + JSON（REST）**，RPC 靠二进制序列化、自定义协议和长连接复用具备更高吞吐与自带治理，适合**内网高并发微服务**；REST 胜在通用可读、易穿防火墙，适合**对外开放 API**（gRPC 则用 HTTP/2 + Protobuf 融合两者）。
- **【面试官追问与深挖】**：
  1. **Netty 单条 TCP 长连接并发发 1000 个 RPC，回包乱序怎么唤醒对应线程？**
     - 发前生成唯一 `requestId` 存入 `ConcurrentHashMap<Long, CompletableFuture>`；收包解码取 `requestId` 调用对应 Future 的 `complete()` 即可精准唤醒，实现单连接全双工复用。
  2. **Protobuf 为什么比 JSON 和 JDK 序列化更快更小？**
     - JDK 序列化携带大量类元数据且有安全隐患；JSON 重复传文本字段名；Protobuf 靠 `.proto` Schema 只传字段编号 Tag 与 Varint 变长编码，体积极小、零反射且跨语言。
  3. **注册中心突然全挂了，存量 RPC 调用会立刻断吗？**
     - 不会！成熟 RPC 框架（如 Dubbo）都会把服务列表缓存在消费端内存与本地磁盘快照中，只要提供者实例没变就能继续调用，仅暂停感知上下线变更。

---

### Q23. Elasticsearch 的分片（Shard）与副本（Replica）如何规划？写入路由与查询两阶段（Query Then Fetch）流程是什么？（★★）

- **【直接背诵版】**：ES 靠**主分片（Primary）**水平拆分数据与扩展写入（建索引后一般不可改），靠**副本分片（Replica）**保高可用与扩展读吞吐（可动态调）。**写入路由**按 `hash(_routing) % primary_shards` 定位主分片，主分片写本地后并行同步所有 `in-sync` 副本确认返回。**查询**默认走 **`Query Then Fetch` 两阶段**：
  1. **Query 阶段**：协调节点广播查询到所有主/副分片，各分片只返回前 `from + size` 条的 **`(文档 ID, 打分/排序值)`**，协调节点合并排序选出最终目标 ID。
  2. **Fetch 阶段**：协调节点仅按筛选出的最终 ID 批量拉取完整 `_source` 拼装返回，大幅节省网络带宽。
- **【面试官追问与深挖】**：
  1. **主分片越多越好吗？单分片多大合适？**
     - 不是！每分片都是独立 Lucene 实例，过多会吃爆句柄、堆内存并放大查询扇出。经验值一般控在 **10GB~50GB/片**，且每 GB JVM 堆对应分片数不宜超 20 个。
  2. **多分片下 BM25 打分不准怎么破？**
     - 默认各分片按本地词频/IDF 算分，数据少或不均时有偏差；可改 `dfs_query_then_fetch` 先聚合全局词频再算分（多一轮交互，大数据均匀场景通常不必开）。
  3. **主分片节点宕机怎么恢复？**
     - Master 迅速把其它节点上的 `in-sync` 副本晋升为新主分片（集群短暂变 `Yellow`），待副本补齐后恢复 `Green`。

---

### Q24. 分布式共识算法 Raft 的核心机制是什么？Leader 选举、日志复制与防止脑裂是如何实现的？（★）

- **【直接背诵版】**：Raft 是工程界广泛使用的强一致共识算法（Etcd、Nacos CP、TiKV），将节点分为 **Leader、Follower、Candidate** 三角色并按递增**任期（Term）**划分时间：
  1. **Leader 选举**：Follower 在随机化选举超时（如 150~300ms，防平票活锁）内未收心跳，自增 Term 变 Candidate 拉票，获**超半数（Quorum）**选票即当选。
  2. **日志复制**：写请求统一交 Leader 写本地并广播 `AppendEntries`，收齐**超半数持久化确认**后才 Committed 应用到状态机。
  3. **防脑裂与旧主降级**：任意网络分区最多一个分区凑齐超半数，少数派旧主无法提交新日志；分区恢复后见更高 Term 立即退位为 Follower 并回滚冲突日志。
- **【面试官追问与深挖】**：
  1. **日志落后的节点先超时发起选举，会盖掉已提交数据吗？**
     - 不会！Raft **选举限制**要求投票者仅给“最后日志至少和自己一样新（先比 Term 再比 Index）”的候选者投票，确保新 Leader 必含所有已提交日志。
  2. **为什么 Raft 集群配奇数节点（3、5）而非偶数（4）？**
     - 3 节点与 4 节点容错数都是 1 台，但 4 节点更贵、写需等 3 个确认延迟更高，且 2:2 分裂时全不可用。
  3. **直接读 Leader 内存会读到脏数据吗？怎么优化读性能？**
     - 旧主被隔离未察觉新主时会读脏；工业用 **ReadIndex**（轻心跳验主权再本地读）或 **Lease Read**（有界时钟租约内直读）兼顾强一致与高读吞吐。

---

### Q25. 跨多文件/多存储的崩溃一致性怎么设计？为什么单靠互斥锁或单文件原子写不够？（★）

- **【直接背诵版】**：当一次逻辑发布要同时写多个文件（如报告、证据、索引入口）时，**互斥锁挡不住写一半被 `kill -9` 或断电**，**单文件 `temp + fsync + rename` 也保不了多文件原子性**。工程核心解法是 **同卷 Staging + Journal + 线性化锚点**：
  1. **同卷暂存**：在目标同磁盘分区写好全部文件、清单 `manifest` 与摘要哈希并 `fsync`，确保后续 `rename` 同卷原子生效。
  2. **先叶后锚点发布**：先发布不可达叶文件，最后原子发布入口锚点（Anchor），用 `PREPARED → LINEARIZED → COMPLETED` 标记记录阶段。
  3. **启动确定性收敛**：重启按 Journal 与真实文件哈希对账——锚点未发则将叶文件安全隔离回滚；锚点已发则复核整份清单再完结；遇外部篡改明确报冲突绝不静默覆盖。
- **【面试官追问与深挖】**：
  1. **为什么 Staging 目录必须和目标路径在同一个磁盘卷？**
     - POSIX `rename()` 仅在同挂载点内是元数据级原子操作；跨卷会退化为拷贝加删除，中途崩溃必留残缺文件。
  2. **这种方案的外部可见性边界是什么？**
     - 在叶文件落盘后、锚点发布前被强杀，绕过入口的外部全文搜索（如 Obsidian 搜索）可能在重启恢复前短暂看见未引用叶文件；消除该窗口须改目录级间接切换，但会破坏直观路径结构。
  3. **回滚新增文件时为何不能“先核哈希再直接 `unlink`”？**
     - 存在 TOCTOU 竞态，核完瞬间可能被用户修改；应先写持久化 `remove_intent`，把文件移入私有隔离区二次核验字节再清理或保留。
- **【如何引到项目上】**：这正是 **PaperPilot Single Vault Writer** 的核心机制：[`_publish_file_bundle()`](../../paperpilot/src/research/vault_writer.py#L1658-L1686) 先叶后锚点写 `LINEARIZED`，[`execute()`](../../paperpilot/src/research/vault_writer.py#L2206-L2262) 结合锚点状态与整清单复核收敛崩溃态，并在 [`S2_SINGLE_VAULT_WRITER.md`](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70) 显式界定可见性边界。

---

### Q26. 对象存储（MinIO / S3）与传统文件系统 / HDFS 有何区别？视频社区的上传直传与读取代理如何权衡？（★）

- **【直接背诵版】**：**对象存储（MinIO/S3）**是面向海量非结构化静态资源的**扁平 KV 存储**：无真实目录树（`/` 仅为前缀）、不支持文件内随机追加、走 HTTP API，靠水平扩展和纠删码提供高可靠与低成本。相比之下，**POSIX 文件系统**支持目录锁和原地随机写但扩展难；**HDFS** 专攻 128MB 大块顺序批计算，不适合海量小文件与低延迟 C 端随机拉流。架构权衡上：
  1. **写入端一律客户端直传**：省去应用服务器双倍进出带宽，避免被大文件拖死。
  2. **读取端按安全与流量权衡**：海量公开静态资源走 **CDN + 短签名直出**；强鉴权、需核 DB 发布态或动态裁图的场景由网关/应用层做**流式代理**。
- **【面试官追问与深挖】**：
  1. **对象存储用纠删码（Erasure Coding）比 3 副本强在哪？**
     - 3 副本空间利用率仅 33%；如 `EC 4+2 / 8+4` 利用率可达 **66%~75%** 且同容多盘故障，代价是编解码与重建略增 CPU 开销。
  2. **海量文件写入对象存储为什么建议 Key 前缀打散？**
     - 按递增时间开头易把元数据路由热点集中在单一分区；加随机 UUID 或哈希前缀可均匀打散并发读写压力。
- **【如何引到项目上】**：EchoFrame 采用**写直传 + 读受控流式代理**：视频分片由 [`UploadObjects.sign()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L21-L29) 浏览器直传 MinIO；图片与视频读取收口在 [`MediaController.image()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L75-L123) 与 [`MediaController.video()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L126-L186) 核验 DB 引用后流式透传，后续可平滑前置 CDN。

---

### Q27. 分布式系统中的超时、重试与退避怎么配合设计？如何防止级联故障与重试风暴？（★）

- **【直接背诵版】**：不设超时和盲目重试是线上雪崩的两大诱因，稳健容错须守四条纪律：
  1. **分级超时与 Deadline 传播**：连接超时短、读超时依 P99 设，且上游剩余超时透传下游，防上游已放弃下游仍空转。
  2. **只重试幂等且瞬时故障**：网络闪断、503、429 可有限重试；未带幂等键的写操作及 4xx/鉴权/配额耗尽等确定性错**严禁重试**。
  3. **指数退避 + 随机抖动（Jitter）**：间隔翻倍封顶并叠加随机抖动，打散客户端齐步重连的惊群尖峰。
  4. **单层重试与 Retry Budget**：限制重试占比且不在多层链路叠加重试，避免 `N^k` 放大引发**重试风暴**。
- **【面试官追问与深挖】**：
  1. **三层服务每层各配 3 次重试，最坏会放大多少倍流量？**
     - 每层发 1+3=4 次，三层连乘会放大为 **`4 × 4 × 4 = 64` 倍**流量瞬间击穿最底层，因此一般只在最贴近故障的一层或顶层统一限次重试。
  2. **Full Jitter 怎么计算休眠时间？**
     - 先算封顶上限 `cap = min(maxDelay, base * 2^attempt)`，实际等待取 **`random(0, cap)`**，把并发重连均匀铺开。
- **【如何引到项目上】**：**EchoFrame** [`CanalClient.process()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L114-L133) 用 1s→60s 指数退避（建议补随机 Jitter）；**PaperPilot** [`agent_graph.py`](../../paperpilot/src/research/agent_graph.py#L3434-L3460) 叠加单动作与子树重试预算、`asyncio.wait_for` 剩余时间截止线，并对配额/鉴权/403/TLS 标 `permanent_error=True` 立即停重试。

---

## 四、一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | CAP 定理与 BASE 理论 | 网络分区 P 必选，分布式只在 CP（ZK/Etcd）与 AP（BASE 最终一致）间权衡；PACELC 补充无分区时选延迟 L 还是强一致 C。 |
| **Q2** | 分布式事务五大方案选型 | 强一致 2PC 锁长；高并发资金选 TCC（防空回滚/悬挂）；异步主流选本地消息表或 RocketMQ 事务消息；长流程补偿选 Saga。 |
| **Q3** | 接口幂等与客户端重试边界 | 四板斧：唯一键 / Lua Token / 状态机 / 乐观锁；MQ 同 ID 重投 ≠ 客户端重发，后者须靠客户端 `requestId` + `payload_hash` 幂等表。 |
| **Q4** | 分布式 ID 与雪花算法 | 64 位 = `0(1) + 毫秒戳(41,69年) + 机器(10) + 序列(12,4096/ms)`；小回拨等追平、大回拨告警拒发；多机 `workerId` 动态租约分配。 |
| **Q5** | 租约 + Fencing Token 防僵尸写者 | 锁过期 + STW 产生僵尸写者；协调者颁递增围栏号，存储侧原子验栏或按围栏隔离路径（双项目共鸣：EchoFrame `fence` + PaperPilot `lease_generation`）。 |
| **Q6** | 限流四算法与 Redis + Lua | 固定窗口临界 2 倍突刺（EchoFrame `CounterUtil`）；滑动窗口 ZSet 准但耗内存；漏桶恒速整形；令牌桶 Lua 惰性补桶 `O(1)` 空间许突发。 |
| **Q7** | 熔断三态机与降级策略 | 熔断防级联雪崩、降级保核心兜底；Closed → Open（慢调用/异常超阈且过最小请求数）→ Half-Open 限量探测；PaperPilot 按错误类型确定性开路。 |
| **Q8** | Canal 底层原理与位点安全 | 伪装 MySQL Slave 走 `dump` 协议解析 `ROW` Binlog；Client 先 `getWithoutAck` 刷下游成功后 `ack`，失败 `rollback` 属 At-Least-Once 须幂等。 |
| **Q9** | ES 倒排索引为何极快 | 内存常驻 FST（Term Index）秒定词典块 → Term Dictionary 找偏移 → 压缩的 Posting List（FOR/Roaring Bitmap）高速交并；`keyword` 有 Doc Values 可聚合排序。 |
| **Q10** | ES 写入 NRT 与段合并 | 写 `indexing buffer` + `translog` → 1s `refresh` 成不可变段入 Page Cache 可搜 → `flush` 强刷盘清 translog → 后台 Merge 物理清 `.del` 墓碑。 |
| **Q11** | ES 深分页治理 | `from+size` 拉各分片前 `from+size` 条汇聚排序易 OOM（默认上限 10000）；实时翻页用 `search_after`（唯一排序列 + PIT），离线导出才用 `scroll`。 |
| **Q12** | ES 与 MySQL 同步及兜底 | 生产首选 Canal 增量 + 全量对账；延迟窗口内下架/未审内容靠“ES 召回候选 + 批量回查 MySQL 过滤”（EchoFrame `SearchController` + `VideoLookup`）。 |
| **Q13** | 一致性哈希与虚拟节点 | `0~2^32-1` 闭合环顺时针路由，扩缩容只迁相邻小段避全量雪崩；每物理节点配 100~200 虚拟节点防数据倾斜与局部过载。 |
| **Q14** | 布隆过滤器原理与局限 | `m` 位数组 + `k` 哈希；判无绝对准、判有有误判（1% 约 9.6 bit/元素）；共享位不能删，改定期重建/计数布隆/布谷鸟；集群选 Redisson `RBloomFilter`。 |
| **Q15** | 大文件分片上传与断点续传 | 元数据走业务服务、分片直传 MinIO；Hash 复用会话续传、窗口签发凭证；合并必须“短事务抢租约 → 事务外校验合并 → 短事务提交”解耦 DB 连接。 |
| **Q16** | Presigned POST vs PUT 差异 | S3 预签名 PUT 默认不签 `Content-Length` 易被塞超大垃圾文件；POST Policy 服务端强锁 `key` 与精确 `content-length-range`（EchoFrame `UploadObjects.sign`）。 |
| **Q17** | HTTP Range 206/416 播放 | 响应带 `Accept-Ranges: bytes`；客户端带 `Range: bytes=s-e`；合法返 `206` + `Content-Range` 流式透传（禁整块入堆），越界返 `416` + `bytes */size`。 |
| **Q18** | IK 分词 `ik_max_word` vs `ik_smart` | `ik_max_word` 穷尽细切保召回、`ik_smart` 精简粗切保精准；黄金搭配为“索引 `ik_max_word` + 查询 `ik_smart`”，加词典后旧数据须重建索引生效。 |
| **Q19** | 2PC 缺陷与为何少用 3PC | 2PC 同步阻塞、协调者单点、半提交脑裂；3PC 加 `CanCommit` 和超时自动提交，但网络分区时超时误提交会破坏强一致且多一轮 RTT。 |
| **Q20** | Canal 批内合并与删除顺序屏障 | 批内 `Map` 合并热点统计压降写放大；遇主表变更/删除须先 `flushStats()` 设顺序屏障防旧统计覆写（EchoFrame `CanalClient.handleMessage`）。 |
| **Q21** | 负载均衡算法与 L4/L7 区别 | 轮询/平滑加权/最少连接/一致性哈希/P2C；四层 LVS（DR 模式回包直出）扛超高并发，七层 Nginx 按 HTTP 语义精细路由；大厂 LVS → Nginx 串联。 |
| **Q22** | RPC 核心流程与 HTTP 对比 | 动态代理 → 服务发现与 LB → 二进制序列化（Protobuf）+ 防粘包编码 → Netty 长连接 `requestId+Future` 多路复用；内网高并发选 RPC，对外通用选 REST。 |
| **Q23** | ES 分片规划与两阶段查询 | 主分片控水平扩展（10~50GB/片、创建后难改），副本保高可用与读扩展；查询默认 `Query Then Fetch` 先收 ID+打分再回拉 `_source` 省带宽。 |
| **Q24** | Raft 共识核心机制 | 随机超时防平票选主 + 多数派 Quorum 提交日志 + 选举日志新旧限制防丢已提交记录 + 高 Term 降级旧主防脑裂；读优化用 ReadIndex / Lease Read。 |
| **Q25** | 多文件崩溃一致性设计 | 锁不防崩溃、单文件 rename 不保多文件原子；靠同卷 Staging + Journal Markers + 先叶后锚点发布 + 重启哈希复核（PaperPilot Single Vault Writer）。 |
| **Q26** | 对象存储 vs 文件系统 / HDFS | 对象存储扁平 KV + 纠删码适合海量非结构化静态资源；写入一律直传省服务器带宽，读取按公私权衡选 CDN 直出或受控流式代理。 |
| **Q27** | 超时、重试退避与防风暴 | 全链路 Deadline 传播 + 只重试幂等瞬时错 + 指数退避加 Jitter 防惊群 + 单层有限重试与 Retry Budget 防 `N^k` 重试风暴。 |
