---
name: sync-upstream
description: 把上游 warpdotdev/warp-factory-examples 的新变化同步到本仓库的中文翻译里。用户说“同步上游”“更新到最新”“同步一下上游”时使用。
---

# 同步上游

上游更新得比较勤，但大部分改动落在原样收录的文件上（示例的配置、提示词和脚本），不需要翻译，收尾时会自动对齐。真正要处理的只有 23 个 README 的变化。这个流程把变化分成“脚本直接套用”和“需要翻译”两类。

## 步骤

### 1. 准备

确认工作区干净，没有未提交的改动。`.upstream/` 不存在时先按 AGENTS.md 里的命令建好。

### 2. 检测并机械套用

```bash
node tools/sync.mjs --apply
```

输出会说明：范围内多少个文件变了、多少行已由脚本套用（版本号、链接）、多少处需要处理，以及原样收录的文件更新、新增、移除了几个。同时写出两份待办清单：

- `.work/sync-jobs.md`：给人读的
- `.work/sync-jobs.json`：同样内容的结构化版本

上游已经删除的译文文件，这一步会一起删掉。

### 3. 处理待办

读 `.work/sync-jobs.md`。同一文件里的条目已经按从下到上的顺序排好，**按清单顺序逐条处理**，行号才不会互相干扰。先读 GLOSSARY.md 和 TRANSLATION.md 的“翻译原则”。

| 清单里的说法 | 怎么做 |
| --- | --- |
| 上游第 N 行（对应译文第 M 行） | 参考旧译文，把上游的新内容重译，替换译文第 M 行 |
| 在第 N 行之后插入几行新内容 | 翻译这些新行，插到译文第 N 行之后（N 为 0 表示文件开头） |
| 删除第 X–Y 行 | 删除译文的这些行 |
| 用上游第 X–Y 行替换译文第 A–B 行 | 翻译上游的新行，替换译文的对应行 |
| 新增文件 | 整篇翻译后写到相同路径 |
| 行数对不上 | 译文的行数和上游旧版已经不一致，整篇重新对照 |

定位行的时候用内容匹配而不是只靠行号，改之前先看一眼那一行是不是清单里说的内容。新增的示例 README 可以写成补丁，用 `node tools/patch-lines.mjs <路径> <补丁文件> --sha <新 commit>` 打到上游原文上。

上游新增一个示例目录时，它的 README 自动落在翻译范围里（`config/scope.json` 的 `include` 是 `examples/*/README.md`），其余文件自动原样收录，不需要改配置。

翻译时要守住 AGENTS.md 里的规则：逐行对齐，代码、链接、标签原样保留。链接地址不用手工改指上游，后处理会统一做。每个示例 README 的“定制示例”一节开头几乎是一样的（先把整个目录拷进自己的仓库，再去看根 README 的“使用示例”），直接照搬现有的译法。

### 4. 收尾

```bash
node tools/sync.mjs --finish --note "一句话说明这次看得见的变化"
```

它会更新 `sync.json` 和 `SYNC.md`，然后自动运行后处理和校验：原样收录的文件被覆盖成上游的新版本，可执行位补齐。必须看到“问题 0 个”。没通过就按提示修，再运行：

```bash
node tools/postprocess.mjs && node tools/check-translation.mjs
```

看一眼输出里的 `注`：

- “覆写未生效”：上游改写了 README 开头的引言，更新 `config/overrides.json` 里的定位文本。
- 新出现的“上游本身就失效的锚点链接”：查一下它应该指向哪个标题，往 `config/anchor-fixes.json` 里加一条。已经登记过的不用管。
- 新出现的“上游本身失效的相对链接”：一般不用管，数量明显变多时再看。

### 5. 提交

```bash
git add -A
git commit -m "同步上游 <新 commit 前 7 位>"
```

提交前确认可执行位没有丢：`git ls-files -s | grep "^100755"` 里应该能看到上游标了可执行位的文件。要不要推送由用户决定，不要自行 push。

## 注意

- 不要用 `git merge`、`git cherry-pick` 或 `rebase` 去合并上游。本仓库和上游没有共同历史，按 git 历史合并会把译文覆盖回英文。
- 上游没有 tag，按 commit 锚定，`sync.json` 里的 `sha` 就是当前对应的版本。
- 原样收录的文件永远与上游逐字节一致。上游改了它们，不需要你动手，收尾时会自动覆盖。
- 有些原样收录的文件路径里有空格，例如 `workers/Poteto Factory Foreman/worker.md`、`automations/Linear agent sessions/automation.md`。照原样保留，不要改名。
- 上游一次改动几十个文件时（例如 2026-12-22 合并的 #49，各示例改用 Warp 托管的工厂组件 `warp/core@^1`），待办会很多：原样收录的文件不用管，集中处理示例 README。
- 上游新增或删除了示例时，`TRANSLATION.md`、`AGENTS.md` 里的文件数、`SYNC.md` 开头的介绍和 `GLOSSARY.md` 里的术语不会自动更新，要手动改。
