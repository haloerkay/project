# 05. MySQL InnoDB 高频八股：可直接背诵版（索引、事务、MVCC、锁与优化）

> **适用目标**：字节 / 阿里 / 美团 / 腾讯【后端日常实习】一面 & 二面  
> **技术口径**：默认基于 **MySQL 8.0 InnoDB**（涉及 5.7 差异会显式标注）；源码链接均基于 `EchoFrame`（`com.orangecode.tianmu`）与 `PaperPilot` 当前只读仓库实读核验，严格区分**源码事实**、**工程推断**与**优化建议**。

---

## 一、专题知识框架

```mermaid
flowchart TB
    Root["MySQL 8.0 InnoDB 核心知识体系"]

    Root --> Arch["1. 逻辑架构与存储引擎"]
    Root --> Idx["2. 索引结构与查询优化"]
    Root --> Tx["3. 事务、隔离级别与 MVCC"]
    Root --> Lock["4. 锁机制与高并发控制"]
    Root --> LogHA["5. 日志、主从复制与演进"]

    Arch --> A1["连接器 / 分析器 / 优化器 / 执行器"]
    Arch --> A2["InnoDB vs MyISAM / SQLite WAL"]
    Arch --> A3["Buffer Pool 改进 LRU / Change Buffer / Doublewrite"]

    Idx --> I1["B+ 树 16KB 页 / 聚簇与二级索引 / 回表 / 覆盖 / ICP"]
    Idx --> I2["联合索引最左前缀 / 索引失效 / 主键选型"]
    Idx --> I3["EXPLAIN 剖析 / 深分页与游标 / JOIN 与 filesort / 慢 SQL"]

    Tx --> T1["ACID 与底层保障机制"]
    Tx --> T2["脏读 / 不可重复读 / 幻读 与 RU/RC/RR/Serializable"]
    Tx --> T3["隐藏列 + Undo 版本链 + ReadView(RC vs RR)"]
    Tx --> T4["快照读 vs 当前读 / 长事务治理"]

    Lock --> L1["意向锁 / 行锁 / 间隙锁 / 临键锁 / 插入意向锁"]
    Lock --> L2["FOR UPDATE 锁范围 / 死锁排查与有序加锁"]
    Lock --> L3["主动降级 RC / 联合唯一索引防重 / 条件更新乐观锁"]

    LogHA --> H1["Redo Log / Undo Log / Binlog 与两阶段提交 2PC"]
    LogHA --> H2["Binlog ROW 格式与 Canal 增量同步"]
    LogHA --> H3["主从复制与延迟治理 / 垂直与水平分库分表"]
```

---

## 二、项目高频联动 Top 5（面试官怎么顺藤摸瓜问到项目）

1. **从“隔离级别与间隙锁”切到 `BulletIngestionService`**：聊完 RR 与 Gap Lock 后，自然引出 EchoFrame 弹幕批写主动降级为 `READ_COMMITTED` 并按 `video_id` 升序加锁，降低间隙锁与锁顺序冲突风险。
2. **从“并发防重与防负余额”切到三连表与投币扣减**：答完联合唯一索引与条件更新后，带出 EchoFrame 点赞/收藏/投币表的 `(user_id, video_id)` 唯一约束，以及投币 `gt(coinCount, 0)` 与每日领币原子更新。
3. **从“深分页与联合索引”切到 `BulletWindows`**：答完 `LIMIT offset, N` 回表开销后，引出 EchoFrame 60 秒播放窗口 + `(playback_time, bullet_id)` 复合游标 + `LIMIT 501` 配合 `idx_bullet_video_playback` 规避深分页与 `COUNT(*)`。
4. **从“Binlog 格式与主从复制”切到 `CanalClient`**：答完 `STATEMENT/ROW/MIXED` 后，引出 EchoFrame 开启 `--binlog-format=ROW`，由 Canal 解析行镜像批内合并 `video_stats` 变更并按序刷新 Redis 与 ES。
5. **从“长事务危害与并发写选型”切到 `UploadSessions` 与 `PaperPilot`**：聊长事务时讲 EchoFrame 把耗时的 MinIO 合并剥离出事务并用 `fence + lease_until` 防覆盖；聊引擎选型时对比 PaperPilot 用 SQLite WAL + 租约围栏实现单写者一致写入。

---

## 三、高频面试题精讲（共 30 题，按面试频率排序）

### 第一梯队：必背核心（★★★，Q1 ~ Q15）

### Q1. InnoDB 为什么选择 B+ 树作为索引结构，而不用二叉树、红黑树、B 树或 Hash？（★★★）
- **【直接背诵版】**：数据库索引存放在磁盘上，数据结构选型核心看两点：**尽量减少磁盘 I/O 次数**和**高效支持范围查询**，B+ 树最均衡。1. 对比二叉搜索树和红黑树，它们每个节点只有 2 个分支，千万级数据树高超过 20 层，一次查找要几十次磁盘 I/O；InnoDB 的 B+ 树节点对应 16KB 数据页，单页扇出上千，3~4 层就能存千万甚至亿级数据，只需 3~4 次 I/O。2. 对比 B 树，B 树非叶子节点也存整行数据，导致单页索引键极少、树更高，且范围查需频繁回溯；B+ 树非叶子只存键和指针，数据全在叶子并用双向链表串联，范围扫描只需顺链表遍历。3. 对比 Hash，Hash 虽支持 O(1) 等值查，但不支持范围查询、排序和前缀匹配。
- **【面试官追问与深挖】**：
  - **追问 1：能估算一下 3 层 InnoDB B+ 树大概能存多少行数据吗？**  
    假设 `BIGINT` 主键 8B、页指针 6B，单索引项 14B，16KB 非叶子页约存 `16384 / 14 ≈ 1170` 个指针；假设每行 1KB、叶子页存 16 行，则 3 层约存 `1170 × 1170 × 16 ≈ 2190 万` 行，且根节点常驻 Buffer Pool，实际磁盘 I/O 更少。
  - **追问 2：InnoDB 完全不用 Hash 吗？**  
    不是。InnoDB 内部有**自适应哈希索引（AHI）**，监控到热点缓冲页频繁被等值访问时会自动在内存建哈希加速，但不可手动创建，高并发写竞争大时也可评估关闭。
  - **追问 3：为什么 B+ 树叶子节点要用双向链表？**  
    便于 `ORDER BY ... DESC` 反向扫描，以及范围查询或锁定位前驱记录时无需回溯上层节点。
- **【如何引到项目上】**：EchoFrame 的弹幕窗口查询正是利用 B+ 树叶子链表有序扫描：建了 `idx_bullet_video_playback(video_id, playback_time, bullet_id)` 支撑 60 秒区间按序拉取，详见 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L7-L17)。

---

### Q2. 什么是聚簇索引、二级索引、回表和覆盖索引？什么是索引下推（ICP）？（★★★）
- **【直接背诵版】**：在 InnoDB 中，表数据按主键组织成一棵 B+ 树，叫**聚簇索引**，叶子节点直接存完整行记录，每表有且仅有一棵；其余手动建的索引叫**二级索引**，叶子只存**索引列 + 主键值**。因此查二级索引时，若所需列不全在索引中，就得拿主键值再去聚簇索引查整行，这就是**回表**。如果查询所需字段全部包含在二级索引（含主键）里，不用回表直接返回，就叫**覆盖索引**（`EXPLAIN` 显示 `Using index`）。而**索引下推（ICP，MySQL 5.6 引入）**是在需要回表时，把联合索引能判断的 `WHERE` 条件下推到存储引擎层先过滤，丢弃不满足的记录，大幅减少无效回表。
- **【面试官追问与深挖】**：
  - **追问 1：建表不显式定义主键时，InnoDB 怎么选聚簇索引？**  
    依次选：① 第一个所有列均为 `NOT NULL` 的唯一索引；② 自动生成 6 字节隐藏递增列 `DB_ROW_ID`，但全局递增序列在高并发写入下易锁竞争，生产必须显式建主键。
  - **追问 2：举一个索引下推（ICP）生效的例子？**  
    联合索引 `(a, b)` 查 `WHERE a = 1 AND b LIKE '%x'`：无 ICP 时把所有 `a = 1` 的行都回表再由 Server 层判 `b`；开启 ICP 后，引擎扫描索引项时顺手过滤 `b`，只对命中项回表。ICP 仅用于二级索引。
- **【如何引到项目上】**：[BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23-L25) 命中 `idx_bullet_video_playback` 定位游标，因需返回 `user_id, content` 仍要回表；而 [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L52) 仅查 `video_id` 直接走聚簇索引。

---

