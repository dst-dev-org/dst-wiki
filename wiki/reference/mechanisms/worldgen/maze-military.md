---
title: 遗迹军事区与坑道的网格房型
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 对照 Military 与可选的 MilitaryPits，按格型查走廊、军械房、不可通行地皮和遗迹刷新器。
aliases: [MilitaryPits, MilitaryMaze, room_armoury, pit_room_armoury, 坑道地皮, 军械房]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/tasksets/caves.lua
  - map/tasks/ruins.lua
  - map/rooms/cave/ruins.lua
  - map/layouts.lua
  - map/static_layout.lua
  - map/object_layout.lua
  - map/forest_map.lua
  - map/maze_layouts.lua
  - prefabs/ruinsrespawner.lua
  - components/workable.lua
  - components/objectspawner.lua
  - prefabs/rook.lua
  - prefabs/knight.lua
  - prefabs/bishop.lua
  - prefabs/chessjunk.lua
  - prefabs/statueruins.lua
  - prefabs/altar_prototyper.lua
  - map/static_layouts/rooms/hallway_armoury/one.lua
  - map/static_layouts/rooms/hallway_armoury/two.lua
  - map/static_layouts/rooms/hallway_armoury/long.lua
  - map/static_layouts/rooms/hallway_armoury/three.lua
  - map/static_layouts/rooms/hallway_armoury/four.lua
  - map/static_layouts/rooms/room_armoury/one.lua
  - map/static_layouts/rooms/room_armoury/two.lua
  - map/static_layouts/rooms/room_armoury/long.lua
  - map/static_layouts/rooms/room_armoury/three.lua
  - map/static_layouts/rooms/room_armoury/four.lua
  - map/static_layouts/rooms/room_armoury_two/one.lua
  - map/static_layouts/rooms/room_armoury_two/two.lua
  - map/static_layouts/rooms/room_armoury_two/long.lua
  - map/static_layouts/rooms/room_armoury_two/three.lua
  - map/static_layouts/rooms/room_armoury_two/four.lua
  - map/static_layouts/rooms/pit_hallway_armoury/one.lua
  - map/static_layouts/rooms/pit_hallway_armoury/two.lua
  - map/static_layouts/rooms/pit_hallway_armoury/long.lua
  - map/static_layouts/rooms/pit_hallway_armoury/three.lua
  - map/static_layouts/rooms/pit_hallway_armoury/four.lua
  - map/static_layouts/rooms/pit_room_armoury/one.lua
  - map/static_layouts/rooms/pit_room_armoury/two.lua
  - map/static_layouts/rooms/pit_room_armoury/long.lua
  - map/static_layouts/rooms/pit_room_armoury/three.lua
  - map/static_layouts/rooms/pit_room_armoury/four.lua
  - map/static_layouts/rooms/pit_room_armoury_two/one.lua
  - map/static_layouts/rooms/pit_room_armoury_two/two.lua
  - map/static_layouts/rooms/pit_room_armoury_two/long.lua
  - map/static_layouts/rooms/pit_room_armoury_two/three.lua
  - map/static_layouts/rooms/pit_room_armoury_two/four.lua
reliability: verified
validation: source-reviewed
status: active
---

# 遗迹军事区与坑道的网格房型

## 快速判断

