# 跨设备接续

先读取 [进度看板](STUDY_PROGRESS.md)，按 [协作规范](AGENTS.md) 复验到期问题，再对照 [40 天日程](STUDY_PLAN.md) 和 [简历候选](RESUME_TARGETS.md) 继续。实际完成情况只维护在看板。

## 核心学习文档入口

- [EchoFrame 深度教材（7 篇）](notes/echoframe-book/README.md)
- [PaperPilot 深度教材（6 篇）](notes/paperpilot-book/README.md)
- [大厂高频八股可直接背诵版（12 篇 · 323 题）](notes/bagu/README.md)
- [力扣 Hot100 全题精讲与同类题（17 专题 · 100 题）](notes/hot100/README.md)
- [工程审查与独立设计题](notes/engineering-review.md)

## 首次恢复（学校电脑 / 新设备）

```bash
git clone https://github.com/haloerkay/project.git study-workspace
cd study-workspace
git clone https://github.com/blackirlsama/EchoFrame
git clone https://github.com/boluodaixue/paperpilot

# 锁定到与全套教材行号一致的源码基线（防止上游继续提交导致行号漂移）
git -C EchoFrame checkout c278e7e
git -C paperpilot checkout dcfb2360951f4fd72b6230bf04308376f9ccf432

# 核对代码树哈希（EchoFrame 必须为 694bf26b...）
git -C EchoFrame rev-parse HEAD HEAD^{tree}
git -C paperpilot rev-parse HEAD
```

## 静态审查与教材源码基线（2026-12-15 核对）

- **EchoFrame**：远程基线 `c278e7e`（tree `694bf26b37cea7afcb025cd26f7a26a3db6b4e06`）。注：上游于 2026-12-15 重写了 Git 历史（加入空提交 backfill），导致远程 `c278e7e` 与公司机旧本地 `8a93bae` 无共同祖先，但**两者的代码树完全相同**，所有教材、八股与看板标注的源码行号均 100% 通用。新设备请直接 `checkout c278e7e`。
- **paperpilot**：`dcfb2360951f4fd72b6230bf04308376f9ccf432`。

根仓库 `.gitignore` 忽略两个源码目录。若日后需要跟随上游新版，按方法名重定位并更新行号。源码相对链接在本地克隆两个项目后即可直接点击跳转。历史笔记仅供提问和实验口径参考。

## 日常接续

在工作区干净时先运行 `git pull --ff-only`。学习或打卡结束后用 `git status --short` 和 `git diff` 检查，按路径暂存本次更新，核对 `git diff --cached` 后提交并推送。