### Q3. 什么是联合索引和最左前缀原则？联合索引列的顺序怎么设计？（★★★）
- **【直接背诵版】**：联合索引把多个列建成一棵 B+ 树，先按第一列排序，相同再按第二列排序。**最左前缀原则**是指查询必须从最左列依次匹配才能利用索引定位，跳过最左列或使用左模糊 `%xxx` 通常无法走索引查找；遇到范围查询（`>`、`<`）时，范围列本身能用索引，但其右侧列不再全局有序，无法继续用于 B+ 树定位。设计联合索引列序一般按四个原则：1. 等值条件列放前，范围条件列放后；2. 高频查询、区分度高的列优先放左；3. 兼顾 `ORDER BY`/`GROUP BY` 避免文件排序；4. 合理把少量查询列放入索引争取覆盖索引，减少回表。
- **【面试官追问与深挖】**：
  - **追问 1：SQL 写 `WHERE b = 2 AND a = 1`，能命中联合索引 `(a, b)` 吗？**  
    可以，MySQL 优化器会自动重排 `AND` 连接的条件顺序以匹配索引。
  - **追问 2：`WHERE a > 10 AND b = 2` 里，`b` 完全没用吗？**  
    `b` 无法参与 B+ 树的区间定位，但在开启 ICP 时引擎层会在扫描 `a > 10` 索引项的过程中顺手过滤 `b = 2`，依然能减少回表。
  - **追问 3：MySQL 8.0 的跳跃扫描（Index Skip Scan）是什么？**  
    当联合索引前导列基数极低（如性别仅 2 个值）且条件漏了前导列时，8.0 优化器可能自动拼接前导列各枚举值拆分扫描，但这只是兜底优化。
- **【如何引到项目上】**：EchoFrame 的 `idx_bullet_video_playback(video_id, playback_time, bullet_id)` 把等值列 `video_id` 放最左、范围与排序列 `(playback_time, bullet_id)` 放右侧，详见 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L16) 与 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23-L25)。

---

### Q4. 哪些常见场景会导致索引失效？（★★★）
- **【直接背诵版】**：索引失效本质要么是**破坏了 B+ 树的有序性**，要么是**优化器估算走二级索引回表比全表扫描更贵**。高频失效场景有六类：1. **违背最左前缀**：跳过联合索引首列或使用 `LIKE '%abc'`；2. **索引列上做函数或计算**：如 `WHERE id + 1 = 10`、`YEAR(create_time) = 2026`，应把运算移到常量侧；3. **隐式类型转换**：如 `VARCHAR` 列传数字 `phone = 1380000`，会隐式转浮点导致失效（数字列传字符串通常不失效）；4. **字符集/排序规则不一致**：多表 `JOIN` 关联列编码不同触发转换；5. **`OR` 连接非索引列**：只要一侧无索引就会全表扫；6. **低选择率条件**：如 `!=`、`NOT IN`、`IS NOT NULL` 或大范围扫描，回表成本过高时优化器主动弃用索引。
- **【面试官追问与深挖】**：
  - **追问 1：为什么有索引的列查 `WHERE status = 1` 却走了 `ALL`？**  
    CBO 成本模型估算满足条件的行占比过高（经验值约 20%~30% 以上），走二级索引会产生大量随机回表 I/O，反而比顺序扫聚簇索引更慢。
  - **追问 2：MySQL 8.0 对函数查询和 `OR` 有什么优化？**  
    8.0.13+ 支持**函数索引**（直接给表达式建索引）；若 `OR` 两侧各有独立索引，优化器可能启用 **Index Merge（索引合并）**，分别扫索引后对主键取并集再回表。
- **【如何引到项目上】**：EchoFrame 在 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L5-L17) 全库统一 `utf8mb4_bin` 避免跨表字符集转换；同时复盘 [VideoMapper.xml](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L45-L53) 发现 `recommendVideoList` 含 `v.video_id != #{videoId}` 且缺少 `category_id` 联合索引（源码事实），数据量上来后有全表扫风险，建议补建 `(status, is_delete, category_id)` 索引（优化建议）。

---

### Q5. 事务的 ACID 特性分别是什么意思？InnoDB 底层分别靠什么保证？（★★★）
- **【直接背诵版】**：ACID 是事务可靠性的四大支柱，InnoDB 底层各有明确落点：1. **原子性（Atomicity）**：事务内操作要么全成功要么全回滚，靠 **Undo Log** 实现——修改前记录反向日志，失败时逆向还原；2. **持久性（Durability）**：提交后宕机不丢数据，靠 **Redo Log（WAL 预写日志）+ Doublewrite Buffer** 实现——提交时先顺序刷盘 Redo Log，重启重放恢复脏页；3. **隔离性（Isolation）**：并发事务互不干扰，靠 **MVCC（读写并发）+ 锁机制（写写互斥）** 共同保证；4. **一致性（Consistency）**：事务前后数据满足完整性约束与业务守恒，由 A、I、D 配合唯一约束、CHECK 约束与应用层逻辑共同达成。
- **【面试官追问与深挖】**：
  - **追问 1：有 Redo Log 为何还需要双写缓冲（Doublewrite）？**  
    InnoDB 页大小 16KB，而 OS 磁盘写以 4KB 为单位，刷脏页中途断电会出现“页写断裂（Partial Page Write）”，物理偏移级的 Redo Log 无法在损坏页上重放；Doublewrite 先把完整 16KB 页顺序写入双写区，崩溃时先恢复完整基底页再重放 Redo。
  - **追问 2：数据库 ACID 能自动防止业务层并发扣款扣成负数吗？**  
    不能。先 `SELECT` 到内存判断余额再回写，并发下快照读会看到旧值导致覆盖；必须配合行锁或带前置条件的原子 `UPDATE` 才能守住业务一致性。
- **【如何引到项目上】**：EchoFrame 在 [CoinServiceImpl.coinVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CoinServiceImpl.java#L45-L95) 与 [VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L346-L433) 中用 `@Transactional(rollbackFor = Exception.class)` 保证原子回滚，并叠加联合唯一索引与条件更新扣币保障一致性。

---

### Q6. 并发事务会引发哪些问题（脏读、不可重复读、幻读）？MySQL 的 4 种隔离级别分别怎么解决？（★★★）
- **【直接背诵版】**：并发事务有三类典型异常：**脏读**（读到未提交数据）、**不可重复读**（同事务两次读同一行值变了，源于 `UPDATE`）和**幻读**（同事务按同条件查行数变了，源于 `INSERT`/`DELETE`）。对应 4 种隔离级别：1. **读未提交（RU）**：三类问题都存在；2. **读已提交（RC）**：每次读建新 ReadView，解决脏读，仍可能不可重复读和幻读；3. **可重复读（RR，InnoDB 默认）**：复用首次 ReadView 解决脏读和不可重复读，并在 InnoDB 中用 MVCC + Next-Key Lock **避免绝大多数幻读**（但混用快照读与当前读等边界仍可能出现幻影行）；4. **串行化（Serializable）**：强制读写加锁串行，消除三类问题但吞吐极低。
- **【面试官追问与深挖】**：
  - **追问 1：不可重复读和幻读的核心区别是什么？**  
    不可重复读聚焦“已有记录的列值被改”，行锁或 MVCC 即可处理；幻读聚焦“查询范围内的记录条数增减”，只锁已有行挡不住新插入，当前读必须加间隙锁（Gap Lock）。
  - **追问 2：Oracle 默认 RC，为什么 MySQL InnoDB 默认选 RR？**  
    历史原因是 MySQL 早期 Binlog 默认 `STATEMENT` 格式，RC 下提交顺序与语句顺序易错位导致主从不一致；虽然后来默认改成了 `ROW` 格式，但为兼容生态 InnoDB 仍保持默认 RR。
- **【如何引到项目上】**：EchoFrame 常规业务沿用默认 RR，高并发弹幕批写则在 [BulletIngestionService.persistBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L32) 中显式切到 `Isolation.READ_COMMITTED` 并配合 `compose.yaml` 的 `--binlog-format=ROW` 来降低间隙锁竞争。

---

### Q7. MVCC 的底层实现原理是什么？RC 和 RR 下的 ReadView 有什么区别？（★★★）
- **【直接背诵版】**：MVCC（多版本并发控制）让普通读不加锁、读写互不阻塞，核心靠**隐藏列、Undo Log 版本链和 ReadView**三部分协同。1. 聚簇索引每行带有隐藏列 `DB_TRX_ID`（6B，最近修改事务 ID）和 `DB_ROLL_PTR`（7B，指向旧版本 Undo Log 的指针；无主键时另有 6B `DB_ROW_ID`）。2. 每次修改行会把旧版本写入 Undo Log 并串成**版本链**。3. 快照读时生成 **ReadView**，记录当前活跃事务列表 `m_ids`、最小活跃 ID `min_trx_id`、下一个待分配 ID `max_trx_id` 与自身 `creator_trx_id`：顺版本链查找，若 `trx_id` 等于自己或 `< min_trx_id` 可见，`>= max_trx_id` 不可见，落中间则在 `m_ids` 内不可见、不在则可见。**RC 与 RR 区别仅在 ReadView 时机**：RC 每次 `SELECT` 重建，RR 仅首次快照读创建并复用至事务结束。
- **【面试官追问与深挖】**：
  - **追问 1：`START TRANSACTION` 会立刻生成 ReadView 吗？**  
    不会，默认到第一条快照读 `SELECT` 时才生成；只有显式执行 `START TRANSACTION WITH CONSISTENT SNAPSHOT` 才会立刻创建。
  - **追问 2：二级索引没有 `DB_TRX_ID`，MVCC 怎么支持覆盖索引？**  
    二级索引页头存有该页最近修改的 `PAGE_MAX_TRX_ID`：若 `ReadView.min_trx_id > PAGE_MAX_TRX_ID`，整页记录必然对当前事务可见，直接覆盖返回；否则必须回表查聚簇索引版本链校验。
  - **追问 3：Undo 版本链会无限变长吗？**  
    后台 Purge 线程会回收不再被任何活跃 ReadView 引用的历史版本；但线上长事务长期占着旧 ReadView 会阻塞 Purge，导致回滚段膨胀。
- **【如何引到项目上】**：[BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L31-L65) 切到 `READ_COMMITTED` 后，事务内查 `deleted_bullet` 和 `bullet` 每次都拿到新 ReadView，能及时看到其他事务刚提交的弹幕与删弹幕墓碑。

---

### Q8. 什么是快照读和当前读？InnoDB 在 RR 隔离级别下怎么处理幻读，有哪些边界？（★★★）
- **【直接背诵版】**：InnoDB 的读分为两类：**快照读**是不加锁的普通 `SELECT`，读 MVCC 历史快照，不阻塞写；**当前读**是读最新已提交版本并加锁，包括 `SELECT ... FOR UPDATE`、`FOR SHARE` 以及所有 `INSERT`/`UPDATE`/`DELETE`。RR 下 InnoDB 分场景应对幻读：1. 纯快照读靠事务首次生成的 ReadView 复用，看不到后续新插入的行；2. 纯当前读靠给扫描区间加 **Next-Key Lock（行锁 + 间隙锁）** 阻止其他事务插入新行。但 **RR 在混用场景下仍有边界**：若事务 A 先快照读，事务 B 插入新行并提交，事务 A 接着对该新行执行 `UPDATE`（当前读），把该行 `DB_TRX_ID` 改成了自己，随后再快照读就能看到这条“幻影行”；先快照读再 `FOR UPDATE` 也会直接读到新行。
- **【面试官追问与深挖】**：
  - **追问 1：为什么 `UPDATE` 和 `DELETE` 必须走当前读？**  
    若基于旧快照修改会直接覆盖其他事务已提交的最新变更（丢失更新），因此写操作定位目标行时必须读最新已提交版本并加 X 锁。
  - **追问 2：业务在 RR 下怎么规避“先快照读再当前读”的幻读？**  
    事务开头就统一用 `SELECT ... FOR UPDATE` 进入当前读加锁，或把防重与状态流转下沉到唯一索引和带条件原子 `UPDATE`。
- **【如何引到项目上】**：[BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L52) 与 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86-L97) 均先对 `video` 主键执行 `SELECT ... FOR UPDATE` 当前读协调弹幕写与删，再配合 `deleted_bullet` 墓碑拦截旧消息重放。

