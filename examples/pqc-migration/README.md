# 后量子密码（PQC）迁移

把密码学相关的依赖和用法盘点成一份可以做差异比较的基线，以及一份
CycloneDX CBOM；提出一份分阶段的后量子密码（PQC）迁移计划，
与 NIST IR 8547（最终版，2026 年 10 月）或 NSA CNSA 2.0 对齐，供人明确
批准；然后每个草稿 PR 执行一个小而可评审的修复变更，
并把它送到独立的安全评审。

## 文件结构

```text
pqc-migration/
├── factory.yaml                                     # 仓库、Slack 集成、默认值和 blueprint
├── workers/
│   ├── foreman/worker.md                            # 处理接收、批准关卡、cron 路由和交付
│   ├── assessor/worker.md                           # 盘点密码学用法和 CBOM 基线，撰写分阶段计划
│   ├── implementer/worker.md                        # 实现一个已批准的变更并加上测试（auto-genius）
│   └── reviewer/worker.md                           # 独立审计密码学安全性、回退方案和测试
├── automations/
│   ├── pqc-issue-labeled/automation.md              # 带 pqc-migration 标签的 issue 触发
│   ├── github-mention-assign/automation.md          # 带标签的条目有人 @warp 提及或者被指派时触发
│   ├── slack-pqc-intake/automation.md               # your-security-channel 里有人 @ 提及时触发
│   └── monthly-crypto-inventory/automation.md       # 每月 1 日 09:00 UTC 运行一次基线差异巡检
├── skills/
│   ├── pqc-crypto-inventory/SKILL.md                # 多语言的密码学盘点、在线检查和 CBOM 操作手册
│   └── pqc-migration-plan/SKILL.md                  # NIST IR 8547 / CNSA 2.0 路线图和 Go 1.26+ TLS 操作手册
└── runners/
    └── linux-go.yaml                                # Linux 沙箱（4 vCPU、8 GB 内存、golang:1.26-bookworm）
```

## 前置条件

