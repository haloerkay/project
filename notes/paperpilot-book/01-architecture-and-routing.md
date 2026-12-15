# 第 1 篇（全局地基 · ★★★）：PaperPilot 全局架构、服务入口与统一对话路由

> **对应简历靶子**：PP-1（递归多智能体调度）与 PP-2（工作流断点恢复）的全局入口底座，统领 PP-1 ~ PP-5 全书视角（目标等级 **L3 → L4**）  
> **源码基线**：`paperpilot/`（Python >= 3.10，commit `dcfb236`），架构事实以最新源码与 [CURRENT_STATUS.md](../../paperpilot/docs/CURRENT_STATUS.md) 为准。  
> **重点分级**：`★★★` 必须吃透并能脱稿画出 ｜ `★★` 理解机制、取舍与边界 ｜ `★` 建立全局认知  
>
> **必看核心源码清单（6 处定向精读区间，免跑测）**：
> 1. [web/server.py:_lifespan()](../../paperpilot/web/server.py#L79-L116) 与 [runtime.py:open_research_runtime()](../../paperpilot/src/research/runtime.py#L1628-L1657) —— 启动装配顺序、SQLite Checkpointer 初始化与停机逆序清理
> 2. [orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L323-L364)（配合 `_explicit_decision` [L237-L286](../../paperpilot/src/conversation/orchestrator.py#L237-L286)、`_continuation_decision` [L136-L177](../../paperpilot/src/conversation/orchestrator.py#L136-L177)、`_decision` [L180-L234](../../paperpilot/src/conversation/orchestrator.py#L180-L234)） —— 无副作用对话路由与防误触发护栏
> 3. [quick_answer.py:answer_quick_search()](../../paperpilot/src/conversation/quick_answer.py#L113-L198)（配合 `_bounded_documents` [L52-L86](../../paperpilot/src/conversation/quick_answer.py#L52-L86)） —— 最多 3 源的有界联网快答与硬引用校验
> 4. [web/server.py:start_research()](../../paperpilot/web/server.py#L1746-L1826)（配合 `_ensure_research_memory` [L578-L611](../../paperpilot/web/server.py#L578-L611)、[runtime.py:confirm_research_start()](../../paperpilot/src/research/runtime.py#L857-L892)） —— 延迟绑定 Memory + 仅持久化确认超步 + 后台异步续跑
> 5. [web/server.py:task_events()](../../paperpilot/web/server.py#L1829-L1898) —— SSE 双通道推流（权威 Checkpoint 对账 + Outbox 断点续传 + 瞬态事件流）
> 6. [workflow.py:build_research_workflow()](../../paperpilot/src/research/workflow.py#L2118-L2188)（配合 `review_brief` [L1109-L1131](../../paperpilot/src/research/workflow.py#L1109-L1131)、[prior_evidence.py](../../paperpilot/src/conversation/prior_evidence.py#L19-L50)） —— 外层 LangGraph 编排图与 Headless Core 隔离契约
>
> **学完本篇你能回答的 5 个核心问题**：
> 1. PaperPilot 与 EchoFrame 在简历上如何做到“卖点零重叠、能力互补”？
> 2. 一次请求从 FastAPI 进入后，如何经过统一路由分流到快答、Memory 问答或深度研究图，最终怎样原子落盘到 Markdown Vault？
> 3. 为什么 `POST /api/conversation/route` 严禁直接启动研究或写知识库？它靠哪些确定性规则压制大模型幻觉路由？
> 4. `POST /api/research` 为什么拆成“同步持久化确认超步 + 后台异步续跑 + SSE 订阅”？确认刚成功进程崩溃怎么恢复？
> 5. FastAPI/ASGI、SSE vs WebSocket、`asyncio`、LangGraph 6 大原语、SQLite WAL+FTS5、Obsidian Vault 各自承担什么工程职责？

---

## 1. 业务痛点与演进对比 `★★★`

### 1.1 项目定位与 EchoFrame 差异化卖点矩阵

大厂后端日常实习面试最忌两个项目同质化。双项目组合在简历和面试中必须分工明确、零卖点重叠：

| 对比维度 | EchoFrame（Java 后端高并发担当） | PaperPilot（Python 复杂 Agent 编排与存储一致性担当） |
| :--- | :--- | :--- |
| **核心业务形态** | 视频社区与千人同房实时弹幕（高 QPS、低延迟短请求、大扇出） | 本地个人深度研究多智能体与长期知识库（分钟级长任务、断点恢复、多文件原子落盘） |
| **网络与通信模型** | Spring Boot (Tomcat HTTP) + Netty 4.2 WebSocket 全双工长连接 | FastAPI (ASGI/Uvicorn) HTTP 控制面 + SSE (`text/event-stream`) 单向事件推送 |
| **并发与调度挑战** | 四组线程池隔离、滑动窗口保序、EventLoop 分片批量广播、MQ 削峰 | `asyncio` 协程并发 + 同质递归 Fork 调度、四维资源预算（线程/工具/Token/时间）与公平租约 |
| **状态与持久化** | MySQL 8 (InnoDB 权威源) + RocketMQ 幂等落库 + Canal 异步刷 Redis/ES | LangGraph `AsyncSqliteSaver` 唯一状态源 + `RuntimeRegistry` 定位与 Outbox + Single Vault Writer 写 Markdown |
| **检索与外部容错** | Elasticsearch + IK 倒排检索、回查 DB 过滤未发布记录 | Vault 外 SQLite FTS5 + 可选本地向量 + 双链一跳 RRF 混合检索；5 级网页 / 3 级学术回退与熔断 |
| **明确的“不做边界”** | 不在 Java 主干展开独立 Python Agent 内部实现 | **非多租户公网 SaaS**（[ARCHITECTURE.md:L18](../../paperpilot/docs/ARCHITECTURE.md#L18)），不做认证、计费、K8s 与多区域容灾 |

### 1.2 演进对比：为什么朴素 Agent 后端写法必崩？

很多开源 AI Agent Demo 把“聊天、联网、写报告、存文件”全塞进一个同步 HTTP 接口。在分钟级深度研究场景下，这种写法会直接触发 5 类真实故障：

| 痛点维度 | 朴素 Demo 写法（反面教材） | 真实生产故障现象 | PaperPilot 当前架构设计（源码事实） |
| :--- | :--- | :--- | :--- |
| **意图分流与成本** | 所有消息直接丢给深度研究 Agent 循环 | 用户仅打招呼或问单一事实，却创建 Checkpoint、Fork 子 Agent、烧掉数万 Token 并等待数分钟 | 入口前置无副作用 `Conversation Orchestrator`（[orchestrator.py:L323](../../paperpilot/src/conversation/orchestrator.py#L323)），分流 6 种动作；闲聊与快答**绝不进入** `Research Workflow` |
| **长任务与超时** | 在 `POST /research` 里同步 `await` 跑完研究 | 默认研究墙钟上限 1200s（[default.yaml:L70](../../paperpilot/configs/default.yaml#L70)），浏览器与代理必超时断连；进程重启后内存状态蒸发 | `POST /api/research` 仅同步持久化确认超步即返回，后台 `asyncio.create_task` 续跑；状态落盘 SQLite Checkpointer，进度走 SSE + Outbox 补发 |
| **写入控制权** | 模型判断后直接调工具改写知识库文件 | 一次幻觉路由或未定稿草稿直接覆盖个人知识库，形成不可逆脏数据 | 严格实行**“提案—预览—确认—写入”**闸门：`propose_research` / `propose_memory_write` 仅返回提案，经 LangGraph `interrupt()` 人工确认后由 Single Vault Writer 落盘 |
| **内核与产品耦合** | Research Agent 内部直接耦合 `session_id`、Obsidian 路径 | 离线评测（Rubric）和 CLI 被迫初始化全套 Web/Vault 库，核心逻辑无法复用 | 抽出持久化无关的 Headless Core 契约（[core.py:L92-L130](../../paperpilot/src/research/core.py#L92-L130)）与 `PriorEvidenceBundle` 去身份化投影（[prior_evidence.py:L19-L50](../../paperpilot/src/conversation/prior_evidence.py#L19-L50)） |
| **单库并发锁冲突** | 所有表与子 Agent 高频账本共用同一 SQLite 写锁且未开 WAL | 递归子 Agent 高频申请/释放 Token 租约顶死 Checkpointer 写锁，报 `database is locked` | 开启 WAL + `busy_timeout=5000`，并将并发黑板物理拆至独立 `.blackboard.sqlite`（[runtime.py:L562-L568](../../paperpilot/src/research/runtime.py#L562-L568)），检索索引拆至 `data/retrieval.db` |

> [!WARNING]
> **迁移现状诚实边界（面试防踩坑）**：依据 [CURRENT_STATUS.md:L65-L87](../../paperpilot/docs/CURRENT_STATUS.md#L65-L87) 与 [ARCHITECTURE.md:L45](../../paperpilot/docs/ARCHITECTURE.md#L45)，Headless Core 合同（`CoreResearchRequest`/`CoreResearchResult`）和导入边界单测已实现，但**当前稳定 Web 研究仍由 `src/research/runtime.py` 装配 `ResearchWorkflow` 执行**，CLI/Rubric 迁移尚在分阶段推进中。面试须准确表述为“边界与适配器已抽出，正在渐进迁移”，严禁夸大为全入口已迁完。

---

## 2. 整体架构与流程 `★★★`

### 2.1 目录分层与四大物理存储归属

跳过前端（`web/static/`）与旧归档（`legacy-archives/`），后端呈严格的**四层结构**：

1. **接入与传输层（`web/`）**：[web/run.py](../../paperpilot/web/run.py) 启动 Uvicorn；[web/server.py](../../paperpilot/web/server.py)（2876 行）承载 FastAPI 路由、Lifespan 生命周期管理、启动恢复（`_restore_registered_workflows`）、过期清扫（`_workflow_sweeper`）、租约心跳（`_workflow_lease`）与 SSE 推流。
2. **统一对话应用层（`src/conversation/`）**：[contracts.py](../../paperpilot/src/conversation/contracts.py) 定义 6 个动作枚举；[orchestrator.py](../../paperpilot/src/conversation/orchestrator.py) 做无副作用路由；[quick_answer.py](../../paperpilot/src/conversation/quick_answer.py) 实现 3 源有界快答；[prior_evidence.py](../../paperpilot/src/conversation/prior_evidence.py) 把产品 Memory 命中投影为不透明 `prior://` 句柄。
3. **编排与多智能体核心层（`src/research/` + `src/tools/` + `src/shared/`）**：
   - 外层产品门面与工作流：`runtime.py`（装配 `research` / `memory_note` / `memory_import` / `legacy_migration` 4 条可恢复工作流）、`workflow.py`、`memory_workflows.py`、`runtime_registry.py`、`workflow_recovery.py`。
   - 内层同质研究图：`core.py`、`agent_graph.py`（4859 行，Root/Child/Grandchild 共用同图）、`research_blackboard.py`、`fork_policy.py`、`agent_scheduler.py`、`research_sufficiency.py`、`context_compaction.py`、`citation_audit.py`。
   - 共享能力层：[src/shared/policy.py](../../paperpilot/src/shared/policy.py) 统一同步/异步模型调用；`src/tools/` 提供 `acquire_evidence`、`arxiv_reader`、`browser`、`file_reader`、`calculator`、`notepad`。
4. **四大物理存储边界（单一职责，互不越权）**：
   - **`data/chat.db`（WAL，4 组独立表）**：`ChatStore`（`chat_messages` / `session_meta`，只存报告指针不存正文）、`RuntimeRegistry`（`runtime_workflows` 定位租约表 / `runtime_outbox` SSE 持久事件箱）、`AsyncSqliteSaver`（LangGraph Checkpointer 唯一工作流真相）、`VaultWriteQueue`（持久写任务队列）。
   - **`data/chat.blackboard.sqlite`**：`ResearchBlackboard` 独立库，物理隔离递归研究期的高频并发写锁（[runtime.py:L562-L568](../../paperpilot/src/research/runtime.py#L562-L568)）。
   - **`data/retrieval.db`（WAL）**：SQLite FTS5 虚表 + 可选本地向量缓存，可随时删除重建，绝不反向改写 Markdown（[retrieval.py:L374-L423](../../paperpilot/src/research/retrieval.py#L374-L423)）。
   - **`memory/`（Markdown Vault）**：长期知识**唯一真实来源（SOOT）**，按 `Memories/M-.../` 隔离，受管写入经 `VaultWriteService` → Single `VaultWriter` 串行提交；Obsidian 仅通过 `obsidian://open` 安全 URI 接入（[obsidian.py:L15-L43](../../paperpilot/src/research/obsidian.py#L15-L43)）。

### 2.2 全景分层架构图

```mermaid
flowchart TB
    subgraph Entry["接入层 web/"]
        Browser["浏览器 Web UI"] -->|"HTTP REST + SSE"| FastAPI["web/server.py\nFastAPI + Uvicorn (ASGI)"]
        CLI["CLI / Rubric 评测\n(分阶段迁移中)"] -.->|"Headless 边界"| Core["src/research/core.py\nCoreResearchRequest/Result"]
    end

    subgraph Conv["统一对话应用层 src/conversation/"]
        FastAPI -->|"POST /api/conversation/route"| Orch["orchestrator.py\nConversation Orchestrator\n(无副作用分类路由)"]
        Orch -->|"reply / clarify"| Direct["直接返回文本\n仅写 ChatStore"]
        Orch -->|"quick_search"| QA["quick_answer.py\n有界联网快答 (最多3源)"]
        Orch -->|"memory_answer / propose_memory_write"| MemAPI["Memory 问答与笔记提案 API\n(memory_workflows.py)"]
        Orch -->|"propose_research"| Align["POST /api/alignment\n生成可编辑 Research Brief"]
    end

    subgraph Runtime["编排与工作流层 src/research/"]
        Align -->|"POST /api/research 确认后"| RT["runtime.py\nResearchRuntime (Lifespan 持有)"]
        MemAPI --> RT
        RT --> WF["workflow.py\nResearchWorkflow (外层 StateGraph)\ndraft -> review(interrupt) -> research -> persist"]
        WF --> AG["agent_graph.py\n同质 Research AgentGraph\nRoot(0) -> Child(1) -> Grandchild(2)"]
        Core --> AG
        AG --> Tools["src/tools/\nacquire_evidence / arxiv / browser\nfile_reader / calculator / notepad"]
        QA -->|"acquire_evidence"| Tools
    end

    subgraph Storage["四大物理存储边界 (单一职责)"]
        ChatDB[("data/chat.db (WAL)\nChatStore + RuntimeRegistry/Outbox\n+ AsyncSqliteSaver + VaultWriteQueue")]
        BBDB[("data/chat.blackboard.sqlite\nResearchBlackboard\n四维预算与租约账本")]
        RetDB[("data/retrieval.db (WAL)\nSQLite FTS5 + 可选向量缓存\n可删除重建衍生索引")]
        Writer["Single Vault Writer\nvault_writer.py\n(同卷 staging + journal + 租约围栏)"]
        Vault[("memory/ Markdown Vault\nMemories/M-.../ 唯一知识真相")]
        Obs["Obsidian\n外部阅读器 (安全 URI 接入)"]
    end

    FastAPI <-->|"会话 / 定位租约 / SSE Outbox"| ChatDB
    WF <-->|"Checkpoint 持久化"| ChatDB
    AG <-->|"高频预算租约读写"| BBDB
    WF -->|"持久化写意图入队"| ChatDB
    ChatDB -->|"串行出队"| Writer -->|"原子发布"| Vault
    Vault --> Obs
    Vault -->|"增量同步 + 定期全量对账"| RetDB
    RetDB -->|"只读召回"| WF
    RetDB -->|"只读召回"| MemAPI
```

### 2.3 一次完整请求的端到端全景时序图（路由 → 确认 → 研究 → 落盘 → SSE）

```mermaid
sequenceDiagram
    participant U as 浏览器前端
    participant API as FastAPI事件循环
    participant Orch as 路由与快答服务
    participant Reg as Registry与ChatStore
    participant WF as ResearchWorkflow
    participant AG as ResearchAgentGraph
    participant VW as VaultWriteService线程池

    U->>API: 1. POST /api/conversation/route (message, explicit_action)
    API->>Orch: route_conversation() 显式覆盖 -> 续接规则 -> LLM路由
    Orch-->>API: ConversationDecision (无副作用，不建任务不写库)
    Note over API,Orch: reply/clarify 直写 ChatStore ｜ quick_search 调 /quick-answer ｜ memory_answer 调 /memories/id/answers

    U->>API: 2. POST /api/alignment (propose_research 发起研究提案)
    API->>Reg: register(task_id, workflow_type=research, expires_at)
    API->>WF: runtime.start() -> ainvoke()
    WF->>WF: draft_brief (已选Memory则FTS5召回) -> review_brief 触发 interrupt() 挂起
    WF-->>API: 返回 ResearchBrief 草案 (checkpoint=waiting_confirmation)
    API-->>U: 返回 task_id + brief 确认卡片

    U->>API: 3. POST /api/research (用户点击确认)
    API->>Reg: claim_lease() 抢占执行租约 (防双击并发)
    API->>WF: _ensure_research_memory() 若未选Memory则确定性建 M-suffix 并绑定
    API->>WF: confirm_research_start() -> Command(resume=confirm), interrupt_after=review_brief
    Note over API,WF: 关键边界 - HTTP仅等确认超步落盘SQLite，不等分钟级研究完成
    API->>Reg: append_event(thread_id, confirmed) 写持久 Outbox
    API->>API: _spawn_background() 创建 asyncio.Task 后台执行 _run_research_task
    API-->>U: 立即返回 200 (status=running, task_id, memory_id)

    par 前端建立 SSE 长连接订阅
        U->>API: 4a. GET /api/tasks/task_id/events (带 Last-Event-ID)
        API->>WF: get_workflow_snapshot() 对账权威状态
        API-->>U: 首帧推送 snapshot + 补发 Outbox(confirmed)
        loop 每0.25s轮询对账 + 30s keep-alive
            API->>Reg: list_events(after_sequence) + 检查 task.events
            API-->>U: 推送增量事件 (遇终态后关闭流)
        end
    and 后台协程受 _RUN_SEMAPHORE(1) 与 _workflow_lease 心跳保护
        API->>WF: 4b. continue_research(thread_id) -> graph.ainvoke(None)
        WF->>AG: prepare_research -> planning -> research_agent (Root/Child/Grandchild)
        AG->>AG: think_and_plan <-> use_tools / fork_children -> assess -> synthesize
        AG-->>WF: 返回 ResearchResult (Evidence / report_markdown / stop_reason)
        WF->>VW: persist_result -> asyncio.to_thread(persist_research)
        VW->>VW: 入VaultWriteQueue -> 租约围栏 -> staging+journal -> 原子发布Markdown
        VW-->>WF: 返回 report_markdown + MemoryManifest
        WF-->>API: postprocess_report 置 workflow_status=completed
        API->>Reg: _ensure_report_pointer() 写指针 + append_event(completed)
    end

    API-->>U: 5. SSE 推送 id=N completed 并结束连接
    U->>API: 6. GET /api/tasks/task_id/result 拉取完整报告与证据清单
```

### 2.4 统一产品对话与确认状态机

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> routing: POST /api/conversation/route
    routing --> replying: action=reply
    replying --> idle: 写ChatStore返回
    routing --> clarifying: action=clarify (歧义或缺失Memory)
    clarifying --> idle: 等待用户补充
    routing --> quick_searching: action=quick_search
    quick_searching --> idle: 最多3源联网+硬引用校验
    routing --> memory_answering: action=memory_answer
    memory_answering --> waiting_note_confirm: 用户选择存为笔记
    memory_answering --> idle: 只读结束
    waiting_note_confirm --> idle: confirm写Vault / cancel / expire
    routing --> waiting_research_confirm: action=propose_research (LangGraph interrupt)
    waiting_research_confirm --> waiting_research_confirm: modify修订Brief
    waiting_research_confirm --> idle: cancel或TTL超时86400s
    waiting_research_confirm --> running_research: POST /api/research 确认超步落盘
    running_research --> completed: AgentGraph + VaultWriter落盘
    running_research --> failed: 异常结算且不覆盖终态
    completed --> idle
    failed --> idle
```

---

## 3. 核心源码逐段精读 `★★★`

### 3.1 应用生命周期装配与启动恢复（Lifespan）

**源码位置**：[web/server.py:_lifespan()](../../paperpilot/web/server.py#L79-L116) 与 [src/research/runtime.py:open_research_runtime()](../../paperpilot/src/research/runtime.py#L1628-L1657)

**核心骨架**：
```python
# web/server.py:79-114 & src/research/runtime.py:1639-1657 (合并核心装配顺序)
@asynccontextmanager
async def _lifespan(_app: FastAPI):
    get_chat_store()                                         # 1. 先建 session_meta 表
    get_runtime_registry._registry = RuntimeRegistry(CHAT_DB_PATH)  # 2. 外键依赖 session_meta
    # open_research_runtime 内部:
    #   async with AsyncSqliteSaver.from_conn_string(path) as saver:
    #       saver.serde = paperpilot_checkpoint_serializer() # 3. 白名单反序列化
    #       await saver.setup()
    #       runtime = build_research_runtime(..., checkpointer=saver, write_db_path=path)
    #       await asyncio.to_thread(runtime.vault_write_service.startup_recover) # 4. 先恢复磁盘写日志
    async with open_research_runtime(CHAT_DB_PATH, config=_config) as runtime:
        get_research_runtime._runtime = runtime
        stop_sweeper = asyncio.Event()
        sweeper: asyncio.Task[Any] | None = None
        try:
            await _restore_registered_workflows()            # 5. 再对账 Checkpoint 并续跑
            sweeper = asyncio.create_task(_workflow_sweeper(stop_sweeper))  # 6. 每5s巡检
            yield
        finally:
            stop_sweeper.set()                               # 7. 优雅停机: 先停巡检
            if sweeper is not None:
                sweeper.cancel()
                await asyncio.gather(sweeper, return_exceptions=True)
            await _stop_background_tasks()                   # 8. 再取消所有后台研究协程，最后关 SQLite
            if getattr(get_research_runtime, "_runtime", None) is runtime:
                delattr(get_research_runtime, "_runtime")
```

**逐行拆解**：
1. **建表顺序强依赖**（`server.py:83-84`）：`RuntimeRegistry._ensure_tables()`（[runtime_registry.py:L140-L167](../../paperpilot/src/research/runtime_registry.py#L140-L167)）校验 `session_meta` 已存在并声明级联外键，因此 `ChatStore` 必须早于 `RuntimeRegistry`。
2. **下层先恢复、上层再对账**：先由 `asyncio.to_thread(vault_write_service.startup_recover)` 收口上次崩溃遗留的半截磁盘 journal，再由 `_restore_registered_workflows()`（[server.py:L1338-L1415](../../paperpilot/web/server.py#L1338-L1415)）遍历 Registry 核对权威 Checkpoint，自动续跑 `running` 任务、清理孤儿或过期提案。
3. **逆序优雅停机**：必须按 `停 sweeper → 取消 _BACKGROUND_TASKS → 关闭 AsyncSqliteSaver` 的逆序退出，防止在途协程向已关闭连接写 Checkpoint 报错。

**设计意图与边界**：
- [server.py:L127-L137](../../paperpilot/web/server.py#L127-L137) 显式禁止在 `lifespan` 外创建 `InMemorySaver` 兜底（宁可抛 `RuntimeError`），避免“看似跑通实则重启全丢”的静默事故。
- **源码边界**：后台任务受全局 `_RUN_SEMAPHORE = asyncio.Semaphore(1)`（[server.py:L201](../../paperpilot/web/server.py#L201)）串行保护，单进程同时仅推进 1 棵研究树，贴合个人本地定位而非多租户高并发。

---

### 3.2 统一对话路由器：确定性优先 + 无副作用硬护栏

**源码位置**：[src/conversation/orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L323-L364)（配合 `_explicit_decision` [L237-L286](../../paperpilot/src/conversation/orchestrator.py#L237-L286)、`_continuation_decision` [L136-L177](../../paperpilot/src/conversation/orchestrator.py#L136-L177)、`_decision` [L180-L234](../../paperpilot/src/conversation/orchestrator.py#L180-L234)）

**核心骨架**：
```python
# src/conversation/orchestrator.py:323-364
async def route_conversation(request: ConversationRequest, policy: Any) -> ConversationDecision:
    """Return one validated action without executing that action."""
    # L1：显式 UI 覆盖（memory_only / quick_search / deep_research / save_to_memory），0 Token
    explicit = _explicit_decision(request)
    if explicit is not None:
        return explicit
    # L2：确定性续接规则（防重复追问范围；把“快速联网查”拼回最近用户主题）
    continuation = _continuation_decision(request)
    if continuation is not None:
        return continuation
    # L3：无工具结构化 LLM 分类（tools=[] 阻断任何副作用）
    messages = [
        {"role": "system", "content": _router_prompt()},
        {"role": "user", "content": json.dumps(_request_payload(request), ensure_ascii=False)},
    ]
    response = await call_policy(policy, messages, [])
    try:
        return _decision(_json_object(str(response.get("content") or "")), request)
    except ValueError as exc:
        # 仅允许一次格式修复重试；仍失败则向 HTTP 层抛 502
        repair = {"role": "user", "content": f"ROUTER_FORMAT_REPAIR\nInvalid: {exc}. Return JSON only."}
        repaired = await call_policy(
            policy,
            [*messages, {"role": "assistant", "content": str(response.get("content") or "")}, repair],
            [],
        )
        return _decision(_json_object(str(repaired.get("content") or "")), request)
```

**逐行拆解**：
1. **三级确定性漏斗**：L1 `_explicit_decision` 响应前端显式按钮（缺 Memory 时自动折返 `CLARIFY`）；L2 `_continuation_decision` 用正则 `_QUICK_MODE_COMMAND` 还原前置主题，或在助手刚问范围、用户给出 <=40 字具体回答且命中 `_shared_topic_fragment` 时直接晋级 `PROPOSE_RESEARCH`，消除模型反复追问；L3 才走无工具 LLM 分类并附带最多 1 次 `ROUTER_FORMAT_REPAIR`。
2. **`_decision()` 三道安全降级阀**（`orchestrator.py:195-234`）：
   - `propose_research` 但 `research_ready=False` → 强制降级 `CLARIFY`；
   - 返回了服务动作却在 `response` 中夹带 `?`/`？` → 按**“宁走可逆对话，不误入昂贵流程”**强改 `CLARIFY`（L209-L216）；
   - 需要 Memory 的动作（`memory_answer` / `propose_memory_write`）未选 Memory → 强改 `CLARIFY`。

**设计意图与边界**：
- 路由器虽与 Research Root 共享底层 `runtime.policy`，但绝不共享 Agent 实例、Prompt、Token 预算或 Checkpoint（[UNIFIED_CONVERSATION_ARCHITECTURE.md:L97-L99](../../paperpilot/docs/UNIFIED_CONVERSATION_ARCHITECTURE.md#L97-L99)）。
- **源码边界**：L2 `_shared_topic_fragment`（L122-L133）做双字窗口/ASCII 词匹配，对完全同义改写（如“RAG 检索”答“向量召回”）会自然回落到 L3 由模型理解，不致误判。

---

### 3.3 有界联网快答：3 源上限与硬引用校验

**源码位置**：[src/conversation/quick_answer.py:answer_quick_search()](../../paperpilot/src/conversation/quick_answer.py#L113-L198) 与 `_bounded_documents()` [L52-L86](../../paperpilot/src/conversation/quick_answer.py#L52-L86)

**核心骨架**：
```python
# src/conversation/quick_answer.py:123-186 (精简)
result = await acquisition_tool.execute(query=clean, top_n=6, max_sources=3)
documents = _bounded_documents(result)  # 硬裁: <=3 文档, 每文档 <=8 块且 <=6000 字符, 仅 http/https
answer_id = f"QuickAnswer-{uuid.uuid4().hex}"
if not documents:
    return QuickAnswer(answer_id=answer_id, question=clean, markdown=f"证据不足：{reason}", citations=(), ...)

response = await call_policy(policy, _messages(clean, documents), [])  # 单次无工具 JSON 综合
payload = _json_object(str(response.get("content") or ""))
source_by_id = {item["source_id"]: item for item in documents}         # 程序分配 S1/S2/S3
lines, used_ids = [], []
for claim in payload.get("claims"):
    text = str(claim.get("text") or "").strip()
    valid_ids = tuple(dict.fromkeys(
        str(i) for i in claim.get("source_ids", []) if isinstance(i, str) and i in source_by_id
    ))
    if not text or not valid_ids:
        insufficient.append("省略了一条没有有效网页引用的陈述。")
        continue
    used_ids.extend(valid_ids)
    links = " ".join(f"[{sid}]({source_by_id[sid]['url']})" for sid in valid_ids)
    lines.append(f"- {text} {links}")
```

**逐行拆解**：
1. **三层有界约束**：`top_n=6, max_sources=3` 控网络开销；`_bounded_documents()` 再硬裁每源 8 块、6000 字符，且校验 `http://`/`https://` 前缀防止非法协议链接混入。
2. **代码接管引用句柄**：不让模型手写 URL，只允许引用程序分配的 `S1/S2/S3`；凡引用不在 `source_by_id` 白名单内的陈述直接过滤并记入 `insufficient_evidence` 披露。
3. **零图零库副作用**：[web/server.py:L1603-L1642](../../paperpilot/web/server.py#L1603-L1642) 仅将问答写入 `ChatStore`，绝不创建 Checkpoint 或写 Vault。

**设计意图与边界**：
- **源码边界**：与 `orchestrator.py` 不同，`answer_quick_search()` 未设置 JSON 解析失败时的单次 `REPAIR` 重试，模型格式异常直接映射为 HTTP `502`（[server.py:L1627-L1628](../../paperpilot/web/server.py#L1627-L1628)）。

---

### 3.4 研究确认“两段式提交”：延迟绑定 Memory + 仅持久化确认超步

**源码位置**：[web/server.py:start_research()](../../paperpilot/web/server.py#L1746-L1826)、[_ensure_research_memory()](../../paperpilot/web/server.py#L578-L611)、[runtime.py:confirm_research_start()](../../paperpilot/src/research/runtime.py#L857-L892)

**核心骨架**：
```python
# web/server.py:1757-1820 & src/research/runtime.py:878-884 (精简)
lease = get_runtime_registry().claim_lease(task.task_id, lease_seconds=...)
if lease is None:
    raise HTTPException(status_code=409, detail="该任务正在被另一请求处理")
# (若 now >= expires_at，则走 review("expire") 收口并返回 410)
try:
    # 1. 延迟绑定: 若提案阶段未选 Memory，按 task_id 末尾后缀确定性建 M-<suffix> (FileExistsError 则复用)
    memory_descriptor, auto_created_memory = await _ensure_research_memory(task, lease)
    # 2. 两段式关键: confirm_research_start 内部执行:
    #    await self.graph.ainvoke(Command(resume={"action": "confirm"}), config=config, interrupt_after=["review_brief"])
    #    仅同步推进并落盘确认超步 (confirmed=True)，不等分钟级研究完成!
    state = await get_research_runtime().confirm_research_start(
        task.thread_id, session_id=task.session_id, memory_id=task.memory_id,
    )
    if not get_runtime_registry().renew_lease(task.task_id, lease, lease_seconds=...):
        raise WorkflowLeaseLostError("研究确认期间租约已失效")
except ...:
    get_runtime_registry().release_lease(task.task_id, lease); raise
task.status = "running"
get_runtime_registry().append_event(task.thread_id, "confirmed")       # 3. 持久 Outbox
await task.publish({"type": "confirmed", ...})
_spawn_background(task.task_id, _run_research_task(task, resume_existing=True, lease_token=lease))  # 4. 移交后台
return {"task_id": task.task_id, ..., "status": task.status}
```

**逐行拆解**：
1. **租约防双击互斥（L1757-1762）**：先向 SQLite `RuntimeRegistry` 抢 `lease`，并发重复确认立收 `409`。
2. **延迟创建与幂等绑定（`_ensure_research_memory`，L578-611）**：仅在真正确认时才创建托管 Memory，按 `M-<suffix>` 确定性命名；重试遇 `FileExistsError` 幂等复用，并同步写入 Checkpoint（`aupdate_state(..., as_node="draft_brief")`）与 Registry。
3. **`interrupt_after=["review_brief"]` 保证断点不丢（`runtime.py:878-884`）**：HTTP 返回 `200` 前，`confirmed=True, workflow_status="running"` 已安全落盘 Checkpointer。即便下一毫秒进程崩溃，重启后 `_restore_registered_workflows()` 会识别 `running` 状态并自动续跑。
4. **后台心跳自杀防脑裂（`_workflow_lease`，[server.py:L755-L788](../../paperpilot/web/server.py#L755-L788)）**：后台 `_run_research_task()` 每 `min(5.0, lease_seconds/3)` 续约一次，失败即调 `owner.cancel()` 中止旧协程。

**设计意图与边界**：
- **源码边界（极易被问倒的隐藏细节）**：`start_research()` 传给 `_run_research_task()` 的是 `resume_existing=True`（L1818），进入 `runtime.continue_research()` → `self.graph.ainvoke(None)`（[runtime.py:L992-L1001](../../paperpilot/src/research/runtime.py#L992-L1001)），**而非**流式 `astream`！因此 [server.py:L1129-L1154](../../paperpilot/web/server.py#L1129-L1154) 的 `_stream_confirm()` 在当前生产确认路径中并未被调用，节点级 `execution_events` 是在 `continue_research()` 整体返回后才一次性发布。

---

### 3.5 SSE 双通道推流：权威快照 + 持久 Outbox + 瞬态事件

**源码位置**：[web/server.py:task_events()](../../paperpilot/web/server.py#L1829-L1898)

**核心骨架**：
```python
# web/server.py:1829-1898 (精简主循环)
@app.get("/api/tasks/{task_id}/events")
async def task_events(task_id: str, cursor: int = 0,
                      last_event_id: str | None = Header(None, alias="Last-Event-ID")) -> StreamingResponse:
    record = get_runtime_registry().get(task_id)
    task = _TASKS.get(task_id) if record.workflow_type == "research" else None
    cursor = max(0, cursor, int(last_event_id or 0))  # 兼容标准 Last-Event-ID 断线续传

    async def stream():
        current, live_cursor = cursor, 0
        snapshot = await get_research_runtime().get_workflow_snapshot(record.workflow_type, record.thread_id)
        checkpoint_status = derive_workflow_status(record, snapshot)
        _reconcile_workflow_outbox(record, snapshot, checkpoint_status)  # 权威状态补齐缺失终态
        yield f"data: {json.dumps({'type': 'snapshot', 'status': checkpoint_status, ...})}\n\n"
        last_keepalive = time.monotonic()
        while True:
            # 通道 A：持久 Outbox（带 id: sequence，存 confirmed/completed/failed/cancelled/expired）
            for item in get_runtime_registry().list_events(record.thread_id, after_sequence=current):
                current = item.sequence
                yield f"id: {current}\ndata: {json.dumps({'type': item.event_type, 'sequence': current, ...})}\n\n"
                if item.event_type in {"completed", "failed", "cancelled", "expired"}: return
            if checkpoint_status in {"completed", "failed", "cancelled", "expired"}: return
            # 通道 B：进程内瞬态事件（刻意 pop sequence、不写 id:，防污染 Outbox 游标）
            if task is not None:
                for event in tuple(task.events):
                    if int(event.get("sequence", 0)) > live_cursor:
                        live_cursor = int(event["sequence"])
                        transient = dict(event); transient.pop("sequence", None)
                        yield f"data: {json.dumps(transient)}\n\n"
            if time.monotonic() - last_keepalive >= 30:
                yield ": keep-alive\n\n"; last_keepalive = time.monotonic()
            await asyncio.sleep(0.25)
            # 每轮重读权威 Checkpoint 并对账 Outbox (L1890-1897 略)
    return StreamingResponse(stream(), media_type="text/event-stream")
```

**逐行拆解**：
1. **首帧权威快照**：重连后先从 Checkpointer 对账推导 `checkpoint_status` 并推 `snapshot`，绝不轻信易失的内存 `task.status`。
2. **双通道游标严格隔离**：`runtime_outbox`（[runtime_registry.py:L176-L190](../../paperpilot/src/research/runtime_registry.py#L176-L190)）通过 `(thread_id, event_type)` SHA-256 幂等去重并赋予单调 `sequence`，写出 `id: {current}` 供浏览器自动续传；内存 `task.events` 不写 `id:`，避免覆盖 Outbox 游标。
3. **崩溃丢事件兜底**：每轮循环执行 `_reconcile_workflow_outbox()`（[server.py:L920-L928](../../paperpilot/web/server.py#L920-L928)），即便上次落盘完成但来不及写 Outbox 就崩溃，也能从 Checkpoint 幂等补发终态。

**设计意图与边界**：
- **源码边界与改进建议**：虽然 `ResearchTask` 定义了基于 `asyncio.Condition` 的 `wait_after()`（[L189-L196](../../paperpilot/web/server.py#L189-L196)），但 `task_events()` 实际仍用每 `0.25s` 同步轮询 SQLite。单人本地场景成本低且天然兼容跨重启对账；若面向多并发连接，建议改为事件通知驱动 + 低频对账。

---

### 3.6 外层 `ResearchWorkflow` 编排图与 Headless Core 隔离契约

**源码位置**：[src/research/workflow.py:build_research_workflow()](../../paperpilot/src/research/workflow.py#L2118-L2188)、[review_brief()](../../paperpilot/src/research/workflow.py#L1109-L1131)、[src/conversation/prior_evidence.py](../../paperpilot/src/conversation/prior_evidence.py#L19-L50)

**核心骨架**：
```python
# src/research/workflow.py:2118-2150 (默认配置命中 use_root_agent_report=True)
def route_after_review(state: ResearchWorkflowState) -> str:
    if state.get("workflow_status") in {"cancelled", "expired"}:
        return "terminal"
    return "prepare_research" if state.get("confirmed") else "revise_brief"

builder = StateGraph(ResearchWorkflowState)
builder.add_node("draft_brief", draft_brief)
builder.add_node("review_brief", review_brief)           # 内部 interrupt(_review_payload(brief, state))
builder.add_node("revise_brief", revise_brief)
builder.add_node("prepare_research", prepare_research)
builder.add_node("persist_result", persist_result)       # 内部 asyncio.to_thread(vault_write_service.persist_research)
builder.add_node("postprocess_report", postprocess_report)
builder.add_edge(START, "draft_brief"); builder.add_edge("draft_brief", "review_brief")
builder.add_conditional_edges("review_brief", route_after_review, {
    "prepare_research": "prepare_research", "revise_brief": "revise_brief", "terminal": END,
})
builder.add_edge("revise_brief", "review_brief")
if use_root_agent_report:                                # architecture="legacy" 且 structured_report.enabled=true
    builder.add_node("planning", planning)
    builder.add_node("research_agent", research_agent_graph)  # 嵌入同质 AgentGraph 子图 (继承 Checkpointer)
    builder.add_edge("prepare_research", "planning"); builder.add_edge("planning", "research_agent")
    builder.add_edge("research_agent", "persist_result"); builder.add_edge("persist_result", "postprocess_report")
builder.add_edge("postprocess_report", END)
return builder.compile(checkpointer=effective_checkpointer)
```

**逐行拆解**：
1. **默认主干确认**：依据 [configs/default.yaml:L32-L34](../../paperpilot/configs/default.yaml#L32-L34) 与 [workflow.py:L1017-L1021](../../paperpilot/src/research/workflow.py#L1017-L1021)，默认走 `use_root_agent_report=True`：`draft_brief → review_brief(interrupt) → prepare_research → planning → research_agent(同质子图) → persist_result → postprocess_report → END`；旧版 `review_report`（Red/Blue 复核）保持关闭。
2. **子图 Checkpointer 继承**：[workflow.py:L1032-L1040](../../paperpilot/src/research/workflow.py#L1032-L1040) 通过 `inherit_checkpointer=True, child_checkpointer=effective_checkpointer` 让 Root 及递归子孙共享 SQLite Checkpointer。
3. **去身份化防腐层**：[prior_evidence.py:L27-L46](../../paperpilot/src/conversation/prior_evidence.py#L27-L46) 将 Memory 检索命中按 `sha256(path + summary)[:16]` 投影为 `prior://<digest>` 句柄，真实 Vault 路径仅保留在产品侧 `source_bindings`，确保 [core.py](../../paperpilot/src/research/core.py) 零产品依赖。

---

## 4. 关联底层原理与组件从 0 讲起 `★★★`

### 4.1 FastAPI / ASGI 与 Uvicorn 事件循环

- **WSGI vs ASGI**：传统同步框架（Flask/WSGI）一请求占一线程，面对 20 分钟 SSE 长连接和 10~30 秒 LLM 等待极易耗尽线程池；FastAPI 基于 **ASGI** 与 Uvicorn 单线程事件循环（底层 `epoll`/`kqueue`），把等待网络 I/O 的协程挂起，极低开销维持长连接并原生支持 `StreamingResponse` 与 `lifespan`。
- **同步阻塞雷区与 `asyncio.to_thread()`**：在 `async def` 中直接执行耗时的同步磁盘/网络调用会冻住整个事件循环。PaperPilot 在三处关键边界显式卸载到线程池：[src/shared/policy.py:L31](../../paperpilot/src/shared/policy.py#L31)（同步模型客户端）、[workflow.py:L1752-L1788](../../paperpilot/src/research/workflow.py#L1752-L1788)（`VaultWriteService` 落盘）、[runtime.py:L1654](../../paperpilot/src/research/runtime.py#L1654)（启动 journal 恢复）。*（源码边界：`ChatStore`/`RuntimeRegistry` 短 SQLite 查询在 `server.py` 中直接同步调用，若遇 5 秒锁等仍会短暂阻塞事件循环。）*

### 4.2 SSE（Server-Sent Events）vs WebSocket vs 长轮询

| 维度 | HTTP 长轮询 | SSE（PaperPilot 选型） | WebSocket（EchoFrame 选型） |
| :--- | :--- | :--- | :--- |
| **底层协议** | 反复建连/断连 HTTP | 纯 HTTP，`Content-Type: text/event-stream` | HTTP `Upgrade` 升级为全双工 TCP 帧协议 |
| **通信方向** | 半双工拉取 | **单向（服务端 → 客户端）**，控制命令走 HTTP POST | **全双工双向**（同连接高频收发） |
| **断线续传** | 业务自实现 | `EventSource` 原生自动重连并带 `Last-Event-ID` | 业务自实现重连、心跳与序号补偿 |
| **适用场景** | 极低频通知 | **AI 流式输出、长任务状态推送** | **千人弹幕房间、IM、实时协作** |

SSE 帧以 `\n\n` 结束：`id: <seq>\n` 刷新浏览器续传游标；`data: <json>\n\n` 载业务数据；`: keep-alive\n\n` 为注释心跳，防代理断连（[server.py:L1867-L1888](../../paperpilot/web/server.py#L1867-L1888)）。

### 4.3 Python `asyncio`、GIL 与协程并发控制

- **GIL 与 `asyncio` 的真相**：GIL 只限制多线程并行执行 Python 字节码（影响 CPU 密集型任务，如本地向量推理/大 PDF 解析）；Agent 编排 95% 以上时间处于等待外部 LLM/检索 API 的网络 I/O，`await` 主动让出事件循环，单线程即可并发驱动 10 个子 Agent 网络请求。
- **PaperPilot 中的 3 个实战原语**：① `_RUN_SEMAPHORE = asyncio.Semaphore(1)`（[server.py:L201](../../paperpilot/web/server.py#L201)）串行化顶层研究；② `_spawn_background()`（[L207-L215](../../paperpilot/web/server.py#L207-L215)）保存 Task 强引用防 GC 误回收并用 `add_done_callback` 清理；③ `_workflow_lease()`（[L755-L788](../../paperpilot/web/server.py#L755-L788)）用伴生心跳协程 + `owner.cancel()` 实现租约丢失快速自杀。

### 4.4 LangGraph 核心 6 大概念（对照源码纠偏）

| 原语 | 通用定义 | PaperPilot 真实落地（源码锚定） |
| :--- | :--- | :--- |
| **State** | 整张图共享的 `TypedDict` 状态，节点仅返回增量更新字段 | 外层 [ResearchWorkflowState](../../paperpilot/src/research/workflow.py#L104-L182)、内层 [ResearchAgentState](../../paperpilot/src/research/agent_graph.py#L117-L176) |
| **Node** | 同步或异步函数 `(state, config) -> dict` | `draft_brief`/`review_brief`/`persist_result`；内层 `think_and_plan`/`use_tools`/`fork_children`/`assess_research_state` |
| **Edge / 条件边** | 固定边与路由函数驱动的动态分支/循环 | [workflow.py:L2133-L2142](../../paperpilot/src/research/workflow.py#L2133-L2142) Brief 修订环；[agent_graph.py:L4731-L4762](../../paperpilot/src/research/agent_graph.py#L4731-L4762) 研究迭代环 |
| **Reducer** | `Annotated[list, operator.add]` 等字段合并策略 | **源码事实**：两套 State **均未用**追加 Reducer，全采用**默认覆写语义**！由节点显式去重或压缩裁剪后返回新列表，从而支持 L2/L3 上下文替换而非无限膨胀 |
| **Checkpointer** | 每个 Super-step 持久化快照，按 `thread_id` 索引 | 生产使用 `AsyncSqliteSaver`（[runtime.py:L1641](../../paperpilot/src/research/runtime.py#L1641)）+ `JsonPlusSerializer` 白名单防反序列化攻击（[checkpoint_serde.py:L20-L30](../../paperpilot/src/research/checkpoint_serde.py#L20-L30)） |
| **`interrupt()`** | 人机协同挂起原语，配合 `Command(resume=...)` 唤醒 | [workflow.py:L1117](../../paperpilot/src/research/workflow.py#L1117) 暂停待审 Brief；[memory_workflows.py:L392,L427](../../paperpilot/src/research/memory_workflows.py#L392) 暂停待确认保存笔记 |

> [!TIP]
> **高频考点**：`Command(resume=...)` 唤醒后**会从包含 `interrupt()` 的节点开头重跑**，再次执行到 `interrupt()` 时直接拿到注入值向下走。因此 `interrupt()` 之前的代码必须纯只读、幂等、无副作用（见 [workflow.py:L1109-L1118](../../paperpilot/src/research/workflow.py#L1109-L1118)）。

### 4.5 SQLite WAL 模式与 FTS5 全文检索

- **WAL 读写并发与物理分库**：开启 `PRAGMA journal_mode = WAL`（[runtime_registry.py:L139](../../paperpilot/src/research/runtime_registry.py#L139)）使写操作追加到 `-wal` 文件，实现**读写不互阻塞**；但 SQLite 仍同时只允许 1 个写事务，因此配 `busy_timeout = 5000` 并把高频并发争锁的 `ResearchBlackboard` 物理拆到独立 `chat.blackboard.sqlite`。
- **FTS5 倒排索引**：[retrieval.py:L409-L422](../../paperpilot/src/research/retrieval.py#L409-L422) 建 `memory_chunks_fts` 虚表（`unicode61 remove_diacritics 2` 分词），用 `UNINDEXED` 标注元信息列省空间，仅对标题/正文/WikiLink 建倒排并用 BM25 打分；它是**可删除重建的衍生索引**，返回前必须回验真实 Markdown 哈希。

### 4.6 Obsidian Markdown Vault 契约

- **Markdown 唯一真相 + WikiLink 替图库**：所有长期知识落盘 `memory/Memories/M-.../`（[vault.py:L55-L57](../../paperpilot/src/research/vault.py#L55-L57)），强校验 9 个扁平 YAML Frontmatter 字段（[vault.py:L19-L31](../../paperpilot/src/research/vault.py#L19-L31)），用 Vault 相对 WikiLink 借助 Obsidian 原生反向链接表达关系，省去维护独立图数据库双写一致性的成本。
- **只读视图安全边界**：拒绝绝对路径、`..` 逃逸、symlink 与跨 Memory 写入；绝不碰 `.obsidian/`，仅通过 [obsidian.py:build_obsidian_open_uri()](../../paperpilot/src/research/obsidian.py#L15-L43) 生成 URL 编码后的 `obsidian://open` 跳转链接。

---

## 5. 设计取舍与故障推演矩阵 `★★★`

### 5.1 关键架构取舍（Trade-off）

1. **独立无副作用路由器 vs Research Root 自路由**：多一次几百毫秒轻量分类调用 + 前端二段跳转，换来聊天/快答 0 Checkpoint、0 预算账本和架构级禁写护栏（显式按钮可绕过）。
2. **SQLite + 单进程 `_RUN_SEMAPHORE(1)` vs 外部中间件集群**：放弃多租户横向扩展，换来零运维、离线可恢复与单机确定性，严格匹配个人研究工具定位。

### 5.2 五大真实故障推演矩阵（L4 验收必备）

| 故障场景与时点 | 用户可见结果 | 持久化状态（SQLite / Vault） | 恢复 / 重试动作 | 残留风险与源码边界 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 路由 LLM 返回非法 JSON，或服务动作夹带澄清问句**（[orchestrator.py:L209-L216,L346-L364](../../paperpilot/src/conversation/orchestrator.py#L209-L216)） | 夹带问句自动降级展示澄清问题；非法 JSON 自动修复 1 次，仍失败返回 `502` | 无研究 Checkpoint、无 Registry 记录、无 Vault 写入；仅 `clarify` 写 `ChatStore` | 重发消息，或点 UI 显式模式按钮绕过模型路由 | 仅自动修复 1 次；`quick_answer.py` 无修复重试，JSON 异常直接 `502` |
| **2. `POST /api/research` 确认超步刚落盘，`kill -9` 崩溃**（[server.py:L1787-L1819,L1338-L1406](../../paperpilot/web/server.py#L1787-L1819)） | 前端拿 `200` 或网络断；重连后见状态 `running` | `chat.db` 已绑 `M-<suffix>`，Checkpoint 停在 `review_brief` 后（`confirmed=True`），Vault 已建空目录 | 重启 `_lifespan` → `_restore_registered_workflows()` 识别 `resume_running`，重抢租约调用 `continue_research()` 续跑 | 若崩在建目录后、确认落盘前，状态仍为 `waiting_confirmation`，再次确认捕获 `FileExistsError` 幂等复用 `M-<suffix>` |
| **3. 研究中途浏览器断网刷新，SSE 重连**（[server.py:L1829-L1898](../../paperpilot/web/server.py#L1829-L1898)） | 首帧立得权威 `snapshot`，按 `Last-Event-ID` 补发持久生命周期事件 | Checkpoint 与 `runtime_outbox` 完整存盘；完成后完整报告落 Vault，`/result` 可拉取 | 浏览器 `EventSource` 自动带 `Last-Event-ID` 重连；`_reconcile_workflow_outbox` 兜底补齐终态 | **源码边界**：生产路径走 `continue_research` (`ainvoke`)，节点级 `execution_events` 非实时流式推送；内存 `task.events` 重启即丢 |
| **4. 提案超 24h TTL 过期，或双击“确认”并发请求**（[server.py:L1481-L1486,L1757-L1783](../../paperpilot/web/server.py#L1757-L1783)） | 双击第二请求立收 `409`；超时确认收 `410 Gone` | `_workflow_sweeper`（每 5s）或确认入口推至终态 `expired` 并写 Outbox | 重新发起 `/api/alignment` 生成新提案 | 终态记录在 Checkpoint/Registry 保留 7 天（`terminal_retention_seconds`）后由 sweeper 清理 |
| **5. 后台研究期间租约续期失败（如 SQLite 长阻塞超 60s）**（[server.py:L738-L788,L1229-L1262](../../paperpilot/web/server.py#L738-L788)） | 旧执行器退出；若新执行器接管则继续推进并推送结果 | 新执行器从最新 Checkpoint 续跑；落盘受 `VaultWriteQueue` 幂等键与单写者围栏保护 | 心跳协程失败触发 `owner.cancel()` 转 `WorkflowLeaseLostError` 退出 | 无法撤回已发往外部 LLM/搜索接口的在途 HTTP 请求（可能少量重复耗 Token）；磁盘一致性由下层 Writer 幂等键兜底 |

---

## 6. 面试表达指南 `★★★`

### 6.1 60 秒架构总览口述稿

> “PaperPilot 是面向复杂主题深度研究的本地多智能体与知识库后端，重点解决长任务难续跑、普通对话误触发昂贵研究以及多文件并发写损坏问题。  
> 系统分四层：第一层是 **FastAPI + SSE 接入层**，用 HTTP POST 做控制面、SSE 做单向进度推流，并在 Lifespan 中托管持久运行时、启动恢复和超时清扫；第二层是 **无副作用统一对话路由层**，用‘显式按钮覆盖 → 确定性多轮续接规则 → 无工具结构化分类’三级漏斗分流闲聊、最多 3 源有界快答、Memory 问答和深度研究提案，路由器绝不直接开研究或写库；第三层是 **LangGraph 双层状态机**，外层管 Brief 对齐与 `interrupt()` 人工确认门，确认时先同步落盘确认超步再交后台协程续跑，配合 `AsyncSqliteSaver` 实现崩溃续跑，内层是同质递归研究图；第四层是 **单一职责存储层**，`chat.db` 承接会话、定位租约、Outbox 和 Checkpointer，高频预算黑板与可重建 FTS5 索引独立分库，最终由单写者租约围栏把长期知识原子落盘到 Obsidian 兼容的 Markdown Vault。”

### 6.2 简历一句话参考（按真实参与程度改写）

- 基于 FastAPI + SSE 与 LangGraph 设计“无副作用三级对话路由 + 外层可恢复工作流 + 同质递归研究图”分层后端，隔离普通问答、最多 3 源有界联网快答与深度研究，降低误触发高成本任务风险。
- 通过 SQLite Checkpointer、定位租约与 SSE 持久 Outbox 实现研究确认“两段式提交”（同步落盘确认超步 + 后台租约心跳续跑），支持进程重启状态对账、确认超时自动过期与 `Last-Event-ID` 断线补发。

### 6.3 面试绝不能踩的 4 条红线

1. **绝不说“全入口已全面迁完 Headless Core”**：如实说明契约与边界测试已落地，当前稳定 Web 研究仍经 `ResearchRuntime`/`ResearchWorkflow`，CLI 与 Rubric 正在分阶段迁移。
2. **绝不说“SSE 实时零延迟推送每个节点且永不丢事件”**：明确区分 5 类持久 Outbox 事件（支持 `Last-Event-ID`）与易失内存事件，且指出生产确认后走 `continue_research` (`ainvoke`) 的实时流边界。
3. **绝不说“支持高并发多租户集群 / 零锁冲突”**：坦诚单进程 `_RUN_SEMAPHORE(1)` 与本地 SQLite 定位，被问扩容时再展开多用户演进方案。
4. **绝不把上游基线评测/单测写成个人压测**：按 [notes/engineering-review.md](../engineering-review.md#L25-L26) 注明公开基线条件。

---

## 7. 分层验收自测题 `★★★`

### L2：源码定位与分支解释（读完必看源码后独立回答）

1. 在 [web/server.py:_lifespan()](../../paperpilot/web/server.py#L79-L116) 中，为何必须先 `get_chat_store()` 再建 `RuntimeRegistry`？停机时为何要按 `sweeper → _BACKGROUND_TASKS → Checkpointer` 的顺序关闭？
2. 打开 [orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L323-L364)，上轮助手问“你更关注记忆机制还是调度框架？”，用户答“记忆机制”，会命中哪一级逻辑、返回什么动作、是否调用 LLM？
3. 在 [quick_answer.py:answer_quick_search()](../../paperpilot/src/conversation/quick_answer.py#L113-L198) 中，若实际仅抓取 `S1`/`S2`，模型某条 claim 引用了 `"S9"`，代码如何处理？
4. 在 [web/server.py:start_research()](../../paperpilot/web/server.py#L1746-L1826) 中，`confirm_research_start()` 里的 `interrupt_after=["review_brief"]` 有何作用？未选 Memory 的提案怎样确定 `memory_id`？
5. 在 [web/server.py:task_events()](../../paperpilot/web/server.py#L1829-L1898) 中，为何 Outbox 事件写 `id: {current}`，而内存 `task.events` 刻意去掉 `sequence` 不写 `id:`？

<details>
<summary>L2 参考答案要点</summary>

1. `RuntimeRegistry` 的 `runtime_workflows` 外键依赖 `ChatStore` 创建的 `session_meta` 表；停机须先停止所有仍在读写 Checkpoint 的后台协程，最后才能关闭 `AsyncSqliteSaver`，避免向已关闭连接写入异常。
2. 命中 L2 `_continuation_decision()`（[L158-L177](../../paperpilot/src/conversation/orchestrator.py#L158-L177)）：满足问号上轮、<=40 字非敷衍回答且共享“记忆机制”片段，直接返回 `PROPOSE_RESEARCH`（`requires_confirmation=True`），**不调用 LLM**。
3. [L160-L167](../../paperpilot/src/conversation/quick_answer.py#L160-L167) 校验 `item in source_by_id` 过滤掉 `"S9"`，导致 `valid_ids` 为空，该 claim 被**丢弃**并在 `insufficient_evidence` 中记录省略说明。
4. `interrupt_after=["review_brief"]` 让 HTTP 请求仅同步持久化确认超步（`confirmed=True`）即返回，不等长任务结束；未选 Memory 时 `_ensure_research_memory()` 取 `task_id` 后缀生成确定性 `M-<suffix>`，遇 `FileExistsError` 幂等复用。
5. 浏览器重连会将最后一个 `id:` 放入 `Last-Event-ID`，服务端按其读取 `runtime_outbox` 单调 `sequence`；若内存瞬态事件也写 `id:`，会污染游标导致重连后跳过或错位读取持久事件。

</details>

---

### L3：3 组大厂面试官三层连环追问

#### 追问组 A：统一路由与防误触发设计
- **第 1 层**：为什么不把所有消息直接交给 Research Agent，靠 Prompt 判断要不要调工具？
- **第 2 层**：若 `orchestrator.py` 的模型把 `action` 设为 `propose_research` 又在 `response` 里反问问题，代码如何兜底？
- **第 3 层**：绑定了 Memory 的会话发起研究时，为什么不能把 `memory_id` 直接传进 `CoreResearchRequest`？`prior_evidence.py` 怎么解耦？

<details>
<summary>追问组 A 参考答案要点</summary>

1. 职责与副作用隔离：Research Agent 一启动即产生 Checkpoint、工具挂载与预算开销；前置无工具路由器既控本又从架构上禁止路由层直接写库或启任务。
2. [orchestrator.py:L195-L217](../../paperpilot/src/conversation/orchestrator.py#L195-L217) 检查 `research_ready` 与“服务动作夹带问号”，冲突时按“宁走可逆对话不误入昂贵流程”强制降级 `CLARIFY`；非法 JSON 仅允许 1 次 `ROUTER_FORMAT_REPAIR`。
3. 保证 Headless Core 对 CLI/Rubric/Web 保持持久化与产品无关；`prior_evidence.py` 按 `sha256(path+summary)` 投影为不透明 `prior://<digest>` 传入 Core，真实路径留在产品侧 `source_bindings`。

</details>

#### 追问组 B：FastAPI + `asyncio` + LangGraph 持久化
- **第 1 层**：路由函数都是 `async def`，为什么还要在 `call_policy()` 和 `persist_result()` 用 `asyncio.to_thread()`？漏写会怎样？
- **第 2 层**：`Command(resume=...)` 唤醒 `interrupt()` 后，节点从哪一行开始跑？对 `review_brief` 有什么硬约束？
- **第 3 层**：PaperPilot 的两套 LangGraph State 有没有使用 `Annotated[list, operator.add]` 追加 Reducer？为什么？

<details>
<summary>追问组 B 参考答案要点</summary>

1. 同步 SDK 与同步磁盘 staging/fsync 会阻塞单线程事件循环，拖垮同进程所有 SSE 心跳与 API 响应；`to_thread` 将其卸载到线程池。
2. 从包含 `interrupt()` 的**节点函数开头重跑**，再撞到 `interrupt()` 时直接返回 `resume` 值；因此 `interrupt()` 之前只能做纯只读幂等校验，严禁发模型请求或写库。
3. **未使用**追加 Reducer，全采用默认覆写语义。因为长程研究必须支持 L2 裁剪与 L3 上下文压缩替换旧消息，纯追加列表无法收缩。

</details>

#### 追问组 C：SQLite 存储边界与 SSE 推流一致性
- **第 1 层**：系统维护哪四个物理存储边界？为什么把 `ResearchBlackboard` 从 `chat.db` 拆成独立 `.blackboard.sqlite`？
- **第 2 层**：PaperPilot 选 SSE 而 EchoFrame 选 WebSocket，背后的协议与业务差异是什么？
- **第 3 层**：对照最新源码，当前 `task_events()` 与 `_run_research_task()` 在实时推流上有哪些真实实现边界？

<details>
<summary>追问组 C 参考答案要点</summary>

1. `chat.db`（4 组表）、`chat.blackboard.sqlite`（预算黑板）、`retrieval.db`（可重建 FTS5/向量）、`memory/`（Markdown Vault）。SQLite 单库同时只允 1 写事务，拆出黑板避免子 Agent 高频租约写锁阻塞外层 Checkpointer。
2. EchoFrame 是千人同房高频双向小包低延迟广播，须全双工 WebSocket；PaperPilot 是稀疏控制命令（HTTP POST）+ 长时单向状态回推，SSE 原生 `Last-Event-ID` 续传且纯 HTTP 易穿透代理。
3. ① `start_research` 传 `resume_existing=True` 走 `continue_research()` (`ainvoke`) 而非 `astream`，运行中节点级 `execution_events` 在整图结束后才批量发布；② `task_events()` 每 `0.25s` 轮询同步 SQLite，未接入 `task.wait_after()` 条件变量唤醒。

</details>

---

### L4：故障与架构演进推演题

1. **故障推演**：未绑定 Memory 的会话点击确认后，`_ensure_research_memory()` 刚建好 `M-abc123` 并更新 Checkpoint，但尚未执行 `confirm_research_start()` 进程即崩溃重启。推演重启后的恢复状态、前端展示及用户再次确认是否会建出重复 Memory。
2. **演进设计**：若将 PaperPilot 升级为 200 人同时使用的团队多用户版，指出当前架构最先被打爆的 3 个瓶颈点，给出最小演进方案与引入代价。

<details>
<summary>L4 参考答案要点</summary>

1. `confirm_research_start()` 未落盘，Checkpoint 权威状态仍为 `waiting_confirmation`（且 `bind_research_memory` 的 `aupdate_state` + `ainvoke(None)` 保留了 `interrupt` 挂起点）。重启后 `_restore_registered_workflows()` 仅恢复待确认适配器而不误启动；用户刷新仍见 Brief 卡片；再次确认时若已绑定则直接复用描述符，即使更早崩溃也会按同一 `task_id` 算出 `M-abc123` 捕获 `FileExistsError` 幂等复用，不建重复目录。
2. ① **全局 `_RUN_SEMAPHORE(1)` 单进程执行** → 拆出独立 Worker 集群 + 队列按租户配额调度（代价：增加分发与分布式租约复杂度）；② **SQLite 单写锁与 250ms 轮询 SSE** → 迁至 PostgreSQL（行级锁/MVCC）+ Redis Pub/Sub 驱动 SSE（代价：外部数据库运维与跨机乱序补偿）；③ **本地 Single Vault Writer 与无鉴权** → 增租户鉴权与按 `tenant/memory_id` 分片的文档对象存储串行写者（代价：放弃纯本地 Obsidian 直接挂载，需同步端）。

</details>