---

### Q9. Redo Log、Undo Log 和 Binlog 三类日志分别起什么作用？为什么需要两阶段提交（2PC）？（★★★）
- **【直接背诵版】**：三类日志各司其职：1. **Redo Log** 是 InnoDB 层的物理页修改日志，循环写，靠 WAL 保证事务**持久性**与崩溃恢复；2. **Undo Log** 是 InnoDB 层的逻辑反向日志，保证回滚**原子性**并串起 **MVCC 版本链**；3. **Binlog** 是 Server 层的逻辑归档日志，追加写，用于**主从复制**与数据恢复。事务提交必须用**两阶段提交（2PC）**来保证 Redo 与 Binlog 逻辑一致：先写 Redo 刷盘标为 `PREPARE`，再写 Binlog 刷盘，最后标 Redo `COMMIT`。若不用 2PC，先写 Redo 宕机会导致主库有数据从库丢数据，先写 Binlog 宕机会导致主库没数据从库多数据；用 2PC 后，重启若见 Redo 处于 `PREPARE` 就按 XID 查 Binlog，完整则补提交，不完整则回滚。
- **【面试官追问与深挖】**：
  - **追问 1：“双 1 配置”是什么？调低了有什么风险？**  
    指 `innodb_flush_log_at_trx_commit = 1`（每次提交 Redo 实时 `fsync`）和 `sync_binlog = 1`（每次提交 Binlog 实时 `fsync`）。调低可换取更高吞吐，但宿主机掉电时可能丢失最近若干已提交事务。
  - **追问 2：每次提交都刷盘，性能不会很差吗？**  
    InnoDB 支持**组提交（Group Commit）**，高并发下会把同一时间窗内多个提交事务的 Redo 和 Binlog 合并为一次磁盘 `fsync`，大幅摊薄 I/O 成本。
  - **追问 3：MySQL 8.0 对 Redo Log 配置有何改进？**  
    8.0.30 引入 `innodb_redo_log_capacity` 支持在线动态扩缩 Redo Log 总容量，替代旧版需重启修改的 `innodb_log_file_size`。
- **【如何引到项目上】**：EchoFrame 在 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L7) 开启 `--log-bin=mysql-bin --binlog-format=ROW` 供 [CanalClient.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L88-L109) 订阅同步 Redis 与 ES，底层正是靠 2PC 保障已提交事务与下游 Binlog 一致。

---

### Q10. InnoDB 有哪些锁？行锁、间隙锁（Gap Lock）、临键锁（Next-Key Lock）、意向锁、插入意向锁分别是什么？（★★★）
- **【直接背诵版】**：按粒度分为表级锁与行级锁，InnoDB 最常考五种锁：1. **意向锁（IS/IX）**：表级锁，给行加 S/X 锁前引擎自动先加表级 IS/IX，让表级操作快速感知表内是否已有行锁，避免逐行检查，且意向锁不与行锁互斥；2. **记录锁（Record Lock）**：锁单条索引记录，S/X 互斥；3. **间隙锁（Gap Lock）**：仅 RR 及以上生效，锁索引间的**开区间 `(a, b)`** 阻止插入，注意 Gap Lock 彼此兼容；4. **临键锁（Next-Key Lock）**：Record + Gap 的组合，锁**前开后闭区间 `(a, b]`**，是 RR 默认行锁单位；5. **插入意向锁（Insert Intention Lock）**：`INSERT` 时在插入点加的轻量间隙锁，彼此兼容但会被已有 Gap Lock 阻塞。
- **【面试官追问与深挖】**：
  - **追问 1：为什么两个事务都能拿到同一区间的 Gap Lock 反而容易死锁？**  
    因为 Gap Lock 互不阻塞：A、B 同时拿到 `(10, 20)` 的 Gap Lock 后，A 试图插 15（需插入意向锁，被 B 的 Gap Lock 挡住），B 试图插 16（被 A 的 Gap Lock 挡住），立即成环死锁。
  - **追问 2：InnoDB 的行锁到底是加在行数据上还是索引上？**  
    加在**索引项**上。走二级索引加 X 锁会先锁二级索引再回表锁聚簇索引；若无可用索引或索引失效，RR 下扫描聚簇索引会锁住全表所有记录与间隙。
- **【如何引到项目上】**：高并发弹幕写入若停留在 RR，查插混用易叠加 Gap Lock 与插入意向锁争抢，因此 [BulletIngestionService.persistBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L36) 显式降级为 `READ_COMMITTED` 以关闭常规范围查询的间隙锁。

---

### Q11. `SELECT ... FOR UPDATE` 的加锁范围是什么？MySQL 死锁怎么产生、怎么排查和缓解？（★★★）
- **【直接背诵版】**：`FOR UPDATE` 是排他当前读，加锁范围取决于**隔离级别和索引**。默认 RR 下以 Next-Key Lock 为基本单位、访问到的索引对象才加锁，核心退化规则是：1. **唯一索引等值查询**：命中退化为仅锁该行的 **Record Lock**，未命中退化为锁所在区间的 **Gap Lock**；2. **非唯一索引等值查询**：命中行加 **Next-Key Lock**，向右扫到第一个不满足条件的边界退化为 **Gap Lock**；3. **无索引或索引失效**：扫描聚簇索引，RR 下等效锁整张表（RC 下不匹配行会在过滤后提前释放）。死锁源于多事务持锁循环等待；排查先执行 `SHOW ENGINE INNODB STATUS` 看 `LATEST DETECTED DEADLOCK` 定位双方 SQL 与锁信息；缓解靠**统一加锁顺序、拆小事务、走精准主键/唯一索引、按需切 RC**。
- **【面试官追问与深挖】**：
  - **追问 1：发生死锁后 MySQL 会一直卡死吗？**  
    默认开启死锁检测（`innodb_deadlock_detect = ON`），通过等待图检出环路后会主动回滚 **Undo 日志量更少**的事务并抛 `1213` 错误；仅在极端热点行把检测 CPU 打满时，才评估关闭检测并调小 `innodb_lock_wait_timeout`（默认 50s）。
  - **追问 2：MySQL 8.0 给 `FOR UPDATE` 新增了哪些实用特性？**  
    新增 `FOR UPDATE NOWAIT`（拿不到锁立刻报错）和 `FOR UPDATE SKIP LOCKED`（跳过已锁行，常用于轻量任务队列并发领单）。
  - **追问 3：`INSERT ... ON DUPLICATE KEY UPDATE` 为什么高并发也可能死锁？**  
    表存在多个唯一键或在 RR 下高频冲突时，唯一键冲突检测涉及 S 锁向 X 锁升级与间隙保护，多事务交叉等待易触发死锁。
- **【如何引到项目上】**：EchoFrame 在 [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L46-L56) 用 `TreeSet<Long>` 按 `video_id` 升序对 `video` 主键执行 `FOR UPDATE`，并与 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L86-L88) 统一先锁 `video` 主键——有序加锁能显著降低交叉锁竞争风险（严谨口径：是降低风险，不能据此承诺无死锁）。

---

