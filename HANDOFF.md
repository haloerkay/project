# 跨设备交接文档（公司电脑 → 自己/学校电脑）

> **交接时间**：2026-12-09 18:00  
> **目标日期**：2027-01-08（大厂后端日常实习投递）  
> **个人学习仓库**：`https://github.com/haloerkay/project`

---

## 一、在自己电脑上 1 分钟恢复工作区

打开终端，找一个干净目录执行以下 4 行命令（两个开源仓库已在 `.gitignore` 中排除，单独克隆即可）：

```bash
git clone https://github.com/haloerkay/project.git study-workspace
cd study-workspace
git clone https://github.com/blackirlsama/EchoFrame
git clone https://github.com/boluodaixue/paperpilot
```

然后用 **Orca** 打开 `study-workspace` 目录。由于根目录已配置 `AGENTS.md`，**Antigravity、OpenCode Go、Codex** 打开后会自动读取同一套规则，无需重新解释背景。

---

## 二、当前已完成进度（截至 2026-12-09）

1. **三 Agent 协作体系与计划已全部落盘**：
   - `AGENTS.md`：统一协作规范（免本地跑测、定点看行号、每日 10 道 Hot100、严格减法边界、五段式教学与跨设备持久化）。
   - `STUDY_PLAN.md`：30 天（12/08 – 01/08）四阶段完整作战路线。
   - `STUDY_PROGRESS.md`：8 条核心链路 + Hot100 二叉树 15 题起步清单与每日打卡表。
2. **以终为始的「双项目 10 条简历靶子」已定稿**：
   - `RESUME_TARGETS.md`：包含去 AI 味、去内部类名的**专业技能栏 + EchoFrame 5 条 + PaperPilot 5 条**优质简历表述、面试口径防穿帮提示，以及 10 条对应的精确源码映射表。
3. **历史参考资料已提取**：
   - `notes/echoframe-history/`：从 `EchoFrame` Git 历史找回的 2026-03 `面试拷打/` 12 篇（仅作提问目录，不作代码事实）及 2026-11 `弹幕链路优化与压测记录.md`。
4. **首条链路已完成精讲**：
   - **EF-5（链路 1：EchoFrame 全局架构、17 张核心表、统一鉴权与高并发互动防重）** 已完成五段式精讲与行号标注，待你亲眼阅读关键源码并做追问验收。

---

## 三、回到自己电脑后，直接发给 3 个 Agent 的开场白

### 1. 给 Antigravity（主讲 & 验收）
- 如果先消化 **EF-5**（鉴权与高并发互动）并回答追问：
  > `请读取 HANDOFF.md、RESUME_TARGETS.md 和 STUDY_PROGRESS.md，我已经看过 EF-5 的源码了，现在开始复述和追问验收。`
- 如果直接开讲最硬核的 **EF-1**（Netty 高并发弹幕广播）：
  > `请读取 HANDOFF.md、RESUME_TARGETS.md 和 STUDY_PROGRESS.md，按五段式开讲 EF-1（高并发弹幕广播 · Netty），精确标出我需要亲眼看的源码行号。`

### 2. 给 OpenCode Go（八股深挖 & 每日 10 道 Hot100）
> `请读取 AGENTS.md 和 STUDY_PROGRESS.md，今天陪我刷 Hot100 二叉树专题前 10 题（94/104/226/101/543/102/108/98/230/199），并顺带深挖我当前链路的后端八股。`

### 3. 给 Codex（极难并发/锁/状态机剖析 & Code Review）
> `请读取 AGENTS.md 和 RESUME_TARGETS.md，有硬核并发细节或方案设计时再切你协助剖析。`

---

## 四、每次学完同步命令（保持两台电脑一致）

```bash
git add .
git commit -m "progress: 完成 XX 靶子验收与当日 Hot100 打卡"
git push
```
