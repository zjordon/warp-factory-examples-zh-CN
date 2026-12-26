# Slack 到 PR

在某一个 Slack 频道里提及工厂，就能请求一次代码变更或者
提一个关于代码库的问题。这个示例扩展了
[`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)，接收进来的请求会走 Warp 维护的
调研、分诊、规格编写、实现、
安全检查和评审流程，同时把所有回复都留在同一个 Slack
消息线程里。

## 文件结构

```text
slack-to-pr/
├── factory.yaml                             # 仓库、Slack 集成、默认值和 warp/core@^1 blueprint
├── workers/
│   └── foreman/worker.md                    # 扩展 warp/core/foreman@^1，加上 Slack 的线程回复规则
├── skills/
│   └── core-skills.yaml                     # 引用所需的 warp/core 和 Slack 技能
├── automations/
│   └── slack-intake/automation.md           # your-intake-channel 里有人 @ 提及时触发
└── runners/
    └── linux-small.yaml                     # Linux 沙箱（2 vCPU、4 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **共享的 `warp/core@^1` 流程**：`factory.yaml` 扩展 `warp/core@^1`，并
  把 `warp/core/foreman` 映射到本地的 `foreman` overlay。托管的
  `warp/core/task-worker` 和 `warp/core/researcher` 这两个 worker 直接按
  `workerDefaults` 运行，没有本地的提示词文件。
- **限定频道的提及**：`automations/slack-intake/automation.md` 监听
  `slack` / `app_mention`，并过滤到 `channels: [your-intake-channel]`。
  其他频道里的提及、普通消息、私信和表情回应都
  不会触发它。你应用这份定义时，Warp 会拿频道名去你连接的
  Slack 工作区里核对，所以要先把应用邀请进
  频道。
- **在消息线程里对话**：`workers/foreman/worker.md` 通过
  `params.additional_instructions` 补充了线程回复方面的指引，让每一条确认、
  每一个澄清问题和每一条 PR 链接都留在最初发起请求的那个线程里。
- **线程里的后续**：在一个已经有活跃
  工作项的线程里，直接回复就会继续同一件工作，不需要再 `@`-mention。如果
  希望回复时也必须 `@`-mention，就把
  `slack.autoRespondToThreadReplies: false` 设在 `integrations` 下，位置是
  `factory.yaml`。
- **更多的过滤器**：`app_mention` 还支持 `users` 和 `keywords`
  （它们之间是 AND 关系）。不要在同一个频道上加 `message_posted` 触发器，
  因为在频道里提及一次会同时发出这两种事件。
- **账号关联**：任何提及工厂的人都要把自己的 Slack
  账号关联到自己的 Warp 账号，并且属于这个工厂所在的 Warp 团队。

## 定制示例

做下面这些改动之前，先把整个 `slack-to-pr` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml` 里的 `acme/api-service` 换成一个你的 Warp
   团队的 GitHub 安装能够访问的仓库。
2. 在工厂的 **Settings** 里把 Slack 连接到你的 Warp 团队（见
   [Slack 集成文档](https://docs.warp.dev/factories/integrations/slack/)），
   并把 Slack 应用邀请进你的接收频道。
3. 把 `automations/slack-intake/automation.md` 里的 `your-intake-channel`
   换成准确的频道名。
4. 把 `factory.yaml` 里的 `alias` 设成这个应用在 Slack 里响应的名字。
5. 让每个提出请求的人把自己的 Slack 账号关联到自己的 Warp 账号（应用
   会在对方第一次提及时提示）。
6. 把 `runners/linux-small.yaml` 里的 `dockerImage` 换成一个适合你的
   技术栈的镜像；（可选）再设置一下 `workerDefaults.model`。
7. 保留 `skills/core-skills.yaml`（可以选择在 `source` 里固定一个 ref），或者
   把它换成所需的 `warp/core` 和 Slack 技能的本地副本，放在
   `skills/` 下。

## 试试这个示例

在你配置的 Slack 频道里，带着一个具体的请求提及工厂：

> @Intake 加一个 `GET /healthz` 路由，返回 `{"status":"ok"}`，状态码 200，
> 再加一个覆盖它的测试。

foreman 应该在线程里回复、重述交付物，然后在
task worker 完成后返回 PR 链接和验证摘要。含糊的
请求（比如 `@Intake make the API faster`）应该先在线程里引出一个
澄清问题，然后才开始实现。

要调整 `warp/core@^1` 的策略参数（自主程度、issue 跟踪、合并
策略），见 [`examples/core-blueprint-params`](../core-blueprint-params)。
