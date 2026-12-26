# 翻译说明

本仓库是 [warpdotdev/warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples) 的非官方简体中文翻译，与 Warp 没有关系。上游采用 MIT 许可，本仓库原样保留了它的 `LICENSE`。

Warp Factories 示例是一组写成代码的软件工厂定义，每个示例都是一份可以直接拷走的 `factory.yaml` 加上配套的提示词和配置。本译本只是阅读辅助，示例的实际行为以英文原版为准。

## 收录了什么

| 位置 | 文件数 | 处理方式 |
| --- | --- | --- |
| `README.md`、`examples/*/README.md` | 27 | 翻译 |
| `examples/` 下的工厂定义：`factory.yaml`、`worker.md`、`automation.md`、runner、`SKILL.md`、scorer 等 | 222 | 不翻译，与上游逐字节一致 |
| `scripts/`（上游的校验脚本和测试） | 4 | 不翻译，与上游逐字节一致 |
| `CONTRIBUTING.md` | 1 | 不翻译，原样保留 |
| `.github/workflows/validate.yml` | 1 | 不收录 |

上游一共 257 个文件，除上表之外只剩 `LICENSE` 和 `.gitignore`：前者原样保留，后者换成了本仓库自己的。

当前对应的上游 commit 见 [SYNC.md](SYNC.md)。

## 和上游不一样的地方

- **译本声明**：README 顶部多了一段“非官方中文译本”的说明。它由 `config/overrides.json` 加入，占用了上游开头引言的位置，引言译成中文后接在声明后面，所以行数仍然对得上。
- **锚点**：标题译成中文后自动生成的锚点会变，被链接引用的标题都补上了原来的锚点（形如 `<a id="…"></a>`），所以上游的页内链接在这里照样可用。目前有两处：根 README 的 `use-an-example`（26 个示例 README 都链向它）和 `self-hosted-worker` 的 `deploy-the-self-hosted-worker`。
- **CI**：上游的 GitHub Actions 工作流没有收录。它用 `scripts/validate_factory_files.py` 把示例逐个发给 Warp 的服务器校验，是上游维护者自己的检查，在本仓库里跑没有意义。

上游的页内链接没有坏链，`config/anchor-fixes.json` 是空的。

## 没有翻译的内容

- **示例本身**：`factory.yaml`、worker 提示词、automation、runner、技能和 scorer 都是上游的英文原样。它们是要交给 Warp 执行的，翻译了就不能直接用。想知道某个文件写了什么，先读对应示例的 README，里面讲了每个文件的作用。
- **围栏代码块**：命令和目录树保持原样，只有 `text` 块里目录树每一行末尾的注释译成了中文，`#` 对齐的列宽不变。
- **写在行内代码里的示例请求**：例如 Poteto Factory 一节表格里的三条请求。行内代码属于必须原样保留的内容。
- **`scripts/` 和 `CONTRIBUTING.md`**：原样保留。
- 组件名在正文里保留英文，比如 worker、blueprint、runner，详见 [GLOSSARY.md](GLOSSARY.md)。

## 翻译原则

- **逐行对齐**：每个译文文件与上游同名文件行数相同，第 N 行对应第 N 行。这是同步上游的基础，由 `node tools/check-translation.mjs` 逐行校验。
- **原样保留**：行内代码、链接的目标地址、HTML 标签、锚点、文件路径、配置键和取值。
- **术语统一**：见 [GLOSSARY.md](GLOSSARY.md)。
- **文风**：自然、简洁的简体中文，不逐词直译，不省略也不扩写，不加译者注。
- **引号**：中文语境里用弯引号 “ ”，写法见术语表的“标点与语气”。

## 关于翻译质量

译文由模型完成，并经过了逐行的结构校验：代码、链接、表格、标签都没有被改动，原样收录的文件与上游逐字节一致。结构校验管不了语义，译文没有经过人工逐句审校。发现问题欢迎提 issue 或 PR，修改时请遵守上面的翻译原则，改完运行 `node tools/postprocess.mjs && node tools/check-translation.mjs`。

## 许可

上游以 MIT 许可发布，翻译属于它允许的修改和再分发。本仓库的译文同样按 MIT 许可提供，版权声明归上游作者 Denver Technologies, Inc.。
