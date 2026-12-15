# 双项目后端实习 40 天冲刺计划（2026-12-15 – 2027-01-23）

> **最新校准（2026-12-15）**：投递日已调整为 **2027-01-23**（共 **40 天**，含 5 个普通周末 + 1 个元旦 3 天连休）。截至 12/15 仅 `EF-5` 达 `L1`、其余 9 项 `L0`、算法 0 打卡；但四套完整知识库已全部就绪：[EchoFrame 全书](notes/echoframe-book/README.md) · [PaperPilot 全书](notes/paperpilot-book/README.md) · [高频八股 323 题](notes/bagu/README.md) · [Hot100 全 100 题精讲](notes/hot100/README.md)。**从今天起不再反复改文档，一切以“亲眼读源码 → 开口作答 → 打卡升级”为准！** 实际完成状态统一维护在 [进度看板](STUDY_PROGRESS.md)。

---

## 一、四项核心执行机制（修复旧版过激排期）

### 1. 工作日冲 L2，周末/假期冲 L3–L4（双轨负荷）
- **工作日（每天 3～3.5 小时可执行负荷）**：
  - **项目精读（50～70 分钟）**：读半篇教材 + 亲眼核对圈出的源码行号 → 当天目标 **L2（能定位并解释核心分支）**，不在工作日硬逼 L4。
  - **每日固定八股（30 分钟）**：前置到每一天！按 [八股目录](notes/bagu/README.md) 每日背诵 **8～10 道 `★★★` 必背题**（直接背诵版 + 引到项目话术），不再拖到考前 3 天突击。
  - **Hot100 刷题（90 分钟）**：严格执行下方「10 分钟熔断法」。
- **周末 & 元旦假期（12/19-20、12/26-27、01/01-03、01/09-10、01/16-17，每天 5～7 小时黄金攻坚）**：
  - 集中做 **L3（脱稿 60s 口述 + 三层追问）** 与 **L4（故障推演矩阵 + 方案取舍）** 验收、啃最硬核模块（`EF-2/EF-3/PP-2/PP-3`）、完成 1 份必做独立设计题、打磨简历和 3 轮全真模拟面试。

### 2. Hot100 四轮 40 天刷题节奏（树起步 → 官方顺序循环）
- **第 1 轮（12/15–12/24，10 天 × 10 题）**：独立思考 ≤ 8 分钟，卡壳立刻看 [Hot100 精讲](notes/hot100/README.md) 理解洞察 → 合上重写 AC；Hard 题一刷允许读懂后默写标 `D`，绝不超时拖垮项目进度。
- **第 2 轮（12/25–01/03，10 天 × 10 题）**：重攻一刷标 `C/D/E` 的题目，要求 12 分钟内独立写出最优解（冲 `A/B`），补充追问解法。
- **第 3 轮（01/04–01/13，10 天 × 10 题）**：写前先练 30 秒口述模板（思路 + 边界 + 复杂度），并从精讲的「同类题与变式」中挑 2～3 题口述举一反三。
- **第 4 轮（01/14–01/23，10 天 × 5～8 题）**：专刷错题 + 大厂最高频 Top 30 限时 15 分钟白板手撕，保考前手感。

### 3. 高频八股三轮背诵节奏（共 12 篇 323 题）
- **第 1 轮（12/15–01/03）**：覆盖全部 12 篇的 **`★★★` 必背题**（约 150 题），每天 30 分钟背 8～10 题。
- **第 2 轮（01/04–01/15）**：补齐 **`★★` 高频题** + 攻克每道 `★★★` 题下的「面试官追问与深挖」，盲区记入看板第四节。
- **第 3 轮（01/16–01/22）**：每天 20 分钟用每篇文末「一页纸考前速记表」遮挡自测，3 秒卡壳立即回翻。

