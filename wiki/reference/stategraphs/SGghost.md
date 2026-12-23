---
title: "幽灵状态图（SGghost）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查普通幽灵和大惊吓出场何时启用光环、受击如何切态、消散何时移除，以及幽灵玩耍如何排队。"
aliases: ["SGghost", "幽灵状态图", "大惊吓消散", "幽灵玩耍动画"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGghost.lua", "prefabs/ghost.lua", "components/aura.lua", "tuning.lua", "entityscript.lua", "stategraph.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 幽灵状态图（SGghost）

## 快速判断

[[reference/prefabs/ghost|幽灵和大惊吓]]都在主模拟挂 `SGghost`，内部图名 `ghost`，初始态 `appear`。伤害定期由光环组件结算，图接光环开始/停止事件改变灯光、颜色和音效。 [普通挂载](../../../raw/current/scripts/prefabs/ghost.lua#L83-L90) · [守墓挂载](../../../raw/current/scripts/prefabs/ghost.lua#L291-L297) · [图返回](../../../raw/current/scripts/stategraphs/SGghost.lua#L313) · [光环表现](../../../raw/current/scripts/stategraphs/SGghost.lua#L3-L24) · [光环结算](../../../raw/current/scripts/components/aura.lua#L44-L65)

## 出现、受击和消散

| 状态 | 进入与结算 |
|---|---|
| `appear` | 动画完成回空闲。离态无条件启用光环。两型实体的死亡回调先停光环，随后状态图队列处理死亡。若处理时仍处在 `appear`，离态会再次启用光环。 [出现](../../../raw/current/scripts/stategraphs/SGghost.lua#L97-L115) · [死亡回调](../../../raw/current/scripts/prefabs/ghost.lua#L14-L16) · [普通死亡监听](../../../raw/current/scripts/prefabs/ghost.lua#L114-L115) · [守墓死亡监听](../../../raw/current/scripts/prefabs/ghost.lua#L295-L297) · [实体监听与状态图事件顺序](../../../raw/current/scripts/entityscript.lua#L1312-L1344) · [状态图事件入队](../../../raw/current/scripts/stategraph.lua#L392-L399) · [事件出队](../../../raw/current/scripts/stategraph.lua#L473-L479) · [离态调用](../../../raw/current/scripts/stategraph.lua#L538-L540) |
| `hit` / `knockback` | 受击时若未死、未在 `jumping`，并通过受击恢复门禁，可进入 `hit`。击退单独检查存活；结束后转 `hit`，提前中断会停止尚由该状态控制的物理运动。 [事件](../../../raw/current/scripts/stategraphs/SGghost.lua#L20-L29) · [受击](../../../raw/current/scripts/stategraphs/SGghost.lua#L119-L136) · [击退退出](../../../raw/current/scripts/stategraphs/SGghost.lua#L237-L250) |
| `dissipate` | 死亡事件直接入态，[[reference/mechanisms/ai/ghostbrain|两类行为树]]也可让存活个体进入。入态停止并移除碰撞。消散入态本身不改变光环开关。从 `appear` 进入消散时，`appear` 的离态仍会启用光环。动画完成后若挂有掉落组件则调用，再发 `detachchild` 并移除。两种原生工厂均未挂掉落组件。 [死亡事件](../../../raw/current/scripts/stategraphs/SGghost.lua#L41-L43) · [消散](../../../raw/current/scripts/stategraphs/SGghost.lua#L164-L187) · [普通组件](../../../raw/current/scripts/prefabs/ghost.lua#L83-L115) · [守墓组件](../../../raw/current/scripts/prefabs/ghost.lua#L248-L299) |

## 玩耍排队

发起方检查玩伴有效、`playing` 状态标签及间隔。实际的 `play` 状态带 `playful`。通过检查后记录待玩目标并向对方发送 `ghostplaywithme`。守墓型接收者的实体监听先设或刷新 `played_recently`，其状态图随后仍需检查来源有效和队列为空。当前有 `idle` 标签时两边都可重入空闲推进。空闲先处理排队的等级变化，消费待玩队列进入 `play` 时才记录 `lastplaytime`。届时目标仍有效才朝向它，动画结束回空闲。 [排队事件](../../../raw/current/scripts/stategraphs/SGghost.lua#L45-L68) · [空闲优先级与计时](../../../raw/current/scripts/stategraphs/SGghost.lua#L80-L93) · [玩耍状态标签](../../../raw/current/scripts/stategraphs/SGghost.lua#L288-L306) · [发起间隔](../../../raw/current/scripts/tuning.lua#L8673) · [守墓接收计时](../../../raw/current/scripts/prefabs/ghost.lua#L178-L185) · [守墓监听](../../../raw/current/scripts/prefabs/ghost.lua#L295-L297) · [回调顺序](../../../raw/current/scripts/entityscript.lua#L1312-L1335)

## 导航

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
