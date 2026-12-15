# 大厂后端高频八股：可直接背诵版（共 12 篇 · 323 题）

> **定位**：面向字节 / 阿里 / 美团 / 腾讯【后端日常实习】一面、二面真实高频考点。每道题都拆成 **「可直接张口复述的背诵版（150~300 字）→ 面试官二三连追问深挖 → 如何自然引到 EchoFrame / PaperPilot 源码」** 三段式，文末附一页纸考前速记表。  
> **技术口径**：基于 JDK 17、MySQL 8 InnoDB、Redis 7、RocketMQ 4.x/5.x、Spring Boot 3、Netty 4.2、Python 3.11+ 主流事实；所有项目源码链接均经实读核验，严格遵守 [工程审查清单](../engineering-review.md) 边界。

---

## 一、全套 12 篇专题导航（共 323 题）

| 序号 | 专题文件 | 题数 | 投递 Java 岗优先级 | 核心高频考点与双项目强绑定 |
| :---: | :--- | :---: | :---: | :--- |
| **01** | **[Java 基础与集合](01-java-basics-collections.md)** | 28 | `★★★` 必背 | `HashMap` / `ConcurrentHashMap` / `String` / 反射动态代理 / `LinkedHashMap` LRU / `TreeSet` 有序加锁 |
| **02** | **[JUC 与并发编程](02-juc-concurrency.md)** | 27 | `★★★` 必背 | `synchronized` 锁升级 / `volatile` 与 JMM / CAS 与 AQS / 线程池 7 参数（`preparationPool`）/ `CompletableFuture` / `ThreadLocal` / 死锁 |
| **03** | **[JVM 底层与调优](03-jvm.md)** | 26 | `★★★` 必背 | 运行时内存 / 对象布局 / 双亲委派 / G1 与 ZGC / Full GC 与 OOM 排查 / 堆外内存泄漏（Netty `DirectBuffer`） |
| **04** | **[Spring / Spring Boot / MyBatis / 鉴权](04-spring.md)** | 27 | `★★★` 必背 | IOC 与 Bean 生命周期 / 三级缓存循环依赖 / AOP / `@Transactional` 失效与 `afterCommit` / 拦截器 / JWT+Redis 在线态 / PBKDF2 |
| **05** | **[MySQL InnoDB 核心原理](05-mysql.md)** | 30 | `★★★` 必背 | B+ 树与索引失效 / 联合唯一约束防重 / ACID 与 MVCC / **RC vs RR 间隙锁**（`BulletIngestionService`）/ 三类日志与 Binlog ROW / 游标分页 / 乐观锁扣币 |
| **06** | **[Redis 核心原理与缓存一致性](06-redis.md)** | 29 | `★★★` 必背 | 单线程与 6.0 IO 多线程 / 底层数据结构 / RDB+AOF 持久化 / 穿透击穿雪崩与布隆过滤器 / **4 种缓存一致性方案** / Lua 原子性 / 分布式锁与围栏号 |
| **07** | **[消息队列与 RocketMQ](07-mq-rocketmq.md)** | 25 | `★★★` 必背 | 削峰解耦 / NameServer+Broker 架构 / 不丢消息全链路 / **重复消费幂等与墓碑表** / 顺序消息 / 积压与 `sendMessageBack` 重试 / 事务消息 / CommitLog |
| **08** | **[分布式、Canal、ES 与 MinIO](08-distributed-search-storage.md)** | 27 | `★★★` 必背 | CAP/BASE / 分布式事务 / 通用幂等与雪花 ID / 限流熔断降级 / **租约 Fencing Token（双项目共鸣！）** / Canal Binlog / ES 倒排索引与 NRT / MinIO 分片与 Range |
| **09** | **[计算机网络](09-network.md)** | 27 | `★★★` 必背 | TCP 三握四挥（`TIME_WAIT`/`CLOSE_WAIT`）/ 可靠传输与拥塞控制 / 粘包拆包 / HTTP 1.1~3.0 / HTTPS TLS / **WebSocket vs SSE（双项目对比！）** / Range 206/416 |
| **10** | **[操作系统、Linux IO 与 Netty](10-os-io-netty.md)** | 27 | `★★★` 必背 | 进程线程协程 / 虚拟内存 / `epoll` 红黑树与 LT/ET / 零拷贝（`sendfile` + Netty `retainedDuplicate`）/ 主从 Reactor / Netty 线程隔离与背压 / Linux 排错命令 |
| **11** | **[Python 后端、asyncio 与 SQLite](11-python-backend.md)** | 24 | `★★`（AI 岗 `★★★`） | GIL 与多进程/协程选型 / `asyncio` 事件循环与阻塞坑 / FastAPI ASGI 与 SSE / **SQLite WAL 与原子文件写入**（PaperPilot 核心） |
| **12** | **[AI Agent、LangGraph 与 RAG 工程](12-ai-agent-rag.md)** | 26 | `★★`（AI 岗 `★★★`） | Workflow vs Agent / LangGraph 状态机与 Checkpointer HITL / 防死循环与四维预算 / 三层上下文压缩 / 引用审计 / BM25+向量 RRF 混合检索 / 熔断与评测口径 |

---

## 二、背诵执行策略（防“背完就忘”或“背不完”）

1. **三轮分层背诵，绝不从 Q1 死背到 Q323**：
   - **第 1 轮（12/15–01/03，每天 30 分钟）**：**只背每篇的 `★★★` 必背题**（约 150 题），每天吃透 8~10 题，重点先背「【直接背诵版】+【如何引到项目上】」。
   - **第 2 轮（01/04–01/15，每天 45 分钟）**：补背 `★★` 高频题，同时重点攻克每道 `★★★` 题下的 **【面试官追问与深挖】**，并在 [STUDY_PROGRESS.md](../../STUDY_PROGRESS.md) 第四节记录卡壳盲区。
   - **第 3 轮（01/16–01/22，考前速刷）**：每天花 20 分钟对着每篇末尾的 **「一页纸考前速记表」** 遮住右侧自测，3 秒想不起锚点就立刻回翻原题。
2. **用双项目反推八股（最高效记忆法）**：
   - 学 EchoFrame **EF-5** 时同步背 `04 Spring` + `05 MySQL(锁/唯一索引)` + `06 Redis(缓存一致性)`；
   - 学 EchoFrame **EF-1** 时同步背 `02 JUC(线程池)` + `09 计网(TCP/WS)` + `10 OS/IO/Netty`；
   - 学 EchoFrame **EF-2** 时同步背 `05 MySQL(MVCC/RC/死锁)` + `07 RocketMQ`；
   - 学 EchoFrame **EF-3 / EF-4** 时同步背 `06 Redis` + `08 分布式/Canal/ES/MinIO`；
   - 学 PaperPilot **PP-1 ~ PP-5** 时同步背 `11 Python后端` + `12 AI Agent/RAG` + `08 分布式(围栏/熔断)`；
   - `01 Java基础集合` 与 `03 JVM` 不强绑业务源码，安排在固定每日通用八股时间切片轮转攻克！
