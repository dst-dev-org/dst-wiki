---
title: "火药猴测试状态图的挂载边界"
created: 2026-12-12
updated: 2026-12-20
type: stategraph
summary: "区分正式图与未见挂载的测试图，查投掷分支和离态提交。"
aliases: [SGpowdermonkey_test, 火药猴测试图, powdermonkey_test]
tags: [mechanism, state-machine, actions, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGpowdermonkey_test.lua, prefabs/powdermonkey.lua, prefabs/corpses.lua, prefabs/corpses_defs.lua, stategraphs/SGpowdermonkey.lua, stategraphs/commonstates.lua, tuning.lua, components/combat.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 火药猴测试状态图的挂载边界

## 快速判断

- 职责与适用：测试图名 `powdermonkey_test`，初态 `idle`。本版 scripts 的 Lua 文件精确查 `SGpowdermonkey_test` 与 `powdermonkey_test` 并核对动态挂图入口，未见原版宿主挂载。以下测试分支按代码描述。[图定义](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L264)
- 优先使用：查 [[reference/prefabs/powder-monkeys|火药猴]] 的实际行为见 [[reference/stategraphs/SGpowdermonkey|正式状态图]]。`powder_monkey` 远端在挂图前返回，主模拟加载 `SGpowdermonkey`。尸体数据表的 `sg` 也指向正式图。[分端](../../../raw/current/scripts/prefabs/powdermonkey.lua#L256-L258) · [挂图](../../../raw/current/scripts/prefabs/powdermonkey.lua#L325-L330) · [注册](../../../raw/current/scripts/prefabs/powdermonkey.lua#L358) · [尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L942-L946) · [读取](../../../raw/current/scripts/prefabs/corpses.lua#L768)
- 重要副作用：测试图 `ATTACK` 直接映射 `throw`，`doattack` 事件才按距离选态。[分派](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L5-L39)
- 修改边界：正式图 `ATTACK` 进 `attack`，第 14 帧优先对当时带目标的攻击缓冲出手并清缓冲，否则无参出手。[正式分派](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L13-L24) · [正式时间线](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L513-L524)

## 关键流程

### 测试图的出手条件与目标

`doattack` 要求存活且非 `busy`。事件数据中的目标缺失或无效就转 `idle`，有效时按距离平方是否不大于 `MONKEY_MELEE_RANGE² + 1` 分流。本版常量为 3，故阈值为 10，范围内进 `attack`，其余进 `throw`。这里只把状态名交给 `GoToState`。[判断](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L30-L39) · [参数](../../../raw/current/scripts/tuning.lua#L2421)

- 通用 `attack` 入态调 `StartAttack`，本图第 17 帧无参调用 `DoAttack`。投掷态带 `throwing/busy` 等标签，走到第 14 帧也无参调用。两处都由战斗组件取执行时的当前目标。[通用态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1421-L1440) · [近战](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L238-L245) · [投掷](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L164-L186) · [取目标](../../../raw/current/scripts/components/combat.lua#L1120-L1129)
- `throw` 直接调用 `inst.HasAmmo(inst)`。若该方法存在且返回假，先转 `idle`，原入态函数却没有提前返回，后面仍会尝试停步和播放 `throw`。因此看到动画也不能据此判断投掷态的第 14 帧会执行。[入态](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L167-L175)

### 测试图的交互与清理

`ROW`、`STEAL`、`HAMMER` 等都走 `action`，`animover` 先清理设施目标，再尝试提交缓冲动作并回待机，离态关 `make` 声。`EAT` 则在 `eat.onexit` 才尝试提交，提前切态也会走该回调，仍需当时存在缓冲。[交互](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L87-L101) · [进食](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L108-L131) · [提交](../../../raw/current/scripts/entityscript.lua#L1687-L1713)

`idle` 在动画结束时若战斗目标带 `player`，有 5% 机会进 `taunt`。该态第 8 帧排出捶胸声任务，动画结束回待机。图尾另接入步行、睡眠、战斗、冻结及跳跃等公共状态。[待机](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L48-L79) · [挑衅](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L137-L159) · [公共状态](../../../raw/current/scripts/stategraphs/SGpowdermonkey_test.lua#L191-L262)

## 验证记录

- Steam build 26797476 核对原版活体与尸体装配、两图动作分派、测试图目标取值和离态处理。
- 未覆盖外部宿主提供的弹药方法、通用睡眠及跳跃后续时序。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
