---
title: 钢羊行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查钢羊何时把喷吐换成近战、何时停战避开角色，以及黏住状态和冷却怎样参与分派。
aliases: [spatbrain, 钢羊行为树, 钢羊什么时候吐鼻涕, 钢羊黏住后攻击, 钢羊为什么逃跑]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/spat.lua, brains/spatbrain.lua, stategraphs/SGspat.lua, behaviours/chaseandattack.lua, behaviours/runaway.lua, behaviours/faceentity.lua, behaviourtree.lua, components/pinnable.lua, components/combat.lua, entityscript.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 钢羊行为树

## 快速判断

- [[reference/prefabs/spat|钢羊]]在主模拟挂 `spatbrain`，战斗分支先验当前战斗目标、可黏性与冷却，再换武器并追击。周期索敌和受击改目标由 `combat` 回调单独驱动。 [Brain 与 SG](../../../../raw/current/scripts/prefabs/spat.lua#L267-L290)、[目标回调](../../../../raw/current/scripts/prefabs/spat.lua#L62-L88)、[根分支](../../../../raw/current/scripts/brains/spatbrain.lua#L73-L95)
- 喷吐选目标用 `pinnable:IsValidPinTarget()`。到[[reference/stategraphs/SGspat|状态图]]的执行帧才尝试伤害或发射，弹体命中时再由 `Stick()` 检查实际黏住条件。 [候选](../../../../raw/current/scripts/brains/spatbrain.lua#L31-L67)、[可黏判据](../../../../raw/current/scripts/components/pinnable.lua#L93-L99)、[实际出手](../../../../raw/current/scripts/stategraphs/SGspat.lua#L178-L233)、[弹体命中](../../../../raw/current/scripts/prefabs/spat.lua#L313-L328)

## 关键流程

根按 0.25 秒重评，先跑通用惊慌和电围栏惊慌，再按近战、喷吐、撤离、面向和游荡顺序。战斗节点吃同一个 `combat.target`，两个装备子分支都先要求 combat 已过攻击冷却。 [根顺序](../../../../raw/current/scripts/brains/spatbrain.lua#L73-L95)、[开打门禁](../../../../raw/current/scripts/brains/spatbrain.lua#L31-L67)、[优先节点](../../../../raw/current/scripts/behaviourtree.lua#L582-L638)

| 分支 | 选择及副作用 |
|---|---|
| 近战 | 目标有 `pinnable` 时，只要 `IsValidPinTarget()` 为假就可选近战，例如已经黏住、不可黏或刚脱困。目标无该组件时才要求严格小于 4。近战武器尚未装备时先调用 `ResetCooldown`，再尝试装备；空手也走这个顺序，重置时尚未获知装备结果。 [近战分支](../../../../raw/current/scripts/brains/spatbrain.lua#L15-L48)、[严格距离](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[状态判据](../../../../raw/current/scripts/components/pinnable.lua#L93-L99)、[脱困宽限](../../../../raw/current/scripts/tuning.lua#L435-L437) |
| 喷吐 | 需要已有目标、带 `pinnable`、`IsValidPinTarget()` 为真且无战斗冷却。候选要求目标可黏、未黏住、已过脱困宽限，之后尝试装备 `Snotbomb` 并追击。弹体命中时，`Stick()` 仅要求可黏、可见，且生命组件不存在或目标未死。已黏住和脱困宽限都不在 `Stick()` 的门禁里。 [喷吐门禁与装备](../../../../raw/current/scripts/brains/spatbrain.lua#L57-L67)、[候选判据](../../../../raw/current/scripts/components/pinnable.lua#L93-L99)、[根追击](../../../../raw/current/scripts/brains/spatbrain.lua#L79-L86)、[弹体与黏住](../../../../raw/current/scripts/prefabs/spat.lua#L313-L343)、[Stick 门禁](../../../../raw/current/scripts/components/pinnable.lua#L110-L135) |
| 撤离及面向 | 未进入以上战斗节点时，先尝试逃开半径 6 内可见、带 `character` 或 `monster` 且无 `notarget`、`playerghost` 的对象，距该对象严格大于 9 时结束。再尝试面向严格小于 14 的最近可见活玩家，保持时才检查目标有效、非 `playerghost`、非 `notarget` 且严格小于 20。 |

撤离依赖 `FindEntity` 的可见性筛选，优先于面向；没有行为树里对其他目标的常规追击兜底，相关代码块仍处于注释。两个实际追击节点都用 6 秒参数，成功攻击事件和失手事件会重置追击时钟，达到时限时行为节点放弃当前目标。 [撤离和面向门禁](../../../../raw/current/scripts/brains/spatbrain.lua#L11-L29)、[根末尾](../../../../raw/current/scripts/brains/spatbrain.lua#L79-L95)、[可见性](../../../../raw/current/scripts/simutil.lua#L31-L42)、[最近玩家](../../../../raw/current/scripts/simutil.lua#L64-L81)、[撤离实现](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L182)、[面向状态](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)、[6 秒参数](../../../../raw/current/scripts/brains/spatbrain.lua#L7)、[追击重置](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34)、[超时放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115)

## 验证记录

- 源码审阅：Steam build 26474873 的行为树接线、持武器分装、可黏与冷却门禁、逃离和追击。
- 未覆盖：船岸寻路、已中弹状态下全部仇恨事件组合、通用惊慌的全部消费者。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
