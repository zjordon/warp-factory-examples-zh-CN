# 产品变更实现

把一个带标签的 GitHub issue 变成草稿 PR 里一份人可以编辑的规格文档，
等有人明确批准已提交的那一版规格文档，然后
在同一个草稿 PR 上实现这次变更并做独立评审。
是否就绪、是否合并，由人来决定。

## 文件结构

```text
product-change-implementation/
├── factory.yaml                                     # 仓库、别名、默认值和 5 阶段 blueprint
├── workers/
│   ├── foreman/worker.md                            # 限定 issue 的范围，管理关卡，交付草稿 PR
│   ├── spec/                                        # 在草稿 PR 里写人可以编辑的规格文档
│   │   ├── worker.md
│   │   └── skills/spec-format/SKILL.md              # 只由 spec worker 加载的简短规格文档模板
│   ├── implementer/worker.md                        # 在同一个 PR 上实现已批准的规格文档（auto-genius）
│   └── reviewer/worker.md                           # 独立评审每一个修订后的 head
├── automations/
│   ├── factory-ready/automation.md                  # issue 带上 factory-ready 标签时触发
│   └── issue-mentioned/automation.md                # 在带 factory:Webapp 标签的 issue 上有人提及 @warp 时触发
└── runners/
    └── linux-node.yaml                              # Linux 沙箱（4 vCPU、8 GB 内存、node:22-bookworm-slim）
```

## 工作原理

`factory.yaml` 里的 blueprint 跑五个阶段：`intake` → `spec` →
`implement` → `review` → `handoff`。

- **接收与限定范围**：给一个 issue 打上 `factory-ready` 标签，就会为
  `acme/webapp` 里一个小而用户可见的变更启动规格文档的编写。咨询、没能复现的 bug、
  以及跨多个仓库的请求，都会在建任何分支之前被拒绝。
  在范围之内的 issue 会被打上 `factory:Webapp` 这个路由标签，这样后续的
  `@warp` 提及就能匹配上 `automations/issue-mentioned/automation.md`（它
  同时要求 `mentioned: [warp, warp-factory]` 和
  `labels: ["factory:Webapp"]`）。
- **已提交的规格文档与 `spec-review` 关卡**：`spec` 把
  `docs/specs/<issue>-<slug>.md` 提交到一个草稿 PR，然后停在
  `spec-review`。你可以直接在 PR 分支上编辑规格文档文件、要求
  修改规格文档、取消，或者在原始 issue 上发一条 `@warp` 评论来批准，
  评论里写明 PR 和已提交的版本。`spec-approved` 标签、bot
  评论或者无关的回复都不算批准规格文档。
- **同一个 PR 上实现并独立评审**：`implementer` 读取
  已批准的已提交规格文档（包括你的编辑），在同一个
  草稿 PR 上实现这次变更，并运行写明的检查。`reviewer` 会独立
  检查每一个 head。明确无误的发现会回到 `implement`，而
  需要主观判断的则停在 `human-decision`（如果契约变了，就路由回 `spec`）。
  PR 会一直保持草稿状态，等人来标记为就绪
  并合并。

### 调优选项

- 编辑 `workers/spec/skills/spec-format/SKILL.md`，把规格文档的详细程度
  收紧或放宽。
- 修改 `workers/implementer/worker.md` 里的 `model:`（目前是 `auto-genius`），
  在不改动 `workerDefaults.model` 的前提下比较成本和质量。
- 调整 `workers/reviewer/worker.md` 里的“Strictness”一节，校准
  哪些发现算阻断、哪些不算。

## 定制示例

做下面这些改动之前，先把整个 `product-change-implementation` 目录
拷进你自己的仓库。各示例通用的设置流程见
[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/webapp` 在 `factory.yaml` 里的出现处，连同
   `automations/` 下两个 automation 里的一起，换成你的仓库。
2. 在你的仓库里创建 `factory-ready` 标签。
3. 在 `factory.yaml` 里设置 `alias`，并把 `"factory:Webapp"` 在
   `automations/issue-mentioned/automation.md` 里改成 `"factory:<your-alias>"`。
4. 替换 `dockerImage`，它在 `runners/linux-node.yaml` 里，换成一个带有
   Git 和你仓库的工具链的镜像。
5. 在你的仓库里写明你们的 lint、类型检查和测试命令（也可以把它们
   写在 `implement` 和 `review` 阶段的提示词里）。
6. 如果你把规格文档放在 `docs/specs/` 之外，要一起更新 `spec` 阶段，它在
   `factory.yaml` 和 `workers/spec/worker.md` 里。

这个示例保留了一个内联 blueprint，用来说明自定义的已提交规格文档
审批流程。如果你想改用 Warp 维护的流程，而不是自己动手
编写阶段提示词，那就从 `warp/core@^1` 起步，见
[`examples/core-blueprint-minimal`](../core-blueprint-minimal) 或
[`examples/core-blueprint-params`](../core-blueprint-params)。

需要分诊、移动端构建，以及 Slack 和 Linear 接收，见
[`sdlc-issue-to-pr`](../sdlc-issue-to-pr)。
