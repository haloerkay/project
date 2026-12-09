# 双项目目标简历定稿与反向源码学习清单（以终为始）

> **定位**：面向字节/阿里/美团/腾讯后端日常实习的 1 页纸简历核心模块（专业技能 + 双项目经历共 10 条）。全部内容严格锚定两个仓库最新源码，零内部类名、零虚构指标、双项目零重叠。

---

## 一、专业技能栏参考（与双项目 100% 呼应，不写“精通”）

- **编程语言**：熟练掌握 Java、Python，具备扎实的并发编程与面向对象设计基础，熟悉 SQL 调优。
- **后端框架与网络**：熟练使用 Spring Boot、MyBatis-Plus、FastAPI；熟悉 Netty 线程模型与 WebSocket 长连接开发，理解 TCP/IP、HTTP/Range、SSE 与 Linux I/O 多路复用。
- **数据存储与中间件**：熟悉 MySQL（索引、事务隔离、MVCC、锁机制）、Redis（缓存一致性、穿透/击穿/雪崩治理）、RocketMQ（异步削峰、幂等与重试）、Canal（Binlog 同步）、Elasticsearch、MinIO 与 SQLite FTS5。
- **AI Agent 工程**：熟悉 LangGraph 状态机与多智能体编排、Checkpointer 断点恢复、RAG 混合检索（BM25/向量/RRF）、上下文压缩与离线评测体系。

---

## 二、可直接放进 1 页纸简历的双项目介绍（最终完善版）

### 项目一：EchoFrame —— 高并发视频社区与实时弹幕后端
**技术栈**：Java 17、Spring Boot、MyBatis-Plus、Netty、RocketMQ、MySQL、Redis、Canal、Elasticsearch、MinIO  
**项目简介**：面向视频播放与高频互动场景的社区后端服务，采用 HTTP 业务接口与 Netty 弹幕长连接双入口，围绕实时广播、异步落库、异构数据同步与大文件传输保障高并发稳定性。

- **高并发弹幕广播**：针对千人同房广播的锁竞争与 I/O 阻塞问题，基于 Netty 拆分 I/O 与业务线程池，按 EventLoop 分片实现 `100ms / 50条` 批量合并推送并保证单连接发包有序；单机单房 1,000 连接压测支撑 250 条/s 上行（约 25 万次/s 下行扇出），P95 延迟 420ms 且零丢包。
- **异步削峰与幂等落库**：引入 RocketMQ 解耦弹幕广播与持久化，消费端按视频维度做 20ms 批合并与单视频串行写以消除行锁争抢，异常消息单条降级隔离；落库按视频 ID 排序加行锁防死锁，结合消息 ID 查重与删除墓碑表（SHA-256 指纹）实现严格幂等，并以版本号驱动 60s 窗口缓存一致。
- **异构数据最终一致**：为消除业务层双写 MySQL、Redis 与 ES 的耦合与脏数据风险，基于 Canal 订阅核心表 Binlog，在批次内合并高频统计更新并处理删除顺序屏障，异步刷新 Redis 热点缓存与 Elasticsearch 索引，搜索结果回查库表过滤未发布记录。
- **大文件分片直传**：基于 MinIO 预签名表单实现 3GB 以内视频 5MiB 分片直传与断点续传；合并阶段引入租约与递增围栏号，将耗时的对象合并剥离至数据库事务外执行，避免长事务拖垮连接池与并发覆盖，并支持 HTTP `Range` 拖动播放。
- **统一鉴权与互动防重**：基于 JWT 验签结合 Redis 在线态实现 HTTP 与 WebSocket 统一鉴权及单点踢下线；详情页通过布隆过滤器防穿透，热点视频校验数据版本防脏读；一键三连依托数据库联合唯一索引防重，并以条件更新原子扣减硬币杜绝超扣。

---

### 项目二：PaperPilot —— 递归多智能体研究与知识库后端系统
**技术栈**：Python、FastAPI、SSE、LangGraph、SQLite（Checkpointer / FTS5）、Sentence-Transformers、Langfuse  
**项目简介**：面向复杂主题深度研究的多智能体后端与知识库系统，打通多轮对话路由、递归检索调度、工作流断点恢复与 Obsidian 兼容存储，解决长任务难续跑、并发写损坏与上下文膨胀问题。

