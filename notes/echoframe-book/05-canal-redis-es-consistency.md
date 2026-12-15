# 第 5 篇（EF-3 · ★★★ P0）：基于 Canal Binlog 的异构数据最终一致（Redis + ES）

> **对应简历靶子**：EF-3 —— 异构数据最终一致（P0 核心，目标等级 **L4**）  
> **为什么必考？** “MySQL、Redis、Elasticsearch 之间如何保证数据一致性”是字节/阿里/美团/腾讯 Java 一面出现频率排名前三的必考题。本章不仅讲透理论，更带你逐行剖析 `CanalClient` 如何用**批次统计合并 + 删除顺序屏障**优化同步，以及源码里真实存在的 **2 处隐患与生产级修复方案**。  
> **必看核心源码（共 4 个文件）**：  
> - [CanalConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java)（L44–61）  
> - [CanalClient.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java)（L56–470）  
> - [SearchController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java)（L57–126）  
> - [FullSyncVideoToEs.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToEs.java)（L27–54）

---

## 5.1 底层原理与选型对比：四种数据一致性方案谁最稳？ `★★★`

当 MySQL 里的视频标题、播放量或用户粉丝数发生变化时，怎么同步到 Redis 和 Elasticsearch？面试官常让你逐一拆穿这 4 种方案的并发漏洞：

| 方案 | 典型执行顺序 | 为什么会出脏数据？（直接讲给面试官听的并发交错证明） | 适用场景 |
| :--- | :--- | :--- | :--- |
| **1. 业务代码双写** | `UPDATE DB` → `SET Redis` / `save ES` | **并发乱序覆盖**：线程 A 改标题为 `"V1"` 先提交 DB，线程 B 改标题为 `"V2"` 后提交 DB；但 B 先写完 Redis/ES，A 因 GC 卡顿后写完 Redis/ES → **DB 是 V2，缓存/ES 永远停在旧值 V1！** 且 DB 提交后进程宕机直接丢同步。 | 几乎不推荐用于重要异构同步 |
| **2. 先删缓存再改 DB** | `DEL Redis` → `UPDATE DB` | **读并发回填旧值**：线程 A 删完缓存还没来得及改 DB，线程 B 进来读缓存未命中 → 查 DB 拿到**旧值**写回 Redis → 线程 A 改完 DB → **缓存长期停留在旧值**直到 TTL 过期。 | 写并发低且容忍短暂脏读 |
| **3. 先改 DB 再删缓存（Cache-Aside）** | `UPDATE DB` → `afterCommit DEL Redis` | 绝大多数情况下极稳！理论上仅在“读线程 A 缓存未命中查到旧值 → 写线程 B 改 DB 并删缓存 → 线程 A 才把旧值写回缓存”这种极小概率（要求写 DB 比读缓存还快）下才出脏数据；**唯一痛点是若删缓存本身网络失败需重试**，且无法同步 ES 增量。 | **EchoFrame 对创作者编辑/删稿的主方案**（`CreatorWorkspace` `afterCommit` 删缓存 + `sourceVersion` 兜底！） |
| **4. Canal 订阅 Binlog（CDC）** | 业务只写 DB → Canal 按提交顺序读 ROW Binlog 异步刷 Redis/ES | **彻底解耦业务与下游**；只读已提交事务；按 Binlog 物理顺序消除并发乱序；失败可 `rollback` 位点重放。**代价**：存在毫秒~秒级最终一致延迟，且引入 Canal 组件运维成本。 | **EchoFrame 对全站 ES 索引、高频 `video_stats` 计数、Agent 向量预热的主方案** |

> [!IMPORTANT]
> **记住 EchoFrame 的“分级一致性组合拳”**（面试回答极有架构感）：  
> - **强敏感变更（改标题、下架、删除视频）**：`CreatorWorkspace` 用 **事务 `afterCommit` 主动删缓存 + 单调递增 `update_time`（`sourceVersion`）** 做到近乎强一致；  
> - **高频弱敏感计数（播放/弹幕/点赞/评论）与搜索索引**：交给 **`CanalClient` 订阅 Binlog 异步批合并刷新**，业务代码完全零侵入！

