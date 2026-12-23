---
title: 考拉象状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查考拉象何时进警戒、攻击第几帧读取目标、受击如何打断，以及死亡掉落和尸体外观。
aliases: [SGkoalefant, 考拉象状态图, 考拉象攻击帧, 考拉象警戒动画]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/koalefant.lua, stategraphs/SGkoalefant.lua, stategraphs/commonstates.lua, behaviours/faceentity.lua, components/combat.lua, entityscript.lua, componentutil.lua, prefabs/corpses_defs.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 考拉象状态图

## 快速判断

- 两种[[reference/prefabs/koalefant|考拉象]]共用 `SGkoalefant`，图内名 `koalefant`。`init` 对普通活体进入 `idle`。警戒来源是[[reference/mechanisms/ai/koalefantbrain|行为树]]的 `FaceEntity`，攻击由 combat 事件切状态。 [两型接线](../../../raw/current/scripts/prefabs/koalefant.lua#L144-L179)、[图注册](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L199-L215)、[初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)、[警戒入口](../../../raw/current/scripts/behaviours/faceentity.lua#L16-L51)

## 关键流程

| 情况 | 状态、执行和中断 |
|---|---|
| 空闲与警戒 | `idle` 停止移动，2 至不足 4 秒的超时后按随机数选择吃草动画、叫唤或抖身。吃草态只播表现和声音，5 至不足 10 秒后回空闲。`FaceEntity` 可在有 idle 标签时引出 `alert`，它停移动，播放警戒起手及循环。 [空闲分支](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L36-L56)、[吃草与警戒](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L90-L117)、[面向消费](../../../raw/current/scripts/behaviours/faceentity.lua#L33-L54) |
| `doattack` | 活体且没有 `electrocute` 时进 `attack`，入口未要求非忙。入态 `StartAttack` 并停移动，播完前置与攻击动画队列回空闲。第 15 帧调用无显式目标参数的 `DoAttack()`，读取当时 combat 目标并过命中检查。 [攻击事件](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L11-L15)、[攻击帧](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L119-L141)、[目标与命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `attacked` | 对活体先尝试触电。未抢占且状态没有 `attack`、`electrocute`，并通过投射物受击恢复检查时才进入 `hit`。这条动画门禁和宿主自身仇恨回调分别处理。 [受击处理](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L17-L28)、[宿主仇恨](../../../raw/current/scripts/prefabs/koalefant.lua#L54-L65) |
| 死亡与尸体 | 死亡入态停移动，调用 `DropDeathLoot` 后移除碰撞器。动画播完后，仅在成尸门禁成立时进入共用尸体路径；出生物为 `koalefantcorpse` 时沿用这张图，尸体状态看 `meat_level` 选 `carcass` 动画。替换时从活体复制 Build 和已储存的死亡掉落。 [死亡态](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L143-L160)、[尸体动画](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L199-L213)、[入尸体态门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)、[储存掉落](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[复制外观和掉落](../../../raw/current/scripts/componentutil.lua#L1563-L1581)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1355-L1371) |

## 验证记录

- 源码审阅：Steam build 26474873 的宿主挂载、警戒、攻击与受击、死亡与尸体交接。
- 未覆盖：步态和音效全表、通用异常状态的所有交互及尸体采肉流程。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
