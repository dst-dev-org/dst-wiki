---
title: 遗迹住宅的背景节点、走廊与房间
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 从 Residential 的背景节点和 Residential2 的显式房间追到住宅网格，区分空走廊、家具与猴桶来源。
aliases: [RuinedCity, Residential2, hallway_residential, room_residential, 住宅走廊, 住宅猴桶]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/tasks/ruins.lua
  - map/maze_layouts.lua
  - map/static_layout.lua
  - map/object_layout.lua
  - map/rooms/cave/ruins.lua
  - map/tasksets/caves.lua
  - map/rooms/cave/generic.lua
  - map/storygen.lua
  - map/forest_map.lua
  - map/static_layouts/rooms/hallway_residential/one.lua
  - map/static_layouts/rooms/hallway_residential/two.lua
  - map/static_layouts/rooms/hallway_residential/long.lua
  - map/static_layouts/rooms/hallway_residential/three.lua
  - map/static_layouts/rooms/hallway_residential/four.lua
  - map/static_layouts/rooms/hallway_residential_two/one.lua
  - map/static_layouts/rooms/hallway_residential_two/two.lua
  - map/static_layouts/rooms/hallway_residential_two/long.lua
  - map/static_layouts/rooms/hallway_residential_two/three.lua
  - map/static_layouts/rooms/hallway_residential_two/four.lua
  - map/static_layouts/rooms/room_residential/one.lua
  - map/static_layouts/rooms/room_residential/two.lua
  - map/static_layouts/rooms/room_residential/long.lua
  - map/static_layouts/rooms/room_residential/three.lua
  - map/static_layouts/rooms/room_residential/four.lua
  - map/static_layouts/rooms/room_residential_two/one.lua
  - map/static_layouts/rooms/room_residential_two/two.lua
  - map/static_layouts/rooms/room_residential_two/long.lua
  - map/static_layouts/rooms/room_residential_two/three.lua
  - map/static_layouts/rooms/room_residential_two/four.lua
  - prefabs/monkeybarrel.lua
  - prefabs/ruinsrespawner.lua
reliability: verified
validation: source-reviewed
status: active
---

# 遗迹住宅的背景节点、走廊与房间

## 快速判断

