# 双项目 30 天学习进度看板（2026-12-08 – 2027-01-08）

> **跨设备无缝接续说明**：本文件 + `AGENTS.md` + `STUDY_PLAN.md` + `RESUME_TARGETS.md` + `HANDOFF.md` + `notes/` 构成完整可迁移学习资产。换电脑或在 Orca 开启任意新会话（Antigravity / OpenCode Go / Codex）时，只需说：**「读取 `HANDOFF.md` 和 `STUDY_PROGRESS.md`，继续当前进度」**。

---

## 一、双项目 8 条核心链路进度（免本地跑测 · 按 `RESUME_TARGETS.md` 10 条靶子反向精读）

### 第一阶段：EchoFrame Java 高并发后端（4 条核心链路 · 第 1–2 周）

#### 链路 1（对应简历靶子 EF-5）：全局架构、17 张核心表与认证/互动主干（Day 1–2）
- **状态**：`[~] 已精讲，待亲眼读核心源码 + 追问验收`
- **必看源码**：`TianmuApplication.java`、`deploy/site/business-schema.sql`、`SessionAuthentication.java`、`JWTInterceptor.java`、`VideoServiceImpl.java`（布隆过滤器 + 热点缓存 + 三连防重）
- **绑定八股**：HashMap/ConcurrentHashMap、线程池参数与拒绝策略、Spring IOC/AOP 与事务失效
- **验收与盲区记录**：

#### 链路 2：Netty 弹幕 WebSocket 实时广播（Day 3–4）
- **状态**：`[ ] 未开始`
- **必看源码**：`NettyService.java`、`WebSocketHandler.java`、`DanmakuSendQueue.java`、`RoomBatchBroadcaster.java`
- **绑定八股**：TCP/WebSocket、Linux IO 多路复用（epoll）、Netty Reactor 线程模型与零拷贝
- **验收与盲区记录**：

#### 链路 3：RocketMQ 异步削峰 + MySQL 合并幂等落库（Day 5–6）
- **状态**：`[ ] 未开始`
- **必看源码**：`RocketMQProducer.java`、`RocketMQConsumer.java`、`BulletWriteScheduler.java`、`BulletIngestionService.java`、`DeletedBullets.java`、`BulletWindows.java`
- **绑定八股**：RocketMQ 不丢消息/顺序/积压/幂等；MySQL B+树、隔离级别、MVCC、行锁/间隙锁/防死锁
- **验收与盲区记录**：

#### 链路 4：Canal Binlog 同步 Redis/ES + MinIO 租约分片上传（Day 8–10）
- **状态**：`[ ] 未开始`
- **必看源码**：`CanalClient.java`、`UploadSessions.java`、`UploadObjects.java`、`MediaController.java`、`agentbridge/` 接口边界概览
- **绑定八股**：Redis 数据结构/持久化/穿透击穿雪崩/缓存与 DB 一致性（双写 vs 延迟双删 vs Canal Binlog）、ES 倒排索引
- **验收与盲区记录**：

---

### 第二阶段：PaperPilot Python Agent 与存储一致性（4 条核心链路 · 第 2–3 周）

#### 链路 5：统一对话路由 + 同质递归 AgentGraph 与四维预算（Day 11–14）
- **状态**：`[ ] 未开始`
- **必看源码**：`src/conversation/orchestrator.py`、`src/research/agent_graph.py`、`research_control.py`、`fork_policy.py`、`agent_scheduler.py`、`research_blackboard.py`、`research_sufficiency.py`
- **绑定八股**：Python GIL/多进程/asyncio 协程、FastAPI SSE、Agent Workflow vs Agentic Loop、防死循环与预算熔断
- **验收与盲区记录**：

