# 带参数的核心 blueprint

扩展 [`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)，
通过 `factory.yaml` 里的具名阶段参数，以及
`workers/` 下轻量本地 overlay 里成对的 worker 参数，来调整团队策略。

## 文件结构

```text
core-blueprint-params/
├── factory.yaml                             # 扩展 warp/core@^1，外加 worker 映射和阶段参数
├── workers/
│   ├── foreman/worker.md                    # 扩展 warp/core/foreman@^1，带上成对的策略参数
│   └── task-worker/worker.md                # 扩展 warp/core/task-worker@^1，带上成对的策略参数
├── skills/
│   └── core-skills.yaml                     # 引用所需的 warp/core 技能（pre-work-checks、code-quality、code-review、ui-verification）
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    └── linux-standard.yaml                  # Linux 沙箱（4 vCPU、8 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **阶段参数（`blueprint.params`）**：`factory.yaml` 配置
  `warp/core@^1` 的各个阶段，用的是扁平的阶段名（`triage`、`spec`、`implement`、
  `review`）：
  - `issue_tracking: always` 和 `bug_reproduction: always` 要求分诊阶段
    跟踪每一项变更，并在继续之前复现 bug。
  - `visual_verification: opt_in` 在 `triage`、`spec`、
    `implement` 和 `review` 里设成了一致的值，这样只会在有人要求时才运行浏览器检查。
  - `implement.verification_instructions` 用
    `{ text: "..." }` 这种文本槽位的写法补充了具体的测试和 lint 命令。
- **成对的 worker 参数**：`workers/foreman/worker.md` 和
  `workers/task-worker/worker.md` 分别扩展 `warp/core/foreman@^1` 和
  `warp/core/task-worker@^1`，并通过 `blueprint.workers` 映射。两者都设置了
  相互匹配的 `merge_policy: human_only` 和 `pr_approval_policy: no_bot_approval`，
  让 foreman 和 task worker 保持一致；此外还有成对的自主程度
  设置（`relay_decisions` 和 `escalate_tradeoffs`），以及
  `additional_instructions`。
- **托管的 researcher**：因为 `warp/core/researcher` 不需要任何覆盖，它
  在 `workers/` 下没有本地文件，直接从 `warp/core@^1` 运行。
- **必需的核心技能**：`skills/core-skills.yaml` 提供 `pre-work-checks`、
  `code-quality`、`code-review` 和 `ui-verification`，`warp/core@^1`
  的各个阶段要求有这些技能，因为托管的 worker 不会自己安装技能文件。
- **参数的边界**：参数只用来定制 worker 的指令。它们
  不授予凭据或工具访问权限，也不允许绕过仓库的
  分支保护或人工检查点。

## 定制示例

做下面这些改动之前，先把整个 `core-blueprint-params` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/issue-labeled/automation.md` 里）换成一个你的 Warp 团队
   的 GitHub 安装能够访问的仓库。
2. 在你的仓库里创建 `factory-ready` 标签（或者修改 `labels`，它在
   `automations/issue-labeled/automation.md`）。
3. 更新 `factory.yaml` 里的 `implement.verification_instructions.text`，
   使它与你的仓库的测试和 lint 命令一致。
4. 对照完整的参数定义，检查 `factory.yaml` 和 `workers/*/worker.md`
   里的参数取值，定义见
   [`warpdotdev/factory-components`](https://github.com/warpdotdev/factory-components)。
5. 把 `runners/linux-standard.yaml` 里的 `dockerImage` 换成一个
   带有你仓库的工具链的镜像，并设置 `factory.yaml` 里的 `alias`。
6. 保留 `skills/core-skills.yaml`（可以选择在 `source` 里固定一个 ref），或者
   把它换成 `skills/` 下的本地副本。
