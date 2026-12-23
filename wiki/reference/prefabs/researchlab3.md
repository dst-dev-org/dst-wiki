---
title: "灵子分解器与暗影操控器（researchlab4、researchlab3）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "灵子分解器提供魔法 2，暗影操控器提供魔法 3。灵子分解器收到原型机激活时，延时按制作方的标签和运气尝试在机器处生成兔子。"
aliases: ["researchlab3", "researchlab4", "researchlab3_placer", "researchlab4_placer", "暗影操控器", "灵子分解器", "魔法二", "魔法三", "魔法原型站", "灵子分解器生成兔子", "researchlab3_adventure", "researchlab3_ancient", "researchlab3_crystal", "researchlab3_monster", "researchlab3_nature", "researchlab4_catcoon_costume", "researchlab4_catcoon_costumep", "researchlab4_chef", "researchlab4_chester_costume", "researchlab4_chester_costumep", "researchlab4_derby", "researchlab4_festive_bell_red_firehound", "researchlab4_fish", "researchlab4_glommer_costume", "researchlab4_glommer_costumep", "researchlab4_hutch_costume", "researchlab4_hutch_costumep", "researchlab4_merchant", "researchlab4_minigolf_green", "researchlab4_minigolf_purple", "researchlab4_minigolf_red", "researchlab4_tophat_circus", "researchlab4_tophat_harlequin", "researchlab4_tophat_spiked", "researchlab4_tophat_wizard", "researchlab4_western", "researchlab4_witch_pyre"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/magicprototyper.lua", "tuning.lua", "techtree.lua", "constants.lua", "recipes.lua", "prefabutil.lua", "components/builder.lua", "components/prototyper.lua", "componentutil.lua", "widgets/widgetutil.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabskins.lua", "skins_defs_data.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 灵子分解器与暗影操控器（researchlab4、researchlab3）

## 快速判断

- 灵子分解器 `researchlab4` 提供魔法 2，暗影操控器 `researchlab3` 提供魔法 3。两个历史注册尾号对应工厂标记，用科技树判断能做的配方。建造灵子分解器需要科学 1，建造暗影操控器需要魔法 2。[装配](../../../raw/current/scripts/prefabs/magicprototyper.lua#L218-L222)、[科技树](../../../raw/current/scripts/tuning.lua#L1282-L1288)、[配方](../../../raw/current/scripts/recipes.lua#L387-L388)
- 灵子分解器的兔子由原型机激活回调另排 1.5 秒任务。`magician` 制作方的配置基础概率是 25%，其他制作方是 10%，实际以运气判定为准。[工厂参数](../../../raw/current/scripts/prefabs/magicprototyper.lua#L219-L220)、[延时任务](../../../raw/current/scripts/prefabs/magicprototyper.lua#L110-L122)、[概率入口](../../../raw/current/scripts/prefabs/magicprototyper.lua#L25-L29)、[配置](../../../raw/current/scripts/tuning.lua#L9409-L9410)

## 注册与构造

| 注册名 | 简中、工厂与配方 | 给玩家的科技 |
|---|---|---|
| `researchlab4` | 灵子分解器。`createmachine(4, …)` 传 `PRESTIHATITATOR` 与 `spawnrabbits`。配方兔子 4、木板 4、高礼帽 1，科学 1。[工厂](../../../raw/current/scripts/prefabs/magicprototyper.lua#L219-L220)、[配方](../../../raw/current/scripts/recipes.lua#L387) | 魔法 2，科学维度默认零。[科技](../../../raw/current/scripts/tuning.lua#L1282-L1284)、[默认维度](../../../raw/current/scripts/techtree.lua#L73-L78) |
| `researchlab3` | 暗影操控器。`createmachine(3, …)` 传 `SHADOWMANIPULATOR`，开启合并过渡动画。配方活木 3、紫宝石 1、噩梦燃料 7，魔法 2。[工厂](../../../raw/current/scripts/prefabs/magicprototyper.lua#L218-L220)、[配方](../../../raw/current/scripts/recipes.lua#L388) | 魔法 3，科学维度默认零。[科技](../../../raw/current/scripts/tuning.lua#L1286-L1288)、[默认维度](../../../raw/current/scripts/techtree.lua#L73-L78) |
| `researchlab4_placer`、`researchlab3_placer` | 各由对应建筑配方使用。本地、非持久化的 `idle` 预览。[注册](../../../raw/current/scripts/prefabs/magicprototyper.lua#L221-L222)、[工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) | 科技由主模拟建筑上的原型机组件提供。 |

简中实显取 `STRINGS.NAMES.RESEARCHLAB4`、`STRINGS.NAMES.RESEARCHLAB3`。两台先建网络实体、障碍物、地图标记和 `structure`、`level3`／`level4`、`prototyper` 标签，主模拟再将 `trees` 与宿主启停及激活回调接入 `prototyper`。[名字](../../../raw/current/scripts/languages/chinese_s.po#L351395-L351402)、[主客端分界](../../../raw/current/scripts/prefabs/magicprototyper.lua#L149-L192)

### 暗影操控器与灵子分解器皮肤

下列注册的 `base_prefab`、`PREFAB_SKINS` 与 `STRINGS.SKIN_NAMES.<注册名>` 均核验于 Steam buildid 26797476。

| 宿主 | 注册与简中名 | `rarity` 配置 |
|---|---|---|
| 暗影操控器 `researchlab3` | `researchlab3_adventure` 暗黑护符、`researchlab3_ancient` 远古印记、`researchlab3_crystal` 附魔水晶、`researchlab3_monster` 恐怖怪兽、`researchlab3_nature` 回收的遗物。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10515-L10566)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1623-L1630)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L410250-L410272) | `Elegant`（暗黑护符、远古印记、回收的遗物）和 `Loyal`（附魔水晶、恐怖怪兽） |
| 灵子分解器 `researchlab4` | `researchlab4_catcoon_costume`、`researchlab4_catcoon_costumep` 同为猫礼帽，`researchlab4_chester_costume`、`researchlab4_chester_costumep` 同为切斯特礼帽，`researchlab4_glommer_costume`、`researchlab4_glommer_costumep` 同为格罗姆礼帽，`researchlab4_hutch_costume`、`researchlab4_hutch_costumep` 同为哈奇礼帽。四个 `costumep` 注册的 `build_name_override` 和 init 都使用各自的 `costume` build。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10568-L10695)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L410275-L410332) | 四个 `costume` 均为 `HeirloomElegant`，对应 `costumep` 均为 `Elegant`，并配置 `rarity_modifier = "Woven"`。 |
| 灵子分解器 `researchlab4` | `researchlab4_chef` 主厨研发台、`researchlab4_derby` 圆顶礼帽、`researchlab4_festive_bell_red_firehound` 叮当响礼帽、`researchlab4_fish` 盛名鱼站、`researchlab4_merchant` 旅商分解器、`researchlab4_minigolf_green` 蛋形球童帽分解器、`researchlab4_minigolf_purple` 蝴蝶结球童帽分解器、`researchlab4_minigolf_red` 旗帜球童帽分解器。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10590-L10739)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L410285-L410352) | `Elegant`（主厨研发台、圆顶礼帽）、`Event`（叮当响礼帽）、`Loyal`（盛名鱼站）、`Distinguished`（旅商分解器、三款球童帽分解器） |
| 灵子分解器 `researchlab4` | `researchlab4_tophat_circus` 魔法驯兽师帽、`researchlab4_tophat_harlequin` 愚人灵子分解器、`researchlab4_tophat_spiked` 炫技暗影站、`researchlab4_tophat_wizard` 巫师站、`researchlab4_western` 狂野科研站、`researchlab4_witch_pyre` 魔法女巫帽。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10741-L10803)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L410355-L410382) | `Loyal`（魔法驯兽师帽），其余五款为 `Elegant`。 |

