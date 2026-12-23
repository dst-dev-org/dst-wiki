---
title: "小惊吓状态图（SGsmallghost）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查小惊吓何时执行专用玩具拾取、循环指路、显身和退场，以及如何接收幽灵玩耍邀约。"
aliases: ["SGsmallghost", "小惊吓状态图", "小惊吓拾取动画", "小惊吓消失动画"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGsmallghost.lua", "prefabs/smallghost.lua", "prefabs/ghost.lua", "prefabs/lost_toys.lua", "actions.lua", "brains/smallghostbrain.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 小惊吓状态图（SGsmallghost）

## 快速判断

[[reference/prefabs/smallghost|小惊吓]]挂载 `SGsmallghost`，内部名 `ghost`，初始状态 `appear`。普通幽灵与大惊吓挂载另一份[[reference/stategraphs/SGghost|SGghost]]。 [[reference/mechanisms/ai/smallghostbrain|小惊吓行为树]]选择要接近的玩具和提示点。 [小惊吓挂载](../../../raw/current/scripts/prefabs/smallghost.lua#L531-L532) · [共享名与初始态](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L331) · [普通幽灵挂载](../../../raw/current/scripts/prefabs/ghost.lua#L83-L90)

## 拾取与方向提示

| 入口 | 状态与真正结算 |
|---|---|
| `PICKUP` | 入 `pickup` 缓存入态目标。第 3 帧仅播欢叫，动画完成先调用 `PerformBufferedAction`，随后单独检查缓存目标有效并调用 `PickupToy`。常规动作查行动者库存与目标物品栏组件，小惊吓的任务玩具不具备这条路径所需装配。专用拾取仍可消费登记目标，自己重查任务集合。 [动作映射](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L5-L9) · [拾取状态](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L160-L188) · [常规动作门禁](../../../raw/current/scripts/actions.lua#L894-L905) · [玩具组件](../../../raw/current/scripts/prefabs/lost_toys.lua#L82-L94) · [专用拾取](../../../raw/current/scripts/prefabs/smallghost.lua#L287-L322) |
| `JUMPIN` | 映射 `hint`。首次入态时若领队有对话组件可发提示。等待当前动画播完才读 `is_hinting`。标志仍为真时重入 `hint` 并抑制重复台词，否则清缓冲动作回空闲。这条状态自身不执行常规跳入动作。 [动作映射](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L5-L9) · [结束检查](../../../raw/current/scripts/brains/smallghostbrain.lua#L77-L98) · [指路循环](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L252-L285) |

## 显身、消失和邀约

- `appear` 第 7 帧发声与台词，结束按 `questing` 进普通或先经过悲伤动画。`disappear` 结束只调用传入回调，墓碑的离远路径借它安排移出场景。`dissipate` 与正常任务的 `quest_finished` 在各自动画完成后发送 `detachchild` 并移除。主动放弃的 `quest_abandoned` 播悲伤，结束回空闲。 [显身](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L84-L106) · [消失与消散](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L110-L156) · [任务终止](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L212-L248) · [离远回调](../../../raw/current/scripts/prefabs/smallghost.lua#L270-L277)
- 收到幽灵玩耍邀约时要求任务玩具集合不存在或为空、邀约者有效且没有待玩目标。可在空闲时立即重入空闲，取队列进 `play`，届时若目标仍有效才朝向它。 [邀约与队列](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L18-L31) · [空闲消费](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L55-L66) · [玩耍状态](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L289-L310)

## 验证记录

- 2026-12-20，Steam build 27519578（R2-CARRY）：SGghost.lua 只在 dissipate 加 StopBrain("SGghost_dissipate")（L170）；本页的 SGsmallghost 同态仍无该调用，仍走自己的 detachchild/Remove。actions.lua 3 处改动不在引用的 PICKUP 门禁 894-905。 共享依据见 [沿用记录](../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

## 导航

返回 [[index/reference/stategraphs/index|生物状态图]]。