#### 链路 6：工作流断点恢复（S1）+ 崩溃一致 Single Vault Writer（S2）（Day 15–16）
- **状态**：`[ ] 未开始`
- **必看源码**：`docs/S1_PERSISTENT_WORKFLOW_STATE.md`、`docs/S2_SINGLE_VAULT_WRITER.md`、`checkpoint_serde.py`、`workflow_recovery.py`、`vault_write_queue.py`、`vault_writer.py`
- **绑定八股**：WAL 预写日志、文件原子 rename、乐观锁 vs 悲观锁、幂等键与租约围栏（Fenced Lease）
- **验收与盲区记录**：

#### 链路 7：三层上下文压缩 + 引用审计 + 混合检索与多级降级（Day 17–18）
- **状态**：`[ ] 未开始`
- **必看源码**：`context_compaction.py`、`citation_audit.py`、`claim_hygiene.py`、`retrieval.py`、`src/tools/web_search.py`、`tool_availability.py`
- **绑定八股**：BM25 vs Embedding、RRF 融合、重排、前缀缓存、Precision@K / Recall@K
- **验收与盲区记录**：

#### 链路 8：评测口径 + 简历级扩展方案设计（Day 19–21）
- **状态**：`[ ] 未开始`
- **必看源码**：`evaluation/` 核心指标与 `experiments/drbench2/README.md`；梳理 1 项可落地的后端增强设计（如 FastAPI 令牌桶限流 + 超时熔断）
- **绑定八股**：限流算法（固定/滑动窗口、漏桶、令牌桶）、熔断降级、TraceID/Span
- **验收与盲区记录**：

---

## 二、力扣 Hot100 每日 10 题刷题进度（树专题起始 → 按 Hot100 顺序重复刷）

- **目标节奏**：每天 10 题，Hot100 循环复刷（一刷通思路 → 二刷稳写最优解 → 三刷秒出边界与复杂度）。
- **当前阶段**：`第 1 轮 · 起始专题：二叉树（Hot100 共 15 题）`

### 起始专题：二叉树（15 题，建议 1.5~2 天拿下）
- [ ] 94. 二叉树的中序遍历
- [ ] 104. 二叉树的最大深度
- [ ] 226. 翻转二叉树
- [ ] 101. 对称二叉树
- [ ] 543. 二叉树的直径
- [ ] 102. 二叉树的层序遍历
- [ ] 108. 将有序数组转换为二叉搜索树
- [ ] 98. 验证二叉搜索树
- [ ] 230. 二叉搜索树中第 K 小的元素
- [ ] 199. 二叉树的右视图
- [ ] 114. 二叉树展开为链表
- [ ] 105. 从前序与中序遍历序列构造二叉树
- [ ] 437. 路径总和 III
- [ ] 236. 二叉树的最近公共祖先
- [ ] 124. 二叉树中的最大路径和

### 后续顺序（刷完二叉树后严格按 Hot100 官方顺序推进并循环复刷）
`哈希` → `双指针` → `滑动窗口` → `子串` → `普通数组` → `矩阵` → `链表` → `图论` → `回溯` → `二分查找` → `栈` → `堆` → `贪心` → `动态规划` → `多维动态规划` → `技巧`

| 日期 | 刷题轮次 | 完成题号（10 题/天） | 卡壳/需二刷重点题 |
| :--- | :--- | :--- | :--- |
| 2026-12-09 | 第 1 轮 | *(待打卡)* | |

---

## 三、第 4 周冲刺与投递（12/29 – 01/08）
- [ ] 双项目差异化 1 页纸简历定稿（每项目 3~4 条 STAR 要点）
- [ ] 通用八股补齐（JVM 内存与 GC、Linux 排错三板斧、HTTPS）
- [ ] 至少 2 轮 45 分钟全真大厂一面模拟面试
- [ ] **2027-01-08 正式投递**

---

## 四、学校电脑一键恢复清单
在学校电脑拉取你的私有学习仓库后，只需补克隆两个开源项目即可 100% 还原工作区：
```bash
git clone <你的私有学习仓库地址> study-workspace
cd study-workspace
git clone https://github.com/blackirlsama/EchoFrame
git clone https://github.com/boluodaixue/paperpilot
```
