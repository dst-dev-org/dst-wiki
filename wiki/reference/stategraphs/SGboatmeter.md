---
title: "船只仪表状态图"
created: 2026-12-12
updated: 2026-12-12
type: stategraph
summary: "查 HUD 仪表开合、立即关闭和漏水箭头更新。"
aliases: [SGboatmeter, 船只仪表开合, 漏水箭头]
tags: [mechanism, state-machine, ui, event]
dst_build: "steam-buildid:26797476"
sources: [stategraphs/SGboatmeter.lua, widgets/boatmeter.lua, widgets/statusdisplays.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 船只仪表状态图

## 快速判断

- 职责与适用：`SGboatmeter` 挂在本地 `BoatMeter` 控件的 `self.inst`，初态 `closed`。这是 HUD 显示逻辑，宿主为控件，并非船体的主模拟状态图。[创建](../../../raw/current/scripts/widgets/statusdisplays.lua#L339-L340) · [挂图](../../../raw/current/scripts/widgets/boatmeter.lua#L49-L57) · [初态](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L96)
- 优先使用：从平台上、下船的显示变化查 `StatusDisplays` 对 `healthsyncer` 的检查和 `Enable`、`Disable`。[平台监听](../../../raw/current/scripts/widgets/statusdisplays.lua#L48-L61)
- 重要副作用：普通开合在后段入态才切换底板、徽章、图标和漏水动画的可见性。[打开](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L42-L53) · [关闭](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L70-L81)
- 修改边界：界面动画的 `animover` 由子控件转发给挂图实体，缺这个转发会切断前后段衔接。[转发](../../../raw/current/scripts/widgets/boatmeter.lua#L49)

## 关键流程

### 开合与立即关闭

- `Enable(platform)` 先保存船，发 `open_meter` 后刷新生命并启动控件更新。全图事件进 `open_pre`，两次 `animover` 依次接 `open_pst`、`open`，后两态入态都显示四个部件。[启用](../../../raw/current/scripts/widgets/boatmeter.lua#L74-L81) · [打开事件](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L10) · [显示链](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L16-L53)
- `Disable(instant)` 仅在有船时发 `close_meter`，随后清空船引用、停止控件更新。事件直接读取 `data.instant`，真值直进 `closed` 隐藏四件，否则走 `close_pre → close_pst → closed`，每段靠 `animover` 推进。两个全图事件都未加当前态门禁，图内无时间线或离态补救。[禁用](../../../raw/current/scripts/widgets/boatmeter.lua#L84-L90) · [事件](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L3-L10) · [隐藏链](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L58-L91)

### 漏水与生命读数

只有 `open` 的 `onupdate` 调 `UpdateLeak`。无船即返回，`is_leaking` 标签值变化时才播箭头前导和循环或结束段。生命刷新另由控件 `OnUpdate` 驱动，服务器暂停时跳过，从 `healthsyncer` 读百分比。[图更新](../../../raw/current/scripts/stategraphs/SGboatmeter.lua#L24-L25) · [控件更新](../../../raw/current/scripts/widgets/boatmeter.lua#L94-L124)

## 验证记录

- Steam build 26797476 核对控件绑定、事件转发、显隐、漏水和生命刷新入口。
- 未覆盖船体伤害结算及多次切船的画面表现。
- 未运行游戏。

返回 [[index/reference/stategraphs/structures-and-environment-index|设施、环境与仪表状态图]]。
