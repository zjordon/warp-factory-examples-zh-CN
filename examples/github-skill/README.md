# 给 GitHub 技能做版本管理

把共享的 GitHub 技能直接放进你的工厂仓库做版本管理，
这样技能的更新就可以通过 PR 来评审。由一个 foreman 处理
单个仓库里的明确请求，没有任何后台 automation。

这个示例带了一份 MCP 出现之前的 GitHub 技能基线（基于 `gh` CLI），
方便你在 Git 历史里查看或对比技能的迁移过程。它不是
当前的默认技能，也不支持只能用 MCP 的运行时。

## 文件结构

```text
github-skill/
├── factory.yaml                             # 仓库、别名和默认的 worker 设置
├── workers/
│   └── foreman/worker.md                    # 唯一的一个 foreman worker，处理明确的请求
├── skills/
│   └── github/                              # 所有 worker 都会加载的共享 GitHub 技能
│       ├── SKILL.md                         # 基于 CLI 的 GitHub PR、分支和评审流程
│       └── scripts/resolve-threads          # 用来回复并解决 PR 评审线程的辅助脚本
└── runners/
    └── linux-small.yaml                     # Linux 沙箱（2 vCPU、4 GB 内存、node:22-bookworm-slim）
```

## 工作原理

把技能放在 `skills/` 下，工厂里的每个 worker 都能用上它
（见 [Open Factory Spec 的技能指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/skills.md)）。
这里，`skills/github/SKILL.md` 和 `skills/github/scripts/resolve-threads`
用 `gh` CLI 完成 PR 操作和评审线程的处理。

想要干净地评审一次技能迁移，先把这份基线提交上去，然后在
一个单独的 PR 里更新 `skills/github/`，同时保持 `factory.yaml`、
`workers/` 和 `runners/` 不变。迁移到托管的 GitHub MCP 时，
要确认 API 调用走的是托管工具、Git 仍然能推送分支，
受限的运行也不会退回到 CLI。

## 定制示例

做下面这些改动之前，先把整个 `github-skill` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 `factory.yaml` 里的 `acme/api-service` 换成一个你的 Warp
   团队的 GitHub 安装能够访问的仓库。
2. 把 `factory.yaml` 里的 `alias` 设成你想给 foreman 用的名字。
3. 把 `runners/linux-small.yaml` 里的 `dockerImage` 换成一个
   包含 Git、`gh`、`jq`、Python 3，以及你仓库的构建和
   测试工具的镜像。
4. 确认你的运行时允许访问 GitHub CLI，并且会提供它的凭据
   （不要把令牌加进这些文件）。如果你的运行时要求使用托管 MCP，
   先更新 `skills/github/`，再执行 GitHub 操作。
5. （可选）把 `workerDefaults.model` 设成某个具体的 Warp Agent 模型 ID。

## 试试这个示例

配置好之后，给 foreman 发一个明确的请求（把 `#42` 换成你仓库里
一个真实的 PR 编号）：

> 读取已配置仓库里的 #42 号 PR。概括对方要求的
> 改动、三个反馈面上的全部意见，以及当前的 CI 状态。不要改动
> 这个 PR。
