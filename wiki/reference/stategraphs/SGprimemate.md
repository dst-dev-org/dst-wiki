---
title: "大副状态图（SGprimemate）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查大副第 9 帧近战、通用交互的补漏冷却、第 8 帧划船，以及跳水和溺水的库存门禁。"
aliases: ["SGprimemate", "primemate 状态图", "大副状态图", "大副划船", "大副跳水"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/primemate.lua", "stategraphs/SGprimemate.lua", "stategraphs/commonstates.lua", "stategraph.lua", "components/combat.lua", "components/inventory.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大副状态图（SGprimemate）

## 快速判断

[[reference/prefabs/powder-monkeys|大副]]挂 `SGprimemate`，内部图名 `primemate`，由 `init` 接到 `idle`。[[reference/mechanisms/ai/primematebrain|行为树]]提出补漏、追击、划船或弃船请求。对照[[reference/stategraphs/SGpowdermonkey|火药猴状态图]]，大副第 8 帧通过通用动作划船，第 9 帧从当前战斗目标结算近战。 [挂载](../../../raw/current/scripts/prefabs/primemate.lua#L375-L393) · [动作表](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L3-L16) · [图名](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L359-L366)

## 近战、补漏与划船

| 入口 | 状态与提交 |
|---|---|
| `doattack` | 要求活体且当前非 busy，进入通用 `attack` 并启动前摇。第 9 帧无参 `DoAttack()`，以帧到时的战斗目标尝试结算。有带武器组件的手持物才改用 `atk_weapon`。图的 `ATTACK` 动作表另写 `throw`，本图未定义该目的状态，通用切态会记无效状态并返回。常规追击的战斗事件明确进 `attack`。 [事件和动作表](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L3-L32) · [入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1436) · [战斗事件](../../../raw/current/scripts/components/combat.lua#L829-L851) · [当前目标结算](../../../raw/current/scripts/components/combat.lua#L1120-L1154) · [时间线](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L327-L366) · [无效切态](../../../raw/current/scripts/stategraph.lua#L529-L539) |
| `REPAIR_LEAK` 与其他通用交互 | 进 `action` 就尝试开 3 秒 `patch_boat_cooldown`，已有计时则保留。拾物、采集等共用此态也可触发冷却。等 `animover` 提交当前缓冲，补漏动作还要求对象带 `boat_leak` 和漏水组件。进食走 `eat`，离态再提交。 [动作映射](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L3-L16) · [计时与提交](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L94-L117) · [补漏实际动作](../../../raw/current/scripts/actions.lua#L4924-L4928) · [进食](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L166-L182) |
| `ROW` | 入态遇非桨手持物，代码把物品实体交给以槽位为键的 `Unequip`，随后调用 `GiveItem` 并清局部变量。局部变量没有桨时就创建并尝试装备标成私人的猴桨。第 8 帧提交缓冲划船，有船员组件就调用船员推进，桨的独立划船回调是缺该组件时的后备。第 13 帧只有音效。收到卸下桨的事件会清缓冲回待机，正常动画队列完毕也回待机。 [对手持物和帧的处理](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L120-L163) · [按槽卸下](../../../raw/current/scripts/components/inventory.lua#L1219-L1227) · [通用划船](../../../raw/current/scripts/actions.lua#L1357-L1381) |

`command` 和 `cheer` 也要活体且当前非 busy，分别转入挑衅和欢呼。受击使用通用反应器，传入 1 秒恢复参数。 [事件](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L18-L55) · [受击接线](../../../raw/current/scripts/stategraphs/commonstates.lua#L313-L321)

## 弃船与掉落

- 弃船缓冲使大副进入 `dive`，状态本身负责退场。第 10 帧暂改碰撞和速度，离态还原。动画结束时有视觉地面或平台就落地，否则溅水并直接移除。当前有库存且 `dropondeath` 为真才在移除前放落库存。 `onsink` 走同一库存门禁，另要求存活、当前非 drowning、且 `ShouldDrown`。 [动作表](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L12-L15) · [潜水及落地](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L203-L276) · [溺水](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L39-L48)
- 常规死亡事件走通用死亡状态，入态尝试掉战利品，死亡动画完毕接尸体。大副本体独立的死亡监听另生成诅咒饰品。弃船、溺水明确移除的分支只检查当时库存。 [实体监听](../../../raw/current/scripts/prefabs/primemate.lua#L389-L393) · [饰品](../../../raw/current/scripts/prefabs/primemate.lua#L275-L278) · [通用死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L372-L384) · [战利品](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1471) · [尸体接线](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L364-L366)

## 验证记录

- Steam build 26474873 静态核对事件、动作分派、补漏冷却、近战和划船的时间线、弃船、溺水与死亡。竞速大副、共享击退与尸体细节、未定义动作目的状态的实机表现未覆盖。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