### Q12. 用 `EXPLAIN` 分析 SQL 时，最核心要看哪些字段（`type`、`key`、`rows`、`Extra`）？（★★★）
- **【直接背诵版】**：读 `EXPLAIN` 抓最核心的四组字段即可快速判断 SQL 好坏：1. **`type`（访问类型）**：从优到劣依次为 `system > const`（主键/唯一键常量等值）`> eq_ref`（关联主键/唯一键）`> ref`（非唯一索引等值）`> range`（范围扫描）`> index`（全索引扫描）`> ALL`（全表扫描），核心线上 SQL 至少要达到 `range` 或 `ref`；2. **`possible_keys`、`key` 与 `key_len`**：看实际命中的索引，并用 `key_len` 字节数精确推算联合索引命中了前几列；3. **`rows` 与 `filtered`**：评估引擎估算扫描行数与过滤占比；4. **`Extra`**：看到 `Using index`（覆盖索引）和 `Using index condition`（ICP）是正向信号，看到 `Using filesort`（额外排序）或 `Using temporary`（临时表）则是重点优化信号。
- **【面试官追问与深挖】**：
  - **追问 1：怎么通过 `key_len` 判断联合索引命中了几列？**  
    按列类型字节累加：如 `INT NOT NULL` 4B、`BIGINT NOT NULL` 8B、`VARCHAR(10) utf8mb4 NULL` 为 `10×4 + 2(变长) + 1(NULL标记) = 43B`，比对 `key_len` 即可算出在哪个列截断。
  - **追问 2：`EXPLAIN` 是估算值，怎么拿到真实执行耗时？**  
    MySQL 8.0.18+ 支持 **`EXPLAIN ANALYZE`**，会真实执行 SQL 并输出每个算子的实际行数（actual rows）、循环次数和毫秒级耗时（线上慎用于写语句或超大慢查）。
- **【如何引到项目上】**：对比 EchoFrame 两条 SQL：[BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23-L25) 走 `idx_bullet_video_playback` 命中 `range` 且免去 `filesort`；而 [VideoMapper.xml](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L33-L43) 的 `selectVideoWithStats` 按 `is_delete=0 AND status=2 ORDER BY create_time ASC` 查询但当前未建对应联合索引（源码事实），数据量增长后易出现 `ALL + Using filesort`（工程推断）。

---

### Q13. 深度分页（`LIMIT 100000, 20`）为什么慢？有哪些优化方案（游标分页、延迟关联）？（★★★）
- **【直接背诵版】**：`LIMIT 100000, 20` 之所以越翻越慢，是因为 MySQL 不是直接跳过前 10 万条，而是先扫描并回表取出前 **100020 条**完整记录交给 Server 层，再把前 100000 条全部丢弃、只留最后 20 条，无效回表和磁盘 I/O 随页码线性暴涨。主流优化有四招：1. **游标分页（Keyset Pagination，最优）**：携带上一页末尾的有序键改为 `WHERE (t, id) > (?, ?) ORDER BY t, id LIMIT 20`，直接定位 B+ 树起点，性能稳定，缺点是不支持随机跳页；2. **延迟关联**：必须跳页时，先用覆盖索引子查询 `SELECT id ... LIMIT 100000, 20` 拿 20 个主键，再 `JOIN` 原表只回表 20 次；3. **限制最大页数**：业务层截断极深翻页；4. **用 `LIMIT N+1` 替代 `COUNT(*)`**：多查 1 条判断是否有下一页。
- **【面试官追问与深挖】**：
  - **追问 1：游标分页只按时间列 `playback_time > ?` 有什么坑？**  
    同一播放时间点可能有多条弹幕，只用 `>` 会漏掉同时间点的其余记录，用 `>=` 又会重复；必须拼接唯一主键构成复合游标 `(playback_time > ?) OR (playback_time = ? AND bullet_id > ?)` 保证严格全序。
  - **追问 2：延迟关联翻到第 1000 万行还快吗？**  
    依然会慢。它只是把 100 万次随机回表降到 20 次，但子查询仍要顺序扫完 100 万条二级索引项；海量深翻应优先游标分页或引入 ES。
- **【如何引到项目上】**：EchoFrame 的 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16-L31) 正是按 60 秒窗口 + `(playback_time, bullet_id)` 复合游标 + `LIMIT 501` 走 `idx_bullet_video_playback` 消除深分页和 `COUNT(*)`，且仅缓存首页；而 [VideoServiceImpl.getVideoList()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L168-L185) 仍用传统 `OFFSET` 分页，面试时可客观对比这两处设计与改造思路。

---

### Q14. 高并发下如何防重复插入？为什么不能只靠“先查再插”？（联合唯一索引防重）（★★★）
- **【直接背诵版】**：防并发重复插入的核心结论是：**业务层判重只用来快速拦截，最终一致性必须由数据库唯一索引（`UNIQUE KEY`）兜底**。只靠“先 `SELECT exists` 再 `INSERT`”在高并发下一定会漏放：一方面存在竞态窗口，两个请求同时查到“不存在”后一起插入；另一方面在 RR/RC 下普通 `SELECT` 是 MVCC 快照读，看不到另一未提交事务刚插的数据，也不会互斥阻塞。正确做法有三步：1. 在业务维度建**联合唯一索引**（如 `(user_id, video_id)`）；2. 业务层先做轻量判重，实际落库直接 `INSERT` 并捕获 `DuplicateKeyException` 转为幂等或“已操作”提示；3. 若表含逻辑删除，不能只建 `(user_id, video_id)`，需改为 `(user_id, video_id, delete_token)`（未删为 0，删后置为主键 ID）或物理删除配墓碑表。
- **【面试官追问与深挖】**：
  - **追问 1：加了 Redis 分布式锁还需要建数据库唯一索引吗？**  
    必须建。分布式锁存在超时过期、GC 停顿或主从切换丢锁等边界，只能削减冲突；唯一索引由存储引擎原子校验，是数据不重的最后一道防线。
  - **追问 2：老表里已经有重复数据，线上怎么安全补加联合唯一索引？**  
    先停写或切窗口，归档并清理重复行、对账退还关联余额并重算统计，再执行 `ALTER TABLE ... ADD UNIQUE KEY`（注意 MySQL DDL 会隐式提交，需把数据修复事务与 DDL 分开做幂等保护）。
