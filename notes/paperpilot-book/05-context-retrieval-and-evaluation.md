# 第 5 篇（PP-4 + PP-5 · P1）：三层上下文压缩与引用审计 + 混合检索、多级搜索降级熔断与离线评测体系

> **对应简历靶子**：PP-4（上下文压缩与引用审计）+ PP-5（混合检索与容错评测）｜**优先级**：P1（★★☆，AI Agent 工程与检索/容错系统加分核心，目标等级 **L3–L4**）  
> **源码基线**：`paperpilot/`（commit `dcfb236`，只读源码目录；DRBench2 公开子集适配快照为 `9e81efe`）  
> **为什么这一篇必须吃透？** 前 4 篇讲完了递归编排、断点恢复与单写者存储；本篇覆盖 Agent 生产落地的最后三道“防失控阀门”——**过程防撑爆（上下文压缩）**、**出口防编造（卫生过滤 + 引用审计）**、**检索与外网防失灵 + 效果可度量（混合检索 + 多级回退熔断 + 离线评测）**。大厂面试官追问 RAG 排序原理、长上下文成本、外部 API 故障治理与评测口径时，这里每一处都有精确源码做支撑。  
> **必看核心源码清单（精读 8 处核心区间）**：
> - [S5_OPTIONAL_SEMANTIC_HYBRID_RETRIEVAL.md](../../paperpilot/docs/S5_OPTIONAL_SEMANTIC_HYBRID_RETRIEVAL.md#L1-L72)（可选语义混合检索与降级契约设计文档）
> - [agent_graph.py](../../paperpilot/src/research/agent_graph.py#L2059-L2146) & [agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3670-L3747)（L1 落盘卸载、L2/L3 上下文压缩编排与回退）
> - [context_compaction.py](../../paperpilot/src/research/context_compaction.py#L15-L187) & [context_compaction.py](../../paperpilot/src/research/context_compaction.py#L267-L307)（L2 确定性裁剪、L3 安全折叠与无损 ID 校验）
> - [claim_hygiene.py](../../paperpilot/src/research/claim_hygiene.py#L47-L115) & [citation_audit.py](../../paperpilot/src/research/citation_audit.py#L109-L341)（断言卫生过滤、确定性/语义引用审计与重放式修复）
> - [retrieval.py](../../paperpilot/src/research/retrieval.py#L515-L697) & [retrieval.py](../../paperpilot/src/research/retrieval.py#L867-L1206)（SQLite FTS5 增量同步、不持锁向量推理、RRF 混合排序与降级复核）
> - [web_search.py](../../paperpilot/src/tools/web_search.py#L226-L291) & [arxiv_reader.py](../../paperpilot/src/tools/arxiv_reader.py#L98-L161)（5 级网页 / 3 级学术回退链与去重）
> - [tool_availability.py](../../paperpilot/src/research/tool_availability.py#L66-L237) & [agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3327-L3485)（确定性错误分类、单次运行熔断拦截与提前终止）
> - [drbench2/README.md](../../paperpilot/experiments/drbench2/README.md#L1-L81)、[formal_support.py](../../paperpilot/experiments/drbench2/formal_support.py#L13-L120)、[judge.py](../../paperpilot/evaluation/judge.py#L41-L313) & [hotpotqa.py](../../paperpilot/evaluation/benchmarks/hotpotqa.py#L201-L257)（离线评测体系与防泄露冻结评分）
>
> **学完本篇你能独立回答的 5 个核心问题**：
> 1. 为什么不能直接用滑窗截断或让 LLM 自由总结历史消息？PaperPilot 的三层压缩（L1/L2/L3）如何做到“降 Token 但不丢原始证据 ID”？
> 2. 报告输出前的“确定性引用审计 + 语义审计 + 重放式修复”为什么能防止模型在修复引用时偷偷篡改正文或编造链接？
> 3. Vault 外 SQLite FTS5、本地 Embedding 与 WikiLink 邻居如何用加权 RRF 融合？向量模型挂了或磁盘 Markdown 被用户改了怎么兜底？
> 4. 5 级网页搜索与 3 级学术论文回退链如何与 `tool_availability.py` 配合？哪些错误拉闸熔断、哪些只告警不熔断？它和工业级三态熔断器有何区别？
> 5. 如何在简历和面试中严谨汇报 HotpotQA、LLM-as-Judge 与 DeepResearch Bench II（10 题子集 42.70%）评测口径，避免踩“夸大榜单成绩”雷区？

---

## 1. 业务痛点与演进对比

深度研究类 Multi-Agent 系统一旦从 Demo 走向真实长程任务（单次研究调用数十次搜索/网页抓取/论文接口，运行数分钟），朴素写法会在五个地方同时失控：**上下文撑爆与幻觉蔓延、本地知识库搜不到或返回脏引用、外部搜索源抖动拖死整树、效果靠肉眼体感无法回归**。

### 1.1 PP-4：上下文治理与引用可信度演进对比

| 维度 | 朴素写法（典型 Demo） | PaperPilot 当前设计（源码事实） | 解决的真实工程故障 |
| :--- | :--- | :--- | :--- |
| **工具大响应入上下文** | 网页正文、论文 JSON 原样塞进 `messages` | **L1 落盘卸载**：超阈值先经单写者持久化并读回校验，仅保留 receipt + 1200 字 preview，支持 `file_reader(root="artifact")` 按 ID 回读 | 避免单次抓取数万字符直接撑爆窗口；落盘失败时回退保留原文，保证无损优先于体积 |
| **历史消息增长** | 固定保留最后 N 条，或无约束调用 LLM 摘要 | **L2 确定性裁剪 + L3 契约折叠**：仅剥离已评估消费的 artifact preview 与过期控制决策；超 32k 字符才折叠安全旧前缀，要求语义备忘录逐字保留全部必填 ID | 防止丢弃尚未消化的原始工具输出，防止摘要模型丢失 `evidence_id` / `artifact_id` 导致引用断链 |
| **报告出口防幻觉** | 只在 System Prompt 里写“请如实引用” | **卫生过滤 + 双阶段审计 + 重放式修复**：`claim_hygiene` 剔除网页导航碎片；先跑确定性规则拦截，再做语义审计；修复阶段逐条重放 `edits` 并校验全文严格相等 | 显著抑制编造 `[[EVIDENCE:...]]`、泄露裸 URL、把搜索 snippet 当全文证据，以及修复时夹带未声明修改 |

### 1.2 PP-5：本地混合检索、外网容错与评测演进对比

| 维度 | 朴素写法（典型 Demo） | PaperPilot 当前设计（源码事实） | 解决的真实工程故障 |
| :--- | :--- | :--- | :--- |
| **本地知识库检索** | 内存遍历全部 Markdown，或强依赖在线向量库 | **Vault 外 SQLite FTS5 + 可选本地 Embedding + WikiLink 一跳邻居**：按 `vault_scope + memory_id` 隔离，增量同步 + 300s 全哈希对账，三路加权 RRF（`k=60`, `2.0/1.0/0.5`） | 解决纯关键词漏召回中英文同义词、跨笔记关联丢失；向量故障明确降级至 FTS5，返回前二次校验真实文件 SHA-256 |
| **外部搜索与学术 API** | 写死单个 Tavily / arXiv；报错就无限重试 | **5 级网页 + 3 级学术自动回退 + 工具级确定性分类与单次运行熔断**：欠费/鉴权/全后端失败立即 `circuit_open=True`，全工具熔断时提前终止 | 防止单个供应商限流/欠费或证书问题拖垮整棵研究树，防止 Agent 在永久性故障上空耗 Token 与重试预算 |
| **质量验证** | 人工抽看 2 篇报告凭感觉调 Prompt | **分层离线评测**：HotpotQA（EM/F1/pass@1）+ 规则/语义指标 + 长报告分段 LLM-as-Judge + DRBench2 防泄露冻结 Rubric 评分 | 把“感觉更好”转化为可复现、防作弊、有明确适用边界的工程指标 |

---

## 2. 整体架构与流程

### 2.1 三层上下文压缩与引用审计全链路（PP-4）

下面展示一条工具输出如何经过 **L1 → L2 → L3** 压缩流转，以及最终报告如何在出口经过 **卫生过滤 → 确定性审计 → 语义审计 → 重放式修复/安全回退**：

```mermaid
flowchart TD
    T["工具执行完成\n(web_search / acquire_evidence 等)"] --> L1Check{"非 notepad 且配置\ntool_artifact_store?"}
    L1Check -->|是| Persist["L1 原子落盘\npersist_tool_artifact + 读回字节校验"]
    Persist -->|校验通过| Offload["写入 receipt + preview\n超 4000 字截断至 1200 字"]
    Persist -->|落盘异常| KeepRaw["无损优先: 保留完整原文\n记 tool_artifact_offload_failed"]
    L1Check -->|否| DirectSer["有界序列化入 messages"]
    Offload --> ReRead["按需回读: file_reader\nroot=artifact, path=artifact_id.json"]
    Offload --> L2["L2 确定性裁剪\ndeterministic_context_cleanup"]
    ReRead --> L2
    L2 --> L2Detail["1. 已消费 artifact 删 preview\nstatus -> offloaded_consumed\n2. 仅留最新 RESEARCH_STATE_DECISION"]
    L2Detail --> L3Gate{"总字符 > 32000 且\n存在安全旧前缀?"}
    L3Gate -->|否| NextLoop["进入下一轮推理"]
    L3Gate -->|是| DetCollapse["生成确定性折叠基线\n保留 copied[0..1] + L3 manifest + 最近 8 条"]
    DetCollapse --> MemoTry{"非终态合成?\n尝试 L3 语义备忘录"}
    MemoTry -->|是| ValidateMemo["validate_semantic_memo\n校验 JSON + summary<=8000 + 全量必填 ID"]
    ValidateMemo -->|通过| AttachMemo["挂载 semantic_memo 到 manifest"]
    ValidateMemo -->|失败或超时| FallbackDet["回退确定性折叠基线\nsemantic_memo=False"]
    MemoTry -->|否| NextLoop
    AttachMemo --> NextLoop
    FallbackDet --> NextLoop

    NextLoop --> Compose["报告组装前: claim_hygiene\n剔除 HTML/图片/表格/导航词"]
    Compose --> DetAudit["确定性引用审计\ndeterministic_citation_issues"]
    DetAudit -->|有结构错误| RepairGate["跳过语义审计, 直接进入修复决策"]
    DetAudit -->|结构通过| SemAudit["语义引用审计 audit_citations\n校验原文子串 + 已知 Evidence ID"]
    SemAudit -->|无问题| PassOut["输出最终报告"]
    SemAudit -->|发现问题| RepairGate
    RepairGate --> ReplayRepair["repair_citations 逐条重放 edits\n校验 revised == report_markdown"]
    ReplayRepair -->|重放通过且无残余| PassOut
    ReplayRepair -->|重放失败或仍有残余| SafeFallback["_safe_citation_outcome\n保守部分报告 + 披露未决项"]
```

### 2.2 混合检索、不持锁向量推理与降级复核架构（PP-5 上半场）

```mermaid
flowchart LR
    Q["Memory 查询\n(memory_id, query, limit)"] --> Sync["增量同步 sync()\n按 mtime_ns + size_bytes 跳过未改\n每 300s 全量 SHA-256 对账"]
    Sync --> Mode{"semantic_enabled\n且 query 非空?"}
    Mode -->|否| FTSOnly["纯 FTS5 路径 _rank()\nBM25 初筛 + 内存字段加权 + WikiLink 邻接"]
    Mode -->|是| Hybrid["_hybrid_rank() 三路并行语义框架"]
    Hybrid --> Path1["路径 1: FTS5 全文召回\n(权重 2.0)"]
    Hybrid --> Path2["路径 2: 本地 Embedding 语义召回\n(权重 1.0)"]
    Path2 --> NoLock["推理期间不持有 SQLite 写锁\n校验维数/有限值/非零向量"]
    NoLock -->|成功| ShortTx["短写事务 BEGIN IMMEDIATE\n发布派生向量缓存"]
    NoLock -->|模型缺失或异常| Fallback["记录异常类型 + memory_id\n明确降级 retrieval_mode=fts5_fallback"]
    Fallback --> FTSOnly
    Path1 --> Seeds["合并去重种子集合"]
    ShortTx --> Seeds
    Seeds --> Path3["路径 3: 一跳 WikiLink 与 Backlink\n(权重 0.5)"]
    Path1 --> RRF["加权 RRF 融合\nscore += weight / (60 + rank)\n次级排序: relative_path"]
    ShortTx --> RRF
    Path3 --> RRF
    RRF --> Verify{"_valid_hit() 二次复核\n文件存在 + 同 Memory + SHA-256 一致?"}
    FTSOnly --> Verify
    Verify -->|全部一致| ReturnHits["返回有界 MemorySearchHit"]
    Verify -->|命中失效| Resync["force_hash=True 重同步并重排\n过滤仍失效条目"]
    Resync --> ReturnHits
```

### 2.3 多级回退搜索与工具级熔断状态流转（PP-5 下半场）

注意区分**源码真实实现（单次运行内单向熔断）**与后续第 4 节讨论的**工业级三态熔断器**：

```mermaid
stateDiagram-v2
    [*] --> CLOSED: 新研究 Run 启动
    CLOSED --> FALLBACK_OK: 首选失败或空结果切备用源成功
    FALLBACK_OK --> CLOSED: 记录非熔断降级告警并继续
    CLOSED --> DEGRADED_RETRY: 单源 403 或 TLS 或 429 限流
    DEGRADED_RETRY --> CLOSED: 预算内重试恢复或换源
    CLOSED --> OPEN: 欠费或鉴权或 OpenAlex 404 或全后端不可用
    OPEN --> OPEN: 同 Run 后续调用直接短路跳过
    OPEN --> RUN_STOPPED: 除 notepad 外全部研究工具均已 OPEN
    RUN_STOPPED --> [*]
```

---

## 3. 核心源码逐段精读

### 3.1 L1 工具输出原子落盘卸载与按 ID 回读

- **源码位置**：
  - 落盘卸载与回读分发：[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L103)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L813-L829)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3493-L3501)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3670-L3747)
  - 单写者落盘与写后校验：[vault_write_service.py](../../paperpilot/src/research/vault_write_service.py#L651-L692)
  - 沙箱按 ID 回读：[file_reader.py](../../paperpilot/src/tools/file_reader.py#L578-L615)

- **核心骨架**：
```python
# paperpilot/src/research/agent_graph.py:3670-3742 (精简骨架)
if artifact_reread and isinstance(result, dict):
    tool_message_content = json.dumps({
        "status": "artifact_reread", "artifact_id": artifact_id,
        "artifact_path": str(result.get("path") or ""),
        "artifact_read_root": "artifact", "artifact_read_path": str(arguments["path"]),
        "content_hash": str(result.get("content_hash") or ""),
        "preview": str(result.get("content") or ""),
        "truncated": bool(result.get("truncated", False)),
    }, ensure_ascii=False)
elif tool_artifact_store is not None and tool_name != "notepad":
    try:
        receipt = await asyncio.to_thread(
            tool_artifact_store.persist_tool_artifact,
            artifact_id, tool_name=tool_name, arguments=arguments, result=result,
            origin_thread_id=state["identity"].thread_id,
            artifact_scope_id=state["identity"].root_thread_id,
        )
        # 校验 receipt 含 artifact_id / artifact_path / 64 位 sha256 / size_bytes
        if not required_receipt:
            raise RuntimeError("invalid tool artifact receipt")
        preview_limit = (
            1200 if len(full_tool_result) > _TOOL_ARTIFACT_OFFLOAD_CHARS else len(full_tool_result)
        )
        tool_message_content = json.dumps({
            "status": "offloaded", "artifact_id": artifact_id,
            "artifact_path": receipt["artifact_path"],
            "artifact_read_root": "artifact", "artifact_read_path": f"{artifact_id}.json",
            "content_hash": receipt["content_hash"], "size_bytes": receipt["size_bytes"],
            "evidence_ids": list(new_ids), "preview": full_tool_result[:preview_limit],
        }, ensure_ascii=False)
    except Exception as exc:
        # Losslessness wins over context size
        tool_message_content = full_tool_result
```

- **逐行拆解**：
  1. **确定性内容寻址 ID（`agent_graph.py:813-829`）**：`_tool_artifact_id()` 对 `(tool, arguments, result)` 做 `sort_keys=True` 序列化后取 SHA-256 前 16 位生成 `artifact-<16hex>`，天然支持幂等去重与精确引用。
  2. **经单写者落盘 + 读回字节校验（`vault_write_service.py:662-692`）**：`persist_tool_artifact()` 走带租约围栏的 `VaultWriter`，提交后**不仅检查 receipt 的 `content_hash` 和 `size_bytes`，还调用 `memory_store.read_text(artifact_path)` 读回磁盘字节与 `expected` 逐字节比对**。因为落盘是同步磁盘 I/O，`agent_graph.py:3686` 通过 `asyncio.to_thread(...)` 避免阻塞事件循环。
  3. **无损优先于上下文体积（`agent_graph.py:3704-3742`）**：只有证明原文已安全落盘，才把超过 `_TOOL_ARTIFACT_OFFLOAD_CHARS`（`4000` 字符）的原始结果截断为 `1200` 字符 `preview`；如果落盘或回执校验失败，**直接保留 `full_tool_result`**，绝不为了省 Token 而丢掉唯一证据副本。
  4. **受控沙箱按 ID 回读（`file_reader.py:578-615` + `agent_graph.py:653-654, 3494-3501`）**：System Prompt 明确告诉模型，可用 `file_reader(root="artifact", path="<artifact_id>.json")` 按需找回完整原文。`FileReaderTool.execute()` 通过 `ContextVar` 校验虚拟根 `artifact` 权限、阻止符号链接/路径穿越，对 `.json` 读出最多 `_MAX_OUTPUT_CHARS`（`12,000` 字符）并附带 `content_hash`；回读消息会被打上 `status: "artifact_reread"`，从而同样能被后续 L2 清理。

- **设计意图与边界**：
  - **优点**：把大负载从易失且昂贵的 Prompt 窗口转移到廉价、可验证的本地持久层，让上下文变成“指针 + 摘要”结构。
  - **边界**：`file_reader` 单次读取仍有 `12,000` 字符截断上限（`file_reader.py:42`），若单条原始工具 JSON 超 12KB，模型回读到的仍是截断前缀（`truncated: True`），当前尚未提供基于行号/offset 的分页回读参数。

---

### 3.2 L2 确定性裁剪与 L3 无损 ID 契约折叠

- **源码位置**：
  - L2/L3 压缩原语：[context_compaction.py](../../paperpilot/src/research/context_compaction.py#L15-L187)、[context_compaction.py](../../paperpilot/src/research/context_compaction.py#L212-L307)
  - 节点编排与回退：[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L2059-L2146)

- **核心骨架**：
```python
# paperpilot/src/research/context_compaction.py:106-187 (精简骨架)
def collapse_verified_working_context(
    messages, *, state_projection, semantic_memo=None, max_chars=32000, keep_recent=8
) -> list[dict[str, Any]]:
    copied = [dict(message) for message in messages]
    size = sum(len(str(message.get("content") or "")) for message in copied)
    if size <= max_chars or len(copied) <= 3 + keep_recent:
        return copied
    end = len(copied) - keep_recent
    if copied[end].get("role") == "tool":
        end -= 1  # 避免把 assistant(tool_call) 与后续 tool 响应硬拆开
    for index in range(2, end):
        if copied[index].get("role") == "tool" and _verified_artifact_payload(copied[index]) is None:
            preceding = index - 1
            end = min(end, preceding if preceding >= 2 and copied[preceding].get("role") == "assistant" else index)
            break  # 遇到未落盘或未消费的 tool 输出，立刻止步！
    if end <= 2:
        return copied
    collapsed = copied[2:end]
    manifest = {
        "version": 1, "layer": "L3", "collapsed_message_count": len(collapsed),
        "collapsed_sha256": hashlib.sha256(encoded).hexdigest(),
        "artifact_ids": list(dict.fromkeys(artifact_ids)),
        "research_state": dict(state_projection),
    }
    if semantic_memo is not None:
        manifest["semantic_memo"] = dict(semantic_memo)
    manifest["manifest_id"] = "compression-" + hashlib.sha256(manifest_identity).hexdigest()[:16]
    marker = {"role": "user", "content": "RESEARCH_CONTEXT_COLLAPSE\n" + json.dumps(manifest, ...)}
    return [*copied[:2], marker, *copied[end:]]
```

- **逐行拆解**：
  1. **L2 确定性无损裁剪（`context_compaction.py:15-85` + `agent_graph.py:2059-2067`）**：
     - 规则 1（`snip_consumed_tool_artifacts`）：只有出现在 `strategy_attempts[:last_assessed_strategy_attempt_count]` 中（即**已被研究充分性评估消费过**）且带合法 `artifact_path` + `content_hash` 的 `offloaded`/`artifact_reread` 消息，才把 `preview` 剥掉，状态改为 `offloaded_consumed`。
     - 规则 2（`microcompact_control_messages`）：仅保留最新一条 `RESEARCH_STATE_DECISION\n` 控制投影消息，丢弃已被新决策覆盖的旧控制消息。两步组合成幂等单遍 `deterministic_context_cleanup()`。
  2. **L3 安全边界扫描（`context_compaction.py:119-135`）**：
     - 永远不动 `copied[:2]`（固定 System Prompt 与 Task Prompt）和末尾最近 `keep_recent=8` 条消息。
     - 切分点如果恰好落在 `role == "tool"`，向前退一格防止破坏 OpenAI/兼容协议的 `assistant(tool_calls) -> tool` 成对约束。
     - 遍历 `copied[2:end]`，只要碰到任意一条非 `offloaded_consumed` 的工具消息（比如还没被评估消费、或者 L1 落盘失败保留了原文），就将 `end` 收缩到它之前（含发起该调用的 assistant 消息），**绝不折叠未经验证的工具原始载荷**。
  3. **可选语义备忘录与严格 ID 契约校验（`context_compaction.py:212-307` + `agent_graph.py:2084-2135`）**：
     - 先算出纯确定性折叠版 `deterministic_consolidation` 作为保底；非终态阶段且确实发生折叠时，再调用一次 LLM 生成 `semantic_memo`。
     - `validate_semantic_memo()` 强制校验 4 条红线：合法 JSON 对象；`summary` 非空且 `<= 8000` 字符；三个 ID 列表为字符串数组；`required_requirement_ids / required_evidence_ids / required_artifact_ids` 必须全部是返回集合的子集（`issubset`）。只要漏掉哪怕 1 个 ID 或超时，立刻抛 `ContextCompactionError` 并无缝降级到 `deterministic_consolidation`。

- **设计意图与边界**：
  - **为什么不用“让 LLM 总结一切”？** 因为 LLM 总结是不可靠的有损压缩，很容易漏掉 `evidence-xxxx` 或关键反例；这里用**结构化 `state_projection`（coverage、critical_gaps、next_actions、最近 12 条 evidence）+ 校验后的 `semantic_memo`**，既保留推理脉络与冲突线索，又把关键 ID 锁死在确定性清单中。
  - **源码细节注意**：`context_compaction.py:21-85` 的 L2 清理会改写历史 `tool` 消息与删除旧控制消息，虽具幂等性，但在发生改写的那一轮会打破改写点之后的 KV Prefix Cache（详见 4.1 节权衡）。

---

### 3.3 报告出口卫生过滤与确定性/语义双阶段引用审计

- **源码位置**：
  - 断言卫生与抽取式清洗：[claim_hygiene.py](../../paperpilot/src/research/claim_hygiene.py#L31-L115)
  - 确定性审计、语义审计与重放修复：[citation_audit.py](../../paperpilot/src/research/citation_audit.py#L109-L167)、[citation_audit.py](../../paperpilot/src/research/citation_audit.py#L198-L341)
  - 工作流编排与安全回退：[workflow.py](../../paperpilot/src/research/workflow.py#L778-L810)、[workflow.py](../../paperpilot/src/research/workflow.py#L1513-L1580)

- **核心骨架**：
```python
# paperpilot/src/research/citation_audit.py:269-320 (精简骨架：重放式引用修复)
async def repair_citations(policy, markdown, evidence, issues) -> CitationAuditOutcome:
    response = await call_policy(policy, _repair_prompt(markdown, evidence_items, issue_items), [])
    payload = parse_json_object(response, role="Citation repair")
    if set(payload) != {"edits", "report_markdown"} or not payload["edits"]:
        raise ValueError("Citation repair schema invalid")
    revised = markdown
    known_ids = {item.evidence_id for item in evidence_items}
    for edit in payload["edits"]:
        operation = str(edit["operation"]).upper()
        target, replacement = str(edit["target"]), str(edit["replacement"])
        if operation not in _REPAIR_OPS or not target or revised.count(target) != 1:
            raise ValueError("invalid operation or non-unique target")
        replacement_ids = set(EVIDENCE_MARKER.findall(replacement))
        if replacement_ids - known_ids:
            raise ValueError("unknown Evidence ID")
        if operation == "DELETE":
            if replacement: raise ValueError("DELETE requires empty replacement")
            revised = revised.replace(target, "", 1)
        elif operation == "ADD_CITATION":
            if not replacement_ids or EVIDENCE_MARKER.sub("", replacement).strip():
                raise ValueError("ADD_CITATION can add only known Evidence markers")
            revised = revised.replace(target, target + replacement, 1)
        elif operation == "REPLACE_CITATION":
            if not EVIDENCE_MARKER.fullmatch(target) or not EVIDENCE_MARKER.fullmatch(replacement):
                raise ValueError("REPLACE_CITATION requires Evidence markers")
            revised = revised.replace(target, replacement, 1)
        else:  # QUALIFY: 允许收窄/限定措辞
            if not replacement.strip(): raise ValueError("QUALIFY requires replacement text")
            revised = revised.replace(target, replacement, 1)
    if revised != payload["report_markdown"]:
        raise ValueError("Citation repair report contains undeclared edits")
    _validate_repair_inventory(revised, evidence_items)
    remaining = deterministic_citation_issues(revised, evidence_items)
```

- **逐行拆解**：
  1. **入口卫生过滤（`claim_hygiene.py:47-109`）**：在进入报告组装前，`reportable_claim_text()` 隔离超过 800 字符、含 HTML 标签/Markdown 图片/表格行/超过 2 个换行/多裸 URL/含 ≥2 个导航垃圾词（`cookie`、`privacy policy`、`download pdf` 等）的脏断言；而 `derive_atomic_claim()` 从嘈杂证据中恢复原子断言时，刻意采用**纯抽取式打分**（按问题词重合度、数字、事实动词信号选句），不调用模型重新改写，避免二次幻觉。
  2. **阶段一：零 LLM 成本的确定性审计（`citation_audit.py:109-167`）**：
     - 检查所有 `[[EVIDENCE:id]]`：ID 不在库存（`invalid`）、缺少 `source_ref/locator/excerpt`（`locator`）、或 `limitations` 以 `"Search-result snippet"` 开头（`invalid`，禁止拿搜索摘要充当完整证据）。
     - 禁止正文中出现任何裸 `http(s)://` URL 或非 `EVIDENCE:` 的 `[[WikiLink]]`。
     - 跳过 `Unresolved / References / Execution` 等非断言章节后，对剩余词数 `>= 6` 且没有任何证据标记的行报 `missing`（漏引）。
     - 若确定性审计已检出问题，`audit_citations()`（L206-208）**直接短路返回**，节省一次语义审计调用。
  3. **阶段二：受控语义审计（`citation_audit.py:198-235`）**：校验每条模型检出的 `CitationIssue` 满足精确 6 字段、`claim_text in markdown`（必须是原文精确子串，防模型自己编错句）、`evidence_ids` 全部在已知库存内，再按 `_ISSUE_PRIORITY`（`invalid > conflict > overclaim > locator > missing`）去重。
  4. **阶段三：重放式防夹带修复（`citation_audit.py:269-341` + `workflow.py:1545-1578`）**：
     - 仅允许 `ADD_CITATION / REPLACE_CITATION / QUALIFY / DELETE` 四种操作；每步 `target` 必须在当前文本中**精确出现且唯一（`revised.count(target) == 1`）**；`ADD_CITATION` 只准追加已知 `[[EVIDENCE:...]]` 标记，不准夹带文字；
     - **核心防篡改校验（L316-318）**：把 `edits` 在原始 `markdown` 上顺序重放得到 `revised`，强制断言 `revised == payload["report_markdown"]`！哪怕模型偷偷多改了正文一个标点或私自插了一句结论，都会触发 `ValueError` 被整批拒绝，随后由 `workflow.py:1548-1569` 降级到 `_safe_citation_outcome()` 输出保守部分报告并透明披露未决项。

- **设计意图与边界**：
  - **严格分工边界（`workflow.py:1539-1542`）**：源码中已将 `can_research = False` 显式固化——研究缺口必须在写作前由 Requirement 覆盖评估补齐，引用审计只是**最终保险门**，绝不再拉起开放式补搜死循环。
  - **局限**：`QUALIFY` 操作仍允许模型改写目标句文字（前提是声明在 `edits` 且不引入非法链接/未知 ID），无法 100% 保证收窄后的措辞绝对无语义偏差；此外确定性审计中 `word_count >= 6` 对中文长句（无空格分词时 `re.findall(r"\w+", ...)` 可能把整段连贯中文算作 1 个 `\w+` token）存在检出偏松的边界（可作为面试深入剖析点）。

---

### 3.4 Vault 外增量同步、不持锁向量推理与 RRF 混合排序

- **源码位置**：
  - 数据库边界与建表：[retrieval.py](../../paperpilot/src/research/retrieval.py#L310-L432)
  - 增量同步与全哈希对账：[retrieval.py](../../paperpilot/src/research/retrieval.py#L515-L697)
  - FTS5 初筛 + 内存打分：[retrieval.py](../../paperpilot/src/research/retrieval.py#L730-L848)
  - 本地向量校验、不持锁推理与加权 RRF：[retrieval.py](../../paperpilot/src/research/retrieval.py#L851-L1076)
  - 降级与返回前 SHA-256 复核：[retrieval.py](../../paperpilot/src/research/retrieval.py#L1078-L1206)

- **核心骨架**：
```python
# paperpilot/src/research/retrieval.py:1042-1076 (精简骨架：三路 RRF 融合)
def _hybrid_rank(self, memory_id, query, terms, limit) -> tuple[MemorySearchHit, ...]:
    candidate_limit = max(50, limit * 10)
    text_hits = self._rank(memory_id, terms, candidate_limit, include_links=False) if terms else ()
    text_paths = tuple(hit.relative_path for hit in text_hits)
    semantic_paths = self._semantic_paths(memory_id, query, candidate_limit)
    seeds = tuple(dict.fromkeys((*text_paths, *semantic_paths)))
    wiki_paths = self._wiki_paths(memory_id, seeds, candidate_limit)

    scores: dict[str, float] = {}
    for weight, paths in ((2.0, text_paths), (1.0, semantic_paths), (0.5, wiki_paths)):
        for rank, path in enumerate(paths, start=1):
            scores[path] = scores.get(path, 0.0) + weight / (60 + rank)
    ...
    ranked.append(replace(note.hit, score=round(score * 1_000_000), summary=summary))
    ranked.sort(key=lambda hit: (-hit.score, hit.relative_path.casefold(), hit.relative_path))
    return tuple(ranked[:limit])

# paperpilot/src/research/retrieval.py:1142-1185 (精简骨架：失败降级 + SHA-256 二次复核)
if self.semantic_enabled and query.strip():
    try:
        results = self._hybrid_rank(memory_id, query, terms, rank_limit)
        retrieval_mode = "hybrid"
    except Exception as exc:
        retrieval_mode, fallback_reason = "fts5_fallback", type(exc).__name__
        logger.warning("Semantic retrieval unavailable (%s); using SQLite FTS5 for memory_id=%s", fallback_reason, memory_id)
        results = self._rank(memory_id, terms, rank_limit) if terms else ()
...
if results and any(not self._valid_hit(memory_id, hit) for hit in results):
    self.sync(memory_id, force_hash=True)
    # 重跑当前检索模式并再次用 _valid_hit() 过滤，拦截已被删改的陈旧命中
```

- **逐行拆解**：
  1. **派生索引与真相源隔离（`retrieval.py:328-330, 367-423`）**：强制校验 `db_path` 位于 Vault 目录之外；开启 `PRAGMA journal_mode = WAL` 与 `busy_timeout = 5000`；四张表全部以 `(vault_scope, memory_id)` 复合分区，确保**无默认跨 Memory 检索通道**；且索引随时可 `rebuild()` 纯从 Markdown 重建。
  2. **增量同步与并发改文件防撕裂（`retrieval.py:538-570`）**：常态跳过 `mtime_ns` 和 `size_bytes` 未变的文件；超过 `300s`（`_DEFAULT_RECONCILIATION_SECONDS`）或 `force_hash=True` 触发全量哈希对账；读文件时在打开句柄后立即做 `os.fstat(handle.fileno())` 与先前的 `stat` 比对，若索引中途文件被改直接抛错拒绝写入半截内容。中文切词上，`_query_terms()`（L208-218）针对汉字补充了 2-gram 滑窗切片，弥补 SQLite `unicode61` 分词器对中文无词边界的短板。
  3. **FTS5 BM25 初筛 + 内存确定性打分（`retrieval.py:730-848`）**：先用 FTS5 `bm25(memory_chunks_fts, 0, 0, 0, 0, 12, 9, 7, 2, 1, 1)` 拉取前 `max(50, limit*20)` 个候选，再按 `_text_score()`（标题 +12、路径 +9、frontmatter +7、正文 +2）稳定打分。
  4. **本地向量推理不持写锁 + 严格数值校验（`retrieval.py:851-1005`）**：
     - 向量缓存主键为 `(vault_scope, memory_id, relative_path, chunk_id, content_hash, model_id)`，内容变更或切换模型会自动失效清理。
     - `_normalized_vector()` 拦截非数字、bool、`NaN`/`Inf`、零向量并 L2 归一化；
     - **关键并发优化（L927-986）**：先把缺失分块批量送入 `provider.embed(texts)` 计算（此时**完全不持锁、不开启 SQLite 事务**），算完之后才短暂加 `self._lock` 并 `BEGIN IMMEDIATE` 写入派生缓存。
  5. **三路加权 RRF + 返回前真相源复核（`retrieval.py:1060-1206`）**：固定 `k=60`，权重 `2.0`（FTS5）/ `1.0`（语义）/ `0.5`（WikiLink 一跳出链+入链），乘 `1_000_000` 取整后以 `relative_path` 作为确定性次级排序键。任何向量异常（缺失模型、维数不匹配、`NaN`）都明确降级到 FTS5，且日志只记异常类名和 `memory_id`，**不泄露用户问题或笔记正文**。最后 `_valid_hit()` 对每条命中重算磁盘文件 SHA-256，防止并发外部编辑导致返回陈旧或越权路径。

- **设计意图与边界**：
  - **默认保守开启**：`semantic_enabled=False`、`semantic_local_files_only=True`（`S5_OPTIONAL_SEMANTIC_HYBRID_RETRIEVAL.md:L15-L41`），查询期绝不偷偷联网下载模型。
  - **规模边界**：`_semantic_paths()` 在 Python 内存遍历当前 Memory 的全部分块计算点积（精确线性扫描），适合单 Memory 数百至数千分块的个人知识库；若扩展至十万级以上文档，需要引入 HNSW / IVF 等近似最近邻（ANN）索引。

---

### 3.5 5 级网页 / 3 级学术回退链与确定性工具熔断

- **源码位置**：
  - 5 级网页回退与去重：[web_search.py](../../paperpilot/src/tools/web_search.py#L137-L143)、[web_search.py](../../paperpilot/src/tools/web_search.py#L226-L291)、[web_search.py](../../paperpilot/src/tools/web_search.py#L570-L624)
  - 3 级学术回退与 ID 适配：[arxiv_reader.py](../../paperpilot/src/tools/arxiv_reader.py#L98-L161)、[arxiv_reader.py](../../paperpilot/src/tools/arxiv_reader.py#L481-L497)
  - 确定性错误分类与脱敏：[tool_availability.py](../../paperpilot/src/research/tool_availability.py#L18-L27)、[tool_availability.py](../../paperpilot/src/research/tool_availability.py#L66-L237)
  - 熔断拦截、重试控制与整轮止损：[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3327-L3485)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3638-L3663)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3763-L3776)

- **核心骨架**：
```python
# paperpilot/src/tools/web_search.py:226-267 (精简骨架：5 级回退链)
async def execute(self, query: str, top_n: int = 3) -> dict[str, Any]:
    attempts: list[dict[str, str]] = []
    for backend in self._backend_order():  # preferred + 已配置有效 Key 的 (tavily, metaso, exa, bocha, serpapi)
        try:
            result = await self._execute_backend(backend, query, top_n)
        except Exception as exc:
            result = {"query": query, "results": [], "total": 0, "error": str(exc)}
        if result.get("results"):
            return {**result, "backends_tried": [i["backend"] for i in attempts] + [backend],
                    "fallback_used": bool(attempts), "backend_errors": attempts}
        attempts.append({"backend": backend, "error": str(result.get("error") or "no results")})
    all_failed = all(item["error"] != "no results" for item in attempts)
    return {
        "results": [], "total": 0, "source": "web_search_fallback",
        "error": f"All web search backends unavailable: {detail}" if all_failed
                 else f"No web search results found after fallback: {detail}",
        "backends_tried": [i["backend"] for i in attempts], "backend_errors": attempts,
    }

# paperpilot/src/research/agent_graph.py:3327-3341 & 3763-3776 (精简骨架：熔断短路与全工具熔断止损)
open_circuit = next((e for e in reversed(events)
                     if e.get("kind") == "tool_unavailable"
                     and e.get("tool") == tool_name and e.get("circuit_open") is True), None)
if open_circuit is not None:
    # 记 no_progress + tool_call_skipped_unavailable，直接返回错误载荷，不再发起网络请求
    continue
...
research_tool_names = set(tool_map) - {"notepad"}
circuit_tools = {str(e.get("tool") or "") for e in events
                 if e.get("kind") == "tool_unavailable" and e.get("circuit_open") is True}
if stop_reason is None and research_tool_names and research_tool_names.issubset(circuit_tools):
    stop_reason = "tool_services_unavailable"
```

- **逐行拆解**：
  1. **5 级网页与 3 级学术回退编排**：
     - `WebSearchTool._backend_order()`（`web_search.py:269-291`）保留首选后端（便于暴露主 Key 缺失），对其余后端先过滤空值或占位符（`your_*`、`*_here`、`changeme`），跳过未配置项减少无效网络探测；返回结果再经 `_deduplicate_results()` 规范化 URL（去 `www./m./wap.` 与查询参数）并剥离中文媒体标题后缀去重。
     - `ArxivReaderTool._backend_order()`（`arxiv_reader.py:156-161`）在识别到标准 arXiv ID 时自动把 `arxiv` 放第一位（`arxiv → semantic_scholar → openalex`），否则优先使用配置的默认源（`semantic_scholar`）。
     - 区分**“全源报错（`All ... backends unavailable`）”**与**“正常返回但无结果（`No ... results found`）”**——前者触发熔断，后者绝不能误杀健康搜索服务！
  2. **精细错误分类矩阵（`tool_availability.py:66-197`）**：
     - **触发 `circuit_open=True`（工具级熔断）**：`All web search backends unavailable`、`All academic metadata backends unavailable`、配额/余额耗尽（`insufficient_quota`、`quota exceeded` 等）、认证/权限失败（`invalid api key`、`unauthorized` 等）、`OpenAlex` 标识符 404 适配故障。
     - **保持 `circuit_open=False`（仅告警不熔断）**：单站 `403/forbidden`（`scope="source"`）、单站 TLS/证书错误（`scope="source"`）、`429/rate limit`（`category="service_degraded"`）。
     - **隐性降级可见化（`classify_fallback_backend_alerts`, L200-237）**：即便备用源兜底成功，也会把前序失败后端转成非熔断告警写入 `events`，避免主源悄无声息失效数周无人察觉；同时 `_sanitize_error()`（L18-27）对 `api_key`、`authorization`、`sk-*` 做正则脱敏，防密钥泄露到事件日志或前端。
  3. **重试控制与提前收敛（`agent_graph.py:3434-3460, 3763-3776`）**：
     - 非 `service_degraded` 类的可用性告警立即标记 `permanent_error = True`（欠费/403/鉴权失败绝不原地重试）；只有瞬时异常或限流才消耗 `max_retries_per_action` / `subtree_retry_budget`。
     - 当除 `notepad` 之外的所有研究工具都进入 `circuit_open=True`，自动置 `stop_reason = "tool_services_unavailable"`，阻止模型无休止空转。

- **设计意图与边界**：
  - **重要边界**：`agent_graph.py` 的熔断记录存在本轮研究的 `events` 状态里（单向 `CLOSED -> OPEN`），**没有定时自动半开（Half-Open）探活机制**；如果用户新建一次研究任务，熔断状态从头开始。对于单次几分钟的 Agent 任务这足够轻巧且避免死循环，但在多用户常驻网关中则需要进程/集群级三态熔断器。

---

### 3.6 离线评测三件套与防泄露冻结 Rubric 评分

- **源码位置**：
  - HotpotQA 精确匹配与 Token F1：[hotpotqa.py](../../paperpilot/evaluation/benchmarks/hotpotqa.py#L201-L257)
  - 规则指标、语义事实准确率与实质引用覆盖率：[rule_based.py](../../paperpilot/evaluation/metrics/rule_based.py#L48-L105)、[rule_based.py](../../paperpilot/evaluation/metrics/rule_based.py#L188-L219)
  - 长报告分段 LLM-as-Judge 与结构自修复：[judge.py](../../paperpilot/evaluation/judge.py#L41-L82)、[judge.py](../../paperpilot/evaluation/judge.py#L118-L313)
  - 综合打分：[composite.py](../../paperpilot/evaluation/metrics/composite.py#L17-L65)
  - DRBench2 防泄露守卫与冻结 Rubric 校验：[formal_support.py](../../paperpilot/experiments/drbench2/formal_support.py#L13-L120)、[continuation_score.py](../../paperpilot/experiments/drbench2/continuation_score.py#L49-L99)、[当前10题口径.md](../../paperpilot/experiments/drbench2/user-multi-holdout-20260906/当前10题口径.md#L1-L18)

- **核心骨架**：
```python
# paperpilot/experiments/drbench2/formal_support.py:93-120 (精简骨架：冻结 Rubric 严格校验与三值聚合)
DIMS = ("info_recall", "analysis", "presentation")

def validate_scores(payload, expected):
    if not isinstance(payload, dict) or set(payload) != {"results"} or not isinstance(payload["results"], list):
        raise ValueError("Invalid score schema")
    results = payload["results"]
    if len(results) != len(expected) or {r.get("rubric_item") for r in results} != set(expected):
        raise ValueError("Missing, duplicate, or mismatched rubric items")
    for r in results:
        if type(r.get("score")) is not int or r["score"] not in (-1, 0, 1):
            raise ValueError("Invalid score")
        if not isinstance(r.get("reason"), str) or not r["reason"].strip() or not isinstance(r.get("evidence"), str):
            raise ValueError("Missing reason/evidence")
        if r["score"] != 0 and not r["evidence"].strip():
            raise ValueError("Positive/blocked score requires evidence")
    by_text = {r["rubric_item"]: r for r in results}
    return [by_text[item] for item in expected]

def summarize_scores(scores):
    out, all_scores = {}, []
    for dim in DIMS:
        vals = [x["score"] for x in scores[dim]]
        out[dim] = {"count": len(vals), "pass_rate": sum(x == 1 for x in vals) / len(vals) if vals else None}
        all_scores.extend(vals)
    out["total_pass_rate"] = sum(x == 1 for x in all_scores) / len(all_scores) if all_scores else None
    out["blocked_rate"] = sum(x == -1 for x in all_scores) / len(all_scores) if all_scores else None
    return out
```

- **逐行拆解**：
  1. **多层次评测矩阵**：
     - **短答案多跳问答（`hotpotqa.py:201-257`）**：对中英文统一规范化（英文按词、中文按单字切分），计算 `exact_match`、基于多重集交集 `Counter(pred) & Counter(gold)` 的 `f1_score` 与 `pass_at_k`。
     - **离线夹具回归（`memory_wiki.py:1-160`）**：零网络成本验证跨 Memory 隔离、伪造引用剥离与写冲突拒绝。
     - **长报告规则 + Judge 双轨评估（`rule_based.py` + `judge.py` + `composite.py`）**：
       - `material_claim_citation_coverage()` 排除 frontmatter/References/Unresolved 章节，只统计实质断言行的引用覆盖率；
       - `LLMJudge.score_single()` 面对超过 `22,000` 字符的长报告，不会粗暴截断，而是按 `500` 字符重叠切块，先逐块抽取 5 维结构化观察再汇总打分；若输出 JSON 不合规，触发**最多 1 次结构修复调用**（`REPAIR_CHUNK_OBSERVATION_JSON` / 评分修复），仍失败则显式返回 `error` 而非静默填 0 分。
  2. **DeepResearch Bench II 独立适配层的“防污染 + 防静默失真”工程规范（`drbench2/`）**：
     - **防答案泄露（`SourceGuard`, `formal_support.py:13-75`）**：匹配被禁止的参考文章 URL、arXiv ID、DOI、标题以及 `deepresearchbench2` 字样；不仅过滤工具入参与返回结果，还 Hook `aiohttp.ClientSession._request` 逐跳检查 301/302/303/307/308 重定向链（最多 6 跳），防止通过短链跳转到原题答案页。同时文档坦诚声明：对未知镜像或服务端内部代理抓取无法提供绝对保障。
     - **冻结协议与严格计分（`continuation_score.py:13-99` + `formal_support.py:93-120`）**：校验报告 SHA-256、Rubric SHA-256 与评分协议锁文件一致；按每批 `12` 项切分（官方默认 50 项），每批持久化尝试记录，最多 `batch_attempts_max`（2 次）尝试且不静默重置预算；`validate_scores()` 强制检查 `score in (-1, 0, 1)`，且非 0 分（通过或违规引用被禁止源）必须给出非空 `evidence` 支撑片段；`0` 与 `-1` 均保留在分母中计算 `pass_rate`。

- **公开评测口径（必须严守，严禁改写为个人实测）**：
  - 依据 [drbench2/README.md](../../paperpilot/experiments/drbench2/README.md#L3-L26) 与 [当前10题口径.md](../../paperpilot/experiments/drbench2/user-multi-holdout-20260906/当前10题口径.md#L3-L18)：项目公开主汇报口径为 DeepResearch Bench II **10 题子集**（题号 12、16、11、49、69、72、57、54、87、86），使用项目配置的 **DeepSeek Judge**（非官方 Gemini Judge）与每批 12 项评分，按 **75% 信息召回 / 17% 分析 / 8% 呈现** 加权得到 **42.70%**（逐题宏平均 43.82%，Rubric 微平均 267/620 = 43.06%，三维逐题宏平均分别为 38.05% / 43.85% / 83.89%）。**该结果仅为项目公开开发子集试评口径，不是官方 132 题榜单成绩，也不构成个人实测数据。**

---

## 4. 关联底层原理与组件从 0 讲起

这一节把源码背后的通用计算机/AI 工程底层原理讲透，方便你直接衔接大厂面试八股追问。

### 4.1 上下文膨胀、注意力稀释与 KV Prefix Cache

1. **为什么窗口没满也要压缩？**
   - **成本非线性累积**：Multi-Agent 是多轮自回归循环，第 $t$ 轮请求都会把前 $t-1$ 轮全部历史重新 Prefill 一遍；若每轮新增 $c$ 个 Token，跑 $N$ 轮的累计输入 Token 是 $O(N^2 \cdot c)$。
   - **Lost in the Middle（中间遗忘效应）**：Transformer 自注意力在超长噪声上下文（尤其夹杂大量 HTML 片段与重复搜索结果）中，模型对位于上下文中间位置的关键事实检索准确率会明显下降，且更容易被无关片段干扰产生错误归因。
2. **KV Prefix Cache（前缀缓存）原理与压缩取舍**：
   - LLM 推理服务端会对**从第 0 个 Token 开始逐字节完全一致的公共前缀**缓存其 Attention Key/Value 矩阵，命中缓存可大幅降低首字延迟（TTFT）和输入计费（通常享大幅折扣）。
   - **一旦修改了前缀中的任意一个字符，修改点之后的所有缓存都会失效并重新计算 Prefill**。
   - **对应 PaperPilot 的工程权衡**：`collapse_verified_working_context()` 始终固定 `copied[:2]`（System Prompt + Task Prompt）不动，保障最头部指令前缀稳定；但在触发 L2（修改早期 `tool` 消息删除 `preview`）或 L3（折叠 `copied[2:end]`）的**当轮**，会主动牺牲一次后段 Prefix Cache 命中，以换取后续多轮输入体积的大幅缩减。工程上常见优化思路是**批量滞后触发**（不是每增 100 字节就改写历史，而是像 L3 一样设 `max_chars = 32000` 阈值，攒够收益再触发一次折叠）。

### 4.2 幻觉根因与多层工程防线

LLM 幻觉并非单一 Bug，而是统计语言模型“按概率续写”的固有属性（预训练知识陈旧、长上下文证据错配、迎合指令硬答）。工程上**不能指望单靠 Prompt 彻底消除幻觉**，而是建设纵深防线：
- **输入层净化**：`claim_hygiene.py` 过滤网页噪音，并用抽取式算法避免“模型总结模型”导致的信息失真放大；
- **证据强绑定**：所有事实只能引用系统颁发的确定性 ID（`[[EVIDENCE:evidence-...]]`），禁止模型自由拼写 URL；
- **确定性前置门禁**：用正则与集合运算低成本拦截结构违规（未知 ID、残缺 locator、搜索 snippet 冒充全文、漏引）；
- **受控语义复核 + 重放式编辑约束**：让模型输出结构化 diff（`edits`）并由代码校验重放一致性，把生成模型的自由度压缩到最小受控集合内。

### 4.3 BM25 / SQLite FTS5 vs 稠密向量检索

| 维度 | BM25 / SQLite FTS5（词法倒排索引） | 稠密向量检索（Dense Embedding + Cosine） |
| :--- | :--- | :--- |
| **底层数据结构** | 倒排索引（Term → Posting List 含文档 ID、词频 TF、位置），SQLite FTS5 基于 B-Tree 存段并支持增量合并 | 神经网络将文本映射到固定维度浮点空间 $\mathbb{R}^d$（如 MiniLM 为 384 维），通过点积/余弦相似度度量语义距离 |
| **核心打分公式** | $\text{BM25}(q,d) = \sum_{t \in q} \text{IDF}(t) \cdot \frac{f(t,d)\cdot(k_1+1)}{f(t,d) + k_1\cdot(1 - b + b\cdot\frac{\|d\|}{\text{avgdl}})}$（TF 饱和防刷词、IDF 压低常见词、长度归一化防长文占优） | 向量 L2 归一化后，余弦相似度退化为内积：$\cos(\mathbf{u}, \mathbf{v}) = \mathbf{u} \cdot \mathbf{v} \in [-1, 1]$ |
| **擅长场景** | 精确专有名词、报错码、论文编号（如 `1706.03762`）、变量名、缩写匹配 | 跨语言同义表达（如搜中文“上下文压缩”命中英文 `context compaction`）、语义改写 |
| **短板与风险** | 词汇鸿沟（同义不同词搜不到）；默认 `unicode61` 对中文无分词（PaperPilot 用 2-gram `terms` 列缓解） | 对精确编号/罕见缩写迟钝；需加载模型推理耗 CPU/内存；可能出现模型缺失或数值异常 |
| **工程互补关系** | 高确定性基线、低资源占用、永不因模型缺失宕机 | 语义增强层，在 PaperPilot 中按需开启、失败自动回退至 FTS5 |

> **SQLite FTS5 小细节**：FTS5 内置 `bm25()` 返回值是**负数**（越负表示相关性越高），因此 `retrieval.py:807` 的 SQL 直接写 `ORDER BY rank`（升序）即可拿到最相关候选。

### 4.4 RRF（Reciprocal Rank Fusion）融合公式与免归一化原因

当系统同时拥有 FTS5、向量余弦、WikiLink 图邻居三路召回时，直接加权求和原始分数会遭遇严重工程难题：**FTS5/BM25 分数无界（可能是 0 到几十）、余弦相似度在 `[-1, 1]`、图邻居只有“是否相邻”的离散跳数**。若做 Min-Max 归一化，不仅对单次查询中的离群极值极度敏感，还会因候选集截断导致分数尺度漂移。

**RRF（倒数排名融合）**直接抛弃原始分值，只利用各路召回的**名次（Rank，从 1 开始）**：

$$\text{RRF}(d) = \sum_{i \in \{\text{FTS5}, \text{Semantic}, \text{WikiLink}\}} \frac{w_i}{k + \text{rank}_i(d)}$$

- **PaperPilot 源码参数（`retrieval.py:1061-1063`）**：平滑常数固定 $k = 60$，三路权重 $w = (2.0, 1.0, 0.5)$。
- **为什么取 $k=60$？** 这是 Cormack 等人（SIGIR 2009）原论文的经验稳健值：如果 $k$ 太小（如 $k=1$），第 1 名与第 2 名的得分差高达 $0.5 - 0.33 = 0.17$，单路异常尖刺会彻底压倒多路共识；$k=60$ 使头部差距更平缓，同时给**多路共同命中的文档**显著加成。
- **为什么权重给 FTS5 最高（`2.0`）？** `S5` 文档明确指出：在知识库检索中，精确关键词与标题命中必须保持高优先级，语义（`1.0`）负责补召回同义词，一跳 WikiLink（`0.5`）负责把强关联上下文笔记拉进视野而不喧宾夺主。

### 4.5 熔断器状态机：PaperPilot 单向快断 vs 工业级三态熔断

1. **工业级三态熔断器（Circuit Breaker，如 Resilience4j / Sentinel / Hystrix）**：
   - **Closed（闭合）**：正常放行请求，滑动窗口统计最近 $N$ 次或 $T$ 秒内的失败率 / 慢调用率；超阈值跳变到 `Open`。
   - **Open（断开）**：快速失败（Fail-Fast），拒绝所有流量直接走降级逻辑，保护下游雪崩并避免调用方线程池耗尽；经过冷却期（Wait Duration）后进入 `Half-Open`。
   - **Half-Open（半开）**：仅放行少量探活请求（如 3~5 个）；全部成功则切回 `Closed`，任一失败则重新退回 `Open`。
2. **与 PaperPilot 源码的对照**：
   - PaperPilot 面向**单次耗时数分钟的研究 Run**，主要故障是欠费、API Key 错误、适配器 404 或所有配置搜索源不可用——这类故障在几分钟内几乎不可能自愈。因此 `tool_availability.py` + `agent_graph.py` 采用**确定性语义分类 + 单次 Run 内单向 `CLOSED -> OPEN`**，避免等待多次失败才触发的窗口延迟，也避免半开探活继续浪费宝贵的 Token/时间预算。
   - **工程演进建议**：如果把 PaperPilot 的搜索工具层抽离为**多租户共享搜索微服务**，则必须引入**按后端维度的三态熔断器**（例如 Tavily 限流/5xx 熔断 60 秒后自动半开恢复，而不是依赖人工重启或新 Run 重置）。

### 4.6 RAG 与 Agent 离线评测指标体系

下面严格区分**通用标准定义**与**PaperPilot 源码已落地实现**：

1. **检索层标准指标（理论原理；注：当前仓库未内置独立检索离线评测脚本，可作为针对 `MarkdownMemoryIndex` 的扩展评测方向）**：
   - **Precision@K（前 K 准确率）**：$\text{P@K} = \frac{|\text{TopK 命中} \cap \text{相关文档集}|}{K}$，衡量给到 LLM 的上下文有多“干净”（防噪音）。
   - **Recall@K（前 K 召回率）**：$\text{R@K} = \frac{|\text{TopK 命中} \cap \text{相关文档集}|}{|\text{相关文档集}|}$，衡量关键证据有没有漏检（RAG 阶段通常优先拉高 Recall@K，再靠重排压精）。
   - **MRR（Mean Reciprocal Rank）**：关注第一个正确答案排在第几位（$\frac{1}{|Q|}\sum \frac{1}{\text{rank}_i}$），适合单答案检索。
   - **NDCG@K**：支持多级相关性打分并对靠后位置做对数折损（$\frac{1}{\log_2(i+1)}$），最适合评估 RRF 融合排序质量。
2. **问答与研究报告指标（PaperPilot 源码已落地）**：
   - **Exact Match（EM）& Token-level F1（`hotpotqa.py:216-240`）**：标准抽取式多跳问答指标，F1 是预测词袋与标准答案词袋的 Precision 与 Recall 调和平均。
   - **规则/语义事实指标（`rule_based.py`）**：轻量、零/低成本、可跑 CI，包含实质断言引用覆盖率、启发式幻觉特征率和 Embedding 语义事实覆盖率。
   - **LLM-as-Judge（`judge.py` & `drbench2/continuation_score.py`）**：适合开放式长报告的主观质量与细粒度 Rubric 评测。
   - **LLM-as-Judge 的典型偏置与工程治理**：
     - *位置偏置（Position Bias）* & *长度偏置（Verbosity Bias）*：Judge 往往偏爱排在前面或更长更华丽的回答；成对对比应交换 A/B 位置取平均。
     - *自我偏置（Self-Enhancement Bias）*：同家族模型给自己打分偏高，因此 `drbench2/README.md` 明确提示用项目 DeepSeek Judge 评出的 42.70% 不能等同于官方 Gemini Judge 榜单。
     - *截断失真与格式漂移*：PaperPilot 通过 `22,000` 字滑窗分块评审（`judge.py:41-53`）、单次 JSON 修复、以及 DRBench2 的 Rubric 原文逐字校验与强制 `evidence` 支撑字段（`formal_support.py:93-109`）来压制评分噪声。

---

## 5. 设计取舍与故障推演矩阵

### 核心设计取舍速览
- **无损性 > 激进压缩**：L1 落盘失败宁可保留全文；L3 遇到未消费工具消息立即停止向前折叠；语义备忘录漏掉 1 个 ID 整份抛弃回退确定性折叠。
- **确定性基线 > 概率增强**：引用审计先跑规则层再跑语义层；混合检索默认关语义、失败退回 FTS5；引用修复校验 `edits` 逐条重放与原文严格相等。
- **透明度 > 假装成功**：备用搜索成功仍记录前序后端降级告警；引用修复失败退回部分报告并显式披露未决项；Judge 批次超重试上限直接报错而不填 0 分。

### 5 大真实故障推演矩阵（L4 验收必备）

| 故障时点 | 用户可见结果 | 持久化状态 | 恢复 / 重试动作 | 残留风险与边界 |
| :--- | :--- | :--- | :--- | :--- |
| **1. L1 工具输出落盘失败（磁盘满/写后字节校验不一致）** | 当前研究不中断，模型继续基于完整工具文本推理 | 未生成有效 artifact 文件（或单写者事务回滚）；`events` 记录 `tool_artifact_offload_failed` | `agent_graph.py:3731-3742` 捕获异常直接保留 `full_tool_result`；后续 L3 扫描到此未落盘 tool 消息会自动停止折叠保护原文 | 若连续多次落盘失败，上下文体积快速膨胀，可能更早撞到 `subtree_token_budget` 上限触发提前收敛 |
| **2. L3 语义备忘录 LLM 超时或漏掉 1 个必填 `evidence_id`** | 用户无感知，研究流继续推进 | `compression_manifests` 仍记录确定性折叠 manifest；`events` 记 `working_context_consolidated(semantic_memo=False)` | `validate_semantic_memo()` 抛 `ContextCompactionError`，`agent_graph.py:2118-2133` 立即回退至 `deterministic_consolidation`（仅保留结构化 `state_projection`） | 丢失部分跨源推理的定性叙述与被拒源理由，但核心 ID、证据覆盖状态与 artifact 指针均通过确定性投影完整保留 |
| **3. `repair_citations` 修复时夹带未声明修改或引入未知 ID** | 最终报告变为保守部分报告，附带未决/披露说明（`ResearchStatus.PARTIAL`） | Checkpointer 与 Vault 持久化的是经 `_safe_citation_outcome` 清理后的报告，不存篡改版 | `citation_audit.py:316-318` 断言 `revised == payload["report_markdown"]` 失败抛错；`workflow.py:1548-1569` 捕获后回退生成安全部分报告 | 报告完整度下降（剔除未通过校验的断言），换取不输出伪造引用与私改结论的安全下限 |
| **4. 语义检索模型缺失 / 产出 `NaN` 向量 / 查询期间外部修改了 Markdown** | 照常返回当前 Memory 的检索结果，不中断问答或研究 | FTS5 主索引不受损；向量推理异常不污染 `memory_embedding_chunks`（事务未提交或回滚）；日志仅记异常类型与 `memory_id` | 向量异常直接走 `fts5_fallback`；若 `_valid_hit()` 发现磁盘 SHA-256 失配，`search()` 触发 `sync(force_hash=True)` 并重排过滤 | 降级期间失去跨语言同义语义召回；若外部编辑在重排二次复核窗口内持续高频发生，受影响文件会被直接过滤掉而不返回旧快照 |
| **5. 首选 Tavily 欠费（配额耗尽）或所有外部研究工具均触发熔断** | 单后端欠费时备用源静默兜底但展示降级告警；若全部搜索源不可用则研究提前结束并提示用户检查密钥/额度 | `events` 记录脱敏后的 `tool_unavailable`（`circuit_open=True`）；`stop_reason` 记为 `tool_services_unavailable` | 单后端失败在 `WebSearchTool.execute()` 内切下一级；全后端不可用后同工具在当前 Run 内直接跳过（`tool_call_skipped_unavailable`），全工具熔断立即收尾 | 同 Run 内没有自动 Half-Open 探活，若用户在研究中途充值恢复额度，需发起新 Run 才会重新尝试该工具 |

---

## 6. 面试表达指南

### 6.1 60 秒口述稿（串联 PP-4 + PP-5）

> “在 PaperPilot 里，除了递归调度和持久化，我重点分析并梳理了长程 Agent 生产落地的三套稳态机制。  
> 第一是**三层上下文压缩与引用审计**：大体积工具输出先经单写者落盘并做读回字节校验，上下文里只留回执和 1200 字预览，支持 `file_reader` 按 ID 沙箱回读；再通过 L2 确定性裁剪剥离已消费预览、L3 超 32k 字符折叠旧前缀，并强制语义备忘录保留全部必填 ID，校验失败就回退确定性状态投影。报告出口则用卫生过滤清洗网页碎片，按‘确定性规则短路 → 语义审计 → 逐条重放 edits 校验原文一致’的方式把关引用，防模型修复时偷偷改正文。  
> 第二是**本地混合检索与外网容错**：在 Vault 外维护可重建的 SQLite FTS5，结合可选本地多语言 Embedding 和一跳 WikiLink 做固定 `k=60`、权重 `2.0/1.0/0.5` 的 RRF 融合；推理阶段不持 SQLite 写锁，向量异常明确降级到 FTS5，返回前二次校验磁盘 SHA-256。外部检索则有 5 级网页和 3 级学术自动回退，叠加确定性错误分类与单次运行熔断，遇到欠费或全后端不可用快速止损。  
> 第三是**离线评测**：除了 HotpotQA 的 EM/F1 和长报告分段 LLM-as-Judge，项目还在 DeepResearch Bench II 上做了带防泄露守卫和冻结 Rubric 的 10 题子集试评，公开口径按 75%/17%/8% 加权为 42.70%。”

### 6.2 简历一句话参考（按真实个人贡献改写）

- **PP-4 参考**：梳理并设计三层研究上下文治理（L1 工具输出原子落盘+按 ID 回读、L2 确定性裁剪、L3 无损 ID 契约折叠）与双阶段引用审计（确定性规则前置拦截 + 重放式修复校验），在控制长程 Token 增长的同时抑制引用失真。
- **PP-5 参考**：维护 Vault 外 SQLite FTS5 派生索引，融合全文、可选本地向量（不持写锁推理）与一跳 WikiLink 执行加权 RRF 排序，支持向量异常自动降级与 SHA-256 复核；构建 5 级网页 / 3 级学术搜索回退与工具级熔断，并接入 HotpotQA 与 DeepResearch Bench II 子集离线评测。

> [!CAUTION]
> **绝不能踩的 5 条过度承诺与口径红线**：
> 1. **严禁宣称“彻底杜绝幻觉”或“100% 准确引用”**：只能说“在确定性结构层面拦截未知 ID、裸 URL 与搜索片段误引，并通过语义审计与重放式修复显著降低幻觉与私改风险”。
> 2. **严禁把单次 Run 单向熔断吹成“完整三态自适应熔断框架”**：主动说明源码当前在 `events` 里实现的是 `CLOSED -> OPEN` 单向快断，并能立刻讲出演进为多租户网关时如何加 `Half-Open` 探活与滑动窗口。
> 3. **严禁把内存点积向量扫描说成“高并发向量数据库 ANN 检索”**：明确它是单 Memory 个人知识库下的 SQLite 派生缓存 + 内存精确内积，说明规模扩大后如何切 HNSW / `sqlite-vec`。
> 4. **严禁将 DeepResearch Bench II 的 `42.70%` 写成“个人实测”或“官方榜单 SOTA”**：必须严格声明这是项目公开口径的 **10 题子集 + DeepSeek Judge** 试评结果（75%/17%/8% 加权），不可替代 132 题官方 Gemini Judge 榜单。
> 5. **严禁编造仓内不存在的 Precision@K / Recall@K 实验数字**：如面试官追问检索指标，诚实说明仓内落地了 HotpotQA EM/F1 与 DRBench2 Rubric 召回率，再自信讲清给 `MarkdownMemoryIndex` 补建 Precision@K / Recall@K / NDCG@K 离线评测集的方法。

---

## 7. 分层验收自测题

### L2：源码定位与分支解释（5 题，先自己打开源码定位再核对）

1. 在 `agent_graph.py` 中，如果 `persist_tool_artifact()` 抛异常，工具返回内容会被截断丢弃还是完整保留？精确定位行号并解释原因。
2. `collapse_verified_working_context()` 遍历 `copied[2:end]` 时，如果中间夹了一条 `status == "offloaded"`（尚未被评估消费，不是 `offloaded_consumed`）的 `tool` 消息，函数会怎么处理？
3. 在 `citation_audit.py` 的 `audit_citations()` 中，如果 `deterministic_citation_issues()` 已经发现 1 条裸 URL，还会继续调用 LLM 做语义审计吗？
4. `retrieval.py` 中，调用 `provider.embed()` 计算缺失分块向量时，是否持有 SQLite 写事务或 `self._lock`？为什么这么设计？
5. 在 `tool_availability.py` 中，HTTP `429 Too Many Requests`、`403 Forbidden` 和 `insufficient_quota` 三种错误分别会把 `circuit_open` 设为 `True` 还是 `False`？

<details>
<summary>参考答案要点（L2）</summary>

1. **完整保留**：见 [agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3731-L3742)，捕获异常后令 `tool_message_content = full_tool_result` 并记录 `tool_artifact_offload_failed`，遵循“无损性优先于上下文体积”。
2. **收缩折叠终点 `end` 提前止步**：见 [context_compaction.py](../../paperpilot/src/research/context_compaction.py#L124-L135)，`_verified_artifact_payload()` 仅认 `status == "offloaded_consumed"`；遇到未消费的 `tool` 消息时把 `end` 收缩到该消息（或其前置 `assistant` 消息）之前，不折叠未经验证的原始工具输出。
3. **不会**：见 [citation_audit.py](../../paperpilot/src/research/citation_audit.py#L206-L208)，确定性审计非空时直接 `return CitationAuditOutcome(status="issues", issues=deterministic)` 短路，节省语义审计模型调用。
4. **都不持有**：见 [retrieval.py](../../paperpilot/src/research/retrieval.py#L927-L986)，在 `with self._lock:` 外部批量执行 `provider.embed()`，算完之后才重新加锁并开启短暂 `BEGIN IMMEDIATE` 事务写入 `memory_embedding_chunks`，防止慢推理长时间阻塞 SQLite 写锁。
5. `429` → `circuit_open=False`（`service_degraded`，可按预算重试）；`403` → `circuit_open=False`（`source_blocked`，单站点屏蔽不影响整个工具）；`insufficient_quota` → `circuit_open=True`（`service_unavailable`，配额耗尽立即工具级熔断）。见 [tool_availability.py](../../paperpilot/src/research/tool_availability.py#L102-L195)。

</details>

---

### L3：三组三层连环追问（脱稿口述通关）

#### 追问组 A（上下文压缩与 Prefix Cache）
- **第 1 层**：为什么 L1 已经把大输出落盘了，还需要 L2 和 L3？三层分别在什么时机触发？
- **第 2 层**：L3 生成 `semantic_memo` 时，怎么防止摘要模型偷偷丢掉关键的 `evidence_id` 或编造新结论？校验不通过怎么处理？
- **第 3 层**：从 LLM 推理侧 **KV Prefix Cache** 的角度看，L2 修改历史 `tool` 消息和 L3 替换 `copied[2:end]` 会带来什么副作用？为什么 PaperPilot 仍然接受这个代价，还能怎么优化？

#### 追问组 B（混合检索与一致性）
- **第 1 层**：为什么 SQLite FTS5 + 本地向量 + WikiLink 融合选用 RRF 而不是把三路得分线性加权相加？`k=60` 和权重 `2.0 / 1.0 / 0.5` 的工程含义是什么？
- **第 2 层**：如果检索期间用户直接在 Obsidian 里删改了某篇 Markdown 笔记，`MarkdownMemoryIndex.search()` 怎么保证不把已失效或篡改的文件当合法引用返回？
- **第 3 层**：如果某条笔记被修改后但 `mtime` 精度相同且文件字节数巧合没变，常态 `sync()` 会漏检吗？系统靠哪两道防线兜底？

#### 追问组 C（引用审计与评测口径）
- **第 1 层**：`repair_citations()` 为什么要求模型同时输出 `edits` 和 `report_markdown`，而不是直接让模型吐出一整篇改好的 Markdown？
- **第 2 层**：DeepResearch Bench II 评测里，`SourceGuard` 为什么要 Hook `aiohttp.ClientSession._request` 拦截重定向，只过滤搜索结果列表不够吗？
- **第 3 层**：面试官问你“你们 DRBench2 考了 42.70%，是不是比 XX 榜单高？HotpotQA 和 Precision@K 表现怎么样？”，你怎么严谨回应才既专业又不踩坑？

<details>
<summary>参考答案要点（L3）</summary>

- **追问组 A**：
  1. L1 在单次工具返回后立即执行，防单条巨型输出撑爆；L2 在每轮推理前执行，把**已评估消费**的 1200 字 preview 和过期控制投影清掉；L3 在累计仍超 `32,000` 字符时触发，把早期多轮对话折叠为单个 `RESEARCH_CONTEXT_COLLAPSE` manifest。
  2. `validate_semantic_memo()` 强制校验 JSON、`summary <= 8000` 以及 `required_requirement_ids / required_evidence_ids / required_artifact_ids` 全量逐字包含（`issubset`）；任何校验失败或超时立刻回退纯确定性 `deterministic_consolidation`。
  3. 修改历史消息会令修改点之后的 KV Prefix Cache 在当轮失效（需重算 Prefill），但固定 `copied[:2]` 守住了最前段系统提示缓存；用 1 次重算换后续多轮更短上下文的总 Token 下降。优化方向：把 L2 裁剪改为仅在接近阈值时与 L3 批量联动，减少中途小改写导致的缓存抖动。
- **追问组 B**：
  1. 三路原始分数量纲完全不同（BM25/内存分为无界正数、余弦在 `[-1,1]`、图邻居是离散跳数），直接归一化易受离群值扭曲；RRF 只用排名倒数免归一化，`k=60` 平滑头部尖刺鼓励多路共识，`2.0/1.0/0.5` 确保精确词法优先、语义补召回、双链补上下文。
  2. 返回前逐条调用 `_valid_hit()` 重读真实文件并比对 SHA-256；若任一失效，触发 `sync(memory_id, force_hash=True)` 重同步并重排，最后再过一遍 `_valid_hit()` 过滤。
  3. 常态增量同步按 `mtime_ns + size_bytes` 跳过确实可能漏检同秒同字节覆写；靠两道防线兜底：① 每 `300s` 周期性全量 SHA-256 对账（`reconciliation_seconds`）；② 命中返回前的实时磁盘 SHA-256 复核（`_valid_hit`）。
- **追问组 C**：
  1. 防止模型在“修引用”名义下悄悄改写核心结论、删减限定条件或夹带未知链接；代码逐条重放 `edits`（且每条 `target` 必须唯一匹配）并强制 `revised == payload["report_markdown"]`，任何未声明改动都会整批拒绝并回退安全报告。
  2. 不够，因为搜索结果里可能是一个短链或中转页，表面 URL 不命中黑名单，但发出 HTTP 请求后会 301/302 跳转到被禁止的原始参考答案页；逐跳拦截最多 6 次重定向才能封住该缺口（仍需声明无法防未知镜像）。
  3. 明确声明 `42.70%` 是项目公开 10 题子集 + DeepSeek Judge（每批 12 项、75%/17%/8% 加权）的试评口径，**不是官方 132 题 Gemini Judge 榜单，也不是个人实测**，不能直接跨口径对比排行榜；坦承仓内已落地 HotpotQA EM/F1 与 DRBench2 Rubric，尚未单独产出 Precision@K 榜单，同时讲出如何构建标注查询集跑 `Precision@K / Recall@K / NDCG@K`。

</details>

---

### L4：故障与架构演进推演（2 题）

1. **[故障推演与改造]**：假设 PaperPilot 的中文研究报告在某次测试中，模型在正文里写了一句 40 个汉字的无引用硬结论（中间没有任何空格或英文标点），结果发现 `deterministic_citation_issues()`（[citation_audit.py](../../paperpilot/src/research/citation_audit.py#L162-L166)）竟然放过了它！请定位源码中那行正则为什么会失效，推演它的影响链路，并给出修复方案与副作用权衡。
2. **[架构演进]**：当前 `retrieval.py` 把本地向量存在 SQLite 表中并在 Python 内存逐行计算点积；同时 `agent_graph.py` 的熔断状态仅存活在单次研究的 `events` 中。如果业务要演进为**支撑 10 万篇文档、每秒 50 QPS 的多用户在线检索与多智能体研究服务**，请分别给出检索层与搜索熔断层的架构升级方案，并写明引入的新代价（一致性延迟、内存开销、冷启动/脑裂风险等）。

<details>
<summary>参考答案要点（L4）</summary>

1. **源码 Bug 定位与修复权衡**：
   - **根因**：`citation_audit.py:164` 用 `word_count = len(re.findall(r"\w+", plain, flags=re.UNICODE))` 并判断 `word_count >= 6`。在 Python Unicode 正则里，连续汉字全部属于 `\w`，如果一句 40 字的中文结论中间没有空格、标点或数字分隔，`re.findall(r"\w+", ...)` 只会匹配出 **1 个超长 token**（`word_count == 1 < 6`），导致漏报 `missing`！
   - **影响链路**：确定性审计漏检后，会落入下一层的语义审计（多花一次 LLM 调用且存在语义审计漏检风险）；若同时配置了 `semantic=False` 或语义审计不可用降级到 `passed_deterministic`，该无引用中文断言会直接放行到最终报告。
   - **修复与权衡**：借鉴 `hotpotqa.py:213` 的做法，将英文按词、中文按字（或按有效字符长度阈值，如中文字符数 `>= 12` 或中英文混合计数 `>= 6`）统计；代价是可能把极短的中文小标题或过渡句误判为漏引，需要配合排除短过渡语规则或把误报控制在 `medium` 级别由语义阶段甄别。
2. **高并发多用户架构演进**：
   - **检索层演进**：SQLite FTS5 + 内存线性点积在 10 万文档 / 50 QPS 下会遭遇单机写锁竞争与全量扫描 CPU 打满。演进为 **Elasticsearch / OpenSearch（倒排 BM25）+ 专用向量库或支持 HNSW 的引擎（Qdrant / Milvus / pgvector）**，通过消息队列或增量索引管道异步同步文档变更，并在服务层做加权 RRF 融合；**新代价**：引入最终一致性同步延迟（需保留按 `doc_id + version/hash` 回查校验机制，类似 EchoFrame 的 ES 回查）、HNSW 内存占用大且存在近似召回损失、运维复杂度大幅上升。
   - **搜索熔断层演进**：将工具级熔断下沉到共享检索网关，按 `(backend_name)` 维护**三态熔断器（Closed / Open / Half-Open）** + 滑动窗口失败率 + 令牌桶限流，区分全局故障（欠费/服务宕机全网关共享熔断态，用 Redis 同步或本地快速收敛）与租户级故障（单用户自带 Key 失效仅隔离该租户）；**新代价**：分布式共享熔断态若强依赖 Redis 会引入额外依赖点，通常采用“单机本地熔断 + 异步指标汇总/配置下发”折中，接受节点间数秒级状态不一致。

</details>
