# GitHub 指派 issue

把一个带标签的 GitHub issue 指派给工厂，请求一项范围明确的变更。
foreman 检查范围，把实现工作委派出去，再把产出的
PR 链接到 issue 上，等待人工评审和合并。

## 文件结构

```text
github-assigned-issue/
├── factory.yaml                             # 仓库、别名和默认的 worker 设置
├── workers/
│   ├── foreman/worker.md                    # 检查 issue 的范围，委派工作，贴出 PR 链接
│   └── implementer/worker.md                # 在一个分支上实现这个 issue 并开出 PR
├── automations/
│   └── issue-assigned/automation.md         # warp 被指派到带 factory:Acme 标签的 issue 上时触发
└── runners/
    └── linux-small.yaml                     # Linux 沙箱（2 vCPU、4 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **多条件同时满足的触发器过滤**：`automations/issue-assigned/automation.md`
  监听 `github` / `issue_assigned`，并且要求下面三个过滤器
  全部匹配：
  - `repos: [acme/api-service]` 要和 `factory.yaml` 里的仓库对得上。
  - `assignees: [warp, warp-factory]` 要和刚被指派的登录名对得上
    （现在的 `warp` 和早先的 `warp-factory` 两个登录名都要保留）。
  - `labels: ["factory:Acme"]` 要求工厂的路由标签
    （`factory:<alias>`）在指派之前就已经存在。把 `warp` 指派到
    没有标签的 issue 上会被悄悄丢弃。先加标签，再指派。
- **机器人过滤**：GitHub 触发器默认跳过机器人发送者
  （`skip_bots: all`）。把它设为 `skip_bots: self` 或 `none`，
  自动指派的机器人就能触发运行了。
- **范围检查**：指派动作本身不带额外的消息，所以 foreman
  会先确认 issue 正文描述的是一项范围明确的变更，然后才委派给
  `implementer`。超出范围或者描述得不够清楚的 issue 会收到一条评论，
  说明缺了什么，而不是得到一个分支。

### 基于指派的接收与基于标签的接收

如果你的团队是从一个指派人
队列派活的，就用基于指派的接收。用基于标签的接收
（[`single-repo-quickstart`](../single-repo-quickstart)）的前提是，信号是就绪标签，
而指派人这一栏留给人来当负责人。如果你
在同一个工厂里启用两条路径，要让它们的标签匹配条件互斥
（用 `in` 和 `not_in`），这样一个 issue 就不会两条都触发。

## 定制示例

做下面这些改动之前，先把整个 `github-assigned-issue` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/issue-assigned/automation.md` 里）换成你的仓库。
2. 设置 `factory.yaml` 里的 `alias`，并把 `"factory:Acme"` 改掉，它在
   `automations/issue-assigned/automation.md` 里，要改成 `"factory:<your-alias>"`。
3. 保持 `assignees: [warp, warp-factory]` 原样，并确认 `warp` 出现在
   你仓库的指派人选择器里（见
   [GitHub 关于指派的要求](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/assigning-issues-and-pull-requests-to-other-github-users)；
   不要仅仅为了能指派就额外授予写权限）。
4. 让每个会指派 issue 的维护者把自己的 GitHub 账号连接到 Warp，
   并加入这个工厂所在的 Warp 团队。
5. 把 `runners/linux-small.yaml` 里的 `dockerImage` 换成一个适合你的
   技术栈的镜像；（可选）再设置一下 `workerDefaults.model`。

## 试试这个示例

给你的一个范围明确的小 issue 打上工厂标签，然后把它指派给
`warp`。foreman 应该发一条评论重述交付物，开一个
引用这个 issue 的 PR，并附上验证输出，再把链接贴回
issue 上。把 `warp` 指派到没有标签的 issue 上，不应该启动任何运行。

需要分诊、规格审批和独立评审，见
[`sdlc-issue-to-pr`](../sdlc-issue-to-pr)。
