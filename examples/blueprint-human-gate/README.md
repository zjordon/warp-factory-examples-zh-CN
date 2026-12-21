# 人工决策关卡

写事故更新之前先暂停，让人来选择目标
受众或者取消：`prepare → audience-choice gate → write → end`。

## 文件结构

```text
blueprint-human-gate/
├── factory.yaml              # 定义 prepare 和 write 两个阶段，以及 audience-choice 关卡
└── workers/
    └── foreman/worker.md     # 跑完两个阶段，并转达关卡的提问
```

## 工作原理

foreman 在一个会话里跑完两个阶段，不需要挂任何仓库、
automation、技能或 runner：

1. **`prepare`**：概括给出的事故事实，先不写
   更新，然后打开 `audience-choice` 关卡。
2. **`audience-choice` 关卡**：请提出请求的人选择客户、
   内部事故频道或者取消。提问或者无关的回复
   会让关卡保持打开，流程不往下走。
3. **`write`**（或 **`end`**）：选择取消会立即结束流程。
   选了受众就会运行 `write`，产出的客户更新里不出现
   内部组件名，或者产出保留组件名的内部更新。

## 定制示例

1. 把这个目录拷进一个你自己控制的仓库，然后按
   [使用示例](../../README.md#use-an-example)操作。
2. 保留 `repositories: []`，用虚构的事故事实来测试。不需要
   检出仓库，也不需要集成、机密或工具链。

## 试试这个关卡

应用这份定义之后，和 foreman 新开一个工作项，发送：

```text
Prepare an incident update. Facts: checkout timed out from 09:10 to 09:28 UTC.
Restarting the cart-cache service restored checkout. The cause is unknown.
Do not access external data, choose an audience for me, or publish the update.
```

`prepare` 阶段应该摆出事实并打开 `audience-choice`，先不
写更新：

1. 在同一个会话里回复 `What are my options?`。foreman 应该
   回答问题，但不关闭关卡，也不开始 `write`。
2. 回复 `Use customers.`。关卡就此通过，`write` 返回一份客户
   更新，写明故障时段和恢复情况，不提 `cart-cache`，也不提任何
   未确认的原因。
3. 新开一个工作项，重复上面的请求，然后回复 `Use the internal incident
   channel.`。这份更新应该保留 `cart-cache`。
4. 再新开一个工作项，重复请求并回复 `Cancel the update.`
   流程应该直接结束，不运行 `write`。

关卡只是收集人的决定；它不会发布更新，也不会
授予发布权限。关卡和 blueprint 的通用格式，见
[Open Factory Spec blueprint 指南](https://github.com/warpdotdev/open-factory-spec/blob/main/docs/blueprints.md)。
