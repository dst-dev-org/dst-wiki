---
title: "耕地机状态图的挂载边界"
created: 2026-12-12
updated: 2026-12-20
type: stategraph
summary: "辨别未见挂载的钻孔图与耕地机实际使用的组件计时器。"
aliases: [SGfarmplow, 耕地机钻孔计时]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGfarmplow.lua, prefabs/farm_plow.lua, tuning.lua, stategraph.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 耕地机状态图的挂载边界

## 快速判断

- 职责与适用：`SGfarmplow` 定义 `farmplow` 图，从 `place` 起步。当前 [[reference/prefabs/farm-plow|耕地机]] 的部署物是 `farm_plow`，构造中由主模拟排程 `StartUp`。[图入口](../../../raw/current/scripts/stategraphs/SGfarmplow.lua#L50) · [主模拟接线](../../../raw/current/scripts/prefabs/farm_plow.lua#L214-L245) · [部署](../../../raw/current/scripts/prefabs/farm_plow.lua#L248-L254) · [注册](../../../raw/current/scripts/prefabs/farm_plow.lua#L362-L364)
- 优先使用：查实际改地从 `drilling` 计时器的 `timerdone` 分支入手。[回调](../../../raw/current/scripts/prefabs/farm_plow.lua#L155-L170)
- 重要副作用：图中钻孔到期直接调用宿主方法 `OnFinishedDrilling`，没有在本态执行改地或离态关声。[钻孔](../../../raw/current/scripts/stategraphs/SGfarmplow.lua#L31-L46)
- 修改边界：本版 scripts 的 Lua 文件精确查 `SGfarmplow`、`OnFinishedDrilling`、`FARM_PLOW_DRILL_TIME` 并核对动态挂图入口，未见原版加载此图或供给后两项的定义。

## 关键流程

### 图内放置与钻孔

`place` 播放同名动画。`animover` 且 `AnimDone()` 成立，或到达动画长度加 0.5 秒的超时点，都会转 `drilling`。钻孔循环播 `drill` 和 `idle_loop` 命名音，时限取入参 `drill_time` 或 `TUNING.FARM_PLOW_DRILL_TIME`。两处转入均未传时长。超时值若为 nil，更新不会进入倒计时分支。第 17 帧事件在注释内。[放置](../../../raw/current/scripts/stategraphs/SGfarmplow.lua#L10-L25) · [钻孔](../../../raw/current/scripts/stategraphs/SGfarmplow.lua#L31-L45) · [超时处理](../../../raw/current/scripts/stategraph.lua#L656-L675)

### 部署实体的实际路径

主模拟的 `StartUp` 播 `drill_pre`，监听 `animover`。`DoDrilling` 先撤掉该监听，改播 `drill_loop`，计时器不存在才用 `FARM_PLOW_DRILLING_DURATION` 开计时，已有则按剩余时间推算特效进度。`timerdone` 匹配后尝试 `Terraform`，组件缺失或调用失败时调用 `Finished`。[启动与计时](../../../raw/current/scripts/prefabs/farm_plow.lua#L138-L170) · [配置](../../../raw/current/scripts/tuning.lua#L5784)

## 验证记录

- Steam build 26797476 核对图内两态、缺失依赖及部署实体的启动和到期分支。
- 未覆盖模组补挂与改地后的土堆处理。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/structures-and-environment-index|设施、环境与仪表状态图]]。
