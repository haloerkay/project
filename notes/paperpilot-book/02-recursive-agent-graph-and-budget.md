# 第 2 篇（PP-1 · ★★★ P0 王牌）：同质递归 AgentGraph、Fork 门控、公平调度、四维预算与充分性终止

> **对应简历靶子**：PP-1 —— 递归多智能体调度（P0 核心王牌，目标等级 **L4**）  
> **为什么是 PaperPilot 第一王牌？** 面向大厂后端日常实习，面试官对“调 API 拼 Prompt”毫无兴趣，但对**“如何用状态机编排递归协程树、如何在有限槽位下防止父等子死锁、如何在 SQLite 事务中实现并发安全的资源租约与防侵蚀配额、如何给非确定性 LLM 套上确定性终止与防死循环护栏”**极度买单。本篇与 EchoFrame 的 Java 高并发中间件形成强互补。  
> **必看核心源码（共 7 处必读区间，基于 commit `dcfb236`）**：  
> - 架构与终止设计：[ARCHITECTURE.md](../../paperpilot/docs/ARCHITECTURE.md#L47-L90)、[RESEARCH_SUFFICIENCY_TERMINATION_DESIGN.md](../../paperpilot/docs/RESEARCH_SUFFICIENCY_TERMINATION_DESIGN.md#L10-L40)  
> - 模型与硬边界：[models.py](../../paperpilot/src/research/models.py#L81-L202)（`ExecutionIdentity`、`AgentLimits`）  
> - 控制决策与 Fork 门控：[research_control.py](../../paperpilot/src/research/research_control.py#L27-L165)、[fork_policy.py](../../paperpilot/src/research/fork_policy.py#L135-L263)  
> - 协程公平调度器：[agent_scheduler.py](../../paperpilot/src/research/agent_scheduler.py#L46-L309)（`FairAgentScheduler`）  
> - SQLite 预算池与租约：[research_blackboard.py](../../paperpilot/src/research/research_blackboard.py#L285-L568)（`grant`/`topup`/`release`）与 [register_assignment_nodes()](../../paperpilot/src/research/research_blackboard.py#L835-L1021)  
> - 充分性确定性校验：[research_sufficiency.py](../../paperpilot/src/research/research_sufficiency.py#L385-L531) 与 [reconcile_strategy_attempt_outcomes()](../../paperpilot/src/research/research_sufficiency.py#L832-L854)  
> - 同质单图与递归入口：[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L312-L531)、[L1761-L2022](../../paperpilot/src/research/agent_graph.py#L1761-L2022)、[L2212-L2468](../../paperpilot/src/research/agent_graph.py#L2212-L2468)、[L2833-L3063](../../paperpilot/src/research/agent_graph.py#L2833-L3063)、[L3810-L4338](../../paperpilot/src/research/agent_graph.py#L3810-L4338)、[L4679-L4828](../../paperpilot/src/research/agent_graph.py#L4679-L4828)  
> **学完能回答的核心问题**：  
> 1. 为什么用“同质单图 + 执行身份区分三层”替代固定的 Manager/Planner/Worker 角色流水线？  
> 2. 并发槽位有限时，父节点等待子节点如何避免槽位死锁？多父级竞争槽位如何实现公平调度？  
> 3. 两个子任务并发申请 Token 租约、重复申请、部分消耗、重复释放时，SQLite 事务和 `protected_tokens` 如何守住根收尾额度？  
> 4. 除了“四维预算”，全树还受哪些硬边界制约（时间、重试、根节点合成窗口）？如何层层拦住无限递归与死循环？  
> 5. 为什么否决“固定来源数/轮次停止门”，改用图内 `assess_research_state` + 确定性结构校验？

---

## 1. 业务痛点与演进对比 `★★★`

在深度研究场景中，一个复杂问题往往包含 3~6 个相互独立的子维度（`ResearchRequirement`），且每个维度在检索中又可能分裂出需要独立上下文深挖的文献或数据链路。若采用朴素实现，系统会迅速暴露 5 类典型生产故障：

| 维度 | 朴素多智能体写法（旧版 `bdf310a` / 常见 Demo） | PaperPilot 当前设计（`dcfb236`） | 解决的真实工程故障 |
| :--- | :--- | :--- | :--- |
| **编排拓扑** | 固定 `Manager -> Planner -> Worker -> Summarizer` 四角色流水线 | **同质递归 `ResearchAgentGraph`**：根(`depth=0`)/子(`1`)/孙(`2`)复用同一张 LangGraph 图，仅靠 `ExecutionIdentity` 区分权限 | 避免深层子任务遇到复杂分支时无法二次拆分；避免多套图维护与状态转换漂移 |
| **并发控制** | 直接 `asyncio.gather` 全量派发，或全局 `Semaphore` 占坑等子任务 | **`FairAgentScheduler`**：父节点在 `run_children()` 中先释放自身槽位进入 `_waiting_parents`，再按最小活跃数轮转调度，子完后再入队重抢槽位 | **防止父占槽等子引发的槽位死锁**；防止某一个高产父分支饿死其他兄弟分支 |
| **资源与预算** | 只限全局总 Token 或静态一次性切分，不设父级保留地 | **四维预算（深度/并发与总 Agent/工具/Token）+ 全树墙钟时间 + 重试预算 + 可退还租约池 + 根合成窗口** | 防止多轮 Fork 逐步侵蚀父级预算导致“查了一堆资料却没 Token 写报告”；闲置子额度可退回池复用 |
| **Fork 约束** | 允许模型任意派生子任务，且子任务继承完整根 Brief | **显式控制决策 + `evaluate_fork_candidates` 三条件门控 + `should_scout_before_fork` + 黑板事务去重 + `_child_task` 剥离根规划键** | 防止无意义拆分、兄弟重复查同一主题、子 Agent 复读根问题导致递归爆炸 |
| **停止判定** | 旧版 `bdf310a`：固定来源数（根 4 / 子 3）、方向数×2、连续 2 轮无新来源即强停、子 `partial` 直接传染根 | **图内 `assess_research_state`**：基于 `requirement` 覆盖度、证据 ID 绑定、下一步价值与硬保险丝输出 `Continue`/`Replan`/`Stop`，叠加确定性校验与 1 次无工具修复 | 消除“凑够 4 篇水文就假完成”或“工具报错还无限死循环重试”；子任务 `partial` 不再无条件拖垮根结论 |

> [!NOTE]
> **源码与文档基线说明**：[RESEARCH_SUFFICIENCY_TERMINATION_DESIGN.md](../../paperpilot/docs/RESEARCH_SUFFICIENCY_TERMINATION_DESIGN.md#L10-L18) 明确记录了对 `bdf310a` 机械完成门的否决；而 [ARCHITECTURE.md](../../paperpilot/docs/ARCHITECTURE.md#L64) 特别强调：全树共享的资源不仅是“四维（深度、并发/线程、工具、Token）”，还包含**全树墙钟时间（`max_elapsed_seconds`）**、**重试预算（`max_retries_per_action` / `max_total_retries`）**与**根节点独立最终合成窗口（`root_finalization_grace_seconds`）**。面试中切忌把预算口径说残。

---

## 2. 整体架构与流程 `★★★`

### 2.1 同质递归 `ResearchAgentGraph` 拓扑与双路由循环

根（`depth=0`）、子（`depth=1`）、孙（`depth=2`）调用同一个 [`build_research_agent_graph()`](../../paperpilot/src/research/agent_graph.py#L4700-L4765) 编译出的状态机。注意：当 `HomogeneousForkConfig.budget_leases_enabled=True` 时，图中会自动插入两个 `refresh_budget_lease` 节点，在 `think_and_plan` 和 `assess_research_state` 前为子节点（`depth > 0`）按需续租。

```mermaid
flowchart TD
    S(["START"]) --> PREP["prepare\n(depth=0 初始化黑板 Plan 与 BudgetPool)"]
    PREP --> R1{"budget_leases_enabled?"}
    R1 -- "是" --> L1["refresh_budget_lease\n(子节点低余量自动续租)"] --> TP
    R1 -- "否" --> TP["think_and_plan\n(硬边界预检 + 显式控制决策 / 工具规划)"]

    TP -- "pending_fork_calls 非空" --> FC["fork_children\n(门控 + 资源预检 + 租约 + FairAgentScheduler)"]
    TP -- "pending_tool_calls 非空" --> UT["use_tools\n(执行工具 + 重试预算 + 证据落盘)"]
    TP -- "STOP_RESEARCH 且 !finalization_requested" --> FO
    TP -- "无工具调用(产出候选草稿)" --> R2

    FC -- "递归调用同质图(depth+1<=2)" --> SUB["子/孙 AgentGraph 实例\n(独立 thread_id 与 Checkpointer)"]
    SUB -. "返回 ResearchResult 并归还租约" .-> FC

    FC --> R2{"budget_leases_enabled?"}
    UT --> R2
    R2 -- "是" --> L2["refresh_budget_before_assessment"] --> ARS
    R2 -- "否" --> ARS["assess_research_state\n(硬短路 / 3族穷尽熔断 / 同策略评估+1次修复)"]

    ARS -- "CONTINUE / REPLAN" --> R1
    ARS -- "STOP 且 draft 为空\n(finalization_requested=True)" --> R1
    ARS -- "STOP 且已有 draft" --> FO["finalize_output\n(根Markdown重试 / 子JSON修复 / fallback)"]
    FO --> SYN["synthesize\n(解耦状态与终止原因, 组装 ResearchResult)"]
    SYN --> E(["END"])
```

### 2.2 父节点让槽调度与可退还 Token 租约时序图

下面这张时序图刻画了**一次 Fork 的完整协程控制流与 SQLite 事务交互**，重点盯住三件事：**租约申请时机**、**父节点释放/重抢槽位**、**子任务结束后归还余量**。

```mermaid
sequenceDiagram
    participant P as 父 Agent 协程
    participant BB as ResearchBlackboard
    participant SCH as FairAgentScheduler
    participant C1 as 子 Agent C1
    participant C2 as 子 Agent C2

    Note over P: 1. think_and_plan 产出 pending_fork_calls
    P->>P: fork_children 门控与资源预检
    P->>BB: grant_budget_lease(C1) / grant_budget_lease(C2)
    BB-->>P: BEGIN IMMEDIATE 校验 total - protected - allocated 返回 granted
    P->>BB: register_assignment_nodes 校验总上限/单父上限/同级去重
    Note over P,BB: 若被拒或 granted 小于最小循环阈值, 立刻 release_budget_lease(used=0)

    P->>SCH: run_children(parent, [C1, C2])
    SCH->>SCH: _active 移除 parent 转入 _waiting_parents, 子票据入队并 _pump_locked
    Note over P: 父协程挂起等待 asyncio.gather, 释放出的槽位立刻给子协程使用

    SCH->>C1: can_start 通过 -> create_task(_execute(C1))
    SCH->>C2: can_start 通过 -> create_task(_execute(C2))
    C1->>BB: refresh_budget_lease 低余量触发 request_budget_topup
    C1->>C1: 递归执行同质 AgentGraph 直至 synthesize
    C1->>BB: _run_child 结束调用 release_budget_lease(used_tokens) 退还余量
    C1-->>SCH: finally 释放 _active 槽位并触发 _pump_locked
    C2->>BB: release_budget_lease(used_tokens)
    C2-->>SCH: finally 释放 _active 槽位并触发 _pump_locked

    Note over P,SCH: gather 返回 -> 构造 resume 票据重新入队竞争槽位
    P->>SCH: _enqueue(resume_ticket) -> _pump_locked -> await resume.future
    SCH-->>P: 槽位空闲后唤醒父协程重新加入 _active
    P->>P: 汇总子证据、尝试记录与四维用量 -> 进入 assess_research_state
```

### 2.3 充分性评估与终止原因状态机

```mermaid
stateDiagram-v2
    state "进入 assess_research_state" as AssessCheck
    state "硬保险丝短路" as HardFallback
    state "3 族无进展自动熔断" as AutoExhausted
    state "Token 评估+收尾预留检查" as TokenGuard
    state "同策略输出评估 JSON" as PolicyEval
    state "结构校验通过" as Validated
    state "1 次无工具结构修复" as OneRepair
    state "保守 _fallback_assessment" as SoftFallback
    state "CONTINUE / REPLAN" as ContinueOrReplan
    state "STOP_RESEARCH" as StopResearch

    [*] --> AssessCheck
    AssessCheck --> HardFallback : 已有 stop_reason 或硬终止原因
    AssessCheck --> AutoExhausted : 所有未闭环必填项均累积 3 族 no_progress
    AssessCheck --> TokenGuard : 剩余 Token 不足评估加收尾预留
    TokenGuard --> HardFallback : 标记 token_budget_exhausted
    AssessCheck --> PolicyEval : 资源允许

    PolicyEval --> Validated : parse_research_assessment 通过
    PolicyEval --> OneRepair : 抛出 AssessmentValidationError
    OneRepair --> Validated : 修复通过 (REPAIRED)
    OneRepair --> SoftFallback : 修复仍失败或超时

    Validated --> ContinueOrReplan : 存在高/中价值缺口与新动作
    Validated --> StopResearch : coverage_complete / saturated / evidence_exhausted
    AutoExhausted --> StopResearch : evidence_exhausted (VALID)
    HardFallback --> StopResearch : budget_forced / tool_failure / user_cancelled
    SoftFallback --> ContinueOrReplan : 仍有未执行高/中价值动作
    SoftFallback --> StopResearch : 保留已验证 coverage 安全停机

    ContinueOrReplan --> [*] : 回 think_and_plan
    StopResearch --> [*] : 进 finalize_output 与 synthesize
```

---

## 3. 核心源码逐段精读 `★★★`

### 3.1 同质单图装配、执行身份与递归复用

- **源码位置**：[ExecutionIdentity](../../paperpilot/src/research/models.py#L81-L106)、[route_after_think / route_after_assessment / StateGraph 装配](../../paperpilot/src/research/agent_graph.py#L4679-L4765)、[_run_research_agent_state()](../../paperpilot/src/research/agent_graph.py#L4768-L4828)
- **核心骨架**：

```python
# agent_graph.py:L4679-L4765 (精简)
def route_after_think(state: ResearchAgentState) -> str:
    if allow_fork_tool and state.get("pending_fork_calls", []):
        return "fork_children"
    if state["pending_tool_calls"]:
        return "use_tools"
    if state.get("assessment_decision") == ResearchDecision.STOP_RESEARCH and not state.get(
        "finalization_requested"
    ):
        return "finalize_output"
    return "assess_research_state"

def route_after_assessment(state: ResearchAgentState) -> str:
    if state.get("assessment_decision") in {ResearchDecision.CONTINUE, ResearchDecision.REPLAN}:
        return "think_and_plan"
    if state.get("finalization_requested"):
        return "think_and_plan"   # 无工具最终综合一轮，再回 route_after_think 进 finalize_output
    return "finalize_output"

# agent_graph.py:L4800-L4827 (精简)
config = {"configurable": {"thread_id": identity.thread_id}}
snapshot = await graph.aget_state(config)
if snapshot.values:
    if snapshot.values.get("task") != task or snapshot.values.get("identity") != identity:
        raise ValueError("checkpoint thread belongs to a different task or identity")
    if isinstance(snapshot.values.get("result"), ResearchResult):
        return ResearchAgentState(**snapshot.values)   # 终态幂等复用
    final_state = await graph.ainvoke(None, config=config)  # 断点续跑
else:
    final_state = await graph.ainvoke(create_research_agent_state(...), config=config)
```

- **逐行拆解**：
  1. `ExecutionIdentity.validate()`（[models.py#L89-L105](../../paperpilot/src/research/models.py#L89-L105)）硬编码强约束：`depth` 只能是 `0`、`1`、`2`；`depth == 0` 要求 `parent_thread_id is None` 且 `thread_id == root_thread_id`。子身份由 [`_child_identity()`](../../paperpilot/src/research/agent_graph.py#L1512-L1522) 按 `f"{parent.thread_id}.child.{fingerprint[:12]}"` 生成确定性 ID。
  2. 注意 `route_after_assessment` 的精妙两跳：当 `assess_research_state` 决定 `STOP_RESEARCH` 但当前 `draft is None` 时，它会置 `finalization_requested = True` 并追加 `finalization_prompt`（[L3001-L3004](../../paperpilot/src/research/agent_graph.py#L3001-L3004)），先跳回 `think_and_plan` 执行**一次禁用所有工具的最终综合**（`schemas = []`），该轮结束后 `finalization_requested` 清零，再次经 `route_after_think` 命中第 3 个分支落入 `finalize_output`！
  3. `_run_research_agent_state()` 先查 `aget_state(config)`：若对应 `thread_id` 已有终态 `ResearchResult`，直接短路返回（子任务重入幂等）；若处于中间 checkpoint，传 `None` 触发 LangGraph 原地续跑；若 `task` 或 `identity` 不匹配则直接抛错防串线。
- **设计意图与边界**：
  - 根、子、孙共享同一张图，但**并非完全无差异**：`depth == 0` 在 `prepare()` 负责初始化黑板与预算池，在 `think_and_plan()` 可启用 `root_finalization_grace_seconds` 与长报告 `finish_reason == "length"` 续写（[L2616-L2676](../../paperpilot/src/research/agent_graph.py#L2616-L2676)），在 `finalize_output()` 输出 Markdown 报告；`depth > 0` 则输出结构化 JSON Memo，并受 `refresh_budget_lease` 管理。
  - **边界**：[`_child_task()`](../../paperpilot/src/research/agent_graph.py#L1458-L1509) 会显式剥离父上下文中的 `{"research_requirements", "directions", "research_gaps"}` 三个全局规划键，仅注入本次分派的 `selected_requirements`。源码注释点明了真实踩坑：如果不剥离，子 Agent 会拿着整份根 Brief 递归重做一遍根问题。

---

### 3.2 显式控制决策与 Fork 确定性门控

- **源码位置**：[initial_root_requirement_decision / should_scout_before_fork](../../paperpilot/src/research/research_control.py#L98-L165)、[candidate_fingerprint / evaluate_fork_candidates](../../paperpilot/src/research/fork_policy.py#L135-L263)、[think_and_plan 控制决策段](../../paperpilot/src/research/agent_graph.py#L2212-L2468)
- **核心骨架**：

```python
# fork_policy.py:L202-L262 (精简)
seen = set(completed_fingerprints)
parallel_fingerprints = {
    candidate_fingerprint(item) for item in proposals
    if item.objective and item.expected_output and candidate_fingerprint(item) not in seen
    and ForkReason.PARALLEL in item.reasons and item.independent
}
parallel_allowed = len(parallel_fingerprints) >= 2   # PARALLEL 必须至少 2 个独立未重复任务

for candidate in proposals:
    fingerprint = candidate_fingerprint(candidate)
    if fingerprint in eligible_seen:
        rejected.append(f"{label}: duplicate task"); continue
    valid_parallel = ForkReason.PARALLEL in candidate.reasons and candidate.independent and parallel_allowed
    valid_isolation = ForkReason.CONTEXT_ISOLATION in candidate.reasons
    valid_depth = ForkReason.DEEP_TOOL_CHAIN in candidate.reasons and candidate.estimated_tool_calls >= 3
    if not (valid_parallel or valid_isolation or valid_depth):
        rejected.append(f"{label}: no approved fork condition was satisfied"); continue
    eligible.append(candidate); eligible_seen.add(fingerprint)

# 两遍选择：Pass 1 先覆盖不同 requirement（广度优先），Pass 2 用剩余名额细分同一 requirement
for candidate in eligible:
    if len(accepted) >= max_children: break
    if candidate.requirement_ids and set(candidate.requirement_ids).issubset(covered_requirements):
        continue
    accepted.append(candidate); covered_requirements.update(candidate.requirement_ids)
for candidate in eligible:
    if len(accepted) >= max_children: break
    if candidate_fingerprint(candidate) not in selected_fingerprints:
        accepted.append(candidate)
```

- **逐行拆解**：
  1. **显式控制开关**：当 `fork_settings.enabled` 与 `explicit_control_decision` 开启时，`think_and_plan` 先计算 `fundable_children`（[L2239-L2260](../../paperpilot/src/research/agent_graph.py#L2239-L2260)）：如果当前时间/Token/工具连 1 个完整子循环都养不起（`fundable_children <= 0`），直接短路为 `LOCAL_RESEARCH`，连控制模型调用都省掉。
  2. **根首轮覆盖波与子层先侦察**：depth=0 首次无子结果且容量充足时，[`initial_root_requirement_decision()`](../../paperpilot/src/research/research_control.py#L98-L144) 会为每个需要外部证据的必填 requirement 构造一对一的 `PARALLEL` 子任务波次；而 depth=1 想再 Fork 孙节点时，[`should_scout_before_fork()`](../../paperpilot/src/research/research_control.py#L146-L165) 强制要求：若本节点尚未观察到任何自有研究信号（查询/来源/证据），且候选并非全部满足 `DEEP_TOOL_CHAIN` + `estimated_tool_calls >= 3`，就驳回为 `LOCAL_RESEARCH` 先本地侦察，避免盲目二次拆分。
  3. **确定性指纹去重 + 门控三条件**：[`candidate_fingerprint()`](../../paperpilot/src/research/fork_policy.py#L135-L152) 对 `(objective, sorted(requirement_ids), scope_signature)` 做 NFKC 归一化 + `casefold` + SHA-256，刻意不做模糊语义猜测；门控严格校验 `PARALLEL`（需 ≥2 个独立候选）、`CONTEXT_ISOLATION`、`DEEP_TOOL_CHAIN`（`estimated_tool_calls >= 3`）三选一。
  4. **两遍广度优先**：`evaluate_fork_candidates()`（[L238-L261](../../paperpilot/src/research/fork_policy.py#L238-L261)）先确保不同 `requirement_ids` 优先拿到子槽位，再把余量给同一 requirement 的细分，避免一个子问题吃光父节点的 `max_children_per_agent=5`。
- **设计意图与边界**：
  - **源码事实 vs 架构文档措辞差异**：[ARCHITECTURE.md#L64](../../paperpilot/docs/ARCHITECTURE.md#L64) 概括写道“fork 必须同时满足可并行、需要上下文隔离和预计存在足够工具链深度”，但实际源码 [`evaluate_fork_candidates()`](../../paperpilot/src/research/fork_policy.py#L226-L231) 写的是 `valid_parallel or valid_isolation or valid_depth`（**三条件取逻辑或**，与 [research_control.py#L326-L329](../../paperpilot/src/research/research_control.py#L326-L329) 一致）。面试时应以真实源码为准，能准确指出这点非常加分！

---

### 3.3 `FairAgentScheduler`：父节点让槽防死锁与跨父级公平调度

- **源码位置**：[FairAgentScheduler._next_ticket / _pump_locked / _execute / run_children](../../paperpilot/src/research/agent_scheduler.py#L138-L309)
- **核心骨架**：

```python
# agent_scheduler.py:L138-L169 (跨父级最小活跃数公平轮转)
def _next_ticket(self) -> _Ticket[Any] | None:
    while self._parent_order:
        active_counts: dict[str, int] = {}
        for key in self._active_queue_by_thread.values():
            active_counts[key] = active_counts.get(key, 0) + 1
        minimum = min(active_counts.get(key, 0) for key in self._parent_order)
        eligible = [(i, key) for i, key in enumerate(self._parent_order)
                    if active_counts.get(key, 0) == minimum]
        preferred = next((i for i, key in eligible if key != self._last_started_queue_key), eligible[0][0])
        self._parent_order.rotate(-preferred)
        key = self._parent_order.popleft()
        queue = self._queues.get(key)
        ticket = queue.popleft()
        if queue: self._parent_order.append(key)
        else: self._queues.pop(key, None)
        return ticket
    return None

# agent_scheduler.py:L260-L308 (父让槽 -> 等子完成 -> 重入队拿槽)
async with self._lock:
    self._active.discard(parent_thread_id)                    # 1. 父释放并发槽位!
    self._active_queue_by_thread.pop(parent_thread_id, None)
    self._waiting_parents.add(parent_thread_id)
    for child in children:
        self._enqueue(_Ticket(queue_key=child.parent_assignment_id, ...))
    self._pump_locked()                                       # 2. 立即把释放出的槽位喂给队头子任务
results = await asyncio.gather(*(t.future for t in tickets), return_exceptions=True)
resume = _Ticket(queue_key=f"resume:{parent_assignment_id}", ..., resume=True)
async with self._lock:
    self._enqueue(resume)                                     # 3. 子任务全完后, 父作为普通票据重抢槽位
    self._pump_locked()
await resume.future
return list(results)
```

- **逐行拆解**：
  1. **防死锁核心（L261-L263）**：假设 `max_concurrent_agents = 2`，Root 派出 C1、C2（此时 `_active = {C1, C2}`，Root 已在 `_waiting_parents`）。接着 C1 和 C2 各自调用 `run_children()` 派出孙节点 G1、G2。如果 C1/C2 死握 `_active` 不放，`_pump_locked()` 看到 `len(_active) == 2`，G1/G2 永远无法启动，C1/C2 永远等不到 `gather` 返回——**典型有界池嵌套等待死锁**！PaperPilot 的解法是：父协程在 `await gather` 前先把自身从 `_active` 移除并转入 `_waiting_parents`，立刻调用 `_pump_locked()` 让孙节点拿到槽位。
  2. **跨父级公平调度（L138-L169）**：所有票据按 `queue_key = parent_assignment_id` 分桶存放在 `_queues` 中。每次选下一个启动的任务时，先统计每个桶当前在 `_active` 里占了几个槽位，**只从在途活跃数 `minimum` 最小的桶里挑**，再叠加 `key != _last_started_queue_key` 避免同一父桶连续霸占，并用 `deque.rotate` 维护轮转公平。
  3. **出队前二次预算检查（L176-L187）**：任务在队列里可能排了很久，等终于轮到它拿到槽位时，`_pump_locked()` 会先调 `ticket.can_start()`（[agent_graph.py#L4167-L4169](../../paperpilot/src/research/agent_graph.py#L4167-L4169) 校验 `time.time() < deadline_at and token_budget > 0`）。若已超期，则不启动协程，直接把 Blackboard 节点标为 `cancelled_due_to_budget` 并对 `ticket.future` 注入 `ScheduledAgentCancelled`。
  4. **父恢复同样受并发上限约束（L295-L307）**：子任务全部返回后，父节点不直接跳过并发上限继续运行，而是封装一张 `resume=True` 的票据（`queue_key = f"resume:{parent_assignment_id}"`，单独成桶且当前活跃数为 0，因此具备极高调度优先级）重新申请槽位，确保任意时刻实际活跃 LLM/工具协程数都不超过 `max_concurrent_agents`。
- **设计意图与边界**：
  - **不能说“全局绝对无死锁”**：该机制解决了**单进程协程调度器的槽位嵌套死锁**；但 `FairAgentScheduler` 是纯内存对象（进程重启会清空），且若外部同步阻塞 I/O（如忘记卸载到线程池的同步网络调用）卡死事件循环，整个单线程 EventLoop 仍会饥饿。

---

### 3.4 四维预算、全树时间/重试约束与根节点独立合成窗口

- **源码位置**：[AgentLimits](../../paperpilot/src/research/models.py#L109-L129)、[时间预留与资源分配](../../paperpilot/src/research/agent_graph.py#L284-L531)
- **核心骨架**：

```python
# agent_graph.py:L316-L355 (时间逐层回退 + 仅 Root 享有独立合成宽限窗口)
def _remaining_finalization_seconds(state: ResearchAgentState) -> float:
    grace = state["limits"].root_finalization_grace_seconds if state["identity"].depth == 0 else 0.0
    return _remaining_seconds(state) + grace

def _remaining_research_seconds(state: ResearchAgentState) -> float:
    per_level_reserve = state["limits"].max_elapsed_seconds * 0.1  # _FINALIZATION_TIME_RESERVE_FRACTION
    root_reserve = 0.0 if state["limits"].root_finalization_grace_seconds > 0 else per_level_reserve
    return _remaining_seconds(state) - (root_reserve + per_level_reserve * state["identity"].depth)

# agent_graph.py:L464-L531 (父级 Token 防侵蚀保底 + 工具配额留 1/(N+1))
def _finalization_token_reserve(state: ResearchAgentState) -> int:
    subtree_budget = max(0, state["subtree_token_budget"])
    minimum = 40000 if state["identity"].depth == 0 else 8000
    base = max(minimum, subtree_budget * 15 // 100)                # 原始子树预算的 15% 下限!
    complexity = min(20000, 150 * len(observed_evidence) + 100 * len(strategy_attempts) + 500 * len(child_results))
    return min(subtree_budget, base + complexity)

def _delegable_token_budget(state: ResearchAgentState) -> int:
    remaining = max(0, state["subtree_token_budget"] - state["estimated_tokens_used"])
    desired_reserve = max(fixed_reserve, _finalization_token_reserve(state), min(60000, state_sensitive_reserve))
    return max(0, remaining - desired_reserve)

def _delegable_tool_budget(state: ResearchAgentState, child_count: int) -> int:
    remaining = max(0, state["subtree_tool_budget"] - state["total_tool_calls_used"])
    return (remaining * child_count) // (child_count + 1)          # 给父节点留 1/(N+1) 善后份额
```

- **全量预算维度全景（切忌漏项！）**：
  1. **深度与结构维度**：`max_fork_depth=2`、`max_children_per_agent=5`、`max_total_agents=24`（全树上限）、`max_concurrent_agents=10`（同时活跃上限）。
  2. **迭代与工具维度**：单 Agent `max_iterations=18`、`max_tool_calls=30`；全树 `max_total_tool_calls=96`；Fork 时子工具配额只分 `remaining * N // (N + 1)`，为父节点留出补洞配额。
  3. **Token 维度**：全树 `max_total_tokens=700000`。静态切分模式通过 `_delegable_token_budget()` 扣除基于**原始子树预算 15%**（结合复杂度预留与 60,000 封顶）的保底池，源码注释（[L512-L515](../../paperpilot/src/research/agent_graph.py#L512-L515)）点明原因：如果按“当前剩余额度的比例”保留，连续几轮 Fork 会把父预留折半再折半直至耗尽！
  4. **全树时间与根合成窗口**：全树共享同一个 `deadline_at`（默认 `now + 900s`）。`_remaining_research_seconds()` 按层级逐层多扣 10%（`depth=2` 最早收手，`depth=1` 次之，`depth=0` 最后汇总），确保子/孙节点能在根超时前交卷；当配置了 `root_finalization_grace_seconds > 0` 时，**仅 Root 在 `finalization_requested=True` 与 `finalize_output()` 阶段**可用额外宽限时间，该窗口绝不可用于工具检索、Fork 或子/孙工作（[L2043-L2047](../../paperpilot/src/research/agent_graph.py#L2043-L2047)、[L4376](../../paperpilot/src/research/agent_graph.py#L4376)）。
  5. **重试维度**：单动作 `max_retries_per_action=2`、全树 `max_total_retries=12`，在 `think_and_plan` 策略调用异常（[L2592-L2612](../../paperpilot/src/research/agent_graph.py#L2592-L2612)）与 `_execute_pending_tools` 瞬时错误重试（[L3447-L3460](../../paperpilot/src/research/agent_graph.py#L3447-L3460)）中统一扣减，并在 Fork 时按 `_split_budget` 切给子树、结束后回加父 `retries_used`；对配额/认证/TLS 等永久性错误直接置 `permanent_error = True` 跳过无意义重试。
  6. **前置资源退避裁剪（Preflight）**：[`_fork_resource_allocations()`](../../paperpilot/src/research/agent_graph.py#L365-L419) 从 `len(candidates)` 倒序递减试算：只有当子任务预计剩余时间 ≥ 10% `max_elapsed_seconds`、每个子任务工具数 ≥ `max(1, estimated_tool_calls)`、且 Token ≥ `_minimum_fork_token_budget`（租约模式下至少 `initial_child_lease_tokens=60000`，非租约模式 34,000）时才放行前缀，其余候选则留给当前 Agent 本地处理，避免派生出“刚启动就因没预算而空跑退出”的僵尸子任务。

---

### 3.5 SQLite 预算池与可退还 Token 租约机（核心并发推演）

- **源码位置**：[ensure_budget_pool / grant_budget_lease / request_budget_topup / release_budget_lease](../../paperpilot/src/research/research_blackboard.py#L285-L568)、[prepare 初始化池](../../paperpilot/src/research/agent_graph.py#L1906-L1915)、[refresh_budget_lease](../../paperpilot/src/research/agent_graph.py#L1974-L2022)
- **核心骨架**：

```python
# research_blackboard.py:L353-L423 (申请租约: 串行化写事务 + 活跃态幂等 + 保护额度不可逾越)
with self._connect() as connection:
    connection.execute("BEGIN IMMEDIATE")
    existing = connection.execute(
        "SELECT * FROM research_board_budget_leases WHERE run_id = ? AND thread_id = ?",
        (run_id, thread_id),
    ).fetchone()
    if existing is not None and existing["status"] == "active":
        connection.commit()
        return int(existing["granted_tokens"])                # 1. 活跃态重复申请: 幂等返回原额度!
    pool = connection.execute(
        "SELECT * FROM research_board_budget_pools WHERE run_id = ?", (run_id,)
    ).fetchone()
    available = max(0, int(pool["total_tokens"]) - int(pool["protected_tokens"]) - int(pool["allocated_tokens"]))
    granted = min(requested, maximum, available)              # 2. 严守 available, 永不触碰 protected_tokens
    if granted <= 0:
        raise RuntimeError("research budget pool cannot fund a child lease")
    # INSERT ... ON CONFLICT(run_id, thread_id) DO UPDATE SET granted_tokens=?, used_tokens=0, status='active' ...
    # UPDATE research_board_budget_pools SET allocated_tokens = allocated_tokens + ? WHERE run_id = ?

# research_blackboard.py:L519-L565 (释放租约: 仅退回未消耗部分 + 释放态幂等)
with self._connect() as connection:
    connection.execute("BEGIN IMMEDIATE")
    lease = connection.execute("SELECT * FROM research_board_budget_leases WHERE run_id = ? AND thread_id = ?", ...).fetchone()
    if lease is None or lease["status"] == "released":
        connection.commit()
        return 0                                              # 3. 重复释放: 幂等返回 0, 绝不重复回退池额度!
    granted = int(lease["granted_tokens"])
    charged = min(granted, used)                              # 4. 实际计费封顶于 granted
    returned = max(0, granted - charged)                      # 5. 仅退还未使用差额
    # UPDATE leases SET used_tokens = charged, status = 'released', version = version + 1
    # UPDATE pools  SET allocated_tokens = MAX(0, allocated_tokens - returned), version = version + 1
```

- **受保护额度（`protected_tokens`）是怎么算出来的？**  
  在根节点的 `prepare()`（[agent_graph.py#L1906-L1915](../../paperpilot/src/research/agent_graph.py#L1906-L1915)）初始化：
  `protected_tokens = min(subtree_token_budget, _finalization_token_reserve(state) + fork_settings.parent_merge_reserve_tokens)`。  
  按默认配置估算（`subtree_token_budget = 700,000`，`parent_merge_reserve_tokens = 50,000`，根 15% 下限 = `105,000`），`protected_tokens = 155,000`。这笔额度被锁死在 `research_board_budget_pools` 中，`ensure_budget_pool()` 一旦写入便**禁止跨次修改**（漂移直接抛 `ValueError`，[L306-L310](../../paperpilot/src/research/research_blackboard.py#L306-L310)），所有子节点的 `grant` 与 `topup` 只能瓜分 `available = total - protected - allocated`，从而留出父节点汇聚与根最终报告的口粮。

- **五场景手工推演（面试必考，对应 `engineering-review.md` 第 5 项）**  
  假设预算池初始值：`total_tokens = 250,000`，`protected_tokens = 150,000`（可分配上限 `100,000`），`allocated_tokens = 0`，`initial_child_lease = 60,000`，`max_child_lease = 125,000`，`_minimum_fork_token_budget = 60,000`：

| 推演场景 | 并发/调用序列 | SQLite 事务内发生什么 | 池状态变化（`allocated` / `available`） | 最终结果与关键源码边界 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 双子任务并发申请** | C1、C2 同时调 `grant_budget_lease(requested=60k)` | `BEGIN IMMEDIATE` 强制串行化：假设 C1 先拿 RESERVED 锁读到 `available=100k`，获批 `60k` 提交；C2 随后进事务读到 `available=40k`，仅获批 `40k` | C1 后：`60k / 40k`；C2 后：`100k / 0`；**随后 `fork_children` 见 `40k < 60k` 下限，调 `release(C2, used=0)`** → 退回 `60k / 40k` | **不会超卖，也不会侵入 150k `protected_tokens`**；C2 因低于最小循环预算被退回本地处理并全额归还租约（[agent_graph.py#L4013-L4031](../../paperpilot/src/research/agent_graph.py#L4013-L4031)） |
| **2. 重复申请（`active` vs `released`）** | ① C1 在 `active` 时重入 `grant(C1, 60k)`；② C1 已 `released` 后再 `grant(C1, 60k)` | ① 命中 `L363`: `existing["status"] == "active"` 直接 `return 60k`，**不累加 `allocated`**；② 若已 `released`，**不命中 L363**，会走 `ON CONFLICT DO UPDATE` 重置为 `active` 并再次 `allocated += granted` | ① 不变；② `allocated` 增加新 `granted` | **源码边界**：幂等仅针对 `status == "active"`（适配断点恢复重入同一活跃子线程）；若已释放的 `thread_id` 被再次申请则会重新计费，靠上层 `completed_fork_fingerprints` 与黑板 `assignment` 去重兜底 |
| **3. 部分消耗释放** | C1 获批 `60k`，实际仅消耗 `used=22k`，调用 `release_budget_lease(C1, used=22k)` | `charged = min(60k, 22k) = 22k`，`returned = 60k - 22k = 38k`；lease 标为 `released`、`used_tokens=22k`；池 `allocated -= 38k` | 从 `60k / 40k` 变为 **`22k / 78k`** | 未用完的 `38k` 立刻回流共享池，后续 C3 或正在跑的兄弟节点可通过 `request_budget_topup()` 借走；已消耗的 `22k` 永久留在 `allocated_tokens` 中 |
| **4. 超耗释放（`used > granted`）** | C1 获批 `60k`，实际估算用了 `63k`（如叠加压缩开销），调 `release(C1, used=63k)` | `charged = min(60k, 63k) = 60k`，`returned = max(0, 60k - 60k) = 0`；池 `allocated` 保持 `60k` 不变 | `60k / 40k`（无退回，但也未补扣超出的 `3k`） | **源码边界**：租约池只记录上限 `granted` 的扣减，未将超耗 `3k` 追加入 `allocated_tokens`；超耗风险靠子节点内 `min(..., remaining_tokens)` 与预留缓冲吸收，因此 `protected_tokens` 留有冗余而非贴边紧配 |
| **5. 重复释放** | C1 释放后因重试/恢复再次调用 `release_budget_lease(C1, used=22k)` | 命中 `L532`: `lease["status"] == "released"` 直接 commit 并 `return 0` | 不变（`22k / 78k`） | **严格幂等**，不会出现“同一笔 `38k` 被退两次导致 `allocated` 被错扣到 0 从而透支总预算”的经典账本 bug |

---

### 3.6 充分性评估、确定性校验与多层防死循环

- **源码位置**：[parse_research_assessment](../../paperpilot/src/research/research_sufficiency.py#L385-L519)、[reconcile_strategy_attempt_outcomes](../../paperpilot/src/research/research_sufficiency.py#L832-L854)、[_runtime_exhaustion_assessment](../../paperpilot/src/research/agent_graph.py#L1761-L1814)、[synthesize 状态裁定](../../paperpilot/src/research/agent_graph.py#L4559-L4598)
- **核心骨架**：

```python
# research_sufficiency.py:L435-L508 (确定性拒绝结构矛盾与伪造理由, 精简)
if decision in {ResearchDecision.CONTINUE, ResearchDecision.REPLAN}:
    if not gaps or not actionable:
        raise AssessmentValidationError("continue/replan requires an important gap and an executable action")
    if len(unattempted_actions(actionable, attempts)) != len(actionable):
        raise AssessmentValidationError("continue/replan next actions must not repeat an executed action")
    # 同一 (requirement_id, strategy) 已有 >=2 次 no_progress 时, 拒绝继续沿用同一策略族
    if any(repeated_no_progress.get((a.requirement_id, a.strategy.lower()), 0) >= 2 for a in actionable):
        raise AssessmentValidationError("continue/replan must change a strategy family after repeated no progress")
if decision == ResearchDecision.REPLAN:
    if not any((a.requirement_id, a.strategy) not in tried for a in actionable):
        raise AssessmentValidationError("replan must provide a materially new strategy")
if termination_reason == TerminationReason.EVIDENCE_EXHAUSTED:
    if any(len(attempts_by_requirement.get(g.requirement_id, set())) < 2 for g in gaps if g.impact in {"high", "medium"}):
        raise AssessmentValidationError("evidence_exhausted requires multiple distinct no-progress strategies")
if termination_reason in {BUDGET_FORCED, TOOL_FAILURE, USER_CANCELLED}:
    raise AssessmentValidationError("can only be emitted by deterministic runtime state")

# research_sufficiency.py:L832-L853 (真正被引用才算进展!)
def reconcile_strategy_attempt_outcomes(attempts, coverage):
    cited_by_requirement = {item.requirement_id: set(item.evidence_ids) for item in coverage}
    return tuple(
        StrategyAttempt(..., outcome="evidence_found" if cited_by_requirement.get(a.requirement_id, set()).intersection(a.evidence_ids) else "no_progress", ...)
        for a in attempts
    )
```

- **逐行拆解**：
  1. **进展定义去水分**：调一次搜索返回 10 条 URL 并不算“有进展”。[`reconcile_strategy_attempt_outcomes()`](../../paperpilot/src/research/research_sufficiency.py#L832-L854) 规定：只有本轮策略产出的 `evidence_ids` 被通过校验的 `coverage` 真正引用，才记作 `evidence_found`，否则一律记 `no_progress`！
  2. **跨 requirement 证据隔离**：[`_parse_coverage()`](../../paperpilot/src/research/research_sufficiency.py#L245-L259) 不仅检查引用的 `Evidence ID` 必须真实存在于当前执行树，还检查**绑定到 `R1` 的证据不能被 `R2` 拿来充数**，防止模型拿无关证据糊弄 `supported`。
  3. **2 族校验 vs 3 族自动熔断**：模型主动申报 `evidence_exhausted` 时，确定性校验要求每个高/中影响缺口至少有 **2 种**不同策略族的 `no_progress` 记录（[L494](../../paperpilot/src/research/research_sufficiency.py#L494)）；而若模型陷入死磕不愿停，运行时 [`_runtime_exhaustion_assessment()`](../../paperpilot/src/research/agent_graph.py#L1761-L1814) 在发现**所有未闭环必填 requirement 都已累积 ≥3 种不同策略族 `no_progress`** 时，直接接管输出 `STOP_RESEARCH + evidence_exhausted`，不等预算烧穿。
  4. **三字段解耦与子任务不传染**：结果严格分离 `research_status`（`completed`/`partial`/`failed`）、`termination_reason`（6 种原因）与 `output_status`（`valid`/`repaired`/`fallback`）。`fork_children` 调用 [`merge_child_coverage_evidence()`](../../paperpilot/src/research/research_sufficiency.py#L163-L191) 时**只吸收子证据 ID，不继承子 `coverage.status`**；`synthesize()`（[L4580-L4598](../../paperpilot/src/research/agent_graph.py#L4580-L4598)）只根据根 Brief 最终覆盖与 `termination_reason` 裁定根状态，子任务 `partial` 仅披露在 `unresolved` 中。

---

## 4. 关联底层原理与组件从 0 讲起 `★★★`

### 4.1 LangGraph `StateGraph` 与 `Checkpointer` 状态机原理
- **核心抽象**：LangGraph 本质上是一个 **Pregel 风格的确定性有向循环图执行引擎**。每个节点是接收全量 `State`（此处为 [`ResearchAgentState`](../../paperpilot/src/research/agent_graph.py#L117-L176) `TypedDict`）并返回增量更新字典的纯函数/协程；每完成一个超步（Superstep），`Checkpointer`（生产用 `AsyncSqliteSaver`，测试默认 `InMemorySaver`）就会以 `thread_id` 为分区键把最新状态序列化落盘。
- **递归树如何映射 Checkpointer**：PaperPilot 没有把子任务硬塞进父图的 `State` 里同步跑，而是给每个子/孙实例分配确定性 `thread_id`（`root.child.<fp12>`），共用同一个 `child_checkpointer`。这样每棵子树都拥有独立断点账本，但进程重启时外层恢复仍需从根/注册表驱动（详见第 3 篇 PP-2）。

### 4.2 Python `asyncio` 协程、GIL 与 `asyncio.Lock` 对比 Java 并发
- **大厂高频八股切入点**：“Python 有 GIL，你这个多智能体并发不是伪并发吗？”
  - **准确答法**：GIL 限制的是同一进程内多线程并行执行 Python 字节码（CPU 密集型），但 Research Agent 95%+ 的耗时都在等待 LLM HTTP 流式响应、外部网页/学术检索、本地 SQLite 短事务，属于典型的 **I/O 密集型任务**。PaperPilot 基于单线程 `asyncio` 事件循环，通过 `await` 在网络 I/O 期间主动交出控制权，单核即可并发驱动 `max_concurrent_agents=10` 个研究协程，避免 OS 线程上下文切换与栈内存开销。
  - **与 EchoFrame（Java）对比**：Java 中类似“父等子防线程池死锁”的经典解法是 `ForkJoinPool` 的工作窃取（Work-Stealing）或异步回调编排（`CompletableFuture`）；而在 Python `asyncio` 中，`FairAgentScheduler` 用 `asyncio.Lock` 保护内存队列状态，用 `asyncio.Future` 作为信号量票据，让父协程在 `await gather` 前显式交回槽位，本质上是应用层协作式调度。

### 4.3 SQLite 事务锁与 `BEGIN IMMEDIATE` 防读写升级死锁
- **为什么必须写 `BEGIN IMMEDIATE` 而不是默认 `DEFERRED`？**  
  SQLite 默认事务（`BEGIN DEFERRED`）在首次 `SELECT` 时只拿 **SHARED（共享读锁）**，等到后面的 `UPDATE` 才尝试升级为 **RESERVED/EXCLUSIVE（写锁）**。如果两个协程 C1、C2 同时在 `DEFERRED` 事务里先读 `research_board_budget_pools` 再尝试更新 `allocated_tokens`，双方都拿着 SHARED 锁等对方释放才能升级，SQLite 会立刻报错 `SQLITE_BUSY`（甚至不等 `busy_timeout` 就会立即失败以打破死锁！）。
- **PaperPilot 的解法与真实边界**：[`ResearchBlackboard._connect()`](../../paperpilot/src/research/research_blackboard.py#L82-L91) 设置 `isolation_level=None` 关闭 Python `sqlite3` 的隐式事务，配合 `PRAGMA busy_timeout = 30000`，并在所有写操作入口显式执行 `BEGIN IMMEDIATE`——**在读数据前直接抢占 RESERVED 写锁**，把并发预算申请严格串行化，使 `busy_timeout` 真正生效。
- **源码实读边界**：`ResearchBlackboard._connect()` **并未开启 `PRAGMA journal_mode = WAL`**（不同于某些 SQLite 高并发模板），因此在默认回滚日志模式下，写事务提交阶段（EXCLUSIVE）会短暂阻塞并发读（如 `snapshot()` / `metrics()`），这在单机个人研究的低 QPS 下可接受，但若扩展为多用户高并发服务将成为读吞吐瓶颈。

### 4.4 防无限递归与防死循环的 6 层纵深防线汇总

面试官极爱问“LLM 发疯一直 Fork 或死循环调工具怎么办”，直接给出这份 6 层架构防线：

1. **深度硬闸**：`ExecutionIdentity.depth in (0, 1, 2)` + `max_fork_depth=2`（`evaluate_fork_candidates` + 黑板 `register_assignment_nodes` 双重拦截）。
2. **结构去重与规模封顶**：`candidate_fingerprint` 精确哈希去重 + `completed_fork_fingerprints`（连同因资源不足被终态拒绝的指纹一并记住，[L3988](../../paperpilot/src/research/agent_graph.py#L3988)）+ `max_children_per_agent=5` + 黑板事务级 `max_total_agents=24` 与 `duplicate_sibling_scope` 校验。
3. **语义动作防复读**：`unattempted_actions()` 禁止 `Continue` 重复执行已跑过的 `(requirement_id, strategy, query)`；同一 `(requirement_id, strategy)` 连续 2 次 `no_progress` 强制换策略族；`Replan` 必须给出未尝试的新策略。
4. **策略穷尽自动熔断**：`_runtime_exhaustion_assessment()` 在所有未闭环必填 requirement 均累积 ≥3 种不同策略族 `no_progress` 时自动触发 `evidence_exhausted`。
5. **多维资源硬保险丝**：单 Agent `max_iterations=18`、`max_tool_calls=30`；全树 `max_total_tool_calls=96`、`max_total_tokens=700000`、`max_elapsed_seconds=900s`（且按深度逐层提前 10% 收口）、`max_total_retries=12`；硬保险丝拥有最高优先级，模型输出的 `Continue` 绝不能覆盖。
6. **最小可执行预检**：`_fork_resource_allocations()` 拦下预算不足以跑完 `control -> search/read -> memo` 的边缘 Fork，防止反复无效派生。

---

## 5. 设计取舍与故障推演矩阵 `★★★`

### 5.1 核心设计取舍（Trade-off）

| 决策点 | 选定方案 | 放弃的替代方案 | 代价与收益 |
| :--- | :--- | :--- | :--- |
| **Agent 形态** | 同质单图 + `ExecutionIdentity` | 固定 Manager/Worker 异构图 | **收益**：递归扩展简单、评测与恢复共用同一套检查点；**代价**：单文件 `agent_graph.py` 膨胀至 4,800+ 行，`depth==0` 仍有大量条件分支（可维护性成本）。 |
| **Token 分配** | 可选可退还租约池（`budget_leases_enabled`） | 始终静态均分 `_split_budget` | **收益**：快完成或提前穷尽的子任务能把未用 Token 退回共享池给长尾子任务 `topup`；**代价**：引入 SQLite 写锁竞争与额外图节点 `refresh_budget_lease`，且需防异常取消时的租约泄漏。 |
| **Fork 决策** | 独立 `research_control_prompt` 显式决策 | 把 `fork_research` 混在普通工具列表里由模型自由选 | **收益**：强制模型在每轮先看黑板、容量、兄弟范围再决定 Fork/本地研究，可观测性极高；**代价**：每轮多一次无工具 LLM 调用的延迟与 Token 成本（默认 opt-in 关闭，按需开启）。 |
| **终止判定** | 图内同策略语义评估 + 确定性结构校验 + 1 次修复 | 固定来源数/轮次阈值 | **收益**：不再假完成或因格式错把研究判死；**代价**：[设计文档第 10 节](../../paperpilot/docs/RESEARCH_SUFFICIENCY_TERMINATION_DESIGN.md#L271-L290)记录的上游 3 题样本显示，放开机械门后耗时与 Token 显著上升（3 题总耗时从 365s 升至 3,792s），说明语义收敛仍依赖后续上下文压缩与检索质量优化（注：上游文档记录，非本人实测）。 |

### 5.2 真实故障推演矩阵（L4 验收必备）

| 故障时点 | 用户可见结果 | 持久化状态（Checkpointer / Blackboard） | 恢复/重试动作 | 残留风险与边界（源码实读） |
| :--- | :--- | :--- | :--- | :--- |
| **1. 双子任务并发 `grant_budget_lease` 超出可分配池** | 第二个子任务未派生，父 Agent 在本地继续补齐该需求或合并已有结果 | SQLite `BEGIN IMMEDIATE` 串行提交：C1 租约 `active`；C2 若获批 `< minimum_tokens` 则被立刻 `release(used=0)` 变为 `released`，`protected_tokens` 毫发无损 | 无需人工干预，C2 对应指纹记入 `terminal_rejected_fingerprints` 避免父节点下轮死磕重复 Fork | 若未来改用外部多写者进程且不加 `BEGIN IMMEDIATE`，会出现经典 Check-Then-Act 超卖；且 C2 若在 `register_assignment_nodes` 后才失败，依赖显式 `release` 补偿 |
| **2. `max_concurrent_agents=2` 下 2 个 depth=1 父节点同时各 Fork 2 个孙节点** | 孙节点正常排队交替执行，最终结果按序汇聚，任务不卡死 | Blackboard 记录父节点 `waiting_children`、孙节点 `queued -> researching -> completed` 及 `scheduler_state` 事件 | 父协程在 `run_children()` 释放 `_active` 槽位；孙协程 `finally` 释放槽位并触发 `_pump_locked()`；孙全完后父通过 `resume:` 票据重拿槽位 | 仅保护单进程协程槽位；若子任务内执行了未异步化的阻塞 I/O（卡住 EventLoop 线程），调度器本身无法抢占 |
| **3. 子任务在调度队列中等待期间全树超时（`ScheduledAgentCancelled`）或运行中被 `CancelledError` 取消** | 该子任务标记为 `failed`（`queued_cancelled_due_to_budget`），父节点汇总已成功子证据后以 `partial` / `budget_forced` 诚实收尾 | Blackboard 节点标为 `cancelled_due_to_budget`；**但注意租约表状态** | 父节点 `gather(..., return_exceptions=True)` 捕获异常并转成失败 `ResearchResult`；外层停止派发新任务 | **真实源码边界**：① `fork_children` 在 [L3997](../../paperpilot/src/research/agent_graph.py#L3997) 调度前即申请租约，若出队时 `can_start()` 失败抛 `ScheduledAgentCancelled`（[L4182](../../paperpilot/src/research/agent_graph.py#L4182)），未调用 `release_budget_lease`；② `_run_child` 捕获 `CancelledError` 直接 `raise`（[L3865](../../paperpilot/src/research/agent_graph.py#L3865)），绕过了 [L3905](../../paperpilot/src/research/agent_graph.py#L3905) 的释放逻辑（未放 `finally`）。工程推断：全局超时场景下整体即将结束影响有限，但若扩展为局部取消会产生租约泄漏，值得作为 L4 改进建议！ |
| **4. 到达 `deadline_at`，但根配置了 `root_finalization_grace_seconds=60`** | 研究检索立刻停止，但用户仍能收到完整的最终 Markdown 报告（状态为诚实 `partial` + `budget_forced`） | 根 checkpoint 保存已有 `observed_evidence` 与 `coverage`，`stop_reason="time_budget_exhausted"` | `_remaining_research_seconds <= 0` 阻断所有检索与 Fork；`assess_research_state` 短路后置 `finalization_requested=True`，根利用 `_remaining_finalization_seconds`（含 60s 宽限）无工具写完报告 | 若 60s 宽限内模型仍超时或超 Token，`finalize_output` 会走确定性 `fallback` 拼出带证据摘录的降级报告（`output_status=fallback`），不丢已采集证据 |
| **5. `assess_research_state` 两次 JSON 校验均失败（主调 + 1 次无工具修复失败）** | 不中断为崩溃，也不丢弃先前已验证的研究进展，按保守路径继续或体面收尾 | Checkpointer 完整保留此前已验证的 `coverage`、`evidence` 与 `strategy_attempts`，记录 `assessment_output_status=fallback` 与 `assessment_error` | `_fallback_assessment()` 若发现先前 `coverage` 全 `supported` 则允许完成；若有未执行的高/中价值 `pending_actions` 则 `CONTINUE`；否则安全停机 | 绝不会像旧版一样把一次 JSON 格式错等同于“清空研究进度”，也不会在修复失败时伪造新的 `supported` 状态 |
| **6. 进程在 `fork_children` 并发执行中途意外崩溃重启** | 前端 SSE 断连重连后感知任务进入恢复流程（由外层 S1 Workflow 驱动） | 已完成超步的子 Agent 状态保存在 SQLite Checkpointer；Blackboard 留有 `researching`/`queued` 节点与 `active` 租约；**`FairAgentScheduler` 内存队列全部丢失** | 外层恢复重启图后，`_run_research_agent_state` 按确定性 `thread_id` 查 checkpoint：已完成的子线程直接复用终态 `ResearchResult`，未完成的继续跑；`grant_budget_lease` 对 `active` 租约幂等返回原额度 | **边界**：内存调度器峰值统计清零；`fork_children` 属于单个节点，若子节点一半已完成一半未完成，重启后重入 `fork_children` 依赖确定性 `thread_id` + 黑板 `owner_resume` + `active` 租约幂等避免重复扣费，但已耗时墙钟不回拨 |

---

## 6. 面试表达指南 `★★`

### 6.1 60 秒核心口述稿（大厂后端日常实习一面）

> “PaperPilot 的深度研究模块为了解决复杂问题需要多层拆分、同时又要控住并发和成本的问题，没有写死 Manager/Worker 流水线，而是基于 LangGraph 设计了一张**同质递归的 `ResearchAgentGraph`**，根、子、孙三层复用同一套节点逻辑，仅靠 `ExecutionIdentity` 区分深度（上限 2）和发布权限。  
> 工程上最核心的是三个控制机制：第一是**防槽位死锁的公平调度器 `FairAgentScheduler`**——当父节点 Fork 子任务时，它会先交出自己的活跃槽位进入等待集，等子协程按“最小活跃数轮转”跑完后，父节点再以 `resume` 票据重新竞争槽位汇总，避免有界并发池里父占槽等子死锁。第二是**全树资源预算与可退还 Token 租约**——除了深度、总 Agent 数、工具数和 Token，还约束全树墙钟时间、重试次数和根节点独立合成窗口；开启租约模式后，SQLite 黑板通过 `BEGIN IMMEDIATE` 写事务管理全局预算池，预留不可侵蚀的 `protected_tokens` 给父汇聚和根写报告，子任务按需 `topup`、结束后幂等 `release` 退回余量。第三是**图内充分性评估与防死循环**——用 `assess_research_state` 替代机械来源数阈值，程序确定性校验 Evidence ID 绑定和策略不重复，配合 3 类策略无进展自动熔断和硬资源保险丝保证收敛。”

### 6.2 简历一句话参考（按真实贡献调整动词）

- **偏架构/机制分析口径**：剖析/参与递归多智能体编排引擎（LangGraph 同质三层 `AgentGraph`），基于 `FairAgentScheduler` 实现父节点让槽防死锁与跨父级公平轮转；结合 SQLite `BEGIN IMMEDIATE` 事务设计可退还 Token 租约池与 `protected_tokens` 隔离，联合时间/重试/深度/工具硬边界与确定性充分性校验收敛长链路研究任务。
- **提醒**：严格遵守 [RESUME_TARGETS.md](../../RESUME_TARGETS.md) 与 [engineering-review.md](../engineering-review.md)，区分“源码机制分析”与“本人独立改造/验证”，未亲自运行过的基准数据不得写成个人压测成果。

### 6.3 绝对不能过度承诺的 5 条红线

1. **禁止声称“完全消除死锁 / 绝对无死锁”**：父让槽机制只解决单进程协程调度器的有界槽位嵌套死锁；若工具内存在阻塞 EventLoop 的同步调用，仍会卡死协程调度。
2. **禁止把预算口径简说成“只有四维”**：必须补齐**全树墙钟时间（含逐层 10% 回退）**、**单动作/全树重试上限**以及**仅限根节点的 `root_finalization_grace_seconds` 合成窗口**。
3. **禁止编造 `ResearchBlackboard` 开启了 SQLite WAL**：源码 `_connect()` 只配置了 `isolation_level=None`、`busy_timeout=30000` 和 `foreign_keys=ON`，靠 `BEGIN IMMEDIATE` 串行写，并未开启 WAL。
4. **禁止说“租约机制在任何异常路径下零泄漏”**：源码中 `ScheduledAgentCancelled` 与 `_run_child` 捕获 `CancelledError` 提前 `raise` 时，未走 `finally` 释放租约（这是极佳的“主动暴露已知边界并给出改进方案”的加分点）。
5. **禁止把上游 3 题 ResearchBench 或 10 题 DeepResearch Bench II 结果说成自己实测或泛化结论**：必须注明样本规模、评审模型与来源文档边界。

---

## 7. 分层验收自测题 `★★★`

### L2 定位与分支解释（要求自己翻源码定位并口述）

1. 在 `agent_graph.py` 中，如果 `assess_research_state` 判定 `STOP_RESEARCH` 但此时还没有 `draft`，图是如何路由到“无工具最终综合”再回到 `finalize_output` 的？涉及哪两个路由函数和哪个布尔标志？
2. 打开 `fork_policy.py`，为什么单个候选即使标记了 `ForkReason.PARALLEL` 且 `independent=True` 仍会被拒绝？“两遍选择”代码在保护什么公平性？
3. 在 `research_blackboard.py` 中，`grant_budget_lease` 遇到同一个 `thread_id` 在 `status='active'` 和 `status='released'` 两种状态下再次调用时，行为有什么本质区别？
4. 在 `agent_graph.py` 中，`root_finalization_grace_seconds > 0` 会同时改变 `_remaining_finalization_seconds` 和 `_remaining_research_seconds` 两个函数的行为，分别带来了什么变化？
5. 在 `research_sufficiency.py` 中，为什么工具搜索返回了 10 个新网页，对应的 `StrategyAttempt.outcome` 仍可能被改成 `no_progress`？

<details><summary>L2 参考答案要点</summary>

1. 锚点：[agent_graph.py#L3001-L3004](../../paperpilot/src/research/agent_graph.py#L3001-L3004)、[L4679-L4698](../../paperpilot/src/research/agent_graph.py#L4679-L4698)。`assess_research_state` 见 `draft is None` 时置 `finalization_requested = True` → `route_after_assessment` 据此送回 `think_and_plan` → `think_and_plan` 在 `finalization_requested=True` 时设 `schemas=[]` 禁用所有工具生成最终草稿并清零 `finalization_requested=False` → `route_after_think` 见 `assessment_decision == STOP_RESEARCH` 且 `not finalization_requested`，路由进 `finalize_output`。
2. 锚点：[fork_policy.py#L203-L212](../../paperpilot/src/research/fork_policy.py#L203-L212)、[L238-L258](../../paperpilot/src/research/fork_policy.py#L238-L258)。`parallel_allowed = len(parallel_fingerprints) >= 2`，只有 1 个任务不存在并行收益；两遍选择先优先为尚未被覆盖的 `requirement_ids` 分配名额，再把剩余 `max_children` 槽位给同一 requirement 的细分，防止单一问题挤占全部子槽位。
3. 锚点：[research_blackboard.py#L363-L404](../../paperpilot/src/research/research_blackboard.py#L363-L404)。`active` 时直接返回原 `granted_tokens` 且不增 `allocated_tokens`（严格幂等）；`released` 时会跳过 L363 的早退，走 `ON CONFLICT DO UPDATE` 重新激活并再次给 `allocated_tokens += granted`。
4. 锚点：[agent_graph.py#L316-L339](../../paperpilot/src/research/agent_graph.py#L316-L339)。一方面，`_remaining_finalization_seconds` 给 `depth == 0` 加上了额外 `grace` 秒数；另一方面，`_remaining_research_seconds` 把 `root_reserve` 从 `10% * max_elapsed_seconds` 降为 `0.0`，使 Root 真正用满整个研究时间预算而不被内部预留提前截断，而子/孙节点仍按 `depth * 10%` 逐层提前收尾。
5. 锚点：[research_sufficiency.py#L832-L854](../../paperpilot/src/research/research_sufficiency.py#L832-L854)。`reconcile_strategy_attempt_outcomes()` 只认 `cited_by_requirement[req_id].intersection(attempt.evidence_ids)` 非空才记 `evidence_found`；抓回网页但未被合法 coverage 引用（如与目标需求无关或无法定位）一律记为 `no_progress`。

</details>

### L3 三组三层连环追问（模拟大厂一面深挖）

- **第 1 组（调度与死锁）**：
  - L3-1a：`FairAgentScheduler` 中父节点为什么要释放槽位？如果不释放，给出一个最小复现拓扑（几个并发槽位、几层、几个任务）证明会死锁。
  - L3-1b：释放后子任务都跑完了，为什么父节点不能直接接着执行合并，反而要构造 `resume:` 票据重新排队？如果队列里同时有大量其他父分支的新子任务，父节点会不会被饿死？
  - L3-1c：`_next_ticket()` 怎么实现跨父级公平？如果父 A 排了 5 个子任务、父 B 排了 1 个子任务，并发上限是 2，启动顺序是什么？

- **第 2 组（租约事务与预算保护）**：
  - L3-2a：如果把 `ResearchBlackboard` 里的 `BEGIN IMMEDIATE` 改成普通 `BEGIN`（`DEFERRED`），两个子协程并发 `grant_budget_lease` 会出现什么具体现象？
  - L3-2b：假设 `budget_leases_enabled=False`（非租约静态模式），父节点连续发起 3 轮顺序 Fork，`_delegable_token_budget()` 如何防止父节点自己的总结预算被一点点瓜分完？
  - L3-2c：开启租约模式后，请完整推演：池总量 200k、保护额度 120k、子初始租约 50k、上限 90k、单次 `topup` 25k。C1 申请 50k、C2 同时申请 50k、C1 跑了一半只剩 15k 触发 `refresh_budget_lease`、最后 C1 实际消耗 40k 释放并被重复调用一次释放——每一步 `allocated_tokens` 和 `available` 分别是多少？

- **第 3 组（充分性与防死循环）**：
  - L3-3a：模型在 `assess_research_state` 里能不能自己返回 `termination_reason: "budget_forced"` 提前偷懒下班？代码在哪里拦住了它？
  - L3-3b：同样是 `evidence_exhausted`，模型主动申报需要满足什么条件，运行时兜底自动触发 `_runtime_exhaustion_assessment` 又需要什么条件？为什么两者门槛不同？
  - L3-3c：为什么子任务返回 `status=partial` 时，不能直接把根任务降级为 `partial`？代码是怎么把子任务的产出融合进根评估的？

<details><summary>L3 参考答案要点</summary>

- **第 1 组**：
  - 1a：最小复现：`max_concurrent_agents=1`，Root 占着这 1 个槽位 Fork 出 1 个 Child；若不释放，Child 永远等不到槽位，Root 永远等不到 `gather` 返回。同样 `max_concurrent_agents=2` 下 2 个 depth=1 父节点各自 Fork 孙节点也会互相占满死锁。
  - 1b：若父节点不经调度直接恢复，多个同时完成子任务的父节点会突破 `max_concurrent_agents` 上限打爆 LLM 并发限流；不会轻易饿死，因为 `resume:` 票据使用独立桶 `queue_key=f"resume:{parent_assignment_id}"`，其当前在途活跃数为 `0`，在 `_next_ticket()` 的“最小活跃数优先”策略中天然优于已经有活跃子任务的父桶。
  - 1c：并发上限 2，初始 A/B 活跃数均为 0：先出 A1（A 活跃=1，`_last_started=A`）；下一槽位比较活跃数 `min(A:1, B:0) = 0`，必选 B1（B 活跃=1），不会连发 A1、A2 饿死 B。
- **第 2 组**：
  - 2a：`DEFERRED` 下 C1/C2 都会先拿 SHARED 读锁读出相同的 `allocated_tokens`，随后尝试升级写锁发生读写升级死锁，SQLite 直接立刻返回 `SQLITE_BUSY` 报错，连 `busy_timeout=30000` 都不会等待；`BEGIN IMMEDIATE` 在读前即争抢 RESERVED 写锁，使后到者正常等待前一个短事务提交。
  - 2b：锚点：[agent_graph.py#L471-L516](../../paperpilot/src/research/agent_graph.py#L471-L516)。`_finalization_token_reserve` 按**原始 `subtree_token_budget` 的 15%**（而非当前 `remaining` 的比例）加复杂度项算绝对保底下限，再与 `fixed_reserve`、封顶 60,000 的 `state_sensitive_reserve` 取 `max`，因此多轮 Fork 绝不会迭代削薄父预留。
  - 2c：初始 `available = 200k - 120k - 0 = 80k` → C1 获批 `50k`（`allocated=50k, available=30k`）→ C2 申请 `50k` 只拿到 `30k`；因 `30k < minimum_tokens(50k)`，`fork_children` 立刻调用 `release(C2, used=0)` 退回 `30k`（回到 `allocated=50k, available=30k`）→ C1 剩余 `15k <= max(25k, 20k)` 触发 `request_budget_topup(25k)`，`added = min(25k, 90k-50k, 30k) = 25k`，C1 新租约 `75k`（`allocated=75k, available=5k`）→ C1 实际消耗 `40k` 调 `release`：`returned = 75k - 40k = 35k`，池变为 `allocated=40k, available=40k` → 重复 `release` 见 `status=='released'` 返回 `0`，池仍为 `40k / 40k`。
- **第 3 组**：
  - 3a：不能。`parse_research_assessment`（[research_sufficiency.py#L501-L508](../../paperpilot/src/research/research_sufficiency.py#L501-L508)）显式禁止模型输出 `budget_forced`/`tool_failure`/`user_cancelled`，只允许运行时通过 `hard_termination_reason()` 确定性注入。
  - 3b：模型主动申报需每个高/中影响缺口有 ≥2 种不同策略族 `no_progress`（[research_sufficiency.py#L494](../../paperpilot/src/research/research_sufficiency.py#L494)）；运行时自动熔断 `_runtime_exhaustion_assessment` 需**所有**未闭环必填 requirement 均有 ≥3 种不同策略族 `no_progress`（[agent_graph.py#L1789](../../paperpilot/src/research/agent_graph.py#L1789)）。运行时门槛更高是为了保持保守，优先把语义判断权留给模型，只在模型持续无效打转时兜底止损。
  - 3c：因为其他子任务或根 Agent 本地补查可能已经补齐了该 requirement。`fork_children` 用 `merge_child_coverage_evidence()` 只把子证据 ID 挂到父 `coverage` 下而不改父 `status`，再交给根的 `assess_research_state` 重新评估根 Brief，最后 `synthesize()` 只按根最终覆盖裁定根 `ResearchStatus`（[agent_graph.py#L4580-L4598](../../paperpilot/src/research/agent_graph.py#L4580-L4598)）。

</details>

### L4 故障推演与方案设计（冲击高评级 / 独立设计题素材）

1. **租约泄漏修复设计**：在第 5.2 节我们发现了一个真实源码边界——`fork_children` 在调度入队前就调用了 `grant_budget_lease()`，如果子节点在 `FairAgentScheduler` 队列里因 `can_start()` 返回 False 抛出 `ScheduledAgentCancelled`，或者 `_run_child` 在运行中被 `asyncio.CancelledError` 取消，租约不会被自动释放。请你给出最小侵入的修复方案，说明应在哪里释放、传入什么 `used_tokens`、如何保证与正常结束释放的幂等性，以及如果进程在释放前直接 `kill -9` 崩溃又该如何兜底？
2. **多用户演进架构题**：[ARCHITECTURE.md#L18](../../paperpilot/docs/ARCHITECTURE.md#L18) 明确当前 PaperPilot 是本地单机单用户系统。如果面试官追问：“假如要把这套递归调度 + 预算租约改造成支持 100 个并发用户的线上深度研究服务，当前 `FairAgentScheduler`（单机内存）和 `ResearchBlackboard`（未开 WAL 的单机 SQLite）分别会在哪里先撑爆？你会怎么演进？”

<details><summary>L4 参考答案要点</summary>

1. **租约泄漏修复**：
   - **修复点 1（`_run_child`）**：把 `release_budget_lease()` 放进 `try ... finally` 块中，确保即便是 `asyncio.CancelledError` 也能按已观测消耗（或取消前最新 checkpoint 的 `estimated_tokens_used`）归还剩余额度；同时保留 `except asyncio.CancelledError: raise` 不吞取消信号。
   - **修复点 2（`fork_children` L4177-L4211）**：当 `isinstance(outcome, BaseException)`（尤其是 `ScheduledAgentCancelled`，子协程从未执行）且 `budget_leases_enabled` 为真时，显式补调 `release_budget_lease(..., used_tokens=0)`；由于 `release_budget_lease` 对 `status == 'released'` 严格幂等，即使与 `_run_child` 的 `finally` 重复触发也不会多退钱。
   - **更好解（延迟授予）**：只在 `_run_child` 拿到槽位真正启动时才调 `grant_budget_lease`（避免排队期间提前占着池额度饿死正在运行的兄弟），但需权衡入队前 `fundable_children` 预检与并发超发之间的取舍。
   - **防 `kill -9` 崩溃兜底**：给 `research_board_budget_leases` 增加 `lease_until` 租约过期时间 + 心跳续期（类似单写者租约），恢复扫描时对超时且对应 `thread_id` 无活跃任务的孤儿租约，结合其最新 checkpoint 的 `estimated_tokens_used` 做对账回收。
2. **多用户演进**：
   - **瓶颈定位**：① `FairAgentScheduler` 是单进程内存队列，无法跨多实例共享全局并发上限，且单机重启会丢队列；② 单机 SQLite（尤其未开 WAL）在 100 用户 × 多子 Agent 高频写 `research_board_events` / `budget_leases` 时会出现严重锁排队（`SQLITE_BUSY`），且本地文件无法被无状态多 Pod 共享。
   - **演进方案**：① 状态与租约账本迁至 **PostgreSQL**（按 `tenant_id/run_id` 分区，行级锁 `SELECT ... FOR UPDATE` 替代全库 `BEGIN IMMEDIATE`，避免不同用户互相阻塞）或 **Redis + Lua 脚本**做原子 Token 预算池扣除/退还（并异步落库对账）；② 协程调度器升级为**分层公平队列**（外层按 `user_id` 做 DRR/令牌桶防止单用户刷满全局 LLM 配额，内层按 `parent_assignment_id` 做子任务轮转），借助消息队列/Worker 池实现跨进程水平扩展；③ Checkpointer 从本地 `AsyncSqliteSaver` 切换为 `AsyncPostgresSaver`。

</details>
