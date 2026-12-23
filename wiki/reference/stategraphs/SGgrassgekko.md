---
title: 草壁虎状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查草壁虎何时进入受惊、掉草帧和长尾提交，以及苏醒、电击和击退怎样进入跑动。
aliases: [SGgrassgekko, 草壁虎状态图, 草壁虎掉草帧, 草壁虎长尾动画]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/grassgekko.lua, prefabs/grass.lua, stategraphs/SGgrassgekko.lua, stategraphs/commonstates.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 草壁虎状态图

## 快速判断

- [[reference/prefabs/grassgekko|草壁虎]]在主模拟挂 `SGgrassgekko`，内部名 `grassgekko`，初态 `init`。逃跑候选由[[reference/mechanisms/ai/grassgekkobrain|行为树]]选择，真正掉草的函数在 `scare` 第 4 帧。[挂载](../../../raw/current/scripts/prefabs/grassgekko.lua#L154-L169)、[图注册](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L350-L353)、[掉尾](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L139-L169)

## 关键流程

| 情况 | 执行与中断 |
|---|---|
| 草丛破土 | 草变形生成新实体后切 `emerge`。入态停步，若最近可见玩家距自身严格小于 7，则背对玩家，否则随机朝向。第 45 帧去掉 `noelectrocute`、`noknockback`；动画确认完成后回空闲。[生成](../../../raw/current/scripts/prefabs/grass.lua#L138-L151)、[破土](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L230-L269) |
| 跑动意图和受惊 | `locomote` 只在带 idle 或 moving 时处理。要向前跑且尚无 running 标签，进 `scare`。第 3 帧播掉尾声，第 4 帧有尾才尝试掉草、设无尾并开 `growTail`。离态时无尾才隐藏尾部，若在第 4 帧前退出，未执行这一段掉尾。第 15 帧或先收到 `animover` 时可进入 `run`。[运动事件](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L16-L46)、[提交及离态](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L139-L169) |
| 计时到点以后 | 宿主先置 `tailGrowthPending`。`idle` 入场看见标记就进 `regrow_tail`，入态清标志、显示尾巴并设有尾；第 5 帧仅播声，播完回空闲。[计时标志](../../../raw/current/scripts/prefabs/grassgekko.lua#L46-L50)、[空闲检查](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L56-L72)、[长尾态](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L208-L228) |
| 苏醒、受击与异常 | 苏醒第 1 帧有跑意图便进 `scare`。仍留在 `wake` 时第 12 帧回空闲，动画确认结束也能先回空闲。普通 `hit` 的第 5 帧直接进 `run`。电击收尾第 4 帧、击退第 33 帧和落地第 10 帧都另接 `scare`。正击退动画确认结束时，若有 `drownable` 就先检查，检查切走后结束这一分支。留在击退态的动画结束处理与落地动画结束处理都先看 `sg.mem.sleeping`，有待睡标志先进入 `sleep`，否则才进入配置的 `scare`。[受击与苏醒](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L274-L314)、[醒后动画回调](../../../raw/current/scripts/stategraphs/commonstates.lua#L1244-L1267)、[回空闲检查](../../../raw/current/scripts/stategraphs/commonstates.lua#L554-L558)、[电击与击退](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L319-L346)、[击退消费者](../../../raw/current/scripts/stategraphs/commonstates.lua#L3342-L3361)、[落地消费者](../../../raw/current/scripts/stategraphs/commonstates.lua#L3434-L3443)、[动画结束与待睡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1664-L1675) |

## 验证记录

- 源码审阅：Steam build 26474873 的挂载、破土、跑动、掉尾和长尾，以及苏醒、受击和异常时序。
- 未覆盖：动画资源长度实测、全部通用异常状态的相互打断、尸体处理细节。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
