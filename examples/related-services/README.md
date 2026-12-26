# 相关联的服务

在一个工厂里协调一个 Go API（`acme/api-service`）和消费它的
Node web 端（`acme/webapp`）。每个有改动的仓库都会得到自己的 PR
和检查。成对的契约变更采用增量方式，并且先合并
提供方，再合并消费方；单个仓库的变更则开一个 PR，附上
针对未改动一方的兼容性证明。每一个
PR 都由人来合并。

## 文件结构

```text
related-services/
├── factory.yaml                             # 两个仓库、别名和 5 阶段 blueprint
├── workers/
│   ├── foreman/worker.md                    # 决定范围和先提供方后消费方的顺序，在 issue 上汇报
│   ├── implementer/worker.md                # 每个有改动的仓库开一个 PR，并运行契约检查
│   └── reviewer/worker.md                   # 做一次咨询性质的契约一致性评审
├── automations/
│   └── issue-labeled/automation.md          # 任一仓库里带 factory-ready 标签的 issue 触发
└── runners/
    └── linux-services.yaml                  # Linux 沙箱（4 vCPU、8 GB 内存、warpdotdev/dev-go:1.23）
```

## 工作原理

`factory.yaml` 里的 blueprint 跑 `scope` → `implement` → `review` →
可选的 `correct` → `handoff`。

- **共享检出**：每次运行都会把两个仓库检出到 `/workspace` 下，
  而 `runners/linux-services.yaml` 会为两者预取依赖
  （只记录警告，不让设置失败）。
- **增量、先提供方的范围界定**：在改任何代码之前，`foreman`
  会判断这个 issue 影响的是一个仓库还是两个。破坏性的契约
  变更（删除、重命名字段或端点，或者改变它们的类型）会被拒绝，
  并附上解释。成对的变更始终以增量方式修改提供方，
  这样已部署的消费方在两次合并之间还能正常工作。
- **相互关联的 PR 与契约探测**：成对的变更会开两个相互关联的
  PR，标题分别是 `[1/2]`（提供方）和 `[2/2]`（消费方）。`implementer`
  拿提供方当前 `main` 上的 schema 去探测消费方，然后
  用 vendor 进来的 schema 重新生成客户端，再重新运行常规检查。
- **单次咨询性评审**：`reviewer` 只检查一次契约一致性。
  可以据以行动的发现会经由 `correct` 在现有分支和 PR 上处理，
  然后直接进入 `handoff`，不再做第二次独立评审。
  foreman 会报告两个经过评审的 SHA 和当前的 head，并注明
  任何没有重新评审的修订后 head。

### 成对变更的合并顺序

1. 合并 `acme/api-service` 里的 `[1/2]`，等它落地（如果合并就会部署，
   那也要等部署完成）。
2. 合并 `acme/webapp` 里的 `[2/2]`。
3. 要回滚的话，先回退消费方，再回退提供方。

## 仓库的前置条件

- **提供方（`acme/api-service`）**：根目录下有 `openapi.yaml`，
  `go mod download`、`go build ./... && go test ./...`，以及
  `make contract-check`，用来对照 `openapi.yaml` 校验各个 handler。
- **消费方（`acme/webapp`）**：vendor 进来的 `api/openapi.yaml`、`npm ci`、
  `npm run lint && npm test`，以及 `npm run contract-check`，它支持
  `API_SCHEMA=<path>`，用来针对提供方的 `main` 测试兼容性。

## 定制示例

做下面这些改动之前，先把整个 `related-services` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `acme/api-service`（提供方）和 `acme/webapp`（消费方）在
   `factory.yaml`， `automations/issue-labeled/automation.md`，
   `runners/linux-services.yaml` 以及全部三个 `workers/*/worker.md` 文件里的出现处，都换成你的仓库。
2. 更新 `runners/linux-services.yaml` 里的预取命令，以及下面这些文件里的
   测试命令和契约检查命令（`workers/implementer/worker.md`），以及 schema
   路径（`workers/implementer/worker.md` 和 `workers/reviewer/worker.md`）。
3. 把 `dockerImage`（`warpdotdev/dev-go:1.23`）在
   `runners/linux-services.yaml` 里换成同时带有两套工具链的镜像。
4. 在两个仓库里都创建 `factory-ready` 标签（或者修改 `labels`，它在
   `automations/issue-labeled/automation.md`）。
5. 在 `factory.yaml` 里设置 `alias`，（可选）再设置 `workerDefaults.model`。

这个示例保留了一个内联 blueprint，用来说明自定义的、提供方优先的
多仓库契约流程。如果你想改用 Warp 维护的
流程，可以从 `warp/core@^1` 起步，见
[`examples/core-blueprint-minimal`](../core-blueprint-minimal) 或
[`examples/core-blueprint-params`](../core-blueprint-params)；想在保留自定义的
内联 blueprint 的同时复用托管的 `warp/core/*@^1` worker，见
[`examples/custom-blueprint-shared-workers`](../custom-blueprint-shared-workers)。

想要带 Slack 和 Linear 接收的完整生命周期，见
[`sdlc-issue-to-pr`](../sdlc-issue-to-pr)。
