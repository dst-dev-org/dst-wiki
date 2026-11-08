---
title: "旋翼测绘机状态图"
created: 2026-12-12
updated: 2026-12-12
type: stategraph
summary: "查建造起飞、悬停高度和水平航行的分工。"
aliases: [SGwx78_drone_scout, 旋翼测绘机起飞, 悬停速度]
tags: [mechanism, state-machine, event, lifecycle]
dst_build: "steam-buildid:26797476"
sources: [stategraphs/SGwx78_drone_scout.lua, prefabs/wx78_drone_scout.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 旋翼测绘机状态图

## 快速判断

- 职责与适用：[[reference/prefabs/wx78-scout-and-shadow-drones|旋翼测绘机]] 主模拟挂 `SGwx78_drone_scout`，初态 `idle`。远端监听扫描与外观变化后返回。[注册](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L371) · [分端与事件](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L301-L327) · [图入口](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L91)
- 优先使用：查新建起飞看宿主 `onbuilt`，查持续升降看 `deploy`、`idle` 共用的 `UpdateHover`。[建造](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L217-L224) · [两态](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L50-L87)
- 重要副作用：悬停刷新竖直速度，保留电机水平速度。[速度](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L38-L42)
- 修改边界：水平航行由宿主 `OnDeliveryProgress` 插值位置，写电机速度时保留竖直分量。[航行](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L150-L169) · [回调接线](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L310-L314)

## 关键流程

### 建造与重新跟踪

`OnBuilt` 先传送到高度 1.5 再切 `deploy`。该态带 `busy`，入态停物理运动，重置 `sg.mem.vel` 和本态计时 `t`，第 0 帧有启动声。`animover` 且 `AnimDone()` 才将 `t` 传给 `idle` 延续悬停，图中没有额外的离态恢复回调。宿主收到跟踪事件时，若仍带 `idle` 标签会调用淡入。[宿主](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L217-L234) · [部署](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L50-L72) · [待机](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L79-L87)

### 悬停怎样修正高度

休眠时更新直接返回。首次更新按当前高度 `y` 初始化相位时间。低于 2 时用振幅 7、周期 3.6 秒的起飞曲线，`y ≤ 0` 还先传送到 0.01，再用反正弦求初值。其余情况若低于 6.3，取常规周期的四分之三，否则随机取初值。[初始化](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L1-L28)

累加 `dt` 后，后续更新在 `t < 0` 时保持起飞参数，否则用振幅 0.2、周期 1.2 秒。目标高度为 `7 + sin(t × 2π / 周期) × 振幅`，竖直速度为 `(目标高度 − y) × 15`。这一分支写速度，实际高度仍受物理更新影响。[后续更新](../../../raw/current/scripts/stategraphs/SGwx78_drone_scout.lua#L30-L42)

## 验证记录

- Steam build 26797476 核对部署入口、相位交接、休眠分支和速度写入。
- 未覆盖物理轨迹实测与地图揭示范围。
- 未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。
