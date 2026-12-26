# Warp 的默认 blueprint

这个示例扩展了 Warp 发布的 [`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)
blueprint，面向 GitHub、Linear 和 Slack。它通过只读的调研
回答关于代码库的问题，把变更请求变成经过评审的 PR，中间设有
人工检查点，同时自动接收兼容的更新，范围限于
`warp/core` 的主版本 `1`。

## 文件结构

```text
warp-default-blueprint/
├── factory.yaml                                    # 仓库、集成、默认值和 warp/core@^1 blueprint
├── workers/
│   ├── foreman/worker.md                           # 扩展 warp/core/foreman@^1 的轻量 overlay
│   ├── task-worker/worker.md                       # 扩展 warp/core/task-worker@^1 的轻量 overlay
│   └── researcher/worker.md                        # 扩展 warp/core/researcher@^1 的轻量 overlay
├── skills/                                         # worker 按需加载的共享指令
│   ├── code-quality/SKILL.md                       # 实现和评审所用的代码质量标准
│   ├── code-review/SKILL.md                        # 评审标准、严重程度和发现的格式
│   ├── pre-work-checks/SKILL.md                    # 发现已有工作和划定范围的检查清单
│   ├── ui-verification/SKILL.md                    # UI 变更的视觉证据标准
│   ├── github/                                     # GitHub 的 PR、分支和评审线程工作流
│   │   ├── SKILL.md
│   │   └── scripts/resolve-threads                 # 用来回复和解决 PR 评审线程的辅助脚本
│   ├── linear/SKILL.md                             # Linear 的 issue 跟踪和 agent 会话更新
│   └── slack/SKILL.md                              # Slack 的线程沟通和格式
├── automations/                                    # 用来启动或恢复工厂运行的事件触发器
│   ├── GitHub issue labeled/automation.md          # issue 带上工厂标签时开始工作
│   ├── GitHub mentions and assignments/automation.md # 带标签的条目被 @ 提及或者被指派时开始工作
│   ├── GitHub PR labeled/automation.md             # 把带标签的 PR 直接路由到 review 阶段
│   ├── GitHub PR review submitted/automation.md    # 把提交上来的 PR 评审意见路由回 implement
│   ├── GitHub PR closed or merged/automation.md    # 合并后结束所属的工作；忽略未合并的关闭
│   ├── Linear agent sessions/automation.md         # 从一个团队的 Linear agent 会话开始工作
│   ├── Slack app mentions/automation.md            # 有人 @ 提及工厂时开始工作
│   └── Slack DMs/automation.md                     # 从发给工厂的私信开始工作
├── scorers/                                        # 用来评估已完成的运行的自动化评分标准
│   ├── Code Quality/scorer.md                      # 评估 implement 阶段的输出
│   ├── Efficiency/scorer.md                        # 评估 task worker 和 foreman 的效率
│   ├── Procedure Compliance/scorer.md              # 检查是否遵守各阶段的流程
│   ├── Stage Transition Compliance/scorer.md       # 检查 blueprint 的阶段流转是否合法
│   ├── Task Compliance/scorer.md                   # 检查最终输出是否满足请求
│   └── Verbosity/scorer.md                         # 检查沟通是否简洁
└── runners/
    └── linux-standard.yaml                         # 默认的 Linux 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

`factory.yaml` 设置了 `blueprint.extends: warp/core@^1`，并
用 `blueprint.workers` 把三个托管的 worker 映射到 `workers/` 下的本地 overlay。每个
进来的请求都会到达 foreman，由它沿着两条路径中的一条往下路由，这两条路径由
`warp/core@^1` 提供（见
[使用工厂组件](https://docs.warp.dev/factories/shared-components/)）：

- **问题（`research`）**：有界的信息性问题（“X 是怎么
  工作的？”、“我们支持 Y 吗？”）交给 researcher。它以只读方式检视你的
  仓库，返回一个带引用的答案，由 foreman 转达。
  如果这个问题最后发现需要改代码或者需要有人跟踪，它就会升级
  到 `work`。
- **变更（`work`）**：变更请求、bug 报告、被跟踪的 issue 以及
  PR 评审都交给 task worker，由它带着它们走 `triage`、
  `spec`、`implement`、`security-check` 和 `review`。blueprint 会在这些关卡停下来等人的
  输入：需求不清楚时是 `scoping`，实现规格文档之前是 `approval`，
  评审过的 PR 可以由人来合并时是 `handoff`。
  请求也可以直接从 `spec`、`implement` 或者
  `review` 进入，前提是前面的阶段不需要。

因为 blueprint 和 worker 用的是 `^1` 版本范围，Warp 会自动同步
兼容的提示词和阶段更新，不需要手工修改。

## Worker

每个本地的 `worker.md` 文件都是一个只含 frontmatter 的 overlay，它从
`warp/core` 继承提示词，并固定一个模型：

- `foreman`（`warp/core/foreman@^1`、`gpt-6-1-sol-high`）：工厂面向用户的
  唯一联系人。它路由进来的请求，转达
  澄清问题和批准请求，交付评审过的 PR，并
  结束已完成的工作项。
- `task-worker`（`warp/core/task-worker@^1`、`gpt-6-1-sol-high`）：在
  `triage`、`spec`、`implement`、`security-check` 和 `review` 之间负责变更请求。
  在多次修订之间保持同一个对话、同一个分支和同一个 PR。
- `researcher`（`warp/core/researcher@^1`、`gpt-6-1-sol-low`）：回答关于你的
  仓库的有界问题，附上文件、提交或链接作为引用，不修改代码、
  issue 或者线程。

保留本地的 worker 目录，还可以让 `scorers/` 下的 scorer 直接以
`foreman` 和 `task-worker` 为目标。想要一种完全跳过
本地 `workers/` 的零本地 worker 配置，见
[`examples/core-blueprint-minimal`](../core-blueprint-minimal)。

## 触发器与集成

默认情况下，工厂会连接 GitHub、Linear 和 Slack：

- **GitHub**：所有 GitHub 触发器都要求配置好的仓库和工厂
  标签。issue 带上工厂标签时，或者
  在一个已经带标签的 issue 或 PR 上 @ 提及工厂或者指派给它时，它们开始工作；
  把带标签的 PR 直接路由到 `review`；把带标签的 PR 上
  提交的评审意见路由回 `implement` 去做修订；并在
  所有交付物都落地之后、合并之后结束所属的工作，同时忽略
  没有合并就被关闭的 PR。
- **Linear**：从一个已配置的团队里的 Linear agent 会话开始工作。
- **Slack**：从私信和频道里的 @ 提及开始工作。

如果你不用 Linear 或 Slack，就把 `integrations` 下它的条目从
`factory.yaml` 里删掉，删除 `skills/` 下它的技能文件夹，并删除
`automations/` 下它的 automation。

## 技能、scorer 和 runner

- **技能（`skills/`）**：共享的操作手册，worker 按需加载，用于
  开工前的检查、代码质量、代码评审、UI 验证、GitHub、Linear
  和 Slack。编辑任何一个技能，使它与你们团队的标准一致，不必改动
  worker 的提示词。
- **Scorer（`scorers/`）**：自动化的评分标准，按
  代码质量、效率、流程遵守情况、阶段流转、任务
  遵循程度和啰嗦程度给已完成的运行分类（见
  [Open Factory Spec 的 scorer 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/scorers.md)）。
  留着它们，可以用来给提示词或者模型的改动做基准比较；或者删掉任何你
  不需要的。
- **Runner（`runners/linux-standard.yaml`）**：一个 4 vCPU、8 GB 内存的 Linux 沙箱，
  运行 `ubuntu:24.04`。把 `dockerImage` 换成一个包含你
  仓库所用语言的工具链和依赖的镜像。

## 定制示例

做下面这些改动之前，先把整个 `warp-default-blueprint` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service` 在 `factory.yaml` 以及全部五个 GitHub automation 里
   （在 `automations/GitHub */automation.md` 下）的出现处，换成你的 Warp
   团队的 GitHub 安装能够访问的仓库。
2. 把 `alias: Warp Defaults` 换成你的工厂的账号名，在 `factory.yaml` 里，
   并把全部五个 GitHub automation 里的 `"factory:Warp Defaults"` 改成
   `"factory:<your-alias>"`。
3. 如果你把下面两个条目都保留，就把 Linear 和 Slack 连接到你的 Warp 团队；
   它们在 `factory.yaml` 的 `integrations` 下；或者把任何你不用的集成
   连同它在 `skills/` 下的技能目录，以及它在下面这个目录里的 automation，一起删掉：
   `automations/`。
4. 把 `automations/Linear agent sessions/automation.md` 里的 `your-linear-team`
   换成你的 Warp 应用能访问的某个 Linear 团队的准确名称（如果你不用 Linear，
   就把这个 automation 删掉）。
5. 把 `dockerImage` 在 `runners/linux-standard.yaml` 里换成一个
   带有你仓库的工具链的镜像，并根据你的工作负载
   调整 worker 或者 scorer 的模型。
