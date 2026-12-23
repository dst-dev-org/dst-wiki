---
title: "巨钳与蟹兵行为树（crabkingclawbrain／crabking_mobbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查巨钳何时扫击、绕船或绕开帝王蟹，以及蟹卫和蟹骑士的惊慌、残血船跳离、追敌与游荡。"
aliases: [crabkingclawbrain, crabking_mobbrain, 巨钳行为树, 蟹卫行为树, 蟹骑士行为树, 巨钳绕船, 蟹兵弃船, 炮塔有没有行为树]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/crabkingclawbrain.lua, brains/crabking_mobbrain.lua, brains/braincommon.lua, prefabs/crabking_claw.lua, prefabs/crabking_mob.lua, prefabs/crabking_cannontower.lua, behaviours/leashandavoid.lua, behaviours/doaction.lua, behaviours/chaseandattack.lua, components/locomotor.lua, stategraphs/SGcrabkingclaw.lua, stategraphs/SGcrabking_mob.lua, stategraph.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 巨钳与蟹兵行为树（crabkingclawbrain／crabking_mobbrain）

## 快速判断

- 巨钳先出手，不能出手再按目标所在平台绕船或接近。蟹卫与蟹骑士先处理惊慌和弃船，再追击、游荡。加农炮塔无 Brain，选船和射击在[[reference/prefabs/crabking-combat-parts#加农炮塔的布置船体与弹道|加农炮塔的布置、船体与弹道]]。[巨钳优先树](../../../../raw/current/scripts/brains/crabkingclawbrain.lua#L67-L96) [蟹兵优先树](../../../../raw/current/scripts/brains/crabking_mobbrain.lua#L54-L72) [炮塔任务和装配](../../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L280-L329)

## 巨钳出手、绕船和游荡

1. `crabkingclawbrain` 的 `AttackTarget` 要求不在攻击冷却且已有目标，目标与巨钳距离不超过攻击范围 4.1 时先面向目标，再造 `ATTACK` 缓冲动作交给状态图。该动作进攻态本身不会自动传目标为进态参数；挥击按朝向扫弧，实际攻击见[[reference/stategraphs/SGcrabking-combat-parts#巨钳出水扫击与下潜|巨钳出水、扫击与下潜]]。[动作提交](../../../../raw/current/scripts/brains/crabkingclawbrain.lua#L19-L36) [行为派发](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L42) [动作目的态](../../../../raw/current/scripts/stategraphs/SGcrabkingclaw.lua#L71-L75) [进态调用](../../../../raw/current/scripts/stategraph.lua#L430-L455) [范围常量](../../../../raw/current/scripts/tuning.lua#L5389-L5392)
2. 追击目标在平台上时取船心朝目标方向、距船心 `hull 半径 + 1` 的圆周点，只有距巨钳平方距离 >1 才有绕船候选。节点起步上限用 1、归圈用 1.5；随后通用贴近节点以目标世界位置为中心，距离 ≥3 才进入、至 ≤5 可完成。两者都步行，进入移动后若有效首领比目的地更近且方向差严格 <45°，路线改到首领侧面约 5 的偏移点。[圆周点及树参数](../../../../raw/current/scripts/brains/crabkingclawbrain.lua#L11-L17) [选点和优先级](../../../../raw/current/scripts/brains/crabkingclawbrain.lua#L38-L87) [避让和距离判断](../../../../raw/current/scripts/behaviours/leashandavoid.lua#L12-L56) [边界](../../../../raw/current/scripts/behaviours/leashandavoid.lua#L64-L91)
3. 前面均无事可做就以 `spawnpoint` 为中心在半径 2 内游荡。出生点来自初始化完成时的位置记忆，巨钳宿主的选敌和传送回退见[[reference/prefabs/crabking-combat-parts#巨钳召唤寻敌与清理|巨钳召唤、寻敌与清理]]。[游荡及记忆](../../../../raw/current/scripts/brains/crabkingclawbrain.lua#L78-L94) [Prefab 实装](../../../../raw/current/scripts/prefabs/crabking_claw.lua#L161-L191)

## 蟹兵惊慌、离船和追敌

1. `crabking_mobbrain` 两形态共用。优先级从火伤、月火或作祟惊慌，到电围栏惊慌，再到弃船。自身当前平台的生命 ≤2 时，按蟹兵相对船心的方向每 22.5° 试一个点，最多 16 次；落脚候选用船安全半径扣自身物理半径、0.3 及 0.5 后取至少 1，检查同方向两倍半径处有没有平台。取首个外侧探点无平台的方向向内圈候选派发 `ABANDON`，16 次均不合格时不生成弃船动作。[惊慌门](../../../../raw/current/scripts/brains/braincommon.lua#L87-L107) [弃船采样和优先级](../../../../raw/current/scripts/brains/crabking_mobbrain.lua#L9-L63) [蟹兵共用装配](../../../../raw/current/scripts/prefabs/crabking_mob.lua#L138-L169)
2. 弃船动作把内圈点交给移动；进入 `dive` 时按实际当前平台与位置重新定向，跳后按地面／平台或落水分流。其后 `ChaseAndAttack` 以 8 秒为追击超时参数，按节点的追击计时判断严格 >8 时放弃；没有当前目标可通过此节点之外的 Prefab 重选回调获得。最后在初始化写下的 `home` 周围半径 32 游荡。[移动派发](../../../../raw/current/scripts/components/locomotor.lua#L1093-L1099) [跳离目的态](../../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L50-L53) [跳离结算](../../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L446-L505) [追击超时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L115) [参数](../../../../raw/current/scripts/tuning.lua#L5419-L5423) [归点和顺序](../../../../raw/current/scripts/brains/crabking_mobbrain.lua#L44-L70)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核两棵已装配行为树的节点顺序、范围和失败门、避让、弃船及状态图目的态。未逐一展开通用惊慌、寻路和船跳算法。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/boss-minions-index|首领随从行为树]]。
