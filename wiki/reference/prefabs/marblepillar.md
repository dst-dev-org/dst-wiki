---
title: "大理石柱（marblepillar）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "森林棋盘等布景的大理石柱可采 10 点工作量，按余量变化外观。采尽固定掉两块大理石，另有基础 33% 概率多掉一块。"
aliases: ["marblepillar", "大理石柱", "大理石柱怎么挖", "大理石柱掉落", "棋盘大理石柱"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/marblepillar.lua", "prefabs/rock_break_fx.lua", "components/workable.lua", "components/lootdropper.lua", "map/rooms/forest/chess.lua", "map/static_layouts/chessy_4.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 大理石柱（marblepillar）

## 快速判断

- 大理石柱用镐采。初始有 10 点工作量，采尽固定出两块 [[reference/prefabs/basic-mineral-materials|大理石]]，第三块走一次基础 33% 的机会。[工作量](../../../raw/current/scripts/tuning.lua#L861)、[动作](../../../raw/current/scripts/prefabs/marblepillar.lua#L60-L69)、[掉落表](../../../raw/current/scripts/prefabs/marblepillar.lua#L12-L17)
- 可在棋盘相关房间和静态布景遇到。大理石树和大理石灌木另有各自的采掘与重生条件，见 [[reference/prefabs/marble-plants]]。[散置例](../../../raw/current/scripts/map/rooms/forest/chess.lua#L18-L28)、[固定布景例](../../../raw/current/scripts/map/static_layouts/chessy_4.lua#L131-L142)

## 采掘阶段与产出

`marblepillar` 实显「大理石柱」。构造时有半径 1 的障碍与地图图标，主模拟挂检查、掉落和采掘组件。[图标与物理](../../../raw/current/scripts/prefabs/marblepillar.lua#L34-L52)、[组件](../../../raw/current/scripts/prefabs/marblepillar.lua#L60-L70)、[注册](../../../raw/current/scripts/prefabs/marblepillar.lua#L75)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L347825-L347827)

每次有效采掘后按剩余工作量换外观。余量严格小于初始量的三分之一时用低档，小于三分之二时用中档，其余保持完整外观。耗尽则在原处生成岩石碎裂音效代理，结算掉落并移除柱体。两条 100% 大理石必出，额外一条会经工作者运气折算。未采尽的柱子沿用 `workable` 的默认存档设置，读档按工厂初始工作量重新建立。[受击状态与终点](../../../raw/current/scripts/prefabs/marblepillar.lua#L19-L32)、[音效](../../../raw/current/scripts/prefabs/rock_break_fx.lua#L1-L13)、[运气来源](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[独立条目](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[默认存档标志](../../../raw/current/scripts/components/workable.lua#L27-L39)、[工作量存读](../../../raw/current/scripts/components/workable.lua#L106-L120)

## 验证记录

- 以 Steam build 26474873 核对注册、简中名、工作量、外观边界与固定及概率掉落。
- 布景选取房间和布局各一例，未穷举分布。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
