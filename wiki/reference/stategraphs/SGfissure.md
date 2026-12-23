---
title: "裂缝状态图的默认态与挂载边界"
created: 2026-12-12
updated: "2026-12-20"
type: stategraph
summary: "查缺失的默认态，并定位梦魇裂缝实际使用的相位回调。"
aliases: [SGfissure, 裂缝开关状态]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGfissure.lua, prefabs/nightmarefissure.lua, entityscript.lua, stategraph.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 裂缝状态图的默认态与挂载边界

## 快速判断

- 职责与适用：`SGfissure` 声明开、关各两态，图名 `fissure`。本版 scripts 下 Lua 精确查 `SGfissure`、`idle_turnon`、`idle_turnoff` 并核对动态挂图入口，未见原版挂载。[状态表](../../../raw/current/scripts/stategraphs/SGfissure.lua#L12-L56)
- 优先使用：查 [[reference/prefabs/nightmare-fissures|梦魇裂缝]] 跟随世界相位的行为，定位 `OnNightmarePhaseChanged`。[相位监听](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L554-L556)
- 重要副作用：两个过渡态入态即调用宿主开关函数，4 秒是转入稳定态前的等待。[关](../../../raw/current/scripts/stategraphs/SGfissure.lua#L22-L29) · [开](../../../raw/current/scripts/stategraphs/SGfissure.lua#L44-L51)
- 修改边界：图指定的初始状态 `idle` 在原表只有同名标签，没有同名状态。[图入口](../../../raw/current/scripts/stategraphs/SGfissure.lua#L56)

## 关键流程

### 默认态为何无法进入

`SetStateGraph` 创建实例后尝试进入默认态。状态按 `name` 建表，`GoToState` 查不到会打印无效状态并返回，不会根据标签挑一个替代。直接挂原图便遇到这个缺口。[装配](../../../raw/current/scripts/entityscript.lua#L1174-L1187) · [建表](../../../raw/current/scripts/stategraph.lua#L308-L316) · [查找失败](../../../raw/current/scripts/stategraph.lua#L529-L534)

`attacked`、`death` 处理器为空。若外部显式切入 `idle_turnoff` 或 `idle_turnon`，分别先设超时再调用 `inst.turnoff(inst)` 或 `inst.turnon(inst)`。超时转 `idle_off` 或 `idle_on`，两者入态、离态回调都是空函数。图中没有帧事件补发开关。[事件](../../../raw/current/scripts/stategraphs/SGfissure.lua#L5-L6) · [关闭](../../../raw/current/scripts/stategraphs/SGfissure.lua#L12-L29) · [开启](../../../raw/current/scripts/stategraphs/SGfissure.lua#L34-L51)

### 梦魇裂缝怎样切相

`fissure`、`fissure_lower`、`fissure_grottowar` 由同一工厂构造。远端监听 `lightdirty` 后返回。主模拟监听 `nightmarephase` 并主动处理初相，取消旧任务后按即时、休眠等条件直接或延迟调用 `ShowPhaseState`，由相位表分派，失配取 `calm`。[注册](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L588-L590) · [分端](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L516-L519) · [分派](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L265-L295)

## 验证记录

- Steam build 26797476 核对默认态查找、空处理器、开关时序及实际相位入口。
- 未覆盖模组补态与外部开关函数实现。
- 未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 entityscript.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 1 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/stategraphs/structures-and-environment-index|设施、环境与仪表状态图]]。
