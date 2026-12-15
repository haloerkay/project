# 学习进度看板

目标投递日 2027-01-08 · [日程](STUDY_PLAN.md) · [验收等级](AGENTS.md) · [简历候选](RESUME_TARGETS.md) · [EchoFrame全书](notes/echoframe-book/README.md) · [换机](HANDOFF.md)

## 当前任务

截至 **2026-12-15**（距 01/08 投递剩 **25 天**）：`EF-5` 已完成两轮讲解（`L1`），尚未完成本人阅读与三问验收；其余 9 项为 `L0`；算法尚无打卡记录。  
**今日最小破冰闭环（先动起来！）**：
1. 花 **20 分钟**读 [EF-5 阅读卡](notes/2026-12-12-workspace-review.md#今天的-ef-5-阅读卡) 并在对话里回答 3 道验收题 → 把 `EF-5` 从 `L1` 推进到 `L3`；
2. 切 OpenCode Go 按「10 分钟熔断法」完成 Hot100 二叉树前 10 题（`94~199`）并回填打卡表。

| 模块 | 优先级 | 目标等级 | 已达等级 | 阅读与复述证据 | 三层追问与故障推演 | 盲区和复验日 |
|---|---:|---:|---|---|---|---|
| EF-5 | P0 | L4 | L1 | | | |
| EF-1 | P0 | L4 | L0 | | | |
| EF-2 | P0 | L4 | L0 | | | |
| EF-3 | P0 | L4 | L0 | | | |
| EF-4 | P1 | L3 | L0 | | | |
| PP-1 | P0 | L4 | L0 | | | |
| PP-2 | P0 | L4 | L0 | | | |
| PP-3 | P0 | L4 | L0 | | | |
| PP-4 | P1 | L3 | L0 | | | |
| PP-5 | P1 | L3 | L0 | | | |

建议首次学习后第 1、3、7、14 天复验错题和关键分支。验收后同步更新上表及当前任务。

## 一、双项目 8 条链路阅读索引（免本地跑测 · 按 `RESUME_TARGETS.md` 10 条靶子反向精读）

### 第一阶段：EchoFrame Java 高并发后端（4 条核心链路）

#### 链路 1（对应简历靶子 EF-5）：全局架构、17 张核心表与认证/互动主干
- **必看源码**：`TianmuApplication.java`、`deploy/site/business-schema.sql`、`SessionAuthentication.java`、`JWTInterceptor.java`、`VideoServiceImpl.java`（布隆过滤器 + 热点缓存 + 三连防重）
- **绑定八股**：HashMap/ConcurrentHashMap、线程池参数与拒绝策略、Spring IOC/AOP 与事务失效

#### 链路 2（EF-1）：Netty 弹幕 WebSocket 实时广播
- **必看源码**：`NettyService.java`、`WebSocketHandler.java`、`DanmakuSendQueue.java`、`RoomBatchBroadcaster.java`
- **绑定八股**：TCP/WebSocket、Linux IO 多路复用（epoll）、Netty Reactor 线程模型与零拷贝

#### 链路 3（EF-2）：RocketMQ 异步削峰 + MySQL 合并幂等落库
- **必看源码**：`RocketMQProducer.java`、`RocketMQConsumer.java`、`BulletWriteScheduler.java`、`BulletIngestionService.java`、`DeletedBullets.java`、`BulletWindows.java`
- **绑定八股**：RocketMQ 不丢消息/顺序/积压/幂等；MySQL B+树、隔离级别、MVCC、行锁/间隙锁/防死锁

#### 链路 4（EF-3、EF-4）：Canal Binlog 同步 Redis/ES + MinIO 租约分片上传
- **必看源码**：`CanalClient.java`、`UploadSessions.java`、`UploadObjects.java`、`MediaController.java`、`agentbridge/` 接口边界概览
- **绑定八股**：Redis 数据结构/持久化/穿透击穿雪崩/缓存与 DB 一致性（双写 vs 延迟双删 vs Canal Binlog）、ES 倒排索引

---

### 第二阶段：PaperPilot Python Agent 与存储一致性（4 条核心链路）

#### 链路 5（PP-1）：统一对话路由 + 同质递归 AgentGraph 与四维预算
- **必看源码**：`src/conversation/orchestrator.py`、`src/research/agent_graph.py`、`research_control.py`、`fork_policy.py`、`agent_scheduler.py`、`research_blackboard.py`、`research_sufficiency.py`
- **绑定八股**：Python GIL/多进程/asyncio 协程、FastAPI SSE、Agent Workflow vs Agentic Loop、防死循环与预算熔断

#### 链路 6（PP-2、PP-3）：工作流断点恢复（S1）+ 崩溃一致 Single Vault Writer（S2）
- **必看源码**：`docs/S1_PERSISTENT_WORKFLOW_STATE.md`、`docs/S2_SINGLE_VAULT_WRITER.md`、`checkpoint_serde.py`、`workflow_recovery.py`、`vault_write_queue.py`、`vault_writer.py`
- **绑定八股**：WAL 预写日志、文件原子 rename、乐观锁 vs 悲观锁、幂等键与租约围栏（Fenced Lease）

#### 链路 7（PP-4、PP-5）：三层上下文压缩 + 引用审计 + 混合检索与多级降级
- **必看源码**：`context_compaction.py`、`citation_audit.py`、`claim_hygiene.py`、`retrieval.py`、`src/tools/web_search.py`、`tool_availability.py`
- **绑定八股**：BM25 vs Embedding、RRF 融合、重排、前缀缓存、Precision@K / Recall@K

#### 链路 8（PP-5 与独立设计）：评测口径 + 简历级扩展方案设计
- **必看源码**：`evaluation/` 核心指标与 `experiments/drbench2/README.md`；梳理 1 项可落地的后端增强设计（如 FastAPI 令牌桶限流 + 超时熔断）
- **绑定八股**：限流算法（固定/滑动窗口、漏桶、令牌桶）、熔断降级、TraceID/Span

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

首轮树专题后接哈希，已完成的树题当轮只计一次。后续按官方顺序循环。一刷重理解，二刷重最优解与速度，三刷重边界和口述。A 独立最优，B 独立可优化，C 需提示，D 看题解后重写，E 仍未掌握。

| 日期 | 轮次 | 题号与等级 | 独立数及耗时 | 卡点与复刷日期 | 下一题 |
|---|---|---|---|---|---|
| 2026-12-09 | 第 1 轮 | *(待打卡)* | | | |

---

## 三、冲刺与投递
- [ ] 双项目差异化 1 页纸简历定稿（两项目合计 5～7 条，核对个人贡献）
- [ ] 通用八股补齐（JVM 内存与 GC、Linux 排错三板斧、HTTPS）
- [ ] 至少 2 轮 45 分钟全真大厂一面模拟面试
- [ ] **2027-01-08 正式投递**

---



## 四、八股与复验记录

每次补充能解释的原理、对应项目场景和未通过的追问。优先复验有错误的项目。

| 专题 | 重点 | 已通过问题 | 盲区及复验日 |
|---|---|---|---|
| Java 与 JUC | 集合、JMM、CAS、AQS、线程池 | | |
| JVM | 内存、类加载、GC、OOM | | |
| Spring | IOC、AOP、事务传播与失效 | | |
| MySQL | 索引、MVCC、锁、三类日志 | | |
| Redis | 数据结构、持久化、缓存一致性 | | |
| MQ | 可靠性、重试、顺序、积压 | | |
| 网络 | TCP、HTTP、HTTPS、WebSocket | | |
| 操作系统 | 进程线程、虚拟内存、IO 多路复用 | | |
| 分布式 | 限流、熔断、降级、幂等 | | |
| Python | GIL、协程、调度与取消 | | |

## 五、模拟面试与独立设计

| 日期 | 范围 | 失分或设计取舍 | 证据与复验结果 |
|---|---|---|---|
| 待记录 | | | |
