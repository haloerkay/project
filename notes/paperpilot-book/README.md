# PaperPilot 从 0 到 1 深度源码与架构实战手册（全 6 篇）

> **源码基线**：`paperpilot` commit `dcfb236`（Python >= 3.10 / FastAPI / SSE / LangGraph / SQLite Checkpointer & FTS5 / Sentence-Transformers / Langfuse）。  
> **定位与减法边界**：在简历中担当 **Python 复杂多智能体编排与崩溃一致存储引擎**（与 EchoFrame Java 高并发中间件完全错位）。由于核心源码单文件体积大（主攻 15 文件约 1.85 万行），全书坚持 **“定向圈定必看行号 + 提炼精简代码骨架 + 故障矩阵推演”**，跳过 `web/static/`、`legacy-archives/` 与旧实验脚本。  
> **严谨口径**：严格遵循 [工程审查清单](../engineering-review.md) 与 [简历靶子清单](../../RESUME_TARGETS.md)，分清源码事实、工程推断与改进建议；每篇末尾配齐「面试 60 秒口述稿」「不能过度承诺的边界」与「分层验收题（参考答案折叠）」。

---

## 全书目录与核心重点星级导航

先看 **[第 0 篇：全景知识地图](00-knowledge-map.md)** 建立全局视野，再按优先级从 **`★★★`（P0 王牌，冲刺 L4）** 逐篇突破，配合 [40 天冲刺计划](../../STUDY_PLAN.md) 与 [进度看板](../../STUDY_PROGRESS.md) 打卡验收：

| 篇目 | 对应简历靶子 | 重点星级 | 目标等级 | 核心必学内容 |
| :--- | :---: | :---: | :---: | :--- |
| **[第 0 篇：全景知识地图、40 天阅读路线与跨链路综合题](00-knowledge-map.md)** | 全景总索引 | `★★★` | 随查随用 | 全项目全景图（入口 → PP-1~5 → SQLite/Vault/FTS5 → 八股）、PP-1~5 总对照表、PaperPilot 阅读路线、**10 道跨链路综合题与高分要点** |
| **[第 1 篇：全局架构、服务入口与统一对话路由](01-architecture-and-routing.md)** | 全局地基 | `★★★` | 基础必通 | 双项目卖点差异、FastAPI lifespan 逆序装配、`orchestrator.py` 无副作用路由与防误触发、`quick_answer.py` 3 源有界快答、SSE 双通道推流、FastAPI/ASGI/LangGraph/asyncio 从 0 讲起 |
| **[第 2 篇：同质递归 AgentGraph、Fork 门控、公平调度与四维预算](02-recursive-agent-graph-and-budget.md)** | **PP-1** (P0 王牌) | `★★★` | **L4** | 同质单图递归模型、`fork_policy.py` 门控、`FairAgentScheduler` 父让槽防死锁、SQLite 事务四维预算与可退还 Token 租约、根节点受保护额度、确定性充分性终止与并发推演矩阵 |
| **[第 3 篇：基于 SQLite Checkpointer 的工作流断点恢复与 SSE 重连](03-workflow-checkpoint-recovery.md)** | **PP-2** (P0) | `★★★` | **L4** | S1 四层状态归属（`AsyncSqliteSaver` / `RuntimeRegistry + Outbox` / `ChatStore` / `Vault`）、两阶段 HITL 确认与续跑分离、落盘重放复用保护、纯函数恢复决策与调用方执行分离、SSE 快照与终态回放边界 |
| **[第 4 篇：SQLite 持久队列与 Single Vault Writer 崩溃一致存储](04-single-vault-writer.md)** | **PP-3** (P0 王牌) | `★★★` | **L4** | SQLite WAL 持久队列与幂等入队、租约 + 递增围栏号（`run_fenced`）、Staging/Journal、哈希乐观并发与反 TOCTOU `os.replace` 原子交换、入口发布前后宕机与外部编辑冲突 5 场景矩阵、外部可见性边界 |
| **[第 5 篇：三层上下文压缩、引用审计、混合检索、熔断与离线评测](05-context-retrieval-and-evaluation.md)** | **PP-4 / PP-5** (P1) | `★★` | **L3** | L1 落盘卸载与回读校验、L2 确定性裁剪、L3 校验折叠、`claim_hygiene` + `citation_audit` 幻觉审计；SQLite FTS5 + 向量 + 双链邻居 RRF 混合检索与降级、5 级网页/3 级学术回退与熔断器、公开离线评测口径 |

---

## 正确使用姿势（避免迷失在 1.8 万行源码中）

1. **绝不从第 1 行通读超大文件**：`agent_graph.py` 近 5,000 行、`vault_writer.py` 近 2,500 行，严格按每篇篇首列出的 6~8 处“必看源码行号区间”定向点开核对即可。
2. **工作日冲 L2，周末冲 L3/L4**：工作日每天精读半篇教材 + 核对圈定源码，能定位并讲清分支即达 **L2**；周末再合书做 60 秒口述 + 故障推演矩阵，把 P0 三核（PP-1/PP-2/PP-3）稳固到 **L4**。
3. **打通双项目共鸣点**：重点把 **EchoFrame MinIO 租约围栏 ↔ PaperPilot Single Vault Writer 租约围栏**、**EchoFrame WebSocket ↔ PaperPilot SSE**、**Java 线程池父等子死锁 ↔ Python `FairAgentScheduler` 让槽防死锁** 这三组对照背熟，大厂一面极其加分！
