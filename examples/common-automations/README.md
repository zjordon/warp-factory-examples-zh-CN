# 常用 automation

用一个 worker 做日常的仓库维护，由 CI 失败、
每周日程、代码推送和 Slack 表情回应触发。每个 automation 定义一个
范围明确的工作，最后以一份报告、一个 issue 或一个 PR 收尾。

## 文件结构

```text
common-automations/
├── factory.yaml                                     # 仓库、Slack 集成和 worker 默认值
├── workers/
│   └── maintainer/worker.md                         # 唯一的一个 foreman worker，执行每个被触发的工作
├── automations/
│   ├── ci-failure-triage/automation.md              # 分诊 main 上失败的 GitHub workflow 运行
│   ├── docs-drift-on-push/automation.md             # main 上的推送改动到 api/** 时检查文档
│   ├── slack-reaction-intake/automation.md          # 根据某个 Slack 频道里的 :ticket: 表情回应创建 issue
│   └── weekly-dependency-audit/automation.md        # 每周一 09:00 UTC 运行一次定时依赖审计
└── runners/
    └── linux-standard.yaml                          # Linux 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

- **一个维护 worker**：`maintainer` 处理这个
  工厂里的每一个 automation。每个 automation 的提示词都带着那份工作的具体指令，
  所以 worker 的提示词很短。
- **四类触发器**：涵盖 GitHub workflow 失败
  （`workflow_run_completed`）、GitHub 推送（`push`，过滤到 `api/**`）、
  定时 cron 运行（`cron_fired`）和 Slack 表情回应（`reaction_added`）。
  见 [Open Factory Spec 的 automation 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/automations.md)，
  那里有可移植的 automation 格式。
- **Slack 集成**：`factory.yaml` 在 `integrations` 下声明了 `slack`，
  表情回应触发器才能收到事件并在 Slack 里回复。

## 定制示例

做下面这些改动之前，先把整个 `common-automations` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml`、`automations/ci-failure-triage/automation.md` 里的 `acme/api-service`，
   连同 `automations/docs-drift-on-push/automation.md` 里的一起换成你的仓库。
2. 把 Slack 连接到你的 Warp 团队。
3. 把 `your-intake-channel` 和 `emojis` 换掉，它们在
   `automations/slack-reaction-intake/automation.md` 里；换成你们团队
   用的频道和表情。
4. 调整 `automations/weekly-dependency-audit/automation.md` 里的 cron 日程
   （cron 时间都是 UTC）。
5. 调整 `automations/docs-drift-on-push/automation.md` 里要监视的 `paths`，
   并可以加一个 `workflows` 过滤器，位置是
   `automations/ci-failure-triage/automation.md`。
6. （可选）给单个 automation 设置 `worker:`
   （以及可选的 `model` 或 `runner` 覆盖），把各个 automation 分给专门的 worker。
