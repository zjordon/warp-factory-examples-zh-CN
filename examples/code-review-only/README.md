# 只做代码评审

用单个 worker 评审新开的 PR。有人
针对 `main` 开了一个非草稿的 PR 时，这个 worker 会评审 diff，并贴出
供参考的发现，由人来决定怎么处理。它不做分诊、不写规格文档，也不
实现变更。

## 文件结构

```text
code-review-only/
├── factory.yaml                             # 仓库、别名和默认的 worker 设置
├── workers/
│   └── reviewer/worker.md                   # 唯一的一个 foreman worker，评审 PR 并贴出发现
├── automations/
│   └── pr-opened/automation.md              # 针对 main 开出的非 wip PR 触发
└── runners/
    └── linux-small.yaml                     # Linux 沙箱（2 vCPU、4 GB 内存、ubuntu:24.04）
```

## 工作原理

- **单 worker 布局**：每个工厂都有一个 foreman。这里 `reviewer` 是
  唯一的 worker，所以 automation 直接路由到它，由它自己
  完成评审。
- **触发器过滤**：`automations/pr-opened/automation.md` 由
  `acme/api-service` 里面向 `main` 的 `pull_request_opened` 触发，排除
  带 `wip` 标签的 PR。GitHub 对草稿 PR 也会触发 `pull_request_opened`，
  所以 automation 的提示词要求 worker 遇到草稿时静默停止。

## 定制示例

做下面这些改动之前，先把整个 `code-review-only` 目录
拷进你自己的仓库。各示例通用的设置流程，见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/pr-opened/automation.md` 里）换成你的仓库。
2. 把 `automations/pr-opened/automation.md` 里的 `base_branches` 设成你的默认
   分支。
3. 把 `labels.not_in` 里的 `wip` 换成你的团队用来标记
   进行中工作的退出标签。
4. （可选）如果只想在有人明确要求时才评审，可以把触发器换成
   `pull_request_review_requested`（按 `reviewers` 或
   `reviewer_teams` 过滤），或者再加一个 `pull_request_ready` 触发器，
   在草稿被标记为就绪时评审它们。
