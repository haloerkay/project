# 12 月 12 日学习仓库复盘与建议排期

> 12/12 首轮评估存档。下文日期、行号和日程对应修订前版本。执行请使用 [现行计划](../STUDY_PLAN.md) 和 [补充审查](engineering-review.md)。

目标仍为 2027-01-08 投递。以下根据已记录进度排期，未打卡的学习量未知。完成情况统一回填 [学习看板](../STUDY_PROGRESS.md)。

## 先解决三个会影响投递的问题

1. **日历与验收脱节。** [原计划](https://github.com/haloerkay/project/blob/dc2ce1552d05232cf5b73e8fe88c69e56a399945/STUDY_PLAN.md#L27) 12/12 进入 EF-2，[看板](https://github.com/haloerkay/project/blob/dc2ce1552d05232cf5b73e8fe88c69e56a399945/STUDY_PROGRESS.md#L12) 仍在 EF-5 待验收。12/08 至 01/08 含首尾共 32 天，01/04 至 01/08 占 5 天。建议用日期管理阶段，单独标明缓冲日。每天先看上次未通过的追问。
2. **题量与轮次需要分开。** 从 12/12 到 01/08 含当天共 28 天，每天 10 题共 280 题次。若从零开始且每轮无额外重做，可完成两轮加第三轮 80 题。若此前已有完成记录，按实际题号接续。树 15 题之后从哈希开始，走到树时跳过当轮已完成题。每天记录日期、轮次、题号、独立完成或借助提示、卡点、下一题。首次跨专题当天用剩余 5 个名额进入哈希。
3. **学习目标与个人成果分开记录。** [简历清单](../RESUME_TARGETS.md) 保留 10 条候选。每条补充本人贡献、源码依据、已知边界、是否通过口述。只有读过源码时，用“分析”“梳理”描述实际工作。实现、压测、评测归属按真实经历填写。Java 岗一页初稿建议先选 EF-1、EF-2、EF-3 和 PP-1、PP-2、PP-3，按验收情况替换。

## 简历中优先修订的三处

| 位置 | 核查结果和建议 |
| --- | --- |
| RESUME_TARGETS.md 第 22 行 | [历史记录第 3–9、21–30 行](echoframe-history/弹幕链路优化与压测记录.md#L3) 说明被测版本含未提交改动。单房 1000 连接，尝试发送 250 条/秒持续 30 秒，等待 10 秒后核对，实际与预期投递均为 750 万，10 个接收连接采样 P95 为 420ms。删去“零丢包”。25 万次/秒是理论投递需求。300 档 P95 升至 4016ms，可用来讨论延迟和吞吐的取舍。当前 [广播类第 46–47 行](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L46) 的 100ms、50 条为可配置默认值。 |
| RESUME_TARGETS.md 第 35 行 | [恢复决策第 237–260 行](../paperpilot/src/research/workflow_recovery.py#L237) 根据状态选择动作，执行由调用方负责。可改为“启动时按检查点状态区分运行中任务、待确认任务与终态，分别选择续跑、保留等待或过期处理、保留终态”。[S1 文档第 47 行](../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L47) 描述 SSE 快照和终态回放，避免承诺逐条重播所有中间事件。 |
| RESUME_TARGETS.md 第 38、46 行 | [评测说明第 3、25、77 行](../paperpilot/experiments/drbench2/README.md#L3) 中 42.70% 为项目公开 10 题子集加权分，使用 DeepSeek Judge。若本人未执行评测，建议仅在面试笔记保留该数据，简历写清自己做过的评测分析。 |

## 调整后的日期与验收产物

| 日期 | 内容 | 当段结束时能交出的材料 |
| --- | --- | --- |
| 12/12 | 链路 1，EF-5 | 一张并发三连执行顺序图，回答下方三问 |
| 12/13–16 | 链路 2、3，EF-1、EF-2 各两天 | 脱稿画广播与落库分支，解释慢连接、重复消费、删除后重放 |
| 12/17–19 | 链路 4，EF-3、EF-4 分开验收，补接口边界 | 一例乱序同步，一例上传租约过期，完成 Java 项目简历初稿 |
| 12/20–23 | 链路 5，PP-1 | 用一次递归任务讲清调度、四维预算和终止条件 |
| 12/24–26 | 链路 6，PP-2、PP-3 分开验收 | 工作流恢复状态表和文件发布前后宕机推演 |
| 12/27–29 | 链路 7、8，PP-4、PP-5 | 检索降级路径、评测口径、一页增强方案及评审意见，标明尚未实现 |
| 12/30–01/01 | 两项目整合与补缺 | 一页简历，每条可追到本人贡献和代码。预留一天补未通过项 |
| 01/02–05 | 01/02 和 01/05 各模拟 45 分钟 | 两轮之间复盘错题，补 JVM、Linux、HTTPS，复问薄弱项 |
| 01/06–08 | 复验、岗位裁剪和投递 | 01/06 缓冲，01/07 核对简历，01/08 投递 |

每天保留 10 题和一组项目相关八股。前两天记下刷题、源码、口述各耗时。若连续超时，先缩减扩展方案细节和简历候选条数，保留源码验收和模拟面试。

## 今天的 EF-5 阅读卡

1. [JWTInterceptor.java 第 45–71 行](../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45) 与 [SessionAuthentication.java 第 13–22 行](../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13) 追踪请求身份如何确定。
2. [VideoServiceImpl.java 第 198–222、270–307 行](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198) 画出详情查询的分支和回源条件。
3. [VideoServiceImpl.java 第 345–434 行](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L345) 对照 [business-schema.sql 第 29、46、70 行](../EchoFrame/deploy/site/business-schema.sql#L29)，圈出事务、唯一约束、扣币条件和失败出口。

合上代码后自测，先不看答案。

- JWT 仍在有效期内，Redis 中已换成新令牌，旧请求走到哪里停止？
- 两个相同三连请求同时通过 exists 检查，后写入的一方会发生什么？用户看到什么？
- 用户只剩一枚硬币，同时给两个不同视频三连。哪一步决定扣币成败？失败事务中此前成功的写入如何处理？

## 文件维护约定建议

- AGENTS.md 保留稳定规则。STUDY_PLAN.md 管日历，STUDY_PROGRESS.md 独占动态状态，RESUME_TARGETS.md 的状态列改成验收记录链接。HANDOFF.md 保留恢复命令和看板入口，删除过期的“今天刷哪十题”提示。
- 每次验收在看板记录“日期 / 靶子 / 读过的行号 / 脱稿复述 / 三层追问通过情况 / 盲区 / 复验日期 / 下一步”。没做过的项目留空。
- 两个源码目录均被根仓库忽略。此次抽查版本为 EchoFrame `8d62935184fbbb77ba423d8181f2e3ba1c301053`，paperpilot `dcfb2360951f4fd72b6230bf04308376f9ccf432`。换机后分别运行 `git -C EchoFrame rev-parse HEAD`、`git -C paperpilot rev-parse HEAD`。版本变化时按方法名重新定位并更新行号。