- **【如何引到项目上】**：EchoFrame 的 `like`/`favorite`/`coin` 三表均建了 `(user_id, video_id)` 联合唯一索引（[business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L25-L72)），并在 [LikeServiceImpl.likeVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/LikeServiceImpl.java#L81-L86)、[FavoriteServiceImpl.favoriteVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/FavoriteServiceImpl.java#L90-L95) 与 [CoinServiceImpl.coinVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CoinServiceImpl.java#L74-L79) 捕获 `DuplicateKeyException`；迁移脚本 [20261112_interaction_uniqueness.sql](../../EchoFrame/deploy/site/migrations/20261112_interaction_uniqueness.sql#L57-L80) 还完整处理了历史去重、退币与对账后再建索引。

---

### Q15. 什么是悲观锁和乐观锁？高并发扣减余额/库存如何用条件更新防超卖和扣成负数？（★★★）
- **【直接背诵版】**：**悲观锁**默认冲突常发生，读时就用 `SELECT ... FOR UPDATE` 锁住行直到事务提交，适合写冲突密集或多表强约束场景；**乐观锁**默认冲突少，读不加锁，更新时带 `WHERE version = old_version`（CAS 思想），若影响行数为 0 则判定并发冲突并重试或失败，适合读多写少、希望缩短持锁时间的场景。对于余额或库存扣减，工程上最常用**带业务条件的原子更新**：直接执行 `UPDATE account SET balance = balance - 1 WHERE user_id = ? AND balance >= 1`。它利用 InnoDB 行锁自动串行化同一行的并发修改，并在当前读里原子校验余额下限，若 `affectedRows == 0` 立即抛异常回滚，避免“读到内存算完再回写”造成超卖或负余额。
- **【面试官追问与深挖】**：
  - **追问 1：热点商品每秒上万次扣减，单纯 `WHERE version = ?` 乐观锁有什么问题？**  
    所有并发请求读到同一个 `version`，最终只有 1 个成功，其余全部失败白跑，重试还会形成活锁风暴；应改为不绑版本号的条件更新 `WHERE stock >= ?`，或配合 Redis 预扣减与分段库存桶打散热点行。
  - **追问 2：取消点赞并发两次请求进来，怎么防点赞数多扣或扣成负数？**  
    先执行明细表 `DELETE` 并校验实际删除行数 `== 1`，只有真正删掉行的请求才执行 `UPDATE video_stats SET like_count = like_count - 1 WHERE video_id = ? AND like_count > 0`。
- **【如何引到项目上】**：EchoFrame 落地了多处条件更新与乐观围栏：投币扣减用 `setSql("coin_count = coin_count - 1").eq(userId).gt(coinCount, 0)` 防负币（[CoinServiceImpl.coinVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CoinServiceImpl.java#L89-L91)、[VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L417-L419)）；取消点赞校验删行成功后带 `gt(likeCount, 0)` 扣减（[LikeServiceImpl.cancelLikeVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/LikeServiceImpl.java#L114-L123)）；每日领币用日期条件单条原子更新防并发多领（[DailyOnlineReward.visit()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/DailyOnlineReward.java#L29-L36)）。

---

### 第二梯队：高频重点（★★，Q16 ~ Q25）

### Q16. 一条 SQL 查询/更新语句在 MySQL 内部是如何执行的？（逻辑架构）（★★）
- **【直接背诵版】**：MySQL 分为 **Server 层**和**存储引擎层**。一条查询 SQL 依次经过四步：1. **连接器**：处理 TCP 连接、鉴权和长连接管理（`wait_timeout`）；2. **分析器**：词法与语法分析校验 SQL 并构建语法树（MySQL 8.0 已彻底移除查询缓存）；3. **优化器**：基于成本选择索引与 `JOIN` 顺序生成执行计划；4. **执行器**：验权后调用存储引擎接口逐行扫描并返回结果。若是 `UPDATE` 等写语句，前半程相同，进入 InnoDB 后先从 Buffer Pool 取目标页，写 Undo Log、在内存改脏页，再走**两阶段提交**写 Redo Log（Prepare）→ Server 层写 Binlog → 标 Redo Commit，脏页由后台线程异步刷盘。
- **【面试官追问与深挖】**：
  - **追问 1：MySQL 8.0 为什么移除了查询缓存（Query Cache）？**  
    查询缓存按整表失效，表上只要有任意一次写操作就会清空整表缓存，写多场景命中率极低且受全局缓存锁拖累，弊大于利。
  - **追问 2：长连接过多为什么可能导致 MySQL OOM？**  
    执行中申请的临时内存挂在连接对象上，连接断开才彻底释放；工程上需用连接池控上限，配 `maxLifetime` 或 `mysql_reset_connection` 定期重置，并合理设 `max_connections`。
- **【如何引到项目上】**：EchoFrame 在 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L7) 配了 `--max-connections=60` 与 `--innodb-buffer-pool-size=96M`，并在 [application.yml](../../EchoFrame/src/main/resources/application.yml#L7) 开启 `rewriteBatchedStatements=true`，让 [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L99-L100) 的批量 `INSERT` 合并协议交互，减少连接与解析往返。

---

### Q17. 为什么某些高并发批量写入场景会主动把隔离级别从 RR 降级为 `READ_COMMITTED`？（★★）
- **【直接背诵版】**：高并发写入场景主动从 RR 降级为 `READ_COMMITTED`，核心是为了**缩小锁范围、缩短持锁时间、降低死锁概率**。具体有三点收益：1. **禁用常规间隙锁**：RC 下除唯一键冲突检查等极少数场景外，不对普通扫描加 Gap Lock 与 Next-Key Lock，大幅缓解多事务同区间插入引发的间隙锁冲突；2. **不匹配行锁提前释放**：`UPDATE`/`DELETE` 扫到不满足 `WHERE` 的行，RR 会持锁到事务提交，而 RC 在 Server 层过滤后立即释放；3. **半一致性读（Semi-Consistent Read）**：`UPDATE` 遇被锁行时，RC 先读最新已提交版本，若不匹配 `WHERE` 直接跳过不阻塞。前提是配合 `binlog_format=ROW` 保证复制一致（MySQL 8.0 默认已是 ROW）。
- **【面试官追问与深挖】**：
  - **追问 1：切到 RC 后，就完全不会出现 Gap Lock 或死锁了吗？**  
    不是。RC 下外键检查或唯一键重复冲突检测仍会加短暂间隙保护；且两事务按相反顺序更新两行主键时，即使在 RC 下依然会形成行锁死锁。
  - **追问 2：降级到 RC 有什么代价？哪些场景不适合降级？**  
    代价是同事务内两次普通 `SELECT` 可能出现不可重复读；财务对账、多表快照报表等要求全事务静态一致视图的读场景适合保持 RR，短平快高并发写更适合 RC。
- **【如何引到项目上】**：EchoFrame 的弹幕批写 [BulletIngestionService.persistBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L36) 显式标注 `@Transactional(isolation = Isolation.READ_COMMITTED, rollbackFor = Exception.class)`，结合 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L27-L102) 按视频攒批最多 50 条写库与 `--binlog-format=ROW`，在保证幂等的同时降低锁竞争。

---

### Q18. Binlog 有哪三种格式（`STATEMENT`、`ROW`、`MIXED`）？为什么 Canal 必须要求 `ROW` 模式？（★★）
- **【直接背诵版】**：Binlog 有三种格式：1. **`STATEMENT`**：记原始 SQL，日志体积小，但遇到 `NOW()`、`UUID()` 或无序 `LIMIT` 更新时主从极易不一致，且不能安全配合 RC；2. **`ROW`（MySQL 5.7.7+/8.0 默认）**：记录每行修改前后的完整字段镜像（Before/After Image），行级精确、与隔离级别和函数无关，缺点是全表大批量更新时日志体积大；3. **`MIXED`**：常规走 `STATEMENT`，不确定语句自动切 `ROW`。**Canal 同步必须用 `ROW` 模式**，因为 Canal 伪装成从库解析变更刷新 Redis/ES，需要直接拿到每条受影响记录的主键及修改前后列值；`STATEMENT` 只有抽象 SQL 文本，下游无法凭空还原改了哪些行和具体字段值。
- **【面试官追问与深挖】**：
  - **追问 1：`binlog_row_image` 参数对 Canal 有什么影响？**  
    可选 `FULL`（默认，记整行前后镜像）、`MINIMAL`（只记主键和变更列）和 `NOBLOB`。若 Canal 处理 `UPDATE` 需要读取未改动列（如拼装完整 ES 文档），通常需保持 `FULL`。
  - **追问 2：`ROW` 模式下一次性更新 50 万行有什么风险？**  
    单事务产生数百 MB 级 Binlog，容易打满磁盘 I/O 与网络带宽并拖垮从库和 Canal 消费延迟；线上大批量订正必须拆成每批千行级别小步执行。
- **【如何引到项目上】**：EchoFrame 在 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L7) 配置了 `--server-id=67 --log-bin=mysql-bin --binlog-format=ROW`，[CanalClient.handleMessage()](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L186-L246) 靠 `AfterColumns` 批内合并高频 `video_stats` 更新，遇到 `video` 或非 `UPDATE` 事件先 `flushStats` 作顺序屏障，删除事件读 `BeforeColumns` 同步删 ES。

---

### Q19. InnoDB 与 MyISAM 有哪些核心区别？为什么线上几乎全部使用 InnoDB？（★★）
- **【直接背诵版】**：核心差异在五个方面：1. **事务与崩溃恢复**：InnoDB 支持完整 ACID 事务与 Redo Log 崩溃安全恢复；MyISAM 不支持事务，宕机易损表；2. **锁粒度与并发**：InnoDB 支持行级锁与 MVCC，读写互不阻塞；MyISAM 仅支持表级锁，一写锁全表；3. **索引存储**：InnoDB 为聚簇索引，数据与主键索引同存在 `.ibd` 文件；MyISAM 为非聚簇索引，数据（`.MYD`）与索引（`.MYI`）分离，叶子存磁盘行地址；4. **外键**：InnoDB 支持，MyISAM 不支持；5. **`COUNT(*)`**：MyISAM 缓存表总行数（无 `WHERE` 时 O(1)），InnoDB 因 MVCC 需实时扫索引。线上业务普遍要求并发和数据安全，因此 MySQL 5.5 起默认 InnoDB，8.0 连系统表也已全部迁入 InnoDB。
- **【面试官追问与深挖】**：
  - **追问 1：MyISAM 二级索引直接存物理行地址免回表，查询是不是比 InnoDB 更快？**  
    仅在几乎不更新的静态只读表上略快；一旦频繁更新引起行移动，MyISAM 需重写该行对应的**所有**二级索引地址，写放大严重，而 InnoDB 二级索引存逻辑主键，页分裂时无需改动二级索引。
- **【如何引到项目上】**：EchoFrame 的 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L7-L194) 所有业务表统一指定 `ENGINE=InnoDB`，依靠行锁、MVCC 与事务回滚支撑弹幕批写、三连互动与上传状态流转。

---

### Q20. 主键为什么推荐自增 ID 或趋势递增雪花 ID，而不推荐无序 UUID？（★★）
- **【直接背诵版】**：根源在于 InnoDB 的**聚簇索引按主键物理有序存储**，且**所有二级索引都会冗余存主键**。1. **页分裂与碎片**：自增 ID 或趋势递增雪花 ID 总是在 B+ 树页尾顺序追加，写满直接开新页；无序 UUID 会随机插入中间已满的数据页，频繁触发 **Page Split（页分裂）**、数据搬迁与页内碎片，同时拉低 Buffer Pool 命中率。2. **二级索引膨胀**：`BIGINT` 仅 8 字节，标准 `CHAR(36)` UUID 占 36 字节（`utf8mb4` 更大）；若表有多个二级索引，每个叶子项都多存一份主键，会显著膨胀索引体积、减小单页扇出。3. **分布式取舍**：单库用 `BIGINT AUTO_INCREMENT`，分布式或防爬取场景优选 64 位趋势递增 Snowflake ID 或 UUIDv7。
- **【面试官追问与深挖】**：
  - **追问 1：对外接口为什么常避免直接暴露自增主键？**  
    容易被按 `id + 1` 遍历爬取或推算业务日增量，且后续合表/分片易冲突；通常用 Snowflake ID 或单独的随机业务单号对外展示。
  - **追问 2：业务必须用 UUID 作主键时怎么优化？**  
    MySQL 8.0 可用 `UUID_TO_BIN(uuid, 1)` 将 36 字节字符串压成 `BINARY(16)` 并把时间段前置成近似递增，或直接采用时间有序的 UUIDv7。
