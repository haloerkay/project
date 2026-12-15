# EchoFrame 从 0 到 1 深度源码与架构实战手册（全 7 篇）

> **源码基线**：EchoFrame 上游已重写历史至 `c278e7e`（与旧本地 `8a93bae` 共享完全相同的代码树 `694bf26`，所有源码行号保持一致；Java 17 / Spring Boot 3.5.4 / 内部包名 `com.orangecode.tianmu`）。  
> **编写原则**：拒绝泛泛而谈——每一篇都严格锚定最新源码行号、给出核心代码骨架、配合 Mermaid 架构/时序/状态机图、提供故障推演矩阵与源码级隐患审计，并将 **7 大后端中间件从 0 到 1 的底层原理**直接揉进真实代码里讲透。  
> **严谨边界**：全书严格遵循 [工程审查清单](../engineering-review.md) 与 [简历靶子清单](../../RESUME_TARGETS.md)，明确区分**源码事实**、**工程推断**与**改进建议**；每篇末尾均配有「面试 60 秒口述稿」「不能过度承诺的边界」与「分层验收题（参考答案折叠）」。  
> **学习范围**：主攻 `EchoFrame/src/` 约 18~20 个核心类 + `business-schema.sql`；跳过 `front/`，将 `agent/` 收缩至 `agentbridge/` 接口边界。

---

## 全书目录与核心重点星级导航

不要平均用力！先花 10 分钟通览 **[第 0 篇：全景知识地图](00-knowledge-map.md)** 建立全局索引，再按星级从 **`★★★`（P0 王牌，冲刺 L4）** 逐篇吃透，配合 [学习计划](../../STUDY_PLAN.md) 与 [进度看板](../../STUDY_PROGRESS.md) 打卡验收：

| 篇目 | 对应简历靶子 | 重点星级 | 目标等级 | 核心必学内容 |
| :--- | :---: | :---: | :---: | :--- |
| **[第 0 篇：全景知识地图、40 天阅读路线与跨链路综合题](00-knowledge-map.md)** | 全景总索引 | `★★★` | 随查随用 | 全项目一图看懂（双入口 → 5 大链路 → 7 大中间件 → 八股）、EF-1~5 总对照表、40 天阅读路线、**10 道大厂跨链路综合题与高分要点** |
| **[第 1 篇：全局架构、启动全流程、17 张表与 7 大中间件从 0 到 1](01-architecture-and-middleware.md)** | 全局地基 | `★★★` | 基础必通 | 双端口物理拓扑、从 `main()` 到 4 个 `CommandLineRunner`/定时任务/Ready 事件的完整启动周期、配置项解密、ArchUnit 防循环依赖、17 张表 ER 与索引、**7 大中间件底层原理** |
| **[第 2 篇：统一会话鉴权、视频详情热点缓存与高并发一键三连](02-auth-cache-and-triple-action.md)** | **EF-5** (P0) | `★★★` | **L4** | 60 万次 PBKDF2 与 CAS 无感密码升级、JWT+Redis 单点鉴权与防越权、布隆过滤器 + `sourceVersion` + `afterCommit` 删缓存、同视频/跨视频三连并发推演 + **4 处源码隐患审计** |
| **[第 3 篇：Netty 高并发弹幕实时广播全链路](03-netty-danmaku-broadcast.md)** | **EF-1** (P0 王牌) | `★★★` | **L4** | 四组线程池 6 次线程切换接力图、TCP 参数与 Pipeline 顺序、`DanmakuSendQueue` 三级配额与 `asyncWindow=2` 滑动窗口保序推演、`RoomBatchBroadcaster` EventLoop 分片 + `retainedDuplicate()` 零拷贝 + `generation` 防竞态、上游压测拐点口径与 4 大故障矩阵 |
| **[第 4 篇：RocketMQ 异步削峰、按视频合并落库与窗口版本缓存](04-rocketmq-mysql-idempotency.md)** | **EF-2** (P0 王牌) | `★★★` | **L4** | `3s/4s` 双超时防配额泄漏、批消费失败个体 `sendMessageBack`、`BulletWriteScheduler` 20ms 按视频合并 + 单视频串行写 + 毒丸隔离、`BulletIngestionService` 显式 **`READ_COMMITTED`** + 排序 `FOR UPDATE` + `deleted_bullet` 墓碑防复活、`BulletWindows` `LIMIT 501` 游标分页与双版本校验、6 大故障矩阵 |
| **[第 5 篇：基于 Canal Binlog 的异构数据最终一致（Redis + ES）](05-canal-redis-es-consistency.md)** | **EF-3** (P0) | `★★★` | **L4** | Binlog ROW / 位点回滚、4 种缓存一致性并发交错模型、ES 倒排索引 / IK 分词事实 / NRT 延迟、`CanalClient` 批次统计合并与**删除顺序屏障**、`SearchController` 回查 MySQL 过滤、**4 处真实源码审计（含 Redis Lua 改造脚本）**与 6 大故障矩阵 |
| **[第 6 篇：MinIO 分片直传、租约围栏合并、Range 播放与八股总表](06-minio-chunked-upload-and-range.md)** | **EF-4** (P1) + 边界 | `★★` | **L3+** | S3/MinIO 与 Presigned POST vs PUT 安全本质差异、两段 5s 短事务拆分、`upload_session` 状态机与**僵尸合并者（`fence=1` vs `fence=2`）时序推演**、`matchETag`、HTTP `206/416 Range` 流式播放、`MediaThumbnails` Singleflight、`agentbridge/` & `SKIP LOCKED` 边界 + **全项目八股总映射表** |

---

## 正确使用姿势（防“看懂文档却答不上追问”）

1. **先看总图再切片精读**：先浏览 [00-knowledge-map.md](00-knowledge-map.md) 明确全局位置，再按计划每天精读 **半篇或 1 篇**（约 30~45 分钟），切忌走马观花一天刷完。
2. **亲眼打开源码行号**：每篇均提供相对路径可点击源码锚点，读完文字解析后**务必点开对应源码亲眼核对 10~15 分钟**，验证条件分支与异常处理。
3. **合书口述与折叠自测**：先脱稿演练每篇末尾的「面试 60 秒口述稿」，核对「不能过度承诺的边界」，再不看答案回答「分层验收题（L2 → L3 → L4）」，最后展开 `<details>` 纠偏并向主讲 Agent 汇报验收、更新 [STUDY_PROGRESS.md](../../STUDY_PROGRESS.md)。
