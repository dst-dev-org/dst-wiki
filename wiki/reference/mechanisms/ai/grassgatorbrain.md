---
title: "草鳄鱼行为树（grassgatorbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查草鳄鱼何时追击、逃离角色和观察玩家，以及水中游荡如何使用树干坐标。"
aliases: [grassgatorbrain, 草鳄鱼行为树, 草鳄鱼逃跑, 草鳄鱼回树, 草鳄鱼追人]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/grassgator.lua, brains/grassgatorbrain.lua, behaviours/chaseandattack.lua, behaviours/runaway.lua, behaviours/faceentity.lua, behaviours/wander.lua, brains/braincommon.lua, components/sleeper.lua, components/combat.lua, simutil.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 草鳄鱼行为树（grassgatorbrain）

## 快速判断

[[reference/prefabs/grassgator|草鳄鱼]]通常先惊慌或追击，再逃离角色、面向玩家与游荡。`diving` 会挡住整支常规树，深水搬迁接在[[reference/stategraphs/SGgrassgator|草鳄鱼状态图]]里。外层和内层优先节点的重评参数都是 0.25 秒。[挂载](../../../../raw/current/scripts/prefabs/grassgator.lua#L227-L239)、[树根与顺序](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L48-L66)

## 追击、逃离与回游

- 主体受击时尝试设攻击者为目标，并向活着的非玩家同类分享。半径基础为 30，受春季倍率调整，最多计五次 `SuggestTarget` 返回真。此工厂设置的留敌判据引用 `KOALEFANT_CHASE_DIST`，严格小于 30。追击节点在逃离前，使用 6 秒超时参数，命中或落空事件会清计时起点。[受击及留敌](../../../../raw/current/scripts/prefabs/grassgator.lua#L36-L47)、[接线](../../../../raw/current/scripts/prefabs/grassgator.lua#L183-L190)、[留敌常量](../../../../raw/current/scripts/tuning.lua#L956)、[严格比较](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[分享预算](../../../../raw/current/scripts/components/combat.lua#L187-L217)、[追击参数](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L8-L14)、[计时重置](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34)、[重开和超时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114)
- 逃离搜索半径参数为 8，匹配可见且有 `character`、无 `notarget` 的目标，距威胁严格大于 14 时成功。逃离成功后尝试面向玩家，之后还有一个普通面向节点。两者实际调用选人回调时，未到寻盐条件才查距鳄不足 10 的最近可见活玩家，再拒绝 `notarget`。若尚无 `facetarget` 计时，即使没有合格候选也会开 3 秒。留住面向目标要求对象有效、不需寻盐、无 `notarget`、计时仍在且距鳄不足 12，实际转向还要 `canrotate`。逃离序列中的面向节点一旦运行超过 0.5 秒，会在复查这些条件前返回成功。普通面向没有该超时出口。[逃离与观察顺序](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L51-L62)、[目标与计时](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L11-L33)、[逃离执行](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179)、[可见匹配](../../../../raw/current/scripts/simutil.lua#L31-L42)、[玩家候选](../../../../raw/current/scripts/simutil.lua#L64-L89)、[寻盐条件](../../../../raw/current/scripts/brains/braincommon.lua#L46-L50)、[进入与选人](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L30)、[超时、留人和转向](../../../../raw/current/scripts/behaviours/faceentity.lua#L33-L54)
- 处在非可视地面时，游荡节点才尝试取记录的 `home`。有坐标且距它严格超过 26 才走回游分支。可视地面上或缺坐标时，从当前位置选方向游荡。这棵树没有 `GOHOME` 的入巢动作。睡眠测试另要求默认睡眠条件且没有距鳄不足 14 的可见玩家。有距鳄不足 10 的可见玩家可提前唤醒。两次玩家搜索都未传活体筛选。[游荡坐标](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L39-L46)、[游荡节点](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L48-L66)、[距离参数](../../../../raw/current/scripts/brains/grassgatorbrain.lua#L8-L9)、[树冠常量](../../../../raw/current/scripts/tuning.lua#L6353)、[游荡返回与择向](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)、[睡醒条件](../../../../raw/current/scripts/prefabs/grassgator.lua#L23-L34)、[默认睡醒测试](../../../../raw/current/scripts/components/sleeper.lua#L94-L111)、[可见性及距离](../../../../raw/current/scripts/simutil.lua#L159-L172)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
