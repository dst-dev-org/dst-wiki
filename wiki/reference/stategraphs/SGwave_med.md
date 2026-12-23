---
title: "海面波浪的两份状态图"
created: 2026-12-12
updated: 2026-12-20
type: stategraph
summary: "辨别 wave_med 实挂的 SGwave 与未见挂载的 SGwave_med，查退浪时点。"
aliases: [SGwave_med, 退浪超时]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGwave_med.lua, prefabs/wave.lua, stategraphs/SGwave.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 海面波浪的两份状态图

## 快速判断

- 职责与适用：[[reference/prefabs/wave_med|wave_med]] 主模拟加载 `SGwave`。两份图内部都叫 `wave`，都从 `rise` 开始，加载器按传入文件名取模块。[注册](../../../raw/current/scripts/prefabs/wave.lua#L196) · [分端与挂图](../../../raw/current/scripts/prefabs/wave.lua#L133-L152) · [加载](../../../raw/current/scripts/entityscript.lua#L62-L72) · [实际图](../../../raw/current/scripts/stategraphs/SGwave.lua#L90) · [对照图](../../../raw/current/scripts/stategraphs/SGwave_med.lua#L82)
- 优先使用：调整推船窗口查 `SGwave` 的 `waveactive` 和宿主碰撞回调。[碰撞](../../../raw/current/scripts/prefabs/wave.lua#L35-L43)
- 重要副作用：实际图等 `idle` 超时就转退浪，对照图到时只写 `waitingtolower`。[实际超时](../../../raw/current/scripts/stategraphs/SGwave.lua#L50-L60) · [对照超时](../../../raw/current/scripts/stategraphs/SGwave_med.lua#L44-L56)
- 修改边界：本版 scripts 下 Lua 精确查 `SGwave_med`、`activate_collision`、`waitingtolower` 并核对动态挂图入口，未见对照图的原版挂载或其所需的碰撞方法定义。

## 关键流程

### 实际图 SGwave

`rise` 带 `rising`，第 10 帧打开 `waveactive`。另一个入口 `instant_rise` 入态即打开并将动画设到第 10 帧。两者 `animover` 接 `idle`，入态开标记，按 `inst.idle_time` 或 5 秒计时。`lower` 带 `lowering`，入态仍开标记，第 20 帧关闭，`animover` 移除。宿主还可在休眠时直接移除，移除回调停 `wave` 循环声。[升浪](../../../raw/current/scripts/stategraphs/SGwave.lua#L13-L45) · [待机与退浪](../../../raw/current/scripts/stategraphs/SGwave.lua#L50-L84) · [移除接线](../../../raw/current/scripts/prefabs/wave.lua#L142-L152) · [停声](../../../raw/current/scripts/prefabs/wave.lua#L87-L88)

### 对照图 SGwave_med

`rise` 第 5 帧按字段播放起浪声和循环声，`animover` 转 `idle`。该态先调 `activate_collision()`，再播单次待机动画并设 `idle_time` 或 5 秒。`animover` 见等待标记才进 `lower`，否则只重播动画。`lower` 入态恢复并播消失动画，有 `soundloop` 才停对应声音，动画结束移除。此图没有独立离态清理回调。[起浪](../../../raw/current/scripts/stategraphs/SGwave_med.lua#L9-L27) · [等待](../../../raw/current/scripts/stategraphs/SGwave_med.lua#L33-L56) · [退浪](../../../raw/current/scripts/stategraphs/SGwave_med.lua#L61-L76)

## 验证记录

- Steam build 26797476 核对加载名、两图的时序和宿主清理。
- 未覆盖外部补挂与物理碰撞实测。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/structures-and-environment-index|设施、环境与仪表状态图]]。
