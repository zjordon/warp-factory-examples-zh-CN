# 单仓库快速入门

在单个仓库里把带标签的 GitHub issue 变成 PR。当
维护者给 issue 加上 `factory-ready` 标签时，foreman 会把它转交
给一个负责实现的 worker，由它开出 PR，等待人工评审和
合并。

## 文件结构

```text
single-repo-quickstart/
├── factory.yaml                             # 仓库、别名和共享的 worker 默认值
├── workers/
│   ├── foreman/worker.md                    # 接收 issue，把实现工作委派出去，发布进展
│   └── implementer/worker.md                # 实现请求的变更并开出 PR
├── automations/
│   └── issue-labeled/automation.md          # GitHub issue 带上 factory-ready 标签时触发
└── runners/
    └── linux-small.yaml                     # Linux 沙箱（2 vCPU、4 GB 内存、node:22-bookworm-slim）
```

## 工作原理

- **接收**：`automations/issue-labeled/automation.md` 监听
  `acme/api-service` 里带 `factory-ready` 标签的 issue，并把它发给
  foreman。
- **委派**：foreman 把交付物重述清楚，和
  `implementer` 协调实现，并在 issue 上发布进展评论。
- **共享默认值**：两个 worker 都继承 `model: auto` 和 `runner:
  linux-small`，取自 `factory.yaml` 里的 `workerDefaults`（见
  [Open Factory Spec 的 `factory.yaml` 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/factory.md)）。
- **Runner**：`runners/linux-small.yaml` 提供一个 2 vCPU、4 GB 内存的 Linux 沙箱，
  镜像为 `node:22-bookworm-slim`。Linux runner 的工具链来自
  `platform.linux.dockerImage`（实例规格是 2 的幂），所以
  要选一个已经带上项目所需语言和工具的镜像（见
  [Open Factory Spec 的 runner 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/runners.md)）。

## 定制示例

做下面这些改动之前，先把整个 `single-repo-quickstart` 目录
拷进你自己的仓库。通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（出现在 `factory.yaml` 和
   `automations/issue-labeled/automation.md` 里）换成一个你的 Warp 团队
   的 GitHub 安装能够访问的仓库。
2. 把 `factory.yaml` 里的 `alias` 设成大家 @ 提及
   foreman 时用的名字。
3. 把 `runners/linux-small.yaml` 里的 `dockerImage` 换成一个适合你的
   技术栈的镜像。
4. （可选）把 `workerDefaults.model` 设成某个具体的 Warp Agent 模型 ID。

这个示例不用 blueprint，保持内联，用来说明尽可能小的
工厂布局，worker 都是手写的。想从 Warp 维护的
多阶段流程起步，一个本地 worker 文件也不写，就扩展 `warp/core@^1`，做法见
[`examples/core-blueprint-minimal`](../core-blueprint-minimal)。

需要分诊、已提交规格的审批，以及对修订版的独立评审，见
[`sdlc-issue-to-pr`](../sdlc-issue-to-pr)。