---

## 5.2 Canal 拉取闭环、批次合并与删除顺序屏障 `★★★`

### 5.2.1 启动回滚与拉取主循环（[CanalConfig.java:L55-58](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CanalConfig.java#L55-L58)、[CanalClient.java:L64-135](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L64-L135)）

1. **启动防丢数据（`CanalConfig:55-58`）**：Spring 构建 `CanalConnector` Bean 时依次执行 `connect()` → `subscribe(".*\\..*")` → **`rollback()`**——把上次进程异常退出前已拉取但未 `ack` 的 Binlog 位点回退，确保重启后重新消费，绝不跳漏。
2. **后台守护线程拉取闭环（`CanalClient:64-135`）**：
   - `getWithoutAck(1000)`：一次最多拉 1000 条 Binlog 事件，**先不确认位点**；
   - 空批次休眠 `5s`（`IDLE_CHECK_INTERVAL`），超过 `30s` 无消息发一次 `ack(-1)` 心跳保活连接；
   - `handleMessage(entries)` 全部正常跑完后才调 **`canalConnector.ack(batchId)`**；
   - 一旦抛异常进入 `catch` → 调 `safeRollback(batchId)` 回滚该批位点 → 指数退避重试（`1s → 2s → 4s ... → 上限 60s`，满 5 次重置计数休眠 60s 再试）。

---

### 5.2.2 源码精华：批次内统计合并 + 删除顺序屏障（[CanalClient.java:L186-246](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L186-L246)） `★★★`

直接看 `handleMessage()` 最核心的 35 行代码：

```java
// CanalClient.java:186-246
private void handleMessage(List<CanalEntry.Entry> entries) {
    // 用 LinkedHashMap 按 "库名:videoId" 缓存本批次内每个视频最新一条 video_stats 更新
    Map<String, List<CanalEntry.Column>> latestStats = new LinkedHashMap<>();

    for (CanalEntry.Entry entry : entries) {
        if (entry.getEntryType() == TRANSACTIONBEGIN || entry.getEntryType() == TRANSACTIONEND) continue;
        CanalEntry.RowChange rowChange = CanalEntry.RowChange.parseFrom(entry.getStoreValue());
        String tableName = entry.getHeader().getTableName();
        if (!MONITOR_TABLES.contains(tableName)) continue; // 只处理 user/video/video_stats/user_stats/bullet/comment

        CanalEntry.EventType eventType = rowChange.getEventType();
        String schemaName = entry.getHeader().getSchemaName();

        // ★★★ 顺序屏障（Ordered Barrier）！
        // 只要遇到 video 表任何事件，或 video_stats 的非 UPDATE 事件（如 DELETE/INSERT），
        // 必须立刻把之前攒在 latestStats 里的统计更新先冲刷下去！
        if (tableName.equals("video") || (tableName.equals("video_stats") && eventType != EventType.UPDATE)) {
            flushStats(latestStats);
        }

        for (CanalEntry.RowData rowData : rowChange.getRowDatasList()) {
            // 1. 高频统计更新：不立即刷 ES/Redis，先覆写进 latestStats 合并去重！
            if (tableName.equals("video_stats") && eventType == EventType.UPDATE) {
                String video = rowData.getAfterColumnsList().stream()
                        .filter(c -> c.getName().equals("video_id")).findFirst().orElseThrow().getValue();
                latestStats.put(schemaName + ":" + video, rowData.getAfterColumnsList());
                continue;
            }
            // 2. 在 ACK 前通知 Agent 反馈向量预热任务（失败则抛异常回滚整个 Canal 批次）
            if (Set.of("bullet", "comment", "video").contains(tableName)) {
                var work = vectorWork.getIfAvailable();
                if (work != null) { /* 提取 video_id 调用 work.changed(videoId) */ }
            }
            // 3. 普通表增删改同步到 ES
            switch (rowChange.getEventType()) {
                case INSERT -> handleInsert(rowData.getAfterColumnsList(), tableName);
                case UPDATE -> handleUpdate(rowData.getAfterColumnsList(), tableName);
                case DELETE -> handleDelete(rowData.getBeforeColumnsList(), tableName);
            }
        }
    }
    flushStats(latestStats); // 批次末尾统一把剩余合并后的统计刷到 ES 和 Redis
}
```

