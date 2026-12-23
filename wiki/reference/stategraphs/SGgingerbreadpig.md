---
title: "姜饼猪状态图（SGgingerbreadpig、SGgingerdeadpig）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查活体姜饼猪受惊、掉屑起始、击退后处理及死亡掉落，以及锤屋爬行演出的回收。"
aliases: [SGgingerbreadpig, SGgingerdeadpig, 姜饼猪状态图, 姜饼猪掉屑帧, 姜饼猪爬行动画]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGgingerbreadpig.lua, stategraphs/SGgingerdeadpig.lua, stategraphs/commonstates.lua, prefabs/gingerbreadpig.lua, prefabs/gingerbreadhouse.lua, components/health.lua, entityscript.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 姜饼猪状态图（SGgingerbreadpig、SGgingerdeadpig）

## 快速判断

- [[reference/prefabs/gingerbreadpig|活体姜饼猪与爬行演出]]共用外观资源，各挂独立状态图。只有活体走 [[reference/mechanisms/ai/gingerbreadpigbrain|姜饼猪行为树]]。[活体挂载](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L128-L142)、[演出挂载](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L213-L221)、[活体图返回](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L195)、[演出图返回](../../../raw/current/scripts/stategraphs/SGgingerdeadpig.lua#L117)

## 活体受惊、击退与死亡

| 路径 | 时序与门禁 |
|---|---|
| 玩家靠近 | `onplayernear` 通常进 `scared`。忙碌且击退时先把 `scared` 写进图的 `mem`，延后处理。进入受惊态会清掉该图标记并停步，第 10 帧启动实体的掉屑任务。播完回空闲。离开受惊态时即设 `chased_by_player`，提前离态也能写此标记。[靠近分流](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L22-L28)、[受惊状态](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L90-L120)、[掉屑调度](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L44-L53) |
| 受击及击退 | 普通受击先查存活，再查状态。未处于变形或击退，或有 `caninterrupt`，才可进入 `hit`。击退时若记有受惊，`knockback` 第 35 帧或 `knockbacklanded` 第 12 帧的附加处理可直接进受惊。前者的动画结束回调也可进 `scared`，这一回调自身不查图标记。落地的自定义动画结束键拼为 `knocbacklanded_onanimover`，共用处理读取 `knockbacklanded_onanimover`，落地自定义只由其时间线接入。[受击](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L16-L20)、[击退附加逻辑](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L161-L191)、[击退动画结束消费者](../../../raw/current/scripts/stategraphs/commonstates.lua#L3342-L3361)、[落地读键](../../../raw/current/scripts/stategraphs/commonstates.lua#L3434-L3443) |
| 死亡 | `death` 入态停步并移除碰撞。此时检查 `chased` 与 `chased_by_player` 同为真，或有可见玩家距自己严格小于 30，任一成立才掉落。该近距调用没有指定只选存活玩家。实体清理由 health 的死亡路径接手，允许普通淡出时它安排侵蚀移除。[死亡事件](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L21)、[掉落条件](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L68-L88)、[距离调用](../../../raw/current/scripts/entityscript.lua#L1452-L1455)、[候选](../../../raw/current/scripts/simutil.lua#L159-L172)、[health 清理](../../../raw/current/scripts/components/health.lua#L584-L610) |

## 爬行演出

锤完未烧毁的猪屋，过概率门禁就产生 `gingerdeadpig`。工厂起始图为 `idle`，零延时后显式进 `walk_start`。第一次爬行动画结束切 `walk`，用当前动画长度作超时，再进 `death`。死态停步并去碰撞，动画结束后等 1 秒调用 `ErodeAway`；没有活体的掉落回调，额外节日欢愉在锤屋回调中独立生成。[锤屋](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L61-L70)、[工厂调度](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L213-L221)、[起步与超时](../../../raw/current/scripts/stategraphs/SGgingerdeadpig.lua#L58-L99)、[演出清理](../../../raw/current/scripts/stategraphs/SGgingerdeadpig.lua#L35-L56)、[侵蚀移除](../../../raw/current/scripts/simutil.lua#L575-L597)

## 验证记录

- Steam build 26474873 静态核对两图装配、受惊和击退时序、掉落条件及演出清理。未核动画实际帧长，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
