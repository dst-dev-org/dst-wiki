---
title: "火鸡、猪、座狼、浣猫与洞穴蠕虫神龛"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对五座年节神龛的活动建造科技、供品与制作配方，以及火鸡日出生成、座狼和洞穴蠕虫追猎的独立门槛。"
aliases: ["perdshrine", "perdshrine_placer", "pigshrine", "pigshrine_placer", "wargshrine", "wargshrine_placer", "yot_catcoonshrine", "yot_catcoonshrine_placer", "yots_snakeshrine", "yots_snakeshrine_placer", "火鸡神龛", "猪神龛", "座狼神龛", "浣猫神龛", "洞穴蠕虫神龛", "年节供奉", "神龛供品", "神龛追猎"]
tags: [prefab, building, event, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "gamelogic.lua", "constants.lua", "simutil.lua", "recipe.lua", "techtree.lua", "recipes.lua", "tuning.lua", "prefabutil.lua", "components/builder.lua", "components/prototyper.lua", "components/trader.lua", "components/leader.lua", "prefabs/perdshrine.lua", "prefabs/pigshrine.lua", "prefabs/wargshrine.lua", "prefabs/yot_catcoonshrine.lua", "prefabs/yots_snakeshrine.lua", "prefabs/berrybush.lua", "prefabs/torch.lua", "prefabs/forest.lua", "components/hunter.lua", "util/sourcemodifierlist.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 火鸡、猪、座狼、浣猫与洞穴蠕虫神龛

## 快速判断

- **职责与适用**。五座建筑分别开放火鸡年、猪年、座狼年、浣猫年和蛇年的供奉配方。正常建造先经过对应活动科技，落地触发 `onbuilt` 后变空龛，再交供品恢复原型台。配方材料统一为普通金块×4、木板×2。[建造配方](../../../raw/current/scripts/recipes.lua#L1460-L1469) [落地事件](../../../raw/current/scripts/components/builder.lua#L817-L825)
- **优先使用**。查能否建造与主活动／额外活动的关系，见[活动建造与供奉科技](#活动建造与供奉科技)；查火鸡生成与追猎替换，见[各族的消费者](#各族的消费者)。
- **重要副作用**。火鸡神龛的原型台可启动白天生成检查；座狼神龛与洞穴蠕虫神龛交入供品时登记世界追猎来源。追猎目标在地面世界结算，仍分别要求 `YOTV`／`YOTS` 活动生效。[火鸡监视](../../../raw/current/scripts/prefabs/perdshrine.lua#L94-L106) [来源监听](../../../raw/current/scripts/components/hunter.lua#L488-L517) [活动门槛](../../../raw/current/scripts/components/hunter.lua#L569-L575)
- **修改边界**。本体在 pristine 前组装网络、动画、碰撞和标签，供品、原型台、燃烧及锤拆在主模拟端接线；`_placer` 是非联网、非持久化预览。牛、胡萝卜鼠、龙蝇、发条骑士和兔人神龛见 [[reference/prefabs/year-shrines-contests|赛事与活动演出的年节神龛]]。[主端分界示例](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L208-L261) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L58)

## 注册与构造

以下本体文件列入常规 `PREFABFILES` 加载清单。每个文件返回一个字面 `Prefab` 及一个 `MakePlacer` 调用，预览由 `MakePlacer` 内的 `Prefab(name, fn)` 注册。简中名按各本体的 `STRINGS.NAMES` 键核对。[清单一](../../../raw/current/scripts/prefablist.lua#L901-L919) [清单二](../../../raw/current/scripts/prefablist.lua#L1408) [清单三](../../../raw/current/scripts/prefablist.lua#L1545-L1572) [常规加载](../../../raw/current/scripts/gamelogic.lua#L297-L301) [预览注册](../../../raw/current/scripts/prefabutil.lua#L64)

| 本体／预览注册 | 主端落地与预览外观 | 证据 |
|---|---|---|
| 火鸡神龛 `perdshrine`／`perdshrine_placer` | 本体 `fn` 先装原型台，`onbuilt` 改为空龛；预览在 `idle` 隐藏 `bush`。 | [构造](../../../raw/current/scripts/prefabs/perdshrine.lua#L226-L253) [落地](../../../raw/current/scripts/prefabs/perdshrine.lua#L162-L170) [注册](../../../raw/current/scripts/prefabs/perdshrine.lua#L266-L271) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349600-L349602) |
| 猪神龛 `pigshrine`／`pigshrine_placer` | `onbuilt` 清空供品并生成泥浆溅射；预览在 `idle` 隐藏 `meat`。 | [构造](../../../raw/current/scripts/prefabs/pigshrine.lua#L264-L295) [落地](../../../raw/current/scripts/prefabs/pigshrine.lua#L142-L152) [注册](../../../raw/current/scripts/prefabs/pigshrine.lua#L311-L316) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349725-L349727) |
| 座狼神龛 `wargshrine`／`wargshrine_placer` | `onbuilt` 清空重新开放交付；预览在 `idle` 隐藏 `swap_torch` 和 `fx`。 | [构造](../../../raw/current/scripts/prefabs/wargshrine.lua#L295-L331) [落地](../../../raw/current/scripts/prefabs/wargshrine.lua#L216-L224) [注册](../../../raw/current/scripts/prefabs/wargshrine.lua#L346-L352) [译名](../../../raw/current/scripts/languages/chinese_s.po#L354565-L354567) |
| 浣猫神龛 `yot_catcoonshrine`／`yot_catcoonshrine_placer` | `onbuilt` 清空供品；预览用专用 `placer` 动画。 | [构造](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L208-L243) [落地](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L128-L136) [注册](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L260-L261) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355980-L355982) |
| 洞穴蠕虫神龛 `yots_snakeshrine`／`yots_snakeshrine_placer` | `onbuilt` 清空供品，`timer` 在放置动画期间补两次音效；预览使用 `wormshrine` bank／build 的 `placer` 动画。 | [构造](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L231-L261) [落地](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L135-L145) [音效回调](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L200-L205) [注册](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L290-L291) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355970-L355972) |

### 活动建造与供奉科技

1. **建造**。世界主项 `specialevent` 与各独立额外项的设置和启动顺序见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]。下表每个活动键分别经过 `ApplySpecialEvent` 或 `ApplyExtraEvent` 时，把同名 `TECH` 的 `SCIENCE` 从 10 改为 0。`Recipe2` 所用 `TechTree.Create` 原位补齐并返回传入表，配方持有同一份科技表；普通建造由 `builder` 检查已知／可原型制作与建造点，已有配方解锁与自由建造也由 `KnowsRecipe` 处理，再生成产物并推 `onbuilt`。[活动键](../../../raw/current/scripts/constants.lua#L847-L856) [初始科技](../../../raw/current/scripts/constants.lua#L1313-L1322) [应用](../../../raw/current/scripts/simutil.lua#L624-L659) [配方科技引用](../../../raw/current/scripts/recipe.lua#L111-L117) [科技表构造](../../../raw/current/scripts/techtree.lua#L73-L79) [已有配方与自由建造](../../../raw/current/scripts/components/builder.lua#L841-L887) [建造检查](../../../raw/current/scripts/components/builder.lua#L1113-L1141) [生成](../../../raw/current/scripts/components/builder.lua#L720-L725)
2. **交供品**。落地后的空龛用 `trader` 的接收谓词筛供品。火鸡神龛采用 `trader` 默认的接受即删除，将树丛种类写成符号、存档字段与可返还掉落；其他四座保留交入的物品实体，作为子对象退场并在读档时用 `SpawnSaveRecord` 重建。[交易结算](../../../raw/current/scripts/components/trader.lua#L129-L153) [默认删除](../../../raw/current/scripts/components/trader.lua#L25-L31) [火鸡工厂](../../../raw/current/scripts/prefabs/perdshrine.lua#L109-L159) [座狼恢复](../../../raw/current/scripts/prefabs/wargshrine.lua#L248-L263) [猪恢复](../../../raw/current/scripts/prefabs/pigshrine.lua#L191-L206) [浣猫恢复](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L161-L176) [蠕虫恢复](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L175-L190)
3. **制作供奉配方**。玩家的 `builder` 选取主端的可用 `prototyper` 并复制其树；供奉制作通常用这棵树满足配方等级。本页五座与[[reference/prefabs/year-shrines-contests#活动建造与供奉科技|另一页的五座]]共用 `PROTOTYPER_DEFS.perdshrine` 这一份 UI 制作站定义。实际科技由各自的原型台提供，专属配方要求对应科技且 `nounlock=true`。火鸡神龛提供 `PERDOFFERING=3`，其余九座各提供 1，任一有效的原型台都能满足红灯笼、[[reference/prefabs/mini-boat-lantern|漂浮灯笼]]和红鞭炮等配方的 `TECH.PERDOFFERING_ONE` 要求。世界效果另外按下节判断。[选择与复制](../../../raw/current/scripts/components/builder.lua#L254-L305) [制作分支](../../../raw/current/scripts/components/builder.lua#L1041-L1088) [站点 UI 定义](../../../raw/current/scripts/recipes.lua#L44-L58) [通用科技](../../../raw/current/scripts/tuning.lua#L1330-L1377) [漂浮灯笼配方](../../../raw/current/scripts/recipes.lua#L1191) [通用配方](../../../raw/current/scripts/recipes.lua#L1189-L1194)

| 神龛 | 世界设置键／建造科技 | 交付谓词 | 恢复后提供的专属科技和配方消费者 |
|---|---|---|---|
| 火鸡 | `year_of_the_gobbler`／`TECH.YOTG` | `dug_berrybush`、`dug_berrybush2`、`dug_berrybush_juicy`。[接收](../../../raw/current/scripts/prefabs/perdshrine.lua#L132-L140) | `PERDSHRINE` 给 `PERDOFFERING=3`，幸运扇 `perdfan` 需要第 3 级；见 [[reference/prefabs/cooling-fans|羽毛扇与幸运扇]]。[挂载](../../../raw/current/scripts/prefabs/perdshrine.lua#L94-L106) [配方](../../../raw/current/scripts/recipes.lua#L1179) |
| 猪 | `year_of_the_pig`／`TECH.YOTP` | `meat`、`meat_dried`、`cookedmeat`。[接收](../../../raw/current/scripts/prefabs/pigshrine.lua#L93-L108) | `PIGSHRINE` 给 `PIGOFFERING=3`，三种 [[reference/prefabs/yotp-food|猪年食物]] `yotp_food1`～`yotp_food3` 消费该科技。[挂载](../../../raw/current/scripts/prefabs/pigshrine.lua#L35-L43) [配方](../../../raw/current/scripts/recipes.lua#L1185-L1187) |
| 座狼 | `year_of_the_varg`／`TECH.YOTV` | `torch`。[接收](../../../raw/current/scripts/prefabs/wargshrine.lua#L165-L171) | `WARGSHRINE` 给 `WARGOFFERING=3`，`houndwhistle`、`chesspiece_clayhound_sketch`、`chesspiece_claywarg_sketch` 消费该科技。[挂载](../../../raw/current/scripts/prefabs/wargshrine.lua#L96-L104) [配方](../../../raw/current/scripts/recipes.lua#L1181-L1183) |
| 浣猫 | `year_of_the_catcoon`／`TECH.YOT_CATCOON` | `birdfeather` 标签。动画符号按羽毛 prefab 查 `YOT_CATCOON_SHRINE_SYMBOLS`，无专项时用 `DEFAULT`。[接收与符号](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L61-L87) [符号表](../../../raw/current/scripts/tuning.lua#L5267-L5273) | `CATCOONSHRINE` 给 `CATCOONOFFERING=3`，消费者包括 [[reference/prefabs/kitcoon-den|小浣猫托儿所与玩具]]套装、[[reference/prefabs/kitcoon-nametag|小浣猫项圈]]及 `ticoon_builder`；后者要求制作者没有 `leader`，或其带 `ticoon` 标签的跟随者计数为 0。[挂载](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L27-L35) [配方](../../../raw/current/scripts/recipes.lua#L1149-L1156) [标签计数](../../../raw/current/scripts/components/leader.lua#L69-L86) |
| 洞穴蠕虫 | `year_of_the_snake`／`TECH.YOTS` | `monstermeat`。[接收](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L72-L78) | `WORMSHRINE` 给 `WORMOFFERING=3`，`chesspiece_yots_sketch` 需要该科技；蛇年 [[reference/prefabs/lantern-posts|喜庆灯笼柱]]套装用共通 `PERDOFFERING_ONE`。[挂载](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L16-L24) [配方](../../../raw/current/scripts/recipes.lua#L1107-L1108) |

## 关联机制导航

### 各族的消费者

| 对象 | 接线、触发与结果 | 入口 |
|---|---|---|
| `perdshrine` → 浆果丛 | 创建原型台时若 `YOTG` 已生效，监听 `startday` 并延迟 3～5 秒。执行时仍须是白天、有原型台、未烧毁／燃烧／阴燃、16 距离内没有可见火鸡。它在 8 距离内筛候选浆果丛，向其中随机一丛推 `spawnperd`，浆果丛回调生成火鸡。 | [[reference/prefabs/perd|火鸡]] · [安装监视](../../../raw/current/scripts/prefabs/perdshrine.lua#L94-L106) [选丛与派发](../../../raw/current/scripts/prefabs/perdshrine.lua#L43-L69) [可见筛选](../../../raw/current/scripts/simutil.lua#L31-L42) [浆果丛接线](../../../raw/current/scripts/prefabs/berrybush.lua#L326-L328) [生成](../../../raw/current/scripts/prefabs/berrybush.lua#L75-L93) |
| `wargshrine` → `hunter` | 安放火把发 `wargshrineactivated`，点燃火把并将其耗燃料倍率设为 0.2；火把被取回时熄灭且倍率恢复为 1，`MakeEmpty` 也撤销原有火把的来源。`hunter` 须还确认 `YOTV`，结算时选 `claywarg`。 | [启用与点燃](../../../raw/current/scripts/prefabs/wargshrine.lua#L126-L163) [取回](../../../raw/current/scripts/prefabs/wargshrine.lua#L107-L124) [清空](../../../raw/current/scripts/prefabs/wargshrine.lua#L173-L200) [倍率](../../../raw/current/scripts/tuning.lua#L1725) [火把倍率接口](../../../raw/current/scripts/prefabs/torch.lua#L270-L277) [猎物选择](../../../raw/current/scripts/components/hunter.lua#L368-L378) |
| `yots_snakeshrine` → `hunter` | 收怪物肉发 `ms_snakeshrineactivated`，`DropOffering` 发撤销。`hunter` 须还确认 `YOTS`，结算时选 `yots_worm_lantern_spawner`。地面世界安装 `hunter`；两种来源的活动都有效时，结算分支各以一半概率选择，优先于普通猎物分支。 | [供品与事件](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L27-L74) [世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L654-L663) [接收与记录](../../../raw/current/scripts/components/hunter.lua#L488-L517) [活动条件](../../../raw/current/scripts/components/hunter.lua#L569-L575) [选择与生成](../../../raw/current/scripts/components/hunter.lua#L368-L438) |
| 猪与浣猫的供奉原型台 | 猪神龛监听肉品 `perished`，清空后抛出 `spoiled_food`。浣猫神龛监听羽毛 `onremove` 清空，锤击／拆解可用 `DropOffering` 释放羽毛。配方科技消费者见上表。 | [猪供品监听](../../../raw/current/scripts/prefabs/pigshrine.lua#L61-L90) [腐烂](../../../raw/current/scripts/prefabs/pigshrine.lua#L182-L189) [浣猫取回与挂载](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L38-L78) [浣猫拆解](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L245-L253) |
| 原型台、交易与建筑组件 | `prototyper`／`trader` 按供奉状态互换；`inspectable` 状态由烧焦标签或交易组件给出。构造同时接入锤击 `workable`、`lootdropper`、`burnable`、`propagator`、`hauntable`，座狼另外用 `net_event` 通知远端创建本地火把消散动画。 | [[reference/components/prototyper|prototyper]] · [[reference/components/trader|trader]] · [子组件示例](../../../raw/current/scripts/prefabs/pigshrine.lua#L274-L306) [消散收发](../../../raw/current/scripts/prefabs/wargshrine.lua#L48-L77) [远端接线](../../../raw/current/scripts/prefabs/wargshrine.lua#L295-L308) |

## 常见陷阱与限制

- **实例初始状态与落地状态**。这些 `fn` 先调用 `MakePrototyper`。按配方落地后，`onbuilt` 才清空原型台并开放交供品；直接生成实例时，原型台的初始化仍会执行。追猎来源由供品回调登记，单有原型台或 `prototyper` 标签达不到这个条件。[配方落地](../../../raw/current/scripts/components/builder.lua#L817-L825) [座狼构造](../../../raw/current/scripts/prefabs/wargshrine.lua#L310-L333) [座狼登记](../../../raw/current/scripts/prefabs/wargshrine.lua#L126-L138) [蠕虫构造](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L242-L254) [蠕虫登记](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L45-L69)
- **洞穴蠕虫来源的清理边界**。`MakeEmpty` 和烧毁回调会删除供品，发撤销事件的路径是 `DropOffering`。`hunter` 按神龛实体记录来源，修饰器在神龛自身 `onremove` 时清理；清空或焦壳留下的路径不能仅凭供品已消失判断追猎来源已清除。[撤销](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L27-L43) [清空、烧毁及点燃](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L80-L125) [焦壳流程](../../../raw/current/scripts/standardcomponents.lua#L52-L81) [监听](../../../raw/current/scripts/components/hunter.lua#L496-L517) [实体移除清理](../../../raw/current/scripts/util/sourcemodifierlist.lua#L64-L92)

## 验证记录

- 源码审阅：2026-11-28，Steam build `26797476`，核对五座本体／预览、同版简中名、活动科技与供品、供奉配方、火鸡日出及追猎消费者。
- 未覆盖：具体活动奖励物品内部完整流程、各火把皮肤特效资源、模组直接造物的网络实测。
- 游戏运行：未运行；未实测活动组合读档、追猎来源撤销或火把耗尽场景。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施]]。
