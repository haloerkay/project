# 第 6 篇（EF-4 · ★★ P1 + 系统边界）：MinIO 分片直传、租约围栏合并、Range 播放与全项目八股映射

> **对应简历靶子**：EF-4 —— 大文件分片直传（P1 级，目标等级 **L3**，冲刺 **L4**）  
> **为什么这一章在面试里极其亮眼？** 大多数候选人的“分片上传”只停留在“前端切片、后端存本地再合并”，而 EchoFrame 把**S3 Presigned POST 安全签名、避免长事务的两段短事务拆分、分布式租约围栏（`fence + lease_until`）、`matchETag` 防篡改合并、以及 HTTP `206 Range` 流式播放**全写进了不到 350 行干净代码里，含金量极高！  
> **必看核心源码（共 4 个文件）**：  
> - [UploadPolicy.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java)（L8–25）  
> - [UploadObjects.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java)（L11–69）  
> - [UploadSessions.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java)（L14–99）  
> - [MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java)（L75–196）

---

## 6.1 架构设计对比：为什么大文件上传不能写成“普通上传”？ `★★★`

| 痛点维度 | 朴素写法（踩坑版） | EchoFrame 工程实现 | 核心收益 |
| :--- | :--- | :--- | :--- |
| **带宽与内存** | 前端把 2GB MP4 发给 Spring Boot，后端再转传 MinIO | **MinIO Presigned POST 客户端直传**（5MiB/片，单次签发窗口 ≤ 32） | 视频字节流完全绕过业务服务器，Tomcat 零带宽/内存压力，支持断点续传 |
| **签名防恶意撑爆** | 用 S3 **Presigned PUT** 签发上传链接 | 显式改用 **Presigned POST Policy**（锁死 `key` 与 `content-length-range=[size,size]`） | S3 PUT 签名不强制校 `Content-Length`，POST Policy 由 MinIO 强制拒收超长垃圾分片 |
| **合并长事务隐患** | 一个 `@Transactional` 里锁库 + 调 MinIO `composeObject` + 写 `file` 表 | **两段 5s 短事务（`TransactionTemplate`）+ 事务外执行 MinIO 合并 + `fence + lease_until` 租约围栏** | 合并 600 个分片耗时数十秒期间**绝不占用 DB 连接和行锁**，且防止过期合并者并发覆盖 |
| **播放拖动进度条** | 一次性返回整个 MP4 文件（200 OK） | **`MediaController` 解析 `Range` 请求头 + MinIO `offset/length` + `StreamingResponseBody` 返回 `206 Partial Content`** | 拖动进度条秒开，服务端流式转发内存恒定极低 |

---

## 6.2 `upload_session` 状态机与“僵尸合并者”并发推演 `★★★`

### 6.2.1 上传会话完整状态机

```mermaid
stateDiagram-v2
    [*] --> UPLOADING : POST /file/uploads\n锁user行限并发<=3 · 复用同hash实现秒级续传\n(expires_at = NOW + 24h)
    UPLOADING --> UPLOADING : GET /urls (窗口<=32 Presigned POST)\nGET /progress (校验每片字节大小)
    UPLOADING --> MERGING : 【短事务1】抢占租约\nfence = fence + 1\nlease_until = NOW + 5min
    MERGING --> MERGING : 租约过期 (lease_until < NOW)\n新合并者抢占租约: fence = fence + 1
    MERGING --> COMPLETE : 【短事务2】校验 status='MERGING' && fence匹配 && lease_until>NOW\n写 file 表 · 记 file_url · lease_until=NULL
    MERGING --> UPLOADING : 合并异常 catch\n仅当 fence匹配 && status='MERGING' 时回退\n(绝不回滚已 COMPLETE 记录!)
    COMPLETE --> COMPLETE : 重复调用 merge() 直接幂等返回 file_url
```

### 6.2.2 灵魂拷问推演：线程 A 合并卡顿导致租约过期，线程 B 接手合并，会互相覆盖吗？
这是分布式系统经典的 **Fencing Token（围栏令牌）** 模式（Martin Kleppmann 在《DDIA》中重点讲解的分布式锁正确性证明！），对照 [UploadSessions.java:L56-84](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L84) 和 [UploadObjects.java:L42-58](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L42-L58) 逐秒推演：