### 4. 硬优先级分级与三条硬止损线
- **P0 保底可投递 7 核（必须全部 L3+，主力达 L4）**：`EF-5`、`EF-1`、`EF-2`、`EF-3` + `PP-1`、`PP-2`、`PP-3`。
- **P1 进阶模块（目标 L3）**：`EF-4`、`PP-4`、`PP-5`。
- **个人贡献必做项（不再拖到 P2 烂尾）**：**01/02–01/03 元旦假期必做 1 份独立设计《客户端重试幂等》**（时序图 + 表结构 + 故障矩阵 + 方案取舍，交给 Codex 审查，并在简历与面试中如实区分“上游实现 vs 本人设计”）。
- **三条硬止损线**：
  1. **12/22 晚必切 `PaperPilot`**（即使 `EF-4` 仅 L2 也先切，留到元旦补）；
  2. **12/31 晚必停学新源码**，元旦 3 天全部投入 P0 复验 + 独立设计题；
  3. **01/10 必开第 1 轮全真模拟面试**，以战代练倒逼补盲。

---

## 二、40 天精准日程（已逐日核对星期与元旦假期）

### 阶段 1：`EchoFrame` Java 高并发后端（12/15 – 12/22，共 8 天）

| 日期 | 星期/负荷 | 模块与教材切片 | 当天八股（30 min · `★★★`） | 当天最小可验收产物 + Hot100（1 轮） |
| :--- | :---: | :--- | :--- | :--- |
| **12/15** | 周二·工作日 | **破冰 EF-5**（P0）：扫 [EF-00](notes/echoframe-book/00-knowledge-map.md) + 读 [EF-5 阅读卡](notes/2026-12-12-workspace-review.md#今天的-ef-5-阅读卡) 3 处源码 | [04 Spring](notes/bagu/04-spring.md) Q1–Q10（IOC/事务） | EF-5 升级至 **L2**（先动起来！）+ 树前 10 题（`94~199`） |
| **12/16** | 周三·工作日 | **EF-5 深化 + EF-01 地基**：[EF-01](notes/echoframe-book/01-architecture-and-middleware.md) 17 表 + [EF-02](notes/echoframe-book/02-auth-cache-and-triple-action.md) 并发三连与 4 处审计 | [04 Spring](notes/bagu/04-spring.md) Q11–Q20（JWT/失效） | EF-5 升级至 **L3** + 树后 5 题 + 哈希 3 题 + 双指针前 2 题 |
| **12/17** | 周四·工作日 | **EF-1 上**（P0）：[EF-03](notes/echoframe-book/03-netty-danmaku-broadcast.md) 前半（四组线程池、`NettyService`、`WebSocketHandler`） | [09 计网](notes/bagu/09-network.md) Q1–Q10（TCP/WS） | EF-1 达 **L2**（画出 6 次线程切换）+ 双指针后 2 + 滑窗 2 + 子串 3 + 数组前 3 |
| **12/18** | 周五·工作日 | **EF-1 下**（P0）：[EF-03](notes/echoframe-book/03-netty-danmaku-broadcast.md) 后半（`DanmakuSendQueue` 保序、`RoomBatchBroadcaster` 分片零拷贝） | [10 OS/Netty](notes/bagu/10-os-io-netty.md) Q1–Q12（epoll/Reactor/零拷贝） | EF-1 达 **L2→L3** + 数组后 2 + 矩阵 4 + 链表前 4 |
| **12/19** | **周六·周末** | **EF-2 全链路**（P0）：[EF-04](notes/echoframe-book/04-rocketmq-mysql-idempotency.md)（MQ 确认/批消费、`BulletWriteScheduler`、`READ_COMMITTED`、墓碑、`BulletWindows`）+ **EF-5/EF-1 升 L4 验收** | [07 RocketMQ](notes/bagu/07-mq-rocketmq.md) Q1–Q12 + [05 MySQL](notes/bagu/05-mysql.md) Q1–Q10 | **EF-5/EF-1 达 L4**，EF-2 达 **L3** + 链表全部收官（10 题） |
| **12/20** | **周日·周末** | **EF-3 全链路**（P0）：[EF-05](notes/echoframe-book/05-canal-redis-es-consistency.md)（Canal Binlog、批合并与删除屏障、Redis/ES 一致性与 Lua 审计）+ **EF-2/EF-3 升 L4 验收** | [06 Redis](notes/bagu/06-redis.md) Q1–Q14（数据结构/持久化/一致性） | **EF-2/EF-3 达 L4** + 图论 4 题 + 回溯前 6 题 |
| **12/21** | 周一·工作日 | **EF-4 全链路**（P1）：[EF-06](notes/echoframe-book/06-minio-chunked-upload-and-range.md)（Presigned POST、租约围栏两段短事务、`Range` 206/416、`agentbridge/` 边界） | [08 分布式](notes/bagu/08-distributed-search-storage.md) Q1–Q12（围栏/Canal/ES/MinIO） | EF-4 达 **L2→L3** + 回溯后 2 + 二分 6 + 栈前 2 |
| **12/22** | 周二·工作日 | **EchoFrame 跨链路小模拟（硬止损收尾 EF）**：脱稿演练 [EF-00](notes/echoframe-book/00-knowledge-map.md) 10 道跨链路题，记录盲区 | [01 Java基础](notes/bagu/01-java-basics-collections.md) Q1–Q12（HashMap/CHM） | 完成 EF 45 分钟小模拟 + 栈后 3 + 堆 3 + 贪心 4 |

---

### 阶段 2：`PaperPilot` Python 多智能体与存储一致性（12/23 – 12/31，共 9 天）

| 日期 | 星期/负荷 | 模块与教材切片 | 当天八股（30 min · `★★★`） | 当天最小可验收产物 + Hot100 |
| :--- | :---: | :--- | :--- | :--- |
| **12/23** | 周三·工作日 | **PP 地基与路由**：[PP-00](notes/paperpilot-book/00-knowledge-map.md) + [PP-01](notes/paperpilot-book/01-architecture-and-routing.md)（FastAPI/SSE、统一路由、`quick_answer`） | [11 Python后端](notes/bagu/11-python-backend.md) Q1–Q10（GIL/asyncio/FastAPI） | 画出 PP 请求分流与 SSE 架构（**L2**）+ 一维 DP 10 题 |
| **12/24** | 周四·工作日 | **PP-1 上**（P0）：[PP-02](notes/paperpilot-book/02-recursive-agent-graph-and-budget.md) 前半（同质递归 `agent_graph`、`fork_policy`、`FairAgentScheduler` 让槽防死锁） | [12 AI Agent](notes/bagu/12-ai-agent-rag.md) Q1–Q10（编排/LangGraph） | PP-1 达 **L2** + 多维 DP 5 + 技巧 5（**Hot100 第 1 轮收官！**） |
| **12/25** | 周五·工作日 | **PP-1 下**（P0）：[PP-02](notes/paperpilot-book/02-recursive-agent-graph-and-budget.md) 后半（`research_blackboard` 四维预算与租约、`research_sufficiency` 终止） | [02 JUC](notes/bagu/02-juc-concurrency.md) Q1–Q12（锁/AQS/线程池） | PP-1 达 **L3** + **Hot100 二刷起步**（树前 10 题） |
| **12/26** | **周六·周末** | **PP-2 全链路**（P0）：[PP-03](notes/paperpilot-book/03-workflow-checkpoint-recovery.md)（S1 四层状态、`AsyncSqliteSaver`、HITL 挂起、恢复决策表与 SSE 快照）+ **PP-1 升 L4** | [11 Python后端](notes/bagu/11-python-backend.md) Q11–Q18（SQLite WAL/原子写） | **PP-1/PP-2 达 L4** + Hot100 二刷 10 题 |
| **12/27** | **周日·周末** | **PP-3 全链路**（P0）：[PP-04](notes/paperpilot-book/04-single-vault-writer.md)（Durable Queue、单写者租约围栏、Staging/Journal、哈希乐观锁、5 场景宕机矩阵） | [08 分布式](notes/bagu/08-distributed-search-storage.md) Q13–Q20（幂等/分布式事务/限流熔断） | **PP-3 达 L4**（打通 EF-4 与 PP-3 围栏共鸣！）+ Hot100 二刷 10 题 |
| **12/28** | 周一·工作日 | **PP-4 上下文与审计**（P1）：[PP-05](notes/paperpilot-book/05-context-retrieval-and-evaluation.md) 前半（L1/L2/L3 上下文压缩、`claim_hygiene`、`citation_audit`） | [12 AI Agent](notes/bagu/12-ai-agent-rag.md) Q11–Q18（上下文/幻觉） | PP-4 达 **L2→L3** + Hot100 二刷 10 题 |
| **12/29** | 周二·工作日 | **PP-5 检索熔断与评测**（P1）：[PP-05](notes/paperpilot-book/05-context-retrieval-and-evaluation.md) 后半（FTS5+向量 RRF 降级、5 级回退熔断、公开评测口径） | [12 AI Agent](notes/bagu/12-ai-agent-rag.md) Q19–Q26（RAG/RRF/评测） | PP-5 达 **L2→L3** + Hot100 二刷 10 题 |
| **12/30** | 周三·工作日 | **PP 薄弱项复验 + JVM 补课**：回查 PP-1/2/3 卡壳点，开始攻克不绑源码的 JVM 八股 | [03 JVM](notes/bagu/03-jvm.md) Q1–Q14（内存/类加载/G1/OOM） | 清空 PP-1~3 初步盲区 + Hot100 二刷 10 题 |
| **12/31** | 周四·工作日 | **PaperPilot 跨链路小模拟（硬止损：停学新源码）**：演练 [PP-00](notes/paperpilot-book/00-knowledge-map.md) 10 道综合题 | [05 MySQL](notes/bagu/05-mysql.md) Q11–Q20（MVCC/锁/日志） | 完成 PP 45 分钟小模拟 + Hot100 二刷 10 题 |

---

### 阶段 3：元旦黄金复验 + 独立设计落地（01/01 – 01/03，元旦 3 天连休）

| 日期 | 星期/负荷 | 核心攻坚任务 | 八股 & Hot100 |
| :--- | :---: | :--- | :--- |
| **01/01** | **周五·元旦** | **双项目 7 大 P0 全面复验**：逐一验证 `EF-5/1/2/3`、`PP-1/2/3` 全部稳固在 **L3+/L4**；补齐 `EF-4/PP-4/PP-5` 至 L3；回看两本教材全部「不能过度承诺的边界」 | 补背 [02 JUC](notes/bagu/02-juc-concurrency.md) Q13–Q20 + Hot100 二刷 10 题 |
| **01/02** | **周六·元旦** | **必做独立设计（上）《客户端重试幂等》**：参照 [工程审查](notes/engineering-review.md#独立设计候选尚未实现) 产出时序图、`(user_id, client_request_id)` 表结构、载荷指纹与故障矩阵（写入 `notes/design-client-idempotency.md`） | 补背 [06 Redis](notes/bagu/06-redis.md) Q15–Q22 + Hot100 二刷 10 题 |
| **01/03** | **周日·元旦** | **必做独立设计（下）+ Codex 严格 Review**：交 Codex 审查边界漏洞并修订；核对 [RESUME_TARGETS.md](RESUME_TARGETS.md) 第三节「个人贡献表」全部 10 行填完（如实区分上游实现 / 本人分析 / 本人设计） | 第 1 轮八股 `★★★` 收口 + **Hot100 第 2 轮收官！** |

---

### 阶段 4：八股二轮深挖、简历定稿与 3 轮全真模拟面试（01/04 – 01/23，共 20 天）

| 日期 | 星期/负荷 | 核心目标与产出 | 八股（二轮 `★★` + 追问） & Hot100（三/四轮） |
| :--- | :---: | :--- | :--- |
| **01/04–01/08** | 周一～周五·工作日 | **八股二轮深挖周 + 简历初稿**：每天主攻 2 篇八股的 `★★` 题与 `★★★` 深挖追问（周一 01+02、周二 03+04、周三 05+06、周四 07+08、周五 09+10）；周五产出 **Java 后端岗 + AI 后端岗两版一页纸简历初稿**（删去未达 L3 条目） | 每天 45 min 八股二轮 + Hot100 三刷（口述模板 + 变式，每日 10 题，共 50 题） |
| **01/09** | **周六·周末** | **八股 11+12 二轮收尾 + 自我介绍定稿**：打磨 60s / 120s 自我介绍、项目 60s 串讲稿，逐条校验简历无夸大口径 | 11 Python + 12 AI Agent 二轮 + Hot100 三刷 10 题 |
| **01/10** | **周日·周末** | **🔥 第 1 轮全真大厂一面模拟（60 分钟）**：自我介绍 + EchoFrame 深挖 + Java/MySQL/Redis/Netty 八股 + 手撕 1 题（输出 7 维评分与失分清单） | 复盘模拟失分入看板第五节 + Hot100 三刷 10 题 |
| **01/11–01/13** | 周一～周三·工作日 | **首轮失分专项修补**：重答所有失分追问及变式；把薄弱八股与源码分支二次复验归零 | 每日复验 1 个薄弱八股专题 + Hot100 三刷最后 30 题（**第 3 轮收官！**） |
| **01/14–01/15** | 周四～周五·工作日 | **双项目 20 道高频追问脱稿快答演练**（[EF-00](notes/echoframe-book/00-knowledge-map.md) 10 题 + [PP-00](notes/paperpilot-book/00-knowledge-map.md) 10 题）+ 简历逐字打磨 | 启动 **Hot100 第 4 轮**（高频错题 + Top 30 限时 15 分钟手撕，每日 5～8 题） |
| **01/16** | **周六·周末** | **🔥 第 2 轮全真压力模拟面试（60 分钟）**：侧重并发/宕机故障推演 + PaperPilot 深挖 + 独立设计题拷打 + 限时手撕 Hard/高频 Medium | 对比 01/10 确认失分项显著收敛 + Hot100 错题手撕 |
| **01/17** | **周日·周末** | **二轮失分清仓 + 考前八股速刷**：用 12 篇八股文末「一页纸速记表」通刷全部 323 题锚点，只回翻 3 秒卡壳的题 | 速记表自测 01~06 篇 + Hot100 错题手撕 |
| **01/18–01/19** | 周一～周二·工作日 | **八股速记表收官 + 最终缓冲日**：速记表自测 07~12 篇；清空看板所有到期复验盲区 | 速记表自测 07~12 篇 + Hot100 Top 30 手撕 |
| **01/20** | 周三·工作日 | **🔥 第 3 轮全真终面/综合模拟（45～60 分钟）**：跨项目对比 + 开放系统设计 + 反问环节演练 | 记录最终表现与微调点 + Hot100 高频手撕 |
| **01/21–01/22** | 周四～周五·工作日 | **投递物料 100% 就绪**：导出最终两版 PDF 简历（核对排版/链接/无错别字）、整理目标大厂部门与内推渠道、轻松过一遍速记表 | 轻量保持每日 5 题手感，早睡养精蓄锐 |
| **01/23** | **周六·投递日** | **🚀 正式投递字节 / 阿里 / 美团 / 腾讯日常实习** | 记录投递进度与每场真实面试复盘 + 保持每日 5 题手感 |

---

## 三、结业硬标准（满足即可自信投递）

1. **项目深度**：7 个 P0 模块（`EF-5/1/2/3`、`PP-1/2/3`）全部稳固 **L3+/L4**，3 个 P1 模块（`EF-4/PP-4/PP-5`）达 **L3**；完成 1 份经审查的独立设计题《客户端重试幂等》；未达 L3 的内容绝不写进简历。
2. **高频八股**：[notes/bagu/](notes/bagu/README.md) 12 篇共 323 题中，所有 `★★★` 必背题可脱稿流畅作答并自然引向双项目源码，`★★` 高频题与深挖要点无明显硬伤。
3. **算法手感**：Hot100 完成 **3 轮完整刷题 + 10 天高频错题/Top 30 限时手撕**，常见树 / 链表 / 双指针 / 滑窗 / 二分 / DP 中等题 15 分钟内稳出 Bug-free Java 代码并清晰口述。
4. **实战检验**：完成 **3 轮全真模拟面试**（7 维评分：业务 10 / 源码 20 / 并发一致 15 / 八股基础 20 / 方案设计 10 / 算法 15 / 表达 10），失分项全部复验清零。
