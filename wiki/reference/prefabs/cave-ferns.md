---
title: "蕨类植物与枯萎的蕨类（cave_fern、cave_fern_withered）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "两种洞穴地面蕨均为一次性采集株。蕨类植物正常采摘产出一片蕨叶，枯萎的蕨类产出一件采下的草。两者分别注册，正常采摘完成即移除原株。"
aliases: ["cave_fern", "cave_fern_withered", "蕨类植物", "枯萎的蕨类", "洞穴蕨", "枯萎蕨", "摘蕨叶", "枯萎的蕨类掉落"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cave_fern.lua", "prefabs/cave_fern_withered.lua", "components/pickable.lua", "components/regrowthmanager.lua", "componentactions.lua", "entityscript.lua", "standardcomponents.lua", "map/rooms/cave/bats.lua", "map/rooms/cave/vents.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 蕨类植物与枯萎的蕨类（cave_fern、cave_fern_withered）

## 快速判断

- 采蕨叶用场景里的蕨类植物。枯萎的蕨类可采下一件草，两种原株都会在采摘后移除。选用工厂时按需要的产物区分。 [蕨叶](../../../raw/current/scripts/prefabs/cave_fern.lua#L49-L55) · [采下的草](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L48-L54) · [移除顺序](../../../raw/current/scripts/components/pickable.lua#L551-L579)
- 两株在构造中分别设普通与枯萎的动画 build，均用 `ferns` bank。主模拟设采摘、检视、燃烧与作祟组件，并抽取和保存外观编号。 [普通构造与存档](../../../raw/current/scripts/prefabs/cave_fern.lua#L12-L23) · [枯萎构造与存档](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L11-L22) · [普通工厂](../../../raw/current/scripts/prefabs/cave_fern.lua#L25-L66) · [枯萎工厂](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L24-L64)

## 注册与构造

### 蕨类植物

`cave_fern` 独立注册，`NAMES.CAVE_FERN` 对应简中「蕨类植物」。洞穴房间 `FernyBatCave` 的分布表写有该注册。主模拟将 `foliage` 设成采摘产物，开启快速采摘。蕨叶本身的保质、干燥与燃料用法见 [[reference/prefabs/lichen-foliage#干燥燃料与烹饪用途|蕨叶的用途]]。 [注册](../../../raw/current/scripts/prefabs/cave_fern.lua#L69) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L343490-L343492) · [房间](../../../raw/current/scripts/map/rooms/cave/bats.lua#L52-L62) · [产物](../../../raw/current/scripts/prefabs/cave_fern.lua#L51-L55)

### 枯萎的蕨类

`cave_fern_withered` 独立注册，`NAMES.CAVE_FERN_WITHERED` 对应简中「枯萎的蕨类」。洞穴喷气孔背景房间 `BGVentsRoom` 的分布表直接选用该注册。快速采摘的产物是 `cutgrass`。依赖表另声明了 `spoiled_food`，实际采摘链从 `SetUp` 的产物字段读取 `cutgrass`。 [注册](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L67) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L343495-L343497) · [喷气孔房间](../../../raw/current/scripts/map/rooms/cave/vents.lua#L43-L64) · [依赖表](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L6-L9) · [实际采摘产物](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L48-L54) · [产物生成](../../../raw/current/scripts/components/pickable.lua#L493-L512)

## 采摘移除与再生

两厂均设 `remove_when_picked`。采摘者非空时按默认数量 1 生成产物。组件可按两厂配置里的 10 秒先排原株的再生任务，然后发 `picked` 事件并删除原株。删除会取消原株任务。两厂也没有通过 `AddToRegrowthManager` 接上移除后的世界再生，管理器的底部原版登记表没有这两个键。 [两厂采摘配置](../../../raw/current/scripts/prefabs/cave_fern.lua#L49-L64) · [枯萎采摘配置](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L48-L62) · [默认数量](../../../raw/current/scripts/components/pickable.lua#L222-L227) · [产物门禁](../../../raw/current/scripts/components/pickable.lua#L450-L457) · [采摘顺序](../../../raw/current/scripts/components/pickable.lua#L551-L579) · [任务清理](../../../raw/current/scripts/entityscript.lua#L1747-L1754) · [世界再生接入](../../../raw/current/scripts/standardcomponents.lua#L1627-L1639) · [管理器登记](../../../raw/current/scripts/components/regrowthmanager.lua#L151-L218)

## 关联机制导航

| 对象 | 实际接线与条件 |
|---|---|
| [[reference/components/pickable#关键接口|pickable]]、`inspectable` | 两种地面株都在主模拟接入检视和快速采摘。两厂提供采摘动作，未给普通工具挖掘挂载 `workable`，因此没有原厂铲起移植分支。 [普通株](../../../raw/current/scripts/prefabs/cave_fern.lua#L49-L64) · [枯萎株](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L48-L62) · [工具候选](../../../raw/current/scripts/componentactions.lua#L2516-L2530) · [工作目标的动作门禁](../../../raw/current/scripts/componentactions.lua#L3134-L3137) |
| `burnable`、`propagator`、`hauntable` | 两者使用默认小型可燃及传播 helper。默认烧尽回调在非海洋位置生成灰烬并删除原株。名为 `MakeHauntableIgnite` 的 helper 在当前版设置的作祟回调直接返回 false。 [普通株](../../../raw/current/scripts/prefabs/cave_fern.lua#L57-L60) · [枯萎株](../../../raw/current/scripts/prefabs/cave_fern_withered.lua#L56-L58) · [默认烧尽结果](../../../raw/current/scripts/standardcomponents.lua#L31-L44) · [燃烧回调](../../../raw/current/scripts/standardcomponents.lua#L166-L176) · [作祟实现](../../../raw/current/scripts/standardcomponents.lua#L1121-L1125)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| [[reference/prefabs/potted-plants#注册与构造|蕨类盆栽]] | `pottedfern` 来自独立配方，原料包括 2 片 `foliage`。普通蕨的工厂另声明依赖 `cave_fern_withered`，工厂中的烧尽与采摘分别走上面的删除路径。 [盆栽配方](../../../raw/current/scripts/recipes.lua#L735) · [蕨类依赖](../../../raw/current/scripts/prefabs/cave_fern.lua#L6-L10) |

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：两注册及简中名、工厂端分界、采摘结算与删除、默认烧尽及两个世界生成房间。
- 未覆盖：所有洞穴房间与地图补建、模组附加的转换或再生。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
