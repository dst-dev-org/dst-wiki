---
title: "螨地爬状态图（SGwagdrone_rolling）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查螨地爬滚动冲撞何时结算，固定形态何时连线，以及损坏、自修与关机门。"
aliases: [SGwagdrone_rolling, 螨地爬状态图, 螨地爬旋转冲撞, 螨地爬固定连线, 螨地爬损坏自修]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wagdrone_rolling.lua, prefabs/wagdrone_common.lua, prefabs/wagdrone_laserwire.lua, stategraphs/SGwagdrone_rolling.lua, components/health.lua, components/combat.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 螨地爬状态图（SGwagdrone_rolling）

## 快速判断

[[reference/prefabs/wagdrone|螨地爬]]从 `off_idle` 开始，跑动图实际对对象结算工作和冲撞。固定图负责接线时点，电束载体自己的战斗组件结算电伤。下文的自修是敌对机生命恢复，友方核心维修详见主体页。决定走向和回弹路径的是[[reference/mechanisms/ai/wagdrone_rollingbrain|螨地爬行为树]]。[[reference/stategraphs/SGwagdrone_flying|黄莺状态图]]也收同一组启停和退场事件，它的攻击由垂直落下的电球结算。 [图注册](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L1321) · [开启脑](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L778-L785) · [工作范围入口](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L161-L193) · [电束战斗组件](../../../raw/current/scripts/prefabs/wagdrone_laserwire.lua#L286-L296)

## 开关机和滚动冲撞

- `activate` 到达且未标记退场时清关机意图，从 off 直接启动或在忙时记待启动。离开 `off_idle` 恢复碰撞、给脑并开灯；`turnon` 第 8 帧撤 `noattack` 并允许受击打断。浮在水上收到 `deactivate` 直接切关机空闲；其它情况若固定则先变回移动形态，忙碌或损坏则记待关机。`off_idle` 关闭脑，并让未退场残骸可锤。 [启动、关机和退场门](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L66-L117) · [关机空闲及启动](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L740-L807)
- 移动事件拒绝已标退场、定置、损坏或 off。启动滚动第 7 帧开始推加速，第 12 帧开碰撞扫描表并关角色碰撞。正常进 `run` 继续带表每次更新扫描；进 `run_stop` 时有旧表则暂时继续，第 3 帧清表，第 4 帧开角色碰撞，提前离态也还原。 [移动入口](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L35-L49) · [起步和滚动](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L897-L1003) · [停步](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L1006-L1048)
- 扫描用半径 4 的标签宽筛。结算时距目标须严格小于 1 加目标物理半径，同注册碰撞则用 2；表内按对象设置短时间隔。可工作的砍树请求 1.5 工作量，冻结矿物请求 0.5，普通矿物只在随机小于 0.5 时尝试。打蜡或事件物可弹回。锤拆分支按行动者的阵营分流，友方只弹回，未收编的机体对草、木、墙或其他材质分别请求 2、1.5、1 和 0.5 工作量。工作量提交即计一次，是否真的破坏目标由工作组件决定。 [扫描和工作表](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L151-L264) · [回弹、减速和耐久](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L356-L401)
- 工作分支未消费候选时，同型且正滚动可撞回，采摘候选另走采摘。其余单位经友方敌意过滤后，带 `hardarmor` 的目标会让螨地爬回弹并开 0.5 秒间隔；只有过存活、可索敌和概率门才尝试常规伤害，否则冻着且仍可索敌时可单发零伤害 `attacked`。普通可索敌活体直接尝试攻击，基础值 50。工作、普通出手、硬甲概率出手或冻结硬甲的零伤事件均按尝试计数，采摘和硬甲纯回弹没有加次数。本轮若有 `finiteuses` 就合并扣除。 [剩余候选分流](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L289-L354) · [合并扣用量](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L398-L399) · [伤害和反弹概率](../../../raw/current/scripts/tuning.lua#L8698-L8703)

## 固定、电束和损坏

- 定置过渡第 8 帧质量归零、第 9 帧加 `stationary`、第 20 帧加 `canconnect` 并接线、第 21 帧允许打断。转回移动形态入态先断线，第 11 帧撤定置、第 13 帧还原质量 80。定置空闲也会在前态没有可接线标志时接线。 [定置](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L836-L880) · [定置空闲](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L1055-L1072) · [回到滚动](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L1261-L1317)
- 接线先拆自己原有的线，再遍历半径 15 内所有非自身且有 `canconnect` 的螨地爬。每对水平距至少 4 的机体在中点创建 `wagdrone_laserwire_fx`，双方共存同一引用，任何一方断线会删载体并撤两边。任一采样点宽筛返回候选，就把轮询改为每 2 帧。候选过有效性、在场及旧冷却门后，线段距严格小于 0.1 加目标半径才进入窄筛。走到窄筛内就会在这一段末尾写 1 秒冷却，即使因死亡或战斗门未出手也会写。基础值 30，电免疫时先用半值，实际伤害仍走战斗组件电系规则。 [建线和拆除](../../../raw/current/scripts/prefabs/wagdrone_rolling.lua#L71-L100) · [移除接线](../../../raw/current/scripts/prefabs/wagdrone_rolling.lua#L209-L214) · [电束命中及频率](../../../raw/current/scripts/prefabs/wagdrone_laserwire.lua#L127-L176) · [电束参数](../../../raw/current/scripts/tuning.lua#L8706-L8707) · [电系规则](../../../raw/current/scripts/components/combat.lua#L1196-L1218)
- 受击或 `minhealth` 时，生命到最低值且还没坏就切当前形态的损坏态。损坏态关闭脑，损坏空闲未退场时按每秒 5 生命回满，满值才进修复。损坏空闲收到 `deactivate` 还会把生命设满，触发修复并保留后续关机请求。移动修复第 19 帧开放受击；固定修复第 25 帧开放受击，若还不能连线则重新接线。退场时关闭再生并淡出。 [受击与最低值](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L50-L65) · [滚动损坏及修复](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L573-L694) · [固定损坏及修复](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L1128-L1241) · [恢复值](../../../raw/current/scripts/tuning.lua#L8698-L8701)

## 验证记录

- Steam build 26474873 静态核对起停、滚动工作和攻击、定置接线以及自修。未实测船上碰撞、瞬时碰撞顺序或两道电束同时命中的效果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。

