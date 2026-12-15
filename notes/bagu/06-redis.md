# 大厂后端高频八股（可直接背诵版）· 专题 06：Redis 架构、数据结构、持久化、高可用与缓存一致性

> **适用目标**：字节 / 阿里 / 美团 / 腾讯【后端日常实习】（Java 17 / Spring Boot 3 / Redis 7 / MySQL 8 主流口径，版本差异已显式注明）  
> **配套项目**：`EchoFrame`（Java 实时弹幕与视频社区，源码基线 `tree 694bf26`） & `PaperPilot`（Python 递归多智能体与知识库，源码基线 `commit dcfb236`）  
> **使用说明**：每道题先背熟【直接背诵版】（约 180~320 字口语化结构答案，45~60 秒可直接脱口复述），再用【面试官追问与深挖】应对二连/三连拷打，最后借【如何引到项目上】切回读透的源码。文中严格区分**源码事实**与**工程审计/改进建议**，避免过度承诺。

---

## 一、专题知识框架

```mermaid
flowchart TD
    Root["Redis 高频八股全景 (Redis 7 主流口径)"]

    Root --> Arch["核心架构与数据结构"]
    Root --> Persist["持久化与内存治理"]
    Root --> Cache["缓存高并发与一致性"]
    Root --> Lock["原子操作、分布式锁与业务模式"]
    Root --> HA["高可用、集群分片与线上运维"]

    Arch --> A1["快的原因与单线程模型\n6.0 多线程 IO (Q1-Q2)"]
    Arch --> A2["5 种基础类型与底层编码\nSDS / Skiplist / listpack (Q3-Q4, Q20)"]
    Arch --> A3["渐进式 Rehash\n双 dictht 搬迁 (Q11)"]
    Arch --> A4["高级数据结构\nBitmap / HLL / GEO / Stream (Q21)"]

    Persist --> P1["RDB / AOF / 混合持久化\nfork COW 与重写 (Q8, Q18)"]
    Persist --> P2["过期删除 (惰性+定期)\n8 种淘汰与近似 LRU/LFU (Q10)"]
    Persist --> P3["内存碎片率治理\n与数据安全边界 (Q26, Q29)"]

    Cache --> C1["穿透 / 击穿 / 雪崩治理\n布隆过滤器与降级 (Q5-Q6, Q22, Q25)"]
    Cache --> C2["缓存与 DB 双写一致性 4 方案\nCanal + afterCommit + 版本校验 (Q7)"]

    Lock --> L1["事务 vs Lua 原子性\n与项目竞态审计 (Q12)"]
    Lock --> L2["分布式锁演进与围栏号\nRedisson 看门狗 / RedLock 争议 (Q9)"]
    Lock --> L3["JWT + Redis 在线态\n与分布式限流 (Q17, Q24)"]

    HA --> H1["主从复制 / 哨兵 Sentinel\n全量增量与故障转移 (Q13-Q14)"]
    HA --> H2["Cluster 16384 槽位\n在线迁移与 MOVED/ASK (Q15, Q28)"]
    HA --> H3["大 Key / 热 Key · Pipeline\n慢查询排查 · Lettuce (Q16, Q19, Q23, Q27)"]
```

---

## 二、项目高频联动 Top 5

1. **缓存与 DB 双写一致性 → EchoFrame 组合拳**：面试官问“Canal 同步和删缓存怎么选”，切到 EchoFrame 的 **`CreatorWorkspace.afterCommit` 删缓存 + `CanalClient` 订阅 Binlog 批内合并统计 + `VideoServiceImpl` 的 `sourceVersion` 校验 + `BulletWindows` 的 `bullet_revision` 双校验**，并主动说明热路径先查库的竞争代价。
2. **Redis Lua 原子性 → EchoFrame 既有实践 + 源码竞态审计**：面试官问“Lua 怎么防并发竞态”，先讲 `CounterUtil` 已用 Redisson Lua 实现每分钟防刷计数，再抛出源码审计发现的 **`CanalClient.updateVideoToRedis()` 的 `hasKey + entries + putAll` 竞态与单条 Lua 改进建议**（明确区分现状与建议）。
3. **缓存穿透与布隆过滤器 → EchoFrame 详情入口与单机局限**：面试官问“布隆过滤器怎么落地”，切到 `FullSyncVideoToBloom` 启动预热、`BitMapBloomUtil` 拦截恶意 `videoId` 与 `VideoServiceImpl.videoDetail()` 兜底校验，再指出当前 Hutool JVM 本地布隆的多节点同步盲区及迁移 Redisson `RBloomFilter` 的方案。
4. **JWT + Redis 在线态 → EchoFrame 双协议统一鉴权**：面试官问“JWT 怎么解决登出和踢人”，切到 HTTP（`JWTInterceptor`）与 Netty WebSocket（`WebSocketHandler`）共用 `SessionAuthentication.authenticate()` 做 HS256 验签 + Redis 在线令牌比对，顺带点出 `agentbridge` 常量时间比对及审计出的 TTL 单位/Key 前缀改进项。
5. **分布式锁与主从丢锁 → 双项目租约围栏升维**：面试官追问“Redisson 锁主从切换丢锁怎么办”，答完 RedLock 争议与 Fencing Token 后，顺势引出 **EchoFrame `UploadSessions.merge()` 的 `fence` 围栏号** 与 **PaperPilot `vault_write_queue.py` 的 `lease_generation` 单写者围栏**。

---

## 三、高频面试题精讲（按面试频率从高到低）

### Q1. Redis 为什么这么快？（★★★）

- **【直接背诵版】**：Redis 单机能跑到约 10 万 QPS，不是单靠“纯内存”，而是五个层面叠加的结果。第一，**纯内存操作**，核心读写都在纳秒到微秒级完成，避开了磁盘随机 I/O 瓶颈。第二，**单线程执行命令**，没有多线程上下文切换和复杂锁竞争，CPU 缓存命中率高。第三，**I/O 多路复用（Linux 下 `epoll`）**，单线程就能高效监听数万并发连接，事件就绪才回调处理。第四，**紧凑高效的底层数据结构**，如 SDS、listpack、跳表和哈希表，把内存占用与查找复杂度都压得很低。第五，**Redis 6.0 起引入多线程处理网络 I/O**，并行分担耗时的 Socket 读写与协议解析，进一步释放吞吐。
- **【面试官追问与深挖】**：
  1. **纯内存操作比磁盘快多少？Redis 什么情况下会变慢？**
     - 内存访问约 100ns 级，SSD 随机读在数十微秒级，差 2~3 个数量级；但遇到 `O(N)` 慢命令（如 `KEYS *`）、BigKey 读写/同步删除、`fork()` 拷贝大页表、AOF 刷盘阻塞或内存打满触发频繁淘汰/Swap 时，延迟会跃升至数十甚至数百毫秒。
  2. **为什么 `epoll` 比 `select/poll` 快？**
     - `select` 默认受 1024 fd 限制且每次调用需全量拷贝 fd 集合并 `O(N)` 扫描；`epoll` 在内核用红黑树管理监听集合、用就绪链表回调通知，仅返回活跃 fd，复杂度降为 `O(活跃连接数)`。
  3. **RESP 协议对性能有帮助吗？**
     - RESP 是极简的文本+长度前缀协议（如 `$5\r\nhello\r\n`），无复杂嵌套、二进制安全，编解码 CPU 成本很低。

---

### Q2. Redis 的单线程模型是什么？Redis 6.0 引入多线程后，为什么命令执行仍保持单线程？（★★★）

- **【直接背诵版】**：严格来说，Redis 不是全进程单线程，而是**“核心事件循环与命令执行”单线程**，像异步删大 Key（`UNLINK`）、AOF 刷盘、关闭失效连接等耗时任务早在 Redis 4.0 就交给后台 BIO 线程了。Redis 6.0 进一步引入可配置的 I/O 线程池（`io-threads`，默认关闭），把最耗时的**Socket 读写、RESP 解析和结果回写**并行化，但**操作内存执行命令阶段仍严格单线程**。原因是 Redis 瓶颈通常在网络 I/O 和内存带宽而非 CPU 计算，命令执行保持单线程既免去了锁竞争与并发 Bug，又天然保证了单命令和 Lua 脚本的串行原子性。
- **【面试官追问与深挖】**：
  1. **Redis 6.0 开启多线程 I/O 后，线程之间会有并发安全问题吗？**
     - 不会。主线程先接收连接并把就绪客户端分给 I/O 线程并行读包解析；等全部解析完成后，**主线程单线程串行执行所有命令**写入输出缓冲；最后唤醒 I/O 线程并行写回 Socket，全程分阶段同步，不并发改写共享数据。
  2. **配了 `io-threads 4` 就会自动多线程读吗？**
     - 默认 `io-threads-do-reads no` 时仅多线程写回；设为 `yes` 才开启多线程读与解析。连接少、包体小的场景盲目开启反而增加线程同步开销，官方建议 4 核以上再开且不超过核数一半。
  3. **Redis 的 Reactor 模型包含哪两类事件？**
     - 文件事件（处理连接与网络读写）和时间事件（核心为 `serverCron`，默认 `hz 10` 每秒 10 次，负责定期过期抽查、渐进式 Rehash 推进、触发 RDB/AOF 等）。

