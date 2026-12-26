# 多 harness

扩展 [`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)，
给每个角色配备不同的 harness：foreman 运行在 Warp Agent
harness 上，`implement` 运行在 Claude Code 上，`review` 运行在 Codex 上。每个本地
worker 都扩展一个托管的 `warp/core` worker，并在
`workers/` 下设置自己的 harness、模型和 runner。

## 文件结构

```text
multi-harness/
├── factory.yaml                             # 仓库、默认值和针对 warp/core@^1 的 staffing 覆盖
├── workers/
│   ├── foreman/worker.md                    # 扩展 warp/core/foreman@^1，运行在 Warp Agent harness 上
│   ├── implementer/worker.md                # 扩展 warp/core/task-worker@^1，运行在 Claude Code 上（opus，linux-arm64）
│   └── reviewer/worker.md                   # 扩展 warp/core/task-worker@^1，运行在 Codex 上（gpt-5.3-codex，high reasoning）
├── skills/
│   └── core-skills.yaml                     # 引用所需的 warp/core 技能（pre-work-checks、code-quality、code-review、ui-verification）
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    ├── linux-standard.yaml                  # Linux x86_64 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
    └── linux-arm64.yaml                     # Linux aarch64 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

`factory.yaml` 扩展 `warp/core@^1`，并用 `blueprint.staffing` 把本地 worker 分派给
`foreman`、`implement` 和 `review`。`warp/core@^1` 其余的
阶段（`research`、`triage`、`spec`、`security-check`）跑在托管的
`warp/core` worker 上，使用 `workerDefaults`（`model: auto`、`runner: linux-standard`）。

- **每个 worker 自己的 harness**：`model`（Warp Agent harness 的简写）和
  `harness` 互斥。`workerDefaults` 给 foreman 和托管的 worker 设了 `model: auto`，而
  `implementer` 和 `reviewer` 各自扩展
  `warp/core/task-worker@^1`，并声明一个 `harness` 块（`claude` 和
  `codex`），用的是各 harness 自身的模型名（见
  [Open Factory Spec 的 worker 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/workers.md)）。
  支持的 harness 类型有 `oz`、`claude`（或 `claude-code`）、`codex` 和
  `pi`。
- **跨系列的评审**：给 `implement` 和 `review` 配备不同的
  harness 和模型系列，实现和评审就能保持独立，
  不必重写阶段提示词。
- **每个 worker 自己的 runner**：支持的 runner 平台有 `linux/x86_64`、
  `linux/aarch64`、`macos/aarch64` 和 `windows/x86_64`（见
  [Open Factory Spec 的 runner 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/runners.md)）。
  用 `linux/aarch64` 时，要选一个发布了 arm64 版本的 `dockerImage`，
  比如 `ubuntu:24.04`。

## 创建必需的机密

Claude Code 和 Codex 这两个 worker 用团队作用域的 harness
API 密钥机密（`auth.source: managedSecret`）做认证。在应用
这份定义之前先把两个机密都建好。原始值机密和 `--personal` 机密
会被工厂 harness 的认证拒绝：

```bash
oz secret create claude api-key --team ANTHROPIC_API_KEY
oz secret create codex api-key --team OPENAI_API_KEY
```

想在网页应用里创建机密，或者使用别的凭据类型，见
[第三方 harness 的认证](https://docs.warp.dev/factories/harnesses/authentication/)。
自托管 worker 可以改用 `auth.source: workerEnvironment`，
它从 worker 的环境变量里读凭据，不需要 `secretName`。

## 定制示例

做下面这些改动之前，先把整个 `multi-harness` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 确认你的团队能用上你启用的每一个 harness。见
   [Harness](https://docs.warp.dev/factories/harnesses/)。
2. 创建上面提到的 `ANTHROPIC_API_KEY` 和 `OPENAI_API_KEY` 两个团队机密。
3. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/issue-labeled/automation.md` 里）换成你的仓库。
4. 按你的团队情况调整 worker 的 harness 和模型（`reasoningLevel` 在
   `claude`、`codex` 和 `pi` 上是可选的，`oz` 不支持）。
5. 保留 `skills/core-skills.yaml`（可以选择在 `source` 里固定一个 ref），或者
   把它换成所需的 `warp/core` 技能的本地副本，放在
   `skills/`。