| 时间点 | 线程 A（卡顿的旧合并者） | 线程 B（新合并者） | 数据库 `upload_session` & MinIO 状态 |
| :---: | :--- | :--- | :--- |
| `00:00` | 【短事务 1】抢占成功：`status='MERGING', fence=1, lease_until=05:00` | — | DB: `MERGING, fence=1` |
| `00:01` | 离开 DB 事务，开始调 `objects.compose(id, fence=1)`（因网络抖动卡住） | — | DB 连接已归还连接池！ |
| `05:10` | 仍在慢吞吞合并 | 发起 `merge()` → 【短事务 1】满足 `lease_until < NOW()` 抢占成功：**`fence=2, lease_until=10:10`** | DB: `MERGING, fence=2` |
| `05:30` | — | 事务外执行 `compose(id, fence=2)` → 写出对象 **`upload_{id}_2.mp4`** | MinIO 多出 `upload_{id}_2.mp4` |
| `05:31` | — | 【短事务 2】`FOR UPDATE` 核对 `status='MERGING' && fence==2 && lease_until>NOW()` 全通过 → 写 `file` 表 → **`status='COMPLETE', file_url=..._2.mp4`** | DB 权威成品锁定为 `upload_{id}_2.mp4`！ |
| `06:00` | **僵尸线程 A 终于合并完了！** 它往 MinIO 写的是 **`upload_{id}_1.mp4`**（**因为文件名带 `fence`，完全不会覆盖线程 B 的 `upload_{id}_2.mp4`！**） | — | MinIO 存在 `_2.mp4`(正式) 和 `_1.mp4`(孤儿) |
| `06:01` | 线程 A 进入【短事务 2】`FOR UPDATE` 检查：`status` 已是 `COMPLETE` 且 `fence=2 != 1` → **L70 直接抛异常拒绝提交！** | — | 进入 `catch` L80：`WHERE fence=1 AND status='MERGING'` 影响 0 行，**绝不破坏 `COMPLETE` 状态** |
| 事后 | 定时任务 `UploadSessions.clean()`（L89-98）扫描清理 | — | `UploadObjects.clean()`（L59-68）对比 `retainedUrl`（`_2.mp4`），自动把分片和孤儿 `_1.mp4` 全部删除！ |

> [!IMPORTANT]
> **一口气讲清租约围栏的 3 层闭环防线（面试满分答案）**：
> 1. **存储层隔离（防文件覆盖）**：合并目标对象名内嵌围栏号 **`upload_{id}_{fence}.{ext}`**，不同合并者天生写向不同 Key，互不践踏；
> 2. **提交层校验（防状态篡改）**：短事务 2 持行锁校验 `status='MERGING' && fence==myFence` 并用条件更新 `WHERE lease_until > UTC_TIMESTAMP(6)` 原子提交；
> 3. **清理层回收（防孤儿泄漏）**：`clean()` 保留正式 `file_url`，回收所有分片和废弃围栏号对象。

---

## 6.3 核心源码逐行拆解 `★★`

### ① Presigned POST 签名与 `matchETag` 合并（[UploadObjects.java:L21-58](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L21-L58)）
```java
// L21-29: 为什么用 POST Policy 而不是 PUT URL？
public Part sign(String id, int index, long size) {
    // S3 presigned PUT excludes Content-Length from its signed headers. POST policy enforces the actual file size.
    var policy = new PostPolicy(bucket, ZonedDateTime.now(ZoneOffset.UTC).plusMinutes(15));
    String key = chunk(id, index); // "uploads/{id}/chunks/{index}"
    policy.addEqualsCondition("key", key);
    policy.addContentLengthRangeCondition(Math.toIntExact(size), Math.toIntExact(size)); // 字节数差 1B 都拒收！
    var fields = new HashMap<>(client.getPresignedPostFormData(policy));
    fields.put("key", key);
    return new Part(uploadOrigin + "/" + bucket, Map.copyOf(fields));
}

// L42-58: 合并前逐片核验大小 + 锁定 ETag + 按 fence 命名防覆盖
long deadline = System.nanoTime() + Duration.ofMinutes(3).toNanos(); // 远小于 5 分钟租约，留足安全余量！
for (int i = 0; i < request.chunks(); i++) {
    if (System.nanoTime() > deadline) throw new IllegalStateException("Merge verification deadline exceeded");
    var stat = client.statObject(StatObjectArgs.builder().bucket(bucket).object(chunk(id, i)).build());
    if (stat.size() != request.chunkSize(i)) throw new IllegalStateException("Invalid chunk size");
    // matchETag 确保 stat 校验之后到 composeObject 执行瞬间，分片没被恶意覆盖替换！
    sources.add(ComposeSource.builder().bucket(bucket).object(chunk(id, i)).matchETag(stat.etag()).build());
}
String key = "upload_" + id + "_" + fence + "." + request.fileType();
client.composeObject(ComposeObjectArgs.builder().bucket(bucket).object(key).sources(sources)...build());
```
> **细微亮点**：注意 MinIO 合并校验的 `deadline = 3 分钟`（L44），而数据库租约 `lease_until = 5 分钟`（`UploadSessions:60`），中间预留了整整 2 分钟缓冲，极大降低正常合并时撞上租约过期的概率！

