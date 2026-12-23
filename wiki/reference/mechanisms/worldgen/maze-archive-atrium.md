---
title: 远古档案馆与中庭的特殊格和走廊
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分 ArchiveMaze 随机端点与 AtriumMaze 近远端点，定位钥匙房、走廊宝箱和旧档补建所用布局。
aliases: [ArchiveMaze, AtriumMaze, archive_end, archive_fourblock, archive_hallway, atrium_hallway, 档案馆钥匙房, 中庭走廊]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/tasksets/caves.lua
  - map/forest_map.lua
  - map/maze_layouts.lua
  - map/archive_worldgen.lua
  - map/caves_retrofit_land.lua
  - components/retrofitcavemap_anr.lua
  - map/rooms/cave/ruins.lua
  - map/tasks/ruins.lua
  - map/static_layouts/rooms/archive_keyroom/keyroom_1.lua
  - map/static_layouts/rooms/atrium_start/atrium_start.lua
  - map/static_layouts/rooms/atrium_end/atrium_end.lua
  - map/static_layout.lua
  - map/static_layouts/rooms/archive_hallway/one.lua
  - map/static_layouts/rooms/archive_hallway/two.lua
  - map/static_layouts/rooms/archive_hallway/long.lua
  - map/static_layouts/rooms/archive_hallway/three.lua
  - map/static_layouts/rooms/archive_hallway/four.lua
  - map/static_layouts/rooms/archive_hallway_two/one.lua
  - map/static_layouts/rooms/archive_hallway_two/two.lua
  - map/static_layouts/rooms/archive_hallway_two/long.lua
  - map/static_layouts/rooms/archive_hallway_two/three.lua
  - map/static_layouts/rooms/archive_hallway_two/four.lua
  - map/object_layout.lua
  - prefabs/cookpot.lua
  - map/static_layouts/rooms/archive_start/archive_start.lua
  - scenarios/archive_cookpot.lua
  - map/static_layouts/rooms/archive_end/archive_end.lua
  - map/network.lua
  - map/static_layouts/rooms/archive_fourblock/two.lua
  - map/static_layouts/rooms/archive_fourblock/three.lua
  - map/static_layouts/rooms/archive_fourblock/four.lua
  - map/static_layouts/rooms/archive_hallway/archive_end.lua
  - map/static_layouts/rooms/atrium_hallway/one.lua
  - map/static_layouts/rooms/atrium_hallway/two.lua
  - map/static_layouts/rooms/atrium_hallway/long.lua
  - map/static_layouts/rooms/atrium_hallway/three.lua
  - map/static_layouts/rooms/atrium_hallway/four.lua
  - map/static_layouts/rooms/atrium_hallway_two/one.lua
  - map/static_layouts/rooms/atrium_hallway_two/two.lua
  - map/static_layouts/rooms/atrium_hallway_two/long.lua
  - map/static_layouts/rooms/atrium_hallway_two/three.lua
  - map/static_layouts/rooms/atrium_hallway_two/four.lua
  - map/static_layouts/rooms/atrium_hallway_three/one.lua
  - map/static_layouts/rooms/atrium_hallway_three/two.lua
  - map/static_layouts/rooms/atrium_hallway_three/long.lua
  - map/static_layouts/rooms/atrium_hallway_three/three.lua
  - map/static_layouts/rooms/atrium_hallway_three/four.lua
  - mainfunctions.lua
  - gamelogic.lua
  - components/scenariorunner.lua
  - scenarios/chest_labyrinth.lua
  - map/retrofit_savedata.lua
  - prefabs/cave.lua
reliability: verified
validation: source-reviewed
status: active
---

# 远古档案馆与中庭的特殊格和走廊

## 快速判断

