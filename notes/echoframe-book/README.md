# EchoFrame 从 0 到 1 深度源码与架构实战手册（全 6 篇）

> **源码基线**：`EchoFrame` commit `8a93bae`（Java 17 / Spring Boot 3.5.4 / 内部包名 `com.orangecode.tianmu`）  
> **编写原则**：拒绝泛泛而谈——每一篇都严格锚定最新源码行号、贴出最核心的代码骨架、配合 Mermaid 架构/线程切换/状态机图、给出真实并发时间线推演与源码级隐患审计，并把 **7 大后端中间件从 0 到 1 的底层原理**直接揉进真实代码里讲透。  
> **学习边界**：主攻 `EchoFrame/src/` 约 18 个核心类 + `business-schema.sql`；跳过 `front/`，将 `agent/` 收缩至 `agentbridge/` 接口边界。

---

## 全书目录与核心重点星级导航

不要平均用力！按下方星级从 **`★★★`（P0 王牌，必须冲到 L4）** 开始逐篇吃透，配合 [25 天冲刺计划](../../STUDY_PLAN.md) 与 [进度看板](../../STUDY_PROGRESS.md) 打卡验收：

| 篇目 | 对应简历靶子 | 重点星级 | 目标等级 | 核心必学内容 |
| :--- | :---: | :---: | :---: | :--- |
| **[第 1 篇：全局架构、启动全流程、17 张表与 7 大中间件从 0 到 1](01-architecture-and-middleware.md)** | 全局地基 | `★★★` | 基础必通 | 双端口物理拓扑、从 `main()` 到 `CommandLineRunner`/`@Scheduled` 完整启动周期、配置项解密、ArchUnit 防循环依赖、17 张表 ER 与索引、**7 大中间件底层原理深度教材** |
| **[第 2 篇：统一会话鉴权、视频详情热点缓存与高并发一键三连](02-auth-cache-and-triple-action.md)** | **EF-5** (P0) | `★★★` | **L4** | 60 万次 PBKDF2 与 CAS 无感密码升级、JWT+Redis 单点鉴权与防越权、布隆过滤器 + `sourceVersion` + `afterCommit` 删缓存、同视频/跨视频三连毫秒级并发推演 + **4 处源码隐患审计** |
| **[第 3 篇：Netty 高并发弹幕实时广播全链路](03-netty-danmaku-broadcast.md)** | **EF-1** (P0 王牌) | `★★★` | **L4** | 四组线程池 6 次线程切换接力图、TCP 参数与 Pipeline 顺序、`DanmakuSendQueue` 三级配额与 `asyncWindow=2` 滑动窗口保序手工推演、`RoomBatchBroadcaster` EventLoop 分片零锁 + `retainedDuplicate()` 零拷贝 + `generation` 防竞态、压测拐点与 4 大故障矩阵 |
| **[第 4 篇：RocketMQ 异步削峰、按视频合并落库与窗口版本缓存](04-rocketmq-mysql-idempotency.md)** | **EF-2** (P0 王牌) | `★★★` | **L4** | `3s/4s` 双超时防配额泄漏、批消费失败个体 `sendMessageBack`、`BulletWriteScheduler` 20ms 按视频合并 + 单视频串行写 + 毒丸隔离、`BulletIngestionService` 显式 **`READ_COMMITTED`** + 排序 `FOR UPDATE` + `deleted_bullet` 墓碑防复活、`BulletWindows` `LIMIT 501` 游标分页与双版本校验 |
| **[第 5 篇：基于 Canal Binlog 的异构数据最终一致（Redis + ES）](05-canal-redis-es-consistency.md)** | **EF-3** (P0) | `★★★` | **L4** | 4 种缓存一致性方案并发交错对比、`CanalConfig` 启动 `rollback()`、`CanalClient` 批次统计合并与**删除顺序屏障**实例推演、`SearchController` 回查 MySQL 过滤 + **ES 吞异常与 Redis Lua 竞态源码审计** |
| **[第 6 篇：MinIO 分片直传、租约围栏合并、Range 播放与八股总表](06-minio-chunked-upload-and-range.md)** | **EF-4** (P1) + 边界 | `★★` | **L3** | Presigned POST vs PUT 安全本质差异、两段 5s 短事务拆分、`upload_session` 状态机与**僵尸合并者（`fence=1` vs `fence=2`）完整时间线推演**、`matchETag`、HTTP `206/416 Range` 字节流播放、`agentbridge/` & `SKIP LOCKED` 边界 + **全项目八股总映射表** |

---

## 正确使用姿势（防“看懂文档却答不上追问”）

1. **按日切片读**：不要一天把 6 篇全刷完。对照 [STUDY_PLAN.md](../../STUDY_PLAN.md)，每天精读对应的 **半篇或 1 篇**（约 30~45 分钟）。
2. **亲眼打开源码行号**：每篇里都带了可点击的源码路径和行号，读完文字解析后**务必点开对应源码亲眼核对 10 分钟**，把文字转化成肌肉记忆。
3. **合书答验收题**：每篇末尾都有分层验收题（L2 → L3 → L4），合上文档把你的答案直接发给 Antigravity 追问验收，通过后再在 [STUDY_PROGRESS.md](../../STUDY_PROGRESS.md) 升级等级！
