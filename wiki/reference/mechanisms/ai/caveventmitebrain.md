---
title: "地热螨行为树（caveventmitebrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查地热螨的索敌、主动或受击缩壳、出壳与觅食。"
aliases: [caveventmitebrain, 地热螨行为树, 地热螨索敌, 地热螨为什么缩壳, 地热螨觅食]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/cave_vent_mite.lua, brains/caveventmitebrain.lua, behaviours/useshield.lua, behaviours/chaseandattack.lua, behaviours/wander.lua, components/combat.lua, components/childspawner.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 地热螨行为树（caveventmitebrain）

## 快速判断

[[reference/prefabs/cave_vent_mite|地热螨]]先试受惊、普通和电围栏三类惊慌，再试缩壳、追击、觅食和游荡。根重评参数 1 秒。实际壳标签与喷气由[[reference/stategraphs/SGcaveventmite|地热螨状态图]]结算。[挂载](../../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L164-L182)、[优先级](../../../../raw/current/scripts/brains/caveventmitebrain.lua#L59-L77)

## 索敌、缩壳和返回

- 选敌回调每 1 秒请求，搜索半径参数 8，目标带战斗、`character` 并通过 `CanTarget`。怪物仅在同时带 `player` 时允许。留敌的自身回调只要求有生命组件且还活着，外层 combat 仍查有效性、场景、战斗组件和可受击条件。缩壳未接管时，`ChaseAndAttack` 使用 16 秒参数，命中或落空会清计时起点。[索敌](../../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L16-L28)、[接线](../../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L164-L169)、[留敌外层](../../../../raw/current/scripts/components/combat.lua#L309-L343)、[参数](../../../../raw/current/scripts/tuning.lua#L9022)、[追击节点](../../../../raw/current/scripts/brains/caveventmitebrain.lua#L59-L75)、[时钟与超时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34)、[追击时长](../../../../raw/current/scripts/tuning.lua#L9042)
- `UseShield` 先挡死亡及忙碌且不可打断的状态。无 `shield_cooldown` 且无战斗目标时，专用判定主动缩壳 10 至不足 150 秒；否则通用判定仍可因累计受击量严格超过 25、承受火伤或尚在受惊时触发。已带壳的接管条件另看电击和出壳标签，飞来的投射物不启用专门的提前躲避。[专用缩壳](../../../../raw/current/scripts/brains/caveventmitebrain.lua#L11-L31)、[门禁与替代触发](../../../../raw/current/scripts/behaviours/useshield.lua#L79-L99)、[伤害累计](../../../../raw/current/scripts/behaviours/useshield.lua#L101-L123)、[实际接管](../../../../raw/current/scripts/behaviours/useshield.lua#L126-L152)、[数值](../../../../raw/current/scripts/tuning.lua#L9039-L9046)
- 节点要等距 `timelastattacked` 严格超过 5 秒、受惊结束且此时未承受火伤。若自定义缩壳期限仍在，也要等到该期限再发出壳事件。`attacked` 通过装备过滤后送入 `OnAttacked`，`hostileprojectile`、`firedamage` 和 `startfiredamage` 直接送入。非冻结时会更新受击计时并清自定义缩壳期限，投射物事件在关闭提前躲避时仍更新这两项。该节点运行中若进电击则失败。[事件监听](../../../../raw/current/scripts/behaviours/useshield.lua#L27-L40)、[出壳门限](../../../../raw/current/scripts/behaviours/useshield.lua#L54-L77)、[受击改表](../../../../raw/current/scripts/behaviours/useshield.lua#L101-L123)、[发出壳](../../../../raw/current/scripts/behaviours/useshield.lua#L154-L167)
- 不忙时可在半径 10 搜有效地面上的可食目标，物件存在时间严格大于蜘蛛食物延迟。游荡用 `knownlocations.home` 当锚，距该点严格超过 32 才返回。生成器接管会写家点，Brain 初始化完成也用当时位置写同一个键。树内无主动 `GOHOME` 入巢分支。[觅食与家点](../../../../raw/current/scripts/brains/caveventmitebrain.lua#L37-L57)、[行为树及重记](../../../../raw/current/scripts/brains/caveventmitebrain.lua#L59-L82)、[接管写家](../../../../raw/current/scripts/components/childspawner.lua#L457-L465)、[游荡返回](../../../../raw/current/scripts/behaviours/wander.lua#L86-L119)、[参数](../../../../raw/current/scripts/tuning.lua#L9042-L9044)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
