---
title: "暴食的沼泽猪、长老与猪屋"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "对照厨房村落里的沼泽猪、沼泽猪长老、破烂的猪屋和房子碎石，定位长老的材料交易、两种房屋的构造及事件服务端边界。"
aliases: ["quagmire_swampig", "quagmire_swampigelder", "quagmire_swampig_house", "quagmire_swampig_house_rubble", "沼泽猪", "沼泽猪长老", "破烂的猪屋", "房子碎石", "长老交易", "暴食猪村"]
tags: [prefab, creature, event, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_swampig.lua", "prefabs/quagmire_swampigelder.lua", "prefabs/quagmire_swampig_house.lua", "prefabs/quagmire.lua", "prefabs/pigman.lua", "constants.lua", "entityscript.lua", "map/static_layouts/events/quagmire_kitchen.lua", "standardcomponents.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的沼泽猪、长老与猪屋

## 快速判断

- 村落里有沼泽猪、沼泽猪长老和两种可检查的猪屋布景。长老公开构造写入独立交易页签，配方表使用木头和盐。普通沼泽猪的行为和长老的互动装配从各自的事件服务端回调继续查。[长老页签](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L39-L53) [交易配方](../../../raw/current/scripts/prefabs/quagmire.lua#L251-L255)
- 破烂的猪屋和房子碎石是两个独立的联网障碍，各自在厨房布局有记录。两者都有积雪表现和作祟回调，当前 helper 的作祟回调直接返回 `false`。[房屋工厂](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L16-L35) [碎石工厂](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L45-L64) [作祟实现](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)
- 开始查找暴食世界时见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。布局中各对象记录用于起始村落，普通猪的产出及长老开放由事件服务端证据决定。[世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L87-L90) [事件加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

| 注册名 | 公共构造与主模拟分界 |
|---|---|
| `quagmire_swampig` 沼泽猪 | `fn` 用 `MakeCharacterPhysics(inst, 50, .4)`，四面朝向，`pigman` bank、`quagmire_swampig_build` build 和循环 `idle_loop`。预置 `character`、`pig`、`scarytoprey`、`canwearhat`、`_named`，设置字号 28 的 `talker`。主端调用本文件的 `master_postinit(inst)`，注册依赖声明有 `meat`。[依赖](../../../raw/current/scripts/prefabs/quagmire_swampig.lua#L11-L14) [工厂与注册](../../../raw/current/scripts/prefabs/quagmire_swampig.lua#L16-L61) |
| `quagmire_swampigelder` 沼泽猪长老 | `fn` 使用障碍物理 `MakeObstaclePhysics(inst, 2, .5)`、小地图图标 `pigking.png`、`quagmire_elderswampig` 的 `sleep_loop`。预置 `prototyper`、`character`，挂字号 35 的 `talker` 和长老页签。主端把物品表传入本文件的 `master_postinit(inst, prefabs)`。[依赖](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L6-L13) [工厂与注册](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L15-L58) |
| `quagmire_swampig_house` 破烂的猪屋 | `fn` 用 `pig_house` bank、`quagmire_merm_house` build，播放 `rundown`。[构造](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L9-L35) [注册](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L67) |
| `quagmire_swampig_house_rubble` 房子碎石 | `rubblefn` 用 `pig_house` bank、`quagmire_werepig_house` build，播放 `rubble`。[构造](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L38-L64) [注册](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L68) |

简中 `NAMES` 对应长老及两种房屋。按完整 `msgctxt "STRINGS.NAMES.QUAGMIRE_SWAMPIG"` 查简中 PO 未命中。按 `STRINGS.CHARACTERS.*.DESCRIBE.QUAGMIRE_SWAMPIG` 可查检查语句，例如通用角色的多毛猪台词。公开工厂预置 `_named`，另有 `STRINGS.SWAMPIGNAMES` 名表（如提图斯），具体实例如何取名待事件模块核验。加载清单的 `quagmire_swampig_house` 文件返回两种房屋。[长老及房屋译文](../../../raw/current/scripts/languages/chinese_s.po#L351140-L351152) [检查语句](../../../raw/current/scripts/languages/chinese_s.po#L18450-L18452) [沼泽猪名表](../../../raw/current/scripts/strings.lua#L9385-L9408) [提图斯译文](../../../raw/current/scripts/languages/chinese_s.po#L424925-L424927) [加载文件](../../../raw/current/scripts/prefablist.lua#L1020-L1022)

沼泽猪的 `pigman` 是动画 bank，实体使用自己的 `fn` 并接入暴食事件回调。普通 [[reference/prefabs/pigman#注册与构造|猪人]] 用 `normal` 注册，普通形态的 Brain 与 `SGpig` 由其自身逻辑挂载。[沼泽猪动画](../../../raw/current/scripts/prefabs/quagmire_swampig.lua#L30-L34) [普通猪人注册](../../../raw/current/scripts/prefabs/pigman.lua#L1047) [普通形态接线](../../../raw/current/scripts/prefabs/pigman.lua#L338-L343)

## 关联机制导航

### 长老交易与村落布局

- **材料配方。** 长老的公共 `quagmire_shoptab` 对应 `QUAGMIRE_TRADER_ELDER`，该页签标记 `crafting_station` 和 `shop`。暴食世界登记的斧头、铲子、锄头配方各需 5 木头，便便桶配方需 10 木头，钥匙（`quagmire_key`）需 3 盐。依赖表传给长老事件模块。公开工厂未设置 `inspectable` 组件或标签，检查动作和页签切换的前提见 [[reference/prefabs/quagmire-traders-and-goats#商店页签与配方|商店页签与配方]]，钥匙用途见 [[reference/prefabs/quagmire-portal-and-keys#三种钥匙的配方与目标|三种钥匙]]。[页签常量](../../../raw/current/scripts/constants.lua#L1585) [长老工厂与主端接线](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L15-L58) [配方](../../../raw/current/scripts/prefabs/quagmire.lua#L251-L255) [便便桶译文](../../../raw/current/scripts/languages/chinese_s.po#L345485-L345487) [钥匙译文](../../../raw/current/scripts/languages/chinese_s.po#L350730-L350732)
- **静态村落。** `FG_OBJECTS_SWAMPIG_VILLAGE` 录有长老、两种房屋、普通猪，依厨房起始布局链写入世界并载入实例。房屋和碎石分别列在初始布局，普通猪也有自己的位置记录。共用生成路径见 [[reference/prefabs/quagmire-world#地点厨房布局与实体生成|世界与厨房布局]]。[村落与长老](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L4822-L4829) [烂屋与碎石记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L4840-L4884) [普通猪记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L5233-L5266)

### 房屋的检查、积雪与作祟

| 入口 | 接线及边界 |
|---|---|
| `inspectable`、`MakeObstaclePhysics` | 两种房屋都是联网静态实体，公共分支配置半径 1 的障碍物理，主模拟挂检查组件。[破烂的猪屋](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L12-L33) [房子碎石](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L41-L62) |
| `SnowCovered`、`lunarhailbuildup` | 两者先准备并隐藏 `snow` 符号，再由主端按世界积雪状态更新。此版 `MakeSnowCovered` 对主模拟联网实体还挂 `lunarhailbuildup`，根据积雪及月雹堆积的可作业状态更新外观。[积雪 helper](../../../raw/current/scripts/standardcomponents.lua#L843-L862) [月雹表现与挂载](../../../raw/current/scripts/standardcomponents.lua#L865-L898) |
| `hauntable` | 主端的 `MakeHauntableWork` 会挂组件并设置回调。空回调不调用 `WorkedBy`，直接返回 `false`。两种房屋工厂也没有通过锤击互相转换的回调。[作祟实现](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) [主端房屋构造](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L26-L35) [主端碎石构造](../../../raw/current/scripts/prefabs/quagmire_swampig_house.lua#L55-L64) |

## 待核验问题

公开快照缺 `quagmire_event_server` 的猪与长老实现。普通猪的 AI、取名与肉掉落以及长老的互动和交易开放待核验。普通猪的 `meat` 是注册依赖，长老的 `prototyper` 是公共标签，各自的组件与行为需沿主端回调追踪。[普通猪的主端回调](../../../raw/current/scripts/prefabs/quagmire_swampig.lua#L50-L61) [长老的主端回调](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L47-L58) [事件模块](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖四个注册、名称键、村落静态对象、长老配方、房屋积雪及作祟接线。局部源码审阅（2026-11-29，同版）覆盖普通沼泽猪的名称与描述键、普通猪人的独立注册及行为接线、长老检查入口的公开构造边界。
- 普通猪取名、AI、肉产出及长老的主端交易开放未覆盖。
- 游戏未运行。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
