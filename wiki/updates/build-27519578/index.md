---
title: "源码更新影响说明（27075228 → 27519578）"
dst_build: "steam-buildid:27519578"
updated: "2026-12-20"
---

# 源码更新影响说明（27075228 → 27519578）

| 快照 | 实际路径 | 核对的 BUILD |
|---|---|---|
| 旧版 | `raw/archive/build-27075228/scripts` | [27075228](../../../raw/archive/build-27075228/BUILD.txt) |
| 新版 | `raw/current/scripts` | [27519578](../../../raw/current/BUILD.txt) |

[全量文件清单](changed-files.txt)共 **348 改、23 增、1 删**，372 个变动文件全部有归属（336 个 Lua 改、12 个本地化文件改；新增、删除均为 Lua）。9 份明细共 **975 条编号条目**（必须适配 199、建议调整 644、所检用法兼容 132），全部「已核验」静态条目；文件覆盖完成不等于所有接入都已语义审校。全库逐页处理清单见 [page-review.tsv](page-review.tsv)（2,386 行：批次、本轮前版本、送验版本、处理与 R2 复核标记）。

## 本轮主题

- **作祟 helper 全量收缩。** `MakeHauntable*` 系列只读 `inst`，旧的概率／速度／冷却／作祟值尾参被静默忽略；`Launch`／`LaunchAndSmash`／`LaunchAndIgnite` 共用只抛飞的 `OnHauntLaunch`，`Work`／`WorkAndIgnite`／`Ignite` 等注册返回 `false` 的 `_hauntempty`；`ChangePrefab` 去掉输入保护与 `nofx`。[script-70](detail-scripts.md#script-70)、[71](detail-scripts.md#script-71)、[73](detail-scripts.md#script-73)、[79](detail-scripts.md#script-79)、[83](detail-scripts.md#script-83)、[89](detail-scripts.md#script-89)
- **腐烂计算拆成倍率函数。** `CalcModifier_Internal` / `CalcModifier` / `Update` 三分；持有者 `preserver` 加吸热 heater 也算冷藏，装备槽热源参与冷藏判定；酸雨附加扣减移入 `Update` 且只对无持有者生效。[component-37](detail-components.md#component-37)、[38](detail-components.md#component-38)、[39](detail-components.md#component-39)、[40](detail-components.md#component-40)、[41](detail-components.md#component-41)、[42](detail-components.md#component-42)
- **水面漂浮与对象池。** `floater` 改用 `EntityPool` 复用与回收、改 `ShouldShowEffect` 为地图查询、去掉 `should_parent_effect`；`boattrail`、`util/pool` 与调试命令的池过滤相应变化。[component-43](detail-components.md#component-43)、[47](detail-components.md#component-47)、[48](detail-components.md#component-48)、[script-105](detail-scripts.md#script-105)、[script-106](detail-scripts.md#script-106)、[script-110](detail-scripts.md#script-110)
- **全动作阻断成为独立栈。** `PushBlockAllActionsFilter` 与 `blockallactions` 布尔事件；阻断时物品栏、容器、玩家控制器、界面动作候选都新增门槛。[component-10](detail-components.md#component-10)、[11](detail-components.md#component-11)、[12](detail-components.md#component-12)、[15](detail-components.md#component-15)、[17](detail-components.md#component-17)、[20](detail-components.md#component-20)
- **三种漩涡地图卷轴。** 新增 `mapscroll_sharkboi`、`mapscroll_crabking`、`mapscroll_pirate`，需经 `MakeWhirlpoolScroll` 转换后用 `mapspotrevealer` 揭示启用的 `oceanwhirlbigportal`；另有帝王蟹死亡、女王发图等来源。[prefab-217](detail-prefabs-b.md#prefab-217)、[218](detail-prefabs-b.md#prefab-218)、[219](detail-prefabs-b.md#prefab-219)、[stategraph-66](detail-stategraphs.md#stategraph-66)、[stategraph-90](detail-stategraphs.md#stategraph-90)、[script-18](detail-scripts.md#script-18)
- **冬季盛宴 2026 与滑冰。** 新增 `iceskater` 组件、`wintersfeastbug` 系列、`wintersfeastcandle`、`wintersfeaststocking` 等 23 个 Lua 文件；配套新配方、新食物、语音与皮肤数据。[prefab-401](detail-prefabs-winter.md#prefab-401) 至 [490](detail-prefabs-winter.md#prefab-490)、[script-6](detail-scripts.md#script-6)、[script-8](detail-scripts.md#script-8)、[stategraph-10](detail-stategraphs.md#stategraph-10)
- **战斗与玩家控制。** `combat` 不再挂接 knockback 的受击重置、`ShareTarget` 回调第三参为分享目标、`BattleCry` 重设冷却；`playercontroller` 新增滑行预测、手柄目标清空与阻断期若干返回。[component-1](detail-components.md#component-1)、[2](detail-components.md#component-2)、[3](detail-components.md#component-3)、[component-23](detail-components.md#component-23)、[component-24](detail-components.md#component-24)
- **本地化键集变化。** `strings.pot` 89,410 → 90,126 键（新增 722、删除 6），共有键中 9 个英文原文有改；简中改译 22、同改 5、新增空译 10。[script-301](detail-languages.md#script-301)、[script-304](detail-languages.md#script-304)

## 适配检查清单

| 接入条件 | 判断与动作 |
|---|---|
| 以旧参数调用 `MakeHauntable*`，或依赖旧概率、速度、冷却、作祟值 | **必须适配**。新实现只读 `inst`，多余参数不报错但被忽略；自定义值在注册后显式设置。[script-70](detail-scripts.md#script-70) 至 [89](detail-scripts.md#script-89) |
| 依赖 `LaunchAndSmash` 会砸碎、`LaunchAndIgnite` 会点燃、`Work` 会推进工作 | **必须适配**。`Launch*` 都只调 `OnHauntLaunch`，`Work`／`Ignite` 等为返回 `false` 的 `_hauntempty`。[script-73](detail-scripts.md#script-73)、[script-77](detail-scripts.md#script-77)、[script-79](detail-scripts.md#script-79)、[script-83](detail-scripts.md#script-83) |
| 按旧回调返回值或 `haunted` 事件判断作祟是否成功 | **建议调整**。只有回调返回真才推目标 `haunted` 事件；`LaunchAndIgnite` 新回调返回真（旧为假），动作层返回值另有语义。[script-73](detail-scripts.md#script-73) |
| 给 `MakeHauntableChangePrefab` 传 `nil`／空表，或依赖旧 `chance`、`haunt_value`、`nofx` | **必须适配**。新入口不做空值保护、不读这些尾参，命中时固定半概率且不转发 `nofx`。[script-83](detail-scripts.md#script-83) |
| 包装 `perishable:CalcModifier` 或假定一次调用即所有扣减 | **建议调整**。查询与周期更新都经 `CalcModifier_Internal`，`Update` 另有酸雨附加量；持有者吸热 heater 与装备槽热源都参与冷藏判定。[component-37](detail-components.md#component-37)、[38](detail-components.md#component-38)、[39](detail-components.md#component-39) |
| 依赖 `floater` 特效的父子关系、直接 `SpawnPrefab` 初始化或旧销毁回调顺序 | **必须适配**。改为 `EntityPool` 获取／回收，`should_parent_effect` 已删，`OnRemoveEntity` 清理；`ShouldShowEffect` 改用 `Map:IsOceanAtPoint`。[component-43](detail-components.md#component-43) 至 [48](detail-components.md#component-48) |
| 用普通 `PopActionFilter` 或自建标志模拟全动作阻断 | **建议调整**。改用 `PushBlockAllActionsFilter(source, reason)` / `IsBlockingAllActions()`，按来源与原因配对释放，监听布尔 `blockallactions` 事件。[component-10](detail-components.md#component-10)、[11](detail-components.md#component-11) |
| 假定阻断期还能用物品栏／容器的取物、装卸、丢弃、法术书入口 | **必须适配**。主模拟物品栏与容器入口新增可见性／阻断检查，`playercontroller` 的攻击、AOE、检视等入口也早退。[component-12](detail-components.md#component-12)、[15](detail-components.md#component-15)、[17](detail-components.md#component-17)、[18](detail-components.md#component-18) |
| 只按 `mapscroll` 标签判断卷轴仍有 `maprecorder` 或直接用 `OnBuiltFn` | **必须适配**。新变体在 `MakeWhirlpoolScroll` 后才移除录图组件并安装 `mapspotrevealer`；读档看 `whirlpoolscroll` 标记。[prefab-217](detail-prefabs-b.md#prefab-217)、[218](detail-prefabs-b.md#prefab-218)、[219](detail-prefabs-b.md#prefab-219) |
| 依赖 `combat` 自动重置受击计时、或 `ShareTarget` 回调只收两参 | **必须适配**。`combat` 不再挂 `CommonHandlers.ResetHitRecoveryDelay`，`fn(候选者, 分享者, target)` 第三参为分享目标。[component-1](detail-components.md#component-1)、[2](detail-components.md#component-2) |
| 按旧 `playercontroller` / SG 判断手柄锁定、空挥、滑行预测、扫帚防滑 | **建议调整**。以状态标签 `noslip`、`predict_drift` 与新增阻断条件为准，不能只看组件或旧字段。[component-23](detail-components.md#component-23)、[24](detail-components.md#component-24)、[stategraph-10](detail-stategraphs.md#stategraph-10) |
| 硬编码旧配方序号、旧 `swort` 制作链或旧本地化键 | **必须适配**。配方表插入多项后序号位移，按配方名取 ID；`STRINGS.ACTIONS.UNWRAP` 单键拆为 `GENERIC`／`STOCKING`，`RUMMAGE` 增 `STOPDECORATE`。[script-19](detail-scripts.md#script-19)、[script-302](detail-languages.md#script-302) |
| 直接加载已删的 `screens/redux/itemboxpreviewer.lua` 或包装旧预览类 | **必须适配**。新版商店列表把非空商品点击交给 `PurchaseWidget`，由 `PurchasePackPopup` 展示详情。[ui-1](detail-ui.md#ui-1) |
| 按旧代码调用 `playeractionpicker`、库存、容器等阻断相关入口 | **建议调整**。逐项按明细的「影响接入／条件」判断，不把文件级变化当作整页重写依据。 |

## 分类导航

| 明细 | 条目 | 文件 | 建议检索词 |
|---|---:|---|---|
| [组件改动](detail-components.md) | 120 | 57 | `combat`、`health`、`perishable`、`playeractionpicker`、`floater` |
| [根脚本、工具与情景](detail-scripts.md) | 185 | 32 | `standardcomponents`、`actions`、`recipes`、`TUNING`、`util/pool` |
| [状态图与 AI](detail-stategraphs.md) | 133 | 43 | `SGwilson`、`SGsharkboi`、`SGmonkeyqueen`、`blockallactions` |
| [通用特效、物品与生物宿主](detail-prefabs-a.md) | 115 | 72 | `prefabs/abigail.lua`–`lureplant.lua`、`MakeHauntable` |
| [玩家、地图、海洋生物与世界物件](detail-prefabs-b.md) | 106 | 67 | `mapscroll`、`boat`、`oceanfish`、`postinit` |
| [冬季盛宴、滑冰与大霜鲨](detail-prefabs-winter.md) | 90 | 21 | `wintersfeast`、`iceskater`、`sharkboi` |
| [皮肤、发布数据与台词](detail-skins-speech.md) | 99 | 35 | `skin`、`speech_`、`strings` |
| [地图、商城与客户端控件](detail-ui.md) | 113 | 33 | `purchasewidget`、`purchasepackpopup`、`spinner` |
| [本地化与文案键](detail-languages.md) | 14 | 12 | `msgctxt`、`strings.pot`、`chinese_s.po` |

## 资源、新增与删除

- **资源。** 12 份本地化文件逐键比较 `msgctxt`／`msgid`／`msgstr`（[本地化与文案键](detail-languages.md)）；皮肤和语音数据的键集合与文案见[皮肤、发布数据与台词](detail-skins-speech.md)。未逐句审译，也未验证平台渲染。
- **新增 23 个 Lua。** `brains/wintersfeastbugbrain.lua`、`components/iceskater.lua`、`prefabs/armor_wintersfeastbug.lua`、`prefabs/iceskater_fx.lua`、`prefabs/lantern_dessert_fx.lua`、`prefabs/nightsword_dessert_fx.lua`、`prefabs/sharkboi_arena_shadow.lua`、`prefabs/sharkboi_arena_shadow_data.lua`、`prefabs/singingshell_wintersfeastbug.lua`、`prefabs/wintersfeastbug.lua`、`prefabs/wintersfeastbug_bugbell.lua`、`prefabs/wintersfeastbug_ornament.lua`、`prefabs/wintersfeastbug_shell.lua`、`prefabs/wintersfeastcandle.lua`、`prefabs/wintersfeaststocking.lua`、`screens/redux/purchaseboltspopup.lua`、`screens/redux/purchasepackpopup.lua`、`screens/redux/spinneroptionspopup.lua`、`stategraphs/SGwintersfeastbug.lua`、`util/pool.lua`、`util/tickrate.lua`、`widgets/redux/characterdetailswidget.lua`、`widgets/redux/purchasewidget.lua`。均已在明细中覆盖，尚待按内容决定是否另建独立知识页；不自动建页。
- **删除 1 个 Lua。** `screens/redux/itemboxpreviewer.lua`（-191 行）。旧商店非货币包的内容按钮把展示列表交给该模块；新版改走 `PurchaseWidget` → `PurchasePackPopup`，依赖旧模块的直接加载须移除或按版本分支。[ui-1](detail-ui.md#ui-1)

## 审校范围

9 份明细覆盖 372/372 个变动文件（Lua 336 改 + 12 本地化；23 增、1 删），无漏项。首轮外检后的 R2 修订补齐了引用跨度、行为漏判、剩余迁移与索引。逐页迁移与沿用依据见 [Wiki 沿用记录](#wiki-沿用记录)。静态核验不覆盖账号发货、平台服务、联机预测或实机显示，未运行游戏。

## Wiki 沿用记录

### body259 正文修订（2026-12-20，259 篇）

40 篇主要机制、98 篇作祟说明、121 篇局部说明的正文改写，逐页见[逐页处理清单](page-review.tsv)（body259 批次）。改动前逐页复核 5,395 条登记来源；页内严格检查 20,081 处源码链接 0 错误、0 警告（另有 89 处非支持类型）；页面与导航校验 0 error，4 个改动 Lua 片段语法通过。67 页共增补 108 条来源。全部为静态核验，未运行游戏；26335394 缺档的 30 页沿用既有已核报告与后续档案，未宣称重新取得旧档。

### ALL 机械引用迁移（2026-12-20，1,565 篇）

范围：实际处理的 1,565 篇机械迁移页（`只迁行号`，见[逐页处理清单](page-review.tsv) 的 ALL 批次；1,502 篇仅锚点/显示标签、33 篇锚点+文中位置、30 篇仅文中位置）。以迁前快照（本轮开启时的 `git HEAD`）为旧页、`raw/archive/build-27075228/scripts` → `raw/current/scripts` 为旧新源码，逐页配对引用。共查 80,680 个来源锚点，实改 15,419 个；查 135 处文中源码位置，实改 135 处；只在旧新 `changed-files` 命中且目标行/区间改变时应用（跳过 1,771 处历史畸形/显示标签等既有问题，承 376 处原缺括号链接）。sources 未增删。

共享依据：各 `detail-*.md` 的行为条目、`changed-files.txt` 与本轮逐页回执。筛查覆盖页内未决项、源码引用严格检查（改前 59 error／6,403 warning → 改后 0 error／0 warning，78,613 处有效引用）与页面格式/大小（1,565/1,565 通过，0 issue）。190 篇因旧锁未改，留待本轮 R2 迁移。

未覆盖：未运行游戏，未做动态/实机验证；未做索引/导航专项（本批未改索引、别名或导航）；190 篇因旧锁跳过（其中 4 篇跨文件迁移）。原标早于 27075228 的页只沿用既有追溯记录，未补 26335394 缺档。


### R2 引用跨度与行为漏判复核（2026-12-20）

以迁前快照（本轮开启时的 `git HEAD`）对当前正式页重新配对引用，按「新区间较旧 ≥25 行或 ≥2.5 倍」筛得 178 行 / 117 页候选（`standardcomponents.lua` 104、`components/perishable.lua` 33、`SGmonkeyqueen.lua` 7 等）。逐句回源，全部改用能支撑该句的最小完整区间；需要两段逻辑时并列 helper 入口与共享回调两个链接。

- **R2-ANCHOR-STD**：74 页 / 109 行候选已处置（110 个链接点）；同块同族大跨度 19 个、`hound.md` 恐慌 helper 拆链；正文修订 2 页（`atrium-ritual-organs.md` 的“整段注释”旧说、`mermwatchtower.md` 的“工作动作已注释”旧说）。
- **R2-ANCHOR-REST**：43 页 / 69 行候选已处置并拆成 110 条精确链接；正文修订 2 页（`spells-and-skill-wheel.md` 的 `TryAOECharging` 先查 `IsBlockingAllActions()`；`miniflare.md` 刷新点判定补 `TUNING.BUZZARDSPAWNER_ENABLED` 门控）；校正 3 行重复 label 的配对错位。
- **R2-ANCHOR-144**：144 篇预检稿合入后复扫得 91 行 / 51 页候选；47 页改写为 120 条精确链接，16 个完整表/整块按原文需要保留并逐项注明理由。
- **R2-SEMAUDIT**：1565 篇 ALL 迁移页中引用与本次 Lua diff hunk 相交的 356 页，除上述跨度候选外分两组 320 页逐页回源（583 个命中锚点 / 203 个区间）。沿用 306 页、修订正文 14 页：`fumarole-trap`（陷阱基础火伤 10→25）、`flotationcushion`（水花声帧）、`cave-retrofit-teleporters`（调试池过滤）、`erasablepaper`、`maprecorder`、`cartographydesk`（三款漩涡卷轴共用构造），`glommerwings`、`reviver`、`halloween-ornaments`、`hermithotspring`、`mighty_gym`、`sentryward`、`rainometer`、`wobster`。另对残留的“作祟工作”旧话术回源 14 页，13 页改为「`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，不推进工作」（`ocean-trawler` 原已正确未改）。

- **R2 残留作祟表述扫尾**：对全库 MakeHauntable* 与「作祟」表述再筛，修 6 页：boat-rotator.md（Gemini 反例，第 42 行旧「接入工作互动」→ 只注册空回调、不推进工作）、chestupgrade-stacksize.md（2 处「弹开+砸毁」）、palmcone_scale.md、shadowhearts.md、mushroom_farm.md、wintersfeast-foods.md。

### R2 迁移与沿用（2026-12-20）

- **R2-MOVE（190 篇）**：186 篇只迁行号（2,286 处锚点替换，其余 X/B 候选人工收窄 38 处、拆链 12 处，另同步 14 篇 48 处正文纯文本行号）；4 篇换引用文件（采用 M6/M7 已签预检稿，`sources` 共增 10 项）。全部通过页面与严格链接校验。
- **R2-BODY（144 篇）**：本轮早期预检稿正式合入；`sources` 新增 280 条、删 1 条（净增 279；`account-items.md` 去掉已删除的 `screens/redux/itemboxpreviewer.lua`），全部锚点、索引与验证按本版更新。
- **R2-CARRY（228 篇）**：108 篇来源字节有变的页经回源核实可沿用了，更新 `dst_build` 27519578、`updated` 2026-12-20 并链接本节；120 篇来源未变的页保持原版本、日期与基线（495 项来源原件 sha 相同）。
- **R2-P2-5（15 篇）**：`archivemanager`、`canopyshadows`、`charliecutscene`、`ghostbabysitter`、`golfable`、`grottowaterfallsoundcontroller`、`hideandseekhider`、`hudindicatablemanager`、`migrationmanager`、`moonaltarlinktarget`、`moonstorms`、`playerhearing`、`uianim`、`worldcharacterselectlobby`、`worldtemperature` 的 sources 未变，本轮只更新了未列入 sources 的外部文件行号，按规则回退 `dst_build` 至 26335394，不加验证说明。
- **范围合计**：全库 2,386 篇有来源知识页，已改动 2,266 篇（259 正文修订 + 1,565 ALL 锚点迁移 + 144 预检稿合入 + 186 行号迁移 + 4 跨文件迁移 + 108 有变来源沿用）；120 篇来源未变页经核验保持原样。

