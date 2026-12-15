# 第 6 篇（EF-4 · ★★ P1 + 系统边界）：MinIO 分片直传、租约围栏合并、Range 播放与八股总表

> **对应简历靶子**：EF-4 —— 大文件分片直传（P1 级，目标等级 **L3**，冲刺 **L4**）  
> **源码基线**：`EchoFrame` 远程基线 `c278e7e`（代码树 `694bf26`）  
> **为什么这一章在面试里极具区分度？** 多数项目里的“分片上传”停留在“前端切块发给后端、后端写本地盘再拼接”，而 EchoFrame 用不到 350 行干净代码完整实现了 **S3 Presigned POST 强约束直传 + 两段 5 秒短事务拆分 + 租约围栏（`fence + lease_until`）防并发覆盖 + `matchETag` 防篡改合并 + HTTP `206/416 Range` 流式播放**。  
> **必看核心源码（共 6 个文件）**：  
> - [UploadPolicy.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L8-L25) & [FileController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/FileController.java#L8-L26)  
> - [UploadObjects.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L11-L69)  
> - [UploadSessions.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L14-L99)  
> - [MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L39-L196) & [MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L16-L90)

---

## 6.1 底层中间件与协议从 0 讲起 `★★★`

### 6.1.1 对象存储（S3 / MinIO）与分片直传
- **为什么大视频不存 MySQL 或 Tomcat 本地磁盘？**  
  存入 MySQL BLOB 会迅速挤占 InnoDB Buffer Pool、放大主从 Binlog 同步延迟并拖垮事务；存入应用本地磁盘则无法在多实例间共享且受单机容量限制。MinIO 兼容 **Amazon S3 协议**，以扁平的 **`Bucket + ObjectKey`** 管理海量非结构化对象，每个对象附带 **ETag**（内容校验和/版本标识），天然适合大文件流式读写。
- **为什么客户端分片直传 + 服务端 `composeObject` 远胜于后端中转？**  
  若让 3GB MP4 先上传到 Spring Boot 再转发给 MinIO，业务服务器带宽与内存会成为瓶颈，且任一网络闪断都得从 0 重传。分片直传把文件切成固定 **5MiB** 分片（3GB 最多 615 片），客户端凭短期预签名直接把分片上传到 MinIO；合并时由服务端调 MinIO **`composeObject`** 在存储集群内部零下载拼接成目标对象，业务进程不碰 GB 级视频字节流。
- **工程选型对比：MinIO 独立分片 + `composeObject` vs S3 原生 `Multipart Upload`**
  | 对比维度 | 独立对象分片 + `composeObject`（EchoFrame 方案） | S3 原生 `CreateMultipartUpload / UploadPart / Complete` |
  | :--- | :--- | :--- |
  | **单片大小强约束** | 每片作为独立对象走 **Presigned POST Policy**，MinIO 强制校验 `content-length-range=[size,size]` | `UploadPart` 只能走 Presigned PUT，无法在 S3 签名层强制校验精确 `Content-Length` |
  | **断点续传进度查询** | 直接 `listObjects(prefix="uploads/{id}/chunks/")` 即可拿到每片名称与精确字节大小 | 需调 `ListParts` 维护 `uploadId + partNumber + ETag` 映射 |
  | **合并阶段开销与权衡** | 合并前需逐片 `statObject`（615 片即 615 次小 RPC）取 ETag 防篡改再 `composeObject`，所以源码特意设了 3 分钟 `deadline` | `CompleteMultipartUpload` 单次请求提交各 Part ETag 列表，RPC 次数更少 |
  | **对象清理** | 需由定时任务按前缀清理临时分片与失败合并孤儿 | S3 可配置 Bucket Lifecycle 自动清理未完成 Multipart 碎片 |

### 6.1.2 Presigned POST vs Presigned PUT 的安全本质差异（高频安全考点）
| 对比维度 | Presigned PUT（URL 签名） | Presigned POST（表单策略签名，EchoFrame 采用） |
| :--- | :--- | :--- |
| **凭据携带方式** | 签名拼在 Query String 中，客户端直接 `PUT` 文件体 | 服务端签发 Base64 编码的 JSON `PostPolicy` + 表单字段，客户端以 `multipart/form-data` 提交 |
| **字节长度防篡改** | S3 SigV4 规范下浏览器直传 `PUT` **不强制把 `Content-Length` 锁进签名头**，恶意客户端拿到 5MiB 的签名链接可以塞入数 GB 垃圾撑爆磁盘 | `PostPolicy` 显式声明 `["content-length-range", size, size]` 与 `["eq", "$key", key]`，**MinIO 服务端接收时差 1 个字节都会直接拒绝** |
| **适用场景** | 服务端内部可信调用，或由网关强控大小的场景 | **面向不可信浏览器的公网大文件分片直传** |

### 6.1.3 长事务危害与“租约围栏（Fencing Token）+ 两段短事务”
- **如果把 `composeObject` 放进一个 `@Transactional` 会怎样？**  
  合并 600 个分片（含 `statObject` 校验与 MinIO 内部拼接）耗时可能达数十秒甚至超过 1 分钟。如果整个过程包在一个数据库事务里：① 持续占用 HikariCP 数据库连接，几十个并发上传就能把连接池打满导致全站接口超时；② 长时间持有 `upload_session` 行锁，阻塞同会话查询或重试；③ 长事务还会阻止 InnoDB Purge 线程回收 Undo Log。
- **DDIA Fencing Token（围栏令牌）解决方案**：  
  把合并拆成**短事务 1（抢占租约并递增单调围栏号 `fence = fence + 1`）→ 事务外执行耗时的 MinIO 合并 → 短事务 2（持行锁复核 `status='MERGING' && fence 匹配 && lease_until > NOW` 后原子提交）**。同时把 `fence` 编进最终对象名 `upload_{id}_{fence}.{ext}`，实现“存储层隔离 + 提交层校验 + 定时清理回收孤儿”的三层闭环。

### 6.1.4 HTTP `Range` 协议（RFC 9110）与低内存流式转发
浏览器 `<video>` 标签拖动进度条或分段缓冲时，不希望每次从第 0 字节重新下载整部影片，因此会发送 `Range` 请求头：
- **`bytes=0-1048575`**：请求闭区间 `[start, end]` 的字节（前 1MiB）；
- **`bytes=1048576-`**：请求从偏移量 `1048576` 到文件末尾；
- **`bytes=-500`**：请求文件最后 500 字节（后缀范围）。
服务端校验范围合法后，按偏移量读取对应字节区间并返回状态码 **`206 Partial Content`**、响应头 `Accept-Ranges: bytes`、`Content-Range: bytes {start}-{end}/{totalSize}` 与精确 `Content-Length`；若范围非法或越界（如 `start >= size` 或 `end < start`），返回 **`416 Range Not Satisfiable`** 及 `Content-Range: bytes */{totalSize}`。传输层采用 Spring `StreamingResponseBody` 配合 `InputStream.transferTo(OutputStream)` 边读边发，避免把大视频加载进 JVM 堆内存。

---

## 6.2 状态机图、僵尸合并者并发时序图与 Range 播放时序图 `★★★`

### 图 1：`upload_session` 完整状态机（[UploadSessions.java:L30-84](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L30-L84)）

```mermaid
stateDiagram-v2
    [*] --> UPLOADING : POST /file/uploads\n锁user行限并发<=3 · 复用同hash断点续传\n(expires_at = NOW + 24h)
    UPLOADING --> UPLOADING : GET /urls (窗口<=32 Presigned POST)\nGET /progress (校验每片字节大小)
    UPLOADING --> MERGING : [短事务1] 抢占租约\nfence=fence+1, lease_until=NOW+5min
    MERGING --> MERGING : 租约过期 (lease_until < NOW)\n新合并者抢占租约并递增 fence
    MERGING --> COMPLETE : [短事务2] 校验MERGING与fence匹配且租约未过期\n写file表 · 记file_url · lease_until=NULL
    MERGING --> UPLOADING : 合并异常 catch 条件回退\n仅当 fence匹配且仍为MERGING 时回退
    COMPLETE --> COMPLETE : 重复调用 merge() 直接幂等返回 file_url
```

### 图 2：“僵尸合并者（`fence=1` vs `fence=2`）”三层闭环防覆盖时序图

```mermaid
sequenceDiagram
    participant A as 合并者线程 A (卡顿旧租约)
    participant B as 合并者线程 B (新接手合并者)
    participant DB as MySQL (upload_session / file)
    participant M as MinIO (tianmu-upload 桶)

    A->>DB: [00:00 短事务1] FOR UPDATE 抢占租约 -> status=MERGING, fence=1, lease=05:00 (连接立即归还)
    A->>M: [00:01 事务外] compose(id, fence=1) 开始校验并合并 (因网络抖动卡住)
    Note over A,DB: 05:00 租约过期，线程 A 仍未返回
    B->>DB: [05:10 短事务1] lease_until < NOW 抢占成功 -> status=MERGING, fence=2, lease=10:10
    B->>M: [05:30 事务外] statObject + matchETag + composeObject -> 生成 upload_{id}_2.mp4
    B->>DB: [05:31 短事务2] 核对 MERGING && fence==2 && lease>NOW -> 写 file 表，设 COMPLETE 与 file_url=..._2.mp4
    A->>M: [06:00 僵尸苏醒] 写出 upload_{id}_1.mp4 (对象名带 fence=1，不会覆盖 _2.mp4！)
    A->>DB: [06:01 短事务2] FOR UPDATE 见 status=COMPLETE 且 fence=2 != 1 -> L71 抛异常拒绝提交
    A->>DB: [06:01 catch L80] UPDATE ... WHERE upload_id=? AND fence=1 AND status='MERGING' (影响 0 行，不破坏 COMPLETE)
    Note over DB,M: 事后 @Scheduled clean() 扫描过期会话 -> 对比 retainedUrl(_2.mp4)，清理全部分片与孤儿 _1.mp4
```

### 图 3：HTTP `Range` 拖动播放流式响应时序图（[MediaController.java:L126-191](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L126-L191)）

```mermaid
sequenceDiagram
    participant P as 浏览器 video 播放器
    participant MC as MediaController (/api/media/videos/{obj})
    participant DB as MySQL (video 表)
    participant M as MinIO (tianmu-upload 桶)

    P->>MC: GET /api/media/videos/upload_xxx_1.mp4\nHeader: Range: bytes=10485760-15728639
    MC->>MC: 1. 正则 VIDEO_OBJECT_NAME 防路径穿越 (L129)
    MC->>DB: 2. 校验 exists(is_delete=0 AND status=2 AND file_url LIKE objectPath) (L131-133)
    MC->>M: 3. statObject 获取对象总大小 size (L137)
    MC->>MC: 4. 正则解析 Range 区间；若非法/越界直接返回 416 + Content-Range: bytes */size (L146-164)
    MC->>M: 5. GetObjectArgs.offset(start).length(contentLength) 流式拉取区间字节 (L167-177)
    M-->>P: 6. StreamingResponseBody 边读边 transferTo 输出\nHTTP 206 Partial Content + Accept-Ranges: bytes + Content-Range
```

---

## 6.3 核心源码逐段精读与代码骨架 `★★★`

### 6.3.1 策略约束与 REST 入口（[UploadPolicy.java:L8-25](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L8-L25)、[FileController.java:L8-26](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/FileController.java#L8-L26)）
- `UploadPolicy` 将所有安全边界收拢到一个值对象中，在任何数据库或存储调用之前先做参数防御：
  - `MAX_BYTES = 3 GiB`（3,221,225,472 字节，与 `business-schema.sql:L151` 的 `CHECK` 约束完全对齐）；
  - `CHUNK_BYTES = 5 MiB`，单次签发窗口 `WINDOW = 32`；
  - `fileHash` 强制 32 位小写十六进制 MD5，格式白名单仅允许 `mp4 / mov / avi / webm`；
  - `chunks()` 向上取整计算总片数，`chunkSize(index)` 精确计算最后一片的余数字节大小（防末尾分片大小校验误差）。
- `FileController` 暴露 4 个极简 REST 接口，全部通过 `user.requireUserId()` 绑定当前登录态，禁止代他人操作：
  1. `POST /file/uploads` → `uploads.start(...)`（创建或复用会话）
  2. `GET /file/uploads/{id}/progress` → `uploads.progress(...)`（查询已完成分片序号集合）
  3. `GET /file/uploads/{id}/urls?offset=&limit=` → `uploads.urls(...)`（按窗口 ≤ 32 批量签发 Presigned POST）
  4. `POST /file/uploads/{id}/merge` → `uploads.merge(...)`（两段短事务围栏合并）

### 6.3.2 `UploadObjects`：Presigned POST、`matchETag` 防篡改合并与清理（[UploadObjects.java:L19-68](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadObjects.java#L19-L68)）
```java
// UploadObjects.java:21-29 Presigned POST 签发（15 分钟有效）
public Part sign(String id, int index, long size) {
    // S3 presigned PUT excludes Content-Length from its signed headers. POST policy enforces the actual file size.
    var policy = new PostPolicy(bucket, ZonedDateTime.now(ZoneOffset.UTC).plusMinutes(15));
    String key = chunk(id, index); // "uploads/{id}/chunks/{index}"
    policy.addEqualsCondition("key", key);
    policy.addContentLengthRangeCondition(Math.toIntExact(size), Math.toIntExact(size)); // 严格锁死单片精确字节数
    var fields = new HashMap<>(client.getPresignedPostFormData(policy));
    fields.put("key", key);
    return new Part(uploadOrigin + "/" + bucket, Map.copyOf(fields));
}

// UploadObjects.java:30-41 断点续传进度核对（不仅看文件名，还强制核对实际大小 == 预期分片大小）
if (tail.matches("[0-9]{1,3}")) {
    int index = Integer.parseInt(tail);
    if (index < request.chunks() && item.size() == request.chunkSize(index)) result.add(index);
}

// UploadObjects.java:42-58 服务端合并：3 分钟校验截止线 + matchETag 防篡改 + fence 隔离命名
long deadline = System.nanoTime() + Duration.ofMinutes(3).toNanos(); // 小于 5 分钟租约，预留 2 分钟提交余量
for (int i = 0; i < request.chunks(); i++) {
    if (System.nanoTime() > deadline) throw new IllegalStateException("Merge verification deadline exceeded");
    var stat = client.statObject(StatObjectArgs.builder().bucket(bucket).object(chunk(id, i)).build());
    if (stat.size() != request.chunkSize(i)) throw new IllegalStateException("Invalid chunk size");
    // matchETag：保证从 statObject 校验到 composeObject 执行期间，该分片未被客户端替换篡改
    sources.add(ComposeSource.builder().bucket(bucket).object(chunk(id, i)).matchETag(stat.etag()).build());
}
String key = "upload_" + id + "_" + fence + "." + request.fileType();
client.composeObject(ComposeObjectArgs.builder().bucket(bucket).object(key).sources(sources)
        .headers(Map.of("Content-Type", new ContentTypeUtil().getType(request.fileType()))).build());
```
> **细微亮点**：合并前校验的 `deadline = 3 分钟`（L44），显著小于数据库租约 `5 分钟`（`UploadSessions:L60`），中间预留 2 分钟安全余量，大幅降低正常合并撞上租约过期的概率。

### 6.3.3 `UploadSessions`：两段 5 秒短事务与定时清理（[UploadSessions.java:L18-98](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L18-L98)）
```java
// L19: 编程式事务硬限 5 秒超时，防止任何数据库短事务演变为长事务
tx = new TransactionTemplate(transactions); tx.setTimeout(5);

// L30-43 start(): 锁 user 行跨实例限流 + 复用未过期会话实现断点续传
if (db.queryForList("SELECT user_id FROM `user` WHERE user_id=? FOR UPDATE", owner).isEmpty()) throw missing();
var existing = db.queryForList("SELECT * FROM upload_session WHERE owner_id=? AND file_hash=? "
        + "AND size_bytes=? AND file_type=? AND expires_at>UTC_TIMESTAMP(6) ORDER BY created_at DESC LIMIT 1", ...);
if (!existing.isEmpty()) return view(existing.get(0)); // 命中同哈希未过期会话，直接复用！
if (countUnfinished >= 3) throw new BusinessException(ACCESS_TOO_FREQUENTLY, "最多同时上传三个视频");

// L56-84 merge(): 两段短事务 + 事务外 MinIO composeObject + 条件回退
var row = tx.execute(status -> { // 【短事务 1】
    var saved = owned(owner, id, true); // FOR UPDATE
    if ("COMPLETE".equals(saved.get("status"))) return saved; // 已完成直接幂等返回
    int changed = db.update("UPDATE upload_session SET status='MERGING', fence=fence+1, "
            + "lease_until=TIMESTAMPADD(MINUTE,5,UTC_TIMESTAMP(6)) "
            + "WHERE upload_id=? AND (status='UPLOADING' OR lease_until<UTC_TIMESTAMP(6))", id);
    if (changed != 1) throw new BusinessException(ACCESS_TOO_FREQUENTLY, "正在合并，请稍后重试");
    return owned(owner, id, false);
});
if ("COMPLETE".equals(row.get("status"))) return (String) row.get("file_url");
long fence = ((Number) row.get("fence")).longValue();
try {
    String url = objects.compose(id, fence, request(row)); // 【事务外执行 MinIO 合并 I/O】
    return tx.execute(status -> { // 【短事务 2】
        var current = owned(owner, id, true); // FOR UPDATE
        if (!"MERGING".equals(current.get("status")) || ((Number) current.get("fence")).longValue() != fence)
            throw new BusinessException(OPERATION_ERROR, "合并状态已变化，请重试");
        db.update("INSERT INTO `file`(file_id,file_hash,file_url) VALUES(?,?,?)", fileId, row.get("file_hash"), url);
        if (db.update("UPDATE upload_session SET status='COMPLETE', file_url=?, lease_until=NULL "
                + "WHERE upload_id=? AND lease_until>UTC_TIMESTAMP(6)", url, id) != 1)
            throw new BusinessException(OPERATION_ERROR, "合并租约过期，请重试");
        return url;
    });
} catch (RuntimeException failure) {
    // 若短事务 2 已 COMMIT 但响应丢失，WHERE fence=? AND status='MERGING' 影响 0 行，不破坏 COMPLETE
    try { db.update("UPDATE upload_session SET status='UPLOADING', lease_until=NULL "
            + "WHERE upload_id=? AND fence=? AND status='MERGING'", id, fence); }
    catch (RuntimeException unavailable) { failure.addSuppressed(unavailable); }
    throw failure;
}
```
- **投稿归属防冒用（L85-88）**：[VideoServiceImpl.submit()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L96) 强制调 `uploads.requireCompleted(owner, fileUrl)`，防止恶意用户把别人的成品 `file_url` 填进自己的投稿请求。
- **周期清理（L89-98）**：`@Scheduled(fixedDelay=60000)` 扫描已过期超过 30 分钟（晚于 15 分钟预签名与 5 分钟租约）且无活跃租约的会话，每次 `LIMIT 3` 走 `ix_upload_cleanup` 索引，调 `UploadObjects.clean(id, fileUrl)` 保留正式 `retainedPath` 并删除所有临时分片与废弃围栏号对象；超过 1 天还可再次扫描清理迟到的残余对象。
- **表结构与约束设计精解（[business-schema.sql:L135-152](../../EchoFrame/deploy/site/business-schema.sql#L135-L152)）**：
  - `upload_id CHAR(36) ascii_bin` 与 `file_hash CHAR(32) ascii_bin`：显式用单字节 ASCII 排序规则而非 `utf8mb4`，索引空间缩小为 1/4；
  - `lease_until / expires_at / cleaned_at DATETIME(6)`：微秒级 UTC 时间统一由数据库 `UTC_TIMESTAMP(6)` 产生，规避多台应用服务器本地时钟漂移导致的租约提前/延后判断误差；
  - `ix_upload_owner(owner_id, file_hash, created_at)` 加速断点续传查找；`ix_upload_cleanup(expires_at, cleaned_at)` 让 60 秒清理任务避免全表扫描；两条 `CHECK` 约束兜底合法状态域和 3GB 上限。

### 6.3.4 `MediaController` & `MediaThumbnails`：安全媒资代理、Range 解析与防击穿缩略图 `★★`
1. **保持纯 HTTP 错误语义（[MediaController.java:L42-49](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L42-L49)）**：局部 `@ExceptionHandler` 将异常转为纯 HTTP 状态码（`404`/`400` + `Cache-Control: no-store`）而非全局业务 JSON 包装，符合 `<video>`/`<img>` 标签规范。
2. **防路径穿越与未发布对象枚举（L78-88, L129-133）**：正则严格白名单校验文件名格式，并回查数据库确认已注册/已发布（`video` 必须 `is_delete=0 AND status=2`）。
3. **HTTP `Range` 字节区间解析与 `206/416` 流式输出骨架（[MediaController.java:L142-191](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L142-L191)）**：
   ```java
   // MediaController.java:142-186
   long size = stat.size(), start = 0, end = Math.max(0, size - 1);
   boolean partial = range != null && !range.isBlank();
   if (partial) {
       var matcher = BYTE_RANGE.matcher(range.trim()); // 匹配 "bytes=(\d*)-(\d*)"
       if (!matcher.matches() || size == 0) return rangeNotSatisfiable(size); // 416 + Content-Range: bytes */size
       String first = matcher.group(1), last = matcher.group(2);
       if (first.isEmpty()) { // 后缀范围：bytes=-500
           long suffixLength = Long.parseLong(last);
           if (suffixLength <= 0) return rangeNotSatisfiable(size);
           start = Math.max(0, size - suffixLength);
       } else {               // 区间范围：bytes=start-end 或 bytes=start-
           start = Long.parseLong(first);
           if (!last.isEmpty()) end = Long.parseLong(last);
       }
       if (start >= size || end < start) return rangeNotSatisfiable(size); // 越界或倒挂返回 416
       end = Math.min(end, size - 1); // RFC 9110：end 超出末尾时自动截断至 size - 1
   }
   long contentLength = end - start + 1;
   GetObjectArgs.Builder req = GetObjectArgs.builder().bucket(bucketName).object(objectName);
   if (partial) req.offset(start).length(contentLength);
   StreamingResponseBody body = output -> {
       try (GetObjectResponse input = minioClient.getObject(req.build())) {
           input.transferTo(output); // 边读边发，JVM 堆内存占用恒定极低
       }
   };
   // 返回 206 Partial Content (带 Content-Range & Accept-Ranges: bytes) 或 200 OK
   ```
4. **WebP 缩略图工程亮点（[MediaThumbnails.java:L16-90](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L16-L90)）**：
   ```java
   // MediaThumbnails.java:29-54 Singleflight 去重 + Semaphore 限流 + 有界 16MiB LRU 缓存
   public byte[] get(String revision, int width, long sourceBytes, Source source) {
       if (!WIDTHS.contains(width) || sourceBytes < 1 || sourceBytes > MAX_SOURCE_BYTES) return null;
       String key = revision + ":webp-v1:" + width; // revision 含 bucket/obj:etag:size，换图自动失效
       synchronized (cache) { byte[] hit = cache.get(key); if (hit != null) return hit; }
       if (pending.size() >= 64) return null;       // 队列上限保护，超载直接降级返回原图
       var future = new CompletableFuture<byte[]>();
       var existing = pending.putIfAbsent(key, future);
       if (existing != null) return existing.get(12, TimeUnit.SECONDS); // Singleflight：合并同图并发转码！
       // 未命中时申请 Semaphore(2) 限制最多 2 个 ffmpeg 子进程 -> 转码成功写入 16MiB LRU -> finally 通知等待者
   }
   ```
   - **安全防护（L77-86）**：校验原图 ≤ 16MiB、像素数 ≤ 16,777,216（防图片解压炸弹），`ffmpeg` 显式限制 `-protocol_whitelist file,pipe` 与 8 秒强杀超时；任意失败返回 `null`，由 `MediaController` 平滑降级输出原图，不影响原封面展示。

---

## 6.4 源码审计与 EF-4 故障推演矩阵 `★★★`

### 源码真实边界审计（区分源码事实 vs 演进建议）
1. **`UploadObjects.progress()`（L35）分片序号正则上限**：`tail.matches("[0-9]{1,3}")` 最多匹配 0~999 片（当前 3GB / 5MiB = 615 片够用；若未来调大上传上限超过 ~4.88GB，需同步放宽正则与 `CHECK` 约束）。
2. **`MediaController.video()`（L131-132, L147）查询与协议边界**：回查 `video` 表使用 `like(Video::getFileUrl, objectPath)`（`%...%` 无法走索引前缀），且单段正则 `BYTE_RANGE` 不支持 RFC 9110 多段 `multipart/byteranges`（遇多段 Range 返回 `416`）。生产高并发视频播放通常会进一步下沉为 **CDN + 短期防盗链签名** 或 Nginx `X-Accel-Redirect`，减轻业务 Java 服务流式转发带宽压力。

### EF-4 核心故障推演矩阵
| 故障场景 | 触发位置与代码反应 | 客户端可见现象 | DB 与 MinIO 持久状态 | 重试动作与残留风险 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 僵尸合并者卡顿超时（`fence=1` vs `fence=2`）** | 见图 2：线程 B 抢占 `fence=2` 并 `COMPLETE`；线程 A 写 `_1.mp4` 后在短事务 2 L71 被拒 | 线程 B 拿到 `_2.mp4` URL；线程 A 收到“合并状态已变化，请重试” | DB 权威成品为 `_2.mp4`；MinIO 暂存孤儿 `_1.mp4` | 定时任务 `clean()` 保留 `retainedPath(_2.mp4)` 并删除 `_1.mp4` 与全部分片。 |
| **2. 上传到第 100 片时网络中断** | 前端重新调用 `POST /file/uploads` 传同 `fileHash/size/type` | 秒级复用原 `uploadId`，调 `/progress` 得知前 100 片已就绪 | MinIO 保留已传分片，DB 复用原会话 | 前端仅拉取 100~N 的签名继续传（断点续传）；不完整或大小不对的分片会被 `/progress` 过滤掉重传。 |
| **3. 恶意客户端拿 5MiB 签名上传 500MB 数据** | `PostPolicy` 锁死 `content-length-range=[size, size]` | MinIO 直接返回 HTTP 400 拒绝写入 | MinIO 不落盘超长垃圾对象 | 在存储接入层即阻断攻击，业务服务器零带宽损耗。 |
| **4. 合并短事务 2 提交成功，但响应丢包未到达客户端** | DB 已 `COMMIT` `status='COMPLETE'` | 客户端请求超时，自动重试 `POST /merge` | DB 已为 `COMPLETE` 且 `file` 表已落库 | 重试进入短事务 1 L59：`if("COMPLETE") return saved`，直接幂等返回已有 `file_url`，不重复合并。 |
| **5. 合并失败且 `catch` 回退 DB 也恰好抖动失败** | L80 `UPDATE ... SET status='UPLOADING'` 抛出异常被 `addSuppressed` | 客户端收到失败响应 | `upload_session` 暂时停留在 `MERGING`，但 `lease_until` 有 5 分钟上限 | 无需人工介入：5 分钟后租约过期，下次 `merge()` 满足 `lease_until < UTC_TIMESTAMP(6)` 自动抢占新围栏恢复合并。 |
| **6. 恶意用户拿别人已上传的 `file_url` 提交投稿** | `VideoServiceImpl.submit()` L96 调 `uploads.requireCompleted(owner, fileUrl)` | 返回 `NO_AUTH_ERROR`（“只能发布自己已完成的上传”） | 不生成视频记录 | 以 `upload_session(owner_id, file_url, status='COMPLETE')` 强制校验所有权。 |

---

## 6.5 扩展边界速览（了解设计思想，达 L2 即可） `★`

1. **`agentbridge/`：独立 Agent 服务的安全边界**  
   - `agent/`（`:8201`）是独立 Spring Boot 进程，不直连业务 MySQL，所有读写经由 `agentbridge/` 下的 `/api/internal/agent/**` HTTP 端点（默认 `agent.bridge.enabled=false` 关闭；支持单独打包只读桥接服务运行在 `:8202`）。
   - **两套鉴权体系**：用户侧查询与人工确认发布（[AgentBridgeController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeController.java#L12-L58)、[CreatorPublicationController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/CreatorPublicationController.java#L11-L26)）透传用户 JWT，由 [BusinessAuthentication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/BusinessAuthentication.java#L19-L36) 做常量时间 Redis 在线态比对 + 库内用户状态校验；后台向量作业（[FeedbackVectorWorkController.java:L17-33](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/FeedbackVectorWorkController.java#L17-L33)）跳过 `JWTInterceptor`，在 Controller 内用 `MessageDigest.isEqual` 校验独立服务 Token。
2. **`CommentWatch`：基于 MySQL 8 `FOR UPDATE SKIP LOCKED` 的无阻塞任务队列**  
   - 创作者可为公开视频开启 72 小时评论值守（`comment_watch_plan` / `comment_watch_item`）。后台轮询消费待分析/待发送任务时，在 [CommentWatch.java:L166, L240](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatch.java#L166) 使用 **`FOR UPDATE SKIP LOCKED`**——多实例并发抢任务时自动跳过已被其他事务加锁的行，无需额外 Redis 分布式锁，并借助 `comment_watch_item.reply_id UNIQUE` 保证回复幂等。

---

## 6.6 全书总复习：EchoFrame 核心源码 ↔ 大厂后端八股总映射表 `★★★`

| 八股大类 | 高频面试考点 | EchoFrame 真实源码锚点（面试直接举例） |
| :--- | :--- | :--- |
| **Java / JUC** | 线程池参数与拒绝策略、有界队列、`synchronized` + `wait/notifyAll`、`volatile` 双检锁、`Semaphore` / Singleflight | `NettyService`（四组线程池 + `ArrayBlockingQueue(1024)`）、`BulletWriteScheduler`（手写按视频公平攒批调度器）、`BulletIngestionService`（`volatile timestampType` 双检锁）、`MediaThumbnails`（`pending` Singleflight + `Semaphore(2)`） |
| **Spring** | IOC 循环依赖、AOP 事务生效与 `rollbackFor`、编程式事务与事务同步回调、局部异常处理 | `VideoLookup` + ArchUnit 禁止循环依赖；`VideoServiceImpl.tripleAction`（`rollbackFor=Exception.class`）；`CreatorWorkspace`（`TransactionSynchronization.afterCommit` 删缓存）；`UploadSessions`（`TransactionTemplate` 5s 短事务）；指出 `UserServiceImpl.register` `@Transactional` 包 `synchronized` 陷阱 |
| **计网 / OS / Netty** | `epoll`、主从 Reactor、Pipeline、`TCP_NODELAY`、心跳、ByteBuf 引用计数零拷贝、背压水位、HTTP 206/416 Range | `NettyService`（四组线程池、60s Idle、TrafficShaping）、`RoomBatchBroadcaster`（EventLoop 分片独占写、`retainedDuplicate()` + `voidPromise()`、`isWritable()` 慢连接计数）、`MediaController`（HTTP `206` / `416` 流式拖动） |
| **MySQL / InnoDB** | B+ 树联合索引最左匹配、游标深分页优化、MVCC、RC vs RR 间隙锁、排序行锁降死锁概率、`SKIP LOCKED` | `business-schema.sql`（动静拆表、`idx_bullet_video_playback`、三连唯一索引）；`BulletWindows`（`LIMIT 501` Keyset 游标分页）；`BulletIngestionService`（显式 `READ_COMMITTED` + `TreeSet` 排序 `FOR UPDATE`）；`VideoServiceImpl`（`WHERE coin_count > 0` 原子扣币）；`CommentWatch`（`FOR UPDATE SKIP LOCKED`） |
| **RocketMQ** | 异步确认 `SEND_OK`、推拉模式批量消费、部分失败 `sendMessageBack`、毒丸隔离、消费幂等边界 | `RocketMQProducer`（3s 超时 + 4s `orTimeout`）；`RocketMQConsumer`（批拉 50 + 失败个体 `sendMessageBack` 后再 `CONSUME_SUCCESS`）；`BulletWriteScheduler`（毒丸逐条降级）；`BulletIngestionService` + `DeletedBullets`（SHA-256 墓碑防复活，区分同消息重投与客户端重试） |
| **Redis & ES & Canal** | 缓存穿透/击穿/雪崩、4 种缓存一致性对比、Binlog ROW 订阅、NRT 延迟兜底、Lua 原子性 | `BitMapBloomUtil`（防穿透及分布式演进）；`VideoServiceImpl`（热点分级 + `sourceVersion`）；`BulletWindows`（双校验 `bullet_revision` + 仅缓首页）；`CanalClient`（批内统计合并 + 顺序屏障 + 审计 ES 吞异常与 Redis Lua 改进）；`SearchController`（回查 MySQL 过滤） |
| **分布式与安全** | Fencing Token 租约围栏、PBKDF2 60 万次 + 常量时间比对 + CAS 密码升级、Presigned POST 安全、IDOR 防越权 | `UploadSessions` + `UploadObjects`（`fence + lease_until` + `upload_{id}_{fence}` + `matchETag` + Presigned POST）；`PasswordHashes` + `UserServiceImpl`（CAS 无感升级）；`CurrentUser`（防越权） |

---

## 6.7 面试 60 秒口述稿

> **场景：面试官问“大文件分片上传和视频拖动播放是怎么设计的，合并时如何避免长事务和并发覆盖？”**
>
> “EchoFrame 支持最大 3GB、5MiB 分片的视频上传，全流程拆成四个关键设计。  
> 第一，为了不把大文件带宽和内存压在业务服务器上，客户端直传 MinIO；签发凭据时特意选用 **Presigned POST Policy** 而不是 Presigned PUT，因为 S3 的 PUT 签名不强制校验 `Content-Length`，而 POST Policy 能由 MinIO 强制锁死精确的 `key` 和字节长度范围，防止恶意上传超长脏数据；同时按 `(owner, file_hash, size, type)` 复用未过期会话并核对已传分片大小，实现断点续传。  
> 第二，合并阶段为了避免耗时的 MinIO `composeObject` 拖垮数据库连接池，我们把合并拆成了**两段 5 秒 `TransactionTemplate` 短事务**，把对象校验（含 3 分钟截止线和 `matchETag` 防篡改）与服务端合并全部放到事务外。  
> 第三，为了防止租约过期后旧合并者苏醒覆盖新成品，引入了 **Fencing Token 租约围栏**：短事务 1 递增 `fence` 并签 5 分钟租约，合并目标命名为 `upload_{id}_{fence}.{ext}` 让不同合并者在存储层物理隔离，短事务 2 持行锁校验 `status='MERGING'`、`fence` 一致且租约未过期才写入 `file` 表置为 `COMPLETE`，废弃的围栏号对象和临时分片由定时清理任务保留正式 `file_url` 后统一回收。  
> 第四，播放侧 `MediaController` 校验对象归属已发布视频后，解析 `Range` 请求头，通过 MinIO `offset/length` 和 Spring `StreamingResponseBody` 流式返回 `206 Partial Content` 或 `416`，低内存支持进度条秒级拖动。”

---

## 6.8 不能过度承诺的边界

1. **不要宣称“支持任意超大文件和完整 RFC 9110 多段 Range”**：当前源码上限为 3GB（`UploadPolicy.MAX_BYTES` + `CHECK` 约束），且 `progress()` 正则 `[0-9]{1,3}` 最多支持 0~999 片；`MediaController` 仅支持单字节区间 `bytes=start-end` / `bytes=start-` / `bytes=-suffix`，遇到多段 `multipart/byteranges` 会返回 `416`。
2. **不要宣称“视频播放流量完全绕过业务服务器”**：分片**上传**确实由浏览器直连 MinIO 绕过了业务服务器，但当前**播放**请求经由 `MediaController` 鉴权并流式代理 MinIO 字节流（目的是校验视频已发布状态并隐藏内网 MinIO）；高并发生产环境下通常需进一步演进为 CDN 回源 + 防盗链签名。
3. **不要省略清理延迟与存储冗余代价**：租约围栏靠不同 `fence` 命名换取存储层不互相覆盖，其代价是异常抢占期间会在 MinIO 产生临时孤儿对象，依赖 60 秒周期的 `clean()` 在会话过期 30 分钟后异步回收。

---

## 6.9 EF-4 分层验收题（先脱稿作答，再展开核对）

1. **[L2 流程追踪]**：一个 1.5GB 的 MP4 文件从点击上传到合并完成，依次调用了 `FileController` / `UploadSessions` / `UploadObjects` 的哪几个方法？哪几步访问 MySQL，哪几步直连 MinIO？
2. **[L3 安全与协议]**：
   - ① 为什么选 MinIO **Presigned POST** 而不是 **Presigned PUT**？合并时为什么还要传 `matchETag(stat.etag())`？
   - ② 浏览器拖动视频进度条时发送了什么 HTTP 请求头？服务端如何区分返回 `200`、`206` 与 `416`？如何避免把 1.5GB 视频读进 JVM 堆内存？
3. **[L4 故障推演]**：如果合并者 A 拿到 `fence=1`（租约 5 分钟）后因网络抖动卡了 6 分钟，第 5 分半时合并者 B 抢到 `fence=2` 并成功 `COMPLETE`，请逐阶段推演第 6 分钟线程 A 苏醒后对 MinIO 对象和 MySQL `upload_session` 表分别会产生什么结果？如果短事务 2 已提交成功但返回给浏览器时网络断了，浏览器重试 `merge()` 会怎样？

<details>
<summary>点击展开参考答案</summary>

1. **L2 参考要点**：
   - ① `POST /file/uploads` → `UploadSessions.start()`：访问 MySQL（锁 `user` 行、查复用或插入 `upload_session`，`status='UPLOADING'`）。
   - ②（可选断点续传）`GET /file/uploads/{id}/progress` → `UploadSessions.progress()` → `UploadObjects.progress()`：先查 MySQL 校验归属，再调 MinIO `listObjects` 核对已传分片大小。
   - ③ `GET /file/uploads/{id}/urls` → `UploadSessions.urls()` → `UploadObjects.sign()`：查 MySQL 校验状态为 `UPLOADING`，本地计算 MinIO `PostPolicy` 签名（窗口 ≤ 32）；随后**浏览器直接 POST 分片到 MinIO**（不经过业务服务器）。
   - ④ `POST /file/uploads/{id}/merge` → `UploadSessions.merge()`：短事务 1 写 MySQL 抢租约 → 事务外 `UploadObjects.compose()` 调 MinIO `statObject` + `composeObject` → 短事务 2 写 MySQL `file` 表并更新 `upload_session` 为 `COMPLETE`。
2. **L3 参考要点**：
   - ① S3 协议中 `Presigned PUT` 不强制把 `Content-Length` 锁进签名头，恶意客户端可能上传远超分片限制的数据；`Presigned POST` 通过 `PostPolicy` 在 MinIO 服务端强校验 `key` 与 `content-length-range=[size,size]`。合并时传 `matchETag(stat.etag())` 是为了防 TOCTOU 竞态：确保从 `statObject` 核对大小之后到 `composeObject` 真正执行之间，该分片没有被客户端重新上传覆盖篡改。
   - ② 浏览器发送 `Range: bytes=start-end`（或 `start-`、`-suffix`）。未带 `Range` 返回 `200 OK`；带合法 `Range` 调 MinIO `GetObjectArgs.offset(start).length(contentLength)` 返回 **`206 Partial Content`** + `Accept-Ranges: bytes` + `Content-Range: bytes start-end/size`；语法非法、`size==0`、`start>=size` 或 `end<start` 返回 **`416 Range Not Satisfiable`** + `Content-Range: bytes */size`。借助 Spring `StreamingResponseBody` + `input.transferTo(output)` 边读边刷给客户端，避免整文件进入堆内存。
3. **L4 参考要点**：
   - **线程 A 苏醒后**：① **MinIO 层**：线程 A 合并输出的目标对象是 `upload_{id}_1.mp4`，而线程 B 正式成品是 `upload_{id}_2.mp4`，因对象名带 `fence`，**物理隔离不会覆盖正式成品**，只是多出一个孤儿文件 `_1.mp4`。② **MySQL 层**：线程 A 进入短事务 2 `FOR UPDATE` 发现 `status` 已是 `COMPLETE` 且 `fence=2 != 1`，在 L71 抛 `BusinessException` 拒绝提交；进入 `catch` L80 执行 `UPDATE upload_session SET status='UPLOADING', lease_until=NULL WHERE upload_id=? AND fence=1 AND status='MERGING'`，因条件不满足影响 **0 行**，不会破坏 `COMPLETE` 状态。③ **事后清理**：周期任务 `clean()` 调 `UploadObjects.clean(id, retainedUrl)` 保留 `_2.mp4`，自动删除分片和孤儿 `_1.mp4`。
   - **短事务 2 提交后响应丢失**：浏览器重试 `POST /merge` 进入短事务 1（L59），发现 `status` 已是 `COMPLETE`，直接幂等返回 `row.get("file_url")`，不会再次触发 `composeObject`。

</details>
