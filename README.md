# DST Wiki 知识资产

《饥荒联机版》（Don't Starve Together）模组开发知识库。可以按中文名找到原版物品的注册名和组装方式，查组件的接口与生效条件，也可以从模组起步骨架开始。知识页注明核验所用的游戏版本，并在验证记录中说明源码审阅和实际运行各自覆盖的范围。

## 知识入口

| 想解决的问题 | 从哪里开始 |
|---|---|
| 给模组加一个可拾取物品、一件手持装备或一件护甲，代码放在哪些文件？ | [Cookbook 场景与组装骨架](index/cookbook/index.md) |
| 原版物品或生物怎样注册、由哪些组件组装？某种特效由谁生成？ | [原版 Prefab](index/reference/prefabs/index.md) · [FX 主题索引](index/reference/prefabs/fx-index.md) |
| 工具耐久怎么按次扣除？容器、战斗或温度用哪个组件接入？ | [组件索引](index/reference/components/index.md) · [按次消耗的 finiteuses 组件](wiki/reference/components/finiteuses.md) |
| 如何在 `modinfo.lua` 中声明配置项和游戏模式？ | [模组声明与 API](index/reference/api/index.md) |
| 雨棚怎样影响雨滴特效？有哪些组件和系统共同参与判定？ | [跨组件内部机制](index/reference/mechanisms/index.md) |
| 从一个游戏版本升级到另一个版本，哪些模组接入点可能受影响？ | [按起止版本查更新报告](wiki/updates/index.md) |

已知组件或注册名时，可以直接搜文件名、标题或别名。手头只有游戏显示名时，可先查[简中名与 Prefab 注册名对照](wiki/assets/README.md)。按需求浏览从 [Wiki 总导航](index/index.md) 开始。

人工维护的导航位于与 `wiki/` 同级的 [index/](index/)，按知识页的分类组织。例如 [API 索引](index/reference/api/index.md) 对应 `wiki/reference/api/`。角色页从[玩家角色索引](index/reference/prefabs/player-characters-index.md)进入。

## 使用与安装

用浏览器或 Markdown 编辑器即可阅读。通过 AI 查询或增修知识时，将本仓下载或克隆到宿主能访问的位置，再将独立发布的 [dst-wiki-skill](https://github.com/dst-dev-org/dst-wiki-skill) 安装到宿主的 Skill 目录。

第一次提问可以直接给出本仓的实际绝对路径，例如：

> 用 `<知识仓绝对路径>` 查询工具耐久怎样按次消耗，给出接入位置和依据。

示例中的路径换成知识仓根目录。常用知识库可以保存在用户级 `~/.dst-wiki/config.json` 的 `knowledge_root` 字段，本次提问明确给出的路径优先。Skill 和知识库可以分别安装、独立更新。

需要回查实现时，再用本地游戏安装准备对应版本的源码快照。Windows／Steam 可使用 Skill 随附的 `scripts/setup_raw.ps1`（传 `-KnowledgeRoot`），macOS／Linux／Steam 可使用 `scripts/setup_raw.sh`（传 `--knowledge-root`）指定本仓。当前快照位于 `raw/current/`，历史快照位于 `raw/archive/`。游戏源码仅在本地使用。

## 维护与贡献

从[维护说明](docs/README.md)了解知识页、导航和版本证据的分工。AI 任务按 [AGENTS.md](AGENTS.md) 选择流程。近期范围与待核验项见[维护计划](PLAN.md)。

本仓保存可复用的知识与核验依据。源码链接指向读者自行准备的本地快照，历史版本可能需要对应归档。缺少快照时仍可浏览知识页和更新报告。个人操作日志、批次分工与工具输出留在本地。

## 许可证

本仓原创知识页、文档和示例使用 CC BY-SA 4.0，允许商用，分发改作时须署名并按相同许可共享。游戏源码、资源及引用的第三方材料保留各自授权。详见[许可证](LICENSE)、[署名与例外](NOTICE)及[贡献约定](CONTRIBUTING.md)。
