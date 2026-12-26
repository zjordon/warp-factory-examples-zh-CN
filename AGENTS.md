# 给 agent 的工作说明

本仓库是 [warpdotdev/warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples) 的非官方简体中文翻译。范围、与上游的差异和翻译原则见 [TRANSLATION.md](TRANSLATION.md)，术语见 [GLOSSARY.md](GLOSSARY.md)。动笔前先读这两份。

## 必须守住的规则

1. **逐行对齐**。每个译文文件和上游同一个 commit 的同名文件行数相同，第 N 行对应第 N 行。不合并、不拆分、不增删行，空行对空行。
2. **原样保留**：行内代码、链接的目标地址、HTML 标签及其属性、锚点 id、文件路径、配置键和取值。
   - 行内代码只要求集合一致，为了中文语序可以调换先后。
   - 跨行写法的行内代码（上一行以没闭合的反引号结尾）逐行对应，不能把两行的内容互相挪动。
   - 整行只有标记或符号的行必须与上游一致，只允许把英文标点换成对应的中文标点。
3. **围栏代码块逐字一致**。唯一的例外是 `text` 块里目录树行的行尾注释：可以译成中文，`#` 和它前面的空格数不变。`bash` 块里的命令、将来可能出现的 YAML 示例都不动，示例是给读者直接拷走的。
4. **只翻译 27 个 README**：根目录的 `README.md` 和 26 个 `examples/*/README.md`，由 `config/scope.json` 的 `include` 决定。其余文件都在 `verbatim` 里，必须与上游逐字节一致，不要手工编辑，包括 `factory.yaml`、worker 提示词、automation、runner、技能、scorer 和 `scripts/`。README 里引用它们的路径一律保持原样，哪怕路径里有空格。
5. 译文里不加译者注，不补充上游没有的内容。
   - 例外只有 README 顶部的译本声明，由 `config/overrides.json` 加入。
6. 中文语境里用弯引号 “ ”，不用直引号。
7. **不要手工 `git add` 原样收录的文件**。上游有 2 个文件带可执行位，Windows 上的 `git add` 会把它丢掉。提交前先跑一遍后处理，它会用 `git update-index` 补上，校验脚本会检查这一项。

## 改动后必做

```bash
node tools/postprocess.mjs
node tools/check-translation.mjs
```

`postprocess.mjs` 是幂等的机械加工，按顺序做这几件事：应用覆写（README 顶部的译本声明）、把指向仓库里没有的上游文件的链接改指上游、给被引用的标题补上原来的锚点、把原样收录的文件拷成与上游逐字节一致并补上可执行位、删掉上游已经移除的原样收录文件。链接地址不用手工改，直接照上游写，后处理会统一处理。

`check-translation.mjs` 逐行对照上游原文，必须以“问题 0 个”结束。输出里三种标记的含义：

- `×` 问题：结构被改坏了，必须修。原样收录的文件缺失、与上游不一致、可执行位不对，也都算问题。
- `!` 疑似未翻译：一行里还留着 6 个以上原样照搬的连续英文单词。是漏译就补上；是产品名、人名、要原样输出的消息就保留。
- `注` 提示：上游自身的坏链接，或上游已经挪走了被覆写的内容。“覆写未生效”说明上游改写了 README 开头的引言，要更新 `config/overrides.json` 里的定位文本。

## 配置文件

| 文件 | 用途 |
| --- | --- |
| `sync.json` | 上游仓库地址和当前对应的 commit |
| `config/scope.json` | 翻译范围：`include` 是要翻译的路径，`exclude` 是不收录的路径（上游的 CI），`verbatim` 是不翻译、原样收录的路径，`own` 是本仓库自己的文件（在 `verbatim` 的通配范围里，但不算上游的副本，也不会被当成过期文件删掉），`forbidden` 是不允许出现在仓库里的内容 |
| `config/overrides.json` | 覆写规则：按内容定位上游的某些行，整行替换或移除 |
| `config/anchor-fixes.json` | 上游写错的锚点的修正表，目前是空的 |

## 同步上游

按 [sync-upstream skill](.agents/skills/sync-upstream/SKILL.md) 的步骤做。要点：`node tools/sync.mjs --apply` 会把版本号、链接这类机械变化直接套到译文上，并列出真正需要翻译的改动；处理完后用 `node tools/sync.mjs --finish` 收尾，它会更新 `sync.json` 和 `SYNC.md`，再自动运行后处理和校验，把原样收录的文件更新成上游的新版本。不要用 git merge 或 cherry-pick 去合并上游。

skill 的正本在 `.agents/skills/sync-upstream/SKILL.md`。`.claude/skills/sync-upstream/SKILL.md` 是给 Claude Code 发现用的入口，只指向正本；改流程时改正本。

## 脚本

| 脚本 | 用途 |
| --- | --- |
| `check-translation.mjs` | 校验。不带参数校验整个仓库；带片段 ID 时校验 `.work/out/` 里的片段 |
| `postprocess.mjs` | 后处理，见上 |
| `sync.mjs` | 同步上游：检测、机械套用、生成待办、收尾 |
| `patch-lines.mjs` | 按行号把译文打到上游原文上：从上游原文出发，只替换补丁里列出的行。适合翻译新增的示例 README |
| `chunk.mjs` | 把大文件切成按行对齐的片段，分批翻译后再拼装。本仓库的文件都很小（最大的一篇 211 行），用不上；`--assemble` 会用 `.work/out/` 里的片段整体覆盖对应的文件，不要对已有的译文重跑 |

### 用 patch-lines.mjs 翻译

把译文写进一个补丁文件，每个条目三行：`@@ <行号>`、上游原文（写全或只写开头都行）、译文。然后：

```bash
node tools/patch-lines.mjs <文件路径> <补丁文件>
```

上游原文用来防止行号错位，对不上时整个补丁都不写入。它每次都从上游原文重新生成整份文件，所以只在初次翻译和翻译新增的文件时用；直接在译文里做的修改，会被下一次运行覆盖。

脚本通过 `.upstream/` 目录里的 git 对象读取上游原文，这个目录不入库。第一次使用时先建好它：

```bash
git clone --depth 1 --single-branch --filter=blob:limit=1m --no-checkout https://github.com/warpdotdev/warp-factory-examples.git .upstream
```

手头已经有一份上游的完整克隆时，可以用环境变量 `ZH_UPSTREAM_DIR` 指向那个目录，省得再克隆一份。

`.work/` 是临时工作目录，同样不入库，可以随时删除。

## 换了终端或 agent

- 脚本在 Windows 上默认把输出转成 GBK。如果看到乱码，在命令前加 `ZH_UTF8=1`。
- 重新克隆或换了机器之后，`.upstream/` 要按上面的命令重建，脚本才能读到上游原文。
