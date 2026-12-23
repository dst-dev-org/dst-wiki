---
title: "墨荒双手与犄角行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查双手与犄角何时让同伴先攻、会怎样围住或追击同一目标、如何同步攻击冷却及吞食期间怎样追踪。"
aliases: [shadowthrall_hands_brain, shadowthrall_horns_brain, 墨荒站位, 墨荒轮攻, 躁动行为树, 刮擦行为树, 墨荒待攻队形]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/shadowthrall_hands_brain.lua, brains/shadowthrall_horns_brain.lua, prefabs/shadowthrall_hands.lua, prefabs/shadowthrall_horns.lua, stategraphs/SGshadowthrall_hands.lua, stategraphs/SGshadowthrall_horns.lua, behaviourtree.lua, behaviours/chaseandattack.lua, components/combat.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 墨荒双手与犄角行为树

## 快速判断

- [[reference/prefabs/shadowthrall-hands-horns|两个墨荒主体]]分别装 `shadowthrall_hands_brain` 与 `shadowthrall_horns_brain`。根优先节点参数各为 0.5 秒，先算轮攻等待，再追打，末位绕生成点游荡。暗影憎恶的同注册召唤体在回调卸脑，以[[reference/stategraphs/SGshadowthrall-hands-horns|专用状态图]]执行攻击。[双手装载](../../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L333-L340) [犄角装载](../../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L319-L326) [双手树](../../../../raw/current/scripts/brains/shadowthrall_hands_brain.lua#L74-L100) [犄角树](../../../../raw/current/scripts/brains/shadowthrall_horns_brain.lua#L63-L93) [召唤卸脑](../../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L145-L168) [召唤犄角卸脑](../../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L125-L146)

## 等轮次、接近与追打

| 行为树 | 优先级与对象 |
|---|---|
| `shadowthrall_hands_brain` | 本图仍带 `running` 时直接认定轮到自己，跳过冷却和同伴时间比较。其余时候冷却未完就等待；若双方有攻击时间，同伴时间严格更早且战斗目标同一，则让该同伴优先。与犄角比较时，同伴当前战斗目标为空方以其 SG 已吞入对象后备。自身没有战斗目标时，站位和面向也可用犄角的吞入对象；这不会写入自己的战斗目标。[目标、轮攻与顺序](../../../../raw/current/scripts/brains/shadowthrall_hands_brain.lua#L16-L100) |
| `shadowthrall_horns_brain` | 跳跃标签关闭整段选择，即便节点名写的是 busy guard。其余先查自身冷却，再看双手或翼是否以同一战斗目标、记录时间更早，满足才为同伴让轮；对待敌人使用自己的当前战斗目标。[目标、轮攻与顺序](../../../../raw/current/scripts/brains/shadowthrall_horns_brain.lua#L16-L93) |

- 等轮时先向以目标为中心、半径 6 的队形方位靠拢（牵引参数 2／0.5），再按攻击距离加 2／减 2 牵引到目标，随后尝试面向。两道牵引成功会被转换为失败，等轮节点未占住优先级时仍可进通用追打。追打与等待 1 秒后的补派发并行；追打若先失败，并行当次跳过后项。轮攻比较只约束并行里的补派发，通用追打照走 `TryAttack`。补派发等完且无 `attack` 标签、轮到自己时直接发 `doattack`，跳过 `TryAttack` 的距离门。图仍检查非忙、目标有效及同伴未在攻击，犄角再以严格小于 4 选择拍击，其余距离走跳扑。末位围 `knownlocations.spawnpoint` 游荡，半径参数 6。[双手参数和选择](../../../../raw/current/scripts/brains/shadowthrall_hands_brain.lua#L5-L13) [双手队形和等待](../../../../raw/current/scripts/brains/shadowthrall_hands_brain.lua#L33-L48) [双手追打](../../../../raw/current/scripts/brains/shadowthrall_hands_brain.lua#L74-L100) [犄角队形和行动](../../../../raw/current/scripts/brains/shadowthrall_horns_brain.lua#L29-L93) [优先节点](../../../../raw/current/scripts/behaviourtree.lua#L606-L623) [并行失败流程](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) [通用追打](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L101) [攻击门](../../../../raw/current/scripts/components/combat.lua#L780-L842) [图的最后分发门](../../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L3-L29) [犄角分发门](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L11-L38)

## 冷却和队形何时写入

- 第一次进入冲跑主态，或犄角拍击第 14 帧／跳扑第 10 帧，写本体 `lastattack` 并开始自身冷却。续跑、相应收招或吐出帧调用同一助手，可重置冷却而不再写 `lastattack`。助手把持有战斗组件的已追踪同伴冷却改为该同伴原剩余值与 1 秒的较大值，有当前敌人时还对同伴尝试设同一目标；不是保证设敌成功。召唤态直接跳过该队伍助手。[双手助手](../../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L107-L156) [双手首次与续跑](../../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L391-L417) [犄角助手](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L212-L261) [犄角拍击](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L1002-L1023) [犄角跳扑](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L611-L622) [犄角吞吐](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L879-L925) [冷却组件](../../../../raw/current/scripts/components/combat.lua#L126-L144) [设敌门](../../../../raw/current/scripts/components/combat.lua#L471-L480)
- 敌人和至少一个同伴都存在时，先用敌人向本体的方位记下自身角度，只有一个同伴时给它相反的角度。两个同伴用 `+120°`／`−120°` 两个位，比较两种配法的转角差之和，取较小的配法，平手进入后支；失去所需引用时只清自身队形字段。普通出场入态写一次 `lastattack`；读档若本体没有该记录，收其已追踪且带图的伙伴，再随机给本体及这些伙伴写 `当前时间−序号`，以恢复让轮所需排序。[双手队形](../../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L132-L156) [犄角队形](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L237-L261) [出场记时](../../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L199-L209) [犄角出场记时](../../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L321-L331) [双手读档](../../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L102-L119) [犄角读档](../../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L96-L113)

## 验证记录

- Steam build 26474873 核实际装载、优先顺序、同目标判定、冷却及存档后还原排序。未实机验证连续吞食、三队同时重选或不同地形下的绕行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]]。
