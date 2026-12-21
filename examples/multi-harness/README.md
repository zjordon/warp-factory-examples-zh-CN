# 多 harness

用 Warp Agent harness 协调工作，用 Claude Code 实现变更，
用 Codex 评审 PR。每个 worker 都自己选择
harness、模型和 runner，写在 `workers/` 下。

## 文件结构

```text
multi-harness/
├── factory.yaml                             # 仓库、Warp Agent 默认值和 4 阶段 blueprint
├── workers/
│   ├── foreman/worker.md                    # 在 Warp Agent harness 上协调接收和交付
│   ├── implementer/worker.md                # 在 Claude Code（opus）上实现变更，使用 linux-arm64
│   └── reviewer/worker.md                   # 在 Codex 上评审 diff（gpt-5.3-codex，high reasoning）
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    ├── linux-standard.yaml                  # Linux x86_64 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
    └── linux-arm64.yaml                     # Linux aarch64 沙箱（4 vCPU、8 GB 内存、ubuntu:24.04）
```

## 工作原理

`factory.yaml` 里的 blueprint 跑四个阶段：`intake` → `implement` →
`review` → `handoff`。修订会沿用同一个分支和 PR，并
回到独立评审；有疑问时，当前阶段会暂停，直到有人
回答；PR 由人来合并。

- **每个 worker 自己的 harness**：`model`（Warp Agent harness 的简写）和
  `harness` 互斥。`workerDefaults` 给 foreman 设了 `model: auto`，而
  `implementer` 和 `reviewer` 各自声明了一个 `harness` 块
  （`claude` 和 `codex`），用的是各 harness 自身的模型名（见
  [Open Factory Spec 的 worker 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/workers.md)）。
  支持的 harness 类型有 `oz`、`claude`（或 `claude-code`）、`codex` 和
  `pi`。
- **跨系列的评审**：评审时换一个不同厂商系列的 harness 和模型，
  可以让实现和评审保持独立。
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
