# UI 验证

用单个 worker 在真实的浏览器里验证 UI 行为。给 PR 打上
`needs-ui-check` 标签，worker 就会运行你的应用、实际操作这次变更，并贴出
可视化证据。给 issue 打上 `needs-repro` 标签，它就会复现一个
被报告的 bug，做法一样。

## 文件结构

```text
ui-verification/
├── factory.yaml                             # 仓库、别名和 Warp Agent 默认值
├── workers/
│   └── verifier/worker.md                   # 唯一的一个 foreman worker，运行应用并采集证据
├── automations/
│   ├── pr-needs-ui-check/automation.md      # PR 带上 needs-ui-check 标签时触发
│   └── issue-needs-repro/automation.md      # issue 带上 needs-repro 标签时触发
└── runners/
    └── linux-app.yaml                       # Linux 沙箱（4 vCPU、8 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **内置浏览器和 Computer Use**：`model: auto` 选的是 Warp Agent
  harness，它的云端沙箱默认自带 Chromium 和 Playwright，
  不需要额外的工厂文件字段。受支持的第三方 harness
  （Claude Code、Codex 和 Pi）在云端运行时也支持 Computer Use。
- **两种验证模式**：`pr-needs-ui-check` 检查 PR 的 UI
  改动；`issue-needs-repro` 复现一个被报告的 issue。
- **可视化证据**：worker 在运行过程中采集截图和录屏，
  并在 PR 或 issue 上的评论里贴出它们的链接。

## 定制示例

做下面这些改动之前，先把整个 `ui-verification` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml` 里的 `acme/webapp`，连同
   `automations/` 下两个 automation 里的一起换成你的仓库。
2. 把 `runners/linux-app.yaml` 里的 `dockerImage` 换成一个能运行
   你的应用的镜像（浏览器由沙箱提供，和镜像无关）。
3. 如果你们团队用的标签不同，把触发器里的 `needs-ui-check` 和 `needs-repro`
   换成你们的。
4. 在仓库里写明怎么启动你的应用，这样 worker 才能
   可靠地把它启动起来。