- **职责与适用**　新图使用 `cave_default` 时，`Military` 在主列表，`MilitaryPits` 是可选任务。两者都取 `MilitaryEntrance` 与 `MilitaryMaze`，具体拼哪一族由任务决定。[任务分组](../../../../raw/current/scripts/map/tasksets/caves.lua#L38-L65)、[两组候选](../../../../raw/current/scripts/map/tasks/ruins.lua#L58-L86)
- **优先使用**　要改坑道边缘，查 `pit_*` 的地皮。要改入口或营房，查同名房间的 `countstaticlayouts` 与顶层布局。[房间布置](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L271-L300)、[入口布局](../../../../raw/current/scripts/map/layouts.lua#L800)、[营房布局](../../../../raw/current/scripts/map/layouts.lua#L819)
- **重要副作用**　坑道模板写入的编号 1 会覆盖落点原有地皮。新图后续还会按不可通行地皮清理实体记录。[地皮映射](../../../../raw/current/scripts/map/static_layout.lua#L31)、[写入](../../../../raw/current/scripts/map/object_layout.lua#L391-L392)、[筛除实体](../../../../raw/current/scripts/map/forest_map.lua#L901-L910)
- **修改边界**　`bosses` 在这两组中各只有一个房型目录，该目录也能在正值格被抽到。负值标记不能用作生成某种生物的保证。[坑道表](../../../../raw/current/scripts/map/tasks/ruins.lua#L69)、[普通表](../../../../raw/current/scripts/map/tasks/ruins.lua#L85)、[按符号取表](../../../../raw/current/scripts/map/forest_map.lua#L816-L821)

## 关键流程

### 从任务找到实际目录

`MilitaryEntrance` 带 `MazeEntrance`，`MilitaryMaze` 带 `Maze` 且初始地皮为 `IMPASSABLE`。`Barracks` 的标签仅有 `Nightmare`，同样能通过独立分布表贡献棋子刷新器。改网格不能顺带清除营房那部分。[入口与迷宫](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L271-L288)、[营房的独立来源](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L292-L312)

| 任务 | 显式房间数（MilitaryMaze / Barracks） | 正值格从中抽一个 | 负值格 |
|---|---|---|---|
| [Military](../../../../raw/current/scripts/map/tasks/ruins.lua#L74-L86) | 4 / 1 | `room_armoury`、`hallway_armoury`、`room_armoury_two` | `room_armoury_two` |
| [MilitaryPits](../../../../raw/current/scripts/map/tasks/ruins.lua#L58-L70) | 3 / 3 | `pit_room_armoury`、`pit_hallway_armoury`、`pit_room_armoury_two` | `pit_room_armoury_two` |

两项的背景房间也都是 `MilitaryMaze`。引擎给出格位后，普通分支会把距入口质心最近的格改成正值四通，再按表选择。方向和尺寸换算见[[reference/mechanisms/worldgen/maze-cells#出口编号和模板选择|出口与模板选择]]。[取点](../../../../raw/current/scripts/map/forest_map.lua#L709-L721)、[最近格覆盖与候选](../../../../raw/current/scripts/map/forest_map.lua#L816-L821)、[注册目录](../../../../raw/current/scripts/map/maze_layouts.lua#L161-L173)

### 刷新器与最终实体

表中以 `_spawner` 结尾的军事对象走 `RuinsRespawner.WorldGen`。该工厂把世界生成名注册为目标名加 `_spawner`，实例构造时改名为目标名加 `_ruinsrespawner_inst`，置重置标记并排定零延时尝试。实际尝试须有标记且跟踪列表为空。它先对半径 1 内有 `workable` 的对象调用 `Destroy`（排除 `INLIMBO` 和工作动作为 `NET` 的对象），再让 `objectspawner` 生成目标并执行已配置的回调。`Destroy` 还检查 `CanBeWorked()`，不保证清空周围所有障碍。[工作判定](../../../../raw/current/scripts/components/workable.lua#L73-L75)、[生成并接管](../../../../raw/current/scripts/components/objectspawner.lua#L37-L40)。另有读档后检查和世界 `resetruins` 事件，不能把初次布局表当作每次重置时重新抽取的房型表。[注册与初次尝试](../../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L103)、[实际生成门槛](../../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L13-L33)、[读档与事件](../../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L46-L75)

对应工厂调用可按对象查[rook_nightmare](../../../../raw/current/scripts/prefabs/rook.lua#L294)、[knight_nightmare](../../../../raw/current/scripts/prefabs/knight.lua#L635)、[bishop_nightmare](../../../../raw/current/scripts/prefabs/bishop.lua#L444)、[chessjunk](../../../../raw/current/scripts/prefabs/chessjunk.lua#L252)、[雕像](../../../../raw/current/scripts/prefabs/statueruins.lua#L347-L350)、[ancient_altar_broken](../../../../raw/current/scripts/prefabs/altar_prototyper.lua#L506)。`nightmarelight` 是布局直接写的类型。[[reference/mechanisms/worldgen/maze-residential#定位猴桶来源|住宅猴桶]]也用这个工厂，[[reference/mechanisms/worldgen/maze-archive-atrium#中庭走廊与宝箱|中庭走廊]]也有棋子刷新器。

## 按出口查布局

以下每份均为 32×32、单格 16×16 像素，按[[reference/mechanisms/worldgen/maze-cells#tiled-采样和定位写入|采样与定位规则]]得到 8×8 格。1、21、25、27 依次为 `IMPASSABLE`、`UNDERROCK`、`BRICK`、`TILES`。表内对象均按原始层计数，未见直接 `scenario`。普通走廊未传区域表，其余五族传入 `ruins_areas`，下列对象没有与 `rubble`、`debris` 同名的键。[编号](../../../../raw/current/scripts/map/static_layout.lua#L31-L34)、[区域键](../../../../raw/current/scripts/map/maze_layouts.lua#L5-L9)、[参数差异](../../../../raw/current/scripts/map/maze_layouts.lua#L161-L173)

### 普通军事区

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [hallway_armoury/one](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_armoury/one.lua#L5-L78) | 21×56、25×8 | 空 |
| [hallway_armoury/two](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_armoury/two.lua#L5-L81) | 21×48、25×16 | `knight_nightmare_spawner` |
| [hallway_armoury/long](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_armoury/long.lua#L5-L81) | 21×48、25×16 | `knight_nightmare_spawner` |
| [hallway_armoury/three](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_armoury/three.lua#L5-L81) | 21×42、25×22 | `nightmarelight` |
| [hallway_armoury/four](../../../../raw/current/scripts/map/static_layouts/rooms/hallway_armoury/four.lua#L5-L81) | 21×36、25×28 | `rook_nightmare_spawner` |
| [room_armoury/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/one.lua#L5-L125) | 21×26、25×16、27×22 | `chessjunk_spawner`、`knight_nightmare_spawner`、`ruins_statue_head_spawner`、`ancient_altar_broken_spawner`、`bishop_nightmare_spawner` |
| [room_armoury/two](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/two.lua#L5-L114) | 21×24、25×16、27×24 | `chessjunk_spawner`×2、`knight_nightmare_spawner`、`ruins_statue_head_spawner` |
| [room_armoury/long](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/long.lua#L5-L92) | 21×39、25×11、27×14 | `chessjunk_spawner`、`ruins_statue_head_spawner` |
| [room_armoury/three](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/three.lua#L5-L114) | 21×22、25×22、27×20 | `ruins_statue_mage_spawner`、`ruins_statue_head_nogem_spawner`、`knight_nightmare_spawner`、`bishop_nightmare_spawner` |
| [room_armoury/four](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/four.lua#L5-L81) | 21×31、25×21、27×12 | `nightmarelight` |
| [room_armoury_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury_two/one.lua#L5-L125) | 21×26、25×16、27×22 | `chessjunk_spawner`、`knight_nightmare_spawner`、`ruins_statue_head_spawner`、`ancient_altar_broken_spawner`、`bishop_nightmare_spawner` |
| [room_armoury_two/two](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury_two/two.lua#L5-L114) | 21×24、25×16、27×24 | `chessjunk_spawner`×2、`knight_nightmare_spawner`、`ruins_statue_head_spawner` |
| [room_armoury_two/long](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury_two/long.lua#L5-L125) | 21×24、25×16、27×24 | `chessjunk_spawner`×2、`rook_nightmare_spawner`、`nightmarelight`×2 |
| [room_armoury_two/three](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury_two/three.lua#L5-L114) | 21×22、25×22、27×20 | `ruins_statue_mage_spawner`、`ruins_statue_head_nogem_spawner`、`knight_nightmare_spawner`、`bishop_nightmare_spawner` |
| [room_armoury_two/four](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury_two/four.lua#L5-L103) | 21×20、25×28、27×16 | `ruins_statue_mage_spawner`、`nightmarelight`×2 |

### 坑道军事区

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [pit_hallway_armoury/one](../../../../raw/current/scripts/map/static_layouts/rooms/pit_hallway_armoury/one.lua#L5-L78) | 1×28、21×20、25×16 | 空 |
| [pit_hallway_armoury/two](../../../../raw/current/scripts/map/static_layouts/rooms/pit_hallway_armoury/two.lua#L5-L81) | 1×32、21×16、25×16 | `knight_nightmare_spawner` |
| [pit_hallway_armoury/long](../../../../raw/current/scripts/map/static_layouts/rooms/pit_hallway_armoury/long.lua#L5-L81) | 1×32、21×16、25×16 | `knight_nightmare_spawner` |
| [pit_hallway_armoury/three](../../../../raw/current/scripts/map/static_layouts/rooms/pit_hallway_armoury/three.lua#L5-L81) | 1×24、21×18、25×22 | `nightmarelight` |
| [pit_hallway_armoury/four](../../../../raw/current/scripts/map/static_layouts/rooms/pit_hallway_armoury/four.lua#L5-L81) | 1×16、21×20、25×28 | `rook_nightmare_spawner` |
| [pit_room_armoury/one](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury/one.lua#L5-L114) | 1×27、21×7、25×11、27×19 | `chessjunk_spawner`×2、`bishop_nightmare_spawner`、`ruins_statue_head_spawner` |
| [pit_room_armoury/two](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury/two.lua#L5-L103) | 1×26、21×8、25×13、27×17 | `chessjunk_spawner`、`ruins_statue_mage_spawner`、`bishop_nightmare_spawner` |
| [pit_room_armoury/long](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury/long.lua#L5-L92) | 1×24、21×15、25×11、27×14 | `chessjunk_spawner`、`ruins_statue_head_spawner` |
| [pit_room_armoury/three](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury/three.lua#L5-L114) | 1×17、21×16、25×19、27×12 | `nightmarelight`×2、`rook_nightmare_spawner`、`chessjunk_spawner` |
| [pit_room_armoury/four](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury/four.lua#L5-L81) | 1×13、21×18、25×21、27×12 | `nightmarelight` |
| [pit_room_armoury_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury_two/one.lua#L5-L125) | 1×24、21×2、25×16、27×22 | `chessjunk_spawner`、`knight_nightmare_spawner`、`ruins_statue_head_spawner`、`ancient_altar_broken_spawner`、`bishop_nightmare_spawner` |
| [pit_room_armoury_two/two](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury_two/two.lua#L5-L114) | 1×20、21×4、25×16、27×24 | `chessjunk_spawner`×2、`knight_nightmare_spawner`、`ruins_statue_head_spawner` |
| [pit_room_armoury_two/long](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury_two/long.lua#L5-L125) | 1×20、21×4、25×16、27×24 | `chessjunk_spawner`×2、`rook_nightmare_spawner`、`nightmarelight`×2 |
| [pit_room_armoury_two/three](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury_two/three.lua#L5-L114) | 1×16、21×6、25×22、27×20 | `ruins_statue_mage_spawner`、`ruins_statue_head_nogem_spawner`、`knight_nightmare_spawner`、`bishop_nightmare_spawner` |
| [pit_room_armoury_two/four](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury_two/four.lua#L5-L103) | 1×12、21×8、25×28、27×16 | `ruins_statue_mage_spawner`、`nightmarelight`×2 |

## 常见陷阱与限制

- **用单出口检查损坏祭坛的来源。** 普通军事区的 [room_armoury/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/one.lua#L114) 和 [room_armoury_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_armoury_two/one.lua#L114) 各带一个 `ancient_altar_broken_spawner`。坑道仅 [pit_room_armoury_two/one](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury_two/one.lua#L114) 带它，[pit_room_armoury/one](../../../../raw/current/scripts/map/static_layouts/rooms/pit_room_armoury/one.lua#L78-L114) 只列废料、主教和雕像刷新器。两组走廊的 `one` 对象层都为空。两项原版任务均未设 `archive` 或 `special`，有格位时会先把距首个入口质心最近的一格改成正值四通，即使原为负值单出口，该格也按 `rooms` 选 [four](../../../../raw/current/scripts/map/maze_layouts.lua#L114-L115)。[距离排序](../../../../raw/current/scripts/map/forest_map.lua#L712-L721)、[覆盖与选表](../../../../raw/current/scripts/map/forest_map.lua#L816-L821)
- **改坑道时逐格比对。** 例如两份走廊 `one` 的砖地从普通版 8 格变成坑道版 16 格。第一组军械房的 `three` 甚至由雕像与棋子组合变为两盏 `nightmarelight`、一个车刷新器及一个废料刷新器。只替换 `UNDERROCK` 无法得到相同结果。

## 验证记录

- 源码审阅覆盖两种任务、六族模板、地皮与对象统计、刷新器注册及初次尝试条件。
- 未覆盖原生选点概率、每个目标的回调细节或重置后的实际地图。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
