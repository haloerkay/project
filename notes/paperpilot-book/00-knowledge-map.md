# 第 0 篇：PaperPilot 全景知识地图、40 天阅读路线与跨链路综合题

> **本篇定位**：PaperPilot 核心源码体积远超 EchoFrame（仅 15 个主文件就约 1.85 万行，其中 `agent_graph.py` 4,859 行、`vault_writer.py` 2,488 行、`workflow.py` 2,205 行）。翻开任何一篇教材之前，先花 10 分钟通览本篇“总作战地图”，避免迷失在海量代码里。  
> **源码基线**：`paperpilot` commit `dcfb236`（Python >= 3.10 / FastAPI / LangGraph / SQLite / FTS5 / Sentence-Transformers / Langfuse）。  
> **定位与差异化**：与 EchoFrame（Java 高并发实时通信与分布式中间件）形成零重叠互补——PaperPilot 在简历中专注担当 **Python 复杂多智能体编排与崩溃一致存储引擎**。  
> **严谨审查红线**：所有架构描述严格对齐 [工程审查清单](../engineering-review.md) 与 [简历靶子清单](../../RESUME_TARGETS.md)，分清**源码事实 / 工程推断 / 改进建议**，评测分数严守公开口径，严禁把上游实验写成个人实测。

---

## 0.1 全项目一图看懂：统一入口 → 5 大核心靶子 → 底层基建 → 高频八股

```mermaid
flowchart LR
    subgraph Entry["1. 服务与路由入口"]
        API["FastAPI + ASGI\nweb/server.py"]
        SSE["SSE 流式推送\ntask_events"]
        ROUTE["统一对话路由\norchestrator.py\n快答 / 研究 / 记忆"]
    end

    subgraph Targets["2. 五大核心业务靶子 (PP-1 ~ PP-5)"]
        PP1["PP-1 递归多智能体与四维预算\nagent_graph · fork_policy\nagent_scheduler · research_blackboard\nresearch_sufficiency"]
        PP2["PP-2 工作流断点恢复 (S1)\nworkflow · checkpoint_serde\nruntime_registry · workflow_recovery"]
        PP3["PP-3 崩溃一致单写者存储 (S2)\nvault_write_queue · vault_write_service\nvault_writer"]
        PP4["PP-4 三层上下文压缩与引用审计\ncontext_compaction\nclaim_hygiene · citation_audit"]
        PP5["PP-5 混合检索、多级熔断与评测\nretrieval · web_search · arxiv_reader\ntool_availability · evaluation"]
    end

    subgraph Infra["3. 持久化与外部基建"]
        CKPT[("SQLite Checkpointer\nAsyncSqliteSaver")]
        REG[("SQLite RuntimeRegistry\n租约 + Outbox")]
        QDB[("SQLite Durable Queue\nWAL + Fencing Token")]
        VAULT[("Obsidian Markdown Vault\nStaging / Journal / os.replace")]
        FTS[("SQLite FTS5 + 本地向量\nRRF 混合检索")]
        EXT["外部搜索与学术 API\n5级网页 / 3级学术回退"]
    end

    subgraph Bagu["4. 绑定大厂高频八股"]
        BPy["Python 后端与并发\nGIL · asyncio · Task取消\nFastAPI ASGI · SSE vs WS"]
        BSt["存储与崩溃一致性\nSQLite WAL · Fencing Token\n原子rename/fsync · 乐观锁 · 幂等键"]
        BAg["AI Agent 与编排\nWorkflow vs Agent · LangGraph\n防死循环 · 上下文工程 · 幻觉审计"]
        BRag["RAG 检索与容错评测\nBM25 vs 向量 · RRF融合\n熔断器 · Recall@K · LLM-as-Judge"]
    end

    API --> ROUTE
    API --> SSE
    ROUTE --> PP1
    ROUTE --> PP2
    PP2 --> PP1
    PP1 --> PP4
    PP1 --> PP5
    PP1 --> PP3
    PP2 --> PP3

    PP2 --> CKPT
    PP2 --> REG
    PP3 --> QDB
    QDB --> VAULT
    PP5 --> FTS
    PP5 --> EXT
    REG -.->|"快照 + 终态回放"| SSE

    API --> BPy
    PP1 --> BPy
    PP1 --> BAg
    PP2 --> BAg
    PP2 --> BSt
    PP3 --> BSt
    PP4 --> BAg
    PP5 --> BRag
```