---

### Q3. Redis 的 5 种基本数据类型及底层数据结构与编码演进是什么？（★★★）

- **【直接背诵版】**：Redis 对外暴露 5 种基础类型，内部按 `redisObject` 的 `encoding` 动态选择底层结构，遵循**“小对象用连续紧凑内存省空间，大对象单向升级为高效索引结构”**（Redis 7 口径）：
  1. **String**：底层是 SDS，含 `int`（64 位整数）、`embstr`（`<= 44B`，头与数据一次分配连续存放）、`raw`（`> 44B` 或被修改后转换）。
  2. **List**：底层是 `quicklist`（双向链表挂紧凑内存节点），Redis 7.0 用 `listpack` 替代了旧版 `ziplist`。
  3. **Hash**：小对象用 `listpack`（7.0 替代 `ziplist`），超过元素数或单值长度阈值升为 `hashtable`。
  4. **Set**：纯整数且数量不超 512 用 `intset`；7.2 起少量短字符串支持 `listpack`；否则升为 `hashtable`。
  5. **ZSet**：小对象用 `listpack`，超阈值升为 **`skiplist` + `hashtable`** 双结构。
- **【面试官追问与深挖】**：
  1. **为什么 `embstr` 阈值在 Redis 3.2+ 是 44 字节？修改 `embstr` 会怎样？**
     - jemalloc 常见分配档位为 64B：`redisObject` 占 16B、`sdshdr8` 头部占 3B、结尾 `\0` 占 1B，剩余 `64 - 16 - 3 - 1 = 44B`。`embstr` 是只读的，执行 `APPEND` 等修改前会先转为 `raw`。
  2. **ZSet 为什么同时维护 `skiplist` 和 `hashtable`？内存会翻倍吗？**
     - `hashtable` 支持 `O(1)` 按 member 查 score（`ZSCORE`），`skiplist` 支持有序存储与 `O(log N + M)` 范围查（`ZRANGE`）；两者通过指针共享同一份 member 和 score，不重复拷贝数据。
  3. **Hash 从 `listpack` 升级为 `hashtable` 后，删数据会降级回来吗？**
     - 不会。Redis 的底层编码升级不可逆，避免数据量在阈值边缘反复波动引起抖动重建。
- **【如何引到项目上】**：EchoFrame 用 **Hash** 存热点视频详情 `videoDetails:{id}`（18 个字段，满足紧凑编码且便于 Canal 局部刷统计），用 **String** 存登录态与 60 秒弹幕首页。见 [VideoServiceImpl.publicVideoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L242-L265) 和 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L20-L31)。

---

### Q4. 为什么 Redis 用 SDS 而不是 C 字符串？为什么 ZSet 用跳表（Skiplist）而不用红黑树或 B+ 树？（★★★）

- **【直接背诵版】**：先说 **SDS**：C 字符串靠 `\0` 结尾，求长是 `O(N)`、不能存含 `\0` 的二进制数据、拼接易溢出。SDS 在头部显式存 `len` 和 `alloc`，实现了 `O(1)` 取长、二进制安全、空间预分配防溢出与惰性释放减少 `realloc`，末尾仍留 `\0` 兼容 C 库函数。再说 **跳表 vs 红黑树 / B+ 树**：第一，ZSet 高频操作是 `ZRANGE` 范围查询，跳表定位起点后沿底层链表直扫，代码直观且 CPU 缓存局部性好，红黑树需中序遍历；第二，跳表增删只改局部指针，无需红黑树复杂的旋转变色，维护简单；第三，跳表升级概率 `p=0.25`，平均每节点仅约 1.33 个前进指针，比红黑树固定左右双指针更省内存。至于 B+ 树，它靠高扇出减少磁盘页随机 I/O，而 Redis 全在内存里无需维护大节点分裂合并。
- **【面试官追问与深挖】**：
  1. **SDS 3.2+ 如何省内存？空间预分配策略是什么？**
     - 细分为 `sdshdr5/8/16/32/64` 5 种结构体并取消内存对齐填充，短字符串头仅 3B。扩容时若修改后 `len < 1MB` 则翻倍预分配；`>= 1MB` 则每次固定多分配 1MB，上限 512MB。
  2. **跳表最大层高为何定为 32？`ZRANK` 如何做到 `O(log N)`？**
     - Redis 7 源码设 `ZSKIPLIST_P = 0.25`、`ZSKIPLIST_MAXLEVEL = 32`（`4^32` 远超单机容量）。每层前进指针附带 `span`（跨度）记录跳过多少底层节点，查找目标时累加沿途 `span` 即得精确排名。

---

### Q5. 什么是缓存穿透？布隆过滤器和空值缓存如何配合治理？（★★★）

- **【直接背诵版】**：缓存穿透指**查询数据库和缓存里都不存在的数据**（如恶意刷随机或负数 ID），导致请求每次都穿透缓存直打 DB。工程上用三层防线组合治理：第一层在入口做**参数格式、范围与鉴权校验**，直接挡掉明显非法请求；第二层用**空值缓存（Cache Null）**，查库确实不存在时写入空占位符并设**短 TTL**（如 30~120 秒），适合少量热点不存在 Key，但抗不住海量随机 Key 占内存；第三层用**布隆过滤器（Bloom Filter）**提前映射合法 ID，查前先判——布隆判不存在则一定不存在直接拒绝，仅极小误判率（如 1%）放行回源。两者互补：布隆挡海量随机垃圾流量，短 TTL 空值兜底布隆误判或刚下架的少量 ID。
- **【面试官追问与深挖】**：
  1. **空值缓存期间，这个 ID 后来真实入库了怎么办？**
     - 写 DB 成功后主动删掉或覆盖对应空值 Key；就算删失败，短 TTL 也能在几十秒内自然恢复。
  2. **多节点部署时，本地内存布隆过滤器有什么隐患？**
     - 节点 A 新投稿只写 A 本地内存，请求路由到节点 B 会误判视频不存在。分布式集群必须换成共享位图方案（如 Redisson `RBloomFilter` 或 RedisBloom 模块）。
  3. **在数据库事务里直接写布隆过滤器有什么坑？**
     - 若后续步骤抛异常事务回滚，已置 1 的 bit 无法撤回，会留下永久假阳性；应在事务 `afterCommit` 或消费 Binlog 时写入。
