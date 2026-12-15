# 第 5 篇（EF-3 · ★★★ P0）：基于 Canal Binlog 的异构数据最终一致（Redis + ES）

> **对应简历靶子**：EF-3 —— 异构数据最终一致（P0 核心，目标等级 **L4**）  
> **源码基线**：`EchoFrame` 远程基线 `c278e7e`（代码树 `694bf26`）  
> **为什么必考？** “MySQL、Redis、Elasticsearch 三者之间如何保持数据一致性”是字节/阿里/美团/腾讯 Java 后端一面出现频率最高的系统设计题之一。本篇从 Canal、Redis、ES 三大底层中间件原理讲起，结合最新源码逐段拆解 `CanalClient` 的**批次内统计合并与删除顺序屏障**、搜索回查兜底以及 **4 处真实源码审计与生产级改造方案**。  
> **必看核心源码（共 6 个文件）**：  
> - [CanalConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L44-L61)  
> - [CanalClient.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L46-L470)  
> - [SearchController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L57-L126) & [VideoLookup.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/VideoLookup.java#L35-L40)  
> - [VideoEs.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/VideoEs.java#L13-L89) & [FullSyncVideoToEs.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToEs.java#L27-L54)

---

## 5.1 底层中间件从 0 讲起：Canal、Redis 一致性与 Elasticsearch `★★★`

### 5.1.1 Canal 与 MySQL Binlog 底层机制
当业务向 MySQL 写入数据时，MySQL Server 层会记录 **Binlog**（归档日志，通过两阶段提交 2PC 与 InnoDB Redo Log 保持提交一致）。Binlog 有三种格式：
- **STATEMENT**：只记原始 SQL 文本（如 `UPDATE video_stats SET view_count = view_count + 1`、`NOW()`）。体积小，但下游无法直接知道变更后的精确数值，也不确定 `UUID()`/`NOW()` 结果。
- **MIXED**：普通语句用 STATEMENT，含不确定函数时自动切 ROW。
- **ROW（Canal CDC 必需模式）**：明确记录**每一行修改前（Before Image）与修改后（After Image）的全部列值**。虽然日志量更大，但下游拿到的永远是**已提交事务的确定行快照**，天然适合做缓存刷新与 ES 索引构建。

**Canal 1.1.7 的三步工作流**：
1. **伪装从库拉流**：Canal Server 配置独立的 `slaveId`，向 MySQL Master 发送标准主从复制 `dump` 协议。
2. **协议解析与位点记录**：MySQL Master 推送二进制 Binlog，Canal Server 解析成结构化的 Protobuf `CanalEntry.Entry` / `RowChange` 并在服务端维护消费位点（`logfileName + logfileOffset`）。
3. **Client 拉取-确认闭环**：业务进程内的 `CanalClient` 调用 `getWithoutAck(batchSize)` 拉取一批事件 → 执行同步逻辑 → 全部成功后调用 `ack(batchId)` 推进位点；若中途失败或崩溃，调用 `rollback(batchId)` 或重启时调用无参 `rollback()` 退回上一个已确认位点重新投递（即**至少一次 At-Least-Once 投递语义**）。

### 5.1.2 Redis 四种缓存一致性方案并发交错对比
面试官常让你逐一拆解 MySQL 与 Redis/ES 同步的 4 种经典方案，核心在于能不能用**并发交错时间线**讲出脏数据是如何产生的：

| 方案 | 典型执行顺序 | 为什么会出现脏数据？（并发交错证明） | 工程取舍与 EchoFrame 落地位置 |
| :--- | :--- | :--- | :--- |
| **1. 业务代码双写** | `UPDATE DB` → `SET Redis` / `save ES` | **并发乱序覆盖**：线程 A 改标题为 `V1` 先提交 DB，线程 B 改标题为 `V2` 后提交 DB；若 B 先写完 Redis/ES，A 因 GC 停顿后写完 Redis/ES，结果 DB 是 `V2`，缓存/ES 长期停留在旧值 `V1`；且 DB 提交后进程宕机会丢同步。 | 耦合高、难保序，不推荐作为核心异构同步主方案。 |
| **2. 先删缓存再改 DB** | `DEL Redis` → `UPDATE DB` | **读并发回填旧值**：线程 A 刚删完缓存尚未提交 DB，线程 B 读缓存未命中 → 查 DB 拿到**旧值**并写回 Redis → 线程 A 提交新值 → 缓存长期停留在旧值直到过期。 | 仅适合极低写并发场景；“延迟双删”虽能缓解，但休眠时长难精确估计且增加接口 RT。 |
| **3. 先改 DB 再删缓存（Cache-Aside）** | `UPDATE DB` → 事务 `afterCommit` `DEL Redis` | 仅在“读线程 A 未命中查到旧值 → 写线程 B 完整改完 DB 并删缓存 → 线程 A 才把旧值写回 Redis”这一极窄时间窗下才可能脏写（要求写库全流程比一次缓存回填还快）。痛点是删缓存失败需补偿，且无法增量同步 ES。 | **EchoFrame 强敏感改稿主方案**：[CreatorWorkspace.java:L40-50, L120-127](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L40-L50) 用 `afterCommit` 删缓存 + 强制单调递增 `update_time`（`sourceVersion`）兜底。 |
| **4. Canal 订阅 Binlog（CDC）** | 业务只写 DB → Canal 按提交序消费 ROW Binlog 刷新 Redis/ES | 业务与下游存储解耦；只读已提交事务；按 Binlog 物理提交顺序消费，消除多线程乱序写；失败可 `rollback` 重放。**代价**：存在毫秒~秒级最终一致延迟，引入 Canal 运维复杂度。 | **EchoFrame 统计刷新与搜索同步主方案**：`CanalClient` 异步维护 Redis 热点 6 项统计、ES 索引与 Agent 向量预热队列。 |

> [!IMPORTANT]
> **EchoFrame 的“分级一致性组合拳”**：  
> - **强敏感变更（改标题、下架、删除视频）**：业务事务提交后由 `CreatorWorkspace` 的 `afterCommit` 主动删 Redis 缓存，配合单调递增 `update_time`（`sourceVersion`）做读时校验；  
> - **高频弱敏感计数（播放/弹幕/点赞/投币/收藏/评论）与全文搜索索引**：交由 `CanalClient` 订阅 Binlog 批量合并后异步刷新，业务写路径免受 ES/Redis 同步抖动拖累。

### 5.1.3 Elasticsearch 倒排索引、IK 分词与近实时（NRT）原理
1. **为什么不用 MySQL `LIKE '%关键词%'`？**  
   InnoDB B+ 树遵循最左前缀匹配，`%` 开头的模糊查询无法走索引树定位，只能退化为全表扫描；而 Elasticsearch 底层基于 Lucene，写入文档时对文本分词，构建 **`Term Dictionary（词典，通过 FST 压缩驻留内存）→ Posting List（倒排列表：DocID + 词频 TF + 词位置）`** 的倒排索引，并按 **BM25 算法**计算词频、逆文档频率（IDF）与字段长度归一化得分，实现毫秒级全文匹配。
2. **IK 分词器（明确区分源码事实 vs 工程建议）**：
   - `ik_smart`（最粗粒度切分，如“后端并发面试”→ `后端 / 并发 / 面试`）；
   - `ik_max_word`（最细粒度穷尽切分，增加更多组合词提升召回）。
   - **源码事实**：打开 [VideoEs.java:L67](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/VideoEs.java#L67) 与 [UserEs.java:L45](../../EchoFrame/src/main/java/com/orangecode/tianmu/model/es/UserEs.java#L45)，可以看到 `title` 与 `nickname` 当前均配置为 `@Field(type = FieldType.Text, analyzer = "ik_smart", searchAnalyzer = "ik_smart")`。
   - **工程优化建议**：在以高召回为主的社区搜索场景，通常建议将索引期 `analyzer` 调整为 `ik_max_word`、查询期 `searchAnalyzer` 保留 `ik_smart`，以略微增加索引存储换取更高的中文长词召回率。
3. **近实时（Near Real-Time, NRT）延迟的物理根源**：
   - 新写入的文档先进入内存 **Indexing Buffer**（同时追加写 **Translog** 防宕机丢数据），此时**尚不可被搜索**；
   - 默认每隔 **1 秒**执行一次 **`refresh`**，将 Buffer 生成新的不可变 Lucene **Segment** 放入 OS Page Cache，此后才对外可搜；后台再定期 `flush` 做 `fsync` 落盘并截断 Translog。
   - 因此，经由 `MySQL → Binlog → Canal → ES Buffer → 1s refresh` 的链路天然存在短暂最终一致滞后——这正是 `SearchController` 必须回查 MySQL 过滤状态的原因。

---

## 5.2 全链路架构图与核心并发竞态时序图 `★★★`

### 图 1：MySQL → Canal → Redis / ES / Agent 预热 → 搜索回查全链路

```mermaid
flowchart TB
    subgraph WriteSide["1. 业务写路径 (MySQL 8 InnoDB)"]
        BizWrite["投稿 / 改稿 / 删稿 / 三连 / 弹幕落库\n仅写 MySQL (权威源)"]
        AfterCommit["CreatorWorkspace.afterCommit()\n强敏感变更主动 DEL videoDetails:{id}"]
        MySQL[("MySQL 8\n开启 Binlog ROW 模式")]
    end

    subgraph CanalPipeline["2. Canal CDC 订阅与批次处理"]
        CanalSrv["Canal Server 1.1.7\n伪装 Slave 拉取 ROW Binlog"]
        Loop["CanalClient.process() (L64-135)\ngetWithoutAck(1000) · 空批休眠5s · 30s心跳ack(-1)"]
        Filter["表过滤 MONITOR_TABLES (L56)\nuser / video / video_stats / user_stats / bullet / comment"]
        Barrier{"L212 顺序屏障：\n是 video 表事件 或\nvideo_stats 非 UPDATE？"}
        Coalesce["L219-222 批内统计合并\nlatestStats.put(schema:videoId, afterCols)"]
        FlushStats["L243 flushStats()\n批末或遇屏障统一刷新"]
        AckOrRb{"handleMessage 全部成功？"}
    end

    subgraph Downstream["3. 下游视图与检索回查"]
        VecWork["FeedbackVectorWork.changed(videoId)\nACK 前写 Agent 向量预热队列"]
        ES[("Elasticsearch\nvideo / user 索引")]
        Redis[("Redis 7\nvideoDetails:{id} 热点 Hash")]
        Search["SearchController.searchVideo() (L92-111)\nES 召回 candidates -> VideoLookup.publishedIds() 回查 MySQL"]
    end

    BizWrite --> MySQL
    BizWrite -.->|"仅编辑/上下架/删除"| AfterCommit
    AfterCommit -.->|"DEL"| Redis
    MySQL -.->|"Binlog ROW 流"| CanalSrv
    CanalSrv -->|"TCP 拉取"| Loop
    Loop --> Filter
    Filter --> Barrier
    Barrier -- "是 (先冲刷旧统计保序)" --> FlushStats
    Barrier -- "否" --> Coalesce
    Coalesce -.->|"video_stats UPDATE 暂存合并"| FlushStats
    FlushStats -->|"updateVideoToEs + updateVideoToRedis"| ES
    FlushStats --> Redis
    Filter -->|"bullet/comment/video 事件"| VecWork
    Filter -->|"普通 INSERT/UPDATE/DELETE"| ES
    FlushStats --> AckOrRb
    AckOrRb -- "是" --> Ack["canalConnector.ack(batchId)"]
    AckOrRb -- "否 (抛出异常)" --> Rb["safeRollback(batchId)\n指数退避重试"]
    ES --> Search
    MySQL -->|"IN 查 is_delete=0 AND status=2"| Search
```

### 图 2：`updateVideoToRedis` 非原子读改写与 `afterCommit` 删缓存竞态时序

```mermaid
sequenceDiagram
    participant C as CanalClient 线程
    participant R as Redis (videoDetails:100)
    participant W as CreatorWorkspace 事务线程
    participant DB as MySQL (video 表)
    participant U as 观众 videoDetail() 读请求

    Note over R: 初始状态：title="旧标题", sourceVersion=T1, viewCount=500
    C->>R: 1. hasKey("videoDetails:100") -> true (L361)
    C->>R: 2. HGETALL entries() -> 读出含 "旧标题" 与 T1 的整张 Map (L362)
    W->>DB: 3. UPDATE video SET title="新标题", update_time=T2 (T2>=T1+1ms) 并 COMMIT
    W->>R: 4. afterCommit() 执行 DEL videoDetails:100 (成功删除缓存)
    C->>C: 5. 内存中修改 Map 的 6 项统计字段 (viewCount=501)，但 Map 里仍带着旧标题和 T1
    C->>R: 6. putAll(key, videoDetails) + expire(3天) -> 已删除的旧标题缓存被复活！(L375-376)
    U->>DB: 7. 查 video 拿到最新 update_time=T2
    U->>R: 8. 校验 Hash.sourceVersion(T1) != T2 -> 缓存失效回源查库并覆写新缓存
    Note over C,R: 改进方案：将步骤 1/2/5/6 替换为单条原子 Redis Lua 脚本\n仅在 EXISTS==1 时 HSET 6 个统计字段，不读回旧标题也不复活已删 Key
```

---

## 5.3 核心源码逐段精读与代码骨架 `★★★`

### 5.3.1 启动位点回滚与拉取主循环（[CanalConfig.java:L44-61](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L44-L61)、[CanalClient.java:L46-183](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L46-L183)）

先看连接初始化（`CanalConfig.java:L51-60`）：
```java
CanalConnector connector = CanalConnectors.newSingleConnector(
        new InetSocketAddress(canalHost, canalPort), destination, username, password);
connector.connect();
connector.subscribe(filter); // application.yml 默认 ".*\\..*"
connector.rollback();        // 关键：回退上次进程崩溃前已 getWithoutAck 但未 ack 的位点
return connector;
```
- **为什么要调启动 `rollback()`？** 若上次服务处理到批次 `batchId=42` 一半时被 `kill -9` 或断电，Canal Server 侧该批次仍处于未确认状态；重启后显式 `rollback()` 确保从最后一次已确认位点重新拉取，避免跳过崩溃前未处理完的变更。

再看后台拉取主循环核心骨架（`CanalClient.java:L64-135`）：
```java
private void process() {
    int batchSize = 1000, retryTimes = 0;
    long retryDelay = INITIAL_RETRY_DELAY; // 1000ms
    long lastActiveTime = System.currentTimeMillis();
    while (true) {
        try {
            if (!canalConnector.checkValid()) { reconnectCanal(); /* 重置计数 */ }
            if (System.currentTimeMillis() - lastActiveTime > HEARTBEAT_INTERVAL) { // 30s
                sendHeartbeat(); // L144: canalConnector.ack(-1) 空ACK心跳保活
                lastActiveTime = System.currentTimeMillis();
                continue;
            }
            Message message = canalConnector.getWithoutAck(batchSize);
            long batchId = message.getId();
            if (batchId == -1 || message.getEntries().isEmpty()) {
                Thread.sleep(IDLE_CHECK_INTERVAL); // 无数据时休眠 5s 降 CPU 空转
                continue;
            }
            lastActiveTime = System.currentTimeMillis();
            try {
                handleMessage(message.getEntries());
                canalConnector.ack(batchId); // 仅全批处理完成后才提交位点
                retryTimes = 0; retryDelay = INITIAL_RETRY_DELAY;
            } catch (Exception e) {
                safeRollback(batchId); // L172: rollback(batchId)，失败则断开连接触发重连
                throw e;
            }
        } catch (Exception e) {
            // 指数退避：retryDelay 每次翻倍（2s -> 4s -> 8s -> 16s -> 32s，上限 60s）
            // 连续失败 5 次后重置 retryTimes=0 并休眠 60s 再试
        }
    }
}
```

---

### 5.3.2 源码精华：批次内统计合并 + 删除顺序屏障（[CanalClient.java:L186-246](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L186-L246)） `★★★`

这是 `CanalClient` 中工程含金量最高的一段代码：

```java
// CanalClient.java:186-246
private void handleMessage(List<CanalEntry.Entry> entries) {
    // 按 "schemaName:videoId" 缓存本批次内每个视频最新一条 video_stats 更新
    Map<String, List<CanalEntry.Column>> latestStats = new LinkedHashMap<>();

    for (CanalEntry.Entry entry : entries) {
        if (entry.getEntryType() == TRANSACTIONBEGIN || entry.getEntryType() == TRANSACTIONEND) continue;
        CanalEntry.RowChange rowChange = CanalEntry.RowChange.parseFrom(entry.getStoreValue());
        String tableName = entry.getHeader().getTableName();
        if (!MONITOR_TABLES.contains(tableName)) continue; // 监听 6 表：user/video/video_stats/user_stats/bullet/comment

        CanalEntry.EventType eventType = rowChange.getEventType();
        String schemaName = entry.getHeader().getSchemaName();

        // ★★★ 顺序屏障（Ordered Barrier, L212-213）：
        // 遇到 video 表任意事件，或 video_stats 的非 UPDATE 事件（如 INSERT/DELETE），
        // 必须先把前面攒在 latestStats 里的统计更新冲刷下去，保持因果顺序！
        if (tableName.equals("video") || (tableName.equals("video_stats") && eventType != EventType.UPDATE)) {
            flushStats(latestStats);
        }

        for (CanalEntry.RowData rowData : rowChange.getRowDatasList()) {
            // 1. 高频统计更新：先合并进 latestStats，同视频多条只留最新行镜像
            if (tableName.equals("video_stats") && eventType == EventType.UPDATE) {
                String video = rowData.getAfterColumnsList().stream()
                        .filter(c -> c.getName().equals("video_id")).findFirst().orElseThrow().getValue();
                latestStats.put(schemaName + ":" + video, rowData.getAfterColumnsList());
                continue;
            }
            // 2. 在 ACK 前通知 Agent 反馈向量预热队列（L225-231），失败抛异常触发整批回滚
            if (Set.of("bullet", "comment", "video").contains(tableName)) {
                var work = vectorWork.getIfAvailable();
                if (work != null) {
                    var cols = eventType == EventType.DELETE ? rowData.getBeforeColumnsList() : rowData.getAfterColumnsList();
                    cols.stream().filter(c -> c.getName().equals("video_id")).findFirst()
                            .ifPresent(c -> work.changed(Long.parseLong(c.getValue())));
                }
            }
            // 3. 普通增删改同步到 ES
            switch (rowChange.getEventType()) {
                case INSERT -> handleInsert(rowData.getAfterColumnsList(), tableName);
                case UPDATE -> handleUpdate(rowData.getAfterColumnsList(), tableName);
                case DELETE -> handleDelete(rowData.getBeforeColumnsList(), tableName);
                default -> throw new IllegalStateException("Unknown event type: " + rowChange.getEventType());
            }
        }
    }
    flushStats(latestStats); // L240: 批次末尾统一冲刷剩余合并后的统计
}
```

#### 实例推演：为什么 L212 的“删除/内容顺序屏障”不能省？
假设同一个 1,000 条 Canal 批次里，视频 `V=100` 依次产生了 4 条 Binlog：
1. `video_stats UPDATE (V=100, view=501, bullet=10)`
2. `video_stats UPDATE (V=100, view=502, bullet=11)`
3. `video DELETE (V=100)` 或 `video UPDATE (V=100, title="新标题")`
4. `video_stats UPDATE (V=200, view=99)`

- **有批内合并的收益**：如果爆款视频在 100ms 内触发了 80 次 `view_count + 1`、`bullet_count + 1`，第 1~80 条在 `latestStats` 中按 `"schema:100"` 不断覆写，最终只触发 **1 次 ES 更新 + 1 次 Redis 更新**，写放大最多降低两个数量级。
- **去掉 L212 屏障的灾难**：第 1、2 条一直压在 `latestStats` 里不执行 → 先执行了第 3 条 `video` 变更 → 直到批次末尾 L240 才冲刷第 2 条的旧统计！如果第 3 条是 `video DELETE` 或 `video_stats DELETE`，延迟刷出的旧统计可能撞上已删除文档或把已被重置的状态倒灌回去；如果第 3 条是 `video UPDATE`，也会颠倒内容变更与统计变更的提交序。
- **加上 L212 屏障后**：遇到第 3 条 `video` 事件前立刻调用 `flushStats(latestStats)`，把 `V=100` 的 `502` 冲刷完毕并清空 Map，严格保留“统计更新 → 内容/删除变更”的 Binlog 因果序。

---

### 5.3.3 下游同步细节与搜索回查过滤（[CanalClient.java:L352-411](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L352-L411)、[SearchController.java:L92-126](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L92-L126)） `★★`

1. **ES 局部统计更新（`updateVideoToEs`, L386-411）**：先 `videoEsDao.findById(videoId)` 取出完整文档 → 仅改 `viewCount` 和 `bulletCount` → `save` 写回；若文档不存在则打告警跳过；发生异常时 **L409 重抛 `IllegalStateException`** 触发 Canal 批次 `rollback`。
2. **Redis 热点统计更新（`updateVideoToRedis`, L358-384）**：先 `stringRedisTemplate.hasKey("videoDetails:" + videoId)`，**只刷新已存在的热点缓存**，不给冷门视频建缓存；更新 6 项统计并续期 3 天；发生异常时 **L382 重抛 `IllegalStateException`** 触发批次 `rollback`。
3. **搜索结果回查 MySQL 权威过滤（[SearchController.java:L92-111](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L92-L111) + [VideoLookup.java:L35-40](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/VideoLookup.java#L35-L40)）**：
   ```java
   // SearchController.java:96-108
   Criteria criteria = new Criteria("title").matches(keyword);
   SearchHits<VideoEs> searchHits = elasticsearchTemplate.search(
           new CriteriaQuery(criteria), VideoEs.class, IndexCoordinates.of(VideoConstant.VIDEO_ES_INDEX));
   var candidates = searchHits.stream().map(SearchHit::getContent).toList();
   // 核心兜底：用一条 IN 查询回查 MySQL 确认 is_delete=0 AND status=2（已发布）
   var visible = videoLookup.publishedIds(candidates.stream().map(VideoEs::getId).toList());
   List<SearchVideoListResponse> result = candidates.stream()
           .filter(video -> visible.contains(video.getId()))
           .map(this::convertVideoToResponse).collect(Collectors.toList());
   ```
   **双重兜底意义**：① 消除 ES `1s refresh` + Canal 异步延迟导致的“刚下架视频仍能被搜到”；② 即使创作者删除视频走的是逻辑删除 `UPDATE video SET is_delete=1`（见下文审计 3），`publishedIds` 也能在展示层把逻辑删除/待审/下架稿件过滤掉。

---

## 5.4 真实源码深度审计：4 处隐藏缺陷与生产级修复方案 `★★★`

> [!WARNING]
> 以下 4 处全部基于逐行核对最新源码（`c278e7e` / `694bf26`）发现的**真实源码事实**与对应的**工程改进建议**，面试时区分清楚“现状”与“改造方案”极具加分效果：

1. **审计 1：ES 增/改/删吞掉异常导致仍 `ack` 漏同步**
   - **源码事实**：`updateVideoToRedis`（[L382](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L382)）与 `updateVideoToEs`（[L409](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L409)）捕获异常后**重抛了 `IllegalStateException`**，会触发 `safeRollback(batchId)`；但 `insertUserToEs`（L273）、`insertVideoToEs`（L286）、`updateVideo`（L313）、`updateUser`（L343）、`updateUserStats`（L433）、`deleteUserToEs`（L455）、`deleteVideoToEs`（L464）捕获异常后**仅 `log.error` 未重抛**（L465 日志文案甚至误写为 `"ES 删除视频成功: "`）。
   - **风险**：若投稿或改标题那一刻 ES 短暂超时，异常被吞掉后 L102 仍会 `ack(batchId)`，导致该文档长期缺失或停留在旧标题。
   - **改进建议**：对可重试的网络/超时异常统一重抛触发回滚重试；同时为持续失败的数据建立补偿表/死信队列，避免单条脏数据无限卡死整个 Canal 通道，并配合定时增量对账任务（按 `update_time` 扫描比对）兜底。

2. **审计 2：`updateVideoToRedis` 非原子 `hasKey → entries → putAll` 竞态（[L361-376](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L361-L376)）**
   - **源码事实**：见上方图 2。先读出含旧标题的整张 Hash Map，再写回整张 Map；若中途 `CreatorWorkspace.afterCommit()` 删除了该 Key，`putAll` 会把刚删除的旧标题缓存复活（虽然下次 `videoDetail()` 核对 `sourceVersion` 仍能发现失效并回源纠正，但造成一次无效脏写和额外 `HGETALL` 带宽消耗）。
   - **生产改进方案（原子 Redis Lua 脚本）**：
     ```lua
     -- KEYS[1] = "videoDetails:" .. videoId
     -- ARGV[1..6] = viewCount, bulletCount, likeCount, coinCount, favoriteCount, commentCount
     -- ARGV[7] = ttlSeconds (e.g. 259200)
     if redis.call('EXISTS', KEYS[1]) == 1 then
       redis.call('HSET', KEYS[1],
         'viewCount', ARGV[1], 'bulletCount', ARGV[2], 'likeCount', ARGV[3],
         'coinCount', ARGV[4], 'favoriteCount', ARGV[5], 'commentCount', ARGV[6])
       redis.call('EXPIRE', KEYS[1], tonumber(ARGV[7]))
       return 1
     end
     return 0
     ```
     单次 RTT 在 Redis 单线程内原子完成存在性检查与局部字段更新，既省去 `HGETALL`，也消除旧标题复活竞态。

3. **审计 3：`updateVideo` / `updateUser` 整文档覆盖清零统计字段，且逻辑删除不触发 `deleteVideoToEs`**
   - **源码事实**：[CanalClient.java:L308-330](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L308-L330) 中 `updateVideo()` 调用 `populateVideoEs(map)` 构造全新的 `VideoEs`（未设置 `viewCount`/`bulletCount`，且 `video` 表并不存在 `nickname` 列导致 `nickName=null`）后直接 `videoEsDao.save(videoEs)` 整文档覆盖；同理 `updateUser()`（L334-346）整文档覆盖也会把 `followers`/`videoCount` 置空。此外 `CreatorWorkspace.deleteVideo()`（L64）执行的是逻辑删除 `UPDATE video SET is_delete=1`，在 Binlog 里是 `UPDATE` 而非 `DELETE`，不会触发 `deleteVideoToEs()`，搜索隐藏完全依赖 `SearchController` 回查 `publishedIds`。
   - **改进建议**：ES 更新改为局部更新（Partial Update / `UpdateQuery`）只改变更字段；在 `updateVideo()` 中检测 `is_delete == "1"` 或 `status != "2"` 时主动调用 `videoEsDao.deleteById(videoId)` 清理索引垃圾。

4. **审计 4：启动全量同步字段不全与断线重连细节**
   - **源码事实**：[FullSyncVideoToEs.java:L30-40](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToEs.java#L30-L40) 启动时调用 `videoService.list()` 一次性全量拉取且只赋值了 `id` 和 `title`（缺失封面/URL/时长/统计等展示字段）；[CanalClient.reconnectCanal()](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L158-L168) 重连时调用了无参 `subscribe()` 且未调用 `rollback()`；[L114-123](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L114-L123) 达到最大重试次数时重置了 `retryTimes` 但未把 `retryDelay` 重置回 `1000ms`。
   - **改进建议**：全量同步改为按主键 ID 游标分批查询并关联补齐统计与昵称（仅同步 `is_delete=0 AND status=2`）；重连时显式传入 `filter` 并补上 `rollback()`。

---

## 5.5 EF-3 核心故障推演矩阵（L4 验收必备） `★★★`

| 故障场景 | 触发位置与代码反应 | 对外可见现象 | 下游（Redis/ES）状态 | 重试动作与残留风险 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 批次处理到第 500 条进程崩溃** | `CanalClient:L102` 尚未调用 `ack(batchId)` | 短暂同步停滞 | 前 499 条可能已写入 ES/Redis | 重启时 `CanalConfig:L58` 执行 `rollback()`，整批从头重放；ES 按 ID 覆盖与 Redis 按最新值覆盖总体可重入，但需注意无条件重放 `video` 整文档覆盖问题。 |
| **2. `updateVideoStats` 中 ES 成功、Redis 抛异常** | L353 `updateVideoToEs` 成功，L354 `updateVideoToRedis` L382 抛 `IllegalStateException` | 统计短暂滞后 | ES 已更新至新计数，Redis 未更新 | L107 `safeRollback(batchId)` 整批回滚重放；再次消费同一条 `video_stats` 的 `afterColumns` 对 ES 与 Redis 均为**绝对值覆写**（非自增 `+1`），具备重试幂等性。 |
| **3. 新增视频时 ES 短暂超时** | `insertVideoToEs()` L286 吞掉异常仅打日志 | 搜索暂搜不到新视频 | ES 缺少该文档，但 Canal 已 `ack` | **残留风险**：不会自动重放，直到改稿或下次全量同步才补齐；需按审计 1 改重抛 + 对账兜底。 |
| **4. 创作者改标题与 Canal 统计刷新交错** | 见图 2：`afterCommit` 删缓存穿插在 `hasKey/entries` 与 `putAll` 之间 | 下一次读 `videoDetail()` 校验 `sourceVersion` 不符，仍回源看到新标题 | Redis 短暂被复活旧标题 Hash，随后被读请求覆写修正 | 虽有 `sourceVersion` 兜底不至于长期脏读，但仍应改为 Lua 脚本消除竞态。 |
| **5. 创作者刚下架或逻辑删除视频，用户立刻搜索** | ES 因 NRT 延迟及逻辑删除未删索引，仍返回该视频 ID | **用户搜索结果中看不到该视频** | ES 索引中可能仍残留旧文档 | `SearchController:L104` 回查 MySQL `publishedIds` 拦截未发布/已删稿件；但注意 `searchUser`（L57-78）未做同等回查过滤。 |
| **6. MySQL 写入洪峰引发 Binlog 积压** | Canal 单线程拉取消费，1000 条/批内 `latestStats` 自动折叠热点统计 | 详情页计数与搜索结果出现秒级滞后 | 最终追平至最新行镜像 | 批内合并显著缓解热点视频统计写放大；若仍积压，可评估按 `videoId` 哈希多线程并行消费（需保证同视频有序）或接入 Kafka 缓冲。 |

---

## 5.6 面试 60 秒口述稿

> **场景：面试官问“你们项目里 MySQL、Redis 和 Elasticsearch 的数据一致性是怎么做的？”**
>
> “EchoFrame 没有用容易出现并发乱序覆盖的业务双写，而是按数据敏感度做了**分级一致性策略**。  
> 对于创作者改标题、下架、删除这类强敏感变更，`CreatorWorkspace` 走的是改进版 Cache-Aside：在数据库事务里强制让 `update_time` 至少递增 1ms，并注册 `TransactionSynchronization.afterCommit` 在提交后删 Redis 缓存；即便删缓存网络抖动失败，读路径 `videoDetail` 也会核对 `sourceVersion` 自动回源覆盖。  
> 对于高频的播放、弹幕、三连统计和全文搜索索引，则通过 Canal 1.1.7 订阅 MySQL ROW 格式 Binlog 异步同步。`CanalClient` 每次 `getWithoutAck` 最多拉 1000 条，我们在批次内用 `LinkedHashMap` 对 `video_stats` 的 `UPDATE` 做同视频合并去重，同时加了一道顺序屏障——一旦遇到 `video` 表事件或 `video_stats` 非更新事件就先冲刷合并队列，保住 Binlog 的因果顺序，并且启动时显式 `rollback()` 防止崩溃跳过未确认批次。搜索侧考虑到 Canal 和 ES 1 秒 `refresh` 的近实时延迟，`SearchController` 会拿 ES 召回的 ID 批量回查 MySQL 过滤掉已下架或逻辑删除的视频。  
> 读源码时我也审出了三处可以继续优化的点：一是 `updateVideoToRedis` 先读整张 Hash 再 `putAll` 与 `afterCommit` 存在竞态，适合改成原子 Lua 脚本；二是 ES 增删改方法吞了异常导致失败后仍 `ack`，应按异常类型区分重抛与死信对账；三是 `updateVideo` 整文档覆盖会把已有统计清零，适合改成局部更新并在逻辑删除时同步清理 ES 文档。”

---

## 5.7 不能过度承诺的边界

1. **最终一致而非强一致**：Canal Binlog 同步 + ES 1 秒 `refresh` 决定了 Redis 热点统计与 ES 搜索索引必然存在毫秒到秒级延迟，不能宣称“MySQL 与 Redis/ES 实时强一致”。
2. **源码现状与优化方案严格区分**：不能把 Lua 脚本更新、ES 异常重抛、局部更新、`ik_max_word` 索引分词说成源码已经实现——这些是我们在源码审计中识别出的**工程改进建议**，源码现状分别是 `hasKey+entries+putAll`、部分方法吞异常、`save` 整文档覆盖以及双向 `ik_smart`。
3. **搜索过滤范围边界**：`SearchController.searchVideo()` 回查了 MySQL `publishedIds` 兜底，但 `searchUser()`（L57-78）直接返回了 ES 结果，并未回查 MySQL 用户状态。

---

## 5.8 EF-3 分层验收题（先脱稿作答，再展开核对）

1. **[L2 基础追踪]**：`CanalClient` 监听哪 6 张表？单次循环的拉取、空批休眠、心跳、确认和异常回滚流程是怎样的？`CanalConfig` 启动时为什么要多调一句 `connector.rollback()`？
2. **[L3 并发与一致性]**：
   - ① 对比“业务双写、先删缓存再改 DB、先改 DB 再删缓存、Canal Binlog”四种方案的并发脏数据模型，解释为什么 EchoFrame 对“改标题”和“涨统计计数”采用不同方案？
   - ② 举一个具体的 4 条 Binlog 批次例子，解释删掉 [CanalClient.java:L212](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L212) 的顺序屏障会发生什么问题？
3. **[L4 源码审计与故障推演]**：
   - ① 如果 `updateVideoStats()` 中 ES 更新成功，紧接着 Redis 更新抛异常触发 Canal `rollback(batchId)`，重放同一批 Binlog 对 ES 和 Redis 是幂等的吗？为什么？
   - ② 画出 `updateVideoToRedis()`（L361-376）与 `CreatorWorkspace.afterCommit()` 并发交错导致旧标题缓存复活的时间线，并写出一段原子 Redis Lua 脚本修复方案。
   - ③ 为什么创作者执行逻辑删除视频（`is_delete=1`）时没有触发 `deleteVideoToEs()`，但用户在 `/search/video` 里依然搜不到这条视频？

<details>
<summary>点击展开参考答案</summary>

1. **L2 参考要点**：
   - **6 张表**（[CanalClient.java:L56](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L56)）：`user`、`video`、`video_stats`、`user_stats`、`bullet`、`comment`。
   - **主循环流程**（L64-135）：检查连接有效性 → 超过 30s 无活动发 `ack(-1)` 心跳 → `getWithoutAck(1000)` 拉批 → 空批休眠 5s → 调用 `handleMessage` 处理 → 全部成功后 `ack(batchId)`；若抛异常则 `safeRollback(batchId)` 并指数退避重试（`2s → 4s → ... → 60s`，满 5 次重置计数后休眠 60s）。
   - **启动 `rollback()`**（[CanalConfig.java:L58](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L58)）：防止上次进程异常退出前已拉取但未 `ack` 的批次被跳过，重启后回到最后已确认位点重新消费。
2. **L3 参考要点**：
   - ① 业务双写有并发乱序覆盖风险；先删缓存再改 DB 有并发读回填旧值风险；先改 DB 再 `afterCommit` 删缓存配合版本号对单 Key 强敏感更新延迟极低、一致性最好（用于创作者改稿/删稿）；高频统计与 ES 索引更新频次极高且需跨系统解耦，更适合 Canal 订阅 Binlog 按提交序批合并异步刷新。
   - ② 例：同批次依次出现 `video_stats UPDATE(V100, view=501)` → `video_stats UPDATE(V100, view=502)` → `video DELETE(V100)`（或 `video_stats DELETE` / `video UPDATE`）。若没有 L212 屏障，前两条一直暂存在 `latestStats`，会先执行第 3 条 `video` 变更，等到批次末尾 L240 才去刷旧的 `view=502`，颠倒 Binlog 因果顺序。加上 L212 屏障后，遇到 `video` 事件或 `video_stats` 非 `UPDATE` 事件前先调用 `flushStats()`，保证旧统计在内容/删除事件之前落完。
3. **L4 参考要点**：
   - ① **对本条统计更新是幂等的**。因为 Binlog ROW 模式携带的是修改后的**最终绝对值**（如 `view_count=502, bullet_count=11`），而非相对增量 `+1`。重放时 ES 与 Redis 都是按 `videoId` 用相同绝对值覆写，重复执行结果一致（但要注意同批次中若夹杂其他未改局部更新的 `video` 事件，存在整文档覆盖清零其他字段的原有缺陷）。
   - ② 交错线：Canal L361 `hasKey` 为 `true` → L362 `entries()` 读出含旧标题的整张 Map → `CreatorWorkspace` 提交新标题且 `afterCommit()` 执行 `DEL videoDetails:100` → Canal L375 `putAll` 把旧标题 Map 写回 Redis 复活旧缓存。修复用 Lua：`if redis.call('EXISTS', KEYS[1]) == 1 then redis.call('HSET', KEYS[1], 'viewCount', ARGV[1], ...) redis.call('EXPIRE', KEYS[1], tonumber(ARGV[7])) end`，把存在判断与局部字段更新收进 Redis 单线程原子执行。
   - ③ `CreatorWorkspace.deleteVideo()`（L64）执行 `UPDATE video SET is_delete=1`，在 Binlog 中事件类型为 `UPDATE` 而非物理 `DELETE`，因此进入 `handleUpdate -> updateVideo` 而不会触发 `deleteVideoToEs`。用户搜不到它是因为 [SearchController.searchVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L103-L106) 拿到 ES 候选列表后，调用 `videoLookup.publishedIds(...)` 回查 MySQL 强制过滤 `is_delete=0 AND status=2`。

</details>
