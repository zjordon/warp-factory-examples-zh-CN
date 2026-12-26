# 核心 blueprint 最小示例

采用 Warp 维护的
[`warp/core@^1`](https://docs.warp.dev/factories/shared-components/) 流程，最小的做法是：
一个 `factory.yaml`，一个引用核心 blueprint 所需技能的
技能引用文件，一个 runner，一个触发用的 automation，没有 `workers/` 目录。

## 文件结构

```text
core-blueprint-minimal/
├── factory.yaml                             # 仓库、默认值和 blueprint.extends: warp/core@^1
├── skills/
│   └── core-skills.yaml                     # 引用所需的 warp/core 技能（pre-work-checks、code-quality、code-review、ui-verification）
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    └── linux-standard.yaml                  # Linux 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

- **没有本地 worker**：`factory.yaml` 设置了 `blueprint.extends: warp/core@^1`，
  并省略 `workers/`。Warp 会自动提供托管的 foreman（`warp/core/foreman`）、
  task worker（`warp/core/task-worker`）和 researcher（`warp/core/researcher`），
  并把 `workerDefaults`（`model: auto`、`runner:
  linux-standard`）应用到每个阶段。
- **由 Warp 维护的流程**：进来的请求，有界的问题路由到只读的 `research`，
  代码变更则依次经过 `triage`、`spec`、`implement`、`security-check`
  和 `review`，并在划定范围、规格文档
  批准和 PR 交付这几处设有人工检查点。
- **`^1` 自动更新**：使用 `^1` 会自动跟进
  `warp/core` 主版本 `1` 之内的兼容更新。如果你想手动控制升级，就固定一个确切的版本（例如
  `warp/core@1.0.0`）。
- **必需的核心技能**：托管的 `warp/core` worker 自己不会安装
  技能文件，而 `warp/core@^1` 的各个阶段要求有 `pre-work-checks`、
  `code-quality`、`code-review` 和 `ui-verification`。`skills/core-skills.yaml`
  引用了这个公开仓库里的这四个技能，这样
  不必拷贝四个技能目录，定义就是完整的。
- **什么时候该加本地 overlay**：只有在下面几种情况下才添加本地的 `workers/` 目录：
  需要调整 worker 参数（`merge_policy`、`autonomy`、
  `additional_instructions`），要给每个 worker 选不同的模型或 harness，或者
  要让 scorer 以本地 worker 为目标。见
  [`examples/core-blueprint-params`](../core-blueprint-params) 和
  [`examples/multi-harness`](../multi-harness)。

## 定制示例

做下面这些改动之前，先把整个 `core-blueprint-minimal` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/issue-labeled/automation.md` 里）换成一个你的 Warp 团队
   的 GitHub 安装能够访问的仓库。
2. 在你的仓库里创建 `factory-ready` 标签（或者修改 `labels`，它在
   `automations/issue-labeled/automation.md`）。
3. 把 `factory.yaml` 里的 `alias` 设成你的工厂对外显示的名字。
4. 把 `runners/linux-standard.yaml` 里的 `dockerImage` 换成一个
   带有你仓库的工具链的镜像；（可选）再设置一下
   `workerDefaults.model`。
5. 保留 `skills/core-skills.yaml`（可以选择在
   `source` 里固定一个 tag 或 commit ref）；如果你们团队定制这些操作手册，就把它换成 `skills/` 下的
   本地副本。