- **【如何引到项目上】**：EchoFrame 按表特性区分选型：高频写的 `video`/`bullet`/`like`/`coin` 全用 `BIGINT` + Snowflake 趋势递增主键（如 [CoinServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CoinServiceImpl.java#L72-L73)）；低频、需对外防枚举的 `upload_session` 则用 `CHAR(36) ascii_bin` UUID（[business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L135-L152)）。

---

### Q21. 线上出现慢 SQL 如何完整排查和系统优化？（★★）
- **【直接背诵版】**：慢 SQL 治理遵循“**捕获定位 → 计划剖析 → 锁与资源排查 → 分层优化**”四步闭环：1. **定位**：开慢查询日志（`slow_query_log = ON`、`long_query_time` 如 0.5~1s），结合 `pt-query-digest` 或 APM 找出总耗时 Top SQL；2. **剖析**：用 `EXPLAIN` / 8.0 `EXPLAIN ANALYZE` 核查是否全表扫、索引失效、扫描行数过大、高频回表或出现 `Using filesort`/`Using temporary`；3. **排阻塞**：若简单 SQL 偶发变慢，用 `SHOW PROCESSLIST`、`innodb_trx` 和 `data_lock_waits` 排查长事务、热点行锁、MDL 锁及磁盘/Buffer Pool 抖动；4. **优化**：优先改 SQL 与补联合/覆盖索引，仍达单机上限再做热点读缓存、热点写异步聚合、读写分离或冷热归档。
- **【面试官追问与深挖】**：
  - **追问 1：主键等值查询 `WHERE id = ?` 为什么偶尔也会变慢？**  
    常见四因：① 等大表 DDL 的 MDL 锁；② 当前读等其他事务行锁；③ 长事务导致 MVCC Undo 版本链极长；④ Buffer Pool 脏页集中刷盘引起 I/O 抖动。
  - **追问 2：加索引并非越多越好，要权衡什么？**  
    每多一个二级索引都会增加 `INSERT`/`UPDATE`/`DELETE` 的写放大与内存占用，还可能干扰优化器选计划；一般单表控制在 5 个以内，优先用联合索引复用。
- **【如何引到项目上】**：复盘源码有两个真实切入点：一是 [VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198-L220) 在查 Redis 前就先查 `video` 并同步 `UPDATE video_stats SET view_count = view_count + 1`（源码事实），热门视频易出现热点行竞争，若改为 Redis 异步批量汇总则需权衡延迟与宕机丢数风险（优化推演，未实现）；二是 [VideoMapper.xml](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L33-L43) 首页分页缺 `(is_delete, status, create_time)` 索引，可针对性优化。

---

### Q22. 什么是长事务？长事务有哪些危害，工程上如何避免？（★★）
- **【直接背诵版】**：长事务是开启后长时间不提交的事务，危害极大：1. **锁阻塞雪崩**：行锁和间隙锁直到提交才释放，长事务占锁会迅速拖住竞争请求、打满应用线程池；2. **Undo Log 膨胀**：长事务持有旧 ReadView 导致 Purge 无法回收历史版本，回滚段暴涨且拖慢 MVCC 查询；3. **耗尽连接池**：事务全程独占连接，并发稍高即报错；4. **回滚慢与主从延迟**：大修改回滚耗时极长，集中提交也会卡住从库重放。治理核心是“**短事务 + 外部 I/O 剥离**”：绝不在 `@Transactional` 内调远程 HTTP/RPC 或对象存储；改用编程式事务 `TransactionTemplate` 缩小边界并配超时；大批量操作拆小批；定期巡检 `information_schema.innodb_trx`。
- **【面试官追问与深挖】**：
  - **追问 1：为什么在 `@Transactional` 里调对象存储或 RPC 除了占连接，还有一致性风险？**  
    外部调用成功后若本地数据库回滚，外部副作用无法随 DB 自动回滚，导致状态分裂；应改用“状态机抢占 → 事务外执行外部 I/O → 二次短事务校验推进”。
  - **追问 2：线上怎么快速定位运行超过 60 秒的长事务？**  
    查 `SELECT * FROM information_schema.innodb_trx WHERE TIME_TO_SEC(TIMEDIFF(NOW(), trx_started)) > 60;` 获取事务 ID、线程 ID 与持锁信息。
- **【如何引到项目上】**：EchoFrame 的大文件合并 [UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L18-L84) 是典型反长事务实践：用 `TransactionTemplate`（超时 5 秒）先短事务置 `MERGING`、递增 `fence` 并申请 5 分钟 `lease_until`；接着在**事务外**调用耗时的 MinIO `objects.compose()`；完成后再开短事务校验 `fence` 和租约才置 `COMPLETE`。

---

### Q23. MySQL 主从复制的原理是什么？主从延迟怎么产生、怎么治理？（★★）
- **【直接背诵版】**：MySQL 默认基于 Binlog 异步主从复制，靠三个线程协作：1. 主库提交事务写 **Binlog**；2. 主库 **Binlog Dump 线程**把增量 Binlog 推送给从库 **I/O 线程**，顺序写入从库 **Relay Log**；3. 从库 **SQL 线程**重放 Relay Log 追平主库。主从延迟常由主库高并发写而从库重放慢、主库大事务/大表 DDL、从库硬件弱或承接重分析查询以及网络抖动引起。治理方案包括：1. 开启并行复制（MySQL 5.7 `LOGICAL_CLOCK`、8.0 `WRITESET` 基于无冲突行写集并行）；2. 拆分大事务与批量更新；3. 业务按一致度路由——写后立刻读、核心余额等强制走主库或借 Redis 短标记路由主库，普通列表容忍短暂最终一致；4. 需防主库宕机丢数据时启用**半同步复制**。
- **【面试官追问与深挖】**：
  - **追问 1：半同步复制的 `AFTER_SYNC` 和 `AFTER_COMMIT` 有什么区别？**  
    5.7+ 默认推荐 `AFTER_SYNC`（无损复制）：主库写完 Binlog 并收到至少一个从库落盘 Relay Log 的 ACK 后，才在主库引擎提交可见，避免主库刚提交被读到却宕机导致从库无此数据的不一致。
  - **追问 2：GTID 复制相比传统文件名+位点复制强在哪？**  
    GTID 给每个事务分配全局唯一 `server_uuid:trx_no`，主从切换时从库开 `AUTO_POSITION=1` 自动计算差集续传，省去人工找新主 Binlog 偏移的易错过程。
- **【如何引到项目上】**：EchoFrame 当前虽为单主实例，但 [CanalClient.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L88-L109) 复用的正是主从 Binlog Dump 协议，同样面临“落库到刷新 Redis/ES”的异步延迟；项目通过 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L20-L30) 的 `bullet_revision` 与 [VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L213-L217) 的 `sourceVersion` 校验防止读到旧缓存。

---

### Q24. InnoDB Buffer Pool、Change Buffer 和 Doublewrite Buffer 各自解决什么问题？（★★）
- **【直接背诵版】**：三者分别解决 InnoDB 的**读性能、二级索引写放大和刷盘安全性**：1. **Buffer Pool**：核心内存池（默认 128MB，线上常配物理内存 60%~80%），按 16KB 页缓存数据与索引；采用**改进 LRU**（Young 热区 5/8 + Old 冷区 3/8），新页先进 Old 区，停留超 `innodb_old_blocks_time`（默认 1000ms）再次被访问才晋升 Young 区，防止全表扫描把热数据挤出内存。2. **Change Buffer**：更新**非唯一二级索引**且页不在内存时，先暂存修改、待后续读页或后台 Merge，合并多次随机磁盘 I/O；唯一索引因需判重不能用。3. **Doublewrite Buffer**：刷脏页前先顺序写双写区，防 16KB 页在 4KB OS 写中途断电产生页断裂，保障崩溃恢复可用。
- **【面试官追问与深挖】**：
  - **追问 1：什么场景适合调大 Change Buffer，什么场景反而没收益？**  
    写多读少、写入后短期不立刻查询该索引的流水/归档类表收益最大；若写入后立刻查该索引会立即触发 Merge 读盘，反而增加维护开销。
  - **追问 2：Buffer Pool 脏页什么时候会刷盘？**  
    ① Redo Log 写满推进 Checkpoint；② Buffer Pool 空闲页不足触发淘汰；③ 后台 Page Cleaner 线程空闲刷脏；④ MySQL 正常关闭。
- **【如何引到项目上】**：EchoFrame 在 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L6-L7) 受 448MB 容器内存限制，把 `--innodb-buffer-pool-size` 显式设为 `96M`；从引擎机制推断，三连表 `UNIQUE KEY` 每次写都要判重无法走 Change Buffer，而弹幕表非唯一索引 `idx_bullet_video_playback` 写多冷读时可受益于 Change Buffer 合并随机 I/O。

---

