---
title: "皮弗娄牛状态图的幼牛分支（SGBeefalo）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查小皮弗娄牛何时因成长唤醒、动画何时换档或换成牛，以及共享图的攻击和死亡表现。"
aliases: ["SGBeefalo", "小皮弗娄牛状态图", "幼牛成长状态", "幼牛长大动画"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/babybeefalo.lua", "prefabs/beefalo.lua", "stategraphs/SGBeefalo.lua", "stategraphs/commonstates.lua", "components/growable.lua", "components/combat.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 皮弗娄牛状态图的幼牛分支（SGBeefalo）

## 快速判断

[[reference/prefabs/babybeefalo|小皮弗娄牛]]与[[reference/prefabs/beefalo|成年皮弗娄牛]]共用 `SGBeefalo`，图内名 `beefalo`，活体通常从 `init` 进 `idle`。幼牛的生长、战斗和清理分支见下表，成年骑乘、毛发与驯化入口见成牛页。 [幼牛挂载](../../../raw/current/scripts/prefabs/babybeefalo.lua#L191-L195) · [成牛挂载](../../../raw/current/scripts/prefabs/beefalo.lua#L1310) · [初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920) · [图定义](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L1008-L1019)

## 成长从计时到换实体

| 环节 | 状态与实际结算 |
|---|---|
| 计时触发 | `growable.growonly` 将实际换阶段留给状态图，计时到点运行 `Grow`。睡眠组件若判为睡着，则设 `growUpPending` 后转 `wake`，醒着则直接转 `grow_up`。 [计时结算](../../../raw/current/scripts/components/growable.lua#L121-L151) · [成长入口](../../../raw/current/scripts/prefabs/babybeefalo.lua#L57-L64) |
| 唤醒再成长 | `wake` 播睡醒动画，有仍睡着的组件就调用 `WakeUp`，动画完成按图内睡眠标志去 `sleep` 或 `idle`。空闲先检查毛发增长，之后检查 `growUpPending` 并转成长。 [唤醒状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1789-L1815) · [唤醒动画出口](../../../raw/current/scripts/stategraphs/commonstates.lua#L1720-L1724) · [空闲分派](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L121-L144) |
| `grow_up` → `grow_up_pop` | 入态停步并播前摇。只有 `animover` 回调才推进实际下一阶段。最后阶段的设值函数另造成年实体，由新实体自己进 `grow_up_pop`。这个状态播完成长收尾后回空闲。成长前摇被受击等允许的事件切出时，那次动画的换阶段回调未执行。 [成长两态](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L768-L801) · [阶段函数与换体](../../../raw/current/scripts/prefabs/babybeefalo.lua#L91-L109) · [受击切态](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L55-L64) |

## 共享战斗与死亡门禁

- `doattack` 要求存活且未电击，传入事件目标。普通攻击入态缓存该引用，第 15 帧尝试命中，缓存为空时由战斗组件读取当前目标。幼牛树没有主动追击或攻击分支。 [攻击事件](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L45-L49) · [入态与命中帧](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L605-L626) · [空目标回退](../../../raw/current/scripts/components/combat.lua#L1120-L1131)
- 死亡事件对没有 `rideable` 的幼牛直接送到 `death`。入态若是读档死亡参数，或实体提供并通过 `ShouldKeepCorpse`，走留体分支。普通幼牛没有成牛提供的保尸接口，常规死亡会卸碰撞、消费当前阶段战利品并排侵蚀。 [死亡事件](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L50-L54) · [死亡分支](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L628-L657) · [成牛保尸](../../../raw/current/scripts/prefabs/beefalo.lua#L1055-L1063)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
