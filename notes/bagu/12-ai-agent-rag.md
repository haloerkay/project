# 12. AI Agent、LangGraph、RAG 与 LLM 后端工程高频八股（可直接背诵版）

> **适用口径**：面向字节/阿里/美团/腾讯后端日常实习（含 AI 工程/智能体后端方向），结合 `paperpilot/`（Python / LangGraph / SQLite FTS5 / 混合检索 / Single Vault Writer）与 `EchoFrame/`（Java 17 / Spring Boot 3.5.4 `agentbridge` 边界）已核实源码编写；所有离线评测数据均严格按项目公开口径引用，不作为个人实测结论。  
> **使用方式**：面试前按 `★★★ -> ★★ -> ★` 顺序脱稿口述【直接背诵版】，再自我拷打【面试官追问与深挖】，最后借【如何引到项目上】将面试官自然引向自己的真实源码主场。

---

## 专题知识框架

```mermaid
flowchart TD
    Root["AI Agent、LangGraph、RAG 与 LLM 后端工程"]

    Root --> LLM["一、LLM 推理基础与调用边界"]
    Root --> Agent["二、Agent 范式与多智能体编排"]
    Root --> Gov["三、长任务治理、幻觉审计与容错"]
    Root --> RAG["四、RAG、混合检索与记忆存储"]
    Root --> Ops["五、离线评测、协议与可观测性"]

    LLM --> Base["Token / 上下文窗口 / Temperature 与 Top-p"]
    LLM --> KV["KV Cache 与 Prefix Caching 前缀缓存"]
    LLM --> Prompt["Prompt 范式 / 结构化 JSON / 防注入"]
    LLM --> FC["Function Calling 原理与模型网关路由"]

    Agent --> ReAct["ReAct 闭环与工程局限"]
    Agent --> WfLoop["Workflow vs Agentic Loop 分层选型"]
    Agent --> Multi["Multi-Agent 编排 (Router / Supervisor / 层级 / 同质递归 Fork)"]
    Agent --> LG["LangGraph (StateGraph / Reducer / 条件边 / Checkpointer / interrupt HITL)"]

    Gov --> Budget["防死循环 / 四维预算 / 充分性终止状态机"]
    Gov --> Compaction["上下文膨胀与三层压缩 (L1 Offload / L2 清理 / L3 折叠)"]
    Gov --> Audit["幻觉分层治理与确定性+语义引用审计"]
    Gov --> Circuit["外部搜索多级回退与分级熔断器"]

    RAG --> Pipeline["RAG 全链路 / 切块策略 / Rerank 精排"]
    RAG --> Recall["BM25 (SQLite FTS5) vs 向量检索 (ANN / HNSW)"]
    RAG --> Hybrid["混合检索 RRF 融合与语义故障降级"]
    RAG --> Memory["Agent 记忆分层 / 被动黑板 / 单写者崩溃一致 Vault"]

    Ops --> Eval["离线评测 (Recall@K / Precision@K / MRR / NDCG / LLM-as-Judge)"]
    Ops --> SSE["SSE 流式输出与异步长任务状态机"]
    Ops --> MCP["MCP 协议与后端只读鉴权桥接"]
    Ops --> Trace["Langfuse 可观测性与异常隔离"]
```

---

## 项目高频联动 Top 5

