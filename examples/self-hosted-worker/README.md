# 自托管 worker

在受管理的自托管 worker 上运行 [`warp/core@^1`](https://docs.warp.dev/factories/shared-components/)，
不需要任何本地 `workers/` 文件。Warp 负责协调
工厂，而你的自托管 worker 负责检出仓库、运行
命令，并在你自己的基础设施上提供沙箱文件系统。

## 文件结构

```text
self-hosted-worker/
├── factory.yaml                             # 仓库、warp/core@^1 blueprint 和 workerHost: factory-worker
├── skills/
│   └── core-skills.yaml                     # 引用所需的 warp/core 技能（pre-work-checks、code-quality、code-review、ui-verification）
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    └── linux-worker.yaml                    # Linux 沙箱（4 vCPU、8 GB 内存、linux/x86_64、ubuntu:24.04）
```

## 工作原理

- **共享的 `warp/core@^1` 流程**：`factory.yaml` 设置了
  `blueprint.extends: warp/core@^1` 并省略 `workers/`。`workerDefaults`
  （`model: auto`、`runner: linux-worker`、`workerHost: factory-worker`）会自动
  应用到托管的 foreman、task worker 和 researcher 上。
- **自托管执行**：把 `workerHost: factory-worker` 设在
  `factory.yaml` 的 `workerDefaults` 下，这个工厂里的每次运行都会被路由到那个
  自托管 worker。本地的 worker overlay 或 automation 可以覆盖
  `workerHost`（例如用 `workerHost: warp` 让某个 worker 跑在
  Warp 托管的算力上）。
- **平台匹配**：runner 的平台必须和你的 worker 后端
  一致（见 [Open Factory Spec 的 runner 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/runners.md)）。
  这个示例面向 Docker 后端（`linux/x86_64`），它会在
  `linux/amd64` 或 `linux/arm64` 的守护进程上运行 Linux 容器。worker 的二进制文件
  本身可以跑在 Linux、macOS 或 Windows 主机上；Kubernetes 和 Direct 后端
  各有各的平台要求。

## <a id="deploy-the-self-hosted-worker"></a>部署自托管 worker

应用这份定义之前，先部署一个自托管 worker，带上
`--worker-id factory-worker`（或者你自己选的 ID）。见
[自托管快速入门](https://docs.warp.dev/factories/self-hosting/quickstart/)
和[自托管概览](https://docs.warp.dev/factories/self-hosting/)。
自托管需要 Enterprise 套餐，而且要为你的团队启用才行。

## 定制示例

做下面这些改动之前，先把整个 `self-hosted-worker` 目录
拷进你自己的仓库。各示例通用的设置流程，见[使用示例](../../README.md#use-an-example)
一文。

1. [部署一个自托管 worker](#deploy-the-self-hosted-worker)。
2. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/issue-labeled/automation.md` 里）换成你的仓库。
3. 把 `factory.yaml` 里的 `workerHost` 设成你的 worker 的 `--worker-id`。
4. 把 `runners/linux-worker.yaml` 里的 `platform.arch` 设成和你的 Docker
   守护进程一致（`linux/amd64` 用 `x86_64`，`linux/arm64` 用 `aarch64`）。
5. 保留 `skills/core-skills.yaml`（可以选择在 `source` 里固定一个 ref），或者
   把它换成所需的 `warp/core` 技能的本地副本，放在
   `skills/`。
6. （可选）要把某个 worker 改回 Warp 托管的算力上运行，就在
   `workers/` 下加一个本地 overlay，让它扩展托管的那一份（例如
   `extends: warp/core/task-worker@^1` 加上 `workerHost: warp`），然后在
   `factory.yaml` 的 `blueprint.workers` 下把它映射进去（例如
   `warp/core/task-worker: task-worker`），或者把它指派给特定阶段，用的是
   `blueprint.staffing`。
