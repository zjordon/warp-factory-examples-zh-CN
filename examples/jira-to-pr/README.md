# Jira 到 PR

在 Jira Cloud 的工作项上指派或提及 Warp，就能请求一次代码变更。这个
工厂扩展了 [`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)，
在 Jira 的 agent 会话里汇报进展，并把 PR 链接
写成工作项上的一条评论，等待人工评审和合并。

## 文件结构

```text
jira-to-pr/
├── factory.yaml                                     # 仓库、Jira 集成、默认值和 warp/core@^1 blueprint
├── workers/
│   └── foreman/worker.md                            # 扩展 warp/core/foreman@^1，加上 Jira 的评论和状态规则
├── skills/
│   └── core-skills.yaml                             # 引用所需的 warp/core 技能（pre-work-checks、code-quality、code-review、ui-verification）
├── automations/
│   └── jira-agent-sessions/automation.md            # YOURKEY 项目里的 Jira agent 会话触发
└── runners/
    └── linux-small.yaml                             # Linux 沙箱（2 vCPU、4 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **共享的 `warp/core@^1` 流程**：`factory.yaml` 扩展 `warp/core@^1`，并
  把 `warp/core/foreman` 映射到本地的 `foreman` overlay。托管的
  `warp/core/task-worker` 和 `warp/core/researcher` 这两个 worker 直接按
  `workerDefaults` 运行，没有本地的提示词文件。
- **按项目限定范围的接收**：`automations/jira-agent-sessions/automation.md`
  监听 `jira` / `agent_session_created`，并过滤到
  `project_keys: [YOURKEY]`。Jira 的 agent 会话会推给你工作区里每一个
  匹配的 automation，所以各个工厂之间的 `project_keys` 不要重叠。
  如果还要求带一个主动加入用的标签，可以加一个区分大小写的 `labels`
  过滤器（例如 `labels: [factory-ready]`）。
- **agent 会话与独立运行的区别**：在 Jira 里加上 `warp-agent` 标签，
  启动的是一次独立的云端 agent 运行，而不是工厂运行；要启动工厂会话，
  需要在工作项上指派或提及 Warp。这个示例
  只接入了 Jira，不过有需要的话，
  一个工厂可以同时接入 Jira 和 Linear。
- **会话和评论里的进展**：`workers/foreman/worker.md` 通过
  `params.additional_instructions` 补充了针对 Jira 的指引，让 PR
  链接既贴在 agent 会话里，也贴在一条工作项评论里。
  在会话里回复会继续同一次运行。
- **权限与账号关联**：对 Jira 的写入是以
  发起会话的那个人的身份、用对方的 Jira 权限执行的，所以每个
  提出请求的人都要把自己的 Atlassian 账号关联到 Warp。

## 定制示例

做下面这些改动之前，先把整个 `jira-to-pr` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml` 里的 `acme/api-service` 换成一个你的 Warp
   团队的 GitHub 安装能够访问的仓库。
2. 把 `automations/jira-agent-sessions/automation.md` 里的 `YOURKEY` 换成
   你的 Jira Cloud 项目键（也就是 issue 键里的前缀，比如下面这个键里的 `ENG`：
   `ENG-123`）。
3. 请 Jira 站点管理员安装 Warp for Jira（仅限 Jira Cloud），并
   按下面的指南把站点连接到你的 Warp 工作区：
   [Jira 集成指南](https://docs.warp.dev/factories/integrations/jira/)。
   确认没有别的 Jira 会话 automation 匹配同一个项目。
4. 让每个提出请求的人在 Jira 里把自己的 Atlassian 账号关联到 Warp，入口是
   **profile** > **Personal settings** > **Warp**。
5. 把 `runners/linux-small.yaml` 里的 `dockerImage` 换成一个适合你的
   技术栈的镜像；（可选）再设置 `workerDefaults.model`，或者加一个 `labels` 过滤器。
6. 保留 `skills/core-skills.yaml`（可以选择在 `source` 里固定一个 ref），或者
   把它换成所需的 `warp/core` 技能的本地副本，放在
   `skills/`。

## 试试这个示例

在你配置的 Jira 项目里建一个验收标准清楚的小工作项，
把它指派给 Warp，并写明要实现它、开一个
PR。foreman 应该开一个引用了这个工作项的 PR，
把链接同时贴到 agent 会话和一条工作项评论里，并把合并留给
人来做。其他项目里的工作项不应该触发这个 automation。

要调整 `warp/core@^1` 的策略参数（自主程度、issue 跟踪、合并
策略），见 [`examples/core-blueprint-params`](../core-blueprint-params)。
