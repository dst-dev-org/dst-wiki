---
title: "触手状态图（SGtentacle）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查普通触手何时由探头进入抽打、连击第 7 和 17 帧的目标、受击中断与死亡掉落。"
aliases: ["SGtentacle", "普通触手状态图", "触手出土", "触手抽打帧"]
tags: [mechanism, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/tentacle.lua, stategraphs/SGtentacle.lua, stategraphs/commonstates.lua, components/combat.lua, components/health.lua, entityscript.lua, util.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 触手状态图（SGtentacle）

## 快速判断

[[reference/prefabs/tentacle-creatures|普通触手]]主模拟挂 `SGtentacle`。普通活体初始化进 `idle`，随后可出现地下隆起、探头、前摇和连续抽打。两次抽打均在结算时查 Combat 的当前目标。[[reference/stategraphs/SGtentacle_arm|小触手状态图]]另由接近组件触发。 [实装](../../../raw/current/scripts/prefabs/tentacle.lua#L108-L133) · [初始和图名](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L235-L238) · [共用初始态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2918) · [结算帧](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L149-L166)

## 地下待机、出土和连击

| 阶段 | 进态与后继 |
|---|---|
| `idle`／`rumble` | 均带 `idle`、`invisible` 与 `noelectrocute` 状态标签，各排 5 至不足 15 秒后切到另一态。`rumble` 播地下隆起，休眠停声，唤醒依记录恢复。两态收到带目标的 `newcombattarget` 都可进 `taunt`。 [新目标](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L16-L22) · [音效](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L28-L59) · [地下待机](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L65-L94) · [随机等待](../../../raw/current/scripts/util.lua#L547-L549) |
| `taunt`／`attack_pre` | 探头后，`taunt` 内严格超过 0.75 秒且 `TryAttack()` 通过才进前摇。普通 `TryAttack` 入口检查当前目标有效、冷却和距离等。失去目标时缩头回 `idle`。前摇入态调用 `StartAttack` 刷新冷却，动画结束后开始 `attack`。 [探头和前摇](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L97-L138) · [前摇冷却](../../../raw/current/scripts/components/combat.lua#L763-L768) · [试攻](../../../raw/current/scripts/components/combat.lua#L829-L843) · [可攻击门禁](../../../raw/current/scripts/components/combat.lua#L780-L795) |
| `attack`／`attack_post` | 以每轮 `attack` 入态为起点，第 7、17 帧分别无参调用 `DoAttack()`，各读当时的目标，仍受有效性和命中距离门禁。第 18 帧撤 `attack` 标签。动画队列播完只以当前目标引用是否存在来决定重进 `attack` 或转 `attack_post`，循环重进没有重复调用前摇的 `StartAttack`。收招动画结束后回 `idle`。 [连击与收招](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L142-L183) · [命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1092) · [执行时目标](../../../raw/current/scripts/components/combat.lua#L1120-L1153) |

## 中断与死亡

- 活体受击先尝试共用电击分支，未切出且没有 `hit` 或 `attack` 标签才进普通受击。连击第 18 帧撤标签后，普通受击可在队列播完前打断。`hit` 播完直接回 `attack`，这一步即使当前无目标也会执行。电击结束回 `attack`，解除冻结走共用的 `hit` 分支。 [受击与冻结入口](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L3-L15) · [攻击标签撤除](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L149-L156) · [受击和电击收尾](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L210-L233) · [解冻](../../../raw/current/scripts/stategraphs/commonstates.lua#L1271-L1273)
- 常规死亡由生命组件送 `death` 给共用状态图事件。`death` 入态卸碰撞并调用 `DropDeathLoot`，有留尸时存战利品，否则在自身位置直接掉落。留尸标志已立且死亡动画确实播完，才进 `corpse`。读入已有战利品等级的尸体另有共用加载分支。 [死亡事件](../../../raw/current/scripts/components/health.lua#L584-L610) · [共用分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) · [死亡态](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L187-L206) · [掉落与存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)

## 验证记录

- Steam build 26474873 静态核对地下待机、出土起手、两次攻击时间线及受击与留尸分支。未运行战斗或重放存档。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
