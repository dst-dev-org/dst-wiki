---
title: 沙拉蝾螈状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查沙拉蝾螈的喷火范围与判伤帧、普通攻击的结算对象、同类争斗循环，以及成熟和退熟的提交点。
aliases: [SGfruitdragon, fruit_dragon, 沙拉蝾螈状态图, 沙拉蝾螈喷火帧, 沙拉蝾螈成熟动画]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/fruitdragon.lua, stategraphs/SGfruitdragon.lua, stategraphs/commonstates.lua, components/combat.lua, components/health.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沙拉蝾螈状态图

## 快速判断

- 野生[[reference/prefabs/fruitdragon|沙拉蝾螈]]挂 `SGfruitdragon`，内部名 `fruit_dragon`，初态 `idle`。同类争夺优先于成熟喷火选择。找家与追击的选项见[[reference/mechanisms/ai/fruitdragonbrain|行为树]]。 [挂载](../../../raw/current/scripts/prefabs/fruitdragon.lua#L461-L472)、[初态](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L409)、[事件分派](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L22-L32)

## 关键流程

| 路径 | 判定与执行 |
|---|---|
| 普通攻击 | `doattack` 要求存活且非忙，或处于非触电的 `hit`。有效同类事件目标去 `challenge_attack_pre`；其余只有成熟且 `fire_cd` 不存在时选喷火，否则普通攻击。普通攻击入态 `StartAttack`，第 22 帧尝试 `DoAttack`，第 28 帧撤 busy。正常分派未把事件目标传给普通攻击入态，因此执行读当时 combat 目标。 [分流](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L22-L32)、[攻击状态](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L126-L150)、[取当前目标](../../../raw/current/scripts/components/combat.lua#L1120-L1132) |
| 喷火 | 入态开始攻击计时，第 16 帧亮灯并隐藏影子。第 20 帧才重启 6 秒 `fire_cd`，以自身当时位置初筛半径 9，排 `fruitdragon` 与 `INLIMBO`，候选须带 `_health` 或 `canlight`。逐个复查严格小于 3 加该对象的物理半径；有生命且未死亡的对象尝试结算 25 基础即时火伤，有 `burnable` 且无 `fueled` 的对象另尝试点燃。第 37 帧关灯、恢复阴影和撤 busy；提前离态也会关灯恢复阴影。第 20 帧之前离态尚未设喷火专用冷却。 [标签](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L3-L4)、[喷火与退出](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L152-L205)、[伤害消费者](../../../raw/current/scripts/components/health.lua#L195-L230)、[距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[常量](../../../raw/current/scripts/tuning.lua#L3955-L3957) |
| 同类争斗 | 起手停步并 `StartAttack`，动画后进入随机 2～4 段循环。只有最后一段第 5 帧才调用 `DoAttack`，无显式目标且附带 0 伤害倍率，仍可发 `onattackother`，由宿主判输赢。循环动画完时战斗目标已无则进 `challenge_win`，还有目标且段数用完则收尾，否则继续。输挑战的图事件有触电／击退限制，可中断时例外；宿主清家和恐慌另走实体监听。 [起手与循环](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L208-L262)、[收尾](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L265-L326)、[输挑战图事件](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L51-L55)、[实体判输赢](../../../raw/current/scripts/prefabs/fruitdragon.lua#L128-L146)、[攻击事件](../../../raw/current/scripts/components/combat.lua#L1147-L1166) |
| 生熟转换 | 共用 `sleep` 与 `wake` 入口分别转给待退熟与待成熟分支。`do_unripen` 入态尝试退熟，再进睡眠循环，醒来事件可截去 `wake`。`do_ripen` 播完回空闲，提前离态也尝试 `MakeRipe`，仍看待成熟标志。热源、小睡时限和离屏直接转形见主体页。 [睡醒接线](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L371-L401)、[共用消费者](../../../raw/current/scripts/stategraphs/commonstates.lua#L1203-L1259)、[两次提交](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L76-L124)、[宿主门禁](../../../raw/current/scripts/prefabs/fruitdragon.lua#L178-L210) |

## 验证记录

- 源码审阅：Steam build 26474873 的分派、伤害和点火帧、同类争斗、变形提交和离态清理。
- 未覆盖：全部动作声效、通用触电与击退的组合和多人场景表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