暗影操控器五款都通过基础 helper 更换 build，清除时恢复 `researchlab3`。灵子分解器的二十二个注册在预览实体及主模拟本体上用 `OverrideItemSkinSymbol` 覆盖 `machine_hat`，卸下时清除该符号覆盖。库存数据把这些设施皮肤各自链接到 `hat_*` 或 `tophat_*` 皮肤，设施注册仍归 `researchlab4`，生成兔子仍由设施工厂传入的 `spawnrabbits` 决定。[基础 helper](../../../raw/current/scripts/prefabskin.lua#L106-L142)、[暗影操控器应用与清除](../../../raw/current/scripts/prefabskin.lua#L1505-L1506)、[帽子符号](../../../raw/current/scripts/prefabskin.lua#L3090-L3103)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1631-L1655)、[库存链接](../../../raw/current/scripts/skins_defs_data.lua#L4980-L5001)、[兔子回调](../../../raw/current/scripts/prefabs/magicprototyper.lua#L110-L123)

## 原型制作与机器反馈

- 玩家选站、普通配方学习及建筑预制的共用判断见 [[reference/prefabs/researchlab#原型制作与学习|科学机器与炼金引擎的原型制作与学习]]。相邻的魔法机器由玩家 `builder` 取当前一台，分别给树的 `MAGIC` 维度赋值。普通配方仍需材料及可学条件。例如冰魔杖是魔法 2，暗夜剑是魔法 3。两台用于普通科技扫描，`PROTOTYPER_DEFS` 的专用制作站开关均为 `false`。[科技比较](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L24)、[扫描](../../../raw/current/scripts/components/builder.lua#L234-L274)、[工厂树](../../../raw/current/scripts/prefabs/magicprototyper.lua#L184-L192)、[科技需求](../../../raw/current/scripts/constants.lua#L1249-L1250)、[暗夜剑](../../../raw/current/scripts/recipes.lua#L483)、[冰魔杖](../../../raw/current/scripts/recipes.lua#L493)、[设施定义](../../../raw/current/scripts/recipes.lua#L5-L12)
- 首位玩家加入和末位退出时，组件分别调用宿主启停回调，随后更新 `prototyper.on`。宿主在 `_activetask` 为空且未烧焦时切换动画。暗影操控器使用接近前置和结束过渡，灵子分解器直接播或排入接近循环。未烧焦的原型机激活时播放 `use` 及音效。动画收尾清除 `_activetask`，此时若仍未烧焦，便按届时的 `prototyper.on` 选回接近或待机。每次激活另排自己的 1.5 秒任务，动画任务的重排不取消既有的音效结算任务。[组件](../../../raw/current/scripts/components/prototyper.lua#L36-L64)、[转发](../../../raw/current/scripts/components/prototyper.lua#L80-L86)、[厂内启停](../../../raw/current/scripts/prefabs/magicprototyper.lua#L61-L107)、[激活](../../../raw/current/scripts/prefabs/magicprototyper.lua#L110-L123)

### 灵子分解器何时生成兔子

`Builder:ActivateCurrentResearchMachine` 确认当前站仍有效并有 `prototyper` 后转发制作方及配方，再由站体的 `onactivate` 启动延时。普通未学的合格配方走首次原型分支可触发，已经学会的普通配方再次制作时走另一分支。带预览的配方可在预制时激活，因而兔子与玩家最终放下成品的位置无关。[激活入口](../../../raw/current/scripts/components/builder.lua#L68-L74)、[制作品分支](../../../raw/current/scripts/components/builder.lua#L1053-L1088)、[预制分支](../../../raw/current/scripts/components/builder.lua#L1151-L1182)

仅灵子分解器把 `spawnrabbits` 传给延迟结算函数。到期先按制作方当时的 `magician` 标签取 0.25 或 0.10，机器仍未烧焦才用 `TryLuckRoll(doer, …, LuckFormulas.LootDropperChance)`。通过则在设施当时的坐标直接生成一只 [[reference/prefabs/rabbit|兔子]]。回调读取已传入的制作方，未再次要求该玩家仍把本机作为当前站。暗影操控器的工厂调用没有兔子回调。[变体参数](../../../raw/current/scripts/prefabs/magicprototyper.lua#L218-L220)、[调度](../../../raw/current/scripts/prefabs/magicprototyper.lua#L110-L123)、[结算](../../../raw/current/scripts/prefabs/magicprototyper.lua#L44-L55)、[兔子门禁](../../../raw/current/scripts/prefabs/magicprototyper.lua#L25-L29)、[运气判定](../../../raw/current/scripts/componentutil.lua#L2237-L2250)、[配置](../../../raw/current/scripts/tuning.lua#L9409-L9410)

## 关联机制导航

| 对象 | 接线与入口 |
|---|---|
| `prototyper`、`inspectable` | 主模拟挂载和赋树，见 [[reference/components/prototyper#关键接口]]。两台树由工厂共享，修改单实例时先复制再改。[挂载](../../../raw/current/scripts/prefabs/magicprototyper.lua#L184-L192) |
| `workable`、`lootdropper`、`collapse_small` | 初始锤击工作量 4，完工熄灭仍燃的火、返配方材料、生成木质倒塌并删除本体。普通返料按配置 0.5 比率逐项向上取整，焦态改用 0.25。倒塌表现见 [[reference/prefabs/collapse_big]]。[挂载](../../../raw/current/scripts/prefabs/magicprototyper.lua#L194-L201)、[锤毁](../../../raw/current/scripts/prefabs/magicprototyper.lua#L3-L11)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[按配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156) |
| `burnable`、`propagator`、`hauntable`、`lunarhailbuildup` | 主模拟接结构烧焦、火势传播、微量作祟值与积雹。已焦或仍燃时存为焦态，读档走烧尽回调，焦态移除原型机、收成一点击破的残架。[接线](../../../raw/current/scripts/prefabs/magicprototyper.lua#L202-L211)、[存档](../../../raw/current/scripts/prefabs/magicprototyper.lua#L32-L42)、[结构燃烧设置](../../../raw/current/scripts/standardcomponents.lua#L190-L199)、[焦态](../../../raw/current/scripts/standardcomponents.lua#L52-L69)、[拆组件](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[积雹](../../../raw/current/scripts/standardcomponents.lua#L850-L863) |

## 验证记录

- 2026-11-21，Steam buildid 26474873。源码核验主体、预览、简中、建造和科技、激活与兔子、锤拆及烧焦。
- 2026-11-29 与 2026-12-01，Steam buildid 26797476。逐名核验二十七个皮肤注册、宿主列表、简中键、稀有度配置、应用与清除及对应的帽皮肤链接。
- 动画资源、运气样本、多人制作调度及兔子随机后续行为未实测。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
