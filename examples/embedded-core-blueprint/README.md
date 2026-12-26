# 内嵌核心 blueprint

把 Warp 发布的 [`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)
blueprint 包进一个自定义的外层阶段（`blueprint.stages.engineering.extends`）里，
再用 `staffing`、`workers`、`params` 和 `gateOverrides` 定制它。

## 文件结构

```text
embedded-core-blueprint/
├── factory.yaml                             # 外层的 intake 阶段，包住内嵌的 warp/core@^1 engineering 阶段
├── workers/
│   ├── foreman/worker.md                    # 扩展 warp/core/foreman@^1，负责外层的接收和核心协调
│   ├── task-worker/worker.md                # 扩展 warp/core/task-worker@^1，用于核心的生命周期阶段
│   └── reviewer/worker.md                   # 专门的独立评审 worker，配备到 review 阶段（auto-genius）
├── skills/
│   └── core-skills.yaml                     # 引用所需的 warp/core 技能（pre-work-checks、code-quality、code-review、ui-verification）
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    └── linux-standard.yaml                  # Linux 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

`factory.yaml` 里的外层 blueprint 从一个本地的 `intake` 阶段开始，
再把范围之内的 issue 委派给 `engineering`，它扩展了 `warp/core@^1`：

- **嵌套的 blueprint 扩展**：`stages.engineering.extends: warp/core@^1`
  把完整的核心流程作为一个阶段导入自定义的外层图里，
  `engineering` 结束后就流转到 `end`。
- **给阶段配备 worker（`staffing`）**：把导入进来的根级 `foreman` 作用域
  重新指派给本地的 `foreman`，并给 `review` 配备一个专门的 `reviewer` worker
  （`model: auto-genius`），独立地再过一遍。
- **worker 映射（`workers`）**：把其余各处的 `warp/core/task-worker`
  （都在 `engineering` 里）映射到本地的 `task-worker` overlay。
- **阶段参数（`params`）**：把 `visual_verification: opt_in`
  在 `triage`、`spec`、`implement` 和 `review` 里设成一致的值，用的是扁平的
  阶段名，这样实现和评审对于什么时候需要视觉证据
  就有一致的判断。
- **必需的核心技能**：`skills/core-skills.yaml` 从这个仓库加载 `pre-work-checks`、
  `code-quality`、`code-review` 和 `ui-verification`，
  因为托管的 `warp/core` worker 自己不会安装技能文件。
- **关卡覆盖（`gateOverrides`）**：
  - `spec.approval: null` 移除默认的规格文档审批关卡。
  - `implement.migration-review` 加上一个有条件触发的人工关卡，
    只要某项变更新增或修改了数据库迁移
    或 schema 文件，它就会先暂停再继续。

## 定制示例

做下面这些改动之前，先把整个 `embedded-core-blueprint` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml`，包括 `intake` 阶段的
   提示词，以及 `automations/issue-labeled/automation.md`）换成你的 Warp
   团队的 GitHub 安装能够访问的仓库。
2. 在你的仓库里创建 `factory-ready` 标签（或者修改 `labels`，它在
   `automations/issue-labeled/automation.md`）。
3. 调整 `factory.yaml` 里的 `gateOverrides`，
   使它与你们的团队想要增减的检查点相符。
4. 设置 `factory.yaml` 里的 `alias`，并把 `dockerImage` 在
   `runners/linux-standard.yaml` 里换成一个带有你仓库的
   工具链的镜像。
5. 保留 `skills/core-skills.yaml`（可以选择在
   `source` 里固定一个 tag 或 commit ref），或者把 `pre-work-checks`、
   `code-quality`、`code-review` 和 `ui-verification` 换成 `skills/` 下的本地副本。
