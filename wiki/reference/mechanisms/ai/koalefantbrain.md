---
title: 考拉象行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查考拉象为何先盯人再逃、什么时候追击以及何时围着盐砖游荡。
aliases: [koalefantbrain, 考拉象行为树, 考拉象怎么逃跑, 考拉象怎么反击, 考拉象盯着玩家, 考拉象盐砖]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [brains/koalefantbrain.lua, brains/braincommon.lua, prefabs/koalefant.lua, behaviours/faceentity.lua, behaviours/runaway.lua, behaviours/chaseandattack.lua, behaviourtree.lua, components/timer.lua, entityscript.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 考拉象行为树

## 快速判断

- 两种[[reference/prefabs/koalefant|考拉象]]都用 `koalefantbrain`。惊慌与电围栏惊慌最先，追击排在面向与撤离之前。未选中这些分支时，可面向玩家、围盐砖活动或普通游荡。 [安装](../../../../raw/current/scripts/prefabs/koalefant.lua#L140-L150)、[根优先级](../../../../raw/current/scripts/brains/koalefantbrain.lua#L36-L51)
- 受击时目标来自实体 combat 回调。警戒、受击时的动画打断和攻击帧见[[reference/stategraphs/SGkoalefant|考拉象状态图]]。 [受击接线](../../../../raw/current/scripts/prefabs/koalefant.lua#L54-L65)

## 关键流程

根优先节点周期为 0.25 秒。执行较高节点时会让低优先分支等下一次重评。 [根](../../../../raw/current/scripts/brains/koalefantbrain.lua#L36-L51)、[优先重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L638)

| 决策 | 条件与行为 |
|---|---|
| 追击 | `ChaseAndAttack` 时限参数 6 秒。攻击或未命中事件会重置该节点的追击计时。是否建立目标和维持目标由 combat 与宿主条件决定。 [时限](../../../../raw/current/scripts/brains/koalefantbrain.lua#L8)、[节点](../../../../raw/current/scripts/brains/koalefantbrain.lua#L39-L43)、[计时重置与启动](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L42)、[宿主索敌](../../../../raw/current/scripts/prefabs/koalefant.lua#L54-L65) |
| 面向后撤离 | 不找盐时，`FaceEntity` 取严格小于 14 的最近可见活玩家。最近玩家带 `notarget` 时，本次无候选。面向开始后，超过 0.5 秒的本次更新直接成功，即使原玩家此时已失效、变为 `notarget`、超距，或考拉象开始找盐。尚未超过 0.5 秒的更新才检查原目标有效、无 `notarget`、距离严格小于 20 且仍不找盐。面向成功后，`RunAway` 另在半径 6 内找可见且无 `notarget` 的 `character`，可以选到不同对象。与撤离对象距离严格超过 12 时停止并成功，无撤离候选则本序列失败。 [面向候选](../../../../raw/current/scripts/brains/koalefantbrain.lua#L12-L30)、[分派](../../../../raw/current/scripts/brains/koalefantbrain.lua#L41-L47)、[最近玩家](../../../../raw/current/scripts/simutil.lua#L64-L90)、[面向超时检查顺序](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)、[通用扫描](../../../../raw/current/scripts/simutil.lua#L31-L42)、[撤离选目标](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L155)、[撤离结束](../../../../raw/current/scripts/behaviours/runaway.lua#L157-L182) |
| 面向、舔盐与游荡 | 前一序列失败后，另一 `FaceEntity` 使用同样的选人与保留条件，持续检查目标。其后 `AnchorToSaltlick` 可查半径 20 的可用盐砖，围砖游荡。`ShouldSeekSalt` 要求已有 `_brainsaltlick` 引用和 `timer` 组件，且 `salt` 剩余不足 16 秒。没有 `salt` 计时条目时，取不到的剩余值按 0 计算，此时也可阻止面向。盐砖锚点节点停止后清引用与放置监听。普通 `Wander` 无指定归家点。 [次序](../../../../raw/current/scripts/brains/koalefantbrain.lua#L42-L49)、[找砖、计时与清理](../../../../raw/current/scripts/brains/braincommon.lua#L8-L79)、[找盐门禁](../../../../raw/current/scripts/brains/braincommon.lua#L46-L50)、[取剩余时间](../../../../raw/current/scripts/components/timer.lua#L95-L102)、[搜索数值](../../../../raw/current/scripts/tuning.lua#L3275-L3277) |

## 验证记录

- 源码审阅：Steam build 26474873 的共同装配、追击、面向、撤离和盐砖锚点。
- 未覆盖：寻路对船与水边的实机表现、通用 Panic 和电围栏的全部来源。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