### ② `UploadSessions` 短事务并发控制（[UploadSessions.java:L19, L30-88](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L19)）
- **L19**：`tx.setTimeout(5)` — 编程式事务硬锁 5 秒超时。
- **L34-38（`start` 并发限流）**：`SELECT user_id FROM user WHERE user_id=? FOR UPDATE` 跨实例锁住当前用户，查同 `(owner, hash, size, type)` 未过期会话复用（断点续传），否则限制最多 3 个未完成上传。
- **L85-88（投稿归属校验）**：`VideoServiceImpl.submit()` 调用 `uploads.requireCompleted(owner, fileUrl)`，防止用户把别人的成品视频 URL 填进自己的投稿请求里。

### ③ HTTP `Range` 拖动播放与安全防护（[MediaController.java:L126-191](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L126-L191)）
1. **防任意对象枚举（L129-133）**：先用正则 `VIDEO_OBJECT_NAME` 拦路径穿越，再查 `video` 表确认该对象属于一条 `is_delete=0 && status=2`（已发布）的视频，否则直接返回 HTTP `404`（并通过局部 `@ExceptionHandler` 保持纯 HTTP 状态码而非业务 JSON，满足浏览器 `<video>`/`<img>` 标签规范！）。
2. **Range 解析与 206 流式响应（L145-186）**：
   - 支持三种标准 Range 写法：`bytes=0-1048575`（指定区间）、`bytes=1048576-`（从偏移量到末尾）、`bytes=-500`（最后 500 字节）；非法或越界返回 **`416 Range Not Satisfiable`**（带 `Content-Range: bytes */{size}`）；
   - 合法请求调 MinIO `GetObjectArgs.offset(start).length(contentLength)`，通过 `StreamingResponseBody` 边读边 `input.transferTo(output)` 写出，返回状态码 **`206 Partial Content`**、响应头 `Accept-Ranges: bytes` 和 `Content-Range: bytes {start}-{end}/{size}`。
3. **WebP 缩略图按需生成缓存（L75-106）**：图片请求带 `?w={width}`（白名单宽度）时，用 `bucket/objectName:etag:size` 作缓存键，由 `MediaThumbnails` 缩放转 WebP 返回并设置 `Cache-Control: max-age=300, public` 与 `X-Content-Type-Options: nosniff`。

---

## 6.4 扩展边界速览（了解设计思想，达 L2 即可） `★`

### 1. `agentbridge/`：独立 Agent 服务的安全边界
- `agent/`（`:8201`）是独立运行的 Spring Boot 进程，**绝不直连业务 MySQL**，所有数据访问与发布必须走 `src/.../agentbridge/` 下的 `/api/internal/agent/**` HTTP 端点（需 `agent.bridge.enabled=true` 才注册；`pom.xml` 还支持将其单独打包为只读的 `agent-bridge` jar 运行在 `:8202`）。
- **两套鉴权体系**：
  - 用户侧查询与确认发布（[AgentBridgeController](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeController.java)、[CreatorPublicationController](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/CreatorPublicationController.java)）：透传用户 JWT，由 `BusinessAuthentication` 复验在线态与视频归属权；发布操作强制要求前端人工确认，落地时直接复用 `CommentService` 和 `BulletIngestionService` 保证同一事务与幂等规则。
  - 后台异步作业（如 `CanalClient` 触发的 `FeedbackVectorWorkController`）：跳过 `JWTInterceptor`，在 Controller 内用常量时间 `MessageDigest.isEqual` 校验独立服务间 Token。

### 2. `CommentWatch`：基于 MySQL 8 `FOR UPDATE SKIP LOCKED` 的无阻塞任务队列
- 创作者可开启 72 小时视频评论值守计划（`comment_watch_plan` / `comment_watch_item`）。后台工作器轮询待分析/待发送评论时，SQL 使用 **`SELECT ... FOR UPDATE SKIP LOCKED`**——多实例并发拉取任务时自动跳过已被其他实例加锁的行，无需额外引入 Redis 分布式锁，且借助 `comment_watch_item.reply_id UNIQUE` 实现自动回复的幂等发送。

---

## 6.5 EF-4 验收自测题（L2 → L3/L4）
1. **[L2 流程追踪]**：一个 1.5GB 的 MP4 文件从点击上传到合并完成，依次调用了 `UploadSessions` 和 `UploadObjects` 的哪几个接口/方法？分别在哪个阶段访问 MySQL，哪个阶段直连 MinIO？
2. **[L3 安全与协议]**：
   - ① 为什么选 MinIO **Presigned POST** 而不是 **Presigned PUT**？
   - ② 浏览器拖动视频进度条时发送了什么 HTTP 请求头，服务端返回什么状态码和关键响应头，如何避免把整个 1.5GB 文件读进 JVM 堆内存？
