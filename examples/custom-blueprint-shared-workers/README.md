# 使用共享 worker 的自定义 blueprint

自己写一个内联 blueprint（`investigate` → `deliver` → `end`），不去
扩展 `warp/core@^1`，同时仍然复用 Warp 维护的
[`warp/core` workers](https://docs.warp.dev/factories/shared-components/#extending-a-shared-worker)
办法是在 `workers/` 下放本地 overlay。

## 文件结构

```text
custom-blueprint-shared-workers/
├── factory.yaml                             # 自定义的内联两阶段 blueprint（investigate -> deliver -> end）
├── workers/
│   ├── foreman/worker.md                    # 扩展 warp/core/foreman@^1，带上 merge_policy 和更新规则
│   ├── researcher/worker.md                 # 扩展 warp/core/researcher@^1（auto-efficient），带上引用规则
│   └── task-worker/worker.md                # 扩展 warp/core/task-worker@^1，带上 merge_policy 和范围规则
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    └── linux-standard.yaml                  # Linux 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

- **自定义的内联 blueprint**：`factory.yaml` 直接定义了两个阶段，
  没有 `blueprint.extends`。`investigate` 以只读方式检视仓库，
  要么带着一个附引用的答案结束，要么把划定好范围的发现交给 `deliver`，
  由它实现、验证并开出一个 PR。
- **只在 worker 上用 `extends`**：`workers/` 下的每个本地 worker 都扩展
  Warp 托管的对应 worker（`warp/core/foreman@^1`、`warp/core/researcher@^1`、
  `warp/core/task-worker@^1`），而不是重复编写基础的协调、
  只读和生命周期提示词的样板内容。
- **限定范围的定制**：每个 overlay 都设置各自领域相关的
  `params.additional_instructions`（以及成对的 `merge_policy: human_only`，设在
  `foreman` 和 `task-worker` 上），而 `researcher` 覆盖了 `model:
  auto-efficient`。
- **什么时候用这个模式**：要用只在 worker 层面 `extends` 的做法，前提是团队需要
  一个与 `warp/core@^1` 不一致的自定义阶段图，但仍然想要
  Warp 维护的 worker 行为和 `^1` 的 worker 自动更新。

## 定制示例

做下面这些改动之前，先把整个 `custom-blueprint-shared-workers` 目录
拷进你自己的仓库。各示例通用的设置流程见
[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml`，包括 `investigate`
   阶段的提示词，以及 `automations/issue-labeled/automation.md`）换成你的 Warp 团队的
   GitHub 安装能够访问的仓库。
2. 在你的仓库里创建 `factory-ready` 标签（或者修改 `labels`，它在
   `automations/issue-labeled/automation.md`）。
3. 按你的流程调整 `investigate` 和 `deliver` 的阶段提示词，以及
   `workers/*/worker.md` 里的 `params.additional_instructions`。
4. 设置 `factory.yaml` 里的 `alias`，并把 `dockerImage` 在
   `runners/linux-standard.yaml` 里换成一个带有你仓库的
   工具链的镜像。
