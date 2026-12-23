---
title: "海草行为树（waterplantbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查海草起火时先尝试喷粉、开花后如何站桩攻击和面向、以及常规喷粉的门禁。"
aliases: ["waterplantbrain", "海草行为树", "着火海草喷粉", "海草站桩攻击", "海草面向玩家"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/waterplant.lua, brains/waterplantbrain.lua, behaviours/standandattack.lua, behaviours/faceentity.lua, stategraphs/SGwaterplant.lua, components/combat.lua, simutil.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 海草行为树（waterplantbrain）

## 快速判断

[[reference/prefabs/waterplant|海草]]主模拟挂 `waterplantbrain`。优先尝试火热时的紧急喷粉，再在开花阶段试攻和面向，最后才考虑常规喷粉。行为树派 `spray_cloud`，实际时点和打断见[[reference/stategraphs/SGwaterplant|海草状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/waterplant.lua#L486-L510) · [优先节点](../../../../raw/current/scripts/brains/waterplantbrain.lua#L42-L65)

## 优先级与候选

- 紧急喷粉先查 `_can_cloud`，有 `burnable` 且正在燃烧或闷烧就派事件。常规喷粉要求该标志严格等于 `true`，还排除已睡和已死。紧急路径也要经图的活体、睡眠、忙碌和重复喷粉门。树里定义了花粉标签和距离，实际两个判断都未用它们查询周围现有花粉。 [紧急与常规门](../../../../raw/current/scripts/brains/waterplantbrain.lua#L20-L44) · [实际派发](../../../../raw/current/scripts/brains/waterplantbrain.lua#L46-L63) · [图入口](../../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L24-L31)
- `StandAndAttack` 仅在 `_stage == 3` 评估，并排在面向之前。节点没有传寻找新敌人的函数或追击时限，用当前 Combat 目标，可能先触发 `BattleCry`，持续期间会尝试转向并 `TryAttack`。有效目标、冷却、当前状态或距离可挡提交。海草没有移动组件，目标来自事件或同类分享。 [分支](../../../../raw/current/scripts/brains/waterplantbrain.lua#L52-L59) · [消费](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L79) · [实际攻击门](../../../../raw/current/scripts/components/combat.lua#L780-L795) · [试攻](../../../../raw/current/scripts/components/combat.lua#L829-L843) · [敌人入口](../../../../raw/current/scripts/prefabs/waterplant.lua#L188-L225) · [装配](../../../../raw/current/scripts/prefabs/waterplant.lua#L434-L484)
- 面向分支先取严格小于 10 的最近可见玩家，未传存活筛选。如果最先选中的带 `notarget`，该次返回空，未继续挑其他玩家。延续只检查引用有效、没有 `notarget` 且严格小于 15，状态图可旋转时才转向。开花时成功接管的面向或攻击会让常规喷粉继续等待。 [取人与留人](../../../../raw/current/scripts/brains/waterplantbrain.lua#L4-L18) · [玩家查找](../../../../raw/current/scripts/simutil.lua#L64-L90) · [水平距离](../../../../raw/current/scripts/entityscript.lua#L1433-L1441) · [面向消费](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55) · [分支排序](../../../../raw/current/scripts/brains/waterplantbrain.lua#L46-L65)

## 验证记录

- Steam build 26474873 静态核对派事件的优先级、现有目标和面向候选。未运行游戏或测同一更新内的燃烧、开花与喷粉事件顺序。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物行为树]]。
