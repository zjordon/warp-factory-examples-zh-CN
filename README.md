# Warp Factories 示例
> **非官方中文译本**：本仓库是 [warpdotdev/warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples)（MIT 许可，版权归 Denver Technologies, Inc.）的简体中文翻译，与 Warp 没有关系。内容对应上游 commit [3701a87](https://github.com/warpdotdev/warp-factory-examples/commit/3701a87269baa29a93b39f7e185ef1d8c59cc0ea)（上游提交于 2026-12-22），以英文原版为准。**只翻译了这份 README 和各示例的 README**；示例里的配置、提示词和脚本原样收录，与上游逐字节一致，可以直接拷走使用。配套的规范中文版见 [open-factory-spec-zh-CN](https://github.com/zjordon/open-factory-spec-zh-CN)。翻译范围和原则见 [TRANSLATION.md](TRANSLATION.md)，术语见 [GLOSSARY.md](GLOSSARY.md)。

[Warp Factories](https://docs.warp.dev/factories/) 是一套开放、灵活的基础设施，用来搭建
你自己的软件工厂。本仓库收录的是写成代码的工厂定义，你可以改一改用在自己的
项目里：小到一个评审 automation，大到多阶段的“issue 到 PR”流程。

Warp 的工厂定义格式基于采用 MIT 许可的
[Open Factory Spec](https://github.com/warpdotdev/open-factory-spec)
（[`SPEC.md`](https://github.com/warpdotdev/open-factory-spec/blob/main/SPEC.md)，
[JSON Schemas](https://github.com/warpdotdev/open-factory-spec/tree/main/schemas)）。
这些示例使用 Warp Factories 的 schema 版本 `v1alpha1`，不能直接与
Open Factory Spec `0.1` 的文档互换（例如 `v1alpha1`
使用 `FOREMAN` 和 `managedSecret`/`workerEnvironment`，而 Open Factory Spec
`0.1` 使用 `foreman` 和 `secret`/`environment`）。`v1alpha1` 各字段的
确切定义和合法取值，见
[Warp Factories 定义参考](https://docs.warp.dev/factories/factory-as-code/)。

`examples/` 下的每个目录都是一份完整的工厂定义。把某个
示例拷进你的仓库，按[使用示例](#use-an-example)的步骤操作，
再拿你代码库里的真实任务试一试。评估运行结果、比较不同
配置，见
[度量与改进](https://docs.warp.dev/factories/measure-and-improve/)。

## 示例一览

### 工厂组件

[工厂组件](https://docs.warp.dev/factories/shared-components/)提供
由 Warp 维护的 blueprint（`warp/core@^1`）和 worker（`warp/core/*@^1`），
它们会自动接收兼容的更新。从最贴合你流程的
那个最小模式开始：

- [`examples/core-blueprint-minimal`](examples/core-blueprint-minimal)：
  **`warp/core@^1` 从这里开始**——一个 `factory.yaml`、一个 runner、一个
  GitHub 触发器，没有任何本地 `workers/` 文件。
- [`examples/core-blueprint-params`](examples/core-blueprint-params)：
  **调整团队策略**——扩展 `warp/core@^1`，加上阶段 `params`，以及
  成对的 `foreman` 和 `task-worker` overlay（`merge_policy`、`autonomy`、
  `verification_instructions`）。
- [`examples/embedded-core-blueprint`](examples/embedded-core-blueprint)：
  **在 `warp/core@^1` 前后添加阶段或关卡**——把 `warp/core@^1` 嵌进
  一个自定义的外层 `engineering` 阶段，带上 `staffing`、`workers`、`params` 和
  `gateOverrides`。
- [`examples/custom-blueprint-shared-workers`](examples/custom-blueprint-shared-workers)：
  **保留自定义的阶段图**——定义一个内联的两阶段 blueprint
  （`investigate` → `deliver` → `end`），同时通过轻量的本地
  overlay 复用 Warp 托管的 `warp/core/*@^1` worker。

### 入门与完整流程

- [`examples/warp-default-blueprint`](examples/warp-default-blueprint)：
  Warp 的默认多阶段流程，扩展自 `warp/core@^1`，面向 GitHub、
  Linear 和 Slack，带有轻量的本地 worker 模型 overlay、共享技能、
  automation、scorer 和一个 Linux runner。
- [`examples/single-repo-quickstart`](examples/single-repo-quickstart)：
  面向单个仓库的最小工厂，不带 blueprint，用的是手写的
  worker。foreman 把带标签的 GitHub issue 转给一个负责实现的 worker，
  由它开出 PR 等待人工评审。
- [`examples/sdlc-issue-to-pr`](examples/sdlc-issue-to-pr)：
  多阶段的内联 blueprint，把来自 Slack、Linear 和 GitHub 的请求
  依次经过分诊、可选的规格编写、实现和独立评审，
  并扩展了一个用于 iOS 构建的 macOS worker、技能和
  scorer。
- [`examples/product-change-implementation`](examples/product-change-implementation)：
  把带标签的 issue 变成草稿 PR 里一份人可以编辑的规格文档，
  等待已提交的修订版得到明确批准，然后在同一个
  PR 上实现并评审这次变更。

### 接收与集成

- [`examples/slack-to-pr`](examples/slack-to-pr)：
  扩展 `warp/core@^1`，用于 Slack 频道接收。在某一个指定的
  Slack 频道里提及工厂，让进度、澄清问题和 PR
  链接都留在同一个消息线程里。
- [`examples/linear-to-pr`](examples/linear-to-pr)：
  扩展 `warp/core@^1`，用于 Linear agent 会话。把某个
  团队的 Linear issue 委派给工厂，并把产出的 PR 挂到 issue 上供
  人工评审。
- [`examples/jira-to-pr`](examples/jira-to-pr)：
  扩展 `warp/core@^1`，用于 Jira Cloud agent 会话。在某个
  项目的工作项上指派或提及 Warp，PR 链接会回到
  会话里，并作为一条工作项评论贴出。
- [`examples/github-assigned-issue`](examples/github-assigned-issue)：
  扩展 `warp/core@^1`，没有任何本地 worker 文件，用于基于指派的
  GitHub 接收。讲的是指派带标签的 issue，以及什么时候该选指派
  而不是就绪标签。

### Blueprint 模式

- [`examples/blueprint-linear`](examples/blueprint-linear)：
  最小的两阶段 blueprint，无条件地从事故记录里提取信息，
  整理成结构化的交接文档（`extract` → `handoff`）。
- [`examples/blueprint-revision-loop`](examples/blueprint-revision-loop)：
  带条件入口的最小 blueprint，同一个 worker 自检循环，
  起草并检查发布说明，直到满足请求为止。
- [`examples/blueprint-human-gate`](examples/blueprint-human-gate)：
  最小的 blueprint，写事故更新之前先在人工 `audience-choice` 关卡
  暂停，等人做决定。
- [`examples/poteto-factory`](examples/poteto-factory)：
  企业级软件工厂，治理环节全覆盖。九个 worker 把
  一个战略性的请求依次经过接收、RFC、架构、评审、评估、
  同步，横跨三个作用域和 20 个阶段，最后交付一份经过评审的提案，
  净产出一个 poteto。

### 单一用途的流程与安全

- [`examples/code-review-only`](examples/code-review-only)：
  只有一个 worker 的工厂，评审新开的 PR，
  把发现的问题贴出来供人决定要不要处理。
- [`examples/ui-verification`](examples/ui-verification)：
  只有一个 worker 的工厂，遇到带标签的 PR
  或 issue 时在浏览器里运行你的应用，并贴出截图和录屏的链接。
- [`examples/common-automations`](examples/common-automations)：
  日常维护：一个 worker 负责分诊 CI 失败、
  每周审计依赖、在推送时检查文档，并响应 Slack
  上的表情回应。
- [`examples/cve-remediation`](examples/cve-remediation)：
  分诊来自 GitHub、Slack、每周巡检或
  扫描器 webhook 的依赖漏洞，开出草稿 PR，采用受支持的
  最小升级并附上测试和重扫的证明，遇到破坏性
  或尚未修复的问题则停在人工关卡。
- [`examples/pqc-migration`](examples/pqc-migration)：
  盘点加密相关的依赖及其用法，提出一份分阶段的
  后量子密码迁移计划交人审批，然后做一处
  小的标准库变更，并交给人工安全评审。

### 多仓库、harness 与基础设施

- [`examples/monorepo-product`](examples/monorepo-product)：
  把工厂的作用域限定在 monorepo 里的一个产品目录，测试受影响的
  workspace 依赖方；共享包有变更时，会开出草稿 PR
  请负责人评审。
- [`examples/related-services`](examples/related-services)：
  协调 API 提供方及其
  消费方之间只做新增的契约变更，每个有改动的仓库各开一个 PR，
  并按提供方优先的顺序合并。
- [`examples/multi-harness`](examples/multi-harness)：
  扩展 `warp/core@^1`，给每个角色配备不同的 harness：用 Warp
  Agent harness 做协调，用 Claude Code 做 `implement`，用 Codex 做
  `review`，全程使用托管机密。
- [`examples/self-hosted-worker`](examples/self-hosted-worker)：
  扩展 `warp/core@^1`，在你自己的基础设施上运行，
  不需要任何本地 worker 文件：选一个自托管 worker（用 `workerHost` 指定），
  并让 runner 的平台与之匹配。
- [`examples/github-skill`](examples/github-skill)：
  把共享的 GitHub 技能纳入你工厂仓库的版本管理，
  并通过 PR 评审它的更新；起点是 MCP 出现之前的 CLI 基线。

## <a id="use-an-example"></a>使用示例

1. 把整个示例目录拷进你自己的 GitHub 仓库。可以
   放在仓库根目录，也可以放在某个子目录里。
2. 按示例 README 里的“定制示例”清单逐项完成。
3. 提交示例文件并推送到 GitHub。
4. 在 Warp 里创建工厂，使用
   [由 GitHub 托管的定义](https://docs.warp.dev/factories/factory-as-code/#where-the-definition-lives)，
   指向你的仓库、分支，以及包含
   `factory.yaml`。

配置好之后，`warp/factory-config` 检查会校验目标为
该分支的 PR。有变更推送到该分支或合并进去时，Warp
会把定义当作一个整体来校验和同步；校验失败时
保留最后一份有效的定义。

## 校验示例

检查某个示例是不是一份合法的工厂定义：

```bash
python3 scripts/validate_factory_files.py examples/single-repo-quickstart
```

## 布局规则

`v1alpha1` 各字段的确切定义和校验规则，见
[Warp Factories 定义参考](https://docs.warp.dev/factories/factory-as-code/)。
可移植的格式和相关概念，见
[Open Factory Spec](https://github.com/warpdotdev/open-factory-spec/blob/main/SPEC.md)
和它的各篇组件指南：

- **名字来自路径**：
  [`factory.yaml`](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/factory.md),
  [`workers/<name>/worker.md`](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/workers.md),
  [`automations/<name>/automation.md`](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/automations.md),
  [`runners/<name>.yaml`](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/runners.md),
  [`scorers/<name>/scorer.md`](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/scorers.md),
  以及 [`webhooks/<name>.yaml`](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/webhooks.md)。
  给资源改名就是移动它的文件或目录。
- **Blueprint**：多阶段流程、流转规则和人工关卡
  在 `factory.yaml` 的 `blueprint` 下声明，可以扩展一个已发布的
  共享 blueprint（`blueprint.extends: warp/core@^1`），也可以内联声明
  各个阶段（见
  [使用工厂组件](https://docs.warp.dev/factories/shared-components/)
  和
  [blueprint 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/blueprints.md)）。
- **每个工厂一个 foreman**：恰好有一个 worker 声明
  `workerRole: FOREMAN`（或者 `extends: warp/core/foreman@^1`）。扩展了
  `warp/core@^1` 的工厂会自动继承 Warp 托管的 foreman，可以
  省掉本地的 `workers/`。
- **harness 或模型**：`model`（Warp Agent harness 的简写）和
  `harness` 互斥；`workerDefaults` 必须声明其中之一。
- **覆盖是整体替换**：在 worker 或 automation 上声明 `secrets` 或 `mcpServers`，
  会替换继承来的列表，而不是与之合并。
- **技能的可见范围**：[技能](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/skills.md)
  放在 `skills/` 下时，工厂里的每个 worker 都会加载；放在
  `workers/<name>/skills/` 下的技能只供那个 worker 加载。

## 许可

[MIT](LICENSE)
