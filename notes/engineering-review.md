# 双项目工程审查与独立设计题

2026-12-13 同步。依据 [源码基线](../HANDOFF.md) 静态阅读，未运行基准或中间件。双项目分别突出 Java 实时通信与可靠写入、Python 递归调度与恢复。建议先对下列边界做口述验收，再决定简历取舍。

## EchoFrame

1. **广播与落库**。[生产者 22–39 行](../EchoFrame/src/main/java/com/orangecode/tianmu/producer/RocketMQProducer.java#L22) 以 SEND_OK 完成 Future。[处理器 184–247 行](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L184) 通过回调和发送队列进入广播。[消费者 64–91 行](../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/RocketMQConsumer.java#L64) 等待写入结果并处理失败项，超时会返回重试。分别推演 Broker 已接收但回调超时、数据库提交后消费确认失败。
2. **事件去重范围**。[处理器第 168 行](../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L168) 为新事件生成 ID。[事务写入 31–87 行](../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L31) 按 ID 和载荷处理重复、冲突与墓碑。区分同一消息重投和客户端重新发起请求，后者可能获得不同 ID。有序加锁降低竞争风险，不能据此承诺无死锁。
3. **分页和缓存**。[BulletWindows.read 第 16–33 行](../EchoFrame/src/main/java/com/orangecode/tianmu/application/BulletWindows.java#L16) 按 60 秒播放区间查询，取 501 条判断下一页，每页最多 500 条，游标为播放时间和弹幕 ID。仅第一页写 Redis，TTL 10 分钟。解释版本在查询中途变化时如何处理。
4. **热点查询成本**。[videoDetail 第 198–219 行](../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198) 在 Redis 版本判断前已查询视频记录并更新播放次数。推演热点行竞争，以及异步汇总引入的延迟和恢复问题。

## PaperPilot

5. **预算作用域**。[架构说明第 64 行](../paperpilot/docs/ARCHITECTURE.md#L64) 还包含全树时间、重试和根节点合成限制。按 [申请第 338–395 行](../paperpilot/src/research/research_blackboard.py#L338) 与 [释放第 507–554 行](../paperpilot/src/research/research_blackboard.py#L507) 推演两个子任务同时申请、重复申请、部分消耗和重复释放，解释受保护额度。
6. **崩溃与可见性**。[S2 第 58–70 行](../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58) 说明入口发布前外部搜索可能看到部分叶文件。[Writer 第 2237–2262 行](../paperpilot/src/research/vault_writer.py#L2237) 结合入口状态、标记和文件复核处理冲突与完成。区分单文件原子操作、多文件恢复与外部读者可见性。

## 独立设计候选（尚未实现）

首选客户端重试幂等。定义用户、请求 ID 和载荷之间的约束，画出首次提交、并发重试、回调超时与结果复用流程。比较数据库唯一键与缓存方案，明确幂等记录失效时间和消息发送结果未知时的处理。备选为播放计数批量汇总，或多用户预算公平调度。

验收产物包括时序图、表结构或状态机、关键代码、故障矩阵与设计取舍。矩阵每行记录故障时点、可见结果、持久状态、重试动作和残留风险。标明哪些是本人设计、哪些已实现、哪些尚未验证。

## 面试材料的实验边界

- [历史压测第 3–30 行](echoframe-history/弹幕链路优化与压测记录.md#L3) 含未提交改动。千连接单房尝试发送 250 条/秒，持续 30 秒，停止后等待 10 秒核对，投递 750 万次，10 个接收连接采样 P95 为 420ms。理论扇出需求不能写成实测网络吞吐。300 档 P95 升至 4016ms。
- [项目评测第 3、25、77 行](../paperpilot/experiments/drbench2/README.md#L3) 使用 10 题子集和 DeepSeek Judge，按召回、分析、呈现分别加权 75%、17%、8%，结果 42.70%。仅按项目公开口径引用。
