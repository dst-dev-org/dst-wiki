---
title: "石笋族（stalagmite、stalagmite_tall）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "普通与高形石笋都是洞穴矿点。两族分别有完整、中、小初始规格，工作量和结算表按生成时的规格接线。采掘中外观会变，化石碎片在挖尽时按该表的一条概率项判定。"
aliases: ["stalagmite", "stalagmite_full", "stalagmite_med", "stalagmite_low", "stalagmite_tall", "stalagmite_tall_full", "stalagmite_tall_med", "stalagmite_tall_low", "石笋", "高石笋", "石笋掉落", "挖石笋", "挖化石碎片"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/stalagmite.lua", "prefabs/stalagmite_tall.lua", "components/lootdropper.lua", "components/spooked.lua", "standardcomponents.lua", "entityscript.lua", "tuning.lua", "map/rooms/cave/redmush.lua", "map/rooms/cave/rocky.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 石笋族（stalagmite、stalagmite_tall）

## 快速判断

- 两种石笋都以 `MINE` 采掘，完成时生成碎裂特效、集中掉落并移除。完整、中、小规格初始工作量分别为 6、4、2；已有磕损外观的完整规格仍按完整规格掉落。 [普通石笋](../../../raw/current/scripts/prefabs/stalagmite.lua#L54-L64) · [高形石笋](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L50-L63) · [工作量](../../../raw/current/scripts/tuning.lua#L856-L858)
- 每份规格表各含一条基础 10% 的 `fossil_piece`，非保证掉落，实际概率可受有效工作者运气修正。化石碎片的用途另见 [[reference/prefabs/fossil-piece#获取|化石碎片]]。 [普通表](../../../raw/current/scripts/prefabs/stalagmite.lua#L21-L52) · [高形表](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L18-L48) · [概率修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)

## 注册与构造

### 普通石笋

`stalagmite`、`stalagmite_full` 共用 `fullrock`。另有 `stalagmite_med`、`stalagmite_low` 直接从中、小规格开始。公共构造设矿体障碍、小地图图标及动画，使用 `stalagmite` 作为显示名覆盖键。主模拟初始化可检视、可采掘及战利品，简中统一显示「石笋」。生成示例见洞穴 `RedMushForest` 的分布表。 [构造](../../../raw/current/scripts/prefabs/stalagmite.lua#L80-L122) · [规格与注册](../../../raw/current/scripts/prefabs/stalagmite.lua#L127-L168) · [房间](../../../raw/current/scripts/map/rooms/cave/redmush.lua#L10-L24) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L352790-L352792)

### 高形石笋

`stalagmite_tall`、`stalagmite_tall_full` 共用高形的 `fullrock`，`stalagmite_tall_med`、`stalagmite_tall_low` 分别是两种较小规格。主模拟从两个左右外形后缀中抽选其一，采掘变化时沿用。公共构造指定 `stalagmite_tall` 为显示名覆盖键，简中同为「石笋」。洞穴 `BatsAndSlurtles` 有三种高形规格的生成项。 [构造与端分界](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L65-L109) · [规格与注册](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L114-L155) · [房间](../../../raw/current/scripts/map/rooms/cave/rocky.lua#L30-L46) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L352795-L352797) · [显示名查键](../../../raw/current/scripts/entityscript.lua#L687-L692)

## 采掘与掉落

| 家族与初始规格 | 初始工作量 | 保证矿物 | 其余掉落基础概率（逐项判定） |
|---|---:|---|---|
| 普通完整 | 6 | 石头×3、金块×1、燧石×1 | 化石碎片 10%、额外金块 25%、额外燧石 60%、蓝宝石 5%、红宝石 5% |
| 普通中 | 4 | 石头×2、燧石×1 | 化石碎片 10%、金块 50%、额外燧石 60% |
| 普通小 | 2 | 石头×1、燧石×1 | 化石碎片 10%、金块 50%、额外燧石 30% |
| 高形完整 | 6 | 石头×2、金块×1、燧石×1 | 化石碎片 10%、额外金块 25%、额外燧石 60%、红宝石 5%、木头 5% |
| 高形中 | 4 | 石头×2、燧石×1 | 化石碎片 10%、金块 15%、额外燧石 60% |
| 高形小 | 2 | 石头×1、燧石×1 | 化石碎片 10%、金块 15%、额外燧石 30% |

这里的工作量是 `workable` 初值。工厂按初始规格挂表，未挖尽时按剩余工作量 `<= 2`／`<= 4` 播小／中档外观，更高时为完整外观。这些动画更新不改掉落表。挖尽时才调用 `DropLoot`，共享表以逐项抽签处理，使用有效掉落归因对象的运气修正小于 1 的概率。 [低／中阈值](../../../raw/current/scripts/prefabs/stalagmite.lua#L54-L77) · [高形阈值](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L50-L63) · [普通表](../../../raw/current/scripts/prefabs/stalagmite.lua#L21-L52) · [高形表](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L18-L48) · [挖掘常量](../../../raw/current/scripts/tuning.lua#L856-L858) · [共享表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224) · [运气读取](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)

## 关联机制导航

| 对象 | 接线与边界 |
|---|---|
| [[reference/components/workable#关键接口|workable]]、`inspectable`、[[reference/components/lootdropper#关键接口|lootdropper]] | 两厂主模拟挂载。可采掘回调结束时生成 [[reference/prefabs/rock_break_fx|岩石碎裂表现]] 并掉落。 [普通工厂](../../../raw/current/scripts/prefabs/stalagmite.lua#L112-L122) · [高形工厂](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L99-L109) · [完成回调](../../../raw/current/scripts/prefabs/stalagmite.lua#L54-L59) |
| `hauntable`、`spooked` | 两厂接入的作祟 helper 在当前版直接返回 false。普通石笋未挖尽且切换到小或中档动画时，若工作者有 `spooked`，额外调用 `TryCustomSpook`；组件再决定是否生成蜘蛛惊吓表现。普通工厂此处的万圣夜判定写在注释内。 [作祟](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) · [切档尝试](../../../raw/current/scripts/prefabs/stalagmite.lua#L61-L76) · [实际惊吓](../../../raw/current/scripts/components/spooked.lua#L102-L117) |

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：两族八个注册、显示名覆盖、初始规格、实际掉落表、受击和惊吓接线。
- 未核验完整地图分布、惊吓组件的全部门禁及资源表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