- **【如何引到项目上】**：EchoFrame 启动由 [FullSyncVideoToBloom.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToBloom.java#L23-L34) 预热 [BitMapBloomUtil](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L6-L28)，投稿在 [VideoServiceImpl.submit()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L160-L162) 写入，[videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L200-L208) 前置拦截。源码审计发现其为单机 Hutool 布隆且在事务内写入，多实例演进建议改为 `afterCommit` 写 Redisson `RBloomFilter`。

---

### Q6. 什么是缓存击穿和缓存雪崩？互斥锁、逻辑过期与高可用降级如何选型？（★★★）

- **【直接背诵版】**：两者核心差异在故障波及面：**缓存击穿**是**单个超高并发热点 Key 突然过期**，瞬时海量请求击穿到 DB 重建；**缓存雪崩**是**大批 Key 同秒集中过期，或整个 Redis 不可用**，全量流量涌向数据库。
  1. **击穿治理**：强一致优先用**互斥锁**（`SET NX` 抢锁后双检缓存再重建，其余线程短暂休眠重试，缺点是有等待延迟）；高吞吐优先用**逻辑过期**（不设物理 TTL，把逻辑过期时间写进 Value，过期时先返回旧值再异步单线程拿锁刷新，无阻塞但容忍短暂旧值）。
  2. **雪崩治理**：防集中过期靠在基础 TTL 上加**随机抖动**（如 `+ random(0, 300s)`）并配合热点预热；防 Redis 宕机事前靠主从/哨兵/Cluster 高可用，事中靠**本地多级缓存 + 限流熔断 + 优雅降级**保住数据库。
- **【面试官追问与深挖】**：
  1. **互斥锁重建缓存时，拿到锁后为什么必须再查一次缓存（Double Check）？**
     - 线程 A、B 同时 miss 抢锁，A 重建释放后 B 紧接着抢到锁；不做二次检查，B 会白查一次 DB 重复重建。
  2. **Redis 宕机后直接全量 fail-open 回源 DB 安全吗？**
     - 高并发下无限制回源会瞬间打满 DB 连接池造成级联雪崩，必须叠加接口限流、熔断以及核心/非核心降级分级（非核心直接返回兜底空结果）。
- **【如何引到项目上】**：EchoFrame 在 [VideoServiceImpl.publicVideoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L242-L265) 仅对播放量 `>= 100`（[VideoConstant.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/VideoConstant.java#L8-L11)）的视频入缓存并命中续期 3 天；[BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L22-L31) 遇 Redis 异常降级回源 MySQL。同时注意 [engineering-review.md](../engineering-review.md#L10) 指出的边界：`videoDetail()` 查缓存前先查库并更新 `view_count + 1`，高热点下存在行锁竞争，可评估异步汇总权衡延迟与丢数风险。

---

### Q7. 缓存与数据库双写一致性有哪 4 种常见方案？各自在并发下如何产生脏数据？（★★★）

- **【直接背诵版】**：缓存与 DB 无法轻量强事务绑定，工程上按写并发与一致性容忍度对比 4 种经典方案：
  1. **先删缓存再更 DB**（最易脏）：A 删完缓存未提交，B 读 miss 查到 DB 旧值写回缓存，A 再提交新值，导致缓存长期残留旧值。
  2. **先更 DB 再删缓存**（性价比最高）：常规读快写慢，仅当“B 读旧值后卡顿 → A 更 DB 且删缓存 → B 才回填旧值”才出脏，加 TTL 与删除失败重试即可收敛。
  3. **延迟双删**：更 DB 前后各删一次并 `sleep`，休眠时长难精准评估且阻塞业务线程，更适合改异步延迟消息。
  4. **订阅 Binlog 异步刷新（如 Canal）**：业务只写 MySQL，Canal 顺序消费 Binlog 刷新或删缓存，解耦且支持失败重试，代价是架构更重且有毫秒到秒级异步延迟。
- **【面试官追问与深挖】**：
  1. **为什么删缓存要放进 Spring 事务 `afterCommit` 而不是 `@Transactional` 方法体内？**
     - 事务未提交就删缓存，并发读会立刻把未提交前的旧快照回填进 Redis，且一旦事务回滚缓存还被误删；放进 `afterCommit` 能避开未提交窗口，若删缓存网络失败则靠重试、Canal 或版本号校验兜底。
  2. **为什么多数场景选择“删缓存”而不是“更新缓存”？**
     - 懒加载省算力，且并发两次写操作容易乱序覆盖（先提交的慢请求覆盖后提交的新值）。仅当读远大于写且具备严格单流顺序（如 Canal 消费 Binlog）时，局部刷新缓存才具优势。
  3. **业务要求写完立刻读到最新值怎么办？**
     - 极少数强一致数据直查主库，或在读缓存前结合轻量版本号（如 `sourceVersion` / `bullet_revision`）校验强制穿透旧缓存（代价是读热路径需承担一次版本元查询）。
- **【如何引到项目上】**：EchoFrame 采用组合方案：创作者改稿/下架在 [CreatorWorkspace.invalidate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L120-L127) 用 `afterCommit` 删缓存并单调推进 `update_time`（[L47](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L47)）；高频统计由 [CanalClient.handleMessage()](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L212-L246) 批内合并 `video_stats` 并以 `video` 变更作顺序屏障异步刷 Redis；读侧由 [VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L213-L216) 校验 `sourceVersion` 与 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L20-L31) 双校验 `bullet_revision`（[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L108) 递增）兜底。

---

### Q8. RDB 和 AOF 持久化的原理与取舍是什么？Redis 4.0+ 混合持久化如何工作？（★★★）

- **【直接背诵版】**：Redis 持久化有 RDB 和 AOF 两条路线，生产默认开启**混合持久化**取长补短：
  1. **RDB（内存快照）**：通过 `bgsave` 调用 `fork()` 派生子进程，利用 Linux 写时复制（COW）将全量内存写入紧凑 `.rdb` 文件（`save` 会阻塞主线程，线上禁用）。优点是文件小、恢复极快；缺点是会丢两次快照间的增量，且大内存 `fork()` 有抖动风险。
  2. **AOF（追加写日志）**：命令执行后追加到 `aof_buf`，支持 `always`（每条刷盘最安全但极慢）、`everysec`（默认，每秒后台刷盘，最多丢约 1~2 秒数据）、`no`（交 OS 调度）三种策略；日志膨胀靠 `bgrewriteaof` 重写瘦身。
  3. **混合持久化**（4.0 引入，5.0+ 默认开启）：发生在 **AOF 重写时**，新文件前半段写 RDB 二进制快照、后半段追加增量 AOF 命令，兼顾快速重启恢复与较低数据丢失窗口。
- **【面试官追问与深挖】**：
  1. **为什么 Redis“先执行命令再写 AOF”，与 MySQL WAL 相反？**
     - 先执行能保证写进 AOF 的命令一定合法成功，同时不阻塞当前执行；代价是未刷盘前崩溃会丢该条写入。
  2. **Redis 7.0 的 Multi-Part AOF 解决了什么痛点？**
     - 旧版单 AOF 重写期间，新命令需双写旧缓冲与重写缓冲并通过管道发给子进程，内存和 CPU 开销翻倍且合并易阻塞。7.0 拆分为 `base`、`incr` 和 `manifest`：重写时父进程直接切新 `incr` 文件写，子进程独立生成新 `base` 后原子更新 `manifest`，显著降低抖动与内存占用。
  3. **AOF `everysec` 为何极端情况会丢接近 2 秒数据？**
     - 磁盘繁忙导致上次 `fsync` 超过 1 秒未完成时，主线程为防频繁卡顿最多放行至 2 秒才被迫阻塞等待刷盘（对应 `aof_delayed_fsync` 指标增长）。

---

### Q9. Redis 分布式锁如何从零演进到生产可用？Redisson 看门狗与主从切换锁丢失怎么处理？（★★★）

- **【直接背诵版】**：Redis 分布式锁通常按 5 步演进，每一步补齐前一版的隐患：
  1. **原子加锁设过期**：用单条命令 `SET key unique_val NX PX 30000`，避免 `SETNX` 与 `EXPIRE` 分开执行中途宕机遇死锁。
  2. **Lua 防误删**：`unique_val` 存唯一客户端标识，解锁用 Lua 原子执行“比对相等再 `DEL`”，防业务超时过期后误删他人锁。
  3. **Redisson 看门狗自动续期**：不显式传 `leaseTime` 时默认 30 秒过期，后台每 `10` 秒自动续回 30 秒，且底层用 Hash（`UUID:threadId -> 重入次数`）天然支持**可重入**。
  4. **主从丢锁与 RedLock 争议**：主库加锁未同步到从库就宕机，新主无锁导致互斥失效；RedLock 靠向奇数个独立实例多数派加锁缓解，但仍受时钟漂移与 JVM GC STW 暂停质疑。
  5. **终极方案（围栏号 Fencing Token）**：强一致场景改用 CP 协调者，并在**存储侧校验单调递增围栏号**，拒绝过期持有者的延迟写。
- **【面试官追问与深挖】**：
  1. **Redisson 调用 `tryLock(waitTime, 30, TimeUnit.SECONDS)` 会触发看门狗吗？**
     - **不会！**仅在 `leaseTime == -1`（未指定过期时长）时才开启 Watchdog 续期；一旦手动传正数 `leaseTime`，到期强制释放不再续期。
  2. **Redisson 抢锁失败是死循环空转吗？**
     - 不是。未抢到锁的线程会订阅锁对应的 Pub/Sub 频道并用 `Semaphore` 阻塞等待，解锁 Lua 发布通知后再唤醒争抢，避免 CPU 和网络空转。
  3. **为什么有了分布式锁还需要存储侧围栏号？**
     - 客户端持锁后若发生长 GC 停顿导致锁过期，新客户端已拿到锁，旧客户端恢复后发出的在途写请求仍可能覆盖新数据；把递增版本号校验下沉到持久化存储层，才能拦住滞后写入。
- **【如何引到项目上】**：涉及多步落盘的强一致路径，我两个项目都没裸用 Redis 锁，而是直接落地了**持久租约 + 单调围栏号**：EchoFrame 的 [UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L84) 在 MySQL 递增 `fence` 与 `lease_until` 保护事务外 MinIO 合并；PaperPilot 的 [vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L776-L835)（设计见 [S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L23-L28)）用 `lease_generation` 单调围栏保护单写者发布。

---

### Q10. Redis 过期键的删除策略有哪些？内存满了之后 8 种淘汰策略（近似 LRU / LFU）怎么选？（★★★）

- **【直接背诵版】**：**过期删除**处理已到 TTL 的 Key，Redis 结合**惰性删除**（访问时才检查删除，省 CPU 但残留死 Key）和**定期删除**（`serverCron` 默认每秒 10 次随机抽查 20 个设过期键，过期占比超 25% 继续抽查，受 CPU 时间上限保护），不采用高耗 CPU 的定时删除。**内存淘汰**处理触达 `maxmemory` 上限，提供 **8 种策略**：默认 `noeviction`（不淘汰直接报错）；针对过期键（`volatile-*`）或全体键（`allkeys-*`）各有 `lru`、`lfu`（4.0+）、`random` 3 种；外加 `volatile-ttl`（优先踢剩余寿命最短）。纯缓存推荐 `allkeys-lru` 或 `allkeys-lfu`；混存持久键与缓存键则选 `volatile-lru/lfu`。
- **【面试官追问与深挖】**：
  1. **近似 LRU 如何实现？为什么不维护全局双向链表？**
     - 省去全量双向链表指针内存。`redisObject` 存 24-bit 访问时间戳，淘汰时随机采样 `maxmemory-samples` 个 Key（默认 5，调至 10 接近精确 LRU），放入 16 槽空闲时间淘汰池，踢出最久未访问者。
  2. **LFU 怎么解决 LRU 的“冷数据偶发扫描冲掉热数据”问题？24-bit 怎么拆？**
     - LFU 按访问频率淘汰，把 24-bit 拆成 **高 16-bit 分钟级时间戳 `ldt` + 低 8-bit 对数访问计数器 `logc`**（初始 5，上限 255）；访问按概率对数递增、随时间按 `lfu-decay-time` 衰减，避免历史旧热点常驻内存。
  3. **主从复制下从库会主动删过期 Key 吗？**
     - 不会主动物理删，依赖主库同步过来的 `DEL` 保持一致；Redis 3.2+ 读从库若发现逻辑已过期会直接返回 `NULL`，避免读脏。

---

### Q11. Redis 哈希表（dict）如何做渐进式 Rehash？扩缩容触发条件是什么？（★★★）

- **【直接背诵版】**：Redis 键空间与 `hashtable` 底层都用 `dict`，为避免百万 Key 一次性拷贝桶数组阻塞单线程，采用**双哈希表（`ht[0]`/`ht[1]`）+ 渐进式 Rehash**。平时数据全在 `ht[0]`；触发扩缩容时给 `ht[1]` 按 2 的幂次分配目标容量（扩容 `>= used*2`，缩容 `>= used`），将 `rehashidx` 从 `-1` 设为 `0`。随后每次增删改查都顺带把 `ht[0]` 中 `rehashidx` 指向的整条桶链表搬到 `ht[1]` 并递增索引；空闲时由 `serverCron` 每次最多花 1ms 兜底迁移。全部搬完后释放旧表、`ht[1]` 转正、`rehashidx` 归 `-1`。迁移期间查改删同时查两表，新增只写 `ht[1]` 确保单调收敛。
- **【面试官追问与深挖】**：
  1. **扩缩容负载因子阈值是多少？为何 `bgsave` 期间扩容阈值抬高到 5？**
     - 无 `bgsave`/`bgrewriteaof` 子进程时，负载因子 `used/size >= 1` 扩容；有子进程时抬高到 `>= 5` 才强制扩容，避免此时大面积改写内存触发剧烈 Linux COW 页拷贝导致 OOM。缩容阈值为 `< 0.1`（且无子进程）。
  2. **哈希冲突怎么处理？为什么不像 Java `HashMap` 那样转红黑树？**
     - 拉链法（头插 `O(1)`）。Redis 负载因子控制在 1 左右就会及时扩容，链表均值极短，无需红黑树额外内存与旋转复杂度。

---

### Q12. Redis 事务（MULTI/EXEC）和 Lua 脚本有什么区别？为什么生产常选 Lua？（★★★）

- **【直接背诵版】**：两者都能打包多条命令，但涉及“先读后判断再写”的复合原子场景，生产几乎全选 **Lua 脚本**。Redis 事务（`MULTI/EXEC`）只是把命令静态入队打包串行执行，可配 `WATCH` 做乐观锁，但它有两大硬伤：**一是不支持回滚**（入队语法错整批拒，但执行期类型错仅跳过该条，其余命令继续生效）；**二是无法按前一步结果做条件分支**。而 Lua 脚本被单线程引擎视为“一整条命令”串行执行，不被其他客户端命令插队，既支持 `if/else` 逻辑分支，又能把多次网络 RTT 压成 1 次，配合 `EVALSHA` 缓存字节码复用极高效。
- **【面试官追问与深挖】**：
  1. **Lua 脚本中途抛错，会回滚前面已经写成功的命令吗？**
     - **不会！**Redis 原子性仅指“单线程执行过程不可被打断”，无 Undo Log 回滚机制；务必把所有条件校验前置到写命令之前。
  2. **线上写 Lua 脚本有哪些红线？**
     - ① 禁写长循环或大集合遍历，超 `lua-time-limit`（默认 5 秒）阻塞主线程且执行过写操作后连 `SCRIPT KILL` 都杀不掉；② 所有 Key 必须经 `KEYS[]` 传参，Cluster 模式下需用 Hash Tag `{}` 保证同槽，否则 `CROSSSLOT`。
  3. **主从同步如何复制 Lua 脚本？**
     - Redis 5.0+ 默认使用 **Effect Replication（效果复制）**，只把脚本产生的实际写命令包进 `MULTI/EXEC` 发给从库和 AOF，避免非确定性逻辑造成主从漂移。
- **【如何引到项目上】**：EchoFrame 既有实战也有审计——源码已有 [CounterUtil.incrAndGetCounter()](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/CounterUtil.java#L72-L89) 用 Redisson Lua 做原子频控；同时我审计发现 [CanalClient.updateVideoToRedis()](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L358-L384) 分 4 步执行 `hasKey → entries → putAll → expire`，若与 [CreatorWorkspace.invalidate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L120-L127) 的 `afterCommit` 删缓存交错，会复活旧标题缓存（现靠 `sourceVersion` 兜底）；**改进建议**（尚未落地源码）是改为单条 Lua 仅在 `EXISTS==1` 时 `HSET` 6 个统计字段并 `EXPIRE`。

---

### Q13. Redis 主从复制的完整流程是什么？全量同步和增量同步分别何时触发？（★★★）

- **【直接背诵版】**：Redis 主从复制分为**建连握手、数据同步、命令传播**三阶段，核心看从库发给主库的 `PSYNC <replid> <offset>`：
  1. **全量同步**：首次连接、`replid` 不匹配，或从库 `offset` 已被主库环形缓冲区 `repl_backlog_buffer` 覆盖时触发。主库 `bgsave` 生成 RDB 发给从库清空重放，同时把快照期间的新写命令暂存在专属 `replication buffer` 中，待 RDB 载入后再补发。
  2. **增量同步**：网络短时闪断重连，若 `replid` 一致且 `offset` 仍在 `repl_backlog_buffer` 内，主库仅截发差量命令，开销极小。
  3. 追平后保持长连接异步传播写命令，并靠每秒 `REPLCONF ACK` 上报偏移量。
- **【面试官追问与深挖】**：
  1. **`repl_backlog_buffer` 和 `replication buffer` 有何区别？配小了会怎样？**
     - 前者是**所有从库共享的全局环形缓冲区**（默认仅 1MB），用于断线增量续传，配小了高写入下闪断几秒就会退化为全量风暴，生产常调至 64~256MB；后者是**单从库独占的输出缓冲**，从库加载 RDB 太慢撑爆它会被主库踢断连，诱发无限全量重连循环。
  2. **主从异步复制下的“脑裂丢数据”怎么缓解？**
     - 配 `min-replicas-to-write 1` 和 `min-replicas-max-lag 10`（至少 1 个从库延迟在 10 秒内主库才允许写），可收窄旧主孤岛期丢写窗口，代价是网络抖动时牺牲部分可用性。
  3. **什么是无盘复制（`repl-diskless-sync`）？**
     - 子进程不落盘直接把 RDB 通过 Socket 流式发给从库，适合慢磁盘、宽网络的云主机。

---

### Q14. Redis 哨兵（Sentinel）如何实现高可用与自动故障转移？（★★★）

- **【直接背诵版】**：哨兵是一组独立部署的奇数台进程（通常 3 或 5 台防脑裂），承担**监控、通知、自动故障转移**三职责，切换主库分四步：
  1. **主观下线（SDOWN）**：哨兵每秒 `PING` 主从，超时 `down-after-milliseconds` 无有效回复则单方标记主观下线。
  2. **客观下线（ODOWN）**：向其他哨兵询问确认，赞成票达到 `quorum` 即判定客观下线。
  3. **选举 Leader 哨兵**：按类似 Raft 的机制竞选唯一操作者，需在同纪元拿到**超过半数（`N/2+1`）且不少于 `quorum`** 的选票。
  4. **选新主与广播**：Leader 按优先级挑出最优从库执行 `REPLICAOF NO ONE` 升主，让其余从库指向新主，通过 Pub/Sub 通知客户端刷新地址，旧主恢复后自动降为从库。
- **【面试官追问与深挖】**：
  1. **Leader 挑新主的打分优先级顺序是什么？**
     - 先过滤断线、近期无响应或与旧主断连过久的从库；剩余候选依次比：① `replica-priority` 最小（0 表示不参选）；② 复制偏移量 **`offset` 最大**（数据最新）；③ `runid` 字典序最小。
  2. **哨兵集群怎么自动发现从库和其他哨兵？**
     - 只配主节点地址即可：向主节点发 `INFO` 拿到所有从库列表；所有哨兵共同订阅主节点 `__sentinel__:hello` 频道每 2 秒广播自身信息，自动互认建连。
  3. **故障切换窗口对业务有什么影响？**
     - 从宕机检测到新主生效通常有数秒至十几秒不可写窗口，且旧主未同步的增量写入会丢失；业务侧需具备重试、降级与幂等保护。

---

### Q15. Redis Cluster 分片原理是什么？为什么设计成 16384 个哈希槽？（★★★）

- **【直接背诵版】**：当单机内存或写 QPS 触顶，主从+哨兵无法横向扩写，需要无中心代理的 **Redis Cluster**。它把键空间划分为 **16384（`2^14`）个哈希槽**，各主节点分管槽段，按 `CRC16(key) % 16384` 路由，发错节点时服务端返 `MOVED` 引导客户端刷新槽表。**为何选 16384 而非 65536**，有三点原因：第一，节点每秒通过 Gossip 心跳包携带自身全量槽位位图，16384 位仅占 **2KB**，而 65536 位要占 **8KB**，浪费心跳带宽；第二，受 Gossip 广播开销限制，集群规模通常不超过 **1000 节点**，16384 个槽已足够均匀分散且迁移粒度适中；第三，槽配置采用压缩位图，槽数越少压缩率越高。
- **【面试官追问与深挖】**：
  1. **Cluster 下 `MGET`、事务或 Lua 报 `CROSSSLOT` 怎么解决？**
     - 用 **Hash Tag `{...}`**（如 `video:{10086}:detail` 与 `video:{10086}:stats`），Cluster 仅对花括号内子串算 CRC16，强制落同槽；注意避免滥用导致单槽倾斜。
  2. **Cluster 中某个主节点连同其从节点全部挂了，整个集群还能服务吗？**
     - 看 `cluster-require-full-coverage`：默认 `yes` 会令全集群停写停读；线上多设为 `no`，仅故障槽不可用，缩小爆炸半径。

---

### Q16. 什么是 Redis 的大 Key（BigKey）和热 Key（HotKey）？如何发现和治理？（★★）

- **【直接背诵版】**：**大 Key** 指单个 Value 过大或元素过多（经验阈值：String > **10KB**，集合元素 > **5000~10000** 或占内存 > **10MB**），会阻塞单线程、打满网卡、造成分片倾斜和删除/迁移卡顿；线上通过 `--bigkeys`、`MEMORY USAGE` 或离线解析从库 RDB 发现（禁盲扫 `KEYS *`），治理靠**按桶/哈希拆分、压缩、异步 `UNLINK`（配合 `lazyfree`）或分批 `HSCAN` 清理**。**热 Key** 指极少数 Key 吃掉超高 QPS 打满单分片 CPU/网卡；靠 LFU 模式 `--hotkeys`、短时 `MONITOR` 抽样或客户端滑动窗口统计发现，治理核心是**二级本地缓存（Caffeine + 短 TTL/广播失效）**，只读极端热点还可加随机后缀拆多副本打散到不同分片。
- **【面试官追问与深挖】**：
  1. **`UNLINK` 删大 Key 为何不阻塞主线程？所有 Key 都异步删吗？**
     - `UNLINK` 主线程 `O(1)` 从字典摘除引用后，仅当释放工作量超阈值（如集合元素 > 64）才交给 BIO `lazyfree` 线程异步回收；小对象直接同步释放更省调度开销。
  2. **热 Key 拆副本有什么代价？**
     - 每次更新需同步刷 N 份副本，带来写放大和副本间短暂不一致，仅适合极度读多写少场景。
- **【如何引到项目上】**：EchoFrame 有组鲜明对比：旧接口 [BulletServiceImpl.getBulletList()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L38-L70) 将全视频弹幕塞进单 Key `video:{id}:bullets:v2` 存在 BigKey 风险；新接口 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16-L32) 按 **60 秒分桶、每页最多 500 条且仅缓首页**，同时约束了单 Key 大小与总 Key 数量。

---

### Q17. 如何结合 JWT 与 Redis 设计在线登录态？纯无状态 JWT 有什么局限？（★★）

- **【直接背诵版】**：纯无状态 JWT 虽免查库易扩展，但有三大硬伤：**过期前无法主动吊销**（登出、改密、封号后旧 Token 仍可用）、**无法做单端互踢或控设备数**、Payload 过长占带宽。因此生产常用 **“JWT + Redis 在线态”混合模式**：登录签发短期 JWT（含 `userId`/`jti`），同时将有效令牌或会话白名单存入 Redis 并设 TTL。请求先在入口做本地验签（挡掉伪造和畸形流量，不打 Redis），通过后再查 Redis 校验在线态。这样既防非法请求穿透，又能靠 `DEL` 秒级登出/封禁、靠覆写同 Key 实现单端互踢，并可按需续期。
- **【面试官追问与深挖】**：
  1. **加了 Redis 查询后为什么还要保留 JWT？**
     - ① 本地 CPU 验签充当防穿透屏障，非法 Token 直接 401 拒绝不碰 Redis；② 摆脱 Cookie 束缚，HTTP Header 与 WebSocket 私有消息帧可统一携带解析。
  2. **要支持“多端在线 + 踢掉指定设备”，Redis 结构怎么改？**
     - 将 `String(userId -> token)` 升级为 `Hash(auth:session:{userId} -> {deviceId: tokenMeta})` 或独立 Key 加 Set 索引；踢单端删单字段，改密/封号删整组 Key。
  3. **超高 QPS 接口每次查 Redis 怎么减压？**
     - 采用**双 Token（短 Access Token 15min 纯本地验签 + 长 Refresh Token 存 Redis 换票）**，在安全窗口与性能间取得折中。
- **【如何引到项目上】**：EchoFrame 让 HTTP（[JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L65-L69)）和 Netty WebSocket（[WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L140-L148)）共用 [SessionAuthentication.authenticate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23) 验签并精确比对 Redis，登录覆写实现互踢、登出 [UserServiceImpl.userLogout()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L290-L294) 删 Key；`agentbridge` 侧 [BusinessAuthentication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/BusinessAuthentication.java#L26-L35) 还叠加常量时间比对与 DB 活跃态校验。**审计发现**：[JWTConstant.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/JWTConstant.java#L4) 的 `500000L` 在 [JwtUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L19) 按小时算、在 [UserServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L198) 按天算且 Key 无前缀，线上应统一短 TTL 并加 `auth:session:` 前缀。

---

### Q18. `fork()` 与写时复制（COW）为什么会引发 Redis 延迟抖动或内存飙升？如何优化？（★★）

- **【直接背诵版】**：执行 `bgsave`、全量同步或 `bgrewriteaof` 时，主进程必须 `fork()` 派生子进程，这会在两处引爆性能与内存风险：第一，**`fork()` 瞬间是同步阻塞的**，虽不复制物理数据，但要完整拷贝父进程**页表**；20GB+ 实例页表本身高达数十 MB，拷贝可能阻塞主线程几百毫秒。第二，快照期间的 **COW（写时复制）**——父进程每改写共享物理页，OS 就触发缺页中断复制整页 4KB；高写入时内存最高可能逼近翻倍导致 OOM，若宿主机开启了 Linux **透明大页（THP，2MB）**，改几个字节也要复制 2MB，延迟毛刺会暴涨。
- **【面试官追问与深挖】**：
  1. **如何快速确认抖动是不是 `fork()` 引起的？**
     - 看 `INFO stats` 的 `latest_fork_usec`（微秒），若超 10~20ms 且延迟毛刺与定时持久化/重写重合，即可锁定。
  2. **生产环境针对 `fork()` + COW 的核心调优项？**
     - ① 控制单实例内存 <= **10~16GB**（优先分片）；② **关闭 Linux THP**（设为 `never`）；③ 设置 `vm.overcommit_memory = 1` 防止内存未过半时 `fork` 直接失败；④ 预留 30%~50% 内存余量，并把 RDB 冷备放到从库低峰执行。

---

### Q19. Pipeline（管道）与 MGET/MSET 有什么区别？各自适用什么场景？（★★）

- **【直接背诵版】**：两者都能把多次网络 RTT 压成一次，但在原子性、命令类型和集群支持上截然不同：
  1. **原子性**：`MGET/MSET` 是服务端**单条原子命令**，执行期间不被其他客户端命令插队；`Pipeline` 只是客户端打包发送多条独立命令，**不保证原子性**，服务端可交错执行不同客户端请求。
  2. **命令范围**：`MGET/MSET` 仅限 String 批量读或批量写；`Pipeline` 可混装 `HGET`、`ZADD`、`INCR`、`EXPIRE` 等任意命令。
  3. **集群支持**：Cluster 下 `MGET/MSET` 必须全 Key 同槽，而 Lettuce/Redisson 的 `Pipeline` 可自动按槽分组并行发送。
  - **选型**：同槽纯 String 批量读写用 `MGET/MSET`；跨类型批导入或无强原子批操作用 `Pipeline`；依赖前步结果的原子逻辑用 **Lua**。
- **【面试官追问与深挖】**：
  1. **一个 Pipeline 塞 10 万条命令有什么危害？单批多大合适？**
     - 会打满服务端输入/输出缓冲区引发断连，并让海量命令霸占主线程造成其他客户端长尾抖动；单批建议控制在 **几百到 1000 条**、包体几百 KB 内。
  2. **Pipeline 可以套 `MULTI/EXEC` 吗？**
     - 可以，打包发送既减 RTT 又保批次隔离不插队，但依然没有事务回滚和动态分支。

---

### Q20. Redis 7.0 为什么用 listpack 替代 ziplist？ziplist 的“连锁更新”是什么？（★★）

- **【直接背诵版】**：`ziplist` 在连续内存里排布节点，为了支持逆向遍历，每个节点头部保存了 `previous_entry_length`（前驱节点长度 `<254B` 占 1B，`>=254B` 占 5B）。这带来**“连锁更新”**缺陷：若连续多个节点长度恰好在 250~253B，前端插入或改大出一个 `>=254B` 的节点，后继节点 `prevlen` 从 1B 变 5B 导致自己也跨过 254B，从而像多米诺骨牌一样触发连续内存重分配与拷贝，最坏退化到 **`O(N^2)`**。Redis 7.0 全面换用的 **`listpack`** 把节点总长度 `element-tot-len` 改存在**自身末尾**，逆向遍历只需读前一个节点末尾长度即可推算起点；元数据只依赖自身，从结构上规避了连锁更新。
- **【面试官追问与深挖】**：
  1. **Redis 7.0 与 7.2 在哪些类型里完成了 `listpack` 替换？**
     - 7.0 在 **Hash、ZSet 和 List（Quicklist 节点）** 全面替代 `ziplist`；7.2 进一步为小规模非整型 **Set** 引入 `listpack` 编码省内存。
  2. **`listpack` 查询复杂度是多少？为何只用于小对象？**
     - 顺序遍历为 `O(N)`，增删涉及连续内存搬移；元素少、单值小时内存紧凑且缓存行命中高，超过配置阈值便自动升级为 `hashtable`/`skiplist`。

---

### Q21. Redis 高级数据结构 Bitmap、HyperLogLog、GEO、Stream 分别是什么原理与适用场景？（★★）

- **【直接背诵版】**：这 4 类拓展结构各自瞄准一类高频业务场景：
  1. **Bitmap**：复用 **String**（最大 512MB = `2^32` bit），每 bit 存 0/1 状态，适合连续整型 ID 的签到与日活（1 亿用户约 12MB），警惕稀疏大偏移浪费内存。
  2. **HyperLogLog**：概率基数估计（16384 桶 + 调和平均），内存**恒定仅 12KB** 就能算亿级 UV，标准误差约 **0.81%**，但不能反查单元素是否存在。
  3. **GEO**：复用 **ZSet**，把经纬度经 **GeoHash** 编码为 52-bit 整数当 Score，支撑“附近的人/门店”范围检索。
  4. **Stream**（5.0+）：基于 Radix Tree + `listpack` 的消息日志，支持消费者组、Pending List 与 `XACK`，适合轻量队列。
- **【面试官追问与深挖】**：
  1. **既然 Stream 支持消费者组和 ACK，为何高并发削峰仍用 RocketMQ/Kafka？**
     - Redis 全驻内存，消息积压易 OOM 或触发淘汰；主从异步复制与 AOF `everysec` 均有丢消息窗口；且缺少专业 MQ 的海量堆积、消费回溯与完善监控体系。
  2. **Bitmap 如何一次 RTT 统计用户本月连续签到天数？**
     - 用 `BITFIELD key GET u<day> 0` 一次读出无符号位整数，在应用内存里做位运算统计连续 1 的个数，免去循环调 30 次 `GETBIT`。
- **【如何引到项目上】**：EchoFrame 的高并发弹幕削峰与批量落库选用 **RocketMQ** 而非 Redis Stream，把 Redis 留给热点详情、弹幕首页窗口、在线会话和防刷频控，职责边界见 [RESUME_TARGETS.md](../../RESUME_TARGETS.md#L20-L24)。

---

### Q22. 布隆过滤器（Bloom Filter）的底层原理是什么？为什么不支持删除？有什么替代方案？（★★）

- **【直接背诵版】**：布隆过滤器由**长度 `m` 的二进制位数组**和 **`k` 个独立哈希函数**组成。插入时算出 `k` 个下标并将对应 bit 置 `1`；查询时只要**任一位为 `0` 就绝对不存在**，**全为 `1` 则可能存在**（因哈希碰撞存在一定假阳性误判率）。它**不支持标准删除**，因为多个元素可能共享同一个 `1` 位，清零后会把其他真实存在的元素误判为不存在，破坏“判无必准”的语义。替代方案有三种：① **计数布隆（Counting Bloom）**，改用 4-bit 计数器支持减 1（内存涨约 4 倍且防溢出）；② **布谷鸟过滤器（Cuckoo Filter）**，存元素指纹支持删除且低误判率下空间更省；③ 工程最稳妥的**双布隆定期全量重建后原子切换**。
- **【面试官追问与深挖】**：
  1. **1% 误判率下，布隆过滤器大约需要多少内存？**
     - 按 `m ≈ -(n * ln p) / (ln 2)^2`、`k ≈ (m/n) * ln 2` 估算，1% 误判率平均每元素约需 **9.6 bits**（~1.2B）、`k ≈ 7`；存 1 亿 ID 仅约 120MB。
  2. **初始化容量估小、数据暴涨 10 倍怎么办？**
     - 大量 bit 变 1 导致误判率飙升，需按新规模重建或选用 RedisBloom 支持自动分层扩容的 Scalable Bloom Filter。
- **【如何引到项目上】**：EchoFrame 的 [BitMapBloomUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L11) 用 `new BitMapBloomFilter(10)` 拦视频穿透；创作者逻辑删稿（[CreatorWorkspace.deleteVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L62-L68)）不删布隆位，而是由 [VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L207) 校验 `isDelete==0 && status==2` 兜底。

---

### Q23. 线上 Redis 突然变慢或延迟毛刺，如何系统排查？（★★）

- **【直接背诵版】**：线上 Redis 变慢按“基线 → 命令与 Key → 持久化与内存 → 网络连接”六步漏斗定位：
  1. **测基线**：`redis-cli --intrinsic-latency 100` 排查宿主机 CPU 争抢或网络抖动。
  2. **查慢日志**：`SLOWLOG GET`（默认阈值 10ms）抓出 `KEYS *`、大集合 `HGETALL/SMEMBERS` 等 `O(N)` 命令。
  3. **查 BigKey 与集中过期**：看大对象读写、同步 `DEL` 或大批 Key 同秒过期卡住主循环。
  4. **查 `fork` 与刷盘**：`INFO stats` 看 `latest_fork_usec`，`INFO persistence` 看 `aof_delayed_fsync`。
  5. **查内存与 Swap**：看是否触达 `maxmemory` 频繁同步淘汰（`evicted_keys`）、高碎片率或触发 Swap。
  6. **查连接风暴**：排查客户端短连接频繁握手或输出缓冲区打满。
- **【面试官追问与深挖】**：
  1. **`SLOWLOG` 耗时包含网络传输和排队时间吗？**
     - **不包含**，只记命令在主线程的纯执行耗时。若客户端慢但 `SLOWLOG` 为空，优先查网络 RTT、BigKey 网卡拥塞、客户端连接池排队，或主线程被 `fork`/集中过期卡住。
  2. **AOF `everysec` 磁盘忙时为何会拖慢主线程？怎么缓解？**
     - 后台 `fsync` 超 2 秒未完会阻塞主线程写缓冲；需隔离磁盘 I/O 争抢，必要时评估 `no-appendfsync-on-rewrite yes`（权衡：重写期宕机风险增大）。

---

### Q24. Redis 如何实现分布式限流？固定窗口、滑动窗口、令牌桶和漏桶有何取舍？（★★）

- **【直接背诵版】**：分布式限流常用 Redis + Lua 封装原子判定，四种经典算法各有侧重：
  1. **固定窗口**：按秒/分钟拼 Key 做 `INCR + EXPIRE`，实现极简、`O(1)` 内存，但在窗口交界处存在 **2 倍临界突发**。
  2. **滑动窗口**：用 **ZSet** 存毫秒时间戳和唯一 ID，Lua 执行 `ZREMRANGEBYSCORE` 清理过期再判 `ZCARD` 并 `ZADD`，消除临界突发但高并发内存消耗大。
  3. **令牌桶**：Lua 在 Hash 记录剩余令牌与上次时间，请求到来时**惰性补桶并扣减**，`O(1)` 空间，既控均速又允许合理短时突发，最主流（Redisson `RRateLimiter` 同理）。
  4. **漏桶**：恒定速率流出整形平稳，但无法弹性消化合法突发流量。
- **【面试官追问与深挖】**：
  1. **ZSet 滑动窗口若直接拿时间戳当 Member 会出什么 Bug？**
     - 同毫秒多请求会覆盖同 Member 导致少计数；Member 必须拼 `时间戳 + UUID/序列号` 保证唯一。
  2. **多台应用机时钟不一致导致窗口错位怎么办？**
     - 在允许效果复制（Redis 5.0+）的前提下，在 Lua 内部调 `redis.call('TIME')` 统一使用 Redis 单点时钟。
- **【如何引到项目上】**：EchoFrame 点赞防刷（[LikeServiceImpl.crawlerLikeDetect()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/LikeServiceImpl.java#L129-L139)）和收藏防刷（[FavoriteServiceImpl.crawlerFavoriteDetect()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/FavoriteServiceImpl.java#L146-L155)）复用 [CounterUtil.incrAndGetCounter()](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/CounterUtil.java#L40-L90)，底层正是 **固定时间窗口 + Redisson Lua**（每分钟 `WARN_COUNT = 2`，TTL 80s），面向高对抗场景可平滑升级为 Lua 令牌桶。

---

### Q25. 缓存预热、缓存降级与多级缓存（Caffeine + Redis）如何设计并权衡一致性？（★）

- **【直接背诵版】**：三板斧分别解决冷启动、容灾和极热抗压：
  1. **缓存预热**：防止上线或大促零点打穿 DB；小数据可启动加载，大数据必须离线分批限速刷入，忌全表一口气拉爆数据库。
  2. **缓存降级**：给 Redis 设短超时并快速失败，核心读链路走**限流保护下的回源 DB**，非核心推荐/榜单直接返兜底空数据。
  3. **多级缓存（L1 Caffeine + L2 Redis）**：极热 Key 放 JVM 堆内实现零 RTT 读取，把绝大部分流量挡在 Redis 前；代价是各节点本地缓存存在不一致窗口，常用 **极短 TTL（5~30s）+ Redis Pub/Sub / MQ / Canal 广播失效** 收窄窗口。
- **【面试官追问与深挖】**：
  1. **Caffeine 为何比 Guava Cache 更受青睐？**
     - 采用 **W-TinyLFU** 淘汰算法（融合频率过滤与分段 LRU）和异步读写缓冲减少锁竞争，吞吐和命中率均领先。
  2. **配本地缓存要注意什么 JVM 隐患？**
     - 必须设 `maximumSize/maximumWeight` 和 TTL 防堆 OOM，且不放超大对象以免频繁晋升老年代诱发 Full GC。
- **【如何引到项目上】**：EchoFrame 已落地启动预热（[FullSyncVideoToBloom](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToBloom.java#L16-L35)）与 Redis 异常回源降级（[BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L22-L31)、[BulletServiceImpl.getBulletList()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L41-L61)）；若遇爆款视频热点，可在读链前叠加短 TTL Caffeine 并借 Canal 广播失效。

---

### Q26. Redis 内存碎片率（`mem_fragmentation_ratio`）过高怎么产生、如何治理？（★）

- **【直接背诵版】**：`INFO memory` 中的 `mem_fragmentation_ratio = used_memory_rss / used_memory`（OS 实际分配物理内存 ÷ Redis 记录的数据内存），健康区间为 **1.0 ~ 1.5**。大于 1.5 源于两方面：一是 **jemalloc** 按固定阶梯块分配产生的内碎片；二是业务频繁修改、删除不同长度 Key 留下无法复用的离散空洞（外碎片）。若该值 **`< 1.0`** 则更危险，意味着已触发操作系统 **Swap**，延迟会剧烈恶化。治理上，Redis 4.0+ 可在线开启 **`activedefrag yes`** 自动渐进整理，通过 CPU 占比上下限避免影响业务；极端场景则采用主从切换 + 滚动重启释放内存。
- **【面试官追问与深挖】**：
  1. **开启 `activedefrag` 有什么副作用？怎么控风险？**
     - 整理过程需在主线程拷贝对象并更新指针，会吃 CPU 并造成轻微毛刺；需配好触发门槛（如 `active-defrag-ignore-bytes 100mb`）与最大 CPU 占比（如 `active-defrag-cycle-max 25`）并避开高峰期。

---

### Q27. Redis 客户端 Lettuce 和 Jedis 有什么区别？Spring Boot 3 为何默认用 Lettuce？（★）

- **【直接背诵版】**：核心差异在网络模型与线程安全性。**Jedis** 基于同步阻塞 BIO，单连接非线程安全，多线程只能依赖 `JedisPool`，高并发下每活跃线程占一条 TCP 连接，连接数容易膨胀。**Lettuce** 底层基于 **Netty 非阻塞异步 NIO**，**单条连接默认线程安全、可被多线程共享复用**，大幅压低服务端连接数和线程切换开销，并原生支持同步、异步与 Reactive 模型——这正是 Spring Boot 2.x/3.x 默认切换为 Lettuce 的原因。不过在 Lettuce 中使用事务（`MULTI`）、阻塞命令（`BLPOP`）或切库时仍需独占连接，应配合连接池使用。
- **【面试官追问与深挖】**：
  1. **Lettuce 可共享单连接，为什么项目里往往还是配了连接池？**
     - 除了事务和阻塞命令独占外，高并发大包读写走单连接易产生队头阻塞，适量连接池能分散并发传输压力。
  2. **Redisson 和 Lettuce / Jedis 定位有何区别？**
     - Lettuce/Jedis 侧重底层原生命令通信（`StringRedisTemplate` 封装）；Redisson 同样基于 Netty，但专攻分布式锁 `RLock`（看门狗）、`RBloomFilter`、`RRateLimiter` 等高级分布式组件。
- **【如何引到项目上】**：EchoFrame 在 Spring Boot 3.5.4 中常规缓存、会话与 Canal 刷新走 Lettuce 连接池（[application.yml](../../EchoFrame/src/main/resources/application.yml#L16-L28)，`max-active: 8`）；同时 [RedissonConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/RedissonConfig.java#L32-L53) 装配 `RedissonClient` 供 [CounterUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/CounterUtil.java#L24-L88) 跑 Lua 脚本，也方便后续把布隆升级为 `RBloomFilter`。

---

### Q28. Redis Cluster 线上扩缩容时槽位迁移如何做到不停服？`MOVED` 与 `ASK` 有何区别？（★）

- **【直接背诵版】**：Cluster 靠**逐槽渐进迁移 + 临时重定向**做到在线不停服。先将目标节点标为 `IMPORTING`、源节点标为 `MIGRATING`，然后循环执行 `CLUSTER GETKEYSINSLOT` + 原子命令 `MIGRATE` 逐批把 Key 搬到目标节点。迁移中途客户端仍按旧表请求源节点：Key 还在源端就直接处理；若已迁走，源端返 **`ASK`** 临时重定向，客户端向目标节点先发 `ASKING` 敲门再重发命令即可完成读写。待整槽迁完，全集群广播 `CLUSTER SETSLOT <slot> NODE <target>` 切表，此后访问旧节点才返 **`MOVED`** 永久重定向，让客户端更新本地槽表。
- **【面试官追问与深挖】**：
  1. **`MOVED` 和 `ASK` 核心区别是什么？为何 `ASK` 不能更新本地槽表？**
     - `MOVED` 表示槽已永久易主，必须刷表；`ASK` 表示迁移进行中，同槽剩余 Key 可能还在源节点，此时改表反而找不到未迁 Key，故仅对当次请求生效。
  2. **在线槽迁移最怕什么？**
     - 最怕 **BigKey**！单次 `MIGRATE` 在源端序列化与目标端反序列化期间同步阻塞主线程，超大 Key 会导致卡顿甚至触发误判故障转移，迁移前必先治大 Key。

---

### Q29. Redis 的数据安全边界是什么？为什么不能把 Redis 当作核心业务主数据库？（★）

- **【直接背诵版】**：Redis 的核心定位是**偏向 AP（高可用与低延迟）的高性能内存缓存与轻量数据结构服务**，存在四条清晰的数据安全边界：第一，**持久化丢数窗口**，RDB 丢快照间隔、AOF 默认 `everysec` 宕机可能丢 1~2 秒写操作（改 `always` 吞吐骤降）；第二，**主从异步复制丢写**，主库确认后尚未同步给从库即宕机，切主后数据永久丢失；第三，**无完整 ACID 事务回滚**及复杂多表约束查询；第四，**内存成本高且受 `maxmemory` 淘汰驱逐**。因此核心交易/主业务数据必须以关系型数据库等持久化引擎为单一事实源，Redis 仅负责可回源重建或容忍短时偏差的读缓存、会话、频控与排行榜。
- **【面试官追问与深挖】**：
  1. **播放量、点赞数这类高写计数先攒在 Redis 再异步刷 MySQL，怎么控制丢数风险？**
     - 明确承认存在 Redis 异常丢失缓冲窗口内计数的残余风险（适合弱一致展示计数，不适用于扣款/发币等强一致账务）；工程上靠缩短刷库周期、明细表定时对账校偏及高可用+AOF 来把误差控制在可接受范围内。
- **【如何引到项目上】**：双项目均严守单一权威事实源：EchoFrame 以 MySQL 为权威源，三连扣币（[VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L375-L430)）在 DB 事务+唯一约束+条件更新内完成，Redis 异常时 [BulletWindows.read()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L22-L31) 可回源 DB；PaperPilot 则用 SQLite WAL 持久队列与单写者围栏保证多文件崩溃一致（[S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L1-L47)）。

---

## 四、一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | Redis 为什么这么快？ | 纯内存 + 单线程无锁无切换 + `epoll` 多路复用 + 紧凑数据结构 + 6.0 网络 I/O 多线程。 |
| **Q2** | 单线程模型与 6.0 多线程 I/O | 6.0 多线程仅分担 Socket 读写与 RESP 解析，命令执行仍单线程（瓶颈在网络/内存，保无锁与原子性）；耗时释放走 BIO。 |
| **Q3** | 5 种基本数据类型与编码 | String(`int/embstr(<=44B)/raw`)、List(`quicklist+listpack`)、Hash/ZSet(`listpack`→`hashtable`/`skiplist+dict`)、Set(`intset/listpack/hashtable`)，单向升级。 |
| **Q4** | SDS 与跳表（为何不用红黑树） | SDS 存 `len/alloc` 做到 O(1) 长度+防溢出+二进制安全；跳表范围查询链表直扫、局部改指针简单、`p=0.25` 约 1.33 指针省内存。 |
| **Q5** | 缓存穿透与布隆/空值配合 | 库缓皆无；入口参数校验 + 共享布隆挡随机垃圾 ID + 短 TTL 空值缓存兜底误判（EchoFrame `BitMapBloomUtil` 需演进为 Redisson `RBloomFilter`）。 |
| **Q6** | 缓存击穿与缓存雪崩治理 | 击穿（单热点）用互斥锁双检或逻辑过期异步刷；雪崩（批过期/宕机）用随机 TTL + 高可用 + 多级缓存限流降级（EchoFrame `BulletWindows` 降级回源）。 |
| **Q7** | 缓存与 DB 双写一致性 4 方案 | 优先“先更 DB 再删缓存（`afterCommit`）”或“Canal 订阅 Binlog 异步刷新”；EchoFrame 叠加 `sourceVersion`/`bullet_revision` 读侧兜底。 |
| **Q8** | RDB vs AOF vs 混合持久化 | RDB `bgsave` 紧凑恢复快但丢间隔；AOF `everysec` 丢 1~2s，7.0 Multi-Part AOF 降内存；混合持久化=RDB 头 + 增量 AOF 尾。 |
| **Q9** | 分布式锁演进与围栏号 | `SET NX PX` + 唯一值 Lua 解锁 + Redisson Watchdog（不传 `leaseTime` 才续期）+ 主从丢锁/RedLock 争议 + **存储侧单调围栏号**（双项目落地）。 |
| **Q10** | 过期删除与 8 种内存淘汰 | 惰性 + 定期（每秒 10 次抽 20 个 >25% 续抽）；8 策略默认 `noeviction`，纯缓存选 `allkeys-lru/lfu`（近似采样 5 个 + 16 槽池；LFU 16b 时间+8b 对数计数）。 |
| **Q11** | 渐进式 Rehash 与触发条件 | 双 `dictht` 按访问和定时逐桶迁；查改删两表查、新增只写 `ht[1]`；扩容负载因子 `>=1`（`bgsave` 时 `>=5` 避 COW），缩容 `<0.1`。 |
| **Q12** | Redis 事务 vs Lua 脚本 | 事务无回滚不能条件分支；Lua 单线程不可打断、可分支省 RTT（同样无回滚）；EchoFrame `CounterUtil` 已用 Lua，审计出 `CanalClient` 需改原子 Lua。 |
| **Q13** | 主从复制全量与增量流程 | 建连 → `PSYNC(replid, offset)` → 命令传播；`offset` 在 `repl_backlog_buffer`（共享环形）内增量，否则全量 RDB + `replication buffer`（独占）。 |
| **Q14** | 哨兵 Sentinel 故障转移 | SDOWN → 达 `quorum` 判 ODOWN → 类 Raft 选多数派 Leader → 选新主（优先度→最大 `offset`→最小 `runid`）→ 切主广播并降级旧主。 |
| **Q15** | Cluster 分片与为何 16384 槽 | `CRC16%16384` 去中心化分片，Hash Tag `{}` 绑定同槽；16384 槽心跳位图仅 2KB（65536 需 8KB）、节点通常 <=1000、压缩效率高。 |
| **Q16** | 大 Key 与热 Key 发现治理 | BigKey（>10KB/5000元素）用 `--bigkeys`/RDB 离线找，拆桶+`UNLINK`（EchoFrame 60s 窗）；HotKey 用 `--hotkeys`/客户端统计，本地缓存 Caffeine + 拆副本。 |
| **Q17** | JWT + Redis 在线态设计 | 本地验签挡伪造流量 + Redis 存活跃令牌实现登出/互踢/封禁（EchoFrame `SessionAuthentication` 统一 HTTP 与 Netty WS，审计 TTL 单位与 Key 前缀）。 |
| **Q18** | `fork()` 与 COW 抖动优化 | `fork` 同步拷贝页表阻塞主线程，COW 写放大+THP(2MB) 易毛刺 OOM；控单实例 <=16GB、关 THP、开 `overcommit_memory=1`、从库备份。 |
| **Q19** | Pipeline vs MGET/MSET | `MGET` 单条原子但限同槽 String；`Pipeline` 打包多类型降 RTT 但非原子、Cluster 可分组发，单批控在几百~1000 条防爆缓冲。 |
| **Q20** | listpack 替代 ziplist | `ziplist` 存前驱长度 `prevlen`(1B/5B) 会触发 `O(N^2)` 连锁更新；7.0 `listpack` 改在末尾存自身总长，从结构上规避连锁更新。 |
| **Q21** | Bitmap / HLL / GEO / Stream | Bitmap(String 位图签到)、HLL(固定 12KB、0.81% 误差算 UV)、GEO(ZSet+GeoHash 附近的人)、Stream(轻量日志队列，高并发削峰仍选 RocketMQ)。 |
| **Q22** | 布隆过滤器原理与不能删 | `m` 位数组 + `k` 哈希；判无绝对准、判有有误判（1% 约 9.6 bit/元素）；共享位不能删，改计数布隆/布谷鸟过滤器或定期重建。 |
| **Q23** | Redis 线上变慢 6 步排查 | 基线延迟 → `SLOWLOG` 慢命令 → BigKey/集中过期 → `latest_fork_usec` 与 `aof_delayed_fsync` → 内存淘汰/Swap → 短连接与输出缓冲。 |
| **Q24** | Redis 分布式限流 4 算法 | 固定窗口有临界突发（EchoFrame `CounterUtil` Lua）、滑动窗口 ZSet 精确但耗内存、令牌桶 Lua 惰性补桶 O(1) 空间许突发、漏桶恒速整形。 |
| **Q25** | 预热、降级与多级缓存 | 分批限速预热；Redis 故障短超时限流降级回源；Caffeine(W-TinyLFU) + Redis 抗热 Key，用短 TTL + MQ/PubSub 广播失效收窄不一致窗口。 |
| **Q26** | 内存碎片率与在线整理 | `rss/used` 正常 1~1.5；`<1` 发生 Swap 极危险，`>1.5` 源自分配阶梯+频繁变长删改；4.0+ 控 CPU 配额开 `activedefrag yes` 或主从滚动重启。 |
| **Q27** | Lettuce vs Jedis 与 Redisson | Jedis BIO 非线程安全靠池化；Lettuce 基于 Netty NIO 单连接可共享（事务/阻塞仍需池）；Redisson 专攻分布式锁/布隆/限流高级封装。 |
| **Q28** | Cluster 在线迁移与 `MOVED/ASK` | `IMPORTING/MIGRATING` + `MIGRATE` 逐批搬迁；迁移中返 `ASK`（带 `ASKING` 临时访问不改槽表），完成后返 `MOVED` 刷表；迁前必治大 Key。 |
| **Q29** | Redis 数据安全边界与定位 | 偏 AP（持久化与主从异步复制均有丢写窗口、无完整 ACID）；只做缓存/会话/频控/锁，核心主数据必须锚定 MySQL/SQLite 等权威持久源。 |