- **递归多智能体调度**：在入口层区分闲聊、知识库问答、快搜与深度研究，拦截普通请求误入重链路；基于 LangGraph 构建同质递归 Fork 调度，结合协程公平调度与深度、并发、工具、可退还 Token 租约四维预算，防止死循环与成本失控。
- **工作流断点恢复**：针对长耗时研究在人工确认或进程重启时易丢状态的问题，基于 LangGraph SQLite Checkpointer 持久化阶段状态与挂起点，配合轻量注册表、恢复租约与 SSE 断线补发，实现服务重启后任务自动定位与续跑。
- **崩溃一致存储引擎**：针对多 Agent 并发写 Markdown 知识库易产生半截文件或覆盖手工编辑的问题，借鉴 WAL 思想设计 SQLite 持久写队列与带租约的单写者串行提交；写入经临时区日志、内容哈希乐观锁校验后原子重命名发布，支持崩溃回滚与幂等重试。
- **上下文压缩与引用审计**：实现三层研究上下文治理，将完整工具输出先原子落盘再返回摘要并支持按 ID 回读，确定性裁剪已消费记录，超阈值时折叠为结构化状态与校验后的语义摘要；报告输出前执行确定性与语义引用审计并自动修复，抑制幻觉。
- **混合检索与容错评测**：维护可重建的 SQLite FTS5 索引，融合全文、本地向量与双链邻居做 RRF 混合排序，向量异常自动降级至全文检索；外部搜索构建 5 级网页与 3 级学术论文回退链并接入工具级熔断；基于 HotpotQA 与 DeepResearch Bench II 建立离线评测（10 题子集得分 42.70%）。

---

## 三、投递微调与面试防穿帮备忘
- **1 页纸动态裁剪**：投传统 Java 后端岗时，`EchoFrame` 保留全部 5 条，`PaperPilot` 可保留前 3~4 条（优先留：递归调度、断点恢复、WAL 崩溃一致存储）；投 AI 应用后端岗则反之。
- **口径防穿帮提示**：
  - `EchoFrame` 压测数字需明确是**本地单机 1,000 连接压测**，且点出“250 条/s 上行 × 1,000 连接 = 25 万次/s 下行扇出”的放大效应。
  - `PaperPilot` 的 `42.70%` 需明确是**自测 10 题开发子集 + DeepSeek Judge 口径**，不直接与官方全量榜单横向比，重点讲清楚你如何搭建可复现评测流程。

---

## 四、反向源码学习靶子映射表（内部学习专用，绝不写进简历）

| 简历靶子 | 对应必看源码（精确锚点） | 绑定核心八股 | 状态 |
| :--- | :--- | :--- | :---: |
| **EF-1 高并发弹幕广播** | `NettyService.java`、`WebSocketHandler.java`、`DanmakuSendQueue.java`、`RoomBatchBroadcaster.java` | Netty Reactor 模型、epoll、零拷贝、WebSocket 心跳与背压 | `[ ]` |
| **EF-2 异步削峰与幂等落库** | `RocketMQProducer.java`、`RocketMQConsumer.java`、`BulletWriteScheduler.java`、`BulletIngestionService.java`、`DeletedBullets.java`、`BulletWindows.java` | RocketMQ 不丢/顺序/积压/幂等、MySQL 隔离级别/MVCC/行锁防死锁 | `[ ]` |
| **EF-3 异构数据最终一致** | `CanalClient.java`、`SearchController.java`、`CreatorWorkspace.java` | Redis 底层/持久化/缓存一致性（双写 vs 延迟双删 vs Canal）、ES 倒排索引 | `[ ]` |
| **EF-4 大文件分片直传** | `UploadSessions.java`、`UploadObjects.java`、`UploadPolicy.java`、`MediaController.java` | 分片上传/断点续传、长事务危害、租约围栏、HTTP Range | `[ ]` |
| **EF-5 统一鉴权与互动防重** | `SessionAuthentication.java`、`JWTInterceptor.java`、`CurrentUser.java`、`UserServiceImpl.java`、`VideoServiceImpl.java` | JWT+Redis 会话、布隆过滤器、Spring `@Transactional` 失效与锁范围、SQL 原子更新 | `[ ]` |
| **PP-1 递归多智能体调度** | `src/conversation/orchestrator.py`、`agent_graph.py`、`fork_policy.py`、`agent_scheduler.py`、`research_blackboard.py`、`research_sufficiency.py` | Python GIL/`asyncio` 协程、Workflow vs Agent、预算熔断与防死循环 | `[ ]` |
| **PP-2 工作流断点恢复** | `docs/S1_PERSISTENT_WORKFLOW_STATE.md`、`workflow.py`、`checkpoint_serde.py`、`runtime_registry.py`、`workflow_recovery.py` | 状态机持久化、Outbox 模式、SSE 流式推送与断线补发 | `[ ]` |
| **PP-3 崩溃一致存储引擎** | `docs/S2_SINGLE_VAULT_WRITER.md`、`vault_write_queue.py`、`vault_writer.py`、`vault_write_service.py` | WAL 预写日志、原子 `rename`、乐观锁、幂等键、租约围栏 | `[ ]` |
| **PP-4 上下文压缩与引用审计** | `context_compaction.py`、`citation_audit.py`、`claim_hygiene.py` | 上下文工程、前缀缓存、幻觉抑制与结构化校验 | `[ ]` |
| **PP-5 混合检索与容错评测** | `retrieval.py`、`src/tools/web_search.py`、`arxiv_reader.py`、`tool_availability.py`、`experiments/drbench2/README.md` | BM25 vs Embedding、RRF 融合、熔断降级、Precision@K / Recall@K | `[ ]` |
