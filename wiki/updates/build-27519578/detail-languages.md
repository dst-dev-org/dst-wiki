# 本地化与文案键

按[两版快照](index.md)逐文件配对唯一的 `msgctxt`，比较各键下的 `msgid` 与 `msgstr`，保留空串。每份语言文件在各自版本的键集合及英文原文均与 `strings.pot` 一致。表内计数按一个文件计算，语言之间不能相加。未检验翻译质量、引擎回退、平台渲染或交易结果。

## 键的迁移

| 编号 | 文件（增／删行） | 变化 | 影响接入／条件 | 证据位置 | 核验状态 |
|---|---|---|---|---|---|
| <a id="script-301"></a>script-301 | `languages/strings.pot`（+3614/−34） | 接口变更。单键 `STRINGS.ACTIONS.UNWRAP` 改为 `GENERIC`、`STOCKING` 两项，`RUMMAGE` 新增 `STOPDECORATE`。 | 必须适配直接取旧单键拼接字符串的代码。按动作变体查键，触发条件见 [script-2](detail-scripts.md#script-2) 和 [script-3](detail-scripts.md#script-3)。 | 旧 L2317–2319 → 新 L2322–2329、L1777–1779。 | 已核验 |
| <a id="script-302"></a>script-302 | `languages/strings.pot`（+3614/−34） | 接口变更。`STRINGS.UI.PURCHASEPACKSCREEN` 移除 `DISCOUNT_FILTER`、`FILTERS`、`TYPE_FILTER`、`VIEW_CURRENCY` 和 `VIEW_REGULAR`。 | 必须适配直接读取这五个旧键的界面。按实际筛选项检查新键，`COLLECTION_FILTER`、`ITEM_FILTER` 和 `SORT_FILTER` 各自命名，不能按原序号一一替换。 | 旧 L438907、438947、439152、439162、439167 → 新 L442402、442537、442707。弹窗入口见 [ui-1](detail-ui.md#ui-1)。 | 已核验 |
| <a id="script-303"></a>script-303 | `languages/strings.pot`（+3614/−34） | 资源文案。89,410 → 90,126 键，新增 722、删除 6。新增项中角色台词 527，皮肤名和说明各 46，UI 35，皮肤类型 25，物名 22，配方文案 11，其他 10。 | 建议调整以固定行号或旧英文原文定位的词典。共有键中 9 个英文原文有变，涉及女武神和伍迪的 6 个角色键、洗衣袜、鲨鱼名第 3 项与渲染质量提示。按上下文键读取时仍须处理上列删除项。 | 旧 L7–447054 → 新 L7–450634，逐键对照。示例为 `STRINGS.NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343972 → 新 L346642。 | 已核验 |

## 各语言文件

“改译”统计两个版本共有键的 `msgstr` 值变化，“同改”是其中英文原文也改变的键数，“新增空译”统计新增键的空 `msgstr`。各文件均核对全部上下文，证据列选取能定位变化的键，省略公共前缀 `STRINGS.`。

| 编号 | 文件（增／删行） | 变化 | 影响接入／条件 | 证据位置 | 核验状态 |
|---|---|---|---|---|---|
| <a id="script-304"></a>script-304 | `languages/chinese_s.po`（+3637/−57） | 资源文案。改译 22 项，同改 5 项，新增空译 10 项。洗衣袜改为「珍珠的长筒袜」，`body_woodie_survivor` 和 `body_woodie_survivorp` 改为「脏兮兮的行头」。 | 建议调整按旧名称查找洗衣袜或服装的代码。保留注册名和检索别名。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`CHARACTERS.WALTER.DESCRIBE.BAT_BOSS_SHADOW` 旧 L28445 → 新 L28660。服装旧 L394435–394442 → 新 L397660–397667。 | 已核验 |
| <a id="script-305"></a>script-305 | `languages/chinese_t.po`（+3636/−56） | 资源文案。改译 21 项，同改 4 项，新增空译 10 项。繁中改译数与简中不同。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`CHARACTERS.WALTER.DESCRIBE.BAT_BOSS_SHADOW` 旧 L28445 → 新 L28660。 | 已核验 |
| <a id="script-306"></a>script-306 | `languages/french.po`（+3618/−38） | 资源文案。改译 3 项，同改 3 项，新增空译 691 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`SHARKBOINAMES.3` 旧 L365065 → 新 L367875。 | 已核验 |
| <a id="script-307"></a>script-307 | `languages/german.po`（+3619/−39） | 资源文案。改译 4 项，同改 3 项，新增空译 691 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`UI.MAINSCREEN.GAMESHARE_UNAVAILABLE_UGC_BODY` 旧 L433560 → 新 L437050。 | 已核验 |
| <a id="script-308"></a>script-308 | `languages/italian.po`（+3617/−37） | 资源文案。改译 2 项，同改 2 项，新增空译 690 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`SHARKBOINAMES.3` 旧 L365065 → 新 L367875。 | 已核验 |
| <a id="script-309"></a>script-309 | `languages/japanese.po`（+3620/−40） | 资源文案。改译 5 项，同改 2 项，新增空译 684 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`UI.MAINSCREEN.SWITCH2_UPGRADE` 旧 L434185 → 新 L437675。 | 已核验 |
| <a id="script-310"></a>script-310 | `languages/korean.po`（+3618/−38） | 资源文案。改译 3 项，同改 2 项，新增空译 686 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`UI.MAINSCREEN.GAMESHARE_UNAVAILABLE_BROWSE_BODY` 旧 L433530 → 新 L437020。 | 已核验 |
| <a id="script-311"></a>script-311 | `languages/polish.po`（+3620/−40） | 资源文案。改译 5 项，同改 3 项，新增空译 690 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`UI.MAINSCREEN.SWITCH2_UPGRADE` 旧 L434185 → 新 L437675。 | 已核验 |
| <a id="script-312"></a>script-312 | `languages/portuguese_br.po`（+3619/−39） | 资源文案。改译 4 项，同改 3 项，新增空译 691 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`UI.MAINSCREEN.GAMESHARE_UNAVAILABLE_INVITE_BODY` 旧 L433545 → 新 L437035。 | 已核验 |
| <a id="script-313"></a>script-313 | `languages/russian.po`（+3618/−38） | 资源文案。改译 3 项，同改 3 项，新增空译 691 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`SHARKBOINAMES.3` 旧 L365065 → 新 L367875。 | 已核验 |
| <a id="script-314"></a>script-314 | `languages/spanish.po`（+3617/−37） | 资源文案。改译 2 项，同改 2 项，新增空译 691 项。 | 建议调整依赖本语言旧译文或假设新增键全部有译文的断言。 | `NAMES.HERMITHOUSE_LAUNDRY_SOCKS` 旧 L343975 → 新 L346645，`SHARKBOINAMES.3` 旧 L365065 → 新 L367875。 | 已核验 |

洗衣袜的名称及放置条件见[隐士屋洗衣](../../reference/prefabs/hermithouse-laundry.md)与[隐士屋](../../reference/prefabs/hermithouse.md)。筛选和预览分支另见[商店与界面](detail-ui.md)。