### Q25. `COUNT(*)`、`COUNT(1)`、`COUNT(主键)` 和 `COUNT(字段)` 有什么区别？InnoDB 为什么不直接存总行数？（★★）
- **【直接背诵版】**：语义上，`COUNT(*)`、`COUNT(1)` 和 `COUNT(主键)` 统计全部满足条件的行（主键非空），`COUNT(普通字段)` 则会跳过该字段为 `NULL` 的行。性能排序通常为 **`COUNT(*) ≈ COUNT(1) > COUNT(主键) > COUNT(字段)`**：MySQL 优化器对 `COUNT(*)` 做了专门优化，不解析取值只按行累加，与 `COUNT(1)` 开销几乎相同（官方推荐写 `COUNT(*)`）；`COUNT(主键)` 需把主键传给 Server 层判非空；`COUNT(普通字段)` 若无索引且可空，既要扫表又要取值判 NULL 最慢。InnoDB 不像 MyISAM 直接存总行数，是因为支持 **MVCC**，同一时刻不同事务的 ReadView 看到的行数各不相同，不存在全库唯一静态计数，因此引擎会自动选体积最小的二级索引树扫描。
- **【面试官追问与深挖】**：
  - **追问 1：千万级大表需要展示总数怎么设计？**  
    禁止线上高频直接 `COUNT(*)`：① 建独立统计表在写事务中原子增减；② 用 Redis 计数器异步维护并定时对账；③ 仅需粗略值时读 `EXPLAIN` 或 `information_schema.TABLES` 的 `TABLE_ROWS`。
