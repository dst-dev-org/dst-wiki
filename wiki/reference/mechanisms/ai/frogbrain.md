---
title: "青蛙行为树（frogbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查青蛙追击、入夜或入冬归塘，以及普通青蛙和明眼青蛙何时游荡。"
aliases: [frogbrain, 青蛙行为树, 青蛙追击, 青蛙归塘, 明眼青蛙不睡]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/frog.lua, prefabs/pond.lua, brains/frogbrain.lua, behaviours/chaseandattack.lua, behaviours/wander.lua, components/childspawner.lua, components/combat.lua, tuning.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 青蛙行为树（frogbrain）

## 快速判断

两种[[reference/prefabs/frog|青蛙]]共用 `frogbrain`。根的重评周期参数是 0.25 秒，先试惊慌和电围栏惊慌，再试追击、归家、游荡，最后尝试在空闲时站定。舌击与归家动作的提交见[[reference/stategraphs/SGfrog|青蛙状态图]]。[挂载](../../../../raw/current/scripts/prefabs/frog.lua#L156-L173)、[节点顺序](../../../../raw/current/scripts/brains/frogbrain.lua#L31-L49)

## 选敌、归家与游荡

- 实体每隔 3 秒运行的选敌回调在活着且未被睡眠组件判为睡着时才搜索。两种蛙的搜索半径参数都是 4，候选要可见、带战斗和生命标签、存活、有库存并通过 `CanTarget`。普通蛙排除鱼人，明眼蛙还排除月亮阵营。受击另外尝试设攻击者为目标，并以基础半径 30 分享给活着的蛙，春季倍率修正半径，最多计五次 `SuggestTarget` 返回真。[周期和选敌](../../../../raw/current/scripts/prefabs/frog.lua#L59-L77)、[重选接线](../../../../raw/current/scripts/prefabs/frog.lua#L169-L175)、[可见筛选](../../../../raw/current/scripts/simutil.lua#L31-L42)、[普通与变体距离](../../../../raw/current/scripts/tuning.lua#L1486-L1489)、[明眼蛙距离](../../../../raw/current/scripts/tuning.lua#L7989-L7994)、[受击](../../../../raw/current/scripts/prefabs/frog.lua#L88-L91)、[分享预算](../../../../raw/current/scripts/components/combat.lua#L187-L217)
- 追击使用现有战斗目标，节点传入 8 秒超时参数，没有额外的放弃距离参数。命中或落空事件都会清计时起点，后续无法发起攻击时才重记，经过时间严格超过 8 秒才走这项超时。[追击传参](../../../../raw/current/scripts/brains/frogbrain.lua#L12-L13)、[追击入口](../../../../raw/current/scripts/brains/frogbrain.lua#L31-L38)、[追击参数与事件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L34)、[重计与超时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114)
- 非白天或冬季会竞争归家节点，只有 `homeseeker.home` 有效才构造归家动作。塘蛙在接管时得到家实体和坐标，池塘离开白天也会主动请求子代归家。普通蛙没有 `knownlocations.home` 才会在夜间通过睡眠测试。普通蛙的游荡节点限非夜，明眼蛙不受这个昼夜门槛。游荡用已记家点判断是否超过 20，没有记录则从当前位置择方向。[家园与昼夜](../../../../raw/current/scripts/brains/frogbrain.lua#L15-L25)、[归家和游荡门禁](../../../../raw/current/scripts/brains/frogbrain.lua#L36-L46)、[游荡参数](../../../../raw/current/scripts/brains/frogbrain.lua#L7-L10)、[绑定家园](../../../../raw/current/scripts/components/childspawner.lua#L457-L469)、[池塘请求](../../../../raw/current/scripts/prefabs/pond.lua#L278-L293)、[睡眠测试](../../../../raw/current/scripts/prefabs/frog.lua#L79-L86)、[游荡回归边界](../../../../raw/current/scripts/behaviours/wander.lua#L86-L102)、[方向选择](../../../../raw/current/scripts/behaviours/wander.lua#L110-L129)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
