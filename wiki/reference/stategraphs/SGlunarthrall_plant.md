---
title: "致命亮茄与藤蔓状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查致命亮茄的近身范围攻击、疲惫和冻结，以及钻地藤蔓的出土、伤害、回退与清理。"
aliases: ["SGlunarthrall_plant", "SGlunarthrall_plant_vine", "致命亮茄状态图", "致命亮茄范围攻击", "钻地藤蔓状态图", "钻地藤蔓出土"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lunarthrall_plant.lua", "stategraphs/SGlunarthrall_plant.lua", "stategraphs/SGlunarthrall_plant_vine.lua", "components/combat.lua", "components/health.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 致命亮茄与藤蔓状态图

## 快速判断

[[reference/prefabs/lunarthrall-plant|致命亮茄]]装配 `SGlunarthrall_plant`，藤蔓末端与藤节装配 `SGlunarthrall_plant_vine`。本体靠战斗重选、定时任务与事件发指令，末端靠 `ChooseAction` 与状态动画回调。虚影靠近和附着的执行帧见[[reference/stategraphs/SGlunarthrall_plant_gestalt|入侵型虚影状态图]]。 [本体驱动](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L475-L523) · [藤节装配](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L612-L630) · [末端装配](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L819-L864)

## 本体出场、反击和冻结

- 寄生完成进入 `spawn`，第 50 帧撤掉 `noelectrocute`，播完转待机。存活受击先尝试共用电击，随后只有非忙时进 `hit`；疲惫时播疲惫受击动画并回当时的休息或唤醒阶段，平常进入 `hit` 会立刻走 `attack`。 [出场](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L88-L107) · [受击分派](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L54-L67) · [受击状态](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L110-L147)
- 本体第 4、5、6 帧反复扫描自身周围，半径基准 4 加目标物理半径，距离取严格小于。对通过目标门的实体先写本次攻击去重表，再尝试伤害和发击退；骑手在本轮也会把坐骑标为已处理。后两帧能扫到新进范围的目标，已入表者即使伤害尝试未结算也不重试。 [攻击帧](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L150-L176) · [扫描、距离与顺序](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L6-L51) · [战斗命中门](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- 藤蔓死亡耗尽配额时由本体任务进 `tired_pre`、`tired_wake`，归醒后直接去 `attack`。任务在冻结时撤掉；冻结或解冻过渡向仍存活藤蔓同步 `sync_frozen` 或 `sync_thaw`，正常离开相关阶段会清冰层表现，向存活藤蔓转 `hit`。本体死亡的掉落在 Prefab 回调先执行，图上的 `death` 重播死亡动画、撤物理碰撞。 [疲惫任务](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L224-L275) · [冻结任务](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L180-L194) · [冻结与解冻](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L300-L386) · [死亡装配与图](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L196-L217) [死态](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant.lua#L179-L188)

## 藤蔓推进、扫击与撤退

- 末端读取母株目标。离仍有效活目标严格 `<3` 且冷却空闲才发 `doattack`，否则朝目标前进时按五点检测地面，必要时沿已有藤节回头。普通移进、回退和破土要求可打断或非忙；收到攻击事件时，已出土才进攻击，地下先走相应破土转换。出土第 7 帧开放打断并撤电击保护，收回第 11 帧加 `noattack` 并熄火。 [末端判断](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L633-L699) · [事件门](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L117-L173) · [出土与收回](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L207-L274) · [距离与冷却](../../../raw/current/scripts/tuning.lua#L7673-L7683)
- 末端攻击入态开始 2 秒冷却，第 10 帧响声，第 17 帧按当时位置扫描半径参数 4 内符合标签的战斗实体，再分别尝试 `DoAttack`。受击且在攻击模式会额外转为躲避 1 到不足 4 秒。无有效活目标时回退；末端连续待机计时到 2 秒则设为撤退，退完藤节直接 `Remove()`，由本体返回配额。 [攻击](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L277-L306) · [标签](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L97-L104) · [受击和退场事件](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L825-L852) · [回退](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L633-L648) [撤退指令](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L733-L737) [回退终点](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L39-L54) [待机计时](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L179-L204)
- 末端死亡或移除时沿名册从尾部给藤节错开 0.1 秒安排消退。母株 `killvines` 遍历名册并调用末端 `Health:Kill()`，末端同步死亡监听又从同一名册删条目，若同一名册实际有多个末端，单趟可能跳过移到前一槽位的条目。 [母株清理](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L224-L284) · [末端清理监听](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L841-L853) · [逐节消退](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L739-L757) · [强杀](../../../raw/current/scripts/components/health.lua#L529-L536) [死亡事件](../../../raw/current/scripts/components/health.lua#L566-L592) · [事件调用](../../../raw/current/scripts/entityscript.lua#L1312-L1335)

## 验证记录

Steam 26474873 静态回源。帧点来自图的时间线，实际命中、骑乘击退和同期多藤清理未在实机演练。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/lunar-creatures-index|月灵与裂隙生物状态图]]。
