---
title: "穴居猴状态图（SGmonkey）"
created: "2026-11-22"
updated: "2026-12-20"
type: "stategraph"
summary: "查穴居猴何时提交偷窃或回家、投掷与近战的出手帧，以及进食离态和粪便弹体结算。"
aliases: ["SGmonkey", "穴居猴状态图", "穴居猴扔粪便", "穴居猴攻击帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/monkey.lua, prefabs/monkeyprojectile.lua, brains/monkeybrain.lua, stategraphs/SGmonkey.lua, stategraphs/commonstates.lua, stategraph.lua, actions.lua, components/combat.lua, components/weapon.lua, components/projectile.lua, components/childspawner.lua, entityscript.lua, tuning.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 穴居猴状态图（SGmonkey）

## 快速判断

[[reference/prefabs/monkey|穴居猴]]的两种形态共用 `SGmonkey`。图内名为 `monkey`，初态 `init` 接到 `idle`。普通或梦魇 Brain 决定何时请求动作和装何武器，图处理动作提交与攻击时序。 [工厂](../../../raw/current/scripts/prefabs/monkey.lua#L492-L493) [换脑](../../../raw/current/scripts/prefabs/monkey.lua#L264-L303) [初态接线](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L253-L256)

## 缓冲动作与攻击

| 入口 | 执行与中断 |
|---|---|
| 回家、拾取、偷窃、采摘、收成 | `GOHOME`、`PICKUP`、`STEAL`、`PICK`、`HARVEST` 共用无 `busy` 标签的 `action`，第 25 帧尝试执行当时的缓冲动作，提前切态会跳过该帧。回家到穴居猴桶时还要经桶的出巢登记检查。偷窃候选和失效门见[[reference/mechanisms/ai/monkeybrain#跟随与捣乱|普通穴居猴的捣乱分支]]。 [映射](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L3-L12) [动作帧](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L82-L104) [归家执行](../../../raw/current/scripts/actions.lua#L2957-L2972) [归家登记](../../../raw/current/scripts/components/childspawner.lua#L701-L715) |
| 进食 | `EAT` 进 `eat`。第 8 帧开始排四次进食声，真正尝试 `PerformBufferedAction` 在离态，因此提前打断也会尝试届时仍有的缓冲动作。 [进食图](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L106-L131) [离态顺序](../../../raw/current/scripts/stategraph.lua#L529-L540) [缓冲动作](../../../raw/current/scripts/entityscript.lua#L1687-L1705) |
| 战斗事件 | 活着且不忙时处理 `doattack`。事件目标缺失或无效进空闲，有效且水平平方距离不超过 `MONKEY_MELEE_RANGE² + 1`（默认 10）进共用近战，其它走投掷。近战入态调用 `StartAttack`，第 17 帧无参 `DoAttack()`，武器和目标按出手时的战斗组件读。 [选择](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L25-L38) [近战入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444) [近战帧](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L217-L225) [出手读取](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [默认近距](../../../raw/current/scripts/tuning.lua#L2418-L2424) [水平距离](../../../raw/current/scripts/entityscript.lua#L1432-L1440) |
| 投掷 | 缓冲 `ATTACK` 也可直接映射到 `throw`。投掷入态没粪便就请求切回空闲，当前函数仍继续停步和播投掷动画。留在投掷态才在第 14 帧无参 `DoAttack()`，状态本身不调用 `StartAttack`，也不切手持武器。 [缓冲映射](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L3-L12) [投掷](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L160-L187) [出手读取](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |

## 粪便飞行与结算

普通脑在有粪便并针对玩家时尝试装备发射器。发射器基础伤害 0，射程参数 17。武器先回调尝试从库存扣一份粪便，然后生成 `monkeyprojectile`，扣除结果不影响这次生成尝试。弹体命中后，若解析到有战斗组件的攻击者，通用投射物先调用它的 `DoAttack`，弹体若已失效就跳过专用回调。专用命中回调给有理智组件的目标扣小额理智、生成粪便、另派 0 伤害的 `attacked` 并移除弹体。落空也生成粪便并移除弹体。生成的粪便有有效目标便向其抛出，其余按弹体位置落地再查地面。 [投掷分支](../../../raw/current/scripts/brains/monkeybrain.lua#L298-L308) [发射器和扣弹尝试](../../../raw/current/scripts/prefabs/monkey.lua#L66-L85) [武器调值](../../../raw/current/scripts/tuning.lua#L2418-L2424) [战斗调用](../../../raw/current/scripts/components/combat.lua#L1185-L1188) [生成顺序](../../../raw/current/scripts/components/weapon.lua#L123-L145) [通用命中](../../../raw/current/scripts/components/projectile.lua#L236-L266) [专用命中与落空](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L12-L49) [弹体配置](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L77-L85)

## 验证记录

- 源码审阅为 Steam build 26474873，覆盖选择攻击、当前缓冲与提交帧、离态和发射消耗。
- 游戏未运行。未验证动画资源长度、音频时长及多次物理过渡的实机表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
