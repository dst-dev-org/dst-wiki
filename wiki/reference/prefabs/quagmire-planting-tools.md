---
title: 暴食种植工具与土堆
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 暴食锄头和可播种土堆的动作接线、地图开垦条件，以及应用园艺学的构造和事件服务端边界。
aliases: [quagmire_soil, quagmire_hoe, quagmire_book_fertilizer, 暴食锄头, 暴食土堆, 应用园艺学, 暴食开垦, 暴食施肥书]
tags: [prefab, item, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/quagmire_soil.lua, prefabs/quagmire_hoe.lua, prefabs/quagmire_book_fertilizer.lua, prefabs/books.lua, prefabs/quagmire_plantables.lua, prefabs/quagmire.lua, prefabs/quagmire_swampigelder.lua, prefabs/world.lua, prefablist.lua, gamelogic.lua, entityscript.lua, input.lua, componentactions.lua, actions.lua, components/quagmire_map.lua, tiledefs.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, languages/chinese_s.po, map/static_layouts/events/quagmire_kitchen.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食种植工具与土堆

## 快速判断

- 暴食开垦按地块校验产生 `TILL` 候选，播种按土堆的 `soil` 标签产生 `PLANTSOIL` 候选。脚本分别将执行交给手上工具和种子的组件，见[开垦与播种交接](#开垦与播种交接)。[开垦候选](../../../raw/current/scripts/componentactions.lua#L2196-L2200) [播种候选](../../../raw/current/scripts/componentactions.lua#L1613-L1617) [动作执行](../../../raw/current/scripts/actions.lua#L4720-L4751)
- 锄头 `quagmire_hoe` 有起始布局与沼泽猪长老的商店配方入口。应用园艺学 `quagmire_book_fertilizer` 设置了 `book_gardening` 显示名、图标和动画，实际读书效果由事件服务端装配。[布局](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L282-L289) [配方](../../../raw/current/scripts/prefabs/quagmire.lua#L253-L255) [书工厂](../../../raw/current/scripts/prefabs/quagmire_book_fertilizer.lua#L15-L29)
- 三个工厂在主模拟进入各自的 `event_server_data` 模块。活动世界与标准开房入口见[[reference/prefabs/event-dependencies#旧模式入口与世界选择]]，种子名和后续作物构造见[[reference/prefabs/quagmire-crops-and-seeds]]。[事件加载器](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

`PREFABFILES` 列出三个同名加载文件，公共流程从该表调用 `LoadPrefabFile`。下表中的标签和资源都来自 `SetPristine` 分界之前的共用构造，主模拟的后置配置走各自事件模块。[登记锄头](../../../raw/current/scripts/prefablist.lua#L991) [登记土堆](../../../raw/current/scripts/prefablist.lua#L1017) [登记书](../../../raw/current/scripts/prefablist.lua#L972) [加载分支](../../../raw/current/scripts/gamelogic.lua#L257-L262)

| 注册名 | 类别及共用构造 | 主模拟入口 |
|---|---|---|
| 锄头 `quagmire_hoe` | 联网物品，用 `quagmire_hoe` 动画资源，预加 `sharp`，当服务器模式异于 `quagmire` 时另预加 `weapon`。工厂声明 `quagmire_soil` 为依赖。[标签](../../../raw/current/scripts/prefabs/quagmire_hoe.lua#L19-L32) [依赖](../../../raw/current/scripts/prefabs/quagmire_hoe.lua#L6-L9) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350725-L350727) | `master_postinit(inst)`，锄头注册表返回该工厂。[后置与注册](../../../raw/current/scripts/prefabs/quagmire_hoe.lua#L34-L43) |
| `quagmire_soil`（可播种土堆） | 联网场景实体，动画 `rise`、背景层，带 `soil`。连接手柄时名称由本地化的物品栏左操作键与 `PLANTSOIL` 动作文本「栽种」拼成，未连接手柄时返回空串。[显示名](../../../raw/current/scripts/prefabs/quagmire_soil.lua#L18-L19) [共用构造](../../../raw/current/scripts/prefabs/quagmire_soil.lua#L25-L40) [动作译名](../../../raw/current/scripts/languages/chinese_s.po#L1560-L1562) | `master_postinit(inst)`。[后置与注册](../../../raw/current/scripts/prefabs/quagmire_soil.lua#L42-L51) |
| 应用园艺学 `quagmire_book_fertilizer` | 联网书本物品，用 `books` bank／build 和 `book_gardening` 动画、图标资源与显示名覆写。简中取 `STRINGS.NAMES.BOOK_GARDENING`，注册名仍为事件书。[资源与覆写](../../../raw/current/scripts/prefabs/quagmire_book_fertilizer.lua#L1-L21) [覆写语义](../../../raw/current/scripts/entityscript.lua#L846-L849) [译名](../../../raw/current/scripts/languages/chinese_s.po#L342620-L342622) | `master_postinit(inst)`。暴食世界的依赖表把它列在角色专用项下。[后置与注册](../../../raw/current/scripts/prefabs/quagmire_book_fertilizer.lua#L23-L34) [世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L98-L101) |

普通模式的应用园艺学 `book_gardening` 由书本工厂独立注册，读书效果见[[reference/prefabs/books-farming-and-research#注册与构造|普通应用园艺学的注册表行]]。[普通园艺书定义](../../../raw/current/scripts/prefabs/books.lua#L442) [读书与翻阅回调](../../../raw/current/scripts/prefabs/books.lua#L446-L468) [书本工厂](../../../raw/current/scripts/prefabs/books.lua#L1051) [注册循环](../../../raw/current/scripts/prefabs/books.lua#L1096-L1097)

## 开垦与播种交接

1. **地图决定候选位置。** 暴食世界的 `common_preinit` 引入 `components/quagmire_map.lua`，其中的 `Map:CanTillSoilAtPoint(pt)` 要求查询点为 `WORLD_TILES.QUAGMIRE_SOIL`，并在该点半径 1 的实体查询中无 `plantedsoil`。该地图条件用地块和植株标签，可播种土堆工厂初始加的是 `soil`。公共的活动组件动作对右键点以此方法筛选 `TILL`。[世界接线](../../../raw/current/scripts/prefabs/quagmire.lua#L135-L136) [工厂接入](../../../raw/current/scripts/prefabs/quagmire.lua#L264) [初始化顺序](../../../raw/current/scripts/prefabs/world.lua#L447-L461) [地图过滤](../../../raw/current/scripts/components/quagmire_map.lua#L4-L11) [活动动作候选](../../../raw/current/scripts/componentactions.lua#L2196-L2200)
2. **动作让工具尝试开垦。** `ACTIONS.TILL` 取 `act.invobject`，缺省取执行者。拟态物检查先行，随后优先调用 `farmtiller:Till`，次选 `quagmire_tiller:Till`，两者都收到动作点与执行者。锄头工厂把后置工作交给事件模块，土堆依赖声明和公共分流可定位开垦链的两端。土堆的实际生成、耗用与重叠处理留给事件模块实现核验。[动作执行](../../../raw/current/scripts/actions.lua#L4720-L4731) [锄头依赖](../../../raw/current/scripts/prefabs/quagmire_hoe.lua#L6-L9) [锄头后置](../../../raw/current/scripts/prefabs/quagmire_hoe.lua#L34-L38)
3. **土堆提供播种目标。** `quagmire_plantable` 与 `farmplantable` 两种组件动作都可以为带 `soil` 的目标加入 `PLANTSOIL` 候选，`farmplantable` 另要求目标无 `NOCLICK`。鼠标拾取土堆时，`CanMouseThrough` 在本地玩家和动作拾取器存在时取一次双键动作。任一键选出 `PLANTSOIL` 则保留该目标，两键都无播种动作则允许输入系统继续穿透查找并可结束为无目标。主模拟再查物品、执行者背包及目标标签，取出一件种子后优先调用 `quagmire_plantable:Plant`，次选 `farmplantable:Plant`。调用成功提前返回，未成功则把取出的对象交给背包 `GiveItem`。活动组件存在但 `Plant` 失败时直接走归还分支。[活动播种候选](../../../raw/current/scripts/componentactions.lua#L1613-L1617) [普通播种候选](../../../raw/current/scripts/componentactions.lua#L1244-L1248) [鼠标动作](../../../raw/current/scripts/prefabs/quagmire_soil.lua#L6-L14) [输入消费端](../../../raw/current/scripts/input.lua#L523-L555) [扣取与失败归还](../../../raw/current/scripts/actions.lua#L4735-L4751)
4. **植株处理后续。** 带 `plantedsoil` 的业务实体是对应的 `quagmire_*_planted`。前后土层和叶片由同族另注册，播种可用的土堆与作物表现的土层分用不同工厂。植株是否替换、如何成长，以及收获后土堆如何恢复要追事件服务端的播种与植株逻辑。[植株构造](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L161-L189) [[reference/prefabs/quagmire-crops-and-seeds#作物与产物]]

主、客两端玩家状态图均把 `TILL` 接到 `till_start`。处理 `PLANTSOIL` 时，先查 `quagmire_farmhand` 选择短动作，再查 `quagmire_fasthands` 选择中动作，否则选择长动作。这个分支控制玩家动作状态，作物成长由植株的服务端逻辑处理。[主端状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1540-L1547) [客户端状态图](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L798-L805)

## 施肥与读书

- 对物品施肥动作，`fertilizable` 是候选识别的一种标签。执行需要施肥物上存在 `fertilizer`，给目标施肥的分支尝试普通 `crop`、`grower`、`pickable` 的适用条件之后，才试 `quagmire_fertilizable:Fertilize`。成功才调用物品的 `OnApplied`。[候选标签](../../../raw/current/scripts/componentactions.lua#L1250-L1263) [目标及成功分支](../../../raw/current/scripts/actions.lua#L1813-L1841)
- 对书本，公共 `READ` 可以调用读者的 `reader:Read`，其前提是书有 `book` 且角色有 `reader`；另一分支是 `simplebook:Read`。暴食应用园艺学的公开工厂给出资源与事件挂载位置，具体读书组件、角色限制、消耗及作物筛选待事件实现核验。[读书执行](../../../raw/current/scripts/actions.lua#L1329-L1340) [暴食书后置](../../../raw/current/scripts/prefabs/quagmire_book_fertilizer.lua#L17-L29)

## 关联机制导航

| 对象 | 关系及生效条件 | 入口 |
|---|---|---|
| 锄头获取 | 满足暴食世界起始布局条件时有 `quagmire_hoe` 放置项。暴食世界安装的沼泽猪长老商店页签也有消耗 5 个 `log` 的锄头配方。长老工厂设置对应页签，实际货品和购买门禁交事件后置。 | [布局条目](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L282-L289) [[reference/prefabs/quagmire-trees-and-spices#起始布局与生成]]、[配方与页签](../../../raw/current/scripts/prefabs/quagmire.lua#L250-L255) [长老装配](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L45-L53) [长老译名](../../../raw/current/scripts/languages/chinese_s.po#L351140-L351142) |
| 地块与土堆 | `WORLD_TILES.QUAGMIRE_SOIL` 是地表图块。实体 `quagmire_soil` 提供选中、播种目标和 `rise` 表现。 | [活动地块](../../../raw/current/scripts/tiledefs.lua#L1483-L1490) [实体](../../../raw/current/scripts/prefabs/quagmire_soil.lua#L29-L38) |
| 普通同类工厂 | 普通模式的 `farm_hoe` 与 `farm_soil` 可按各自工厂追组件，普通应用园艺学 `book_gardening` 有自己的目标筛选。 | [[reference/prefabs/farm-hoe]]、[[reference/prefabs/farm-soil#土堆]]、[[reference/prefabs/books-farming-and-research#成长书的目标集合|普通应用园艺学的目标筛选]] |

## 常见陷阱与限制

- 土堆标签、锄头在非暴食模式的 `weapon` 标签和应用园艺学的同名覆写都是共用端构造的证据。三种注册的行为组件与回调须检查 `quagmire_event_server` 下的后置模块。本版快照缺该目录，不能从这些标签或资源推出装备、耐久、伤害、开垦副作用或读书效果。[锄头分支](../../../raw/current/scripts/prefabs/quagmire_hoe.lua#L25-L38) [土堆后置](../../../raw/current/scripts/prefabs/quagmire_soil.lua#L35-L46) [书后置](../../../raw/current/scripts/prefabs/quagmire_book_fertilizer.lua#L21-L29) [加载器](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（Steam buildid 26797476）覆盖三个注册、名称机制、地块过滤、开垦与播种候选及分流、施肥与读书的公共执行入口。
- 未覆盖事件服务端的装备和耐久、土堆生成与替换、书的发放和读书效果。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
