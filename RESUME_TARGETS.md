# 双项目简历候选亮点与源码证据清单

以下为项目机制和学习目标，个人贡献待核实。先读 [工程审查](notes/engineering-review.md)。仅保留能举证和脱稿解释的内容。

## 一、专业技能栏参考（与双项目 100% 呼应，不写“精通”）

- **编程语言**：Java、Python、SQL。按本人能解释的并发案例和查询优化证据补充熟练程度。
- **后端框架与网络**：熟练使用 Spring Boot、MyBatis-Plus、FastAPI；熟悉 Netty 线程模型与 WebSocket 长连接开发，理解 TCP/IP、HTTP/Range、SSE 与 Linux I/O 多路复用。
- **数据存储与中间件**：熟悉 MySQL（索引、事务隔离、MVCC、锁机制）、Redis（缓存一致性、穿透/击穿/雪崩治理）、RocketMQ（异步削峰、幂等与重试）、Canal（Binlog 同步）、Elasticsearch、MinIO 与 SQLite FTS5。
- **AI Agent 工程**：熟悉 LangGraph 状态机与多智能体编排、Checkpointer 断点恢复、RAG 混合检索（BM25/向量/RRF）、上下文压缩与离线评测体系。

---

## 二、项目机制候选库（按真实经历改写）

### 项目一：EchoFrame —— 高并发视频社区与实时弹幕后端
**技术栈**：Java 17、Spring Boot、MyBatis-Plus、Netty、RocketMQ、MySQL、Redis、Canal、Elasticsearch、MinIO  
**项目简介**：面向视频播放与高频互动场景的社区后端服务，采用 HTTP 业务接口与 Netty 弹幕长连接双入口，围绕实时广播、异步落库、异构数据同步与大文件传输保障高并发稳定性。

- **高并发弹幕广播**：Netty 分离 I/O 与业务处理，收到 MQ 发送成功确认后进入有序处理和房间批量广播。默认时间窗口 100ms，条数阈值 50。广播与消费落库分别执行。
- **异步削峰与幂等落库**：按视频合并调度，按视频 ID 有序加锁降低锁冲突风险。通过弹幕事件 ID、载荷校验和删除墓碑处理重复投递与删除后重放。按播放时间分 60 秒窗口，仅缓存首页，按版本校验。
- **异构数据最终一致**：为消除业务层双写 MySQL、Redis 与 ES 的耦合与脏数据风险，基于 Canal 订阅核心表 Binlog，在批次内合并高频统计更新并处理删除顺序屏障，异步刷新 Redis 热点缓存与 Elasticsearch 索引，搜索结果回查库表过滤未发布记录。
- **大文件分片直传**：基于 MinIO 预签名表单实现 3GB 以内视频 5MiB 分片直传与断点续传；合并阶段引入租约与递增围栏号，将耗时的对象合并剥离至数据库事务外执行，避免长事务拖垮连接池与并发覆盖，并支持 HTTP `Range` 拖动播放。
- **统一鉴权与互动防重**：结合 JWT 与 Redis 在线态校验身份，详情查询校验视频状态和缓存版本。三连依靠联合唯一约束防重，通过带余额条件的更新扣币。

---

### 项目二：PaperPilot —— 递归多智能体研究与知识库后端系统
**技术栈**：Python、FastAPI、SSE、LangGraph、SQLite（Checkpointer / FTS5）、Sentence-Transformers、Langfuse  
**项目简介**：面向复杂主题深度研究的多智能体后端与知识库系统，打通多轮对话路由、递归检索调度、工作流断点恢复与 Obsidian 兼容存储，解决长任务难续跑、并发写损坏与上下文膨胀问题。

- **递归多智能体调度**：按请求类型路由，结合递归 Fork 和公平调度，围绕深度、并发、工具和 Token 租约控制资源，并考虑全树时间和重试限制。
- **工作流断点恢复**：通过 SQLite Checkpointer 和注册表区分运行中、待确认和终态任务，分别选择续跑、保留等待或过期处理、保留终态。SSE 重连发送快照并回放持久化终态。
- **崩溃一致存储引擎**：使用 SQLite 持久队列、单写者租约与围栏协调写入。多文件分阶段发布，通过恢复日志和文件哈希判断回滚、完成或外部编辑冲突。
- **上下文压缩与引用审计**：实现三层研究上下文治理，将完整工具输出先原子落盘再返回摘要并支持按 ID 回读，确定性裁剪已消费记录，超阈值时折叠为结构化状态与校验后的语义摘要；报告输出前执行确定性与语义引用审计并自动修复，抑制幻觉。
- **混合检索与容错评测**：维护可重建的 SQLite FTS5 索引，融合全文、本地向量与双链邻居做 RRF 混合排序，向量异常自动降级至全文检索；外部搜索构建 5 级网页与 3 级学术论文回退链并接入工具级熔断；基于 HotpotQA 与 DeepResearch Bench II 建立离线评测。