- **【如何引到项目上】**：EchoFrame 用 [video_stats](../../EchoFrame/deploy/site/business-schema.sql#L120-L132) 独立维护各项计数，并在 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23-L26) 用 `LIMIT 501` 避免分页 `COUNT(*)`；仅在低频管理链路 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L112-L116) 做了加锁重算，面对超多弹幕的爆款视频建议改为按实际删数原子扣减（源码事实 + 优化建议）。

---

### 第三梯队：大厂进阶与加分项（★，Q26 ~ Q30）

### Q26. MySQL 什么场景需要分库分表？垂直拆分和水平拆分怎么选，会带来哪些新问题？（★）
- **【直接背诵版】**：分库分表是架构兜底手段，**不宜过早拆分**，应先穷尽索引优化、缓存、冷热归档与读写分离；当单表行数达千万级或体积超数十 GB（B+ 树超 4 层、Buffer Pool 命中骤降）或单机写 IOPS/连接数到顶时再拆分。1. **垂直拆分**：按业务域拆库或把大字段/高频变动统计拆独立副表，改造成本低、能提高数据页密度并隔离热点锁，但解不了单表行数膨胀；2. **水平拆分**：按**分片键**（如 `user_id`、`video_id`）哈希或范围路由拆到多库多表，彻底打散容量和写瓶颈。水平拆分会带来五大新痛点：**全局分布式 ID、跨分片 `JOIN`/排序/分页困难、分布式事务开销大、非分片键多维查询难、以及扩容数据重迁移**。
- **【面试官追问与深挖】**：
  - **追问 1：订单表按 `user_id` 分片后，商家要按 `merchant_id` 查怎么破？**  
    主流做法是异步同步到 **ES** 承接多维检索，或建按 `merchant_id` 分片的反向索引表；若只是按 `order_id` 查，可用**基因法**把 `user_id` 分片哈希位嵌入 `order_id` 低位直接路由。
  - **追问 2：水平分表怎么降低后续扩容的数据迁移代价？**  
    提前规划足够多的逻辑分片（如 2 库 × 64 表），初期多表共实例，扩容时成倍拆库平移物理机而不改取模路由；或采用范围/一致性哈希分片。
- **【如何引到项目上】**：EchoFrame 在 [business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L90-L132) 已做**垂直分表**（把高频写的 `video_stats`/`user_stats` 从主体表拆出）并采用 Snowflake ID；若未来弹幕表 `bullet` 涨到亿级，因读写（[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L44-L102)、[BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23)）全按 `video_id` 维度组织，最自然选 `video_id` 作水平分片键（演进推演，当前单库单表）。

---

### Q27. `JOIN` 的底层执行算法有哪些（INLJ、BNL、Hash Join）？为什么建议小表驱动大表？（★）
- **【直接背诵版】**：MySQL 执行 `JOIN` 有三种核心算法：1. **INLJ（索引嵌套循环）**：被驱动表关联列有索引时，遍历驱动表每行去查被驱动表索引，复杂度 `N × log(M)`，效率最高；2. **BNL（分块嵌套循环）**：无索引时把驱动表分块装入 `join_buffer`，每扫一次被驱动表做批量内存比对（8.0.18 起等值无索引关联已被 Hash Join 取代）；3. **Hash Join（MySQL 8.0.18+）**：把驱动表放进内存建哈希表，扫一遍被驱动表 O(1) 探测匹配，超内存则分片落盘。**小表驱动大表**准确指“按 `WHERE` 过滤后参与 `JOIN` 的**结果集更小的表**作驱动表”：走 INLJ 外层循环更少，走 Hash Join 哈希表更小、不易溢出磁盘。
- **【面试官追问与深挖】**：
  - **追问 1：`LEFT JOIN` 一定把左表当驱动表吗？**  
    不一定。若 `WHERE` 子句包含右表的非空过滤条件，优化器会判定右表为 NULL 的行不可能保留，自动将 `LEFT JOIN` 转为 `INNER JOIN`，再挑过滤后更小的表做驱动。
  - **追问 2：为什么生产规范常限制超过三表 `JOIN`？**  
    连接表越多，优化器搜索最优连接顺序成本呈阶乘增长且易选偏，同时挤占稀缺的数据库 CPU/内存，且后期分库分表后跨库 `JOIN` 难以维持。
- **【如何引到项目上】**：EchoFrame 的 [VideoMapper.xml](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L56-L81) `getVideoDetails` 用 `v.video_id = #{videoId}` 把驱动集锁为 1 行，再主键 `eq_ref` 关联 `video_stats` 和 `user`；而 `getFavoriteVideoList`（[#L131-L145](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L131-L145)）在 `WHERE` 加了 `fv.user_id = #{userId}`，优化器可转为内连接并借 `uq_favorite_user_video` 由收藏表驱动回连 `video`（工程推断）。

---

### Q28. `ORDER BY` 排序底层原理是什么（全字段排序 vs `rowid` 排序）？怎么避免 `Using filesort`？（★）
- **【直接背诵版】**：当 `ORDER BY` 无法复用索引有序性时，MySQL 触发 **`Using filesort`**，在线程私有的 **`sort_buffer`** 中排序，分两种策略：1. **全字段排序**：把查询所需全部列放入 `sort_buffer`，排完直接返回，无需回表；2. **`rowid` 排序**：当单行总长超过 `max_length_for_sort_data`（默认 4096 字节）时，只把“排序列 + 主键”放入 `sort_buffer`，排完再按序回表取其余列。若数据超出 `sort_buffer_size`，则会写磁盘临时文件做**外部归并排序**，耗时大增。避免 `filesort` 靠三招：1. 将排序列放进联合索引的等值列之后，满足最左前缀；2. 保持排序方向一致（8.0 支持降序索引解决混序）；3. 避免 `SELECT *` 撑爆 `sort_buffer`。
- **【面试官追问与深挖】**：
  - **追问 1：`ORDER BY ... LIMIT 10` 会把 100 万行全排完吗？**  
    不会。MySQL 5.6+ 采用**优先队列（堆）排序优化**：只要 `LIMIT M` 较小、堆能装入 `sort_buffer`，仅维护大小为 `M` 的堆扫一遍即可，免去磁盘归并。
  - **追问 2：联合索引 `(a, b)` 在 `WHERE a IN (1, 2) ORDER BY b` 时能避免 `filesort` 吗？**  
    通常不能。虽然 `a=1` 和 `a=2` 内部各自按 `b` 有序，但整体合并后 `b` 并非全局有序，仍需额外排序。
- **【如何引到项目上】**：[BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L23) 的 `ORDER BY playback_time, bullet_id` 与 `idx_bullet_video_playback` 完全同序，天然避开 `filesort`；反观 [CreatorWorkspace.videos()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L36-L38) 按 `user_id, is_delete` 查并按 `create_time DESC, video_id DESC` 排，当前表上仅有 `idx_video_owner(user_id, is_delete)`（[business-schema.sql](../../EchoFrame/deploy/site/business-schema.sql#L117)），会触发 `filesort`，把排序列补进联合索引即可消除（工程推断 + 优化建议）。

---

### Q29. `DELETE`、`TRUNCATE`、`DROP` 有什么区别？为什么大量 `DELETE` 后磁盘空间不释放？（★）
- **【直接背诵版】**：三者定位截然不同：1. **`DELETE`** 是 DML，支持 `WHERE` 条件逐行删、写 Undo/Redo/Binlog、可回滚，不重置自增值也不释放磁盘文件空间；2. **`TRUNCATE`** 是 DDL，直接清空整表并重建表空间、重置自增计数，极快但隐式提交不可回滚；3. **`DROP`** 是 DDL，连表结构带数据一起删除，不可回滚。大量 `DELETE` 后 `.ibd` 文件体积不缩小的原因是 InnoDB 的**标记删除与空洞复用**：`DELETE` 只给记录打 `delete_mark` 标记，待无活跃 ReadView 引用后由 Purge 线程挂回页内空闲链表形成可复用的“**空洞**”，并不会立刻把空间还给 OS。真正要回收空间需执行 `ALTER TABLE t ENGINE=InnoDB`（Online DDL 重建表）；生产清大表必须按主键分批 `DELETE ... LIMIT 1000` 避免长事务与主从延迟。
- **【面试官追问与深挖】**：
  - **追问 1：用 `ALTER TABLE ... ENGINE=InnoDB` 重建大表时会全程锁表吗？**  
    MySQL 5.6+ 支持 **Online DDL（`ALGORITHM=INPLACE`）**：重建时增量写操作记入 `Row Log`，仅在开头和切表瞬间申请短暂 MDL 写锁，其余时间允许并发读写，但仍需避开高峰和长事务。
- **【如何引到项目上】**：异步消费架构下物理 `DELETE` 还有“删后旧消息重放复活”的坑：EchoFrame 在 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L92-L97) 物理删弹幕前先向 `deleted_bullet` 写指纹墓碑，由 [BulletIngestionService.writeBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L59-L73) 查墓碑拦截重放。

---

### Q30. MySQL 8.0 相比 5.7 有哪些高频底层改进？InnoDB 与 SQLite WAL 并发模型有何差异？（★）
- **【直接背诵版】**：MySQL 8.0 相比 5.7 的高频改进主要有五点：1. **彻底移除查询缓存**；2. **事务性数据字典迁入 InnoDB**，支持原子 DDL 与 `ALGORITHM=INSTANT` 秒级加列；3. **索引与优化器增强**：支持真正降序索引、不可见索引（便于灰度删索引）、直方图统计、Hash Join 与 `EXPLAIN ANALYZE`；4. **高可用与默认值升级**：默认 `utf8mb4` 与 `binlog_format=ROW`、支持 `WRITESET` 并行复制、`NOWAIT`/`SKIP LOCKED` 及 8.0.30 动态调整 Redo Log 容量；5. **默认认证改为 `caching_sha2_password`**。对比单机 **SQLite WAL** 与 **MySQL InnoDB**：两者都用 WAL 实现读写不互斥，核心差异在写并发——InnoDB 支持多客户端行级锁并发写；SQLite 是库级单写者串行写，靠 `busy_timeout` 与应用层单写者队列协调，胜在零运维与嵌入式低延迟。
- **【面试官追问与深挖】**：
  - **追问 1：不可见索引（Invisible Index）在线上怎么用于安全删索引？**  
    先 `ALTER TABLE t ALTER INDEX idx INVISIBLE` 让优化器忽略它，观察慢查监控数天无异常再 `DROP INDEX`；一旦性能回退可毫秒级改回 `VISIBLE`，免去重建大表索引的高成本。
  - **追问 2：SQLite WAL 多进程同时写超过 `busy_timeout` 会怎样？**  
    直接抛 `SQLITE_BUSY`；因此需要可靠本地持久化时，常在应用层叠加单写者租约与递增围栏号来串行化落盘并防脑裂。
- **【如何引到项目上】**：这正好串联双项目按场景选型：EchoFrame 作为多用户在线社区用 `mysql:8.0`（[compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L3-L7)）靠 InnoDB 行锁 + RC 扛高并发弹幕多写；PaperPilot 面向单机知识库研究流，采用 SQLite `PRAGMA journal_mode = WAL` + `busy_timeout` + `UNIQUE(vault_scope, idempotency_key)` + `vault_writer_lease` 租约围栏实现轻量崩溃一致写入，详见 [VaultWriteQueue._ensure_tables()](../../paperpilot/src/research/vault_write_queue.py#L189-L260)。

---

## 四、一页纸考前速记表

| 题号 | 面试高频问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| Q1 | 为何选 B+ 树而非二叉树/B 树/Hash | 16KB 页高扇出 3~4 层省磁盘 I/O，叶子双向链表利于范围扫与排序，非叶子不存数据更矮 |
| Q2 | 聚簇索引/二级索引/回表/覆盖/ICP | 聚簇存整行，二级存主键需回表；所需列全在索引即覆盖；ICP 把过滤下推引擎少回表 |
| Q3 | 联合索引与最左前缀原则 | 从最左依次匹配，等值放前范围放后，兼顾高区分度与排序，范围 `>` 后右侧不再定位 |
| Q4 | 常见索引失效场景 | 跳最左、左模糊 `%x`、列上函数/计算、隐式类型/字符集转换、`OR` 无索引列、低选择率 |
| Q5 | ACID 分别靠什么保证 | A 靠 Undo，D 靠 Redo + 双写，I 靠 MVCC + 锁，C 由前三者与约束/业务共同达成 |
| Q6 | 并发异常与 4 种隔离级别 | 脏读/不可重复读/幻读；RC 解脏读，InnoDB RR 靠 MVCC+Next-Key 避免大部分幻读 |
| Q7 | MVCC 原理与 RC/RR ReadView 差异 | 隐藏列(`TRX_ID`/`ROLL_PTR`)+Undo 版本链+ReadView 四元组；RC 每句重建，RR 首次复用 |
| Q8 | 快照读 vs 当前读与 RR 幻读边界 | 普通读走快照，写与 `FOR UPDATE` 走当前读加锁；先快照读再当前更新新行仍会见幻影行 |
| Q9 | Redo/Undo/Binlog 与 2PC | Redo 物理保持久，Undo 逻辑保原子/MVCC，Binlog 逻辑做复制；2PC 保 Redo 与 Binlog 一致 |
| Q10 | InnoDB 五种核心锁 | 意向锁表级快检，Record 锁行，Gap 锁开区间防插且兼容，Next-Key 前开后闭，插入意向被 Gap 阻 |
| Q11 | `FOR UPDATE` 锁范围与死锁排查 | 唯一命中退行锁未中退 Gap，非唯一 Next-Key+Gap，无索引锁全表；看 `INNODB STATUS`，统一加锁序 |
| Q12 | `EXPLAIN` 关键字段 | 看 `type`(至少 `range`/`ref`)、`key`/`key_len`(命中列数)、`rows`、`Extra`(防 `filesort`/`temporary`) |
| Q13 | 深分页慢与优化方案 | `LIMIT offset,N` 回表丢弃前 `offset` 行；优先复合游标分页+`LIMIT N+1`，跳页用延迟关联 |
| Q14 | 防并发重复插入 | 先查再插有竞态且快照不可见；必须靠联合唯一索引兜底并捕获 `DuplicateKeyException` |
| Q15 | 悲观锁/乐观锁与防负余额扣减 | 冲突多用 `FOR UPDATE`，读多写少用 `version`/条件更新 `WHERE balance >= 1` 判影响行 |
| Q16 | SQL 内部执行流程与逻辑架构 | Server(连接/分析/优化/执行，8.0 删查询缓存)+引擎(Buffer Pool/Undo/Redo 2PC) |
| Q17 | 高并发批写为何主动降级 RC | RC 省常规 Gap Lock、提前放不匹配行锁、半一致性读减阻塞，须配 `binlog_format=ROW` |
| Q18 | Binlog 三格式与 Canal 必选 ROW | STATEMENT 省流易不一致，ROW 记前后行镜像精确；Canal 需靠行镜像提取具体列值变更 |
| Q19 | InnoDB vs MyISAM | InnoDB 事务+行锁+MVCC+聚簇索引+Crash-Safe；MyISAM 表锁无事务且数据索引分离 |
| Q20 | 主键为何选递增/雪花而非 UUID | 顺序追加免页分裂碎片，`BIGINT` 8B 防止所有二级索引体积膨胀 |
| Q21 | 慢 SQL 排查与优化闭环 | 慢日志捕获 → `EXPLAIN`/`ANALYZE` → 查锁/资源阻塞 → 改 SQL/建索引/热点异步汇总 |
| Q22 | 长事务危害与治理 | 占锁雪崩+Undo 膨胀+耗连接池+主从延迟；把外部 I/O 剥离事务，用 `TransactionTemplate` 设超时 |
| Q23 | 主从复制原理与延迟治理 | Dump → I/O 写 Relay Log → SQL 回放；治理靠 `WRITESET` 并行复制、拆大事务、写后路由主库 |
| Q24 | Buffer Pool / Change / Doublewrite | 改进 LRU(5:3+1s) 防扫表污染；Change Buffer 合并非唯一索引随机写；Doublewrite 防 4KB 页断裂 |
| Q25 | `COUNT(*)` 对比与 InnoDB 不存行数 | `COUNT(*) ≈ COUNT(1) > 主键 > 可空列`；MVCC 下各事务行数不同，高并发需独立统计表 |
| Q26 | 分库分表时机、方式与痛点 | 先优化再拆分；垂直拆大字段/热点表，水平按分片键打散；权衡分布式 ID/跨片查询/事务/扩容 |
| Q27 | `JOIN` 算法与小表驱动大表 | 有索引走 INLJ，8.0 无索引等值走 Hash Join；过滤后小结果集作驱动表减外层循环与内存溢出 |
| Q28 | `ORDER BY` 排序与避 `filesort` | 超 `max_length_for_sort_data` 切 `rowid` 排序，超内存走磁盘归并；靠联合索引同序与 8.0 降序索引 |
| Q29 | `DELETE`/`TRUNCATE`/`DROP` 与空洞 | `DELETE` 仅标记删除留可复用空洞不缩文件，大表清理按主键分批删，回收空间需重建表 |
| Q30 | MySQL 8.0 改进与 SQLite WAL 对比 | 8.0 删查询缓存、原子/Instant DDL、降序/不可见索引、Hash Join；SQLite WAL 单写者 vs InnoDB 行锁多写 |
