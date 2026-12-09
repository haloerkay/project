# 30 天大厂后端日常实习冲刺作战计划（2026-12-08 – 2027-01-08）

> **核心目标**：1 个月后（2027-01-08）达到「双项目源码级熟练 + 高频后端八股成体系 + Hot100 反复刷熟 + 简历可投递」状态。  
> **学习方式**：免本地环境/免跑测试，采用「Agent 链路精讲 → 定点亲眼阅读核心源码片段 → 随时答疑 → 费曼复述与 3 层追问验收」。

---

## 一、战略定调：减法清单与每日节奏

| 项目 | 坚决主攻（花 80% 精力） | 果断收缩 / 跳过（绝不恋战） |
| :--- | :--- | :--- |
| **`EchoFrame`**<br>*(Java 高并发担当)* | `src/` 业务后端核心链路：**Netty 弹幕 WebSocket → RocketMQ 异步削峰 → MySQL 幂等入库 → Canal 订阅 Binlog 更新 Redis/ES → MinIO 租约分片上传** | 跳过 `front/` Vue 前端代码；**收缩 `agent/` 目录**（仅了解 `agentbridge/` 接口边界，不深挖其内部 Prompt/记忆实现） |
| **`PaperPilot`**<br>*(Python Agent 担当)* | `src/conversation/` + `src/research/` + `src/tools/` + `docs/` 核心设计：**统一路由、LangGraph 同质递归 Fork 与四维预算、SQLite Checkpointer 断点恢复、Durable Queue + Single Vault Writer 崩溃一致写入、三路混合检索与降级熔断** | 跳过 `web/static/` 前端页面；跳过 `legacy-archives/` 和历史旧实验脚本 |

### 每日任务配比
- **项目源码精读与问答**：每天推进 1 个核心模块/半条链路（定向看标注行号的核心代码 + 复述验收）
- **绑定当日项目的后端八股**：学完一条代码链路，切 OpenCode Go 把背后中间件/底层原理吃透
- **力扣 Hot100（每日 10 题，重复刷）**：先刷「二叉树」专题（15 题），再按 Hot100 官方顺序依次推进并循环二刷、三刷

---

## 二、4 周作战路线图

### 第 1 周（12/08 – 12/14）：`EchoFrame` 高并发前半段 + Java/网络/MQ/MySQL 八股
- **Day 1-2 (12/08-09)**：链路 1 — 全局分层、`business-schema.sql` 17 张核心表、JWT+Redis 鉴权、布隆过滤器/热点缓存/一键三连防重 ｜ 绑定 **Java 基础 & Spring** 八股
- **Day 3-4 (12/10-11)**：链路 2 — Netty 弹幕 WebSocket（`NettyService`、`WebSocketHandler`、`DanmakuSendQueue`、`RoomBatchBroadcaster`） ｜ 绑定 **计网 / Netty / epoll / Reactor** 八股
- **Day 5-6 (12/12-13)**：链路 3 — RocketMQ 异步削峰 + `BulletWriteScheduler` 20ms 合并 + `BulletIngestionService` 幂等落库 + `deleted_bullet` 墓碑 + `bullet_revision` 版本缓存 ｜ 绑定 **RocketMQ & MySQL（B+树/MVCC/锁）** 八股
- **Day 7 (12/14)**：第 1 周验收 — 脱稿画完整弹幕时序图 + 3 层连环追问 + 复盘本周 Hot100 错题

### 第 2 周（12/15 – 12/21）：`EchoFrame` 收尾 + 切入 `PaperPilot` 递归调度核心
- **Day 8-10 (12/15-17)**：链路 4 — `CanalClient` Binlog 同步 Redis/ES（含批次内合并屏障）、`UploadSessions` 租约围栏分片合并、快速过 `agentbridge/` 边界 ｜ 绑定 **Redis & ES 缓存一致性** 八股
- **Day 11-14 (12/18-21)**：链路 5 — `PaperPilot` 架构文档、`orchestrator.py` 统一路由、`agent_graph.py` 同质递归 Fork + `FairAgentScheduler` + `ResearchBlackboard` 四维预算与充分性终止 ｜ 绑定 **Python 协程 / FastAPI SSE / Agent 架构** 八股

### 第 3 周（12/22 – 12/28）：`PaperPilot` 可靠性精髓 + 混合检索/评测
- **Day 15-16 (12/22-23)**：链路 6 — `S1` 工作流断点恢复（`AsyncSqliteSaver` / `RuntimeRegistry` / `workflow_recovery.py`）+ `S2` 崩溃一致写入（`VaultWriteQueue` / `VaultWriter` WAL 思想、staging/journal、乐观锁、原子发布） ｜ 绑定 **WAL / 原子 rename / 乐观锁 / 幂等键与租约围栏** 八股
- **Day 17-18 (12/24-25)**：链路 7 — 三层上下文压缩（`context_compaction.py`）、引用审计（`citation_audit.py`）、FTS5 + 语义 + WikiLink 三路 RRF 混合检索（`retrieval.py`）、5 级搜索降级链与熔断器 ｜ 绑定 **RAG / BM25 / RRF / 前缀缓存** 八股
- **Day 19-21 (12/26-28)**：链路 8 — 评测口径（HotpotQA / DeepResearch Bench II 42.70%）+ 设计 1 项后端增强方案（如 FastAPI 令牌桶限流 + 超时熔断）+ 第 3 周脱稿架构验收 ｜ 绑定 **限流 / 熔断 / 可观测** 八股

### 第 4 周（12/29 – 01/08）：简历定稿 + 通用八股补齐 + 全真模拟面试
- **Day 22-24 (12/29-31)**：打磨 1 页纸双项目差异化简历（每项目 3~4 条 STAR 要点）
- **Day 25-27 (01/01-03)**：补齐通用八股（JVM/GC、Linux 排错、HTTPS）+ 20 道项目深挖追问口述演练
- **Day 28-30 (01/04-08)**：至少 2 轮 45 分钟全真大厂一面模拟面试 → **1 月 8 日正式开投**
