---
title: "嗡嗡蜜蜂行为树（beeguardbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查嗡嗡蜜蜂何时离队追击、冷却中闪避、按队形守位，以及敌友索敌的区别。"
aliases: [beeguardbrain, 嗡嗡蜜蜂行为树, 蜂王卫蜂队形, 守卫蜂追击, 蜂书蜜蜂索敌]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/beeguard.lua, brains/beeguardbrain.lua, behaviours/runaway.lua, behaviours/leash.lua, components/combat.lua, simutil.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 嗡嗡蜜蜂行为树（beeguardbrain）

## 快速判断

[[reference/prefabs/beeguard|嗡嗡蜜蜂]]先处理惊慌和电围栏，再尝试离队战斗、维持队形和游荡。敌友索敌由本体定时回调处理，动作入态后由[[reference/stategraphs/SGbeeguard|状态图]]结算。 [装配](../../../../raw/current/scripts/prefabs/beeguard.lua#L530-L553) · [根节点](../../../../raw/current/scripts/brains/beeguardbrain.lua#L92-L116)

## 离队、闪避和站位

- 惊慌和避电围栏的条件一成立就清上次追击记忆。没有指挥者、没有队形偏移、已有焦点引用时，均放行追击分支；这里对焦点只查引用非空，本体验证其有效性。其余情况下须有有效战斗目标且目标离指挥者严格小于 12；上次追击为真时门放宽到严格小于 15。未过门就尝试清当前战斗目标。 [记忆和追击门](../../../../raw/current/scripts/brains/beeguardbrain.lua#L35-L66) · [严格距离](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [阈值](../../../../raw/current/scripts/tuning.lua#L2602-L2604) · [本体校验焦点](../../../../raw/current/scripts/prefabs/beeguard.lua#L123-L133)
- 战斗分支先尝试冷却中闪躲，再追击攻击。闪躲从 3 内找可见、活着且有战斗／生命组件标签的玩家，或当前目标带 `bee` 的其它活体；排除 `bee`、玩家鬼魂与 `INLIMBO`。持续逃避中距离严格大于 6 会结束。 [闪躲门与目标](../../../../raw/current/scripts/brains/beeguardbrain.lua#L68-L90) · [树顺序](../../../../raw/current/scripts/brains/beeguardbrain.lua#L92-L113) · [运行中的停止](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L178)
- 有指挥者又有编队偏移时，按其当前位置加偏移作守位目标，牵引参数 0.5／0.5，牵引不执行时尝试背向指挥者。游荡以有偏移就加偏移的指挥者位置为中心参数，允许半径 8。若无指挥者，中心回调返回空。 [中心](../../../../raw/current/scripts/brains/beeguardbrain.lua#L14-L33) · [阵形门](../../../../raw/current/scripts/brains/beeguardbrain.lua#L73-L75) · [队形分支](../../../../raw/current/scripts/brains/beeguardbrain.lua#L105-L113) · [牵引判定](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29)

## 本体供给的战斗目标

- 友方必须仍有指挥者才在半径 5 里主动筛选候选，排除队友、蜂与伙伴，并按 PvP 是否允许玩家进入候选。敌方优先取有效焦点；已有目标却卡住时可换成近处正在攻击指挥者或同队士兵的生物，否则用最近玩家且要求平方距小于 225。保留目标时有效焦点优先，其余需能索敌且距离严格小于 40。 [友敌重选](../../../../raw/current/scripts/prefabs/beeguard.lua#L123-L206) · [友方半径](../../../../raw/current/scripts/tuning.lua#L6844-L6847)
- 受击时若施害者就是自己的指挥者，直接返回。其余情况尝试锁有效焦点或攻击者，再过战斗组件分享门。转告攻击者的基准半径是 20，春季乘 1.33 为 26.6。最多计 6 次活蜂的 `SuggestTarget` 返回真，接收方实际 `SetTarget` 仍可能拒绝。 [受击与受告筛选](../../../../raw/current/scripts/prefabs/beeguard.lua#L212-L228) · [分享和计数](../../../../raw/current/scripts/components/combat.lua#L188-L217) · [建议与设敌](../../../../raw/current/scripts/components/combat.lua#L232-L238) · [设敌门](../../../../raw/current/scripts/components/combat.lua#L471-L479) · [季节调整](../../../../raw/current/scripts/simutil.lua#L560-L562) · [倍率](../../../../raw/current/scripts/tuning.lua#L433)

## 验证记录

- Steam build 26474873 静态核对追击记忆、队形、闪躲和本体索敌入口。未运行游戏或测寻路、电围栏避让及多人 PvP 的目标顺序。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/boss-minions-index|首领随从行为树]]。
