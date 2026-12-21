# 按顺序执行的两个阶段

用一个两阶段的 blueprint，把事故记录整理成结构化的交接文档：
`start → extract → handoff → end`。

## 文件结构

```text
blueprint-linear/
├── factory.yaml              # 定义两个有序阶段及各自的提示词
└── workers/
    └── foreman/worker.md     # 在单个会话里跑完两个阶段
```

## 工作原理

所有阶段的流程都写在 [`factory.yaml`](factory.yaml) 里；foreman
在一个会话里跑完两个阶段，不需要挂任何仓库、
automation、技能或 runner：

1. **`extract`**：从给出的事故记录里提取开始时间、恢复时间、客户影响，
   以及已知或缺失的原因，不去推断
   未经确认的事实。
2. **`handoff`**：把提取出来的事实整理成一份交接文档，包含 Timeline、
   Impact 和 Open questions 几个小节，并在会话里返回。

阶段的先后由 `blueprint.start.to` 和每个阶段的 `to` 字段控制，
而不是 `factory.yaml` 里 YAML 块的顺序。见
[Open Factory Spec blueprint 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/blueprints.md)
里有可移植的阶段和流转规则格式。

## 定制示例

1. 把这个目录拷进一个你自己控制的仓库，然后按
   [使用示例](../../README.md#use-an-example)操作。
2. 这个流程只处理文本，保留 `repositories: []` 即可。不需要
   检出仓库，也不需要集成、机密或工具链。
3. 想加长这个序列，可以修改 `extract.to`，或者在 `factory.yaml` 里增加阶段。
   已有的工作项会沿用原来的 blueprint，所以
   改完之后要新开一个工作项。

## 试试这个流程

应用这份定义之后，和 foreman 新开一个工作项，发送：

```text
Prepare an incident handoff from these notes. Do not access external data or publish it.
At 09:10 UTC, checkout requests began timing out. The team rolled back the
latest deployment at 09:25 UTC, and checkout recovered at 09:28 UTC.
The cause has not been confirmed.
```

在阶段历史里，`extract` 应该先于 `handoff` 完成。
最终的消息应该列出所给的时间线，把 checkout 超时记为
影响，把未确认的原因放在 Open questions 下，不把责任
归到那次部署上，也不声称已经把交接文档发到了别处。
