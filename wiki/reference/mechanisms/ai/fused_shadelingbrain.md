---
title: "熔合暗影行为树（fused_shadelingbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查熔合暗影的索敌原点、保敌范围、跳扑与追打优先级，以及绝望螨的计时追踪。"
aliases: [fused_shadelingbrain, 熔合暗影行为树, 熔合暗影怎么索敌, 熔合暗影跳扑, 绝望螨追踪, 绝望螨实际驱动]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/fused_shadelingbrain.lua, behaviours/chaseandattack.lua, behaviours/leash.lua, behaviourtree.lua, prefabs/fused_shadeling.lua, prefabs/fused_shadeling_bomb.lua, stategraphs/SGfused_shadeling.lua, components/combat.lua, components/entitytracker.lua, entityscript.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 熔合暗影行为树（fused_shadelingbrain）

## 快速判断

[[reference/prefabs/ruins-shadelings|熔合暗影]]由战斗组件重选和保留目标，行为树先看是否已在跳扑，再决定要不要开始跳、追打、回出生点或游荡。绝望螨的追踪由计时器回调接入移动。出手与跳跃帧见[[reference/stategraphs/SGfused-shadelings|状态图]]。 [实装行为树](../../../../raw/current/scripts/prefabs/fused_shadeling.lua#L235-L243) · [树根](../../../../raw/current/scripts/brains/fused_shadelingbrain.lua#L37-L54) · [绝望螨计时](../../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L255-L285)

## 目标如何进入行为树

- 熔合暗影每 3 秒尝试重选。已有目标且水平距自身严格小于当前攻击距时（本体基准为 2），重选回调直接返回；否则有门户引用就以门户为中心，无引用用自身，从范围 18 找可见、有 `_combat` 且带 `character` 或 `monster` 的候选，排 `INLIMBO`、`shadow_aligned` 并通过 `CanTarget`。受到攻击还会把施害者交 `SetTarget`，仍受战斗组件赋目标门槛。留敌回调另要求目标到记录出生点的水平距严格小于 18，缺出生点则用自身位置。 [三处目标接口](../../../../raw/current/scripts/prefabs/fused_shadeling.lua#L32-L81) · [战斗配置](../../../../raw/current/scripts/prefabs/fused_shadeling.lua#L191-L196) · [设敌门](../../../../raw/current/scripts/components/combat.lua#L459-L480) · [攻击距求值](../../../../raw/current/scripts/components/combat.lua#L1014-L1020) · [搜索可见性](../../../../raw/current/scripts/simutil.lua#L31-L42) · [数值](../../../../raw/current/scripts/tuning.lua#L7701-L7710)

## 跳扑、追打与回程

1. 优先级节点参数为 0.5 秒。若图有 `jumping`，顶部等待挡住后面的同级选择；跳扑外才往下。发起跳扑要求已有目标、普通攻击未冷却且没有 `jump_cooldown`。若已记出生点，目标到出生点不得超过 18；目标到本体的水平距离平方还须严格大于 24.99 且小于 100.01。通过后把当时目标的位置送出，图另查非忙再入态。保敌回调的出生点边界为严格小于 18，和跳扑自身的门不同。 [跳扑与根](../../../../raw/current/scripts/brains/fused_shadelingbrain.lua#L14-L54) · [等待回调](../../../../raw/current/scripts/behaviourtree.lua#L242-L253) [等待成功时让出优先级](../../../../raw/current/scripts/behaviourtree.lua#L411-L423) · [水平距离](../../../../raw/current/scripts/entityscript.lua#L1432-L1450) · [图门](../../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L21-L25)
2. 跳扑未占优先级时追打，节点参数 20 秒、25 距离与 2 次攻击。启动先校验现有目标，运行时收到 `onattackother` 或 `onmissother` 都计一次并清追击时钟。普通攻击进未命中分支会发后者，通过命中及反冲检查后会在实际伤害结算前发前者，最终零伤也可计数。后续攻击尝试失败时再起计时；累计 2 次通知后清目标，追距达到 25 或计时严格超 20 秒可放弃。后备为拉回出生点，距该点至少 20 开始，回到不超过 3 判成功；末位以出生点为游荡中心、范围参数 20。 [追打及后备](../../../../raw/current/scripts/brains/fused_shadelingbrain.lua#L37-L54) · [两种通知与计数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) [启动校验](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64) [放弃门](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L114) · [通知的分支](../../../../raw/current/scripts/components/combat.lua#L1147-L1166) [后续伤害结算](../../../../raw/current/scripts/components/combat.lua#L1192-L1218) · [牵引](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) [牵引边界](../../../../raw/current/scripts/behaviours/leash.lua#L39-L60)

## 绝望螨的计时追踪

- `setexplosiontarget` 收到非空对象会替换追踪项。对象移除时追踪组件清记录；已记录时追踪回调直接读它的位置，无记录才在自身范围 18 选可见候选。这个搜索要求 `_combat` 且有 `character` 或 `monster`，另排 `INLIMBO`、暗影阵营、FX、装饰、`noattack`、`notarget`、`NOCLICK`、玩家鬼魂。没有目标则在水平距 5 处取随机方向的临时目的点。 [设置和重找](../../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L85-L90) [搜索与目的点](../../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L142-L162) · [追踪移除监听](../../../../raw/current/scripts/components/entitytracker.lua#L21-L37) · [范围](../../../../raw/current/scripts/tuning.lua#L7710)
- 正常出场结束时恢复暂停的第一次追踪计时，之后每 0.3 秒重算一次；螨的步速参数为 5.5。以水平距严格大于 0.75 为发移动指令的门，并用 `max(0.75, 目标物理半径)` 从目的点沿来路向外偏移。进入 0.75 内的周期只跳过这次新指令，回调未调用停步，也未因此缩短引信。 [恢复计时](../../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L58-L78) · [移动门和续时](../../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L145-L174) · [步速](../../../../raw/current/scripts/tuning.lua#L7712-L7715)

## 验证记录

- Steam build 26474873 同版核对熔合暗影的实装行为树及战斗回调、绝望螨实际计时移动。未运行游戏，未覆盖导航网格路线、模拟帧和计时同拍、客户端表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]]。