#### 实例对比推演：如果没有 L212 的“顺序屏障”会发生什么？
假设同一个 Canal 批次（1000 条）里，视频 `V=100` 依次产生了 4 条 Binlog：
1. `video_stats UPDATE (V=100, view=501)`
2. `video_stats UPDATE (V=100, view=502)`
3. `video UPDATE/DELETE (V=100, 被删除或改标题)`
4. `video_stats UPDATE (V=100, view=503)`（或另一视频 `V=200`）

- **有批次合并的效果**：第 1、2 条只保留最后一条 `view=502`，**把 100 次刷 ES/Redis 压缩成 1 次**！
- **如果删掉 L212 屏障**：第 1、2 条一直压在 `latestStats` 里不执行 → 先执行了第 3 条 `video DELETE`（删掉 ES 里的 V=100）→ 批次末尾 L240 才去刷 `latestStats` 里的旧统计 `view=502`！如果是视频改标题后又被覆盖，或者 `video_stats DELETE` 之后旧的 `UPDATE` 才回放，就会彻底破坏 Binlog 的因果顺序！
- **加上 L212 屏障后**：遇到第 3 条 `video` 事件前先 `flushStats`，保证 `502` 在 `DELETE` 之前按真实提交序执行完毕！

---

## 5.3 下游同步细节与搜索回查兜底 `★★`

1. **ES 局部统计更新（[CanalClient.java:L386-411](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L386-L411)）**：
   - 先 `videoEsDao.findById(videoId)` 读出原 ES 文档 → 只改 `viewCount` 和 `bulletCount` → `save` 写回；若文档不存在则跳过。
2. **Redis 热点统计更新（[CanalClient.java:L358-384](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L358-L384)）**：
   - 先检查 `if (stringRedisTemplate.hasKey("videoDetails:" + videoId))` — **只更新已经存在的热点缓存**，不给冷门视频建缓存；更新 6 项统计并把 TTL 续期为 3 天。