---

## 三、按岗位裁剪与个人贡献核对

一页选 5～7 条。Java 岗建议 EF 3～4 条、PP 2～3 条，AI 应用岗反向分配。每条先填下表，再用本人实际完成的动作描述。上游记录见 [实验来源与限制](notes/2026-12-12-workspace-review.md)，未经本人验证的结果不写成个人实测。

| 模块 | 本人分析、设计、实现或验证 | 版本、方法与行号 | 设计代价与异常边界 | 证据链接与入选决定 |
|---|---|---|---|---|
| EF-1 | 待核 | | | |
| EF-2 | 待核 | | | |
| EF-3 | 待核 | | | |
| EF-4 | 待核 | | | |
| EF-5 | 待核 | | | |
| PP-1 | 待核 | | | |
| PP-2 | 待核 | | | |
| PP-3 | 待核 | | | |
| PP-4 | 待核 | | | |
| PP-5 | 待核 | | | |

## 四、反向源码学习靶子映射表（内部学习专用，绝不写进简历）

| 简历靶子 | 源码入口（精读时补行号） | 绑定核心八股 | 验收 |
| :--- | :--- | :--- | :---: |
| **EF-1 高并发弹幕广播** | `NettyService.java`、`WebSocketHandler.java`、`DanmakuSendQueue.java`、`RoomBatchBroadcaster.java` | Netty Reactor 模型、epoll、零拷贝、WebSocket 心跳与背压 | [看板](STUDY_PROGRESS.md) |
| **EF-2 异步削峰与幂等落库** | `RocketMQProducer.java`、`RocketMQConsumer.java`、`BulletWriteScheduler.java`、`BulletIngestionService.java`、`DeletedBullets.java`、`BulletWindows.java` | RocketMQ 不丢/顺序/积压/幂等、MySQL 隔离级别/MVCC/行锁防死锁 | [看板](STUDY_PROGRESS.md) |
| **EF-3 异构数据最终一致** | `CanalClient.java`、`SearchController.java`、`CreatorWorkspace.java` | Redis 底层/持久化/缓存一致性（双写 vs 延迟双删 vs Canal）、ES 倒排索引 | [看板](STUDY_PROGRESS.md) |
| **EF-4 大文件分片直传** | `UploadSessions.java`、`UploadObjects.java`、`UploadPolicy.java`、`MediaController.java` | 分片上传/断点续传、长事务危害、租约围栏、HTTP Range | [看板](STUDY_PROGRESS.md) |
| **EF-5 统一鉴权与互动防重** | `SessionAuthentication.java`、`JWTInterceptor.java`、`CurrentUser.java`、`UserServiceImpl.java`、`VideoServiceImpl.java` | JWT+Redis 会话、布隆过滤器、Spring `@Transactional` 失效与锁范围、SQL 原子更新 | [看板](STUDY_PROGRESS.md) |
| **PP-1 递归多智能体调度** | `src/conversation/orchestrator.py`、`agent_graph.py`、`fork_policy.py`、`agent_scheduler.py`、`research_blackboard.py`、`research_sufficiency.py` | Python GIL/`asyncio` 协程、Workflow vs Agent、预算熔断与防死循环 | [看板](STUDY_PROGRESS.md) |
| **PP-2 工作流断点恢复** | `docs/S1_PERSISTENT_WORKFLOW_STATE.md`、`workflow.py`、`checkpoint_serde.py`、`runtime_registry.py`、`workflow_recovery.py` | 状态机持久化、Outbox 模式、SSE 流式推送与断线补发 | [看板](STUDY_PROGRESS.md) |
| **PP-3 崩溃一致存储引擎** | `docs/S2_SINGLE_VAULT_WRITER.md`、`vault_write_queue.py`、`vault_writer.py`、`vault_write_service.py` | WAL 预写日志、原子 `rename`、乐观锁、幂等键、租约围栏 | [看板](STUDY_PROGRESS.md) |
| **PP-4 上下文压缩与引用审计** | `context_compaction.py`、`citation_audit.py`、`claim_hygiene.py` | 上下文工程、前缀缓存、幻觉抑制与结构化校验 | [看板](STUDY_PROGRESS.md) |
| **PP-5 混合检索与容错评测** | `retrieval.py`、`src/tools/web_search.py`、`arxiv_reader.py`、`tool_availability.py`、`experiments/drbench2/README.md` | BM25 vs Embedding、RRF 融合、熔断降级、Precision@K / Recall@K | [看板](STUDY_PROGRESS.md) |
