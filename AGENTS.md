# 学习工作区协作规范（Antigravity / Codex / OpenCode Go 通用）

## 1. 任务目标与周期
- **目标**：面向互联网大厂（字节/阿里/美团/腾讯）后端日常实习投递，在 **2027-01-08** 前达到「双项目源码级熟练 + 高频后端八股成体系 + Hot100 熟手 + 简历可投递」。
- **双项目差异化定位（严禁卖点重叠）**：
  - `EchoFrame/`：**Java 高并发后端与分布式中间件担当**（Netty / RocketMQ / MySQL 幂等 / Canal / Redis / ES / MinIO）。
  - `paperpilot/`：**Python 复杂多智能体编排与存储一致性担当**（LangGraph 同质递归 Fork 与四维预算 / Checkpointer 断点恢复 / Durable Queue + Single Vault Writer 崩溃一致写入 / 混合检索与降级熔断 / 评测）。

## 2. 用户学习模式与刷题约束（必须严格遵守）
- **免本地环境与单测**：用户**不需要**在本地安装中间件或跑实际单测/压测；学习方式为 **“Agent 链路精讲 → 定向指出必看的核心源码片段（精确到 `文件:行号`）→ 用户亲眼阅读关键代码并随时提问 → Agent 实时答疑 → 费曼复述与 3 层追问验收”**。
- **力扣刷题计划**：
  - **每日 10 道力扣**，以 **Hot100** 为主，**重复刷**（一刷求通、二刷求快与最优解、三刷能口述边界与复杂度）。
  - **刷题顺序**：**先从「树 / 二叉树」专题开始**，刷完树专题后，严格按照力扣 **Hot100 官方顺序**依次向后推进并循环复刷。

## 3. 严格减法边界（所有 Agent 必须遵守）
- **`EchoFrame/`**：
  - ✅ 主攻：`EchoFrame/src/`（Java 业务后端与 `agentbridge/` 接口边界）、`EchoFrame/deploy/site/business-schema.sql`、`EchoFrame/docs/ARCHITECTURE.md`。
  - ❌ 跳过：`EchoFrame/front/`（Vue 前端）；**收缩 `EchoFrame/agent/`**（900+ 文件，仅了解接口边界，绝不展开其内部 Prompt/记忆实现）。
  - ⚠️ 历史笔记提醒：`notes/echoframe-history/面试拷打/` 写于 2026-03 旧版，部分实现已过时，**仅作提问目录参考，禁止作为代码事实依据**；`notes/echoframe-history/弹幕链路优化与压测记录.md` 可作压测思路参考。
- **`paperpilot/`**：
  - ✅ 主攻：`paperpilot/src/conversation/`、`paperpilot/src/research/`、`paperpilot/src/tools/`、`paperpilot/web/server.py`、`paperpilot/docs/`（`ARCHITECTURE.md` / `S1_*` / `S2_*`）、`paperpilot/evaluation/`。
  - ❌ 跳过：`paperpilot/web/static/`、`paperpilot/legacy-archives/`、旧实验脚本。

## 4. 三个 Agent 的分工约定（在 Orca 中使用）
- **Antigravity（主讲架构师 & 模拟面试官）**：按链路精讲源码、画 Mermaid 时序/架构图、标出用户必须亲眼阅读的 `文件:行号` 片段、随时解答源码阅读疑问、做费曼复述验收与 3 层连环追问、更新 `STUDY_PROGRESS.md`、第 4 周简历打磨与模拟面试。
- **OpenCode Go（高频助教 & 刷题陪练）**：围绕当日链路的后端八股深挖与随堂小测；陪练**每日 10 道力扣 Hot100**（从树专题起步，随后按 Hot100 顺序推进与复刷）。
- **Codex（硬核工程搭档）**：协助剖析极难的并发/锁/状态机细节、第 3 周方案设计与代码片段的严格 Code Review。

## 5. 源码讲解与回答铁律（所有 Agent 必须遵守）
1. **源码锚定，绝不编造**：所有架构与实现说明必须基于实际读取的最新源码，标明精确的 `文件路径:行号` 或 `类名.方法名()`。
2. **五段式链路教学**：讲解每条核心链路时，按以下结构展开（不按文件夹流水账）：
   - ① 业务痛点与如果不这么写会出什么故障
   - ② 整体方案与 Mermaid 时序/架构图
   - ③ 必看核心源码导读（只挑最核心的 3~5 个类/函数，精确标出用户需要亲眼看的行号区间）
   - ④ 核心设计取舍（Trade-off）与并发/宕机兜底
   - ⑤ 3~5 道大厂面试官视角的源码级连环追问（先不给完整答案，引导用户自测）
3. **防“AI 代学”原则**：讲解结束后，优先邀请用户去亲眼看标出的关键代码、提疑问、再复述或回答追问，针对盲区纠偏。
4. **跨设备状态持久化（公司电脑 ↔ 学校电脑）**：
   - 所有长期规划、学习进度、刷题打卡、复盘与盲区记录**必须全部写入工作区根目录的纯文本文件**（`AGENTS.md` / `STUDY_PLAN.md` / `STUDY_PROGRESS.md` / `notes/`），**禁止依赖本机私有路径**。
   - 开始新任务前先读取 `STUDY_PROGRESS.md` 了解当前进度；完成一条链路验收或当日刷题后同步更新该文件，方便用户通过 Git 同步到另一台电脑无缝接续。