- **职责与适用**　洞穴新图的 `Residential` 用 `RuinedCity` 作背景，`Residential2` 显式列出该房间。两者的网格都以 `RuinedCityEntrance` 为入口。[主任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L40-L53)、[可选任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L188-L201)
- **优先使用**　看走廊宽度查两套 `hallway_residential`，看家具和猴桶查两套 `room_residential`。候选组合写在任务，方向变化由迷宫布局表展开。[四个目录](../../../../raw/current/scripts/map/maze_layouts.lua#L162-L169)、[房型列表](../../../../raw/current/scripts/map/tasks/ruins.lua#L52)
- **重要副作用**　住宅的两个走廊族对象层为空，但都会写入 `MUD`、`TRIM`。看到空对象层仍须核对地皮。[地皮表](../../../../raw/current/scripts/map/static_layout.lua#L33-L34)、[格位写入](../../../../raw/current/scripts/map/object_layout.lua#L391-L392)
- **修改边界**　`Residential3` 只在房间列表里取 `Vacant`，背景为 `BGWilds`，没有这两项任务的 `maze_tiles`。[第三项任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L205-L215)、[背景定义](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L125-L155)

## 关键流程

### 为什么主任务的房间表里没有 RuinedCity

`cave_default` 把 `Residential` 放入主列表，另两项在可选列表。主任务的显式组合是三个 `Vacant`、两个 `PitRoom`，前者带 `Nightmare`，后者是不可通行地皮的独立房间。它们都不提供 `Maze` 标签。[任务分组](../../../../raw/current/scripts/map/tasksets/caves.lua#L38-L68)、[显式房间与背景](../../../../raw/current/scripts/map/tasks/ruins.lua#L44-L53)、[Vacant](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L208-L219)、[PitRoom](../../../../raw/current/scripts/map/rooms/cave/generic.lua#L7-L12)

1. `Story` 先生成任务节点，再按关卡范围补背景。背景取任务模板，在非入口节点上按随机个数复制，并给副本写入当前任务 ID，调用 `GetExtrasForRoom`。默认范围为 0 到 2，关卡可以覆盖，不能据此断言总有固定数量的住宅格。[顺序与默认范围](../../../../raw/current/scripts/map/storygen.lua#L86-L92)、[取模板](../../../../raw/current/scripts/map/storygen.lua#L986-L989)、[复制并处理标签](../../../../raw/current/scripts/map/storygen.lua#L1007-L1025)
2. `RuinedCity` 带 `Maze`，`RuinedCityEntrance` 带 `MazeEntrance`。背景副本和显式房间都经标签处理，任务下确有迷宫节点且引擎返回非空点集才进入拼装。可选的 `Residential2` 直接在 `room_choices` 配两个 `RuinedCity`，背景改成 `BGWilds`。[入口和迷宫](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L164-L183)、[显式房间处理](../../../../raw/current/scripts/map/storygen.lua#L1311-L1316)、[全局登记](../../../../raw/current/scripts/map/storygen.lua#L1196-L1204)、[第二任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L192-L201)、[引擎取点](../../../../raw/current/scripts/map/forest_map.lua#L705-L714)
3. 两项均进普通分支。先改最近点为正值四通，正值从下表四族中抽一个，负值只用 `room_residential`。即使同一出口形状也可能没有家具。[主任务候选](../../../../raw/current/scripts/map/tasks/ruins.lua#L52)、[可选任务候选](../../../../raw/current/scripts/map/tasks/ruins.lua#L200)、[正负分流](../../../../raw/current/scripts/map/forest_map.lua#L816-L821)。方向见[[reference/mechanisms/worldgen/maze-cells#出口编号和模板选择|出口与模板选择]]。

## 住宅布局对照

各文件为 32×32、单格 16×16 像素。按[[reference/mechanisms/worldgen/maze-cells#tiled-采样和定位写入|采样规则]]统计 8×8 地皮和原始对象层。22 为 `MUD`，25 为 `BRICK`，29 为 `TRIM`。下表未见直接 `scenario`。两套房间带 `ruins_areas`，其中 `rubble` 不匹配 `ruins_rubble_table` 等完整对象键。[地皮编号](../../../../raw/current/scripts/map/static_layout.lua#L33-L34)、[区域键](../../../../raw/current/scripts/map/maze_layouts.lua#L5-L9)、[按完整键查询](../../../../raw/current/scripts/map/object_layout.lua#L189-L194)

### 走廊

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [hallway_residential/one](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential/one.lua#L5-L78) | 22×56、29×8 | 空 |
| [hallway_residential/two](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential/two.lua#L5-L78) | 22×48、29×16 | 空 |
| [hallway_residential/long](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential/long.lua#L5-L78) | 22×48、29×16 | 空 |
| [hallway_residential/three](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential/three.lua#L5-L78) | 22×42、29×22 | 空 |
| [hallway_residential/four](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential/four.lua#L5-L78) | 22×36、29×28 | 空 |
| [hallway_residential_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential_two/one.lua#L5-L78) | 22×60、29×4 | 空 |
| [hallway_residential_two/two](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential_two/two.lua#L5-L78) | 22×52、29×12 | 空 |
| [hallway_residential_two/long](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential_two/long.lua#L5-L78) | 22×54、29×10 | 空 |
| [hallway_residential_two/three](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential_two/three.lua#L5-L78) | 22×46、29×18 | 空 |
| [hallway_residential_two/four](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_residential_two/four.lua#L5-L78) | 22×44、29×20 | 空 |

第二套在五种出口下的 `TRIM` 格数都更少。两套直道分别是 16 和 10 格。比较通道图案时看采样后的矩阵，地皮格数本身不说明可通行宽度。

### 房间

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [room_residential/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential/one.lua#L5-L169) | 22×26、25×16、29×22 | `cave_banana_tree`×2、`flower_cave_double`、`flower_cave`、`monkeybarrel_spawner`、`cave_fern`×2、`ruins_chair`、`ruins_rubble_vase` |
| [room_residential/two](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential/two.lua#L5-L147) | 22×24、25×9、29×31 | `ruins_table`、`ruins_vase`、`ruins_rubble_table`、`ruins_rubble_vase`、`cave_banana_tree`、`cave_fern`×2 |
| [room_residential/long](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential/long.lua#L5-L180) | 22×24、25×16、29×24 | `cave_banana_tree`×2、`monkeybarrel_spawner`、`cave_fern`×4、`ruins_rubble_vase`、`ruins_table`、`ruins_rubble_chair` |
| [room_residential/three](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential/three.lua#L5-L180) | 22×22、25×16、29×26 | `ruins_rubble_chair`×3、`ruins_table`、`ruins_rubble_table`、`ruins_chair`、`cave_banana_tree`、`flower_cave_triple`、`flower_cave_double`、`monkeybarrel_spawner` |
| [room_residential/four](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential/four.lua#L5-L158) | 22×20、25×16、29×28 | `cave_banana_tree`×2、`monkeybarrel_spawner`、`ruins_rubble_vase`、`ruins_chair`、`cave_fern`×2、`ruins_rubble_table` |
| [room_residential_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential_two/one.lua#L5-L81) | 22×46、25×5、29×13 | `ruins_rubble_chair` |
| [room_residential_two/two](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential_two/two.lua#L5-L81) | 22×38、25×7、29×19 | `ruins_rubble_vase` |
| [room_residential_two/long](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential_two/long.lua#L5-L92) | 22×41、25×5、29×18 | `ruins_rubble_table`、`ruins_rubble_chair` |
| [room_residential_two/three](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential_two/three.lua#L5-L136) | 22×39、25×6、29×19 | `ruins_chair`、`ruins_table`、`flower_cave_triple`、`flower_cave_double`、`ruins_rubble_chair`×2 |
| [room_residential_two/four](../../../../raw/current/scripts/map/static_layouts/rooms/room_residential_two/four.lua#L5-L81) | 22×31、25×9、29×24 | `ruins_rubble_vase` |

## 典型接入

### 定位猴桶来源

要调整网格里的猴桶，先查第一套房间的单出口、直道、三通和四通。弯道 `two` 只有家具及植物，第二套和两套走廊也未写 `monkeybarrel_spawner`。如果改完这些点仍见桶，查 `RuinedCity`、`Vacant` 和 `BGWilds` 的散布候选。[城市散布](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L190-L202)、[空屋散布](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L220-L232)、[荒野背景散布](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L134-L146)

`monkey` 世界生成选项映射到 `monkeybarrel_spawner`，非默认档直接取 `MULTIPLY` 倍率（如 `rare` 为 0.5），不套用刷新器的额外调整。若最终数值倍率小于 1，后处理按同类记录总数乘倍率向下取整，结果为零时清空该类，否则洗牌删减，并不按每个房型独立留桶。[选项](../../../../raw/current/scripts/map/forest_map.lua#L227-L228)、[特例表](../../../../raw/current/scripts/map/forest_map.lua#L166-L174)、[普通倍率](../../../../raw/current/scripts/map/forest_map.lua#L86-L94)、[翻译](../../../../raw/current/scripts/map/forest_map.lua#L285-L304)、[总量筛选](../../../../raw/current/scripts/map/forest_map.lua#L914-L926)

留下的 `monkeybarrel_spawner` 是 `RuinsRespawner.WorldGen("monkeybarrel", …)` 的注册入口。实例改名和触发条件见[[reference/mechanisms/worldgen/maze-military#刷新器与最终实体|刷新器与最终实体]]。[桶和刷新器工厂](../../../../raw/current/scripts/prefabs/monkeybarrel.lua#L258-L259)、[首次生成安排](../../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L88-L100)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。猴桶生成点采用 monkey 选项的普通倍率，低于 1 时仍按同类记录总数删减。仅静态核对，未实机测试。
- 源码审阅覆盖住宅任务的显式与背景房间、四族模板、猴桶布局和散布入口、倍率筛选。
- 未覆盖各随机种子的实际节点数量、最终可达性或具体存档的桶分布。
- 未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
