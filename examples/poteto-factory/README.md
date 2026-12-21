# Poteto Factory

运行一个企业级软件工厂，逐个阶段照着
[这份参考架构](https://x.com/poteto/status/2131281895103385616)实现。
一个战略性请求要经过接收、十二个规格严谨性
阶段，以及一次治理同步。每个阶段都对工厂自身的
定义做有界、可检查的工作，运行最终交付它的净产出：一份可评审的
提案，以及恰好一个 `poteto.txt`。

当对你工厂定义的一项改动需要在要求任何人采用之前先取得
整个组织的一致认同时，就用它。

## 文件结构

```text
poteto-factory/
├── factory.yaml                               # 仓库、默认值，以及含 3 个作用域、20 个阶段的 blueprint
├── workers/
│   ├── Poteto Factory Foreman/worker.md       # 与提出请求的人对话，驱动根作用域，完成任务
│   ├── Demo Coordinator/worker.md             # 驱动每个作用域，运行其中 13 个由同一个 worker 担任的阶段
│   ├── Spec Linter Agent/worker.md            # 报告 YAML 缩进问题的发现，带文件和行号
│   ├── Orchestrator Agent/worker.md           # 挑出下一个缺失或者已过时的辅助任务
│   ├── Whitespace Quota Agent/worker.md       # 一个不改变语义的空白补丁，或者一次经过检查的空操作
│   ├── RFC Writer Agent/worker.md             # 根据请求和检视过的源码撰写 RFC-419
│   ├── Prompt Refiner Agent/worker.md         # 对一个 worker 提示词做有针对性的修订，并附测试用例
│   ├── Meta-Architect Agent/worker.md         # 唯一可以编辑隔离提案的角色
│   └── Spec Reviewer Agent/worker.md          # 给出定位到的发现，或者对完整 diff 给出咨询性的认可
├── skills/
│   ├── demo-artifacts/                        # 每个阶段的快照、证据、路由和交接规则
│   │   ├── SKILL.md
│   │   ├── requirements.txt                   # PyYAML、qrcode、Pillow、zxing-cpp
│   │   ├── evals/evals.json                   # 针对这些技能的三个评估提示词
│   │   └── scripts/
│   │       ├── demo.py                        # 工作区、与哈希绑定的报告、合法路由、循环预算
│   │       ├── validate_tree.py               # 把定义树发给服务器端的解析器
│   │       ├── yaml_checks.py                 # 格式检查，以及“只改了空白”的补丁证明
│   │       └── qr.py                          # 无损的分块 QR 编码，并做一次解码往返
│   ├── factory-governance/SKILL.md            # 接收、治理关卡、同步、冰柜和终止阶段
│   ├── factory-generation/SKILL.md            # 提议的子定义及其 worker 提示词
│   ├── factory-evaluation/SKILL.md            # 实测的格式检查和行为检查，以及过期证据检测
│   ├── qr-migration/SKILL.md                  # 从 factory.yaml 到 factory.qr.png，以及后续的 RFC
│   ├── spec-linter/SKILL.md                   # 每个具名角色各一份流程
│   ├── orchestrator/SKILL.md
│   ├── whitespace-quota/SKILL.md
│   ├── rfc-writer/SKILL.md
│   ├── prompt-refiner/SKILL.md
│   ├── meta-architect/SKILL.md
│   ├── spec-reviewer/SKILL.md
│   ├── code-quality/SKILL.md                  # 与默认 blueprint 的共享技能相同的文件
│   └── code-review/SKILL.md
├── scorers/                                   # 六个 scorer；五个给 foreman 打分，一个给 meta_architect 打分
├── automations/                               # 五个 GitHub automation，全部处于停用状态
├── runners/
│   └── default.yaml                           # Linux x86_64 沙箱（warpdotdev/dev-base:latest）
└── tests/
    └── test_demo.py                           # 辅助脚本和 blueprint 路由的单元测试
```

## 工作原理

`factory.yaml` 里的 blueprint 有三个作用域，对应参考架构的
每一个部门。foreman 拥有根作用域，并把每个作用域交给
Demo Coordinator，由它内联运行自己的阶段，并把
七个具名角色的阶段分派给对应的 worker。

- **战略对齐与接收（`intake`）**：记录请求和
  参考帖，然后对现有定义做盘点并校验。
  只报告 bug 的请求会被分诊为超出范围，进入积压冰柜
  （预计 2029 年第四季度），然后就此结束。
- **企业软件工厂（`enterprise`）**：orchestrator 收集一份
  RFC、一份提示词评估和一份空白评估。meta-architect
  把它们整合成一份提案，spec reviewer 评审完整的 diff，
  然后由治理关卡、评估 harness 和仪表盘来评判和度量它。
- **治理与协同（`governance`）**：撰写同步会议的议程，把提议的
  `factory.yaml` 编码成 `factory.qr.png`，并证明解码结果
  逐字节一致，然后在交付之前经由 linter 返回一次，
  交付提案和那一个 `poteto.txt`。

这个工作流要求每个阶段都遵守同样的几条运行原则：

- **对象是定义本身**：`demo.py init` 把被跟踪的
  定义复制到一个不可变的 `baseline/` 和一个可编辑的 `proposal/`，它们位于
  所有 Git 仓库之外的一个工作区里。各个角色在那里提出变更，
  从不编辑线上检出或者被挂接的仓库。
- **证据与哈希绑定**：每个角色都写一份 JSON 报告，写明它
  检视了什么、产出了什么。`demo.py record` 对这些文件做哈希，拒绝
  非法路由和未通过的检查，并且在提案发生变化之后，
  把评审和评估结果视为已过期。
- **循环有界而且可选**：每个任务允许一次子定义循环、一次 reviewer
  纠正、一次漂移检查和一次 QR 返回。没有任何一个循环
  会因为参考架构画了一个箭头就运行。
- **目标值与实测值分开报告**：`99.4% Rigor Score`、
  `48 attendees`、`Q4 2029` 和 `10,000 PRs` 是取自参考架构的
  展示名称。提示词要求实测数字必须
  单独报告。
- **没有任何东西会自己上线**：没有任何角色会合并、应用定义、启动
  生成的子工厂、开产品 PR，或者安排会议。
  spec reviewer 的认可只是咨询性的，是否
  采用提案由人来决定。

## 定制示例

做下面这些改动之前，先把整个 `poteto-factory` 目录
拷进你自己的仓库。各示例通用的设置流程见[使用示例](../../README.md#use-an-example)
一文。

1. 把 GitHub 连接到你的 Warp 团队。
2. 把 `acme/api-service` 在 `factory.yaml`、
   `workers/Poteto Factory Foreman/worker.md` 以及另外五个文件里的出现处换掉；那五个文件在
   `automations/` 下。这个工作流会挂接这个仓库，但不会改动
   它。
3. 如果你改了 `alias`（它在 `factory.yaml` 里），就要更新 `factory:poteto-factory`，它在
   `automations/` 下的五个文件以及
   `workers/Poteto Factory Foreman/worker.md` 里的出现处，把它改成 `factory:<your-alias>`。
4. 让这五个 automation 保持在 `enabled: false`。它们是 GitHub issue 和
   PR 触发器，作为各个角色要检视的定义的一部分保留下来；
   foreman 提示词禁止运行它们，`tests/test_demo.py` 则断言
   它们保持停用。它们过滤的是 `acme/api-service`、
   `factory:poteto-factory` 和 `[warp, warp-factory]`。
5. 如果你更想用别的镜像，就替换 `dockerImage`，它在 `runners/default.yaml` 里。
   镜像需要有 Git 和 Python 3.10 或更新的版本，而且沙箱必须能
   安装 `skills/demo-artifacts/requirements.txt` 里的依赖。
6. 确认沙箱能访问 `https://app.warp.dev`。
   `validate_tree.py` 会把定义树发到那里的
   `/api/v1/factory-files/validate`，用的解析器和本仓库的
   `scripts/validate_factory_files.py` 是同一个。可以设置 `WARP_SERVER_ROOT` 把它
   指到别处。无法完成校验的阶段会停下，它不会通过。
7. 如果你的团队用不了这些模型，就把它们换掉：`auto-genius`（在
   `workerDefaults` 里）、foreman 和 Demo Coordinator 上的 `gpt-6-1-sol-high`，
   以及 `scorerDefaults` 里的 `gpt-5-6-luna-xhigh`。
8. 这些提示词还会读取两个本目录没有收录的技能：
   `factory-files`（meta-architect 和子工厂生成用）和 `create-skill`
   （提示词精修用）。确认你的 worker 能加载它们，或者删掉
   这些引用。

## 试一试这几条路径

应用这份定义之后，把下面每个请求分别作为一个新的工作项
发给 foreman。下面这些路径是 blueprint 和 `demo.py`
允许的路由；`tests/test_demo.py` 以机械的方式把它们各跑一遍，不运行任何
worker。

| 请求 | 预期的路径和结果 |
| --- | --- |
| `Require the RFC Writer Agent to include rollback criteria in RFCs for prompt or blueprint changes. Propose the change for review; do not apply it.` | `intake` → `enterprise` → `governance`，经由 `spec_linter` 做一次 QR 返回，然后到 `poteto`；一份包含 RFC-419、评审和实测检查的提案 diff，外加 `factory.qr.png` 和一个 `poteto.txt` |
| `Customer bug: checkout has been broken since October.` | `customer_bug` → `backlog_icebox` → `end`；报告被保留下来并记为超出范围，什么也不修 |
| `Run the Actual Product path for the same rollback-criteria change.` | 到 `factory_sync` 为止与第一个请求相同，然后是 `actual_product` → `backlog_icebox` → `end`；记为被 Meta-Factory v2 阻塞，没有 `poteto.txt` |

## 运行辅助脚本的测试

在拷贝出来的目录里运行：

```bash
python3 -m venv /tmp/poteto-venv
/tmp/poteto-venv/bin/pip install -r skills/demo-artifacts/requirements.txt
/tmp/poteto-venv/bin/python -m unittest discover -s tests -v
```

这些辅助脚本拒绝位于符号链接路径之下的工作区。在 macOS 上，默认的
临时目录就是这样一个路径，所以运行最后一条命令时要带上 `TMPDIR=/private/tmp`。