3. **搜索入口的权威过滤（[SearchController.java:L92-111](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/SearchController.java#L92-L111)）**：
   ```java
   SearchHits<VideoEs> searchHits = elasticsearchTemplate.search(searchQuery, VideoEs.class, IndexCoordinates.of("video"));
   var candidates = searchHits.stream().map(SearchHit::getContent).toList();
   // 核心兜底：拿 ES 命中的 ID 列表，用一条 IN 查询回查 MySQL 确认 is_delete=0 AND status=2！
   var visible = videoLookup.publishedIds(candidates.stream().map(VideoEs::getId).toList());
   return ResultUtils.success(candidates.stream().filter(v -> visible.contains(v.getId())).map(...).toList());
   ```
   **为什么这么写？** 因为 ES 同步经由 `MySQL → Canal → ES Buffer → 1s Refresh` 链路，存在短暂最终一致延迟。创作者刚下架或删除一个违规视频时，即便 ES 索引还没来得及删掉，回查 MySQL 的 `publishedIds` 也能 100% 拦住它不出现在搜索结果里！

---

## 5.4 真实源码深度审计：3 处隐藏隐患与生产级修复方案 `★★★`

> [!WARNING]
> **以下 3 处均为逐行核读最新源码发现的真实边界/缺陷**，面试时结合源码行号讲清原因和修复方案，直接拉满你的工程含金量：

1. **隐患 1：`CanalClient` 中 ES 增/改/删吞掉了异常，导致失败后仍 `ack` 丢同步！**
   - **源码证据**：对比 [CanalClient.java:L382, L409](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L382)（`updateVideoToRedis` 和 `updateVideoToEs` 捕获异常后**重抛了 `IllegalStateException`**，会触发 `safeRollback(batchId)` 重放）与 [L273, L286, L313, L343, L433, L464](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L273)（`insertUserToEs`、`insertVideoToEs`、`updateVideo`、`updateUser`、`updateUserStats`、`deleteVideoToEs` 捕获异常后**仅 `log.error` 未重抛**）。
   - **后果**：如果投稿或删视频的那一秒 ES 短暂超时，异常被静默吃掉，`process()` L102 仍会正常 `ack(batchId)`，该视频永久漏进 ES（或删不掉），直到下次服务重启全量同步。
   - **生产改进**：可重试的 I/O / 超时异常必须重抛触发 Canal 回滚重试；连续重试超阈值的数据写入补偿表/死信告警，并配合定时增量对账任务（按 `update_time` 扫描兜底）。
2. **隐患 2：`updateVideoToRedis` 的非原子 `hasKey → entries → putAll` 竞态（[L361-376](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L361-L376)）**
   - **竞态推演**：① Canal 线程调用 `hasKey("videoDetails:100")` 返回 `true`，并 `entries()` 读出包含**旧标题**的整张 Hash Map；② 就在这一微秒，创作者提交修改标题，`CreatorWorkspace.afterCommit()` 删除了 `videoDetails:100`；③ Canal 线程把改完 6 个计数的 `videoDetails` Map 执行 `putAll()` 写回 Redis → **刚刚删掉的旧标题缓存被复活了！**（虽然因为 `videoDetail()` 会校验 `sourceVersion`，下次读仍会穿透纠正，但依然是一次不必要的脏写竞态。）
   - **生产改进**：改用 **Redis Lua 脚本**做原子条件更新——脚本内判断 `if redis.call('EXISTS', KEYS[1]) == 1 then redis.call('HSET', KEYS[1], 'viewCount', ARGV[1], ...) redis.call('EXPIRE', KEYS[1], ARGV[7]) end`，既免去先读整张 Hash 再回写的网络开销，又彻底消灭并发复活旧标题的竞态！
3. **隐患 3：`FullSyncVideoToEs` 启动全量同步字段不全（[FullSyncVideoToEs.java:L35-40](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToEs.java#L35-L40)）**
   - **源码证据**：启动全量同步时只给 `VideoEs` 赋值了 `id` 和 `title`，漏掉了 `coverUrl`、`fileUrl`、`duration`、`viewCount`、`bulletCount`、`userId` 等展示字段；且全量 `videoService.list()` 在百万级数据下会 OOM，生产需改为按主键 ID 游标分批扫表 + 关联 `video_stats`/`user` 补全字段。

---

## 5.5 EF-3 验收自测题（L2 → L4 必过关）
1. **[L2 基础追踪]**：`CanalClient` 监听哪 6 张表？批次拉取、确认和异常回滚的完整流程是怎样的？`CanalConfig` 启动时为什么要多调一句 `connector.rollback()`？
2. **[L3 并发与一致性]**：
   - ① 对比“业务双写、先删缓存再改 DB、延迟双删、Canal Binlog”四种方案各自的优缺点，讲清 EchoFrame 为什么对“改标题”和“涨播放量”采用了不同策略？
   - ② 结合实例解释 `CanalClient:L212` 的删除顺序屏障为什么不能删？
3. **[L4 源码审计与改造]**：
   - ① 如果 `updateVideoStats()` 里 ES 更新成功了，紧接着 Redis 更新抛异常触发 Canal 回滚重放，重新消费同一批 Binlog 对 ES 和 Redis 是幂等的吗？为什么？
   - ② 讲清 `updateVideoToRedis()` 的 `hasKey + entries + putAll` 和 `CreatorWorkspace.afterCommit` 删缓存并发交错时可能发生的竞态，并口述如何用一段 Redis Lua 脚本彻底根治！