3. **[L4 故障推演]**：如果合并者 A 拿到 `fence=1`（租约 5 分钟）后因网络抖动卡了 6 分钟，第 5 分半时合并者 B 抢到 `fence=2` 并成功 `COMPLETE`，请逐阶段推演第 6 分钟线程 A 苏醒后对 MinIO 对象和 MySQL `upload_session` 表分别会产生什么结果？

---

## 6.6 全书总复习：EchoFrame 核心源码 ↔ 大厂后端八股总映射表 `★★★`

复习八股和准备一面自我介绍/项目深挖时，把下面这张表背到条件反射：

| 八股大类 | 高频面试考点 | EchoFrame 真实源码锚点（面试直接举例） |
| :--- | :--- | :--- |
| **Java / JUC** | 线程池参数与拒绝策略、队列选型、`synchronized` + `wait/notifyAll`、`volatile` 双检锁 | `NettyService`（四组线程池 + `ArrayBlockingQueue(1024)`）、`BulletWriteScheduler`（手写按视频公平攒批调度器）、`BulletIngestionService`（`volatile timestampType` 双检锁） |
| **Spring** | IOC 循环依赖、AOP 事务生效与 `rollbackFor`、编程式事务与事务同步回调 | `VideoLookup` + ArchUnit 禁止循环依赖；`VideoServiceImpl.tripleAction`（`rollbackFor=Exception.class`）；`CreatorWorkspace`（`TransactionSynchronization.afterCommit` 删缓存）；`UploadSessions`（`TransactionTemplate` 5s 短事务）；指出 `UserServiceImpl.register` `@Transactional` 包 `synchronized` 陷阱 |
| **计网 / OS / Netty** | `epoll`、主从 Reactor、Pipeline、`TCP_NODELAY`、心跳、ByteBuf 引用计数零拷贝、背压水位、HTTP 206 Range | `NettyService`（Boss/Worker/业务/准备四池、60s Idle、TrafficShaping）、`RoomBatchBroadcaster`（EventLoop 分片免锁写、`retainedDuplicate()` + `voidPromise()`、`isWritable()` 慢连接计数）、`MediaController`（HTTP `206` / `416` 流式拖动） |
| **MySQL / InnoDB** | B+ 树联合索引最左匹配、深分页游标优化、MVCC、RC vs RR 间隙锁、行锁防死锁、`SKIP LOCKED` | `business-schema.sql`（动静拆表、`idx_bullet_video_playback`、三连唯一索引）；`BulletWindows`（`LIMIT 501` Keyset 游标分页）；`BulletIngestionService`（显式 `READ_COMMITTED` + `TreeSet` 排序 `FOR UPDATE`）；`VideoServiceImpl`（`WHERE coin_count > 0` 原子扣币）；`CommentWatch`（`FOR UPDATE SKIP LOCKED`） |
| **RocketMQ** | 异步确认 `SEND_OK`、推拉模式批量消费、部分失败 `sendMessageBack`、毒丸隔离、消费幂等 | `RocketMQProducer`（3s 超时 + 4s `orTimeout` 防配额泄漏）；`RocketMQConsumer`（批拉 50 + 失败个体 `sendMessageBack` 后再 `CONSUME_SUCCESS`）；`BulletWriteScheduler`（毒丸逐条降级）；`BulletIngestionService` + `DeletedBullets`（SHA-256 墓碑防复活） |
| **Redis & ES & Canal** | 缓存穿透/击穿/雪崩、4 种缓存一致性对比、Binlog ROW 订阅、NRT 延迟兜底、Lua 原子性 | `BitMapBloomUtil`（防穿透及集群升级）；`VideoServiceImpl`（热点分级 + `sourceVersion`）；`BulletWindows`（查库前后双校验 `bullet_revision` + 只缓首页）；`CanalClient`（批次合并统计 + 删除顺序屏障 + 指出 ES 吞异常与 Redis Lua 改进）；`SearchController`（回查 MySQL 过滤） |
| **分布式与安全** | Fencing Token 租约围栏、PBKDF2 60万次 + 常量时间比对 + CAS 密码升级、Presigned POST 安全、IDOR 防越权 | `UploadSessions` + `UploadObjects`（`fence + lease_until` + `upload_{id}_{fence}` + `matchETag` + Presigned POST）；`PasswordHashes` + `UserServiceImpl`（CAS 无感升级）；`CurrentUser`（防越权） |