- **职责与适用**　`cave_default` 主列表包含 `ArchiveMaze` 和 `AtriumMaze`。新图都先按首个入口的质心计算距离，但只有中庭把最近、最远的单出口格用作起终点。[档案馆](../../../../raw/current/scripts/map/tasksets/caves.lua#L18-L19)、[中庭](../../../../raw/current/scripts/map/tasksets/caves.lua#L38-L45)、[排序及档案馆抽取](../../../../raw/current/scripts/map/forest_map.lua#L714-L739)、[中庭端点](../../../../raw/current/scripts/map/forest_map.lua#L792-L814)
- **优先使用**　查档案馆终点应打开 `rooms/archive_end/archive_end`。即使在 `archive_hallway` 下看到同名文件，常规走廊工厂只拼五个标准文件名。[常规工厂](../../../../raw/current/scripts/map/maze_layouts.lua#L54-L117)、[单出口特殊工厂](../../../../raw/current/scripts/map/maze_layouts.lua#L134-L144)、[实际路径参数](../../../../raw/current/scripts/map/maze_layouts.lua#L180-L184)
- **重要副作用**　档案馆新图会处理临时发放点，再检查必要实体。改走廊时只保留临时点有缺失风险。[处理条件](../../../../raw/current/scripts/map/archive_worldgen.lua#L21-L54)、[后续核对](../../../../raw/current/scripts/map/forest_map.lua#L934-L952)
- **修改边界**　旧档补建各有固定的格型矩阵和入口条件。中庭补建的普通对象分支直接生成实体，不能据模板上的场景名推断它也做了新图的场景挂载。[档案馆矩阵](../../../../raw/current/scripts/map/caves_retrofit_land.lua#L116-L133)、[中庭回调](../../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L153-L172)

## 关键流程

### 特殊格的先后顺序

任务中的入口房间负责提供 `MazeEntrance`。两种迷宫内部房间都带 `Maze`、`ForceDisconnected` 和 `RoadPoison`，初始地皮为 `FAKE_GROUND`。这两项任务还把 `bridge_ground` 指向同一地皮，用于非空白节点间的入口连线。入口房间与网格内的 `special.start` 是两个位置来源。[中庭入口](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L512-L519)、[中庭内部与档案馆入口](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L536-L551)、[档案馆内部](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L571-L575)、[任务配置](../../../../raw/current/scripts/map/tasks/ruins.lua#L218-L247)、[入口连线](../../../../raw/current/scripts/map/forest_map.lua#L826-L838)

两条分支均以格型绝对值 1、2、4、8 收集端点，编号与朝向见[[reference/mechanisms/worldgen/maze-cells#出口编号和模板选择|出口与模板选择]]。存在 `archive` 时优先走档案馆路径，即使表中同时有 `special`。

| 分支 | 专用格 | 其余点 |
|---|---|---|
| [档案馆](../../../../raw/current/scripts/map/forest_map.lua#L723-L757) | 先从端点随机选终点并移除，再随机选起点。总点数大于 2 时另从所有非起终点中随机保留一格，配置了 `archive.keyroom` 就用固定 `SINGLE_NORTH` 放钥匙房，忽略该点原出口。 | 同在总点数大于 2 的块内，跳过三个专用点后按正负值分配。另从全体点中离入口最近的点向入口画 `DIRT`，另记 `rubble1`、`rubble2`。[连接及两条记录](../../../../raw/current/scripts/map/forest_map.lua#L760-L790) |
| [仅有 special 的中庭](../../../../raw/current/scripts/map/forest_map.lua#L792-L814) | 按到入口质心的距离平方排序后，在单出口中取首尾。先跳过它们放普通格，再放最近的起点和最远的终点。 | 正值从三个走廊族抽，负值限定第三族。[房型表](../../../../raw/current/scripts/map/tasks/ruins.lua#L229) |

**检查自定义格型的边界。** 档案馆要能连续抽出两个不同端点，取点代码在第二次抽取前没有补位。中庭仅有一个端点时，首尾索引相同。Lua 代码说明这些分支依赖什么，无法据此推断原生取点是否会返回异常形状。[两次抽取](../../../../raw/current/scripts/map/forest_map.lua#L732-L739)、[中庭首尾](../../../../raw/current/scripts/map/forest_map.lua#L801-L814)

特殊目录只提供单出口键。档案馆 `archive_keyroom` 指向 [keyroom_1 的主机](../../../../raw/current/scripts/map/static_layouts/rooms/archive_keyroom/keyroom_1.lua#L136)。中庭 [起点](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_start/atrium_start.lua#L81)含 `tentacle_pillar_atrium`，[终点](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L140)含 `atrium_gate`。终点文件是 [36×36 的例外](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L5-L8)，按每 4 个 16 像素格取一个样点，得到 9×9 地皮阵列，不能把下方走廊的 8×8 套给它。[特殊目录与常规目录](../../../../raw/current/scripts/map/maze_layouts.lua#L174-L184)

## 档案馆走廊与发放点

以下三表均为 32×32、单格 16×16 像素，按[[reference/mechanisms/worldgen/maze-cells#tiled-采样和定位写入|采样规则]]统计 8×8 地皮和原始对象层。1 为 `IMPASSABLE`，42 为 `ARCHIVE`，3、21、29 分别为 `ROCKY`、`UNDERROCK`、`TRIM`。[地皮编号](../../../../raw/current/scripts/map/static_layout.lua#L31-L36)、[采样和对象读取](../../../../raw/current/scripts/map/static_layout.lua#L54-L78)

在余下的档案馆格中，正值从下列两族选，负值限定 `archive_hallway`。这两组走廊文件未直接绑定 `scenario`，表中的区域键由 `archive_areas` 处理。[生效配置](../../../../raw/current/scripts/map/tasks/ruins.lua#L247)、[传入区域表](../../../../raw/current/scripts/map/maze_layouts.lua#L180-L181)

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [archive_hallway/one](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/one.lua#L5-L800) | 1×25、42×39 | `archive_chandelier`、`archive_lockbox_dispencer`、`archive_moon_statue`、`archive_rune_statue`、`archive_security_desk`、`ruins_chair`×2、`ruins_table`、`ruins_vase`×4、`creature_area`、`archive_security_waypoint`、`mothden_area_high`、`wall_stone_2`×34、`wall_ruins_2`×8、`archive_sound_area` |
| [archive_hallway/two](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/two.lua#L5-L443) | 1×37、42×27 | `archive_chandelier`、`archive_moon_statue`、`archive_security_desk`、`archive_rune_statue`×2、`creature_area`、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×17、`wall_ruins_2`×3、`archive_cookpot_area`、`archive_sound_area` |
| [archive_hallway/long](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/long.lua#L5-L327) | 1×38、42×26 | `archive_pillar`×2、`archive_chandelier`、`archive_moon_statue`×2、`creature_area`、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×10、`wall_ruins_2`×2、`archive_sound_area` |
| [archive_hallway/three](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/three.lua#L5-L435) | 1×31、42×33 | `archive_pillar`、`archive_chandelier`、`archive_moon_statue`、`archive_rune_statue`、`archive_security_desk`、`creature_area`、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×16、`wall_ruins_2`×4、`archive_sound_area` |
| [archive_hallway/four](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/four.lua#L5-L479) | 1×24、42×40 | `archive_pillar`×2、`archive_chandelier`、`archive_moon_statue`×2、`archive_security_desk`、`ruins_vase`×3、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×17、`wall_ruins_2`×4、`archive_sound_area` |
| [archive_hallway_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway_two/one.lua#L5-L628) | 1×25、42×39 | `archive_chandelier`、`archive_lockbox_dispencer`、`archive_moon_statue`×2、`archive_rune_statue`、`archive_security_desk`、`ruins_chair`×2、`ruins_table`、`ruins_vase`、`creature_area`、`archive_security_waypoint`、`mothden_area_high`、`wall_stone_2`×24、`wall_ruins_2`×5、`archive_pillar`×2、`archive_sound_area` |
| [archive_hallway_two/two](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway_two/two.lua#L5-L443) | 1×37、42×27 | `archive_chandelier`、`archive_moon_statue`、`archive_security_desk`、`archive_rune_statue`×2、`creature_area`、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×17、`wall_ruins_2`×3、`archive_pillar`、`archive_sound_area` |
| [archive_hallway_two/long](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway_two/long.lua#L5-L327) | 1×36、42×28 | `archive_pillar`×2、`archive_chandelier`、`archive_moon_statue`×2、`creature_area`、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×10、`wall_ruins_2`×2、`archive_sound_area` |
| [archive_hallway_two/three](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway_two/three.lua#L5-L409) | 1×31、42×33 | `archive_pillar`、`archive_chandelier`、`archive_moon_statue`、`archive_rune_statue`、`archive_security_desk`、`creature_area`、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×14、`wall_ruins_2`×4、`archive_sound_area` |
| [archive_hallway_two/four](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway_two/four.lua#L5-L479) | 1×24、42×40 | `archive_pillar`×3、`archive_chandelier`、`archive_moon_statue`、`archive_security_desk`、`ruins_vase`×3、`archive_security_waypoint`、`mothden_area_low`、`wall_stone_2`×16、`wall_ruins_2`×4、`creature_area`、`archive_sound_area` |

- **区域抽取按标记执行。** `creature_area`、`archive_sound_area` 分别在随机数小于 0.2、0.5 时返回 `archive_centipede_husk`、`archive_ambient_sfx`。`mothden_area_low` 和 `mothden_area_high` 返回 `dustmothden` 的阈值分别是 0.08、0.25。模板不含该键时不会调用对应函数。[蜈蚣壳与音效](../../../../raw/current/scripts/map/maze_layouts.lua#L12-L23)、[巢](../../../../raw/current/scripts/map/maze_layouts.lua#L37-L46)、[逐对象调用](../../../../raw/current/scripts/map/object_layout.lua#L189-L198)
- **两种锅的物品入口不同。** [第一族弯道](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/two.lua#L432)的 `archive_cookpot_area` 在随机数小于 0.2 时给出带 `data.additems` 的锅，按标记中心放置。锅有容器时可在 `OnLoadPostPass` 放入 `refined_dust`。[候选记录](../../../../raw/current/scripts/map/maze_layouts.lua#L26-L34)、[锅的接线](../../../../raw/current/scripts/prefabs/cookpot.lua#L346-L362)、[物品写入](../../../../raw/current/scripts/prefabs/cookpot.lua#L203-L209)。[特殊起点的锅](../../../../raw/current/scripts/map/static_layouts/rooms/archive_start/archive_start.lua#L114-L122)则直接指定 `archive_cookpot` 场景，[OnCreate](../../../../raw/current/scripts/scenarios/archive_cookpot.lua#L4-L14) 把物品表交给箱子函数。
- **临时发放点按固定尝试次数补入。** 两组 `one` 有正式的 `archive_lockbox_dispencer`。[实际起点](../../../../raw/current/scripts/map/static_layouts/rooms/archive_start/archive_start.lua#L127-L138)另给两个临时点，[实际终点](../../../../raw/current/scripts/map/static_layouts/rooms/archive_end/archive_end.lua#L136-L206)另给三个及开关。新图 `AncientArchivePass` 在正式表存在时循环分配三种 `product_orchestrina`。若正式表长度小于 3，先算差额又把 `need` 覆写为 3，尝试三次从临时表随机搬移剩余记录。正式表缺失会跳过整个补充块，末尾仍删除临时表。[完整条件与搬移](../../../../raw/current/scripts/map/archive_worldgen.lua#L19-L54)
- **必要实体按次数汇总。** 任务要求一台主机和三个正式发放点。图按重复键累计，处理临时点后再核对总量。未被零倍率排除、未设为 `never` 且未跳过生成检查时，数量不足会使本次生成返回空。[要求](../../../../raw/current/scripts/map/tasks/ruins.lua#L235-L239)、[逐项加入](../../../../raw/current/scripts/map/network.lua#L55-L59)、[汇总](../../../../raw/current/scripts/map/network.lua#L779-L798)、[检查顺序](../../../../raw/current/scripts/map/forest_map.lua#L934-L952)、[不足时的分支](../../../../raw/current/scripts/map/forest_map.lua#L971-L980)

### 同名终点和未见挂载的方块

按本版 scripts 全部 Lua 查 `archive_fourblock`、`archive_hallway/archive_end`，并核对[完整家族表](../../../../raw/current/scripts/map/maze_layouts.lua#L156-L184)和[特殊路径拼接](../../../../raw/current/scripts/map/maze_layouts.lua#L134-L144)，未见下表文件接入原版迷宫。三份方块的地皮均铺满，名称也不足以证明存在相应出口。下表无直接场景绑定。

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [archive_fourblock/two](../../../../raw/current/scripts/map/static_layouts/rooms/archive_fourblock/two.lua#L5-L81) | 42×64 | `pillar_atrium` |
| [archive_fourblock/three](../../../../raw/current/scripts/map/static_layouts/rooms/archive_fourblock/three.lua#L5-L81) | 42×64 | `pillar_atrium` |
| [archive_fourblock/four](../../../../raw/current/scripts/map/static_layouts/rooms/archive_fourblock/four.lua#L5-L125) | 42×64 | `pillar_atrium`、`cavelight`×4 |
| [archive_hallway/archive_end](../../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/archive_end.lua#L5-L158) | 1×26、42×38 | `archive_pillar`×4、`archive_chandelier`、`archive_lockbox_dispencer_temp`×3 |

## 中庭走廊与宝箱

`atrium_hallway`、`atrium_hallway_two`、`atrium_hallway_three` 都传入遗迹区域表，`atrium_rubble` 不等于区域键 `rubble`。棋子刷新器另见[[reference/mechanisms/worldgen/maze-military#刷新器与最终实体|军事区的生成入口]]。[键名](../../../../raw/current/scripts/map/maze_layouts.lua#L5-L9)、[走廊接线](../../../../raw/current/scripts/map/maze_layouts.lua#L174-L176)

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [atrium_hallway/one](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/one.lua#L5-L380) | 1×37、21×8、29×19 | `atrium_light`×2、`dropperweb`×5、`atrium_rubble`、`ruins_table`、`ruins_rubble_table`、`ruins_rubble_chair`×5、`pandoraschest`、`atrium_fence`×11、`atrium_statue` |
| [atrium_hallway/two](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/two.lua#L5-L125) | 1×42、21×2、29×20 | `atrium_light`×3、`dropperweb`×2 |
| [atrium_hallway/long](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/long.lua#L5-L125) | 1×42、29×22 | `atrium_light`×2、`dropperweb`×2、`cave_hole` |
| [atrium_hallway/three](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/three.lua#L5-L103) | 1×39、21×1、29×24 | `atrium_light`×2、`dropperweb` |
| [atrium_hallway/four](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/four.lua#L5-L202) | 1×37、3×4、29×23 | `dropperweb`×8、`atrium_fence`×4 |
| [atrium_hallway_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/one.lua#L5-L415) | 1×43、21×15、29×6 | `sanityrock`×9、`insanityrock`×3、`atrium_fence`×14、`atrium_rubble`×2、`pandoraschest`×2、`atrium_overgrowth` |
| [atrium_hallway_two/two](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/two.lua#L5-L380) | 1×38、21×13、29×13 | `pandoraschest`、`atrium_rubble`、`atrium_fence`×26 |
| [atrium_hallway_two/long](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/long.lua#L5-L281) | 1×40、21×11、29×13 | `sanityrock`×10、`insanityrock`×3、`pandoraschest`、`knight_nightmare_spawner`×2、`rook_nightmare_spawner`、`atrium_overgrowth`×2 |
| [atrium_hallway_two/three](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/three.lua#L5-L389) | 1×39、21×6、29×19 | `atrium_fence`×10、`bishop_nightmare_spawner`×3、`atrium_rubble`、`insanityrock`×10、`sanityrock`×5 |
| [atrium_hallway_two/four](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/four.lua#L5-L202) | 1×30、21×12、29×22 | `rook_nightmare_spawner`、`bishop_nightmare_spawner`×2、`knight_nightmare_spawner`×2、`atrium_fence`×7 |
| [atrium_hallway_three/one](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_three/one.lua#L5-L158) | 1×44、29×20 | `atrium_light`×2、`atrium_statue`×4、`atrium_rubble`×2 |
| [atrium_hallway_three/two](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_three/two.lua#L5-L92) | 1×46、29×18 | `atrium_light`×2 |
| [atrium_hallway_three/long](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_three/long.lua#L5-L103) | 1×48、29×16 | `atrium_light`×2、`atrium_statue` |
| [atrium_hallway_three/three](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_three/three.lua#L5-L103) | 1×38、29×26 | `atrium_statue`、`atrium_light`×2 |
| [atrium_hallway_three/four](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_three/four.lua#L5-L202) | 1×40、29×24 | `atrium_statue`×4、`atrium_light`×8 |

走廊的直接 `scenario` 均落在 `pandoraschest` 上，指向 `chest_labyrinth`。第一族[单出口](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/one.lua#L246-L254)一个，第二族[单出口](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/one.lua#L389-L410)两个、[弯道](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/two.lua#L81-L89)和[直道](../../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/long.lua#L169-L177)各一个。新图将属性记入实体表，保留到加载的记录由 `SpawnSaveRecord` 设置脚本。加载后处理结束再运行场景，首次创建与加载分别进入装箱和陷阱初始化。[记录场景](../../../../raw/current/scripts/map/forest_map.lua#L633-L650)、[挂载](../../../../raw/current/scripts/mainfunctions.lua#L495-L503)、[执行顺序](../../../../raw/current/scripts/gamelogic.lua#L614-L635)、[分派](../../../../raw/current/scripts/components/scenariorunner.lua#L30-L42)、[场景回调](../../../../raw/current/scripts/scenarios/chest_labyrinth.lua#L59-L75)

## 旧档补建的差异

- **档案馆**　存在 `savedata.retrofit_acientarchives` 标记时清标记并调用补建。找到空地后，4×4 矩阵的非空项从两族走廊选，另用南、南、西单出口放钥匙房、起点和终点。直接写 `savedata.ents`，保留场景字段。[标记](../../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L205)、[写记录](../../../../raw/current/scripts/map/caves_retrofit_land.lua#L81-L98)、[矩阵与特殊格](../../../../raw/current/scripts/map/caves_retrofit_land.lua#L101-L133)
- **中庭**　洞穴挂载的组件读入 `retrofit_heartoftheruins`，命中后调用补建。找到空地时只从前两族选，另以北、南单出口放终点、起点。回调对普通对象直接调用 `SpawnPrefab` 并定位，未转存传入的 `scenario`。[组件](../../../../raw/current/scripts/prefabs/cave.lua#L562)、[读标记](../../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1112)、[触发](../../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L645-L650)、[补建选型](../../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L208-L227)、[对象回调](../../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L153-L172)

## 验证记录

- 源码审阅覆盖两项任务、端点和钥匙房选择、走廊数据、同名路径、场景接线、发放点处理及两种补建调用。
- 未覆盖引擎取点保证、具体掉落结果、旧档补建后续修复和模组新增引用。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
