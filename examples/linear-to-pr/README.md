# Linear 到 PR

把一个 Linear issue 委派给 Warp，或者在 issue 评论里提及 Warp，
来请求一个 PR。这个工厂扩展了
[`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)，接收
来自某一个 Linear 团队的 agent 会话，在会话里汇报进展，并把
PR 挂到 issue 上，等待人工评审和合并。

## 文件结构

```text
linear-to-pr/
├── factory.yaml                                     # 仓库、Linear 集成、默认值和 warp/core@^1 blueprint
├── workers/
│   └── foreman/worker.md                            # 扩展 warp/core/foreman@^1，加上 Linear 的会话和状态规则
├── skills/
│   └── core-skills.yaml                             # 引用所需的 warp/core 和 Linear 技能
├── automations/
│   └── linear-delegation/automation.md              # your-linear-team 里的 Linear agent 会话触发
└── runners/
    └── linux-standard.yaml                          # Linux 沙箱（4 vCPU、8 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **共享的 `warp/core@^1` 流程**：`factory.yaml` 扩展 `warp/core@^1`，并
  把 `warp/core/foreman` 映射到本地的 `foreman` overlay。托管的
  `warp/core/task-worker` 和 `warp/core/researcher` 这两个 worker 直接按
  `workerDefaults` 运行，没有本地的提示词文件。
- **按团队限定范围的接收**：`automations/linear-delegation/automation.md` 监听
  `linear` / `agent_session_created`，并过滤到 `teams: [your-linear-team]`。
  你应用这份定义时，Warp 会拿团队名去你连接的 Linear 工作区里
  核对。你还可以用 `projects`、`labels` 或
  `keywords`（它们之间是 AND 关系）进一步收窄；如果想改成按工作流状态变化触发，
  就用 `issue_state_changed` 配合 `states`。
- **单个会话的生命周期**：`workers/foreman/worker.md` 通过
  `params.additional_instructions` 补充了针对 Linear 的指引。在会话里回复
  会继续同一次运行，而不是新开一次。
- **认领时的状态流转**：当 Warp 认领一个 agent 会话时，如果
  issue 还没有处于已开始、已完成或已取消的状态，它可能会被自动挪到
  团队的“已开始”状态（例如 In Progress）。foreman 的 overlay
  指示工厂不做额外的状态流转。
- **账号关联**：发起会话的人的 Linear 用户必须关联到一个
  Warp 账号；否则 Linear 会弹出一个认证提示，
  而不会开始工作。

## 定制示例

做下面这些改动之前，先把整个 `linear-to-pr` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml` 里的 `acme/api-service` 换成一个你的 Warp
   团队的 GitHub 安装能够访问的仓库（连接 Linear 并不会
   授予仓库访问权限）。
2. 按照下面的指南把 Linear 连接到你的 Warp 团队：
   [Linear 集成指南](https://docs.warp.dev/factories/integrations/linear/)。
   应用之后，在工厂的 **Automations** 页面上确认只有一个
   automation 处理 Linear agent 会话，这样一次委派就不会
   启动重复的运行。
3. 把 `automations/linear-delegation/automation.md` 里的 `your-linear-team`
   换成 Linear 团队的准确名称。
4. 让每个提出请求的人把自己的 Linear 用户关联到自己的 Warp 账号。
5. 把 `factory.yaml` 里的 `alias` 设成你的工厂对外显示的名字。
6. 把 `runners/linux-standard.yaml` 里的 `dockerImage` 换成一个适合你的
   技术栈的镜像；（可选）再设置一下 `workerDefaults.model`。
7. 保留 `skills/core-skills.yaml`（可以选择在 `source` 里固定一个 ref），或者
   把它换成所需的 `warp/core` 和 Linear 技能的本地副本，放在
   `skills/` 下。

## 试试这个示例

在你配置的 Linear 团队里建一个验收标准清楚的小 issue，
把它委派给 Warp。foreman 应该在
agent 会话里确认收到这个交付物，在你的仓库里开一个带验证
输出的 PR，并把 PR 挂到 issue 上。委派来自
另一个团队的 issue，不应该在这个工厂里启动运行。

要调整 `warp/core@^1` 的策略参数（自主程度、issue 跟踪、合并
策略），见 [`examples/core-blueprint-params`](../core-blueprint-params)。
