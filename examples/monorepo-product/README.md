# Monorepo 里的单个产品

把工厂的作用域限定在 monorepo 里的一个产品目录（`apps/web`）。
工厂会测试有改动的包以及依赖它们的 workspace 包；只要有变更
碰到了共享包，就会开一个草稿 PR 并请求负责的团队评审，共享包指
`packages/*`。负责团队里的人会把 PR 标记为
就绪并合并。

## 文件结构

```text
monorepo-product/
├── factory.yaml                                     # Monorepo 配置、别名和 4 阶段 blueprint
├── workers/
│   ├── foreman/worker.md                            # 把 issue 限定在 apps/web 范围内，并处理交付
│   ├── implementer/worker.md                        # 实现变更，测试依赖方，声明对共享包的改动
│   └── reviewer/worker.md                           # 检查 diff、测试和共享包声明
├── automations/
│   └── web-issue-labeled/automation.md              # issue 带上 factory-ready:web 标签时触发
├── skills/
│   └── monorepo-ownership/SKILL.md                  # 产品范围、负责人、命令和升级规则
└── runners/
    └── linux-web.yaml                               # Linux 沙箱（4 vCPU、8 GB 内存、node:22-bookworm）
```

## 工作原理

`factory.yaml` 里的 blueprint 跑四个阶段：`scope` → `implement` →
`review` → `handoff`。

- **按产品限定范围的接收**：`automations/web-issue-labeled/automation.md`
  由带 `factory-ready:web` 标签的 `github` / `issue_labeled` 事件触发。这一个
  标签同时充当维护者的批准和产品选择器（因为 `labels`
  过滤器会匹配列出的任意一个值）。超出范围的 issue（比如属于
  另一个产品，或者主要改的是 `packages/*`）会被 foreman
  用一条评论拒绝，评论里写明正确的目录和负责人。
- **局部安装与完整安装**：`runners/linux-web.yaml` 起初只安装
  `apps/web` 及其依赖（`pnpm install --frozen-lockfile --filter "{apps/web}..."`），
  只打警告而不让设置失败，这样 worker 还能补救。如果
  改动碰到了 `packages/*`，`implementer` 会先运行完整的
  `pnpm install --frozen-lockfile`，然后对所有有改动的
  包及其依赖方做测试和类型检查（`pnpm --filter "...[origin/main]"`）。
- **共享包的升级处理**：任何碰到 `packages/*` 的 PR 都以
  草稿形式开出，在一个“Shared packages”小节里列出每个共享路径，并
  请求 `.github/CODEOWNERS` 里的团队评审（找不到时退回用
  `skills/monorepo-ownership/SKILL.md` 里的 `@acme/platform`）。
- **多个产品**：要在同一个 monorepo 里再加一个产品，把这个
  工厂复制一份，换上不同的 `alias`、触发标签和产品目录。标签
  和提示词定义的是产品范围，并不能强制文件系统层面的隔离。

## 仓库的前置条件

这个示例假设你有一个 pnpm workspace，`packageManager` 固定在
`package.json` 里，`pnpm-workspace.yaml` 覆盖 `apps/*` 和 `packages/*`，
每个包里都有 `test` 和 `typecheck` 脚本，`.github/CODEOWNERS` 里
写明了 `/packages/` 的负责人。`runners/linux-web.yaml` 用的是完整的
`node:22-bookworm` 镜像，因为 pnpm 的 `[origin/main]` 过滤器需要 `git`。

## 定制示例

做下面这些改动之前，先把整个 `monorepo-product` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml` 里的 `acme/monorepo`，连同
   `automations/web-issue-labeled/automation.md`、`runners/linux-web.yaml`（
   也就是 `/workspace/monorepo` 这个检出路径），以及下面这个文件里的一起换掉：
   `skills/monorepo-ownership/SKILL.md`。
2. 把 `apps/web` 和 `packages/*` 换掉，它们出现在 `skills/monorepo-ownership/SKILL.md`、
   `factory.yaml`、`workers/*/worker.md`、`runners/linux-web.yaml`，以及下面这个文件里：
   `automations/web-issue-labeled/automation.md`。
3. 在你的仓库里创建 `factory-ready:web` 标签（或者在这里把它改名：
   `automations/web-issue-labeled/automation.md`）。
4. 把 `skills/monorepo-ownership/SKILL.md` 里的 `acme/platform` 换成一个
   对这个仓库至少有读权限的真实 GitHub `org/team`。
5. 更新 pnpm 命令和 `[origin/main]` 基准分支，它们在
   `skills/monorepo-ownership/SKILL.md` 和 `runners/linux-web.yaml` 里；如果你的
   monorepo 用的是别的包管理器、构建工具或默认分支的话。
6. 如果你不是在 Node 22 上构建，替换 `runners/linux-web.yaml` 里的 `dockerImage`，
   并把 `factory.yaml` 里的 `alias` 设成你的工厂的名字。

这个示例保留了一个内联 blueprint，用来说明自定义的 monorepo 范围限定和
共享包升级流程。如果你想把 Warp 维护的
`warp/core@^1` 流程包在一个自定义的接收阶段后面，见
[`examples/embedded-core-blueprint`](../embedded-core-blueprint)。