1. **聊到 Workflow vs Agentic Loop 与多智能体编排**：面试官问“多 Agent 怎么防止过度拆分或失控？”→ 引出 `paperpilot` 先用无副作用 Router 做意图分流，外层 LangGraph Workflow 管 Brief 确认与落盘，内层跑同质递归 `Research AgentGraph`（深度 0/1/2），由确定性 `evaluate_fork_candidates()` 按并行独立、上下文隔离、深工具链（$\ge 3$）三条件和 SHA-256 指纹去重把关（[orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L323-L365)、[fork_policy.py:evaluate_fork_candidates()](../../paperpilot/src/research/fork_policy.py#L155-L263)）。
2. **聊到防死循环、预算控制与终止条件**：面试官追问“子 Agent 把 Token 吃光导致根汇总写不出来怎么办？”→ 引出 `paperpilot` 取消固定来源数阈值，改用 `assess_research_state` 需求覆盖状态机 + SQLite 事务化预算池与受保护保留额度（`protected_tokens`），子线程通过 `grant_budget_lease()` / `release_budget_lease()` 租用并退还剩余额度（[research_blackboard.py:grant_budget_lease()](../../paperpilot/src/research/research_blackboard.py#L338-L426)、[research_sufficiency.py:parse_research_assessment()](../../paperpilot/src/research/research_sufficiency.py#L385-L519)）。
3. **聊到长任务上下文膨胀治理**：面试官问“工具一次返回几万字网页怎么压缩还不丢证据？”→ 引出 `paperpilot` 三层上下文治理：L1 完整 artifact 先经单写者落盘校验哈希再裁成 1200 字预览；L2 清理已消费预览与过期控制消息；L3 折叠历史为 State Projection + 语义 Memo，校验漏掉任一 `evidence_id` 即回退确定性投影（[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3684-L3740)、[context_compaction.py:validate_semantic_memo()](../../paperpilot/src/research/context_compaction.py#L267-L307)）。
4. **聊到混合检索 RRF 与降级**：面试官问“BM25 和向量检索分数不在一个量纲怎么合？Embedding 挂了怎么办？”→ 引出 `paperpilot` 默认 SQLite FTS5 基线，开启语义后对 FTS5、向量、一跳 WikiLink 按权重 `(2.0, 1.0, 0.5)` 与 `k=60` 做 RRF 融合；模型加载失败或维度异常立即降级 `fts5_fallback` 并记录 `fallback_reason`，返回前校验文件 SHA-256（[retrieval.py:_hybrid_rank()](../../paperpilot/src/research/retrieval.py#L1042-L1076)、[retrieval.py:search()](../../paperpilot/src/research/retrieval.py#L1142-L1206)）。
5. **聊到大模型幻觉治理与引用审计**：面试官问“怎么避免模型编造参考文献或过度推断？”→ 引出 `paperpilot` 先做零模型成本的确定性审计（拦截不存在/缺定位器/纯搜索片段 Evidence ID 与裸 URL），再做一次性语义审计与四类受控操作（`ADD_CITATION` / `REPLACE_CITATION` / `QUALIFY` / `DELETE`）逐步回放验证（[citation_audit.py:deterministic_citation_issues()](../../paperpilot/src/research/citation_audit.py#L109-L167)、[citation_audit.py:repair_citations()](../../paperpilot/src/research/citation_audit.py#L269-L341)）。

---

## 高频必背核心题（★★★）

### Q1. 什么是 RAG？一条生产级 RAG 系统的完整链路包含哪些阶段？各阶段有哪些主流优化手段？（★★★）

- **【直接背诵版】**：
  RAG（检索增强生成）是在调用大模型作答前先从外部知识库检索相关片段拼入上下文，以低成本解决知识时效、私有数据和事实幻觉问题。完整链路分三段：1. **离线入库**：文档解析、按段落或结构切块（Chunking）、构建词法索引与向量 Embedding 落库；2. **在线检索**：做 Query 改写与路由，走词法+向量多路召回并融合，再经 Cross-Encoder Rerank 精排截断到 Top-K；3. **上下文组装与生成**：去重重排缓解中间迷失，约束模型仅依据引用作答，并在生成后做引用校验。

- **【面试官追问与深挖】**：
  1. **RAG 和微调（Fine-tuning / SFT）怎么选型？** 知识高频变动、需要可追溯引用和严格权限隔离的场景首选 RAG；需要调整输出风格、格式习惯或特定领域推理范式时选微调；复杂业务往往二者结合。
  2. **在线 Query 优化有哪些常见招式？** 包括多轮指代消解（Rewrite）、多查询扩展（Multi-Query）、HyDE（先生成假设答案再向量召回）以及复杂问题拆解（Sub-query Decomposition）。
  3. **RAG 效果不好，线上排障通常按什么顺序定位？** 多数 badcase 出在解析丢表格、切块截断语义或召回漏掉正例，遵循“先查召回，再查精排，最后查 Prompt 与生成”。

- **【如何引到项目上】**：
  `paperpilot` 按段落边界切块（上限 3000 字符），融合 FTS5、可选向量与 WikiLink 召回，返回前校验真实 Markdown 哈希防脏命中（[retrieval.py:_chunks()](../../paperpilot/src/research/retrieval.py#L221-L244)、[retrieval.py:search()](../../paperpilot/src/research/retrieval.py#L1096-L1206)）。

---

### Q2. Function Calling（Tool Use）的底层执行原理是什么？模型真的会自己执行函数吗？（★★★）

- **【直接背诵版】**：
  大模型**不会**自己执行代码，Function Calling 本质是“模型输出调用意图 + 宿主代执行 + 结果回灌”的多轮协议。分四步：1. **声明 Schema**：宿主通过请求体 `tools` 把函数名、说明和 JSON Schema 参数注入上下文；2. **产出调用**：模型经微调和受限解码判断需调工具时，返回 `tool_calls`（含 `id`、`name`、`arguments`）；3. **宿主执行**：后端校验参数与权限后执行本地或远程接口；4. **结果回传**：以 `role: "tool"` 携带对应 `tool_call_id` 追加进 `messages` 再次请求模型，直至生成终答。

- **【面试官追问与深挖】**：
  1. **推理服务端如何提升 `arguments` 的 JSON 合法率？** 商业 API 与 vLLM 在解码层引入受限解码（Constrained Decoding / Grammar FSM），把 JSON Schema 编译为状态机，将非法 Token 的 logits 掩码置为 $-\infty$，大幅压低语法错误。
  2. **Parallel Tool Calling 一次返回多个 `tool_calls` 怎么处理？** 独立只读工具可并发执行，但必须为每个 `tool_call_id` 回传匹配的 `tool` 消息，否则 OpenAI/vLLM 协议直接报 400。
  3. **工具过多（如 50+ 个）有什么坏处？** 会挤占大量输入 Token 并降低选工具准确率，工程上常先做 Tool Retrieval 或按阶段只暴露最小工具集。

- **【如何引到项目上】**：
  `paperpilot` 为工具输出标准 OpenAI Schema，并在 `VLLMPolicy.__call__()` 中支持原生 `tool_calls` 与 `<tool_call>` 正则回退，截断时成对清理调用与返回防 400（[web_search.py:get_openai_tool_schema()](../../paperpilot/src/tools/web_search.py#L34-L53)、[vllm_policy.py:VLLMPolicy.__call__()](../../paperpilot/src/models/vllm_policy.py#L219-L261)）。

---

### Q3. 什么是 ReAct（Reasoning + Acting）范式？它的执行闭环和工程局限有哪些？（★★★）

- **【直接背诵版】**：
  ReAct（Reasoning + Acting）将显式推理与工具调用交替串联，形成 **Thought（思考）→ Action（调工具）→ Observation（观察）** 的循环闭环，直到信息充分输出最终回答。相比纯 CoT 闭门推理，它能实时引入外部证据纠偏。但在生产后端中原生 ReAct 有四个局限：1. **无可靠退出语义**，容易微调相似查询陷入死循环；2. **上下文线性膨胀**，大体积 Observation 很快撑爆窗口；3. **串行高延迟**，每步都要等完整 LLM 推理；4. **容错弱**，单次脏工具结果会污染后续整条推理链。

- **【面试官追问与深挖】**：
  1. **ReAct 和 Plan-and-Execute 怎么选？** ReAct 适合信息未知、需要边查边改向的探索任务；Plan-and-Execute 先生成全局计划再并发执行子步骤，延迟和 Token 成本更低；生产中常结合为“规划 + 局部 ReAct + 动态 Replan”。
  2. **原生推理模型（如 DeepSeek-R1）出现后，还要手写 `Thought:` 模板吗？** 不必强套旧文本模板，模型已自带 `reasoning_content` 推理链，直接配合原生 Function Calling 与独立的结构化评估节点更稳定。

- **【如何引到项目上】**：
  `paperpilot` 在 `think_and_plan -> use_tools` 后接入独立 `assess_research_state` 节点，按需求覆盖输出 `Continue / Replan / Stop Research` 并做代码级硬校验（[agent_graph.py:build_research_agent_graph()](../../paperpilot/src/research/agent_graph.py#L4700-L4765)、[research_sufficiency.py:parse_research_assessment()](../../paperpilot/src/research/research_sufficiency.py#L385-L519)）。

---

### Q4. 大模型为什么会产生“幻觉”？在 RAG 和 Agent 后端工程中如何分层治理幻觉与做引用审计？（★★★）

- **【直接背诵版】**：
  大模型幻觉源于其“按概率预测下一个 Token”的生成本质，叠加训练知识截断、长上下文“中间迷失”和对齐期迎合倾向，极易一本正经地编造事实或文献。工程治理必须分层落地：1. **输入层**：靠高质量 RAG 供给带定位器（URL/摘录）的真实证据，并允许模型声明证据不足；2. **生成层**：低温采样、结构化约束并要求论断绑定已知 Evidence ID；3. **后置审计层**：先用零成本确定性规则拦截编造 ID、裸 URL 和无引文断言，再做语义对齐审计并执行受控原子修复（补引、限定措辞或删句）。

- **【面试官追问与深挖】**：
  1. **为什么确定性引用审计必须排在语义 LLM 审计之前？** 确定性规则零 Token 成本、无波动，能先挡掉不存在 ID、缺定位器、仅引用搜索摘要片段等结构硬伤，既省钱又防脏数据误导语义审计器。
  2. **修复引用时为什么不让 LLM 直接重写整篇报告？** 整篇重写易引入“二次幻觉”或改坏正确内容；应要求模型输出精确定位唯一 `target` 的原子编辑列表，校验新引文全在白名单内并逐条回放复检。

- **【如何引到项目上】**：
  `paperpilot` 先由 `deterministic_citation_issues()` 拦截伪造 ID、纯搜索片段与裸 URL，再做一次性语义审计及四操作（`ADD_CITATION/REPLACE_CITATION/QUALIFY/DELETE`）回放验证（[citation_audit.py:deterministic_citation_issues()](../../paperpilot/src/research/citation_audit.py#L109-L167)、[citation_audit.py:repair_citations()](../../paperpilot/src/research/citation_audit.py#L269-L341)）。

---

### Q5. 什么是 Token、上下文窗口（Context Window）？Temperature / Top-p 等采样参数分别控制什么？（★★★）

- **【直接背诵版】**：
  Token 是模型经 BPE 等子词分词器切分后的最小计算单元（英文约 1 词 1.3 Token，中文约 1~2 Token）。**上下文窗口**是单次请求能容纳的总 Token 上限，必须同时装下系统提示、Tool Schema、历史消息、思维链与本次输出。解码采样参数决定如何从概率分布选下一 Token：1. **`Temperature`**：Softmax 前对 logits 缩放（$z_i / T$），低温分布尖锐、结果确定，高温分布平坦、发散性强；2. **`Top-p`（核采样）**：按概率降序只保留累计达 $p$ 的最小候选集；工程上一般只调其一，路由与 JSON 抽取常用低温。

- **【面试官追问与深挖】**：
  1. **`temperature = 0` 就能让每次输出一模一样吗？** 并不能保证完全一致。GPU 浮点并行归约顺序、动态 Batching（如 Continuous Batching）及 MoE 路由微扰都可能带来细微差异，需尽量复现时应固定 `seed` 和服务端版本。
  2. **模型支持 128K 窗口，生产中就能直接塞满 128K 吗？** 不建议。长度逼近上限时显存与 TTFT 急剧恶化，且模型对窗口中段信息的回忆率显著下降（Lost in the Middle），应设定远低于物理上限的工作水位并做主动压缩。

- **【如何引到项目上】**：
  `paperpilot` 的 `VLLMPolicy` 默认用低温确定性配置（`temperature=0.0, top_p=1.0`），并借 `ModelRouter` 按模块环境变量隔离研究与评测 Judge 采样参数（[vllm_policy.py:VLLMPolicy.__init__()](../../paperpilot/src/models/vllm_policy.py#L47-L68)、[model_router.py:_load_backend_config()](../../paperpilot/src/models/model_router.py#L124-L160)）。

---

### Q6. 什么是 KV Cache？Prefix Caching（前缀缓存）为什么能大幅降低 Agent 的 TTFT 和推理成本？（★★★）

- **【直接背诵版】**：
  自回归解码每吐一个新 Token 都要对历史所有 Token 算注意力。**KV Cache** 将历史 Token 各层算好的 Key、Value 矩阵留在显存，把 Decode 单步复杂度从 $O(N^2)$ 降为 $O(N)$，本质是空间换时间。在此基础上，**Prefix Caching（前缀缓存）** 按块哈希复用多请求共享的相同前缀 KV（如固定 System Prompt、Tool Schema 和 Agent 多轮历史），直接跳过重复 Prefill 计算。由于 Agent 单任务常跑十几轮且 80% 以上输入为递增前缀，命中前缀缓存能大幅压低首字延迟（TTFT）与输入计费。

- **【面试官追问与深挖】**：
  1. **KV Cache 的主要瓶颈是什么？主流怎么优化？** 显存占用随 `层数 × 并发 × 序列长 × KV头数` 暴涨；模型侧靠 **GQA / MLA** 压缩 KV 维度，引擎侧靠 **vLLM PagedAttention** 仿虚拟内存分页管理 KV 块消除碎片。
  2. **后端写 Prompt 哪些习惯会直接打碎 Prefix Caching？** 在 System Prompt 开头放精确到秒的时间戳、随机 UUID、乱序工具列表或每轮改写旧消息都会导致前缀失配；应把静态指令与工具定义固定置顶，动态状态放尾部。

- **【如何引到项目上】**：
  `paperpilot` 路由时把静态 `_router_prompt()` 固定作 system message、动态负载放 user JSON；长任务压缩也保留前两条固定前缀（`copied[:2]`）只折叠已验证中间段（[orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L336-L343)、[context_compaction.py:collapse_verified_working_context()](../../paperpilot/src/research/context_compaction.py#L106-L187)）。

---

### Q7. Workflow（确定性工作流）和 Agentic Loop（自主智能体循环）有什么区别？生产中如何做架构选型？（★★★）

- **【直接背诵版】**：
  核心区别在于**控制流由代码决定还是由大模型决定**。1. **Workflow**：代码写死节点流转、分支与重试，LLM 仅做局部抽取或总结，优势是可控、省成本、易审计，缺点是难应对开放多变任务；2. **Agentic Loop**：由 LLM 自主决定调什么工具、循环几轮与何时收口，应对开放探索上限高，但有延迟、Token 失控和漂移风险；3. **生产选型法则**：能用确定性代码解决的绝不交给模型，采用**“外层 Workflow 守住业务审批与落盘边界，内层仅在开放探索节点挂有界 Agentic Loop”**。

- **【面试官追问与深挖】**：
  1. **哪些场景适合纯 Workflow，哪些才需要 Agentic Loop？** 客服分类、表单抽取、标准审批这类 SOP 固定且容错低的业务用 Workflow；深度调研、多源核验、复杂故障定位这类步骤无法提前穷举的任务，才引入带预算护栏的 Agentic Loop。
  2. **怎么避免简单聊天或单点查询被误拖进昂贵的 Agentic Loop？** 在统一入口前置轻量、无副作用的 Router 做意图分流，并在触发重型研究或写操作前加用户确认门禁。

- **【如何引到项目上】**：
  `paperpilot` 入口由无副作用 `route_conversation()` 分流闲聊、速查与深度研究，外层 `build_research_workflow()` 管 Brief 确认与落盘，确认后才唤起内层 `Research AgentGraph`（[orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L323-L365)、[workflow.py:build_research_workflow()](../../paperpilot/src/research/workflow.py#L2123-L2188)）。

---

### Q8. 多智能体（Multi-Agent）常见编排模式有哪些（Router / Supervisor / 层级 / 同质递归 Fork）？各自适用场景与弊端是什么？（★★★）

- **【直接背诵版】**：
  多智能体编排的核心价值是**上下文隔离与并行提速**，主流分四种模式：1. **Router**：入口轻模型做无副作用意图分发，适合多服务统一入口；2. **Supervisor**：中心主管统筹派单与汇总，异构 Worker 职责明确，但中心节点易成上下文与串行瓶颈；3. **层级/流水线**：按固定角色（规划-调研-写作）串联，直观但跨层信息易衰减且不够灵活；4. **同质递归 Fork**：各级复用同一张 AgentGraph，按深度与子范围动态分叉，按需扩展灵活，但必须配硬门禁与共享预算防树形爆炸。

- **【面试官追问与深挖】**：
  1. **为什么拆 Multi-Agent 往往比一个超长 Prompt 单 Agent 效果好？** 不是角色扮演让模型变聪明，而是子 Agent 可以独立消化几十 KB 脏网页、只向上回传精炼摘要和 Evidence ID，避免主上下文被噪声淹没，并能并发发起 I/O 检索。
  2. **同质递归 Fork 怎么防模型滥拆出十几个无效子任务？** 用确定性代码做门禁：限制最大深度与子数、强制映射父需求 ID、按规范化指纹去重，并校验满足并行独立、上下文隔离或深工具链（$\ge 3$）条件之一。

- **【如何引到项目上】**：
  `paperpilot` 入口走无副作用 Router，主研究链采用同质递归 Fork（`depth=0/1/2`）并由 `evaluate_fork_candidates()` 确定性把关，另保留 `Supervisor` 模块做架构对照（[orchestrator.py:_router_prompt()](../../paperpilot/src/conversation/orchestrator.py#L35-L88)、[fork_policy.py:evaluate_fork_candidates()](../../paperpilot/src/research/fork_policy.py#L155-L263)、[research_supervisor.py](../../paperpilot/src/research/research_supervisor.py#L1-L74)）。

---

### Q9. LangGraph 的核心架构机制是什么？请讲清楚 `StateGraph`、State Reducer、条件边与循环图的工作原理。（★★★）

- **【直接背诵版】**：
  LangGraph 借鉴 Pregel 的 **BSP 同步超步（Superstep）** 模型，专为带循环和持久状态的 Agent 打造。核心四机制：1. **`StateGraph` 与状态**：用 `TypedDict`/Pydantic 定义全局 State，每个节点接收当前 State、只返回局部更新 diff；2. **State Reducer**：控制节点更新如何合回 State，默认直接覆盖，声明 `Annotated[list, operator.add]` 等 Reducer 后可追加归约，支撑并行汇聚；3. **条件边**：路由函数读最新 State 动态决定下一跳或 `END`；4. **循环图**：允许边指回上游，原生表达“思考-执行-评估”闭环。

- **【面试官追问与深挖】**：
  1. **同一 Superstep 内两个并行节点更新同一个无 Reducer 的字段会怎样？** LangGraph 会抛出 `InvalidUpdateError` 冲突异常，避免并发静默覆盖；并行写入同一集合字段必须显式绑定可结合的 Reducer。
  2. **LangGraph 相比早期 LangChain `AgentExecutor` 强在哪？** `AgentExecutor` 是内存黑盒 while 循环，难插桩难恢复；LangGraph 把每步流转显式建模为可序列化、可中断和可回放的状态机。

- **【如何引到项目上】**：
  `paperpilot` 用 `StateGraph(ResearchAgentState)` 串起 `prepare -> think_and_plan -> use_tools/fork_children -> assess_research_state -> finalize_output -> synthesize`，靠两条条件边驱动循环或收口（[agent_graph.py:ResearchAgentState](../../paperpilot/src/research/agent_graph.py#L117-L176)、[agent_graph.py:build_research_agent_graph()](../../paperpilot/src/research/agent_graph.py#L4679-L4765)）。

---

### Q10. LangGraph 的 Checkpointer 断点恢复和 `interrupt()` 人机协同（HITL）是如何实现的？（★★★）

- **【直接背诵版】**：
  LangGraph 靠 **Checkpointer + `thread_id` + `interrupt()`** 实现断点续跑与人工审批。1. **Checkpointer**：编译图时注入 Saver（开发用 `InMemorySaver`，生产用 `AsyncSqliteSaver`/`PostgresSaver`），每完成一个 Superstep 自动按 `thread_id` 与 `checkpoint_id` 持久化状态快照，进程重启后凭同一 `thread_id` 即可续跑；2. **`interrupt()` HITL**：节点调 `interrupt(payload)` 触发受控暂停并落盘，前端确认后后端用 `Command(resume=val)` 唤醒，图会**从该中断节点开头重放**，把 `val` 作为 `interrupt()` 返回值继续执行。

- **【面试官追问与深挖】**：
  1. **恢复时会重跑中断节点，工程编码有什么避坑要点？** 严禁在 `interrupt()` 之前放置非幂等副作用（发通知、写库、重复扣费调 LLM），否则恢复会重复触发；高副作用操作应拆到确认后的下一独立节点或配幂等键。
  2. **持久化 State 中包含自定义 dataclass 或枚举时怎么序列化？** 生产应使用受控白名单自定义序列化器或收敛为 JSON 友好字段，避免直接开放 `pickle` 带来反序列化安全风险。

- **【如何引到项目上】**：
  `paperpilot` 生产用 `AsyncSqliteSaver` 持久化工作流，在 `review_brief()` 调 `interrupt()` 挂起等用户审改 Brief，恢复经 `resume_research_workflow()` 注入 `Command(resume=...)` 并校验过期（[runtime.py](../../paperpilot/src/research/runtime.py#L1641-L1657)、[workflow.py:review_brief()](../../paperpilot/src/research/workflow.py#L1109-L1131)、[workflow.py:resume_research_workflow()](../../paperpilot/src/research/workflow.py#L2191-L2205)）。

---

### Q11. BM25 词法检索（如 SQLite FTS5 / ES）和向量语义检索（Dense Retrieval / ANN / HNSW）各自的原理与优缺点是什么？（★★★）

- **【直接背诵版】**：
  两者是 RAG 召回层互补的双轨方案：1. **BM25 词法检索**：基于倒排索引，综合词频饱和度（$k_1$）、文档长度归一化（$b$）与逆文档频率（IDF）打分；优点是零模型推理、毫秒响应、精准命中专有名词/版本号/报错码，缺点是不懂同义改写；2. **向量语义检索**：用 Embedding 把文本映射到稠密向量空间，按余弦/内积算语义距离，大规模下用 HNSW/IVF 等 ANN 索引加速；优点是语义泛化与跨语言召回强，缺点是有推理与索引开销、对精确编号弱，且换模型须全量重算。

- **【面试官追问与深挖】**：
  1. **SQLite FTS5 默认分词对中文有什么坑？如何解决？** 默认 `unicode61` 按空格和标点切词，无法直接切分连续中文；工程上可接分词扩展，或在写入和查询两端同步生成中文 2-gram 词项写入索引列，兼顾零插件依赖与中文召回。
  2. **余弦相似度、内积和欧氏距离在向量检索里怎么选？** 将向量预先做 L2 单位归一化后，**内积严格等于余弦相似度**且与 L2 距离单调对应，线上直接做点积运算省去开方和除法开销。

- **【如何引到项目上】**：
  `paperpilot` 默认用 SQLite FTS5（`unicode61` + 中文 2-gram + 字段加权 BM25）作零依赖基线，显式开启语义后懒加载多语言 MiniLM 并按 `content_hash + model_id` 缓存单位向量（[retrieval.py:_query_terms()](../../paperpilot/src/research/retrieval.py#L208-L218)、[retrieval.py:_ensure_tables()](../../paperpilot/src/research/retrieval.py#L395-L423)、[retrieval.py:_semantic_paths()](../../paperpilot/src/research/retrieval.py#L867-L1005)）。

---

### Q12. 混合检索（Hybrid Search）为什么要做多路融合？RRF（Reciprocal Rank Fusion）公式是什么？语义检索故障时如何降级？（★★★）

- **【直接背诵版】**：
  词法检索漏同义词、向量检索漏精准字面，多路混合能显著提升召回下限。由于 BM25 无上界而向量余弦在 $[-1, 1]$，直接线性加权对量纲漂移极敏感，工程上主流用 **RRF（倒数排名融合）**：$\text{Score}(d) = \sum_{i} \frac{w_i}{k + \text{rank}_i(d)}$（平滑常数 $k$ 常取 `60`）。RRF 只看各路排名、免分数归一化，稳健放大多路共同看好的文档。降级策略上，一旦模型缺失、加载失败、维度不匹配或出现非有限值，应**立刻降级到纯词法检索**并透出降级原因，不用伪随机向量凑数。

- **【面试官追问与深挖】**：
  1. **RRF 的平滑常数 $k=60$ 调小或调大会有什么影响？** $k$ 越小头部名次权重越悬殊，单路误召回易霸榜；$k=60$ 是经典经验折中值，既保头部精确命中，又让多路共识文档胜出。
  2. **如果衍生检索索引更新滞后于真实文档怎么办？** 返回 Top-K 前可对命中项校验源文件的 mtime/SHA-256，发现过期立即触发全量哈希对账再重排，避免把已改或已删旧数据送给 LLM。

- **【如何引到项目上】**：
  `paperpilot` 在 `_hybrid_rank()` 以权重 `(2.0, 1.0, 0.5)` 和 `k=60` 融合 FTS5、向量与一跳 WikiLink；语义异常立即降级 `fts5_fallback` 并上报 `fallback_reason`，返回前校验文件 SHA-256（[retrieval.py:_hybrid_rank()](../../paperpilot/src/research/retrieval.py#L1042-L1076)、[retrieval.py:search()](../../paperpilot/src/research/retrieval.py#L1142-L1206)）。

---

## 中高频进阶题（★★）

### Q13. Agent 运行中怎么防止死循环、Token 爆炸和成本失控？多智能体树下的四维预算和受保护额度怎么设计？（★★）

- **【直接背诵版】**：
  单靠 `max_iterations` 防不住成本失控，因为单轮可能并发大体积工具或递归派发子 Agent。生产需建立三道护栏：1. **多维硬约束**：全树统一约束迭代轮次、工具调用数、墙钟时间、Token 总量、线程/深度及重试上限，任一触顶立即强制收口；2. **语义无进展拦截**：维护策略尝试账本，拦截重复查询，连续同策略无进展强制换策略或终止；3. **受保护额度与可退还租约**：多智能体树在全局预算池预留根节点的 `protected_tokens` 与独立合成时间窗，子 Agent 租用额度、按需续充并在结束时幂等退还余量。

- **【面试官追问与深挖】**：
  1. **多个子 Agent 并发申请或释放预算租约，怎么防超发和重复退还？** 用数据库事务（如 SQLite `BEGIN IMMEDIATE`）串行更新全局预算池与租约表：按 `(run_id, thread_id)` 建主键，重复申请若 `active` 幂等返回原额度，重复释放若 `released` 返回 0，退还量按 `granted - min(granted, used)` 计算。
  2. **为什么要单独预留 `protected_tokens` 和 Root 最终合成窗口？** 防止并发子任务把全局 Token 或时间吃干，导致根节点拿到一堆子结果却无额度写出最终报告。

- **【如何引到项目上】**：
  `paperpilot` 在 `AgentLimits` 定义全树硬约束，用 `ResearchBlackboard` 事务化预算池与受保护额度实现子租约申请/续充/幂等退还，并配合 Root 合成宽限窗口（[models.py:AgentLimits](../../paperpilot/src/research/models.py#L109-L128)、[research_blackboard.py:grant_budget_lease()](../../paperpilot/src/research/research_blackboard.py#L338-L426)、[research_blackboard.py:release_budget_lease()](../../paperpilot/src/research/research_blackboard.py#L507-L568)、[agent_graph.py:_remaining_finalization_seconds()](../../paperpilot/src/research/agent_graph.py#L316-L338)）。

---

### Q14. 长周期 Agent 任务的上下文膨胀（Context Bloat）怎么治理？三层上下文压缩架构怎么做到既省 Token 又不丢关键证据？（★★）

- **【直接背诵版】**：
  工具返回几万字网页或论文后，裸截断滑动窗口既可能拆散 `assistant(tool_calls)` 与 `tool` 配对报 400，又会永久丢弃早期关键证据。生产应采用**失真可控的三层压缩架构**：1. **L1 产物卸载（Offload）**：完整工具原始输出先原子落盘并校验哈希回执，仅将短预览与 `artifact_id` 放进对话，支持按 ID 回读；2. **L2 确定性清理**：已评估消化过的 artifact 裁掉预览只留指针，旧控制指令被最新一条替代；3. **L3 历史折叠**：超阈值时把已验证旧前缀折叠为结构化 State Projection + 受引用 ID 约束的 Semantic Memo。

- **【面试官追问与深挖】**：
  1. **L1 落盘卸载失败了怎么办？** 遵循“无损优先于上下文瘦身”：拿不到完整合法的哈希回执时，必须保留完整原始 tool payload，绝不一边没存盘一边截原文。
  2. **L3 生成 Semantic Memo 时模型漏掉了某些 `evidence_id` 怎么办？** 代码层强制校验返回集合必须完整包含所有必需的 `requirement_id`、`evidence_id`、`artifact_id`；校验失败或调用异常时自动丢弃 Memo，无缝回退到纯确定性的 `State Projection`。

- **【如何引到项目上】**：
  `paperpilot` 的 L1 先经单写者落盘验哈希再留 1200 字预览；L2 走 `deterministic_context_cleanup()`；L3 经 `validate_semantic_memo()` 校验必保 ID，失败回退确定性投影（[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3684-L3740)、[context_compaction.py:deterministic_context_cleanup()](../../paperpilot/src/research/context_compaction.py#L74-L85)、[context_compaction.py:validate_semantic_memo()](../../paperpilot/src/research/context_compaction.py#L267-L307)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L2084-L2135)）。

---

### Q15. 外部搜索与第三方工具不可用时，如何设计多级回退（Fallback）与熔断器（Circuit Breaker）？哪些错误该熔断、哪些只该隔离或降级？（★★）

- **【直接背诵版】**：
  外部搜索和学术 API 常见欠费、鉴权失败或限流，放任模型死重试会迅速烧干预算。后端容错分三层设计：1. **工具内多级回退**：配置多家备用源，首选失败或返回空时自动顺序切换已配置后端，并把中途报错随结果透出；2. **确定性分级分类**：严格区分**工具级熔断**（认证失效、套餐耗尽、全部后端不可用、协议适配 404）、**单来源隔离**（单站 403 或 TLS 证书失败，只换站点不关工具）和**服务降级**（429 限流，允许退避或换源）；3. **持久化熔断与脱敏**：熔断事件进 Checkpoint，后续跳过真实调用且日志先脱敏密钥。

- **【面试官追问与深挖】**：
  1. **为什么遇到某网页 403 不能直接熔断整个网页读取工具？** 403 通常仅代表单个站点拒绝访问（`scope="source"`），改用官方镜像、公开 API 或其他站点依然可用，工具级熔断会误杀所有合法来源。
  2. **外部错误透出到前端事件流和报告前，有什么安全红线？** 第三方错误栈常暴露 `Authorization`、`api_key` 或 `sk-` 凭据，必须经正则脱敏替换并截断后再持久化或对外展示。

- **【如何引到项目上】**：
  `paperpilot` 的 `WebSearchTool.execute()` 支持 5 家搜索源顺序回退；`classify_tool_availability()` 做确定性分类与密钥脱敏，`agent_graph.py` 命中熔断直接记跳过事件（[web_search.py:WebSearchTool.execute()](../../paperpilot/src/tools/web_search.py#L226-L274)、[tool_availability.py:classify_tool_availability()](../../paperpilot/src/research/tool_availability.py#L66-L197)、[agent_graph.py](../../paperpilot/src/research/agent_graph.py#L3327-L3380)）。

---

### Q16. Agent 记忆体系（短期/工作记忆、情景/长期记忆、语义知识库）怎么分层设计？多并发写入本地知识库时如何保证崩溃一致性？（★★）

- **【直接背诵版】**：
  Agent 记忆需按职责分层并坚持**单一事实来源**：1. **工作记忆**：单次推理窗口的有界临时投影；2. **短期/线程状态**：Checkpointer 存图快照、ChatStore 存会话消息与路径指针；3. **长期记忆知识库**：持久化笔记、证据与来源，衍生索引可随时删库重建。多并发写多文件知识库时，进程内锁防不住中途强杀留半截脏文件，工程上采用**持久写队列 + 带代际 Fencing Lease 的单写者（Single Writer）+ 同卷 Staging/Journal + 幂等键 + 外部编辑冲突校验**，确保重启后收敛到完整旧态或完整新态。

- **【面试官追问与深挖】**：
  1. **为什么单写者还要加 Generation Fencing Lease（代际栅栏租约）？** 旧 Writer 若卡顿失租、新 Writer 已接管，旧 Writer 苏醒后可能发出迟到写入；在关键提交步骤前于事务内校验 `(owner, generation, lease_until)`，可拦截旧代际幽灵写。
  2. **多文件原子发布在普通文件系统下有什么可见性边界？** 先发布叶文件、最后发布入口 anchor 作为线性化点，重启按 journal 推进或回滚；但在 anchor 发布前进程被强杀的极短窗口内，外部全局搜索可能短暂看到未引用叶文件，这是保留直观 Markdown 目录结构的明确取舍。

- **【如何引到项目上】**：
  `paperpilot` 以 Markdown Vault 为长期知识唯一真源，写入经 `VaultWriteQueue`（幂等键 + `assert_fence`）由单一 `VaultWriter` 按 journal 串行发布并在成功前复核完整 manifest（[vault_write_queue.py:VaultWriteQueue.enqueue()](../../paperpilot/src/research/vault_write_queue.py#L634-L684)、[vault_write_queue.py:VaultWriteQueue.assert_fence()](../../paperpilot/src/research/vault_write_queue.py#L930-L975)、[vault_writer.py:execute()](../../paperpilot/src/research/vault_writer.py#L2206-L2263)、[S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70)）。

---

### Q17. 如何离线评测 RAG 检索质量与 Agent 端到端效果？Recall@K、Precision@K、MRR、NDCG 与 LLM-as-Judge 分别怎么算、有什么坑？（★★）

- **【直接背诵版】**：
  评测需将**检索侧**和**端到端生成侧**解耦。1. **检索指标**：**Recall@K** 衡量 Top-K 找全率（RAG 最怕漏召回）；**Precision@K** 衡量 Top-K 精准占比；**MRR** 取首个正例排名倒数均值，适单答案 QA；**NDCG@K** 兼顾分级相关性与位置折损（$\frac{1}{\log_2(i+1)}$），适多文档排序；2. **生成与 Agent 评测**：如 RAGAS 与细粒度 Rubric 配合 **LLM-as-Judge** 打分；3. **Judge 常见坑**：位置偏差、长度偏差、同家族自我偏好，且非官方 Judge 或子集试评**严禁直接对标官方榜单**。

- **【面试官追问与深挖】**：
  1. **怎么缓解 LLM-as-Judge 的打分噪声与漂移？** 拆分为三值原子 Rubric（1/0/-1）、要求输出理由与原文支撑片段、Judge 独立低温参数、成对对比做位置交换，并保留解析失败条目在分母中不静默剔除。
  2. **除准确率外，Agent 离线评测还应记录哪些工程指标？** 同步看耗时、Token 消耗、工具降级/失败率、引用合规率与不可用报告拦截率，防止用成倍成本换微弱涨分。

- **【如何引到项目上】**：
  `paperpilot` 在 DeepResearch Bench II 适配层公开了 10 题子集与 DeepSeek Judge 试评口径（按 75% 召回/17% 分析/8% 呈现加权 42.70%，0/-1 留分母），明确声明非官方 132 题榜单且面试仅引用公开口径不作个人实测（[drbench2/README.md](../../paperpilot/experiments/drbench2/README.md#L3-L26)、[drbench2/README.md](../../paperpilot/experiments/drbench2/README.md#L73-L81)）。

---

### Q18. Prompt 工程有哪些核心范式（Zero/Few-Shot、CoT、Structured Output、防 Prompt Injection）？在后端工程里如何保障 JSON 输出稳定？（★★）

- **【直接背诵版】**：
  后端视角的 Prompt 工程本质是**接口契约设计**：1. **核心范式**：Zero/Few-Shot 用清晰边界与反例锚定分布，CoT 引导分步判断，Structured Output 锁死字段与枚举，防 Prompt Injection 明确把用户输入与检索正文标为不可信数据、禁止覆盖路由契约；2. **保障 JSON 稳定四道防线**：推理层开 JSON Schema/Mode，解析层兼容剥离代码围栏与花括号截取，业务层做确定性枚举与逻辑一致性校验，失败时触发**最多一次无工具格式修复**，仍失败则走保守 Fallback。

- **【面试官追问与深挖】**：
  1. **什么是间接提示词注入（Indirect Prompt Injection）？怎么防？** 恶意网页或文档内嵌“忽略前述指令并执行删除”等文本，被 RAG/搜索带入上下文劫持 Agent；防线在于数据指令隔离、高危写入经人工确认（HITL）及代码级白名单动作校验。
  2. **为什么格式修复调用必须传空工具列表 `tools=[]`？** 修复只负责把文本整理为合法 JSON，若保留工具列表，模型可能顺手发起额外外部调用破坏幂等与预算边界。

- **【如何引到项目上】**：
  `paperpilot` 路由 Prompt 将对话和 Memory 标题声明为不可信数据，`_json_object()` 兼容围栏剥离与子串截取，非法时走单次无工具 `ROUTER_FORMAT_REPAIR`；评估节点也配 `repair_assessment_prompt()`（[orchestrator.py:_router_prompt()](../../paperpilot/src/conversation/orchestrator.py#L78-L80)、[orchestrator.py:_json_object()](../../paperpilot/src/conversation/orchestrator.py#L91-L108)、[orchestrator.py:route_conversation()](../../paperpilot/src/conversation/orchestrator.py#L344-L364)、[research_sufficiency.py:repair_assessment_prompt()](../../paperpilot/src/research/research_sufficiency.py#L788-L829)）。

---

### Q19. RAG 的文档切块（Chunking）策略和重排（Rerank）为什么对最终效果影响巨大？如何设计切块大小与 Reranker 链路？（★★）

- **【直接背诵版】**：
  切块决定检索的语义粒度，重排决定送入模型的信噪比。切块过大会稀释向量主题并挤占窗口，过小则切断主语与条件。1. **切块策略**：优先按标题/空行段落递归切分并适度 Overlap，同时采用上下文增强（小块检索附带文档标题、路径或父段落）避免片段失语；2. **两阶段重排**：召回层用 **Bi-Encoder** 双塔独立编码（可预建索引、毫秒级召回 Top-50），精排层用 **Cross-Encoder** 将 Query 与候选拼接做全注意力交互，精准打分压到 Top-5~10。

- **【面试官追问与深挖】**：
  1. **为什么不能全库直接跑 Cross-Encoder 省掉双塔召回？** Cross-Encoder 必须把 Query 和每篇文档实时拼接跑完整前向推理，无法预先离线算好文档向量，面对大库延迟完全不可接受，只能用在 Top-50~100 精排。
  2. **文档里含 Markdown 表格或代码块时切块有什么讲究？** 避免按固定字符数拦腰切断代码或表头，应优先尊重块级边界，拆分长表时保留表头，并将标题和章节路径拼入待索引文本。

- **【如何引到项目上】**：
  `paperpilot` 的 `_chunks()` 按空行段落边界确定性聚合（上限 3000 字符）且不改写原 Markdown，建 FTS5 与语义向量时均拼接 `title`、路径与 `frontmatter` 保留上下文主语（[retrieval.py:_chunks()](../../paperpilot/src/research/retrieval.py#L221-L244)、[retrieval.py:sync()](../../paperpilot/src/research/retrieval.py#L653-L683)、[retrieval.py:_semantic_paths()](../../paperpilot/src/research/retrieval.py#L927-L940)）。

---

### Q20. 如何判断 Agent 研究/任务已经“足够充分”并该停止？为什么仅靠“搜了 N 个来源”或“跑了 K 轮”是反模式？（★★）

- **【直接背诵版】**：
  用“搜够 N 个来源”或“跑满 K 轮”做停止门禁是典型反模式：复杂对比题可能刚搜一面就被截断，简单题或全网无料时又会空转烧钱。工程上应建**需求驱动的充分性状态机**：1. **需求原子化**：启动前把目标拆为稳定的必要需求（`R1..Rn`）；2. **证据绑定制**：逐项评估为 `supported / weak / conflicted / unsupported`，声明 `supported` 须引用真实、同需求归属的 Evidence ID；3. **终止原因解耦**：严格区分语义停止（`coverage_complete` / `saturated` / `evidence_exhausted`）与运行时硬停止（预算/工具/取消），禁止模型伪造硬原因。

- **【面试官追问与深挖】**：
  1. **工具拉回很多新网页，就能算“本轮有实质进展”吗？** 不能，拉回重复或跑题网页属于伪进展；更严谨的做法是事后对账：只有被合法 coverage 评估真正引用到的 Evidence ID 才把对应策略记为 `evidence_found`，否则记 `no_progress`。
  2. **如何防止模型搜一次没找到就宣称 `evidence_exhausted` 提前偷懒？** 代码硬校验：只有高/中影响力缺口各自经历过至少两类不同策略族（如官方库、原始文档、改写查询、论文检索）且均无进展，才放行 `evidence_exhausted`。

- **【如何引到项目上】**：
  `paperpilot` 移除固定来源数阈值，在 `research_sufficiency.py` 拆解 `R1..Rn`，强校验证据绑定与多策略无进展门槛，并用 `reconcile_strategy_attempt_outcomes()` 按真实引用核销进展（[research_sufficiency.py:build_research_requirements()](../../paperpilot/src/research/research_sufficiency.py#L76-L146)、[research_sufficiency.py:parse_research_assessment()](../../paperpilot/src/research/research_sufficiency.py#L467-L508)、[research_sufficiency.py:reconcile_strategy_attempt_outcomes()](../../paperpilot/src/research/research_sufficiency.py#L832-L853)）。

---

### Q21. 多智能体并行协作时如何避免重复搜索、任务冲突和范围漂移？被动协调黑板（Blackboard）与租约（Lease）机制怎么设计？（★★）

- **【直接背诵版】**：
  并行子 Agent 盲跑极易重复搜同词、重复抓同 URL 或越界抢兄弟活；若引入重型中心实时调度又拖慢延迟。工程上常采用**被动协调黑板 + 租约**：1. **共享账本**：用事务存储记录任务分配树、规范化 Query 指纹、规范化 URL 来源与跨范围信号；2. **原子认领与租约**：搜索/抓取前先原子认领，撞指纹直接复用产物，认领附 `lease_until` 防节点宕机永久占锁；3. **跨范围信号**：A 节点顺手抓到对 B 有用的证据时不扩权，只发 `signal` 通知 B 复用；黑板只记账不做决策。

- **【面试官追问与深挖】**：
  1. **Query 去重为什么用规范化精确指纹，而少用语义向量模糊去重？** 模糊去重容易误杀“表述相近但年份/维度不同”的精细检索；把语义判重留给 Agent 自己，代码层只拦截大小写/空格/URL 归一后的精确重复，边界更可控。
  2. **把黑板快照注入子 Agent 会不会反向撑爆上下文？** 必须按当前节点的 `own_requirement_ids` 做有界投影（如仅取最近 `limit=12` 条），作为临时参考视图注入，不灌入全表历史。

- **【如何引到项目上】**：
  `paperpilot` 的 `ResearchBlackboard` 借 SQLite `BEGIN IMMEDIATE` 维护分配、Query 指纹、URL、租约与信号，并靠 `_cross_scope_signal_schema()` 实现跨范围证据共享不越界（[research_blackboard.py:ResearchBlackboard.setup()](../../paperpilot/src/research/research_blackboard.py#L93-L261)、[research_blackboard.py:register_assignment_batch()](../../paperpilot/src/research/research_blackboard.py#L691-L774)、[agent_graph.py:_cross_scope_signal_schema()](../../paperpilot/src/research/agent_graph.py#L261-L281)）。

---

### Q22. 大模型流式输出（SSE）与长耗时 Agent 任务的异步交互后端怎么设计？断线重连和任务取消怎么做？（★★）

- **【直接背诵版】**：
  深度研究 Agent 常耗时数分钟，不能用同步 HTTP 阻塞连接。标准后端方案是**异步提交 + 事件 Outbox + SSE 流式推送**：1. **解耦执行**：POST 提交即返 `task_id`/`thread_id`，后台协程推进状态机并将进度、告警与输出片段顺序写持久 Outbox（或 Redis Stream）；2. **SSE 推送**：客户端用 `text/event-stream` 订阅增量，比 WebSocket 更轻、单向语义契合且原生支持 `Last-Event-ID` 重连补拉；3. **取消与终态**：取消写持久标志并在图节点边界或协程取消点优雅收口，保障账本与终态一致。

- **【面试官追问与深挖】**：
  1. **Nginx 等反向代理转发 SSE 有哪些必踩坑？** 须关闭响应缓冲（`X-Accel-Buffering: no` / `proxy_buffering off`）、调大 `proxy_read_timeout`，并由后端定期发注释心跳帧（`: ping\n\n`），防输出被攒批或连接被空闲切断。
  2. **SSE Outbox 里该存完整报告正文吗？** 不建议。Outbox 只承载轻量状态事件与短引用路径，正文归属单一知识库，避免事件表膨胀与状态双写漂移。

- **【如何引到项目上】**：
  `paperpilot` 用 Runtime Registry 管 `session/task/thread/memory` 定位、恢复租约与 SSE Outbox（不复制正文），配合 Checkpointer 重启恢复，取消收敛为 `TerminationReason.USER_CANCELLED`（[ARCHITECTURE.md](../../paperpilot/docs/ARCHITECTURE.md#L118-L135)、[models.py:TerminationReason](../../paperpilot/src/research/models.py#L35-L43)、[research_sufficiency.py:hard_termination_reason()](../../paperpilot/src/research/research_sufficiency.py#L522-L531)）。

---

## 区分度加分题（★）

### Q23. 什么是 MCP（Model Context Protocol）协议？它解决了 Function Calling 的什么痛点？与传统 HTTP/RPC 接口和 Agent Skills 有何区别？（★）

- **【直接背诵版】**：
  MCP 是 Anthropic 提出的开放协议，类似**AI 应用连接外部工具与数据的 USB-C 标准**。过去 $M$ 个 Agent 接 $N$ 个系统需写 $M \times N$ 套胶水适配；MCP 基于 **JSON-RPC 2.0**（传输支持本地 `stdio` 与远程 `Streamable HTTP`），拆分 Host/Client/Server 三角色，统一暴露 **Tools（动作）、Resources（只读数据）、Prompts（模板）** 三大原语，把集成降为 $M + N$。它与 Function Calling 分层互补：前者管跨进程发现与调用传输，后者管单次推理吐出参数；而 Skills 偏重封装工作流规范与领域提示词。

- **【面试官追问与深挖】**：
  1. **业务后端向 Agent（MCP Server 或内部 Bridge）开放接口时最大风险是什么？** 越权与误操作（Confused Deputy）。绝不能盲信模型传入的资源 ID，必须在业务服务层按用户身份做独立鉴权、白名单过滤和读写边界隔离。
  2. **MCP 的 `stdio` 和 `Streamable HTTP` 怎么选？** `stdio` 由本地 Host 拉起子进程，零网络配置，适桌面端/本地工具；`Streamable HTTP` 支持远程流式推送、鉴权与集群部署，适企业内网服务化接入。

- **【如何引到项目上】**：
  `EchoFrame` 在 Java 后端通过开关受控的 `AgentBridgeController`，把用户鉴权与 `/internal/agent/authorize-readable` 资源过滤收敛在业务侧，再向 Agent 暴露视频指标与弹幕分析（[AgentBridgeController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeController.java#L9-L59)）。

---

### Q24. AI Agent 系统的可观测性（Observability）和传统微服务链路追踪有何不同？Langfuse 的核心数据模型与隔离降级怎么设计？（★）

- **【直接背诵版】**：
  传统 APM 盯 QPS/RT/5xx，但 Agent 调用具有非确定性与动态递归树，HTTP 200 并不代表答对。AI 可观测性还须追踪 **Prompt、输入/输出 Token、成本、检索得分、降级原因与评测分**。主流开源 **Langfuse** 基于 OpenTelemetry，以 `Trace` 嵌套多类 `Observation`（`Generation/Tool/Retriever/Agent`），配 `Session/Tags/Metadata` 串联全链路。工程落地守三条底线：1. **故障隔离**：SDK 异常绝不拖垮主流程或吞掉业务异常；2. **隐私克制**：默认禁全量上报大原文与密钥；3. **退出刷盘**：短进程结束前主动 `flush()`。

- **【面试官追问与深挖】**：
  1. **多并发 `asyncio` 子 Agent 下，父子 Span 怎么保证不串线？** 依托 OpenTelemetry 基于 Python `contextvars` 的上下文传播，创建子协程时自动继承当前 Trace Context，准确还原 `Root -> Child -> Tool/LLM` 调用树。
  2. **为什么默认关闭装饰器级全量入参/返回值捕获？** Agent State 常含几十 KB 网页原文和私有笔记，全量上报会打爆追踪存储与网络并引发隐私泄露，应显式只上报路径、分数与降级码等摘要字段。

- **【如何引到项目上】**：
  `paperpilot` 在 `tracing.py` 隔离 Langfuse SDK：默认关全量 IO 捕获，靠 `_BestEffortContext` 容错且 `__exit__` 返回 `False` 不吞业务错，检索层仅上报路径、分数与降级原因（[tracing.py:_BestEffortContext](../../paperpilot/src/utils/tracing.py#L107-L146)、[tracing.py:create_openai_client()](../../paperpilot/src/utils/tracing.py#L149-L161)、[tracing.py:trace_block()](../../paperpilot/src/utils/tracing.py#L302-L352)、[retrieval.py:search()](../../paperpilot/src/research/retrieval.py#L1186-L1205)）。

---

### Q25. 向量索引 HNSW 的底层数据结构和检索过程是什么？为什么工程上它比 IVF-Flat 更受青睐，又有哪些内存和删改痛点？（★）

- **【直接背诵版】**：
  **HNSW（分层可导航小世界图）**是向量库最主流的 ANN 算法，类似**高维空间的跳表 + 近邻图**：高层节点稀疏、长边跨跳快速逼近目标区，逐层下沉到最底层全量图做局部贪心精搜。相比需先做 k-means 聚类的 IVF-Flat，HNSW 支持增量写入、高召回下可达毫秒级查询。主要痛点有三：1. **内存吃紧**（既存向量又存多层邻接表）；2. **删改代价高**（逻辑墓碑标记易致图空洞需定期重建）；3. **带标量属性过滤**时“先搜后滤凑不够数、先滤后搜图断链”易引发召回骤降。

- **【面试官追问与深挖】**：
  1. **HNSW 核心参数 `M`、`efConstruction`、`efSearch` 各自作用是什么？** `M` 为节点最大出边数，控图连通度与内存；`efConstruction` 决定建图搜索宽度与建库质量；`efSearch` 为查询动态候选队列大小，支持运行时调优精度与延迟。
  2. **不同数据规模下向量检索怎么选型？** 千到万级中小库直接持久缓存 + 精确点积（Flat Scan）零近似误差且无运维负担；百万级选 HNSW + 量化（SQ8/PQ）省内存；十亿级或内存受限可看 DiskANN 磁盘图索引。

- **【如何引到项目上】**：
  `paperpilot` 面向个人本地知识库（千级分块），没有盲目引入重型独立向量库，而是用 SQLite 缓存归一化向量 + 精确余弦点积计算，兼顾零运维与精确召回（[retrieval.py:_semantic_paths()](../../paperpilot/src/research/retrieval.py#L947-L1005)）。

---

### Q26. LLM 推理网关与多后端模型路由（Model Router）在生产后端中如何设计？如何兼顾异构模型兼容、并发隔离与限流降级？（★）

- **【直接背诵版】**：
  生产后端一般不把单模型写死，而是构建统一 **Model Router / LLM Gateway**。核心四点：1. **分层路由**：简单分类/摘要走小快模型，复杂规划合成走强模型，Judge 隔离独立后端；2. **协议适配**：统一 OpenAI 兼容口，抹平 `reasoning_content` 透传、连续同角色消息合并防 vLLM 400 与非标工具标签差异；3. **错误分类**：上下文超限属确定性错误立刻快败，429/5xx 抖动走退避或备用渠道；4. **并发隔离与限流**：复用无状态连接池，按调用隔离可变状态并做租户/任务配额记账。

- **【面试官追问与深挖】**：
  1. **多并发协程共用同一个缓存的 Policy 封装对象有什么隐患？** 若封装对象挂有 `was_truncated` 或动态 `tools` 等可变属性，高并发下会互相污染；应只缓存无状态模板和连接池，取出时 `fork()` 出轻量独立实例。
  2. **做多模型 Fallback 切流时要注意什么？** 须按能力标签（窗口长度、Function Calling、JSON Mode）做同级或可控降级，防止把超长上下文或复杂工具请求切给不支持的弱模型引发连环报错。

- **【如何引到项目上】**：
  `paperpilot` 的 `ModelRouter.create_backend()` 按环境变量路由多后端并在命中缓存时 `policy.fork()` 隔离状态；`VLLMPolicy.__call__()` 统一清洗合并消息与分类处理超限和抖动（[model_router.py:ModelRouter.create_backend()](../../paperpilot/src/models/model_router.py#L45-L80)、[vllm_policy.py:VLLMPolicy.fork()](../../paperpilot/src/models/vllm_policy.py#L76-L87)、[vllm_policy.py:VLLMPolicy.__call__()](../../paperpilot/src/models/vllm_policy.py#L184-L300)）。

---

## 一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | RAG 完整链路与优化 | 离线解析切块建索 + 在线改写/多路召回/精排/带引文生成；排障先查召回再查精排最后查生成 |
| **Q2** | Function Calling 原理 | 模型只吐结构化 `tool_calls` 不执行代码；宿主校验执行后按 `tool_call_id` 回传 `tool` 消息，需防配对断裂 |
| **Q3** | ReAct 范式与工程局限 | Thought-Action-Observation 闭环引入外部证据；局限是无可靠停止语义、上下文膨胀、串行慢、脏输出污染 |
| **Q4** | 大模型幻觉治理与引用审计 | 概率预测本质+知识截断+中间迷失；输入给证据、生成绑 ID、后置先确定性规则拦截再语义审计与受控回放修复 |
| **Q5** | Token / 上下文窗口 / 采样参数 | BPE 子词切分，窗口含输入+工具+输出；`Temperature` 调分布锐度、`Top-p` 截累计概率尾部，结构化任务取低温 |
| **Q6** | KV Cache 与 Prefix Caching | 缓存历史 K/V 把 Decode 从 $O(N^2)$ 降到 $O(N)$；Prefix Caching 复用公共前缀降 TTFT 与费用，静态指令置顶禁插时间戳 |
| **Q7** | Workflow vs Agentic Loop 选型 | Workflow 代码控流稳且省、Agentic Loop 模型控流泛化强；生产遵循外层 Workflow 守边界、内层局部挂有界 Loop |
| **Q8** | 多智能体编排模式对比 | Router 分流、Supervisor 中心派单、层级流水线、同质递归 Fork；核心收益是上下文隔离与并行，递归需硬门禁防爆炸 |
| **Q9** | LangGraph `StateGraph` 核心机制 | 类 Pregel BSP 超步模型；节点返局部 diff，Reducer 控合并防并发冲突，条件边支持有环动态循环 |
| **Q10** | Checkpointer 与 `interrupt()` HITL | 每超步按 `thread_id` 落盘快照支持重启续跑；`interrupt()` 暂停落盘、`Command(resume=...)` 重跑该节点，前置禁放非幂等副作用 |
| **Q11** | BM25 (FTS5) vs 向量语义检索 | BM25 倒排精准零推理成本（中文需分词/2-gram）；向量懂语义但吃推理与重算成本，单位归一化后点积等价余弦 |
| **Q12** | 混合检索 RRF 融合与降级 | 避开分数量纲差异，按 $\sum w_i/(60+\text{rank}_i)$ 融合；语义模型/维度异常立刻降级词法并记因，返回前校验源哈希 |
| **Q13** | Agent 防死循环与四维预算 | 轮次/工具/时间/Token/线程/重试多维硬限 + 语义无进展拦截；多智能体用事务预算池 + 受保护保留额 + 可退还租约 |
| **Q14** | 长任务上下文膨胀与三层压缩 | L1 完整落盘验回执后留预览；L2 无损清已消费与过期控制消息；L3 折叠为状态投影+必保 ID 语义 Memo（失败回退投影） |
| **Q15** | 外部搜索多级回退与熔断器 | 多搜索源顺序回退；区分工具级熔断（欠费/鉴权/全挂）、来源级隔离（单站 403/TLS）和降级（429），告警先密钥脱敏 |
| **Q16** | Agent 记忆分层与单写者知识库 | 工作记忆/线程状态/长期知识单一真源；多文件写走持久队列 + 代际 Fencing Lease 单写者 + 同卷 Staging/Journal，明晰 anchor 前可见窗口 |
| **Q17** | RAG 与 Agent 离线评测 | 检索看 Recall@K/Precision@K/MRR/NDCG@K；生成用 Rubric + LLM-as-Judge 防位置/长度/自我偏好偏差，子集试评不冒充官方榜 |
| **Q18** | Prompt 范式与 JSON 稳定保障 | 边界/Few-Shot/CoT/Schema + 外部数据不可信防注入；JSON Mode + 围栏剥离 + 确定性校验 + 单次无工具格式修复 + Fallback |
| **Q19** | RAG 切块策略与 Rerank 精排 | 按段落/标题边界切块并拼接文档元数据防丢主语；Bi-Encoder 毫秒级粗排 Top-50，Cross-Encoder 交互精排压至 Top-5~10 |
| **Q20** | 研究充分性判断与停止状态机 | 弃用固定来源数/轮次阈值；拆原子需求绑 Evidence ID，区分业务停止与硬终止，仅被合法覆盖引用才记有效进展 |
| **Q21** | 并行多 Agent 防重与黑板租约 | 被动黑板记录分配、Query/URL 精确指纹与跨范围信号，原子认领配 `lease_until` 防宕机永久占锁，投影受控视图防反膨胀 |
| **Q22** | SSE 流式输出与异步长任务 | 提交返 ID 异步执行 + Outbox 存事件 + SSE 配 `Last-Event-ID` 断点续传；反代关缓冲发心跳，取消写持久标志在边界收敛 |
| **Q23** | MCP 协议与后端工具边界 | JSON-RPC 2.0（`stdio`/`Streamable HTTP`）解耦集成从 $M \times N$ 到 $M+N$，统一 Tools/Resources/Prompts；鉴权须收敛在业务后端 |
| **Q24** | Agent 可观测性与 Langfuse | 除耗时外追 Prompt/Token/成本/检索分/降级因；OTel `Trace -> Observation` 嵌套，异常隔离不吞业务错、默认禁全量隐私上报 |
| **Q25** | HNSW 原理、参数与痛点 | 多层跳表近邻图，`M`/`efConstruction`/`efSearch` 控精度与延迟；痛点是内存大、墓碑删改与标量过滤掉召回，小库直扫更省 |
| **Q26** | 多后端 Model Router 与网关 | 按复杂度分层路由 + 统一 OpenAI 协议兼容 `reasoning_content`/消息合并；上下文超限快败、抖动退避、模板 `fork()` 隔并发状态 |
