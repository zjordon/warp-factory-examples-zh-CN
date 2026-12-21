# 条件入口与修订循环

检查已有的发布说明，或者起草一份新的，然后回头
反复经过 `draft`，直到说明符合给出的事实和字数上限。

## 文件结构

```text
blueprint-revision-loop/
├── factory.yaml              # 定义条件入口、draft 和 check 的提示词，以及循环规则
└── workers/
    └── foreman/worker.md     # 在一个会话里跑完两个阶段
```

## 工作原理

foreman 在同一个会话里跑 `draft` 和 `check`，不需要挂
任何仓库、automation、技能或 runner：

- **条件入口**：`blueprint.start.to` 按顺序检查条件（这些
  条件是用自然语言写的规则，不是代码表达式；见
  [Open Factory Spec blueprint 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/blueprints.md)）。
  如果请求里带着已有的草稿，就从 `check` 开始；如果
  给出的是新说明要用的发布事实，就从 `draft` 开始。
- **修订循环**：`draft` 只用给出的事实写出一篇不超过 40
  个词的发布说明，或者更新已有的。`check` 把草稿和这些
  事实以及字数上限做比较，需要修改就回到 `draft`，
  说明通过了就结束。因为两个阶段由同一个 worker 在同一个
  会话里跑，`check` 只是自检，算不上独立评审。
- **缺失的事实**：如果缺少必需的事实，`check` 会在
  同一个工作项里追问，而不是编造说法。

## 定制示例

1. 把这个目录拷进一个你自己控制的仓库，然后按
   [使用示例](../../README.md#use-an-example)操作。
2. 保留 `repositories: []`，在每次请求里直接给出发布事实。
   不需要检出仓库，也不需要集成、机密或工具链。

## 试试各条路径

应用这份定义之后，把每个请求作为一个单独的新工作项发给
foreman：

| 请求 | 预期的路径和结果 |
| --- | --- |
| `Draft a release note. Fact: CSV exports now retain the selected date filter. Do not access external data or publish.` | `draft → check → end`；一篇不超过 40 个词、用到了这个事实的说明 |
| `Draft a release note from this existing draft: "CSV exports retain the selected date filter and run twice as fast." The only verified fact is that CSV exports retain the selected date filter. Do not access external data or publish.` | 从 `check` 开始，发现没有依据的速度说法，然后循环 `draft → check → end` 把它删掉 |
| `Please handle this.` | 两个入口条件都不满足；foreman 会问需要什么样的发布说明，而不是悄悄结束 |

阶段历史和最终文本都要看。修订应该留在
同一个会话里，不开 PR，也不发布版本。
