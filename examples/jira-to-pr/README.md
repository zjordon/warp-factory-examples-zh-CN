# Jira 到 PR

在 Jira Cloud 的工作项上指派或提及 Warp，就能请求一次代码变更。
进展会显示在 Jira 的 agent 会话里，PR 链接则写在
工作项的一条评论里，等待人工评审和合并。

## 文件结构

```text
jira-to-pr/
├── factory.yaml                                     # 仓库、Jira 集成、别名和 worker 默认值
├── workers/
│   ├── foreman/worker.md                            # 接收 Jira 会话，委派工作，把 PR 链接写成评论
│   └── implementer/worker.md                        # 实现这个工作项并开出 PR
├── automations/
│   └── jira-agent-sessions/automation.md            # YOURKEY 项目里的 Jira agent 会话触发
└── runners/
    └── linux-small.yaml                             # Linux 沙箱（2 vCPU、4 GB 内存、node:22-bookworm-slim）
```

## 工作原理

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
- **会话和评论里的进展**：foreman 在 Jira
  agent 会话里汇报进展，把实现委派给 `implementer`（它会把工作项的
  键写进分支名和 PR 标题），并发表一条
  工作项评论，附上 PR 链接，这样会话结束后仍然看得到。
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

## 试试这个示例

在你配置的 Jira 项目里建一个验收标准清楚的小工作项，
把它指派给 Warp，并写明要实现它、开一个
PR。foreman 应该开一个以工作项键命名的 PR，
把链接同时贴到 agent 会话和一条工作项评论里，并把合并留给
人来做。其他项目里的工作项不应该触发这个 automation。

需要分诊、规格审批和独立评审，见
[`sdlc-issue-to-pr`](../sdlc-issue-to-pr)。