- **Warp Factories**：一个能用上
  [Warp Factories](https://docs.warp.dev/factories/) 的 Warp 团队，以及一个你可以
  提交这个目录的 GitHub 仓库。
- **GitHub 集成**：把 GitHub App 连接到你的 Warp 团队，并授予它
  对你目标仓库的访问权限。
- **Slack 集成（可选）**：把 Slack 连接到你的 Warp 团队，并在应用
  工厂之前把 Warp 的 Slack 应用邀请进你的安全频道。如果
  你只用 GitHub，就从 `factory.yaml` 里删掉 `slack`，并删除
  `automations/slack-pqc-intake/`。
- **运行时**：默认的 runner（`runners/linux-go.yaml`）用的是
  `golang:1.26-bookworm`，这样 `tls.ConnectionState.CurveID`（Go 1.25+）和
  标准库的 TLS 1.3 混合默认值（`X25519MLKEM768`、
  `SecP256r1MLKEM768`、`SecP384r1MLKEM1024`）开箱即用。如果
  你的目标仓库用的是别的语言，就把镜像换掉。

## 工作原理

`factory.yaml` 里的 blueprint 在四个 worker 之间跑六个阶段：`intake` →
`inventory` → `plan` → `remediate` → `review` → `handoff`。

- **盘点与基线差异（`inventory`）**：`assessor` 以只读方式
  使用 `pqc-crypto-inventory`，为 TLS、密钥交换（包括
  IPsec/VPN/WireGuard）、签名和 CA 证书链（记录公有信任与
  私有 PKI 的区别，在 Chrome 于 2027 年 3 月 15 日
  不再信任之前标记出受影响的公有信任 P-256 CA 证书链，并把 RSA-2048 和私有 PKI CA 的退役
  单独划定范围）、固件/制品签名（NIST SP 800-208、Cosign/Sigstore），
  以及对称密码和哈希的用法建立目录，带准确的文件路径和行号。如果
  可以做，它会运行只读检查（对主包的 `DefaultGODEBUG`
  构建默认值做检视，单独检查运行时的 `GODEBUG` 覆盖值，
  检视证书，或者用 `openssl s_client` 连接配置好的
  非生产端点），并与任何已提交的
  `docs/pqc/inventory.md` 和 `docs/pqc/cbom.json` 做差异比较。
- **分阶段计划、CBOM 和强制关卡（`plan`）**：`assessor` 使用
  `pqc-migration-plan`，把 `docs/pqc/inventory.md`、
  `docs/pqc/cbom.json`（CycloneDX 1.6）和 `docs/pqc/migration-plan.md` 提交到一个
  草稿 PR，它与 **Commercial / NIST IR 8547**
  （默认）或者 **NSA CNSA 2.0**（有人要求时）对齐。它提出一个小而
  可逆的修复变更（首次运行时是第一个演示步骤，
  后续运行时是下一个未完成的条目）。
  `migration-plan-approval` 关卡会暂停，直到有人明确批准
  已提交的那一版、要求修改计划（经由 `intake` → `plan` 或者
  `plan` → `plan` 路由），或者选择只要计划。
- **限定范围的修复与独立评审（`remediate`、`review`）**：
  `implementer` 只应用已批准的变更，使用受支持的标准
  库（避免使用狭窄的 Go `CurvePreferences` 列表，那样的列表会让 Go 1.26+
  内置的混合组失效），添加回环 TLS 握手测试来断言
  混合协商和经典回退两种情况下的 `tls.ConnectionState.CurveID`，
  并写明回滚步骤。`reviewer` 独立核实密码学
  安全性、与配置文件的对齐情况和测试；如果某项安全或兼容性取舍需要人来判断，就停在 `crypto-review-decision`。每一个
  PR 都保持草稿状态，
  绝不会自动合并。
- **每月定时巡检（`monthly-crypto-inventory`）**：运行 `inventory` →
  `handoff`，时间是每月 1 日 09:00 UTC，不开代码
  PR。`foreman` 把摘要和基线差异路由到目标仓库里一个专门的 GitHub
  跟踪 issue（标题是 `Monthly PQC cryptographic inventory`，带
  `factory:PqcMigration` 标签），并在配置了 Slack 时
  向 `your-security-channel` 发一条简短的提醒。

## 定制示例

做下面这些改动之前，先把整个 `pqc-migration` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 GitHub 和 Slack 连接到你的 Warp 团队（如果你只用 GitHub，就删掉 `slack`，它在
   `factory.yaml` 里；删除 `automations/slack-pqc-intake/`；再把 Slack
   提醒的那句话从 `factory.yaml`、`workers/foreman/worker.md` 和
   `automations/monthly-crypto-inventory/automation.md` 里
   删掉）。
2. 把 `acme/tls-gateway` 换成你的仓库，它出现在 `factory.yaml`、`workers/foreman/worker.md`、
   `workers/assessor/worker.md`，以及 `automations/` 下的所有 automation 里。
3. 在 `factory.yaml` 里设置 `alias`，并把 `"factory:PqcMigration"` 在
   `automations/github-mention-assign/automation.md`，
   `automations/monthly-crypto-inventory/automation.md`、`factory.yaml` 和
   `workers/foreman/worker.md` 里改成 `"factory:<your-alias>"`。
4. 在你的 GitHub 仓库里创建 `pqc-migration` 和 `factory:<your-alias>`
   两个标签。
5. 更新 `mentioned: [warp, warp-factory]` 和
   `assignees: [warp, warp-factory]`，它们在
   `automations/github-mention-assign/automation.md` 里，改成与你们团队在提及时或者指派时
   所用的 GitHub 账号名或者 bot 登录名一致。
6. 把 `your-security-channel` 在
   `automations/slack-pqc-intake/automation.md`，
   `automations/monthly-crypto-inventory/automation.md`、`factory.yaml` 和
   `workers/foreman/worker.md` 里的出现处换成你的 Slack 频道名，并把
   Warp 的 Slack 应用邀请进那个频道。
7. 检查 `automations/monthly-crypto-inventory/automation.md`：确认
   月度报告的去向（那个 `Monthly PQC cryptographic inventory`
   跟踪 issue 和/或你的 Slack 频道），调整 cron 时间表，或者
   如果你不想要定时巡检，就删掉这个 automation 目录。
8. 在 `skills/pqc-crypto-inventory/SKILL.md`
   和 `skills/pqc-migration-plan/SKILL.md` 里选择你的默认合规配置文件：**Commercial / NIST IR 8547** 是
   默认的；如果你的仓库面向 NSA CNSA 2.0 / NSS 的要求，就在 issue 或 Slack 请求里写明 **CNSA 2.0**，
   或者编辑技能，把 CNSA 2.0 设为你的
   默认值。
9. 如果你的仓库用的是别的运行时，就替换 `dockerImage`，它在 `runners/linux-go.yaml` 里
   （共享技能也覆盖 Node.js、Python、Java、代理和
   VPN 配置），并把 `go test ./...` 在 `factory.yaml`、
   `workers/implementer/worker.md` 和 `workers/reviewer/worker.md` 里的出现处，
   改成与你的测试命令一致。

## 首次运行流程

1. 在你的目标仓库里开一个 issue（例如 *“盘点密码学用法并提出一份 PQC 迁移计划”*；如果你
   想要 NSA CNSA 2.0 配置文件，就写明 `CNSA 2.0`，而不是
   NIST IR 8547 商用
   默认值），并打上 `pqc-migration` 标签。
2. 等工厂打上 `factory:<your-alias>` 标签、运行 `inventory`，并
   开一个草稿 PR，里面提交了 `docs/pqc/inventory.md`、
   `docs/pqc/cbom.json` 和 `docs/pqc/migration-plan.md`。
3. 检视草稿 PR 里已提交的计划和提议的那一个限定范围的变更。
   在 issue 或 PR 上回复并提及你配置的 bot 账号，用来
   **批准**（**approve**）这个计划、**要求修改**（**request edits**，这会在同一个草稿 PR 上重新运行 `plan`），或者
   **只要计划就停**（**stop at plan-only**）。
4. 批准之后，`implementer` 应用这个限定范围的变更，并配上单元测试和
   回环 TLS 握手测试，`reviewer` 独立审计 diff，
   `foreman` 交付这个草稿 PR，附上准确的测试结果和回滚步骤，
   交由人做安全评审和合并。
5. 合并之后，以后的每月巡检会与 `docs/pqc/inventory.md` 和
   `docs/pqc/cbom.json` 做差异比较；你也可以开一个 issue 或者在 issue 里提及工厂，
   请工厂执行 `docs/pqc/migration-plan.md` 里的下一个未完成的条目。

## 局限

- **对外部基础设施的可见性**：静态的仓库扫描看不到
  外部的负载均衡器、CDN、HSM、云上 KMS 的密钥策略、仓库之外的
  证书颁发机构，或者合作方的客户端 TLS 栈。在线的
  `openssl s_client` 检查只有在配置了 runner 能访问到的
  非生产端点时才会运行。
- **不提供合规认证或合规验证**：这个模板是用来辅助
  工程上的盘点、计划和代码变更的。使用它并不会为你的系统或者为 Warp
  授予或者意味着 FIPS 140-3、NSA CNSA 2.0 或者其他监管认证或
  验证。
- **Slack 频道别名**：
  `automations/slack-pqc-intake/automation.md` 里的 Slack 频道名会在应用工厂时解析，
  并且要求把 Warp 的 Slack 应用邀请进目标频道。
