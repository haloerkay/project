# 学习进度看板

目标投递日 **2027-01-23**（40 天冲刺） · [40 天日程](STUDY_PLAN.md) · [验收规范](AGENTS.md) · [简历候选](RESUME_TARGETS.md) · [换机指南](HANDOFF.md)

**四大核心学习文档入口**：
- 📘 [EchoFrame 深度教材（7 篇 · 含知识地图）](notes/echoframe-book/README.md)
- 📗 [PaperPilot 深度教材（6 篇 · 含知识地图）](notes/paperpilot-book/README.md)
- 📙 [大厂高频八股可直接背诵版（12 篇 · 323 题）](notes/bagu/README.md)
- 📕 [力扣 Hot100 全题精讲与同类题（17 专题 · 100 题）](notes/hot100/README.md)

---

## 当前任务

截至 **2026-12-15**（距 2027-01-23 投递剩 **40 天**）：四套核心学习资料已全部建齐；实际进度为 `EF-5` 已完成讲解（`L1`），尚未完成本人源码阅读与作答验收，其余 9 项为 `L0`；算法与八股尚无打卡记录。

**今日最小破冰闭环（先动起来，工作日目标 L2）**：
1. **项目（50 min）**：先花 10 分钟扫 [EchoFrame 知识地图](notes/echoframe-book/00-knowledge-map.md)，再读 [EF-5 阅读卡](notes/2026-12-12-workspace-review.md#今天的-ef-5-阅读卡) 圈出的 3 处源码，在对话里回答那 3 题 → 将 `EF-5` 从 `L1` 推进到 **`L2`**；
2. **八股（30 min）**：背诵 [04-spring.md](notes/bagu/04-spring.md) 前 10 道 `★★★` 必背题并在第四节打卡；
3. **算法（90 min）**：配合 [01-binary-tree.md](notes/hot100/01-binary-tree.md) 按「10 分钟熔断法」完成 Hot100 二叉树前 10 题（`94~199`）并回填第二节打卡表。

---

## 一、双项目 10 靶子统一验收表（统一采用 `EF-x` / `PP-x` 编号）

> 严格按 [AGENTS.md](AGENTS.md) 执行：只有本人确认亲眼阅读源码或实际作答后才允许升级等级（**工作日冲 L2，周末/元旦集中冲 L3/L4**）。建议首次通过后第 1、3、7、14 天复验盲区。

| 模块 | 优先级 | 对应教材 | 目标等级 | 已达等级 | 阅读与复述证据（读过行号/日期） | 三层追问与故障推演 | 盲区与复验日 |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **EF-5** | P0 | [EF-02 鉴权缓存三连](notes/echoframe-book/02-auth-cache-and-triple-action.md) | L4 | **L1** | | | |
| **EF-1** | P0 王牌 | [EF-03 Netty弹幕广播](notes/echoframe-book/03-netty-danmaku-broadcast.md) | L4 | L0 | | | |
| **EF-2** | P0 王牌 | [EF-04 RocketMQ与幂等落库](notes/echoframe-book/04-rocketmq-mysql-idempotency.md) | L4 | L0 | | | |
| **EF-3** | P0 | [EF-05 Canal与Redis/ES一致](notes/echoframe-book/05-canal-redis-es-consistency.md) | L4 | L0 | | | |
| **EF-4** | P1 | [EF-06 MinIO分片与Range](notes/echoframe-book/06-minio-chunked-upload-and-range.md) | L3 | L0 | | | |
| **PP-1** | P0 王牌 | [PP-02 递归Agent与四维预算](notes/paperpilot-book/02-recursive-agent-graph-and-budget.md) | L4 | L0 | | | |
| **PP-2** | P0 | [PP-03 工作流断点恢复](notes/paperpilot-book/03-workflow-checkpoint-recovery.md) | L4 | L0 | | | |
| **PP-3** | P0 王牌 | [PP-04 单写者崩溃一致存储](notes/paperpilot-book/04-single-vault-writer.md) | L4 | L0 | | | |
| **PP-4** | P1 | [PP-05 上半：压缩与引用审计](notes/paperpilot-book/05-context-retrieval-and-evaluation.md) | L3 | L0 | | | |
| **PP-5** | P1 | [PP-05 下半：混合检索与评测](notes/paperpilot-book/05-context-retrieval-and-evaluation.md) | L3 | L0 | | | |

> 完整靶子与源码行号、八股联动索引详见：[EchoFrame 知识地图](notes/echoframe-book/00-knowledge-map.md) · [PaperPilot 知识地图](notes/paperpilot-book/00-knowledge-map.md) · [简历候选清单](RESUME_TARGETS.md)。

---

## 二、力扣 Hot100 每日 10 题刷题进度（树专题起步 → 官方顺序 4 轮复刷）

- **精讲手册**：[notes/hot100/README.md](notes/hot100/README.md)（17 专题 100 题全覆盖，含 Java 17 最优解、同类题与 30s 口述模板）
- **当前阶段**：`第 1 轮 · 起始专题：二叉树（Hot100 共 15 题）`
- **评级标准**：`A` 独立最优 · `B` 独立可优化 · `C` 需提示 · `D` 看精讲后独立重写 · `E` 仍未掌握

### 起始专题：二叉树（15 题，对照 [01-binary-tree.md](notes/hot100/01-binary-tree.md)）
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
`哈希(3)` → `双指针(4)` → `滑动窗口(2)` → `子串(3)` → `普通数组(5)` → `矩阵(4)` → `链表(14)` → `图论(4)` → `回溯(8)` → `二分查找(6)` → `栈(5)` → `堆(3)` → `贪心(4)` → `动态规划(10)` → `多维动态规划(5)` → `技巧(5)`

### 每日刷题打卡表

| 日期 | 轮次 | 题号与等级 | 独立数及耗时 | 卡点与复刷日期 | 下一题 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| 2026-12-15 | 第 1 轮 | *(待打卡)* | | | 94. 二叉树的中序遍历 |

---

## 三、高频八股背诵与复验记录（对照 [notes/bagu/README.md](notes/bagu/README.md)，共 323 题）

> 第 1 轮优先背完所有 `★★★` 必背题（约 150 题），第 2 轮补 `★★` 与深挖追问，第 3 轮刷一页纸速记表。每次只回填实际抽查/背诵过的题目。

| 专题（题数） | 对应背诵文档 | 一轮 `★★★` 进度 | 二轮深挖进度 | 盲区与复验日 |
| :--- | :--- | :---: | :---: | :--- |
| 01 Java 基础与集合（28） | [01-java-basics-collections.md](notes/bagu/01-java-basics-collections.md) | 0 | 0 | |
| 02 JUC 并发编程（27） | [02-juc-concurrency.md](notes/bagu/02-juc-concurrency.md) | 0 | 0 | |
| 03 JVM 底层与调优（26） | [03-jvm.md](notes/bagu/03-jvm.md) | 0 | 0 | |
| 04 Spring / MyBatis / 鉴权（27） | [04-spring.md](notes/bagu/04-spring.md) | 0 | 0 | |
| 05 MySQL InnoDB（30） | [05-mysql.md](notes/bagu/05-mysql.md) | 0 | 0 | |
| 06 Redis 核心原理（29） | [06-redis.md](notes/bagu/06-redis.md) | 0 | 0 | |
| 07 RocketMQ / MQ（25） | [07-mq-rocketmq.md](notes/bagu/07-mq-rocketmq.md) | 0 | 0 | |
| 08 分布式 / Canal / ES / MinIO（27） | [08-distributed-search-storage.md](notes/bagu/08-distributed-search-storage.md) | 0 | 0 | |
| 09 计算机网络（27） | [09-network.md](notes/bagu/09-network.md) | 0 | 0 | |
| 10 OS / IO / Netty（27） | [10-os-io-netty.md](notes/bagu/10-os-io-netty.md) | 0 | 0 | |
| 11 Python 后端与并发（24） | [11-python-backend.md](notes/bagu/11-python-backend.md) | 0 | 0 | |
| 12 AI Agent 与 RAG（26） | [12-ai-agent-rag.md](notes/bagu/12-ai-agent-rag.md) | 0 | 0 | |

---

## 四、独立设计、简历与模拟面试里程碑

- [ ] 01/02–01/03 完成必做独立设计《客户端重试幂等》并通过 Codex 审查
- [ ] 01/03 核对填完 [RESUME_TARGETS.md](RESUME_TARGETS.md) 第三节「个人贡献表」全部 10 行
- [ ] 01/08 产出 Java 岗 / AI 后端岗两版一页纸简历初稿（仅保留 L3+ 条目）
- [ ] 01/10 第 1 轮全真大厂一面模拟（60 分钟）
- [ ] 01/16 第 2 轮全真压力模拟面试（60 分钟）
- [ ] 01/20 第 3 轮全真终面/综合模拟（45～60 分钟）
- [ ] **2027-01-23 正式投递字节 / 阿里 / 美团 / 腾讯日常实习**

| 日期 | 范围 | 评分 / 失分或设计取舍 | 证据与复验结果 |
| :--- | :--- | :--- | :--- |
| 待记录 | | | |