---

## 0.2 总对照表：简历靶子 PP-1~5 × 必看源码区间 × 底层机制 × 八股专题 × 教材篇目

| 简历靶子与优先级 | 目标等级 | 定向必看核心源码（只看最关键区间） | 核心底层机制 | 绑定八股专题 | 对应教材篇目 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **全局地基**（入口与统一路由） | 基础必通 | [server.py](../../paperpilot/web/server.py#L79-L116)、[orchestrator.py](../../paperpilot/src/conversation/orchestrator.py#L323-L364)、[quick_answer.py](../../paperpilot/src/conversation/quick_answer.py#L113-L198)、[server.py:task_events](../../paperpilot/web/server.py#L1829-L1898) | FastAPI lifespan 逆序清理、无副作用路由、有界快答（3 源）、SSE 双通道推流 | [09 计网(SSE vs WS)](../bagu/09-network.md)、[11 Python后端](../bagu/11-python-backend.md)、[12 AI Agent](../bagu/12-ai-agent-rag.md) | [第 1 篇：全局架构与统一路由](01-architecture-and-routing.md) |
| **PP-1 递归多智能体调度**（`P0 王牌`） | **L4** | [ARCHITECTURE.md](../../paperpilot/docs/ARCHITECTURE.md#L47-L90)、[models.py](../../paperpilot/src/research/models.py#L81-L202)、[fork_policy.py](../../paperpilot/src/research/fork_policy.py#L135-L263)、[agent_scheduler.py](../../paperpilot/src/research/agent_scheduler.py#L46-L309)、[research_blackboard.py](../../paperpilot/src/research/research_blackboard.py#L285-L568)、[research_sufficiency.py](../../paperpilot/src/research/research_sufficiency.py#L385-L531) | 同质单图递归 Fork、父节点让出槽位公平调度、SQLite 事务四维预算与可退还 Token 租约、确定性充分性终止 | [11 Python后端(asyncio/锁)](../bagu/11-python-backend.md)、[12 AI Agent(编排/防死循环)](../bagu/12-ai-agent-rag.md) | [第 2 篇：同质递归 AgentGraph 与四维预算](02-recursive-agent-graph-and-budget.md) |
| **PP-2 工作流断点恢复**（`P0`） | **L4** | [S1_PERSISTENT_WORKFLOW_STATE.md](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L1-L69)、[checkpoint_serde.py](../../paperpilot/src/research/checkpoint_serde.py#L12-L35)、[workflow.py](../../paperpilot/src/research/workflow.py#L2118-L2205)、[runtime_registry.py](../../paperpilot/src/research/runtime_registry.py#L538-L700)、[workflow_recovery.py](../../paperpilot/src/research/workflow_recovery.py#L237-L260) | `AsyncSqliteSaver`、两阶段 HITL 确认与续跑、纯函数恢复决策与调用方执行分离、CAS 租约、SSE 快照与终态回放 | [08 分布式(状态机/幂等)](../bagu/08-distributed-search-storage.md)、[11 Python后端](../bagu/11-python-backend.md)、[12 AI Agent(LangGraph)](../bagu/12-ai-agent-rag.md) | [第 3 篇：工作流断点恢复与 SSE 重连](03-workflow-checkpoint-recovery.md) |
| **PP-3 崩溃一致存储引擎**（`P0 王牌`） | **L4** | [S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L1-L70)、[vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L776-L976)、[vault_write_service.py](../../paperpilot/src/research/vault_write_service.py#L395-L565)、[vault_writer.py](../../paperpilot/src/research/vault_writer.py#L2206-L2360)、[vault_writer.py:recover](../../paperpilot/src/research/vault_writer.py#L2401-L2488) | SQLite WAL 持久队列、单写者租约与递增围栏号（Fencing Token）、Staging/Journal、哈希乐观并发、`os.replace` 原子交换、启动恢复 | [08 分布式(围栏/幂等)](../bagu/08-distributed-search-storage.md)、[11 Python后端(SQLite WAL/原子写)](../bagu/11-python-backend.md) | [第 4 篇：单写者崩溃一致存储引擎](04-single-vault-writer.md) |
| **PP-4 上下文压缩与引用审计**（`P1`） | **L3** | [context_compaction.py](../../paperpilot/src/research/context_compaction.py#L15-L187)、[claim_hygiene.py](../../paperpilot/src/research/claim_hygiene.py#L47-L115)、[citation_audit.py](../../paperpilot/src/research/citation_audit.py#L109-L341) | L1 工具输出落盘回读、L2 确定性裁剪、L3 校验后语义折叠、断言卫生过滤与确定性/语义引用审计 | [12 AI Agent(上下文压缩/幻觉)](../bagu/12-ai-agent-rag.md) | [第 5 篇（上半）：上下文压缩与引用审计](05-context-retrieval-and-evaluation.md) |
| **PP-5 混合检索与容错评测**（`P1`） | **L3** | [S5_OPTIONAL_SEMANTIC_HYBRID_RETRIEVAL.md](../../paperpilot/docs/S5_OPTIONAL_SEMANTIC_HYBRID_RETRIEVAL.md#L1-L72)、[retrieval.py](../../paperpilot/src/research/retrieval.py#L515-L697)、[web_search.py](../../paperpilot/src/tools/web_search.py#L226-L291)、[tool_availability.py](../../paperpilot/src/research/tool_availability.py#L66-L237)、[drbench2/README.md](../../paperpilot/experiments/drbench2/README.md#L1-L81) | SQLite FTS5 + 向量 + 图邻居 RRF 混合排序、向量异常降级全文、5 级网页/3 级学术回退与熔断器、公开离线评测口径 | [08 分布式(熔断降级)](../bagu/08-distributed-search-storage.md)、[12 AI Agent(RAG/RRF/评测)](../bagu/12-ai-agent-rag.md) | [第 5 篇（下半）：混合检索、熔断与评测](05-context-retrieval-and-evaluation.md) |

---

## 0.3 推荐阅读路线（配合 40 天投递计划：PaperPilot 阶段 12/23 – 12/31）

> **核心原则**：PaperPilot 文件大，**严禁从头通读几千行源码**！严格按教材圈出的“必看行号区间”精读，**工作日目标 L2（定位 + 解释分支），周末/元旦集中做 L3/L4 脱稿复述与故障推演验收**。

| 日期 | 对应模块与优先级 | 必读教材切片 | 验收目标 |
| :--- | :---: | :--- | :--- |
| **12/23**（周三） | 全局地基 + 路由 | [第 1 篇：全局架构与统一路由](01-architecture-and-routing.md) | 画出 FastAPI → 路由分流 → Workflow/QuickAnswer → SSE 全景图（**L2**） |
| **12/24**（周四） | **PP-1 上**（P0） | [第 2 篇前半](02-recursive-agent-graph-and-budget.md)（同质单图、Fork 门控、公平调度器） | 讲清父节点为何让出槽位防死锁、递归边界条件（**L2**） |
| **12/25**（周五） | **PP-1 下**（P0） | [第 2 篇后半](02-recursive-agent-graph-and-budget.md)（SQLite 预算租约、受保护额度、充分性终止） | 推演并发申请/重复申请/部分消耗/重复释放（**L2→L3**） |
| **12/26**（周六·周末） | **PP-2**（P0）+ PP-1 升 L4 | [第 3 篇：工作流断点恢复](03-workflow-checkpoint-recovery.md) | 验收 PP-1 达 **L4**；掌握 S1 四层状态归属、恢复决策表与 SSE 重连语义，PP-2 达 **L3→L4** |
| **12/27**（周日·周末） | **PP-3**（P0） | [第 4 篇：单写者崩溃一致存储](04-single-vault-writer.md) | 推演失租约写入、入口发布前后宕机、外部编辑冲突 5 场景矩阵，PP-3 达 **L4** |
| **12/28–12/29**（周一/二） | **PP-4**（P1） | [第 5 篇前半](05-context-retrieval-and-evaluation.md)（三层上下文压缩 + 引用审计） | 讲清 L1/L2/L3 压缩与无损回读、幻觉审计修复链路，PP-4 达 **L2→L3** |
| **12/30**（周三） | **PP-5**（P1） | [第 5 篇后半](05-context-retrieval-and-evaluation.md)（RRF 混合检索、多级回退熔断、评测口径） | 讲清 RRF 降级与 5 级搜索回退、牢记公开评测口径边界，PP-5 达 **L2→L3** |
| **12/31**（周四） | PaperPilot 跨链路复盘 | 回到本篇 `0.4` 10 道跨链路综合题 | 45 分钟小模拟：60 秒口述 + 抽答 4 道综合题，补清盲区 |

---

## 0.4 10 道大厂最爱问的 PaperPilot 跨链路综合题（含高分答题要点）

### 题 1（PP-1 × 双项目对比）：面试官问“你简历既有 Java 弹幕又有 Python Agent，PaperPilot 到底有什么后端工程含金量，而不只是调大模型 API？”
- **一句话定调**：PaperPilot 解决的是**非确定性长耗时 AI 任务在生产落地时的四个纯后端系统工程难题**：资源防失控、长任务断点续跑、本地多文件崩溃一致存储、以及检索与外部依赖降级熔断。
- **三个硬核锚点**：① **PP-1 并发与预算控制**：用 `FairAgentScheduler` 让父协程让出槽位防死锁，用 SQLite 事务维护可退还 Token 租约和根节点受保护额度；② **PP-2 状态机与恢复**：用 `AsyncSqliteSaver` + `RuntimeRegistry` + Outbox 区分待确认/运行中/过期/终态；③ **PP-3 单写者崩溃一致存储**：SQLite WAL 持久队列 + 租约 Fencing Token + Staging/Journal + 文件哈希乐观并发 + `os.replace` 原子交换。
- **与 EchoFrame 互补**：EchoFrame 证明高并发吞吐与分布式中间件实战，PaperPilot 证明复杂长任务调度与强工程鲁棒性（且两项目都在“租约围栏 Token”上形成了跨语言架构共鸣）。

### 题 2（PP-1 并发调度）：如果一个父 Research Agent 占用了并发槽位，然后 Fork 出 2 个子 Agent 并 `await` 它们，并发上限恰好为 1 或 2 时会不会死锁？源码怎么解？
- **死锁成因**：如果父节点持有并发槽位不放，同步等待子节点完成，而子节点又必须排队抢占同一个有限槽位池，就会形成经典的**线程池/信号量父等子饥饿死锁**。
- **源码解法**：[agent_scheduler.py](../../paperpilot/src/research/agent_scheduler.py#L46-L309) 中的 `FairAgentScheduler` 在父节点发起 Fork 并等待子任务期间，显式让父节点**释放/让出当前执行槽位**给子任务队列（并通过轮转公平调度避免单一子树饿死其他分支），待子任务返回后再重新申请槽位继续合成。
- **延伸对比**：这与 Java 线程池里“父任务提交子任务到同一个固定线程池并 `.get()` 阻塞”导致的死锁本质完全一样，面试时主动类比 Java 线程池饥饿死锁会非常加分。

### 题 3（PP-1 四维预算边界）：两个子任务同时向 Blackboard 申请 Token 租约，或者某个子任务重复申请、部分消耗后提前结束、重复释放，预算池怎么保证不超发也不把总预算漏光？
- **串行化保障**：[research_blackboard.py](../../paperpilot/src/research/research_blackboard.py#L285-L568) 把预算账本放在 SQLite 事务中（配合并发锁/事务串行化），每次 `grant` / `topup` / `release` 在原子事务内扣减或退还可用池。
- **幂等与防超发**：重复申请同一个已存在租约时按节点/租约标识幂等返回，不重复扣减；节点提前结束调用 `release` 时，仅把 `granted - consumed` 的未用余额退回公共池，且通过状态标记防止重复释放把余额加爆。
- **受保护额度与全树约束**：为防止子树把全局 Token 吃干导致根节点连最终报告都写不出来，预算池预留了**根节点合成受保护额度**；同时 [ARCHITECTURE.md](../../paperpilot/docs/ARCHITECTURE.md#L64) 还叠加了全树最大耗时、重试上限与根合成宽限时间，共同兜底防死循环。

### 题 4（PP-2 断点恢复边界）：既然 LangGraph 已经有了 `AsyncSqliteSaver` Checkpointer，为什么还要多建一套 `RuntimeRegistry` 和 Outbox？它们不会变成互相冲突的双状态机吗？
- **职责单一归属**：`AsyncSqliteSaver` 是**工作流执行状态的唯一权威真相（Single Source of Truth）**，负责图节点断点与 HITL 中断；`RuntimeRegistry` 则是**轻量运行控制面**，专门管理进程级租约、在线任务索引与终态 Outbox，避免每次列举任务或判活都去反序列化沉重的 Checkpoint Blob。
- **防冲突原则**：启动恢复时由纯函数 [workflow_recovery.py](../../paperpilot/src/research/workflow_recovery.py#L237-L260) 以 Checkpoint 与注册表交叉对账、**只做分类决策（续跑 / 保留等待 / 标记过期 / 保留终态）**，实际动作交由调用方（`web/server.py`）加租约执行。
- **关键边界（防过度承诺）**：SSE 断线重连后，客户端收到的是**当前快照 + Outbox 持久化终态回放**，系统**不承诺**逐条重播崩溃前的所有瞬态中间流事件。

### 题 5（PP-2 × PP-3 协同）：如果研究工作流已经调用 Single Vault Writer 把报告落盘成功，但在写回 LangGraph 下一个 Checkpoint 前进程崩溃，重启续跑会不会重复写入两份笔记？
- **典型崩溃窗口**：这是分布式/持久化工作流里最经典的“外部副作用已生效，但本地状态未推进”的 at-least-once 重放问题。
- **双层幂等兜底**：① 在工作流层，[workflow.py](../../paperpilot/src/research/workflow.py#L253-L365) 的 `_reuse_existing_research_commit` 会先检查本次任务是否已有已提交的落盘记录，若有则直接复用提交结果而不重跑写入；② 在存储队列层，[vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L634-L726) 通过确定性幂等键去重，避免重复入队生成两份重复写入作业。

### 题 6（PP-3 崩溃一致与围栏号）：两个进程同时启动并都认为自己是 Vault Writer（例如旧进程发生 GC/I/O 卡顿导致租约超时），系统如何阻止旧进程把新进程的数据覆盖写坏？
- **租约 + 单调递增围栏号（Fencing Token）**：[vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L776-L976) 每次抢占租约都会在 SQLite 中原子递增 `fencing_token`；所有队列状态推进都经过 `run_fenced` 门禁，校验当前持有者与围栏号仍匹配。
- **磁盘侧二次防线**：落盘前记录目标文件哈希作为乐观锁，采用写临时文件 + `fsync` + `os.replace` 原子替换；在多文件发布阶段，[vault_writer.py](../../paperpilot/src/research/vault_writer.py#L2237-L2262) 结合入口文件状态、Journal/Marker 与文件哈希复核，发现冲突或外部编辑立即触发回滚或隔离，不静默覆盖。
- **双项目共鸣**：这与 EchoFrame MinIO 分片合并 [UploadSessions](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java) 中用递增 `fence` 挡住僵尸合并者是完全同一套 DDIA 分布式思想！

### 题 7（PP-3 外部可见性边界）：Single Vault Writer 能保证“多文件发布在外部 Obsidian/全文搜索眼中是绝对原子的”吗？如果不能，边界在哪里？
- **坦诚说清边界（高分关键）**：**不能！** POSIX/本地文件系统的 `os.replace` 只保证**单文件**替换的原子性，无法把多个 Markdown 文件的发布打包成文件系统级事务。
- **源码与文档实证**：[S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70) 明确说明：在多文件分阶段发布过程中，系统先落叶文件再发布入口文件；在入口发布前，外部读者或文件搜索可能短暂看到部分已落盘的叶文件。
- **系统真正保证的是什么**：保证的是**崩溃可恢复性**（入口发布前崩溃→启动恢复按 Journal 回滚清理；入口发布后崩溃→恢复完成收尾）以及**单文件不出现半写损坏**与**不覆盖外部手工编辑**。

### 题 8（PP-4 上下文压缩与幻觉控制）：深度研究跑十几轮搜几十篇网页，Context 很快就爆了；如果直接把旧消息截断或让 LLM 随便总结，引用链接和证据 ID 丢了怎么办？
- **三层渐进治理**：① **L1 落盘卸载**（`agent_graph.py`）：长工具输出先经单写者落盘（并校验写回字节），上下文只留摘要与文件指针，需要细节时可通过 `file_reader` 按 ID 无损回读；② **L2 确定性裁剪**（`context_compaction.py`）：优先规则化清理已被消费的冗余工具记录，零 LLM 成本；③ **L3 校验后语义折叠**：超阈值才触发 LLM 折叠为结构化状态，并强制校验关键证据 ID 集合未丢失，校验失败则回退保留原文，不盲信摘要。
- **出口双审计**：报告生成前经过 [claim_hygiene.py](../../paperpilot/src/research/claim_hygiene.py#L47-L115) 卫生过滤与 [citation_audit.py](../../paperpilot/src/research/citation_audit.py#L109-L341) 确定性+语义引用审计，拦截未支撑断言与错位引用并尝试修复。

### 题 9（PP-5 混合检索与降级）：为什么混合检索选 RRF（倒数排名融合）而不是直接把 BM25 分数和向量余弦相似度加权求和？如果本地 Embedding 模型加载失败或太慢会怎样？
- **为什么选 RRF**：BM25 分数是无上界正实数（不同查询量纲波动极大），而向量余弦相似度在 `[-1, 1]`，直接加权求和极难做稳定归一化；RRF 公式 $\sum \frac{1}{k + \text{rank}_i}$ 只依赖**排名位次**而非原始分值，免归一化、对异常高分鲁棒且极易融入第三路信号（Obsidian 双链邻居）。
- **锁与降级设计**：[retrieval.py](../../paperpilot/src/research/retrieval.py#L867-L1206) 在向量编码推理期间**不持有数据库/索引锁**，避免阻塞其他读请求；同时按照 [S5 文档](../../paperpilot/docs/S5_OPTIONAL_SEMANTIC_HYBRID_RETRIEVAL.md#L1-L72)，当向量索引不可用、缺失或异常时，自动平滑降级为纯 SQLite FTS5 全文检索，保障主业务可用。

### 题 10（PP-5 外部依赖熔断与评测口径）：外部搜索 API（如网页搜索/学术源）限流或超时怎么处理？另外面试官问起“DeepResearch Bench II 42.70%”，怎么汇报最稳妥？
- **多级回退 + 单次运行熔断**：[web_search.py](../../paperpilot/src/tools/web_search.py#L226-L291) 与 [arxiv_reader.py](../../paperpilot/src/tools/arxiv_reader.py#L98-L161) 构建 5 级网页与 3 级学术回退链；[tool_availability.py](../../paperpilot/src/research/tool_availability.py#L66-L237) 对错误做确定性分类，连续故障触发工具级熔断拦截，防止 Agent 在已挂掉的外部源上反复空转烧 Token，并在必要时触发提前收口。
- **评测口径严守诚信**：主动说明 `42.70%` 出自上游公开仓库 [experiments/drbench2/README.md](../../paperpilot/experiments/drbench2/README.md#L3-L77) 的 **10 题公开子集**、采用 **DeepSeek Judge** 按召回 75% / 分析 17% / 呈现 8% 加权得到的结果，**不是个人实测数据**；重点讲自己读懂的评测防泄露机制、指标构成以及 LLM-as-Judge 的偏差与改进思路。
