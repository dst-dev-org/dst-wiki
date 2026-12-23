---
title: "贝壳堆（shell_cluster）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "隐士岛的贝壳堆可搬运、沉海打捞或采掘，挖尽保底掉低、中、高三种贝壳钟各一，另分别掷骰。"
aliases: ["shell_cluster", "贝壳堆", "贝壳簇", "Shell Cluster", "隐士岛贝壳堆", "贝壳钟怎么挖", "打捞贝壳堆"]
tags: [prefab, item, equipment, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shell_cluster.lua", "map/layouts.lua", "map/rooms/forest/terrain_ocean.lua", "map/static_layouts/hermitcrab_01.lua", "map/ocean_retrofit_island.lua", "components/lootdropper.lua", "components/submersible.lua", "prefabs/underwater_salvageable.lua", "prefabs/winch.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 贝壳堆（shell_cluster）

## 快速判断

- 职责与适用：隐士岛布局放置的可搬运、可采掘重物。官方简中名为「贝壳堆」。挖尽产出三种贝壳钟，贝壳钟的调音玩法见 [[reference/prefabs/singingshell]]。[布局](../../../raw/current/scripts/map/layouts.lua#L1117-L1121)、[放置项](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L158)、[掉落表](../../../raw/current/scripts/prefabs/shell_cluster.lua#L19-L27)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L352115-L352117)
- 优先使用：改采掘成本，查 `SHELL_CLUSTER_MINE` 的 3 点工作量；改三种贝壳钟的产量，查本体使用的共享表。[参数](../../../raw/current/scripts/tuning.lua#L866)、[绑定](../../../raw/current/scripts/prefabs/shell_cluster.lua#L77-L96)
- 重要副作用：采完生成碎裂效果、掉落并移除原实体；搬运用 `BODY` 装备槽，物品落海可走水下打捞。[采掘完成](../../../raw/current/scripts/prefabs/shell_cluster.lua#L31-L38)、[搬运与入水](../../../raw/current/scripts/prefabs/shell_cluster.lua#L83-L100)、[水下包装](../../../raw/current/scripts/components/submersible.lua#L181-L195)
- 修改边界：分开调整本体、海底承载和贝壳钟成品。绞盘回收的是原贝壳堆，需要再采掘才触发掉落。[水下包装](../../../raw/current/scripts/components/submersible.lua#L181-L195)、[打捞返回](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L18-L26)、[挖尽回调](../../../raw/current/scripts/prefabs/shell_cluster.lua#L31-L38)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `shell_cluster` | `fn` 在两端设置小地图图标、动画、`heavy` 和半径 0.75 的重障碍物理；主模拟挂 `heavyobstaclephysics`、`lootdropper`、`inventoryitem`、`equippable`、`workable`、`submersible` 和 `symbolswapdata` 等 | 身体槽使用 `swap_body` 替换，重物移速倍率 0.15；`cangoincontainer = false`，`SetSinks(true)`。[半径](../../../raw/current/scripts/prefabs/shell_cluster.lua#L29)、[构造](../../../raw/current/scripts/prefabs/shell_cluster.lua#L40-L104)、[注册](../../../raw/current/scripts/prefabs/shell_cluster.lua#L107)、[移速倍率](../../../raw/current/scripts/tuning.lua#L417) |

## 关联机制导航

| 阶段 | 条件与结果 | 证据 |
|---|---|---|
| 世界放置 | 粗糙海域配置 `HermitcrabIsland` 布局；旧世界通过海岛补建路径也可放该布局。布局内直接放 `shell_cluster` | [海域配置](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L58-L80)、[布局](../../../raw/current/scripts/map/layouts.lua#L1117-L1121)、[布局实例](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L158)、[补建](../../../raw/current/scripts/map/ocean_retrofit_island.lua#L273-L278) |
| 采掘 | 达到 3 点 `MINE` 后先生成 `rock_break_fx`，再调 `DropLoot` 并移除本体。`singingshell_octave3/4/5` 各有一条必出项，另各有一条独立基础 50% 项。额外项逐条随机判定，实际机会可受幸运修正 | [采掘配置](../../../raw/current/scripts/prefabs/shell_cluster.lua#L93-L96)、[工作量](../../../raw/current/scripts/tuning.lua#L866)、[结算](../../../raw/current/scripts/prefabs/shell_cluster.lua#L31-L38)、[掉落表](../../../raw/current/scripts/prefabs/shell_cluster.lua#L19-L27)、[判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L184) |
| 搬运 | `PICKUP` 受通用拾取与举重资格限制。能装备时可走身体槽，常规容器禁止放入 | [通用拾取门禁](../../../raw/current/scripts/actions.lua#L894-L918)、[拾取装备分支](../../../raw/current/scripts/actions.lua#L936-L956)、[本体配置](../../../raw/current/scripts/prefabs/shell_cluster.lua#L83-L91) |
| 沉海与回收 | 无持有者、落在海上的本体由 `submersible` 处理入水；近岸不可达时组件可改找水点或移回岸上。成功生成 `underwater_salvageable` 时由其单格库存绕过容器限制持有原实体，绞盘捕捞取得该槽物品 | [落水](../../../raw/current/scripts/components/submersible.lua#L73-L101)、[近岸调整](../../../raw/current/scripts/components/submersible.lua#L132-L176)、[包装](../../../raw/current/scripts/components/submersible.lua#L181-L195)、[承载库存](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L64-L73)、[打捞取槽](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L18-L26)、[绞盘取得](../../../raw/current/scripts/prefabs/winch.lua#L131-L145)。详见 [[reference/prefabs/boat-waterpump-and-winch#放线与打捞]] |

## 验证记录

- 源码审阅：Steam buildid 26797476，核对注册、译名、布局、采掘、概率、搬运及打捞回收。
- 未覆盖：逐个布局实例的坐标、作祟的具体成功率、不同幸运值对应的实际概率。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
