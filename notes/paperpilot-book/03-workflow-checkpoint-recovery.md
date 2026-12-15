# 第 3 篇（PP-2 · P0）：基于 SQLite Checkpointer 的工作流持久化、HITL 挂起、启动恢复与 SSE 断线重连

> **对应简历靶子**：PP-2 —— 工作流断点恢复（P0 核心亮点，目标等级 **L4**）  
> **重点星级**：`★★★`（Python 复杂长任务编排 + 状态机持久化 + 租约与 Outbox + SSE 断线补发，与 EchoFrame Java 实时通信形成完美差异化）  
> **源码基线**：`paperpilot` commit `dcfb236`（只读静态精读，免本地跑测）  
> **必看源码清单（建议按顺序精读以下 8 处核心行号区间）**：
> 1. 设计契约：[S1_PERSISTENT_WORKFLOW_STATE.md](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L1-L69)（重点读 L11–49 四层归属与 SSE 语义、L63–69 五条不变量）
> 2. 序列化白名单：[checkpoint_serde.py](../../paperpilot/src/research/checkpoint_serde.py#L12-L35) + [runtime.py#L1628-L1657](../../paperpilot/src/research/runtime.py#L1628-L1657)（`AsyncSqliteSaver` 装配）
> 3. HITL 挂起与图编排：[workflow.py#L1109-L1131](../../paperpilot/src/research/workflow.py#L1109-L1131)（`review_brief`）、[workflow.py#L2118-L2205](../../paperpilot/src/research/workflow.py#L2118-L2205)（路由、编译与 `Command(resume=...)`）
> 4. 两阶段确认与续跑分离：[runtime.py#L857-L892](../../paperpilot/src/research/runtime.py#L857-L892)（`confirm_research_start`）、[runtime.py#L992-L1001](../../paperpilot/src/research/runtime.py#L992-L1001)（`continue_research`）
> 5. 落盘重放幂等保护：[workflow.py#L253-L365](../../paperpilot/src/research/workflow.py#L253-L365)（`_reuse_existing_research_commit`）与 [workflow.py#L1752-L1789](../../paperpilot/src/research/workflow.py#L1752-L1789)
> 6. 极简控制面与 Outbox：[runtime_registry.py#L148-L194](../../paperpilot/src/research/runtime_registry.py#L148-L194)（双表 Schema）、[runtime_registry.py#L538-L700](../../paperpilot/src/research/runtime_registry.py#L538-L700)（CAS 租约与幂等事件）
> 7. 纯函数恢复分类决策：[workflow_recovery.py#L88-L147](../../paperpilot/src/research/workflow_recovery.py#L88-L147)（身份校验与状态推导）、[workflow_recovery.py#L237-L260](../../paperpilot/src/research/workflow_recovery.py#L237-L260)（启动恢复动作决策）
> 8. 调用方执行、租约心跳与 SSE 重连：[server.py#L734-L787](../../paperpilot/web/server.py#L734-L787)（`_workflow_lease`）、[server.py#L1338-L1451](../../paperpilot/web/server.py#L1338-L1451)（启动恢复）、[server.py#L1829-L1898](../../paperpilot/web/server.py#L1829-L1898)（`task_events` SSE）
>
> **学完本篇你能脱稿回答的 5 个核心面试问题**：
> 1. 为什么有了 LangGraph `AsyncSqliteSaver` 还要额外建一张 `RuntimeRegistry` 表？怎么避免二者演变成互相打架的“双状态机”？
> 2. 用户点击“确认研究”到后台开始跑，为什么故意拆成 `interrupt_after=["review_brief"]` 与 `ainvoke(None)` 两步，而不是一步到位？
> 3. 进程在任意节点崩溃重启后，系统如何严格区分「待人工确认 / 运行中可续跑 / 已过期 / 终态 / 孤儿记录」并安全交接给调用方执行？
> 4. 长任务如果执行超时或事件循环卡顿导致租约过期被另一执行器接管，旧执行器如何避免把已经成功的任务覆盖写坏？
> 5. 浏览器断网或服务端重启后 SSE 重连，能回放什么、不能回放什么？为什么这样划定边界？

---

## 1. 业务痛点与演进对比

深度研究、保存笔记、资料导入和历史迁移这 4 类产品工作流都有两个共同特征：**耗时极长**（深度研究上限 1200s + 300s 根合成宽限）且**包含关键的人机确认边界（HITL, Human-in-the-Loop）**——在写入知识库或启动昂贵检索前，必须暂停等待用户预览、修改、确认或取消。

如果采用最朴素的 Web 后端实现（进程内字典存状态 + 内存队列推 SSE + 无持久 Checkpointer），在真实运行中会立刻暴露 5 类致命故障：

| 维度 | 朴素内存实现（反面教材） | PaperPilot 当前设计（S1 持久化方案） | 解决的核心工程故障 |
| :--- | :--- | :--- | :--- |
| **状态存储与重启恢复** | 任务阶段、提案 Brief、中间证据全放全局 `dict` 或 `InMemorySaver` | `AsyncSqliteSaver` 持久化 LangGraph `State`，成为**唯一工作流状态真相（SSOT）** | 服务崩溃/发布重启后，进行中的研究能从最后一个完成节点续跑，待确认提案不丢失 |
| **定位与多状态机风险** | 在业务表里同步维护 `status = 'running'/'done'` 和一份提案 JSON 副本 | `RuntimeRegistry` 只存 `task/thread/session/memory` 定位、过期时间、租约与极简 Outbox，**不存业务正文与第二状态机** | 避免业务表与 Checkpoint 状态漂移、互相覆盖；身份冲突时只隔离 locator，绝不误删权威 Checkpoint |
| **HITL 确认与自动续跑** | 确认接口与启动恢复共用同一套 `resume` 入口，或直接异步扔后台再落盘确认 | 确认先同步 `Command(resume=...)` + `interrupt_after=["review_brief"]` 落盘，再 `ainvoke(None)` 后台续跑；自动恢复只允许续跑无 `interrupt` 的节点 | 防止崩溃吞掉用户刚提交的确认；防止启动恢复误把等待人工确认的提案自动执行 |
| **并发控制与崩溃接管** | 仅靠进程内 `asyncio.Lock` 保护，无跨请求/重启互斥 | SQLite `BEGIN IMMEDIATE` CAS 抢租（`claim_lease`）+ 后台心跳 `renew_lease` + 失租 `owner.cancel()` 自停 | 防止双击确认、Sweeper 与用户请求同时驱动同一 `thread_id` 造成重复写盘或状态竞态 |
| **SSE 断线与重启重连** | 只靠内存 `list` + `Condition` 推流，重启或跨 worker 查无此任务或丢掉终态 | `GET /api/tasks/{task_id}/events` 先发权威 Checkpoint `snapshot`，再按 `Last-Event-ID`/`cursor` 回放 SQLite `runtime_outbox` 持久化关键/终态事件 | 解决断网、刷新页面、服务重启后前端卡死在“加载中”收不到完成/失败终态的问题 |

> [!NOTE]
> **源码事实 vs 设计边界区分**：`paperpilot` 当前定位是面向个人本地深度研究的单机多智能体后端（见 [ARCHITECTURE.md#L18](../../paperpilot/docs/ARCHITECTURE.md#L18)），四组核心表（Chat Store、Runtime Registry + Outbox、LangGraph Checkpointer、以及 S2 写队列）默认共用同一个本地 SQLite 文件 `data/chat.db`（见 [server.py#L72-L84](../../paperpilot/web/server.py#L72-L84)）。共用物理文件大幅降低了本地部署复杂度，但**逻辑职责严格隔离，绝不互相复制业务状态**。

---

## 2. 整体架构与流程

### 2.1 四层状态归属与调用边界架构图

先建立全局“地图”：弄清哪些数据归谁管、谁能改谁，以及纯函数决策层与调用方执行层的边界。

```mermaid
flowchart TB
    CLIENT["Web 前端 / CLI 客户端"] -->|POST align / research / GET SSE| WEB["Web 适配层 (web/server.py)\n_TASKS 易失缓存 · _workflow_lease · _workflow_sweeper"]

    WEB -->|1. 调用图启动/确认/续跑| RT["ResearchRuntime (runtime.py)\nopen_research_runtime 生命周期管理"]
    WEB -->|2. 定位/抢租/写读 Outbox| REG[("RuntimeRegistry (SQLite WAL)\nruntime_workflows · runtime_outbox")]
    WEB -->|3. 恢复分类 纯函数决策| REC["workflow_recovery.py\n仅推导状态与动作 不执行图调用"]
    WEB -->|4. 会话/消息/报告指针| CHAT[("ChatStore (SQLite)\nsession_meta · chat_messages")]

    RT -->|编译 4 类工作流图| WF["Workflow Graphs\nworkflow.py / memory_workflows.py"]
    WF -->|读写权威 State 与 Interrupt| SAVER[("AsyncSqliteSaver (SQLite)\ncheckpoints · writes + 白名单 Serde")]
    WF -->|persist_result 落盘| VAULT[("Markdown Vault\n唯一长期知识真相")]

    CHAT -.->|"FK ON DELETE CASCADE\n(session_id)"| REG
    REC -.->|读取对比 record 与 snapshot| REG
    REC -.->|只读权威 snapshot| SAVER
```

**关键架构红线**（对应 [S1_PERSISTENT_WORKFLOW_STATE.md#L11-L39](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L11-L39)）：
- **单一工作流真相源（SSOT）**：工作流当前处于哪个阶段（`waiting_confirmation` / `running` / `completed` / `failed` / `cancelled` / `expired`），**只由 LangGraph Checkpoint 的 `snapshot`（`values` + `interrupts` + `next`）回答**，`runtime_workflows` 表刻意**没有 `status` 列**！
- **决策与执行解耦**：`workflow_recovery.py` 是 100% 纯函数模块（不持数据库连接、不调 `graph.ainvoke`），所有“抢租 → 调图推进 → 写 Outbox → 删 locator”的副作用全由调用方 `web/server.py` 编排执行。

### 2.2 工作流生命周期与启动恢复决策状态机

下面这张状态图串联了 Research 工作流正常流转路径与服务重启后 `workflow_recovery.py` 的状态收敛路径：

```mermaid
stateDiagram-v2
    [*] --> drafting : POST alignment / register + start()
    drafting --> orphan : 首节点未落盘即崩溃 (有 locator 无 checkpoint)
    drafting --> waiting_confirmation : draft_brief 完成, review_brief 触发 interrupt()

    waiting_confirmation --> revising : 用户 modify -> Command(resume=modify)
    revising --> waiting_confirmation : revise_brief 重生成 Brief 并再次 interrupt()

    waiting_confirmation --> running : 用户 confirm -> confirm_research_start 落盘
    waiting_confirmation --> cancelled : 用户 cancel 或删会话 -> Command(resume=cancel)
    waiting_confirmation --> expired : 超过 24h TTL -> 启动恢复或 Sweeper 触发 expire

    running --> running : 节点落盘 / 崩溃重启走 ainvoke(None) 续跑
    running --> completed : persist_result + postprocess_report 到达 END
    running --> failed : 未捕获异常 -> mark_workflow_failed
    running --> cancelled : 删除会话强制取消 -> mark_workflow_cancelled

    orphan --> [*] : 启动恢复 delete_orphan (仅删 locator)
    completed --> [*] : 超过 7 天保留期 Sweeper 清理
    failed --> [*] : 超过 7 天保留期 Sweeper 清理
    cancelled --> [*] : 超期清理或随会话级联删除
    expired --> [*] : 超过 7 天保留期 Sweeper 清理
```

### 2.3 两阶段确认、后台执行与 SSE 断线重连时序图

注意观察请求协程、后台执行协程、心跳续租协程与 SSE 推送协程四者之间如何通过 SQLite 协同：

```mermaid
sequenceDiagram
    participant U as 浏览器客户端
    participant API as FastAPI 协程 (server.py)
    participant REG as RuntimeRegistry (SQLite WAL)
    participant CP as AsyncSqliteSaver (Checkpoint)
    participant BG as 后台协程 (_run_research_task)

    U->>API: POST /api/research (task_id)
    API->>REG: claim_lease(task_id, 60s) [BEGIN IMMEDIATE]
    REG-->>API: lease_token
    Note over API,CP: 阶段 1 - 同步确认 super-step (防确认丢失)
    API->>CP: confirm_research_start() [Command(resume=confirm), interrupt_after=review_brief]
    CP-->>API: Checkpoint 落盘 (confirmed=True, next=prepare_research)
    API->>REG: renew_lease() 复验租约 + append_event("confirmed")
    API->>BG: _spawn_background(_run_research_task, resume_existing=True, lease)
    API-->>U: 200 OK {status: "running"}

    Note over BG,REG: 阶段 2 - 后台断点续跑 + 租约心跳 (每 lease/3 秒续期)
    BG->>CP: continue_research() -> ainvoke(None, config)
    loop 节点执行与心跳续租
        BG->>REG: heartbeat: renew_lease(task_id, lease_token)
        BG->>CP: 每完成一个图节点自动持久化 Checkpoint
    end
    BG->>REG: guard.verify() + append_event("completed") + release_lease()

    Note over U,CP: 断网或服务重启后携带 Last-Event-ID 重连
    U->>API: GET /api/tasks/{id}/events (Header Last-Event-ID=1)
    API->>CP: get_workflow_snapshot() -> derive_workflow_status()
    API->>REG: _reconcile_workflow_outbox() 补齐遗漏的持久化事件
    API-->>U: data snapshot (status=completed, 不带 SSE id)
    API->>REG: list_events(thread_id, after_sequence=1)
    REG-->>API: [OutboxEvent(seq=2, type="completed")]
    API-->>U: id 2 + data completed (遇终态关闭流, 前端再拉 /result)
```

---

## 3. 核心源码逐段精读

### 3.1 `AsyncSqliteSaver` 装配与白名单序列化

- **源码位置**：[checkpoint_serde.py#L12-L35](../../paperpilot/src/research/checkpoint_serde.py#L12-L35)、[runtime.py#L1628-L1657](../../paperpilot/src/research/runtime.py#L1628-L1657)
- **核心骨架**：

```python
# checkpoint_serde.py:L12-L30 (仅允许自有状态类参与 msgpack 反序列化)
def _owned_types(module: ModuleType) -> tuple[type, ...]:
    return tuple(v for v in vars(module).values() if inspect.isclass(v) and v.__module__ == module.__name__)

def paperpilot_checkpoint_serializer() -> JsonPlusSerializer:
    from . import models, research_control, v2_contracts
    allowed = (*_owned_types(models), *_owned_types(research_control), *_owned_types(v2_contracts))
    return JsonPlusSerializer(allowed_msgpack_modules=allowed)

# runtime.py:L1629-L1657 (进程级持久化 Saver 生命周期管理)
@asynccontextmanager
async def open_research_runtime(checkpoint_db_path, config=None, ...) -> AsyncIterator[ResearchRuntime]:
    path = Path(checkpoint_db_path)
    path.parent.mkdir(parents=True, exist_ok=True)
    async with AsyncSqliteSaver.from_conn_string(os.fspath(path)) as saver:
        saver.serde = paperpilot_checkpoint_serializer()
        await saver.setup()
        runtime = build_research_runtime(..., checkpointer=saver, write_db_path=path)
        try:
            await asyncio.to_thread(runtime.vault_write_service.startup_recover)
            yield runtime
        finally:
            await runtime.close(shutdown=True)
```

- **逐行拆解**：
  1. `_owned_types()` 遍历模块命名空间，刻意加上 `value.__module__ == module.__name__` 过滤——**只收录该模块亲自定义的类**，排除通过 `from xxx import Yyy` 导入进来的标准库或第三方类。
  2. `paperpilot_checkpoint_serializer()` 将三个业务契约模块（`models`、`research_control`、`v2_contracts`）的自有 dataclass/Enum 打包成 `allowed_msgpack_modules` 白名单，构造 `JsonPlusSerializer`。
  3. `open_research_runtime()` 用异步上下文管理器托管 `AsyncSqliteSaver` 生命周期：替换 `saver.serde` → `await saver.setup()` 建表 → 先恢复 S2 写服务（`startup_recover`）再 `yield runtime` → 退出时先 `runtime.close()` 再退出 `async with` 关闭底层 `aiosqlite` 连接。
  4. 配合 [server.py#L98-L114](../../paperpilot/web/server.py#L98-L114) 的 `_lifespan` 停机顺序：先停 `_workflow_sweeper`，再调 `_stop_background_tasks()` 等待所有运行中协程退出，最后才离开 `open_research_runtime` 关闭 `saver`（对应 S1 不变量 #5）。
- **设计意图与边界**：
  - **为什么显式维护白名单？** LangGraph `JsonPlusSerializer` 借助 msgpack 扩展类型还原 Python 对象；如果不限定白名单，新版 LangGraph 默认限制反序列化或开放过大攻击面（类似 pickle 任意类构造风险）；若缺失自有类，重启读取 `ResearchBrief`/`ExecutionIdentity` 等 dataclass 时就会反序列化失败或退化为原始 dict 引发 `TypeError`。
  - **边界注意**：`build_research_runtime()` 单独调用时默认回退到 `paperpilot_in_memory_saver()`（[runtime.py#L1611-L1613](../../paperpilot/src/research/runtime.py#L1611-L1613)），而 Web 端 `get_research_runtime()`（[server.py#L127-L137](../../paperpilot/web/server.py#L127-L137)）严禁在 lifespan 外自动构造内存 fallback，防止生产环境静默退化为非持久化模式。

---

### 3.2 HITL 中断挂起、两阶段确认与续跑入口分离

- **源码位置**：[workflow.py#L1109-L1131](../../paperpilot/src/research/workflow.py#L1109-L1131)、[workflow.py#L2118-L2205](../../paperpilot/src/research/workflow.py#L2118-L2205)、[runtime.py#L857-L892](../../paperpilot/src/research/runtime.py#L857-L892)、[runtime.py#L992-L1001](../../paperpilot/src/research/runtime.py#L992-L1001)、[memory_workflows.py#L806-L836](../../paperpilot/src/research/memory_workflows.py#L806-L836)
- **核心骨架**：

```python
# paperpilot/src/research/workflow.py:L1109-L1131
def review_brief(state: ResearchWorkflowState, config: RunnableConfig) -> dict[str, Any]:
    validate_workflow_state(state, config)
    brief = state.get("brief")
    if not isinstance(brief, ResearchBrief):
        raise TypeError("draft_brief must produce a ResearchBrief")
    response = interrupt(_review_payload(brief, state))        # ← 暂停图执行并写入 checkpoint.interrupts
    action, feedback = _parse_review(response)
    expires_at = state.get("expires_at")
    if action != "expire" and expires_at is not None and time.time() >= expires_at:
        action, feedback = "expire", None                      # ← 节点内 TTL 终极兜底
    return {
        "confirmed": action == "confirm",
        "revision_feedback": feedback,
        "workflow_status": (
            "cancelled" if action == "cancel"
            else "expired" if action == "expire"
            else "running" if action == "confirm" else "revising"
        ),
    }

# paperpilot/src/research/runtime.py:L878-L884 (确认入口: 仅推进 review_brief 一步)
result = await self.graph.ainvoke(
    Command(resume={"action": "confirm"}),
    config=config,
    interrupt_after=["review_brief"],                          # ← 两阶段确认核心参数!
)
if result.get("confirmed") is not True:
    raise RuntimeError("research confirmation super-step was not persisted")

# paperpilot/src/research/runtime.py:L992-L1001 (普通断点续跑: 传 None 而非 Command)
async def continue_research(self, thread_id: str) -> dict[str, Any]:
    state = await self.get_state(thread_id)
    with self._research_file_scope(state.get("memory_id"), thread_id):
        return await self.graph.ainvoke(None, config={"configurable": {"thread_id": thread_id}})
```

- **逐行拆解**：
  1. `draft_brief` 执行完后进入 `review_brief`：首次运行到 `interrupt(_review_payload(...))` 时，LangGraph 抛出内部中断信号、中止当前 super-step，并将 `_review_payload` 连同待恢复节点名持久化到 SQLite Checkpoint 的 `interrupts` 中。
  2. 当用户提交决定时，LangGraph 重新进入 `review_brief`，此时 `interrupt()` 直接返回 `Command(resume=...)` 传入的 `payload`（注意：**`review_brief` 中 `interrupt()` 之前的代码会重新执行一次**，所以 `validate_workflow_state` 必须是纯校验、无副作用！）。
  3. 节点内再次检查 `expires_at`（L1119–L1122）：即便外部接口校验与进入图之间跨过了过期时刻，节点内部仍强制收敛为 `expired` 并经 `route_after_review`（[workflow.py#L2118-L2121](../../paperpilot/src/research/workflow.py#L2118-L2121)）直达 `END`。
  4. **为什么 `confirm_research_start` 要加 `interrupt_after=["review_brief"]`？**
     - Web 接口 `POST /api/research`（[server.py#L1790-L1819](../../paperpilot/web/server.py#L1790-L1819)）需要快速给前端返回 `200 OK`，不能同步等几十分钟的研究跑完；但如果把 `Command(resume={"action": "confirm"})` 直接丢给后台协程，HTTP 已返回成功而进程在后台协程启动前崩溃，用户的确认就“人间蒸发”了！
     - 加上 `interrupt_after=["review_brief"]` 后，HTTP 请求协程内**同步把 `review_brief` 这一步跑完并刷入 SQLite**（此时 `interrupts` 清空、`confirmed=True`、`next=("prepare_research",)`），然后写 `confirmed` Outbox，再交给后台协程用 `continue_research()`（传 `None`）从 `prepare_research` 继续往下跑！
  5. **子图 Checkpoint 共享**：[workflow.py#L1032-L1040](../../paperpilot/src/research/workflow.py#L1032-L1040) 构建内嵌 `research_agent_graph` 时传入 `inherit_checkpointer=True, child_checkpointer=effective_checkpointer`，确保递归子 Agent 也写入同一持久化 Saver。
- **设计意图与边界**：
  - 对比 `memory_workflows.py` 的两个入口（[memory_workflows.py#L806-L836](../../paperpilot/src/research/memory_workflows.py#L806-L836)）：`resume_memory_workflow()` 要求必须存在 `interrupts` 且传 `Command(resume=...)`；`continue_memory_workflow()` 要求**绝不能有 `interrupts`** 且 `snapshot.next` 非空，传 `None` 续跑。两类入口从代码层面强制执行了 S1 不变量 #2（“普通 checkpoint 续跑和用户确认恢复必须区分”）。
  - 晚绑定 Memory 细节（[runtime.py#L894-L956](../../paperpilot/src/research/runtime.py#L894-L956)）：若提案创建时未选 Memory，`start_research` 确认前先确定性建 `M-<suffix>`，调 `graph.aupdate_state(..., as_node="draft_brief")` 注入 `memory_id`，再 `ainvoke(None)` 使其重新停在 `review_brief` interrupt，随后在 `registry.bind_memory()` 中原子更新 `session_meta` 与 `runtime_workflows`。

---

### 3.3 节点重放与落盘副作用幂等保护

- **源码位置**：[workflow.py#L253-L365](../../paperpilot/src/research/workflow.py#L253-L365)、[workflow.py#L1752-L1789](../../paperpilot/src/research/workflow.py#L1752-L1789)
- **核心骨架**：

```python
# workflow.py:L1752-L1780 (persist_result 先查已有提交再决定是否落盘)
replayed = await asyncio.to_thread(
    _reuse_existing_research_commit, memory_store, brief, result, state["identity"],
    memory_id=memory_id, report_body_markdown=report_body, report_architecture=research_architecture.value,
)
if replayed is not None:
    report_markdown, manifest = replayed                       # 已落盘且内容完全一致，直接复用
elif memory_id is not None and vault_write_service is not None:
    report_markdown, manifest = await asyncio.to_thread(
        vault_write_service.persist_research, brief, result, state["identity"], memory_id=memory_id, **v2_persist_kwargs
    )
else:
    report_markdown, manifest = await asyncio.to_thread(
        memory_store.persist_research, brief, result, state["identity"], **({"memory_id": memory_id} if memory_id else {}), **v2_persist_kwargs
    )

# workflow.py:L253-L365 (确定性路径 + 同时间戳重渲染 + 逐文件字节级比对，节选)
def _reuse_existing_research_commit(...) -> tuple[str, MemoryManifest] | None:
    report_path = f"{base_path}reports/{report_note_id(identity.root_thread_id)}.md"
    try: existing_report = memory_store.read_text(report_path)
    except FileNotFoundError: return None                      # 未曾落盘，走正常写入
    timestamp = _managed_research_timestamp(existing_report, memory_id=memory_id, root_thread_id=identity.root_thread_id)
    # 按同一 timestamp 重渲染 expected_report 与全部 source/evidence 文件并逐字节校验
    if existing_report != expected_report:
        raise MemoryWriteConflictError("research persist replay conflict: existing report content does not match checkpoint")
    for path, expected_markdown in expected_files:
        if memory_store.read_text(path) != expected_markdown:
            raise MemoryWriteConflictError(f"research persist replay conflict: committed content changed at {path}")
    return existing_report, MemoryManifest(...)
```

- **逐行拆解**：
  1. LangGraph 的 Checkpoint 是在**节点返回后**才提交的（At-least-once 节点执行语义）。如果进程恰好在 `vault_write_service.persist_research()` 把报告写进磁盘后、`persist_result` 返回写入 Checkpoint 前崩了，重启续跑会**重新执行 `persist_result`**。
  2. `_reuse_existing_research_commit()` 利用 `root_thread_id` 生成稳定确定的报告路径；如果目标报告已存在，则从其 YAML frontmatter 解析 `created_at`（要求 `type=="report"`、`memory_id`、`root_thread_id` 全匹配且 `created_at == updated_at`，见 [workflow.py#L213-L250](../../paperpilot/src/research/workflow.py#L213-L250)）。
  3. 用该时间戳确定性地重新渲染预期报告、所有 source 文件和所有 evidence 文件，逐文件比对磁盘内容：完全一致则安全复用返回；若缺失任何关联文件或用户在崩溃间隔期间用 Obsidian 手动改过报告内容，立刻抛出 `MemoryWriteConflictError`，绝不静默覆盖外部编辑。
- **设计意图与边界**：
  - 呼应 S1 不变量 #4（“已完成的副作用使用稳定身份，恢复时不能重复执行”），并且与 S2 `VaultWriteService` 内部的幂等键形成双层防线。
  - **残留边界**：对于无副作用/非落盘节点（例如调用 LLM 的 `planning` 或 `research_agent` 内部某步工具调用），如果节点中途崩溃且子步骤尚未写 checkpoint，重启重跑该节点仍可能重复触发一次外部 LLM/搜索 API 调用（At-least-once 固有代价）。

---

### 3.4 极简控制面：`RuntimeRegistry` 双表、CAS 租约与幂等 Outbox

- **源码位置**：[runtime_registry.py#L148-L194](../../paperpilot/src/research/runtime_registry.py#L148-L194)、[runtime_registry.py#L538-L700](../../paperpilot/src/research/runtime_registry.py#L538-L700)
- **核心骨架**：

```sql
-- runtime_registry.py:L149-L190 (双表精简控制面，严禁冗余业务状态与正文)
CREATE TABLE IF NOT EXISTS runtime_workflows (
    task_id TEXT PRIMARY KEY, thread_id TEXT NOT NULL UNIQUE,
    session_id TEXT NOT NULL, memory_id TEXT,
    workflow_type TEXT NOT NULL CHECK (workflow_type IN ('research','memory_note','memory_import','legacy_migration')),
    created_at REAL NOT NULL, expires_at REAL, lease_owner TEXT, lease_until REAL,
    CHECK ((lease_owner IS NULL) = (lease_until IS NULL)),
    CHECK (workflow_type = 'research' OR memory_id IS NOT NULL),
    FOREIGN KEY (session_id) REFERENCES session_meta(session_id) ON DELETE CASCADE
);
CREATE TABLE IF NOT EXISTS runtime_outbox (
    event_id TEXT PRIMARY KEY, thread_id TEXT NOT NULL, sequence INTEGER NOT NULL CHECK (sequence > 0),
    event_type TEXT NOT NULL CHECK (event_type IN ('confirmed','completed','failed','cancelled','expired')),
    payload_json TEXT NOT NULL, UNIQUE (thread_id, sequence),
    FOREIGN KEY (thread_id) REFERENCES runtime_workflows(thread_id) ON DELETE CASCADE
);
```

```python
# runtime_registry.py:L550-L565 (CAS 原子抢租) & L103-L105 (确定性幂等 Outbox 键)
token = f"lease-{uuid.uuid4().hex}"
connection.execute("BEGIN IMMEDIATE")
cursor = connection.execute(
    "UPDATE runtime_workflows SET lease_owner = ?, lease_until = ? "
    "WHERE task_id = ? AND (lease_owner IS NULL OR lease_until <= ?)",
    (token, current + duration, task_id, current),
)
return token if cursor.rowcount == 1 else None

def _default_event_id(thread_id: str, event_type: str) -> str:
    return f"RuntimeEvent-{hashlib.sha256(f'{thread_id}\0{event_type}'.encode('utf-8')).hexdigest()}"
# append_event (L629-L695): 同 event_id 载荷一致即幂等返回，不一致抛错；新事件按 MAX(sequence)+1 写入
```

- **逐行拆解**：
  1. **Schema 级“防膨胀”设计**：`runtime_workflows` 没有 `status`、`brief_json`、`result_json` 等列；`runtime_outbox` 的 `event_type` 仅允许 5 个枚举值，且 `_safe_payload()`（[runtime_registry.py#L90-L100](../../paperpilot/src/research/runtime_registry.py#L90-L100)）把 payload 锁死为 `failed.code` 与 `cancelled.reason` 且匹配正则 `^[a-z][a-z0-9_.-]{0,63}$`——从数据库和代码双层杜绝控制面演化成第二份业务存储。
  2. **数据库约束守住不变量**：`CHECK ((lease_owner IS NULL) = (lease_until IS NULL))` 保证不会出现“有持有人但无到期时间”的半残租约；双层级联外键（`session_meta -> runtime_workflows -> runtime_outbox`）配合 `PRAGMA foreign_keys = ON`（[runtime_registry.py#L131](../../paperpilot/src/research/runtime_registry.py#L131)）让会话删除拥有单一 SQLite 线性化点（见 [chat_store.py#L232-L292](../../paperpilot/src/memory/chat_store.py#L232-L292)）。
  3. **三把租约原语全用 `BEGIN IMMEDIATE`**：
     - `claim_lease`：条件 `lease_owner IS NULL OR lease_until <= current`，未过期租约绝不被抢走；
     - `renew_lease`（[L572-L604](../../paperpilot/src/research/runtime_registry.py#L572-L604)）：条件 `lease_owner = ? AND lease_until >= ?`，一旦超时或已被接管，续租立即返回 `False`；
     - `release_lease`（[L606-L627](../../paperpilot/src/research/runtime_registry.py#L606-L627)）：条件 `lease_owner = ?`，释放自己的租约绝不误伤后来者。
  4. **Outbox 确定性去重键**：默认 `event_id` 由 `SHA-256(thread_id + "\0" + event_type)` 生成，因此无论启动恢复、SSE 轮询还是任务收尾多次调用 `_reconcile_workflow_outbox()`，同一 `thread_id` 的 `confirmed` 或 `completed` 只会落盘一次，序号不重复。
- **设计意图与边界（重要源码事实核查！）**：
  - [S1_PERSISTENT_WORKFLOW_STATE.md#L35](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L35) 提到“恢复调度 lease 与 fencing”，但实读 `runtime_registry.py` 可知：**`runtime_workflows` 表中实际只有随机 UUID `lease_owner` + 时间戳 `lease_until`，并没有类似 S2 `vault_write_queue` 的单调递增整型 `fencing_token/generation` 列**，也没有把租约令牌下传给 `AsyncSqliteSaver` 做底层写围栏。
  - **这意味着什么？** 进程级并发防护依赖的是“随机 token 唯一性 + 心跳续租失租自取消 + 关键写后 `guard.verify()` 复核”，能有效收敛绝大多数并发竞争，但无法像存储侧单调 fencing token 那样在“旧协程 GC 暂停 70 秒刚醒来且尚未收到 cancel、正要执行 `ainvoke` 写 SQLite checkpoint”的极端窗口下由存储层直接拒绝旧写入（面试时主动点出这一文档与源码的细微差距，是高级别 L4 表现！）。

---

### 3.5 纯函数恢复分类与启动决策引擎

- **源码位置**：[workflow_recovery.py#L88-L147](../../paperpilot/src/research/workflow_recovery.py#L88-L147)、[workflow_recovery.py#L201-L260](../../paperpilot/src/research/workflow_recovery.py#L201-L260)
- **核心骨架**：

```python
# workflow_recovery.py:L88-L147 (先验四元组身份，再按 interrupts > next > terminal 推导状态)
def validate_checkpoint_identity(record: WorkflowRecord, values: Mapping[str, Any]) -> None:
    for field_name in ("thread_id", "session_id", "memory_id", "workflow_type"):
        if values.get(field_name) != getattr(record, field_name):
            raise ValueError(f"checkpoint {field_name} does not match the runtime registry")

def derive_workflow_status(record: WorkflowRecord | None, snapshot: object | None) -> RecoveryStatus:
    if record is None: return "missing"
    if snapshot is None or not _snapshot_values(snapshot): return "orphan"
    values = _snapshot_values(snapshot)
    validate_checkpoint_identity(record, values)
    pending, interrupts = _snapshot_tuple(snapshot, "next"), _snapshot_tuple(snapshot, "interrupts")
    raw = values.get("workflow_status")
    terminal = _TERMINAL_STATE_VALUES.get(raw) if isinstance(raw, str) else None
    if interrupts:
        if terminal is not None:
            raise ValueError("terminal checkpoint cannot contain an interrupt")
        return "waiting_confirmation"
    if pending: return "running"
    return terminal if terminal is not None else "missing"

# workflow_recovery.py:L237-L260 (纯函数启动恢复决策，执行由调用方负责)
def startup_reconciliation_action(record, snapshot, *, now: float) -> ReconciliationAction:
    status = derive_workflow_status(record, snapshot)
    if status == "missing" or record is None:
        raise ValueError("startup reconciliation requires a registered workflow")
    if status == "orphan": return "delete_orphan"
    if status == "running": return "resume_running"
    if status == "waiting_confirmation":
        return "expire_waiting" if proposal_ttl_expired(record, status, now=now) else "keep_waiting"
    return "keep_terminal"
```

- **逐行拆解**：
  1. **身份先于状态（L132）**：哪怕在 SQLite 中按 `record.thread_id` 查出了 Checkpoint，也必须先核验 `thread_id`/`session_id`/`memory_id`/`workflow_type` 四元组全部一致，防止复用旧 ID 或异常错配导致跨会话/跨知识库误恢复。
  2. **严格的判定优先级（L139–L147）**：
     - 第一优先：`interrupts` 非空 → `waiting_confirmation`（同时检查不能和终态矛盾，防止损坏的 checkpoint 被误判）；
     - 第二优先：`next`（待调度节点元组）非空 → `running`（即使 `values["workflow_status"]` 字段因为历史版本或节点中途字段未更新而滞后，只要图还有 `next` 且没被 interrupt，它就是未跑完的运行中任务！）；
     - 第三优先：`workflow_status` 落在终态集合（其中 `committed`/`duplicate` 统一归一化为 `completed`）→ 对应终态；
     - 兜底：有值却既无 `interrupts`、无 `next`、又无合法终态 → 返回 `"missing"`，供上层按异常隔离。
  3. **纯函数零副作用（L237–L260）**：`startup_reconciliation_action()` 甚至连系统时钟 `time.time()` 都不自己调，而是显式注入 `now: float` 参数——**完全确定性、无 I/O、极易写单元测试**；它**只返回 5 个动作字面量之一**，实际如何抢租、推进图或删记录完全交由调用方负责。
- **设计意图与边界**：
  - 审查边界必守：**不要把 `workflow_recovery.py` 讲成“自动恢复执行器”**！它的真实职责是“恢复分类与决策策略层（Pure Decision Engine）”，真正驱动恢复的调用方是 `web/server.py` 的 `_restore_registered_workflows()` 与 `_workflow_sweeper()`。

---

### 3.6 调用方恢复编排、心跳失租自停与 SSE 断线重连

- **源码位置**：[server.py#L738-L787](../../paperpilot/web/server.py#L738-L787)、[server.py#L1338-L1415](../../paperpilot/web/server.py#L1338-L1415)、[server.py#L1829-L1898](../../paperpilot/web/server.py#L1829-L1898)
- **核心骨架**：

```python
# web/server.py:L755-L787 (租约心跳续期与失租主动取消)
@asynccontextmanager
async def _workflow_lease(record, token: str, lease_seconds: float):
    guard, owner, lost = _LeaseGuard(record, token, lease_seconds), asyncio.current_task(), asyncio.Event()
    await guard.verify()
    async def heartbeat():
        while True:
            await asyncio.sleep(max(0.05, min(5.0, lease_seconds / 3.0)))  # 60s 租约下每 5s 续期
            try: await guard.verify()
            except Exception:
                lost.set(); owner and owner.cancel(); return               # 失租立即取消主协程
    hb = asyncio.create_task(heartbeat())
    try: yield guard
    except asyncio.CancelledError:
        if lost.is_set(): raise WorkflowLeaseLostError(f"workflow lease lost: {record.thread_id}") from None
        raise
    finally:
        hb.cancel(); await asyncio.gather(hb, return_exceptions=True)
        get_runtime_registry().release_lease(record.task_id, token)
```

```python
# web/server.py:L1829-L1898 (SSE 首帧快照 + Outbox 持久轨 + 内存易失轨，节选)
cursor = max(0, cursor, int(last_event_id or 0))
snapshot = await runtime.get_workflow_snapshot(record.workflow_type, record.thread_id)
checkpoint_status = derive_workflow_status(record, snapshot)
_reconcile_workflow_outbox(record, snapshot, checkpoint_status)
yield f"data: {json.dumps({'type': 'snapshot', 'status': checkpoint_status, 'thread_id': record.thread_id, 'memory_id': record.memory_id})}\n\n"
while True:
    for item in registry.list_events(record.thread_id, after_sequence=current):
        current = item.sequence
        yield f"id: {current}\ndata: {json.dumps({'type': item.event_type, 'sequence': current, 'thread_id': item.thread_id, **item.payload})}\n\n"
        if item.event_type in {"completed", "failed", "cancelled", "expired"}: return
    if checkpoint_status in {"completed", "failed", "cancelled", "expired"}: return
    for ev in (tuple(task.events) if task is not None else ()):            # 易失内存事件去掉 sequence 且无 id
        if int(ev.get("sequence", 0)) > live_cursor:
            live_cursor = int(ev["sequence"])
            yield f"data: {json.dumps({k: v for k, v in ev.items() if k != 'sequence'})}\n\n"
    await asyncio.sleep(0.25)                                              # 每 0.25s 复查对账；每 30s 发 keep-alive
```

- **逐行拆解**：
  1. **`_workflow_lease` 的失租自保机制**：
     - 续租周期为 `max(0.05, min(5.0, lease_seconds / 3.0))`（默认 `lease_seconds=60` 时每 5 秒续一次）；
     - 续租失败说明租约已超时或被其他执行器接管，心跳协程设置 `lost` 并调用 `owner.cancel()` 触发协作式取消；外层捕到 `CancelledError` 转为 `WorkflowLeaseLostError`；
     - 在 `_run_research_task()`（[server.py#L1261-L1262](../../paperpilot/web/server.py#L1261-L1262)）中，捕获 `WorkflowLeaseLostError` 后**直接打印并退出，绝不调用 `_settle_execution_failure()`**——避免失租旧协程把已被新执行器接管的任务误标为 `failed`！
  2. **`_restore_registered_workflows()` 的两类异常处理差异（[server.py#L1344-L1359](../../paperpilot/web/server.py#L1344-L1359)）**：
     - 读 Checkpoint 失败（如 SQLite 临时锁超时或反序列化异常）：**保留 locator 直接 `continue`**，留给后续 `_workflow_sweeper` 或下次重启重试，绝不误删有效任务；
     - 身份校验失败（`validate_checkpoint_identity` 抛错）：**仅删 `runtime_workflows` 中的错误 locator，绝不反向删除 Checkpoint**（遵守 [S1_PERSISTENT_WORKFLOW_STATE.md#L49](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L49)）。
  3. **SSE 断线重连的双轨事件设计（极易被面试官深挖！）**：
     - **持久轨（带 `id: {sequence}`）**：只推送 `runtime_outbox` 的 5 类关键/终态事件（`confirmed`/`completed`/`failed`/`cancelled`/`expired`）。浏览器 `EventSource` 断线重连时自动把最后收到的 `id` 放进 HTTP Header `Last-Event-ID`，服务端 `list_events(..., after_sequence=current)` 精准续传，绝不重发或漏发终态。
     - **易失轨（刻意删掉 `sequence` 且不写 `id:`）**：同进程内存 `task.events` 承载细粒度的节点/工具中间进度事件；因为不带 `id:`，不会污染 `Last-Event-ID` 游标空间！如果服务重启或请求打到另一进程，`_TASKS.get(task_id)` 为空，客户端仍会收到首帧 `snapshot`（反映真实当前状态）以及 Outbox 中的持久关键/终态事件，随后再调用 `GET /api/tasks/{task_id}/result`（[server.py#L1901-L1931](../../paperpilot/web/server.py#L1901-L1931)）拉取完整报告。
  4. **单进程并发约束**：[server.py#L201](../../paperpilot/web/server.py#L201) 定义了 `_RUN_SEMAPHORE = asyncio.Semaphore(1)`，同一进程内后台研究任务串行执行；且重启后通过 `_workflow_sweeper`（默认每 5 秒，[server.py#L1487-L1518](../../paperpilot/web/server.py#L1487-L1518)）兜底捡起 `running` 状态但不在本地 `_BACKGROUND_TASKS` 且租约可抢占的任务。

---

## 4. 关联底层原理与组件从 0 讲起（衔接大厂八股）

### 4.1 LangGraph Pregel Super-step、`Checkpointer` 与 `interrupt()` 原理

- **Pregel 超步（Super-step）模型**：LangGraph 底层借鉴 Google Pregel 批同步图计算模型，将状态图拆成离散的 super-step。每完成一个 super-step，运行时自动将当前全局 `State`、待调度下一节点集合 `next` 以及挂起信息 `interrupts` 打包为一个 Checkpoint，通过 `BaseCheckpointSaver` 持久化（按 `thread_id` + 单调递增的 `checkpoint_id` 串成时间线）。
- **`interrupt()` 为什么会让同一节点从头重跑？** Python 无法像操作系统线程那样把任意协程栈帧序列化到磁盘。LangGraph 的做法是：在节点中调用 `interrupt(payload)` 时抛出内部异常中断当前节点，把 `payload` 记入 Checkpoint；当用户带着 `Command(resume=value)` 恢复时，LangGraph **从该节点入口重新执行**，只是这一次 `interrupt()` 不再抛异常，而是返回之前注入的 `value`。
  - **工程推论（必考！）**：在调用 `interrupt()` 之前的代码必须是**幂等或纯计算**的（例如 `review_brief` 里只做 `validate_workflow_state` 和读取 `brief`），绝不能在 `interrupt()` 前发短信、扣余额或调用昂贵 LLM！
- **`Command(resume=...)` vs `ainvoke(None)`**：前者专门用来向处于 `interrupts` 挂起态的节点注入人类决策；后者表示“不提供新输入、从上次中断的 `next` 节点列表继续向后推进”，用于节点间崩溃重启后的断点续跑。

### 4.2 SQLite WAL 模式、`BEGIN IMMEDIATE` 与写锁防死锁

- **传统 Rollback Journal vs WAL（Write-Ahead Logging）**：
  - 默认 `DELETE` 模式下，写事务需要独占锁修改主库文件，会**阻塞所有并发读者**；
  - 开启 `PRAGMA journal_mode = WAL`（[runtime_registry.py#L139](../../paperpilot/src/research/runtime_registry.py#L139)）后，修改先顺序追加到 `-wal` 文件，读者通过共享内存索引（`-shm`）读取一致性快照，实现**读写互不阻塞（仅写写互斥）**。这在 PaperPilot 中至关重要——SSE 每 0.25s 轮询读 `runtime_outbox` 和 Checkpoint 时，不会被后台写 Checkpoint 或写租约卡死。
- **为什么 `RuntimeRegistry` 所有写操作都显式写 `BEGIN IMMEDIATE`？**
  - Python `sqlite3` 默认隐式开启 `DEFERRED` 事务：事务开始先拿 `SHARED` 读锁，执行到第一条 `UPDATE/INSERT` 时再试图升级为 `RESERVED` 写锁。
  - 若两个连接同时在 `DEFERRED` 事务里先 `SELECT` 再 `UPDATE`，双方都持有 `SHARED` 锁并等待对方释放以升级成写锁，SQLite 会直接判定死锁并**立刻抛 `SQLITE_BUSY`（连 `busy_timeout` 都不会等！）**。
  - 改用 `BEGIN IMMEDIATE` 后，事务在第一行就声明获取 `RESERVED` 写锁；如果另一连接正在写，当前连接会老老实实遵循 `busy_timeout = 5000ms` 排队等待，大幅降低并发写冲突失败概率（注意：仍不能承诺“绝不超时”，若单次写事务超过 5 秒仍会抛 `OperationalError: database is locked`）。

### 4.3 Transactional Outbox（发件箱）与“单真相源”设计原则

- **经典 Outbox 模式**：在微服务/状态机中，为了避免“状态改了但事件没发出去”或“事件发了但状态回滚”，先把待推送事件写入同库持久化表（Outbox），再由消费者/推送器按单调 `sequence` 增量消费。
- **PaperPilot 的变体（Checkpoint 权威派生 Outbox）**：由于 LangGraph `AsyncSqliteSaver` 使用独立的 `aiosqlite` 连接，无法与同步 `RuntimeRegistry` 包进同一个 SQLite 事务。如果“Checkpoint 写完了终态，但写 `runtime_outbox` 前进程崩溃”怎么办？
  - 答案是 **`_reconcile_workflow_outbox()`**（[server.py#L920-L928](../../paperpilot/web/server.py#L920-L928)）：在启动恢复、`_get_task` 重建、任务异常收口和 SSE 每轮对账中，都会由纯函数 `workflow_outbox_events(record, snapshot)` **从权威 Checkpoint State 反推出应该存在的持久化事件**，再调用幂等 `append_event()`（SHA-256 确定性主键）补齐！
  - 这样即使主路径漏写 Outbox，也能在恢复或重连读取时自动自愈，而无需强依赖跨连接分布式事务。

### 4.4 租约（Lease）、协作式取消与 Fencing Token 演进

- **为什么不能用无超时分布式锁？** 进程被 `kill -9` 或宿主机断电时，不会执行 `finally` 释放锁，永久锁会造成任务彻底死锁。
- **Lease 机制**：给锁加上有界过期时间 `lease_until = now + lease_seconds`（默认 60s），持锁者启动后台心跳每 `lease_seconds / 3` 续租；崩溃后最多等一个租期（60s）即可被 Sweeper 或其他实例安全接管。
- **Python `asyncio` 协作式取消边界**：`_workflow_lease` 失租时调用 `owner.cancel()`，会在目标协程下一个 `await` 挂起点注入 `CancelledError`。但若协程陷入**纯同步 CPU 阻塞或未释放的阻塞 C 扩展/同步 I/O**，事件循环本身会被卡住，既无法及时跑 `heartbeat()`，也无法立刻响应 `cancel()`。这也是 PaperPilot 把同步盘写和重 I/O 放进 `asyncio.to_thread()` 的重要原因之一。
- **对比单调递增 Fencing Token（延伸加分点）**：Martin Kleppmann 在《DDIA》指出，单纯 Lease 无法防止“旧持锁者 GC/卡顿超时，醒来后向存储层发出延迟写请求覆盖新持锁者成果”的脑裂问题；完整方案需每次 `claim_lease` 递增整型 `fencing_token` 并由存储层校验 `incoming_token >= current_token`。在 PaperPilot 中，**S2 Vault Writer 队列实现了 generation-fenced lease**，而 **S1 `RuntimeRegistry` 目前仅使用随机 UUID `lease_owner` + `lease_until` + 应用层 `guard.verify()`**——这是面试中被追问“租约边界”时绝佳的深入点。

### 4.5 HTTP SSE（Server-Sent Events）协议与 WebSocket 选型对比

| 对比项 | HTTP SSE（PaperPilot 采用） | WebSocket（EchoFrame 弹幕采用） |
| :--- | :--- | :--- |
| **通信方向** | 服务端 → 客户端**单向流式推送**（客户端操作走普通 HTTP POST） | **全双工**双向实时帧 |
| **底层协议** | 标准 HTTP/1.1 或 HTTP/2，`Content-Type: text/event-stream` | HTTP Upgrade 切换为独立二进制帧协议 |
| **原生断线重连** | 浏览器 `EventSource` **原生自动重连**并自动携带 `Last-Event-ID` Header | 需应用层自研重连、心跳与游标补发 |
| **帧格式** | 纯文本块：`id: 2\ndata: {...}\n\n`，注释心跳 `: keep-alive\n\n` | 文本帧 / 二进制帧（支持零拷贝分片广播） |
| **适配场景** | AI Agent 状态流、终态通知、LLM Token 流（写少推多、天然 HTTP 友好） | 千人房间高频双向互动弹幕（高扇出、低延迟） |

---

## 5. 设计取舍与故障推演矩阵

### 5.1 核心设计取舍（Trade-off）

| 设计决策 | 采纳方案 | 放弃方案 | 获得的收益 | 付出的代价与边界 |
| :--- | :--- | :--- | :--- | :--- |
| **控制面与状态归属** | Checkpoint 存全部状态；Registry 仅存定位/租约/极简 Outbox | Registry 同步冗余 `status` 与提案快照 | 消除双状态机一致性维护地狱；恢复判断只有唯一真相源 | 查状态/列表需读取 SQLite Checkpoint，多一次反序列化开销 |
| **用户确认流转** | `confirm_research_start` 加 `interrupt_after=["review_brief"]` 两阶段确认 | 后台直接 `Command(resume="confirm")` 跑完整个图 | HTTP 返回 200 前确认决定已持久化，崩溃不丢确认 | 确认接口多一次同步 SQLite Checkpoint 落盘与 `renew_lease` 往返 |
| **SSE 历史事件语义** | 只持久化关键/终态事件进 Outbox；中间进度放内存不带 `id:` | 把每条工具日志/Token 全写入 SQLite Outbox | 防止 SQLite 写放大与表膨胀，保护 WAL 并发性能 | 重启或跨进程重连**不逐条重播所有历史中间事件**，仅发当前快照 + 持久终态 |
| **恢复模块分层** | `workflow_recovery.py` 纯函数返回动作枚举；`server.py` 执行 | 恢复模块直接依赖 Runtime 和 Registry 自己抢租执行 | 决策逻辑无副作用、可 100% 确定性单测覆盖 | 调用方必须严格兑现每个动作契约（漏实现某一分支就会失效） |

### 5.2 启动恢复与状态决策矩阵（严格对照 [workflow_recovery.py](../../paperpilot/src/research/workflow_recovery.py#L111-L260)）

| 场景类别 | Registry 记录 | Checkpoint `snapshot` 特征 | `derive_workflow_status` 结果 | `startup_reconciliation_action` 动作 | 调用方（`server.py`）实际执行动作 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **运行中（崩溃中断）** | 存在，四元组匹配 | `values` 非空、`interrupts=()`、`next` 非空 | `running` | `resume_running` | 对账 Outbox → 重建 `_TASKS` → `claim_lease` 抢租成功后 `_spawn_background` 调 `continue_research` / `continue_workflow`（`ainvoke(None)`） |
| **待确认（未过期）** | 存在，`expires_at` 为空或 `now < expires_at` | `values` 非空、`interrupts` 非空、非终态 | `waiting_confirmation` | `keep_waiting` | 对账 Outbox → 重建 `_TASKS`（status=`waiting_confirmation`），**不抢租、不自动执行**，静待用户操作或 Sweeper 到期 |
| **待确认（已过期）** | 存在，`expires_at <= now` | `values` 非空、`interrupts` 非空、非终态 | `waiting_confirmation` | `expire_waiting` | `_expire_registered_workflow`：抢租 → 复读确认仍在等待 → 调 `Command(resume=expire)` 推进至终态 `expired` → 写 Outbox `expired` |
| **终态（保留期内）** | 存在 | `interrupts=()`、`next=()`、`workflow_status` 为 `completed`/`committed`/`duplicate`/`failed`/`cancelled`/`expired` | `completed` / `failed` / `cancelled` / `expired` | `keep_terminal` | 对账 Outbox（补齐可能漏写的终态事件）→ 若 `completed` 补写 Chat 报告指针 → 保留供 SSE 回放与 `/result` 查询（超 7 天由 Sweeper 清理） |
| **孤儿记录（空 Checkpoint）** | 存在 | `snapshot is None` 或 `values == {}` | `orphan` | `delete_orphan` | 仅执行 `registry.delete(record.task_id)` 清理空 locator，不呈现为任务 |
| **身份冲突 / 损坏终态** | 存在 | 四元组不匹配，或终态同时含 `interrupts` | 抛出 `ValueError` | 抛出 `ValueError` | `server.py` 捕获后**仅删除错误的 Registry locator 隔离故障，绝不反向删除 Checkpoint** |
| **缺失（未注册或状态不全）** | `record is None`，或非空 `values` 无 `interrupts`/`next`/合法终态 | 视情况 | `missing` | 抛出 `ValueError` | 同上，若因 Checkpoint 读取 I/O 异常则**保留 locator** 等后续 Sweeper 重试 |

### 5.3 进程崩溃与并发故障推演矩阵

| 故障时点 | 用户可见结果 | 持久化状态（SQLite / Vault） | 恢复 / 重试动作 | 残留风险与边界 |
| :--- | :--- | :--- | :--- | :--- |
| **F1：`register()` 已提交，但 `runtime.start()` 尚未落盘首个节点前进程崩溃** | `POST /api/alignment` 连接断开或返回 500 | `runtime_workflows` 有 locator；`checkpoints` 表中无该 `thread_id` 记录；`chat_messages` 可能已有用户输入 | 重启后 `_restore_registered_workflows` 判定 `orphan` → `delete_orphan`，删除孤儿 locator | `chat_messages` 中用户发出的原始文本消息不会回滚删除，前端可见该提问但无待确认卡片，用户可重新发起 |
| **F2：用户点“确认”，`confirm_research_start()` 已落盘，但在写 Outbox `confirmed` 和启动后台协程前崩溃** | `POST /api/research` 超时或报 500（用户以为失败） | Checkpoint 已落盘 `confirmed=True`、`interrupts=()`、`next=("prepare_research",)`；`runtime_outbox` 无 `confirmed`；租约在 60s 内仍挂在旧进程名下 | 重启或 60s 租约过期后，启动恢复 / Sweeper 读出 `running` → `resume_running`，先 `_reconcile_workflow_outbox` 补写 `confirmed`，再抢租调 `ainvoke(None)` 自动跑完研究 | 若用户未刷新状态并立即重发 `POST /api/research`，权威状态已非 `waiting_confirmation` 会被拒（409），避免重复启动；但重启后 60s 内需等待旧租约到期（重启若在同机且 `now <= lease_until`，`claim_lease` 会等租约过期才由 Sweeper 接管！） |
| **F3：`persist_result` 节点已将 Markdown 报告/证据/来源提交进 Vault，但节点返回写 Checkpoint 前崩溃** | SSE 连接断开，重连看到 `snapshot: running` | Vault 中目标 `reports/Report-<id>.md` 及关联文件已存在；Checkpoint 仍停在 `next=("persist_result",)` | 重启后 `resume_running` 重跑 `persist_result` → 先调 `_reuse_existing_research_commit` 校验全部文件内容字节级一致 → 跳过重复写入直接返回结果并进入 `postprocess_report` 收口 | 若用户在崩溃后、恢复前手动用 Obsidian 修改了该报告正文，字节比对会触发 `MemoryWriteConflictError` 导致工作流转 `failed`，防止静默覆盖人工修改 |
| **F4：研究已跑完写入 Checkpoint 终态 `completed`，但写 Outbox `completed` 或 Chat 报告指针前崩溃** | 刷新页面或 SSE 断线重连后立即恢复显示完成并可查看报告 | Checkpoint 为 `completed`（含 `workflow_result`）；`runtime_outbox` 缺 `completed`；`chat_messages` 缺 `KIND_REPORT` 指针 | 重启 `_restore_registered_workflows` 或 SSE 重连调用 `_reconcile_workflow_outbox` 幂等补齐 `completed` 事件；启动恢复调 `_ensure_report_pointer` 按 `task_id` 去重补写聊天指针 | 若服务未重启且用户只走 SSE 重连未触发启动恢复，SSE 能收到 `completed` 且 `/result` 可读，但聊天记录里的报告卡片指针需等下次恢复或业务路径补齐 |
| **F5：事件循环卡顿或单步阻塞超过 60s 导致租约超时，Sweeper/另一执行器抢租接管同一 `thread_id`** | 正常推进或短暂重复执行同一节点 | `runtime_workflows.lease_owner` 已切换为新执行器 token | 旧执行器心跳 `renew_lease` 失败 → 置 `lost` 并 `owner.cancel()` → 捕获 `WorkflowLeaseLostError` 静默退出，**不标记 `failed`** | **核心边界**：因为 S1 `runtime_workflows` 无存储层单调 fencing token，若旧协程在 `cancel` 生效前正在同步/刚发出一次 Checkpoint 写，极端窗口下仍可能与新执行器并发争抢 SQLite 写锁或重跑同一步 LLM 调用 |
| **F6：待确认提案超过 24h（`proposal_ttl_seconds`），用户恰在 Sweeper 扫描前 1ms 点击“确认”** | 前端收到 `410 Gone`（研究确认已过期） | 无论 `start_research` 预检查（L1763）还是 `review_brief` 节点内检查（L1120），均推进 Checkpoint 至 `workflow_status="expired"` 并写 Outbox `expired` | 双方谁先抢到 `claim_lease` 谁推进过期，另一方抢租失败返 409 或复读发现已是终态退出 | 依赖宿主机本地系统时钟 `time.time()`，若用户手动大幅回拨系统时间可能延长提案有效期 |

---

## 6. 面试表达指南

### 6.1 60 秒口述稿（直接对标后端一面/二面）

> 在 PaperPilot 里，深度研究和知识库写入都是分钟级长任务，而且关键落盘前必须停下来让用户确认。最初如果只用进程内字典存状态，服务重启后待确认提案和跑了一半的任务全丢，SSE 断连也会漏掉终态。
>
> 所以我们基于 LangGraph 的 `AsyncSqliteSaver` 做了一套可断点恢复的工作流体系，核心抓住四个边界：
> 1. **单真相源分层**：LangGraph Checkpoint 是唯一工作流状态真相，配合白名单 `JsonPlusSerializer` 安全序列化业务对象；额外建的 `RuntimeRegistry` 只存 `task/thread/session` 定位、过期时间、租约和极简 5 类 Outbox 事件，绝不复制业务正文或维护第二状态机。
> 2. **两阶段确认与续跑分离**：用户点击确认时，先用 `Command(resume="confirm")` 加上 `interrupt_after=["review_brief"]` 在 HTTP 返回前把确认超步落盘，再异步调 `ainvoke(None)` 从后续节点续跑；自动恢复只续跑无 `interrupt` 的节点，防止误把待确认提案自动执行。
> 3. **纯函数恢复决策 + 租约接管**：重启时用纯函数 `workflow_recovery` 校验四元组身份并把任务归一化为运行中、待确认未过期/已过期、终态、孤儿 5 类动作，再由 Web 层抢到 SQLite `BEGIN IMMEDIATE` 租约后执行恢复，后台通过心跳续租、失租主动 cancel 本地协程避免误覆写。
> 4. **SSE 快照 + Outbox 终态补发**：重连时先发权威 Checkpoint 的 `snapshot`，再按 `Last-Event-ID` 增量回放持久化 Outbox 里的关键与终态事件，做到断线或重启后能准确收敛终态。

### 6.2 简历一句话参考（严守边界版）

> - **工作流断点恢复（PP-2）**：基于 LangGraph `AsyncSqliteSaver` 与白名单序列化实现研究/写入工作流持久化与 HITL 中断挂起，采用两阶段确认落盘与 `RuntimeRegistry` 租约/幂等 Outbox 协调启动恢复；SSE 重连通过发送权威 Checkpoint 快照并按 `Last-Event-ID` 增量回放持久化关键/终态事件保障状态收敛。（注：个人简历需按 `RESUME_TARGETS.md` 第三节如实区分上游机制与本人分析/设计/实现/验证部分。）

### 6.3 面试严禁踩踏的红线（防过度承诺）

1. **禁止说“SSE 断线重连能完整重播所有历史中间进度/Token”**：真实代码只持久化 `confirmed`/`completed`/`failed`/`cancelled`/`expired` 五类极简 Outbox 事件，中间执行事件只在进程内存 `task.events` 中且故意不带 SSE `id:`，重启后不重播中间事件。
2. **禁止说“`workflow_recovery.py` 自动完成恢复与抢租”**：它是纯函数分类/决策模块，只输出 `ReconciliationAction`，所有抢租、调图、删 locator、写 Outbox 均由调用方 `web/server.py` 执行。
3. **禁止把租约与 `BEGIN IMMEDIATE` 过度承诺为“消除一切锁冲突、脑裂或重复执行”**：必须坦诚说明两点客观边界——① LangGraph 节点是 At-least-once 重放语义，非落盘的外部 LLM/搜索节点中途崩溃会重跑；② `RuntimeRegistry` 使用的是随机 `lease_owner` + `lease_until` 应用层续租与复核，未在 SQLite Checkpoint 写入层施加单调递增 Fencing Token，且单进程通过 `_RUN_SEMAPHORE(1)` 串行跑研究任务。

---

## 7. 分层验收自测题

### L2 级：源码定位与分支解释（读完上述 8 处代码后脱稿自测）

1. 打开 `checkpoint_serde.py`，`_owned_types()` 里为什么一定要判断 `value.__module__ == module.__name__`？去掉会带来什么问题？
2. 在 `workflow_recovery.py` 的 `derive_workflow_status()` 中，`interrupts`、`next`、`workflow_status` 三者的判断先后顺序是什么？如果一个终态 Checkpoint 居然带着非空 `interrupts`，函数怎么处理？
3. 对比 `server.py` 中 `_restore_registered_workflows()` 的两个 `try...except` 块（L1344–1359）：为什么读取 Checkpoint 抛异常时**保留 locator**，而身份校验抛异常时**删除 locator**？这两种情况会删除 Checkpoint 吗？
4. 在 `server.py` 的 `task_events()`（L1829–1898）中，推送 Outbox 事件时写了 `id: {current}\n`，而推送内存 `task.events` 时却显式 `transient.pop("sequence", None)` 且不写 `id:`。为什么要做这个区分？
5. 在 `server.py` 的 `session_delete()`（L2772–2876）和 `chat_store.py` 的 `delete_session_with_workflow_leases()` 中，删除一个会话时为什么要先拿全套工作流租约、再在单事务中校验租约集合？Vault 里的 Markdown 文件会被删吗？

<details>
<summary>L2 参考答案要点</summary>

1. **白名单最小化防泄漏**（[checkpoint_serde.py#L12-L17](../../paperpilot/src/research/checkpoint_serde.py#L12-L17)）：模块里经常 `import` 标准库或第三方类，去掉 `value.__module__ == module.__name__` 会把所有导入类一并放进 `allowed_msgpack_modules`，扩大反序列化信任面，违背“仅允许 PaperPilot 自有状态类”的安全设计。
2. **判定优先级与不变量校验**（[workflow_recovery.py#L134-L147](../../paperpilot/src/research/workflow_recovery.py#L134-L147)）：先验四元组身份 → 第一查 `interrupts` → 第二查 `next`（返回 `running`）→ 第三查 `workflow_status` 终态集合 → 否则返回 `missing`。若 `interrupts` 非空且同时命中终态，直接抛 `ValueError("terminal checkpoint cannot contain an interrupt")`，拒绝损坏状态被误用。
3. **区分瞬时存储故障 vs 持久化数据错配**（[server.py#L1344-L1359](../../paperpilot/web/server.py#L1344-L1359)）：读 Checkpoint 失败可能是 SQLite 临时锁繁忙或代码版本迁移导致的暂时无法读取，保留 locator 可待后续 Sweeper/重启自愈；而身份不一致说明 locator 指向错了对象，删除错误 locator 以隔离污染。**两种情况都绝不反向删除 Checkpoint**。
4. **防止易失事件污染 `Last-Event-ID` 游标**（[server.py#L1857-L1885](../../paperpilot/web/server.py#L1857-L1885)）：`Last-Event-ID` 对应 SQLite `runtime_outbox.sequence`（从 1 起递增且通常只有 1~2 条）。如果内存中间事件（可能有几十上百条）也带 `id:`，断线重连后浏览器发回 `Last-Event-ID: 50`，服务端查 `sequence > 50` 就会**永久漏掉 `sequence=2` 的 `completed` 终态事件**！
5. **会话删除线性化点与知识保护**（[server.py#L2788-L2869](../../paperpilot/web/server.py#L2788-L2869)、[chat_store.py#L251-L286](../../paperpilot/src/memory/chat_store.py#L251-L286)）：先抢齐该会话全部工作流租约并收敛到终态，防止正在跑的后台任务把已删会话重新写脏；单 `BEGIN IMMEDIATE` 事务内校验工作流集合未增减且全部租约未失租，再删 `session_meta` 靠外键级联删 `runtime_workflows`/`runtime_outbox`，最后删 Checkpoint。**Vault Markdown 文件保持不变**（知识与会话解耦）。

</details>

---

### L3 级：3 组大厂面试三层连环追问

#### 追问组 A：两阶段确认与重启恢复衔接
- **第 1 层**：用户点确认启动研究后，为什么要先同步调 `confirm_research_start()` 并传 `interrupt_after=["review_brief"]`，再异步跑 `continue_research()`？
- **第 2 层**：如果 `confirm_research_start()` 刚落盘成功，进程就在把任务交给后台协程之前 `kill -9` 了，此时 `runtime_workflows` 里还挂着刚抢到的 60 秒租约。假设 5 秒后服务马上重启起来，`_restore_registered_workflows()` 能立刻把它续跑起来吗？如果不能，它什么时候会被恢复？
- **第 3 层**：为什么恢复时调用的是 `ainvoke(None)` 而不是 `Command(resume={"action": "confirm"})`？如果误用了 `Command(resume=...)` 会出什么问题？

#### 追问组 B：SQLite 并发、租约失租与 Outbox 自愈
- **第 1 层**：`RuntimeRegistry` 已经加了进程内 `threading.RLock()`，为什么 SQLite 事务里还要显式写 `BEGIN IMMEDIATE` 和 `PRAGMA busy_timeout = 5000`？
- **第 2 层**：如果后台研究任务运行到一半，`heartbeat()` 续租失败，代码是怎么处理旧协程的？为什么捕获 `WorkflowLeaseLostError` 后**绝对不能**调用 `_settle_execution_failure()`？
- **第 3 层**：你刚才说 `RuntimeRegistry` 没有整型单调 Fencing Token，那在什么极端时序下仍可能出现“失租旧协程写脏状态”？如果要升级成带围栏的版本，你会怎么改？

#### 追问组 C：副作用幂等与 SSE 断线重连
- **第 1 层**：`persist_result` 节点写完 Vault 文件后、Checkpoint 落盘前崩溃，重启会重跑这个节点。代码如何避免生成两份重复报告或覆盖用户手工编辑？
- **第 2 层**：SSE 重连时为什么第一帧一定要发一个不带 `id:` 的 `snapshot` 事件，然后再查 `runtime_outbox`？如果只靠 `runtime_outbox` 不发 `snapshot` 会有什么体验缺陷？
- **第 3 层**：假设进程重启后，一个原本正在 `running` 的研究任务尚未跑完，前端带着 `Last-Event-ID: 1`（`confirmed`）重连 SSE。描述此时前端会依次收到什么帧，以及前端如何知道任务最终完成并拿到报告？

<details>
<summary>L3 参考答案要点</summary>

- **追问组 A**：
  1. 同步只推进 `review_brief` 这一个极轻量超步并持久化，确保返回 HTTP 200 前确认决定已落盘且不阻塞等待整个研究跑完；随后后台只做断点续跑（[runtime.py#L857-L892](../../paperpilot/src/research/runtime.py#L857-L892)）。
  2. **细节洞察！** 重启时 `claim_lease` 的 SQL 条件是 `lease_owner IS NULL OR lease_until <= now`（[runtime_registry.py#L560](../../paperpilot/src/research/runtime_registry.py#L560)）。5 秒后重启时旧租约还有 55 秒才到期，`_restore_registered_workflows()` 此次 `claim_lease` 会返回 `None` 跳过启动；但 `task` 已加入 `_TASKS`，待 55 秒后旧租约过期，每 5 秒巡检一次的 `_workflow_sweeper()`（[server.py#L1487-L1518](../../paperpilot/web/server.py#L1487-L1518)）发现 `status == "running"` 且不在 `_BACKGROUND_TASKS`，就会抢到租约并接管续跑！
  3. 此时 Checkpoint 已经没有 `interrupts`，`next` 指向 `prepare_research`；`ainvoke(None)` 语义是继续未完结的 `next` 节点。若在无中断状态误传 `Command(resume=...)`（或对有中断状态误自动续跑），会破坏 HITL 边界或导致 `resume_memory_workflow` 显式报错拒绝。

- **追问组 B**：
  1. `RLock` 只管当前进程内的 `RuntimeRegistry` 线程互斥，挡不住**同一进程里 `AsyncSqliteSaver` 的 `aiosqlite` 独立连接、ChatStore 连接，或跨进程 CLI/多 worker** 同时访问 `data/chat.db`；`BEGIN IMMEDIATE` 避免 `DEFERRED` 读写锁升级直接报 `SQLITE_BUSY` 死锁，`busy_timeout` 让写者排队等待。
  2. `heartbeat()` 失败置 `lost` 并 `owner.cancel()`，上下文管理器把 `CancelledError` 转为 `WorkflowLeaseLostError`（[server.py#L763-L783](../../paperpilot/web/server.py#L763-L783)）。外层捕获后只退出不调用 `_settle_execution_failure()`，因为失租意味着新执行器可能已经接管并在正常跑甚至已跑完，若旧执行器强行 `mark_workflow_failed` 就会把正常任务写死！
  3. 极端时序：旧协程在两次 `await` 间发生长同步阻塞或事件循环饥饿超过 60s，新执行器抢租开始跑；旧协程恢复后在 `cancel()` 生效前向 `AsyncSqliteSaver` 提交了旧节点状态。**工程改进建议（非现有源码）**：在 `runtime_workflows` 增加 `lease_epoch INTEGER NOT NULL DEFAULT 0` 每次 `claim_lease` 原子 `+1`，并封装自定义 Checkpointer Wrapper，在 `aput`/`aput_writes` 写入 SQLite 前校验当前 `lease_epoch` 仍匹配才允许落盘，不匹配直接拒绝写入。

- **追问组 C**：
  1. `persist_result` 先调 `_reuse_existing_research_commit()`（[workflow.py#L253-L365](../../paperpilot/src/research/workflow.py#L253-L365)）：按 `root_thread_id` 确定性路径查已有报告 → 从 frontmatter 提取稳定时间戳 → 全量重渲染报告/source/evidence 并逐字节比对；全等则幂等复用跳过写盘，缺失或被外部篡改则抛 `MemoryWriteConflictError` 拒覆盖。
  2. `runtime_outbox` 只存 5 类稀疏关键/终态事件，**不存 `waiting_confirmation` 或 `running` 态本身**；如果一个任务处于待确认态或刚开始跑，Outbox 可能为空或只有 `confirmed`。首帧发 `snapshot` 能让刚重连的前端立刻对齐权威状态，且不带 `id:` 不干扰 `Last-Event-ID`。
  3. 前端先收到 `data: {"type":"snapshot","status":"running",...}`；因 `Last-Event-ID=1` 已跳过 `confirmed`，Outbox 暂无 `sequence > 1` 的事件，期间每 30s 收到 `: keep-alive`（重启后不再重播重启前的内存中间进度，仅当本进程接管续跑产生新 `task.events` 时才会推送新进度）；等任务跑完写出 `sequence=2` 的 `completed` Outbox 后，SSE 推送 `id: 2` + `completed` 并关闭流，前端再请求 `GET /api/tasks/{task_id}/result` 读取完整结果。

</details>

---

### L4 级：故障与演进方案推演题

1. **故障推演题**：假设产品需要从单进程 Uvicorn 扩展到 2 个 Web Worker 进程（共享同一个 SQLite 文件或迁移至 PostgreSQL）。基于当前 `web/server.py` 的源码，推演至少 **3 处会立刻暴露的问题或退化**（提示：关注 `_TASKS`、`_RUN_SEMAPHORE`、SSE 中间事件与租约围栏），并给出对应的改造方案与代价。
2. **方案对比题**：为什么 PaperPilot 选择“LangGraph Checkpointer 存全量状态 + `RuntimeRegistry` 极简控制面 + 周期性从 Checkpoint 派生补齐 Outbox”，而不是“自建一张业务大宽表（含 `status`、`brief_json`、`step_index`、`result_json`）+ 传统手写状态机表驱动恢复”？从**开发复杂度、schema 演进、崩溃一致性边界、多图复用（4 类 workflow）**四个维度对比二者，并指出当前方案在什么业务规模下会成为瓶颈。

<details>
<summary>L4 参考答案要点</summary>

1. **多 Worker 扩展下的 4 处源码级暴露点**：
   - **① SSE 易失进度跨进程不可见**：Worker A 在跑 `_run_research_task` 把中间进度写进自己内存 `_TASKS[id].events`，前端 SSE 连到 Worker B 时 `_TASKS.get(id)` 为 `None`（即使 `_get_task` 重建也不会实时收到 Worker A 的内存推送），只能干等到 Outbox 终态。*改进*：引入 Redis Pub/Sub 或 Stream 做跨进程临时事件广播（仍保持 Outbox 管终态），代价是新增中间件依赖。
   - **② 内存 `_RUN_SEMAPHORE = Semaphore(1)` 退化为单进程限流**：2 个 Worker 实际允许 2 个研究并发跑，SQLite 写锁竞争（Checkpoint + Registry + Vault Queue + Blackboard 同库写）显著加剧，可能频繁触碰 `busy_timeout=5000ms`。*改进*：限流下沉到 DB/Redis 并发槽位表，且迁移至 PostgreSQL Checkpointer 替代 SQLite。
   - **③ 缺少存储侧单调 Fencing Token**：多进程下若 Worker A 假死超 60s 被 Worker B 接管，两进程并行操作同一 `thread_id` Checkpoint 的概率高于单进程。*改进*：如 L3-B3 所示增加 `lease_epoch` 并在 Checkpointer 写路径实施围栏校验。
   - **④ `session_delete()` 只能 cancel 本进程 `_BACKGROUND_TASKS`**（[server.py#L2777-L2785](../../paperpilot/web/server.py#L2777-L2785)）：若任务跑在 Worker B，Worker A 删除会话时 `claim_lease` 会因租约被 Worker B 持有直接返回 409，用户需等任务完成或跨进程取消信号才能删会话。*改进*：增加持久化 `cancel_requested` 标志由心跳协程感知自停。

2. **Checkpointer+极简控制面 vs 业务大宽表手写状态机**：
   - **开发与多图复用**：Research 含嵌套子图/循环修改/多架构分支，外加 `memory_note`/`memory_import`/`legacy_migration` 共 4 类图；LangGraph Checkpointer 天然捕获任意节点边、子图和 `interrupt()` 栈，极简控制面 1 套代码统一纳管 4 类工作流；手写大宽表每增删一个节点或分支都要改表结构与手写恢复 `if-else`。
   - **一致性边界**：手写双表极易出现“状态字段改了但步骤快照没落盘”的半状态；Checkpointer 以 super-step 为原子单位保存，且 Outbox 可从 Checkpoint 幂等派生自愈。
   - **当前方案的瓶颈（何时不适用）**：① 复杂多维度运营检索极差（因为 `brief`/状态是 msgpack 二进制大字段，无法直接 `SQL WHERE brief.topic LIKE ...`，只能靠 Registry 极简索引）；② State 体积膨胀后每次 super-step 全量/增量序列化写 SQLite 会造成 I/O 与存储放大；③ 面向高并发多租户 SaaS 时，SQLite 单写者锁模型会成为吞吐瓶颈，需切换 PostgresSaver + 独立关系型索引表。

</details>
