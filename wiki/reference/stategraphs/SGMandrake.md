---
title: 曼德拉草状态图
created: 2026-11-22
updated: "2026-12-20"
type: stategraph
summary: 查活体曼德拉草的采摘动画、受击门禁、死亡动画与烧死结算的 21 帧超时。
aliases: [SGMandrake, 曼德拉草状态图, 活体曼德拉草烧死帧, 曼德拉草采摘动画]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mandrake_active.lua, prefabs/mandrake_planted.lua, stategraphs/SGMandrake.lua, stategraphs/commonstates.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 曼德拉草状态图

## 快速判断

- [[reference/prefabs/mandrake#活体曼德拉草|活体曼德拉草]]在主模拟挂 `SGMandrake`，内部名 `mandrake`、初态 `idle`。活体采摘回调进入 `picked` 并单独排程昼相检查。天亮重植时，活体工厂生成新的地面植株，由植株自己播动画。[挂载及采摘](../../../raw/current/scripts/prefabs/mandrake_active.lua#L126-L134) [装配](../../../raw/current/scripts/prefabs/mandrake_active.lua#L180-L188) [注册](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L151-L164) [重植](../../../raw/current/scripts/prefabs/mandrake_active.lua#L62-L82) [植株动画](../../../raw/current/scripts/prefabs/mandrake_planted.lua#L19-L24)

## 关键流程

| 情况 | 状态与实际执行 |
|---|---|
| 被摘与空闲 | `picked` 入态播放拔起动画和声音，第 10 帧另播 `pop`。动画结束时，通常回 `idle`，带 `item` 标签时才进 `death`；原版活体构造只加生物类标签。白天 `CheckDay` 是宿主另排的 26 帧任务，可能经死亡事件切态。`idle` 停物理，循环单段动画，每段第 3、16 帧播声。[采摘态](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L95-L115) [活体标签与任务](../../../raw/current/scripts/prefabs/mandrake_active.lua#L126-L162) [昼相](../../../raw/current/scripts/prefabs/mandrake_active.lua#L23-L30) [空闲](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L26-L45) |
| 步行与受击 | 通用 `locomote` 只接步行，行走时间线第 3、7 帧播脚步。活体未死时，挨打先尝试电击分支；未进电击时，当前状态同时缺少 `electrocute` 和 `knockback`，或带 `caninterrupt`，才进 `hit`。`hit` 停物理，动画结束回空闲。装配的电击点火标志可在通用电击流程引燃活体，仍受电击和点火门禁。[行走事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407) [状态装配与踩点](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L151-L164) [受击事件](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L3-L22) [受击状态](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L134-L148) [点火标志](../../../raw/current/scripts/prefabs/mandrake_active.lua#L180-L183) [点火消费者](../../../raw/current/scripts/stategraphs/commonstates.lua#L259-L291) |
| 死亡与烧熟 | `death` 事件进同名状态，停物理、取消朝向并播放死亡动画。入态仍燃烧时先灭火，再设 21 帧超时走 `oncooked`；动画结束回调仍会走 `ondeath`。烧熟超时回调在活体处抛出熟件，并由熟件在 0.5 秒后发起催眠，普通动画结束回调生成生件并把它定在死亡动画尾部。两回调都移除活体。[死亡事件](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L10-L22) [分支](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L47-L75) [结算](../../../raw/current/scripts/prefabs/mandrake_active.lua#L84-L104) |
| 地面与物品外观 | 图内还定义 `item` 播 `object`，`plant` 动画结束接 `ground`。原版三厂的物品构造和植株重植在各自 Prefab 播动画，地面植株和物品都没有安装这张状态图。[三态](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L77-L93) [植入态](../../../raw/current/scripts/stategraphs/SGMandrake.lua#L117-L132) [植株演出与装配](../../../raw/current/scripts/prefabs/mandrake_planted.lua#L19-L24) [植株工厂](../../../raw/current/scripts/prefabs/mandrake_planted.lua#L35-L76) [物品工厂](../../../raw/current/scripts/prefabs/mandrake_inactive.lua#L69-L117) |

## 验证记录

- 源码审阅：Steam build 26474873 的活体装配、状态图入口、受击和死亡回调、植株重建和物品外观。
- 未覆盖：动画资源实际时长与同帧回调先后、通用异常状态的全部交互。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 stategraphs/commonstates.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 2 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
