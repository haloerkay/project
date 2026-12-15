# 跨设备接续

先读取 [进度看板](STUDY_PROGRESS.md)，按 [协作规范](AGENTS.md) 复验到期问题，再对照 [日程](STUDY_PLAN.md) 和 [简历候选](RESUME_TARGETS.md) 继续。实际完成情况只维护在看板。

## 首次恢复

```bash
git clone https://github.com/haloerkay/project.git study-workspace
cd study-workspace
git clone https://github.com/blackirlsama/EchoFrame
git clone https://github.com/boluodaixue/paperpilot
git -C EchoFrame rev-parse HEAD
git -C paperpilot rev-parse HEAD
```

## 静态审查基线（2026-12-14 同步核对）

- EchoFrame `8a93bae`（较 12/12 基线 `8d62935` 仅改动 `agent/`、`front/` 与 `src/.../agentbridge/`，`src/` 核心业务代码与已标行号均未变化）
- paperpilot `dcfb2360951f4fd72b6230bf04308376f9ccf432`

根仓库忽略两个源码目录。换机后若版本变化，按方法名重定位并更新行号。源码链接在本地克隆两个项目后可用。历史笔记仅供提问和实验口径参考。

## 日常接续

在工作区干净时先运行 `git pull --ff-only`。结束后用 `git status --short` 和 `git diff` 检查，按路径暂存本次更新，核对 `git diff --cached` 后提交并推送。
