# Issue 到 PR

把来自 Slack、Linear 和 GitHub 的请求，路由到多个仓库，
中间经过分诊、可选的规格文档、实现、独立评审和
合并验证。这个示例在标准的软件开发
角色之上，增加了一个专门针对 iOS 仓库的 macOS worker、自定义技能、
多个 runner 和自动化 scorer。

Warp 自带的默认 blueprint，见
[`warp-default-blueprint`](../warp-default-blueprint)。

## 文件结构

```text
sdlc-issue-to-pr/
├── factory.yaml                                         # 仓库、集成、默认值和 blueprint
├── workers/
│   ├── foreman/worker.md                                # 处理接收、交付、关卡和合并验证
│   ├── triage/worker.md                                 # 调查 bug 和范围（model: auto-efficient）
│   ├── spec/worker.md                                   # 在草稿 PR 里提交规格文档，等人批准
│   ├── implementer/                                     # 在 linux-build 上实现非移动端的变更
│   │   ├── worker.md
│   │   └── skills/testing-standards/SKILL.md            # 只有 implementer 能用的测试技能
│   ├── mobile-build/worker.md                           # 在 macos-build 上实现并测试 acme/ios-app
│   └── reviewer/worker.md                               # 独立评审 PR（model: auto-genius）
├── automations/
│   ├── slack-app-mentions/automation.md                 # Slack 里有人 @ 提及时触发
│   ├── slack-dms/automation.md                          # 收到 Slack 私信时触发
│   ├── linear-agent-sessions/automation.md              # 有 Linear agent 会话时触发
│   ├── github-mention-assign/automation.md              # 带标签的 GitHub issue 有人提及或被指派时触发（非 iOS 仓库）
│   └── github-pr-closed-or-merged/automation.md         # PR 关闭或合并时，核对全部 3 个仓库的合并状态
├── skills/
│   └── repository-conventions/SKILL.md                  # 所有 worker 都会加载的共享仓库约定
├── scorers/
│   ├── task-compliance/scorer.md                        # 给 implementer 的运行分类（已启用 selfImprovement）
│   └── review-quality/scorer.md                         # 给 reviewer 的运行分类
└── runners/
    ├── linux-standard.yaml                              # 4 vCPU、8 GB 内存、ubuntu:24.04（默认）
    ├── linux-build.yaml                                 # 8 vCPU、16 GB 内存、golang:1.24-bookworm
    └── macos-build.yaml                                 # 6 vCPU、14 GB 内存、macos/aarch64
```

## 工作原理

`factory.yaml` 里的 blueprint 协调八个阶段：`intake`、`triage`、
`spec`、`implement`、`mobile-build`、`review`、`handoff` 和 `completion`
（见 [Open Factory Spec 的 blueprint 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/blueprints.md)，
了解可移植的 blueprint 格式）。

- **路由与人工关卡**：如果原因和范围已经清楚，工作会直接跳到 `spec`、`implement` 或
  `mobile-build`。有人提出要求时，或者工作量大或者含糊时，会先做规划，
  并停在 `spec-review`，等人
  批准已提交的规格文档。评审中需要做产品抉择的发现
  会停在 `human-decision`。已交付的 PR 会停在 `handoff-decision`，
  直到有人要求修订、取消或者合并；`completion` 会核实
  每一个必需的 PR 都已合并（只关闭而不合并不算
  完成）。
- **每个 worker 自己的模型和 runner**：`triage` 用 `auto-efficient`，
  `reviewer` 用 `auto-genius`，这样评审用的模型就不同于
  `implementer`。`linux-standard` 负责写文字和分诊的阶段；`linux-build`
  负责编译 Go 服务；`macos-build` 在一台 macOS 虚拟机上构建并测试 `acme/ios-app`
  （macOS runner 用可选的 `mac.version`
  代替 `dockerImage`，并且只在 `aarch64` 上运行）。
- **按作用域加载的技能**：`skills/` 下的技能每个 worker 都会加载；
  `workers/<name>/skills/` 下的技能只有那个 worker 才会加载。
- **GitHub 接收过滤器**：`github-mention-assign` 监听 `acme/api-service`
  和 `acme/webapp`（不包括 `acme/ios-app`），并把 `mentioned` 和
  `assignees`（`[warp, warp-factory]`）与 `labels: ["factory:Acme"]` 用 AND 组合起来：
  条目必须先带上工厂标签，之后一次提及或指派
  才会触发运行。
  `github-pr-closed-or-merged` 监听全部三个仓库里带标签的
  PR，这样 iOS 的 PR 在合并时也会得到核实。

## 定制示例

做下面这些改动之前，先把整个 `sdlc-issue-to-pr` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service` 和 `acme/webapp` 在 `factory.yaml`、两个 GitHub
   automation 以及 `linux-build` 的设置命令里的出现处，换成你的仓库。
2. 把 `acme/ios-app` 在 `factory.yaml`、`workers/mobile-build/worker.md`
   和 `automations/github-pr-closed-or-merged/automation.md` 里的出现处换掉（或者，如果你没有
   macOS 方面的工作，就把 `workers/mobile-build/`、`runners/macos-build.yaml`、`ios-app` 的各个条目，
   以及 blueprint 里全部 `mobile-build` 分支一起
   删掉）。
3. 在 `factory.yaml` 里设置 `alias`，并把 `"factory:Acme"` 在两个 GitHub
   automation 里改成 `"factory:<your-alias>"`。
4. 把 Slack 和 Linear 连接到你的 Warp 团队，或者把其中任何一个集成
   连同它的 automation 一起删掉。
5. 把 `skills/repository-conventions/SKILL.md` 和
   `workers/implementer/skills/testing-standards/SKILL.md` 换成你们真实的
   约定。
6. （可选）收窄 `automations/linear-agent-sessions/automation.md`，加上
   `teams`、`projects`、`labels` 或 `keywords`（应用按名称过滤的过滤器之前要先连接 Linear，
   比如 `teams` 或 `projects`）。

### 改用 Jira 而不是 Linear

这个示例用的是 Linear，不过一个工厂可以接入 Jira、Linear，或者两者都接。
要把这个示例改成 Jira：

1. 把 `- type: linear` 换成 `- type: jira`，在 `factory.yaml` 里（如果两个跟踪系统都用，
   就两个条目都保留）。
2. 添加一个 `jira` / `agent_session_created` automation，用
   `project_keys` 过滤。如果你准备完全改用 Jira，就删掉 `automations/linear-agent-sessions/`；
   如果两个跟踪系统都用，就留着它。
3. 更新 `triage` 阶段和 `workers/triage/worker.md` 里对跟踪系统的引用。

这个示例保留了自己的内联 blueprint，用来说明一个自定义的八阶段图，
带有一条专门的 macOS 移动端构建分支。如果你想用 Warp 维护的
流程，又不想自己维护阶段提示词，可以从 `warp/core@^1` 起步，见
[`examples/warp-default-blueprint`](../warp-default-blueprint) 或
[`examples/core-blueprint-params`](../core-blueprint-params)。

想了解对人写的 PR 做咨询性评审，见
[`code-review-only`](../code-review-only)。想了解定时维护，见
[`common-automations`](../common-automations)。
