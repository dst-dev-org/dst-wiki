---
title: "一角鲸状态图（SGgnarwail）"
created: "2026-11-22"
updated: "2026-12-20"
type: "stategraph"
summary: "查一角鲸怎样在刺船、挑衅和撞击间分流，以及开刺、撞击、造浪、抛物和咬食的提交时点。"
aliases: ["SGgnarwail", "一角鲸状态图", "一角鲸刺船时序", "一角鲸抛物帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/gnarwail.lua, stategraphs/SGgnarwail.lua, components/combat.lua, components/map.lua, entityscript.lua, ocean_util.lua, util.lua, tuning.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 一角鲸状态图（SGgnarwail）

## 快速判断

[[reference/prefabs/gnarwail|一角鲸]]主模拟装 `SGgnarwail`，从 `init` 进空闲。船袭角由图生成后用本体页所述的事件和计时接管。 [挂载](../../../raw/current/scripts/prefabs/gnarwail.lua#L567-L569) [初态](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L881-L889) [角接管](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L315-L340)

## 刺船、挑衅与撞击

| 入口 | 目标与结算 |
|---|---|
| `doattack` 分流 | 要求活着、事件目标有效，且不忙或带 `hit` 而非电击。目标有平台时，检查到船心平方距离严格小于「攻击距离参数加最大船半径」的平方再加 0.5。有领袖只挑衅，断角且无领袖走撞击前摇，其余刺船。无平台的目标在水平距离严格小于 10 时走撞击。挑衅播完回出水。 [筛选与分流](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L8-L46) [调值](../../../raw/current/scripts/tuning.lua#L5128-L5133) [挑衅](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L785-L808) |
| 刺船 | `boat_attack` 入态开始冷却，缓存目标、船、船心和艇内随机位置，等 2.5 秒。目标仍有效且原船有效、未死时，用船心位移平移缓存刺点，目标换船不会换掉原船。目标失效便取消攻击并原位出水。目标仍有效但原船失效或已死也会取消，若缓存点为海洋地块且无视觉地面，可先移过去再出水。 [缓存与失败](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L224-L284) [前摇值](../../../raw/current/scripts/tuning.lua#L5132-L5136) |
| 刺船入刺 | `finish_boat_attack` 入态立即造角。缓存目标仍有效且到刺点严格小于 1.5 时，以船袭角为来源尝试 50 伤害；有船壳生命组件及生命组件的有效船另收到扣 20 生命的请求。把鲸的存档记给角后移除鲸。本体离开潜水前摇时恢复物理启用。 [船体和目标结算](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L306-L340) [伤害](../../../raw/current/scripts/tuning.lua#L5116-L5118) [刺点及船损](../../../raw/current/scripts/tuning.lua#L5132-L5136) |
| 撞击与潜游 | 撞击前摇入态有目标才开冷却，等动画长度加 0.75 秒，只有缓存目标仍有效，且它的点位是未被视觉地面或平台遮盖的海面，才尝试找可游偏移，找不到偏移也可继续撞击。目标失效或仍在船面则从前摇转出水。另有移动事件直入撞击的分支，不经过这个前摇门：非潜游且要开始移动或换走跑意图时，断角且有战斗目标就向前，否则有严格远于 12 的目的地就向该点。撞击态第 33 帧尝试攻击届时有效战斗目标，第 36 帧尝试六道[[reference/prefabs/wave_med|攻击浪]]并清电机覆盖；浪实际落点仍受通用地面门限。离态还原走速和旧跑速，恢复 `scarytocookiecutters`。 [移动分流](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L48-L73) [前摇判定](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L343-L390) [海面调用](../../../raw/current/scripts/entityscript.lua#L1856-L1859) [海面定义](../../../raw/current/scripts/components/map.lua#L105-L109) [命中及波参数](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L87-L97) [过程与离态](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L392-L434) [无参取当前敌](../../../raw/current/scripts/components/combat.lua#L1120-L1132) [波落点](../../../raw/current/scripts/ocean_util.lua#L30-L71) |

## 抛物、吃食与露出

- 抛物前摇等潜水动画长度加 1.3 秒，入后段时要求原物有效、仍想抛且处于无船遮盖的海面，并找到可游偏移，才移身并标记抛物成功前摇。第 19 帧重新查目标有效及海面，才调用本体抛掷，届时不再复查 `WantsToToss`。没有偏移或目标失败走露出演出。该态第 6 帧解除 `noattack` 和 `noelectrocute`，正常出水态也同帧解除。 [前摇](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L515-L562) [门禁与第 19 帧](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L564-L629) [海面定义](../../../raw/current/scripts/components/map.lua#L105-L109) [正常出水](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L116-L137)
- 普通 `EAT` 在第 17 帧尝试执行当前缓冲，离态也尝试执行；前一调用已经消费的动作不会在离态重复。玩家喂食回调直接进入同一 `eat` 来播放表现。正常播完给咀嚼态传入 2 至不足 4 的随机参数。每轮减 1，有正余量才重入。 [两入口](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L3-L22) [执行和咀嚼](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L436-L493) [参数抽样](../../../raw/current/scripts/util.lua#L551-L553) [喂食回调](../../../raw/current/scripts/prefabs/gnarwail.lua#L214-L229)

## 验证记录

- Steam build 26474873 静态核对目标门、换体、攻击帧、抛物和取食。
- 未运行游戏。未回放潜水过程中同帧换目标、湖岸物理与冻结动画。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
