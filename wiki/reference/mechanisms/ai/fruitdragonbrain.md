---
title: 沙拉蝾螈行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查沙拉蝾螈输掉争斗后的逃离、追击限距、怎样跟随移动热源，以及在热源旁夜间游荡的范围。
aliases: [fruitdragonbrain, 沙拉蝾螈行为树, 沙拉蝾螈跟热源, 沙拉蝾螈争斗逃离]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/fruitdragon.lua, brains/fruitdragonbrain.lua, behaviours/runaway.lua, behaviours/chaseandattack.lua, behaviours/follow.lua, behaviours/faceentity.lua, behaviours/wander.lua, behaviourtree.lua, components/entitytracker.lua, components/inventoryitem.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沙拉蝾螈行为树

## 快速判断

- 野生[[reference/prefabs/fruitdragon|沙拉蝾螈]]挂 `fruitdragonbrain`，树读取宿主设置的 `panicing` 和 `home`。找热源、保留目标和睡醒成熟有独立的宿主回调；执行状态见[[reference/stategraphs/SGfruitdragon|状态图]]。 [挂载和找热源](../../../../raw/current/scripts/prefabs/fruitdragon.lua#L461-L476)、[输挑战](../../../../raw/current/scripts/prefabs/fruitdragon.lua#L128-L132)、[根](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L41-L69)

## 关键流程

| 优先分支 | 条件与行动 |
|---|---|
| 惊慌和输挑战撤离 | 通用惊慌和电围栏惊慌在前。`panicing` 计时存在时，尝试在半径 10 内找可见、非 `NOCLICK` 的 `fruitdragon`，离当前威胁严格大于 15 时停止；搜到的可以是另一个同类。 [优先级及范围](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L7-L12)、[逃离分支](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L41-L48)、[字符串标签筛选](../../../../raw/current/scripts/behaviours/runaway.lua#L4-L17)、[搜索可见性](../../../../raw/current/scripts/simutil.lua#L31-L42)、[开始和停止](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179) |
| 当前目标追击 | 比找家和游荡优先。`ChaseAndAttack` 没有最大追击时间参数，第三参数 12 是与当时目标的放弃距离，平方距离达到 144 时放弃。宿主自身保留同类目标另有更短的 6 距离等门禁。 [节点](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L41-L50)、[参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10)、[运行和限距](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64)、[放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115)、[同类判据](../../../../raw/current/scripts/prefabs/fruitdragon.lua#L77-L85)、[同类距离](../../../../raw/current/scripts/tuning.lua#L3929) |
| 热源可移动 | `home` 若是物品，先用其整个持有链的顶层所有者判断有无 locomotor，没有所有者时仍查 `home`。可移动时先跟随真实热源引用，参数 0、4、4.5；无法跟随时可尝试面向，保留面向要求目标仍等于当前热源引用。 [可移动和面向](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L14-L33)、[子树](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L50-L56)、[通用跟随](../../../../raw/current/scripts/behaviours/follow.lua#L90-L117)、[面向检查](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54) |
| 围热源游荡 | 无更优先的移动热源分支时，夜里优先围 `home` 以 4 为范围参数，否则用 8。无家或这些节点无法执行时，还有不指定中心的游荡。根的重评周期为 0.25 秒。 [游荡距离](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L10-L15)、[分支与周期](../../../../raw/current/scripts/brains/fruitdragonbrain.lua#L58-L69)、[基础范围](../../../../raw/current/scripts/tuning.lua#L3942)、[重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L638) |

## 验证记录

- 源码审阅：Steam build 26474873 的恐慌撤离、追击放弃参数、家实体引用和围热源游荡。
- 未覆盖：背包容器的所有热源、实际寻路与通用 Panic 来源。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
