---
title: "可疑窥视者行为树（eyeofterror_minibrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查可疑窥视者在扑击时停止选行动、攻墙和追击优先级、食物候选与出生点游荡。"
aliases: ["eyeofterror_minibrain", "可疑窥视者行为树", "小眼球为什么追人", "可疑窥视者吃什么"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/eyeofterror_minibrain.lua", "prefabs/eyeofterror_mini.lua", "stategraphs/SGeyeofterror_mini.lua", "behaviours/chaseandattack.lua", "components/knownlocations.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 可疑窥视者行为树（eyeofterror_minibrain）

## 快速判断

[[reference/prefabs/eyeofterror_mini|可疑窥视者]]使用 `eyeofterror_minibrain`，两层优先级节点均传 0.5。宿主点名和普通索敌由本体组件处理，这棵树决定何时追击和找食。动作提交见[[reference/stategraphs/SGeyeofterror_mini|状态图]]。 [装配](../../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L164-L170) · [本体索敌](../../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L22-L82) · [优先树](../../../../raw/current/scripts/brains/eyeofterror_minibrain.lua#L34-L49)

## 优先级与食物条件

- 图带 `charge` 时整组行为让位。其余依次试惊慌、电围栏退避、攻墙、追击、找食、游荡。追击使用 `ChaseAndAttack(self.inst)`，这里未另设追击秒数或最大距离参数，目标仍受本体的留敌规则。 [根优先序](../../../../raw/current/scripts/brains/eyeofterror_minibrain.lua#L34-L49) · [图的扑击标签](../../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L120-L122) · [追击参数槽位](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) · [普通留敌](../../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L70-L75)
- 找食在非 `busy` 时查 20 内的对象，排 `outofreach`、`INLIMBO`。候选须过食者组件的 `CanEat`，且所在点对允许水面的通行查询有效。食性接受肉类和恐怖食物，找到候选才缓冲 `EAT`，动画第 22 帧重新由动作函数尝试进食。 [候选函数](../../../../raw/current/scripts/brains/eyeofterror_minibrain.lua#L11-L28) · [通行查询](../../../../raw/current/scripts/entityscript.lua#L1851-L1854) · [食性](../../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L84) · [食者装配](../../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L151-L153) · [动作帧](../../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L192-L198)
- 脑初始化完成后以当前位置的水平投影填 `spawnpoint`。如果已有该记录，保留原坐标。最后的 `Wander` 以此为锚，半径参数 25。 [游荡中心和初始坐标](../../../../raw/current/scripts/brains/eyeofterror_minibrain.lua#L30-L57) · [保留既有点](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73)

## 验证记录

- Steam build 26474873 静态核对整棵树的优先序、食物筛选和家点。未实机验证海面食物寻路及电围栏场景。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/boss-minions-index|首领随从行为树]]。
