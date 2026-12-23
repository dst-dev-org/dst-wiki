---
title: 考拉象（夏装、冬装）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查足迹何时生成夏装或冬装考拉象、靠近时的警戒与睡眠、受击反击和分享目标，以及季节象鼻的掉落。
aliases: [koalefant_summer, koalefant_winter, 考拉象, 夏装考拉象, 冬装考拉象, 冬季考拉象, 考拉象怎么找, 考拉象为什么逃跑]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: [prefabs/koalefant.lua, components/hunter.lua, components/sleeper.lua, components/combat.lua, components/periodicspawner.lua, components/saltlicker.lua, components/lootdropper.lua, components/health.lua, entityscript.lua, simutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 考拉象（夏装、冬装）

## 快速判断

- 两个注册都叫考拉象，足迹末端选中这类猎物时按当时是否冬季选择冬装或夏装。两型共用行为和战斗参数，外观与固定象鼻掉落不同。 [季节选择](../../../raw/current/scripts/components/hunter.lua#L368-L392)、[两厂](../../../raw/current/scripts/prefabs/koalefant.lua#L154-L179)、[两型译名](../../../raw/current/scripts/languages/chinese_s.po#L347195-L347202)
- 自然遇人会先看再逃；受击后自己可反击，还能将仇恨建议给附近考拉象。行为优先级见[[reference/mechanisms/ai/koalefantbrain|考拉象行为树]]，第 15 帧出手与受击门禁见[[reference/stategraphs/SGkoalefant|考拉象状态图]]。 [受击接线](../../../raw/current/scripts/prefabs/koalefant.lua#L54-L65)
- 足迹调查和失效见[[reference/prefabs/animal-tracking|动物足迹]]；象鼻的烤制、食用和衣服原料见[[reference/prefabs/trunk|象鼻]]。

## 注册与构造

| 注册 | 外观与常规掉落 | 两型共用装配 |
|---|---|---|
| `koalefant_summer` | 夏装，8 肉和 `trunk_summer`。 [表](../../../raw/current/scripts/prefabs/koalefant.lua#L22-L25)、[夏装构造](../../../raw/current/scripts/prefabs/koalefant.lua#L154-L164) | 两型均用六向骨骼、`koalefant`、`animal`、`largecreature` 和 `saltlicker` 标签。 [共同构造](../../../raw/current/scripts/prefabs/koalefant.lua#L73-L102) |
| `koalefant_winter` | 冬装，8 肉和 `trunk_winter`。 [表](../../../raw/current/scripts/prefabs/koalefant.lua#L22-L25)、[冬装构造](../../../raw/current/scripts/prefabs/koalefant.lua#L166-L179) | 两型主模拟均装 `SGkoalefant`、`koalefantbrain`、蔬菜食性、生命战斗、睡眠及盐舔组件；生命 1000、基础伤害 50、走速 1.5、跑速 7。 [主模拟接线](../../../raw/current/scripts/prefabs/koalefant.lua#L104-L150)、[基础数值](../../../raw/current/scripts/tuning.lua#L953-L957) |

## 足迹末端与季节

调查末堆后，`hunter` 要先找到可用落点，再选猎物、把实体搬到该点、发 `spawnedforhunt`。两种考拉象都没有监听该事件，选择季节外观发生在生成前；共同及变体工厂没有在换季时替换现有实体的接线。有效节庆神龛和春季雨天沙暴落点可优先选走这次遭遇，怪物踪迹还有自己的候选。 [最后一堆](../../../raw/current/scripts/components/hunter.lua#L547-L565)、[猎物优先级](../../../raw/current/scripts/components/hunter.lua#L368-L392)、[落点与事件](../../../raw/current/scripts/components/hunter.lua#L394-L437)、[考拉象接线与变体](../../../raw/current/scripts/prefabs/koalefant.lua#L104-L179)

## 受惊、反击与掉落

- **距离与睡眠。** 通用睡眠检查通过且严格小于 14 单位内没有可见玩家才允许睡；通用苏醒检查成立或严格小于 10 单位内有可见玩家就可醒。入睡和醒来由 `sleeper` 的检查驱动。 [阈值与回调](../../../raw/current/scripts/prefabs/koalefant.lua#L41-L52)、[安装](../../../raw/current/scripts/prefabs/koalefant.lua#L144-L147)、[标准检查](../../../raw/current/scripts/components/sleeper.lua#L94-L110)、[范围过滤](../../../raw/current/scripts/simutil.lua#L159-L172)
- **受击仇恨。** 接 `attacked` 就尝试 `SetTarget(attacker)`，另走 `ShareTarget`。自己的保留目标回调要求距对象严格小于 30；分享的基准半径为 30，春季走共享函数的季节倍率，最多向 5 个通过建议门禁的活同类分享，且排除带 `player` 的实体。建议只交给尚无目标者，设置本身仍要过战斗门禁。 [宿主回调](../../../raw/current/scripts/prefabs/koalefant.lua#L54-L65)、[保留数值](../../../raw/current/scripts/tuning.lua#L956)、[共享、建议](../../../raw/current/scripts/components/combat.lua#L188-L238)、[设置门禁](../../../raw/current/scripts/components/combat.lua#L471-L480)、[春季倍率](../../../raw/current/scripts/simutil.lua#L560-L562)
- **平时排粪与舔盐。** 周期组件每次常规安排 40 至不足 100 秒后尝试掉 `poop`。距预定落点严格小于 8 见同物就挡；半径 20 内同物计到 2 也挡。盐由 `timer` 与 `saltlicker` 接线，考拉象每次计时结束从有效盐砖扣 4 次用途，组件规则见[[reference/components/saltlicker|舔盐组件]]。 [装配](../../../raw/current/scripts/prefabs/koalefant.lua#L124-L138)、[周期](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102)、[密度和间距](../../../raw/current/scripts/components/periodicspawner.lua#L150-L181)、[扣用途](../../../raw/current/scripts/components/saltlicker.lua#L50-L68)、[用途数](../../../raw/current/scripts/tuning.lua#L3275-L3281)
- **死亡。** 换季没有改原实体的固定掉落。`lootsetfn` 在生成掉落时若见燃烧或 `burnt` 会换成火焰表，直接掉落时 `DropLoot` 另做熟品换名，将其中占位 `trunk` 换成 `trunk_cooked`。进入成尸流程时 `DropDeathLoot` 先储存生成表，给尸体移交，不在死亡入态当场抛出。 [表与换表](../../../raw/current/scripts/prefabs/koalefant.lua#L22-L25)、[燃烧回调](../../../raw/current/scripts/prefabs/koalefant.lua#L67-L71)、[直接落物换名](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)、[储存与落物](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 常见陷阱与限制

- 考拉象的睡醒近人检查没有传活体过滤参数，当次判断仍要求玩家可见。[回调](../../../raw/current/scripts/prefabs/koalefant.lua#L41-L52) [玩家过滤](../../../raw/current/scripts/simutil.lua#L159-L172)

## 验证记录

- 源码审阅：Steam build 26474873 的两注册、足迹落点季节分支、睡眠和仇恨、排粪舔盐及掉落换表。
- 未覆盖：特殊布景和模组生成入口、尸体系统后续采肉、游戏内寻路与睡醒时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
