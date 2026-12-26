# 术语表

翻译时统一使用这里的译法。目标是自然、准确、一致：不逐字直译，也不为了口语化省略信息。产品名、代码标识符、配置键、字段名、路径和文件名一律保留原样。

约定：

- 组件名（worker、blueprint、runner、automation、scorer）在正文里保留英文，一般小写；作为标题或列表标签的开头时首字母大写。需要说明时写成“english（中文）”，如“foreman（工头）”。
- 示例里的 worker 名（implementer、reviewer、assessor、researcher 等）和阶段、关卡的名字（`intake`、`spec-review` 等）保留英文。
- 已经译成中文的概念，第一次出现需要对照时写成“中文（English）”，如“阶段（Stage）”。
- 中英文之间加一个空格，中文句子用全角标点，数字保持半角。

## 统一译法

| 英文 | 中文 | 说明 |
| --- | --- | --- |
| Warp Factories / software factory / Factory | 不译 / 软件工厂 / 工厂 | 产品名不译 |
| example | 示例 | |
| worker | worker | 组件名，保留英文 |
| foreman | foreman | 保留英文。每个工厂恰好有一个，是请求的入口 |
| task worker（`task-worker`） | task worker | Warp 默认 blueprint 里负责变更的 worker |
| implementer / reviewer / assessor / researcher | 不译 | 示例里的 worker 名 |
| orchestrator、Demo Coordinator、meta-architect、spec reviewer | 不译 | Poteto Factory 里的角色名 |
| blueprint | blueprint | 组件名，保留英文 |
| Factory Components / core blueprint | 工厂组件 / 核心 blueprint | Warp 托管、可复用的 blueprint 和 worker，即 `warp/core@^1` |
| hosted（worker）/ Warp-maintained / published | 托管的 / 由 Warp 维护的 / 发布的 | `warp/core@^1`、`warp/core/*` 这类写法保持原样 |
| extends / inherit | 扩展 / 继承 | 配置键 `extends` 保持原样 |
| inline blueprint | 内联 blueprint | |
| overlay | overlay | 保留英文：叠在托管 worker 上的本地文件，只写要改的字段；“thin overlay” 译“轻量 overlay” |
| staffs / staffing | 配备 / `staffing` | 配置键保持原样 |
| policy / params / tune | 策略 / 参数 / 调整 | `params`、`merge_policy` 等键名保持原样 |
| pin（a model、a ref） | 固定 | |
| workflow | 流程 | 指 blueprint 定下的流程；Linear 的工作流状态仍译“工作流” |
| checkpoint / playbook | 检查点 / 操作手册 | |
| stage | 阶段 | 阶段名（`intake`、`triage` 等）保持原样 |
| gate / human gate | 关卡 / 人工关卡 | 关卡名（`spec-review`、`human-decision` 等）保持原样 |
| runner | runner | 组件名，保留英文 |
| automation | automation | 组件名，保留英文 |
| skill | 技能 | `SKILL.md`、`skills/` 路径保持原样 |
| scorer | scorer | 组件名，保留英文 |
| rubric | 评分标准 | scorer 用的评估标准 |
| harness | harness | 保留英文；“multi-harness” 译“多 harness” |
| agent / agent session | agent / agent 会话 | 保留英文 |
| triage | 分诊 | 阶段名 `triage` 保持原样 |
| spec（作为产物） | 规格文档 | `spec` 阶段名保持原样 |
| intake / handoff | 接收 / 交付 | 阶段名 `handoff` 保持原样 |
| issue | issue | 不译 |
| pull request / PR | PR | “draft pull request” 译“草稿 PR” |
| merge / readiness | 合并 / 就绪 | |
| label | 标签 | |
| mention / @-mention | 提及 / @ 提及 | 写在代码里的 `@warp`、`@`-mention 保持原样 |
| assignment / assignee | 指派 / `assignees` | |
| work item / run | 工作项 / 运行 | |
| sandbox | 沙箱 | |
| Docker image（`dockerImage`） | 镜像 | |
| checkout | 检出 | |
| workspace | 工作区 | pnpm workspace 保留英文 |
| scope（blueprint 里的） | 作用域 | Poteto Factory 的三个作用域 |
| scope / scoping（划定工作范围） | 范围 / 限定范围 | “out of scope” 译“超出范围” |
| self-hosted worker | 自托管 worker | |
| secret / credentials | 机密 / 凭据 | `secrets`、`managedSecret` 保持原样 |
| integration | 集成 | |
| trigger | 触发器 | |
| schedule / cron / sweep | 定时 / cron / 巡检 | “monthly sweep” 译“每月巡检” |
| inventory | 盘点 | PQC 示例里的 `inventory` 阶段名保持原样 |
| baseline | 基线 | |
| remediation | 修复 | `remediate` 阶段名保持原样 |
| migration plan | 迁移计划 | |
| compliance profile | 合规配置文件 | |
| rollback / fallback | 回滚 / 回退 | |
| contract / provider / consumer | 契约 / 提供方 / 消费方 | 相关联的服务示例 |
| monorepo | monorepo | 保留英文 |
| proposal | 提案 | Poteto Factory 的产出 |
| reference architecture | 参考架构 | |
| review / advisory review | 评审 / 咨询性评审 | “self-review” 译“自我评审” |
| finding | 发现 | 评审的发现 |
| evaluation / eval harness | 评估 / 评估 harness | |
| tracker | 跟踪系统 | Jira、Linear 这类；“tracking issue” 译“跟踪 issue” |
| direct message / thread / channel | 私信 / 线程 / 频道 | Slack |
| repository | 仓库 | |
| model | 模型 | 模型名保持原样 |
| prompt | 提示词 | |
| Warp team | Warp 团队 | |

## 标点与语气

- 对读者用“你”，不用“您”。
- 中文句子用全角标点：，。：；？！（）“”。代码、命令、路径里的标点保持半角。
- 引号一律用弯引号 “ ”，不用直引号。
- 破折号用“——”，省略号用“……”。
- 不加译者注，不补充上游没有的内容。
