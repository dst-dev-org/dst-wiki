---
title: "碎石（rubble、rubble_med、rubble_low）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "三种初始损伤的可采碎石，正工作量按余量换动画，挖尽固定给石头并加抽一项。实体以原注册重建，部分挖掘进度不存档。"
aliases: ["rubble", "rubble_med", "rubble_low", "碎石", "碎石怎么挖", "碎石掉落", "碎石会刷新吗"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: ["prefabs/rubble.lua", "components/workable.lua", "components/lootdropper.lua", "actions.lua", "componentactions.lua", "components/inspectable.lua", "entityscript.lua", "stringutil.lua", "standardcomponents.lua", "components/sleeper.lua", "prefabs/structure_collapse_fx.lua", "prefabs/cave.lua", "map/maze_layouts.lua", "prefabs/ruinsrespawner.lua", "tuning.lua", "languages/chinese_s.po", "prefablist.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 碎石（rubble、rubble_med、rubble_low）

## 快速判断

- 三种碎石使用同一加权掉落表。镐采到工作量耗尽才结算掉落并移除，较小的预置碎石只减少初始余量。[工厂及掉落表](../../../raw/current/scripts/prefabs/rubble.lua#L60-L82)、[工作回调](../../../raw/current/scripts/prefabs/rubble.lua#L20-L33)
- 查地图摆设时，档案馆的 `rubble1`／`rubble2` 见 [[reference/prefabs/archive_props#档案馆封路标记|档案馆封路标记]]，远古守护者造成的落石见 [[reference/prefabs/cave-rock-obstacles#块状废墟|块状废墟]]。

## 注册与构造

| 注册名 | 初始状态与实际剩余工作量 | 证据 |
|---|---|---|
| `rubble` | `full`，满额 6 | [构造](../../../raw/current/scripts/prefabs/rubble.lua#L87-L97)、[注册](../../../raw/current/scripts/prefabs/rubble.lua#L125) |
| `rubble_med` | `med`，把满额预扣 34%，剩 3.96 | [构造](../../../raw/current/scripts/prefabs/rubble.lua#L99-L110)、[注册](../../../raw/current/scripts/prefabs/rubble.lua#L126) |
| `rubble_low` | `low`，把满额预扣 67%，剩 1.98 | [构造](../../../raw/current/scripts/prefabs/rubble.lua#L112-L123)、[注册](../../../raw/current/scripts/prefabs/rubble.lua#L127) |

公共端建联网实体和半径 1 的静态障碍，使用 `rubble` bank 和 `ruins_rubble` build。主模拟在 `SetPristine` 后挂采掘、战利品、检视和作祟组件。两种预损注册在构造末尾以自身为工作者调用 `WorkedBy`，按实际扣量更新外观。满额由 `ROCKS_MINE=6` 提供。[公共工厂](../../../raw/current/scripts/prefabs/rubble.lua#L36-L84)、[物理 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L669)、[工作执行](../../../raw/current/scripts/components/workable.lua#L123-L152)、[满额常量](../../../raw/current/scripts/tuning.lua#L856)

`rubble` 的简中名为「碎石」。三种工厂共用 `RUBBLE` 检视台词键。悬停名仍按各自注册取值，简中 PO 中两个后缀注册没有对应的 `STRINGS.NAMES` 键，走默认缺名分支。[碎石译名](../../../raw/current/scripts/languages/chinese_s.po#L351605-L351607)、[检视配置](../../../raw/current/scripts/prefabs/rubble.lua#L79-L82)、[检视取键](../../../raw/current/scripts/stringutil.lua#L364-L376)、[默认显示名](../../../raw/current/scripts/entityscript.lua#L840-L849)

## 采掘与掉落

- 工具和目标的 `MINE` 工作标签匹配时可提供普通采掘动作，执行会再次检查 `workable` 和剩余工作量。扣除后，`0 < workleft < 2` 播 `low`，`2 ≤ workleft < 4` 播 `med`，`workleft ≥ 4` 播 `full`。这一步只改动画。工作余量清零时生成岩石材质的 `collapse_small`，掉落结算后移除碎石。[动作候选](../../../raw/current/scripts/componentactions.lua#L1854-L1867)、[目标验证](../../../raw/current/scripts/componentactions.lua#L3134-L3137)、[执行门禁](../../../raw/current/scripts/actions.lua#L1694-L1699)及[工作执行](../../../raw/current/scripts/actions.lua#L1704-L1738)、[外观与结算](../../../raw/current/scripts/prefabs/rubble.lua#L20-L33)、[碎裂特效](../../../raw/current/scripts/prefabs/structure_collapse_fx.lua#L56-L95)
- 三种都保底给 1 个石头，再抽 1 项。权重为 `rocks` 0.99，`cutstone`、`trinket_6` 各 0.10，`gears`、`greengem`、`yellowgem`、`orangegem`、`nightmarefuel` 各 0.01。分母是权重总和 1.24，追加一块石头的概率约 79.8%，抽签不会按幸运修正各项权重。`thulecite` 只在依赖表出现。[石头译名](../../../raw/current/scripts/languages/chinese_s.po#L351470-L351472)、[依赖](../../../raw/current/scripts/prefabs/rubble.lua#L6-L18)、[掉落设置](../../../raw/current/scripts/prefabs/rubble.lua#L62-L72)、[加权抽签](../../../raw/current/scripts/components/lootdropper.lua#L92-L112)、[抽数门禁](../../../raw/current/scripts/components/lootdropper.lua#L173-L200)、[并入保底](../../../raw/current/scripts/components/lootdropper.lua#L236-L240)

## 生成与重载

- 按三个完整注册名反查本版 Lua，地图布点、生成调用及专属刷新宿主均无直接字面引用。`rubble` 在 Prefab 文件清单和洞穴依赖中可找到，迷宫布局的同名函数返回 `nil`，其余同名符号、动画和注释也没有生成该实体。[文件清单](../../../raw/current/scripts/prefablist.lua#L1075)、[洞穴依赖](../../../raw/current/scripts/prefabs/cave.lua#L37-L49)、[同名布局项](../../../raw/current/scripts/map/maze_layouts.lua#L7)
- 碎石挖尽直接移除。附近的遗迹刷新器在准备补生自己的目标时，会对半径 1 内可工作的非捕捉目标执行清除，可能按普通工作回调挖掉范围内的碎石。[挖尽](../../../raw/current/scripts/prefabs/rubble.lua#L20-L26)、[遗迹刷新器的对象与清除条件](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L13-L34)、[销毁工作量](../../../raw/current/scripts/components/workable.lua#L73-L77)
- 工厂没有开启 `workable.savestate`，也没有自行序列化进度。读档以原注册回到构造时的满额或预损状态。[实体记录](../../../raw/current/scripts/entityscript.lua#L248-L252)、[组件存档默认](../../../raw/current/scripts/components/workable.lua#L27-L35)、[工作量存读](../../../raw/current/scripts/components/workable.lua#L106-L120)、[三种构造](../../../raw/current/scripts/prefabs/rubble.lua#L87-L127)

## 关联机制导航

| 对象 | 实际关系 |
|---|---|
| [[reference/components/workable|workable]]、[[reference/components/lootdropper|lootdropper]]、[[reference/components/inspectable|inspectable]] | 主模拟分别接线采掘回调、加权掉落与检视键。[组件设置](../../../raw/current/scripts/prefabs/rubble.lua#L62-L80) |
| [[reference/components/hauntable|hauntable]] | `MakeHauntableWork` 挂组件，但当前回调返回 `false`，幽灵作祟不会扣碎石工作量。[工厂](../../../raw/current/scripts/prefabs/rubble.lua#L82)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `cavedweller` | `sleeper` 可据此采用洞穴时相，该碎石工厂未装配睡眠组件。[碎石标签与组件](../../../raw/current/scripts/prefabs/rubble.lua#L51-L84)、[时相读取](../../../raw/current/scripts/components/sleeper.lua#L114-L125) |

## 验证记录

- Steam build 26797476 源码核对三项注册、采掘门禁、阈值、掉落、检视键、常规存档及遗迹刷新器的清除路径。按三个注册名精确查简中 PO，仅基本型有专属名称键。
- 字面引用检查未覆盖运行时拼名或引擎侧的数据。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
