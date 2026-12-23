---
title: 洞穴迷宫的出口拼装与石窟起点
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 按 Maze 标签和出口编号追查洞穴网格的选型、旋转与落点，区分已注册的通用房型和未见挂载的石窟起点。
aliases: [maze_tiles, MAZE_CELL_EXITS, GetPointsForMetaMaze, 迷宫出口方向, grotto_start]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/forest_map.lua
  - map/maze_layouts.lua
  - map/object_layout.lua
  - map/tasksets.lua
  - map/tasks.lua
  - map/rooms.lua
  - map/tasksets/caves.lua
  - map/level.lua
  - util.lua
  - map/task.lua
  - map/storygen.lua
  - map/network.lua
  - map/maptags.lua
  - constants.lua
  - map/static_layout.lua
  - prefabswaps.lua
  - map/tasks/ruins.lua
  - map/static_layouts/rooms/room/one.lua
  - map/static_layouts/rooms/room/two.lua
  - map/static_layouts/rooms/room/long.lua
  - map/static_layouts/rooms/room/three.lua
  - map/static_layouts/rooms/room/four.lua
  - map/static_layouts/rooms/hallway/one.lua
  - map/static_layouts/rooms/hallway/two.lua
  - map/static_layouts/rooms/hallway/long.lua
  - map/static_layouts/rooms/hallway/three.lua
  - map/static_layouts/rooms/hallway/four.lua
  - map/static_layouts/rooms/room_open/one.lua
  - map/static_layouts/rooms/room_open/two.lua
  - map/static_layouts/rooms/room_open/long.lua
  - map/static_layouts/rooms/room_open/three.lua
  - map/static_layouts/rooms/room_open/four.lua
  - map/static_layouts/grotto/grotto_start.lua
  - map/layouts.lua
  - map/rooms/cave/bluemush.lua
  - map/rooms/cave/ruins.lua
  - map/graphnode.lua
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴迷宫的出口拼装与石窟起点

## 快速判断

- **职责与适用**　洞穴新图把带 `Maze` 的房间按任务汇总，再把引擎返回的每个点当成一格布置。格数取决于返回的点集，不能直接套用任务表的房间数。[取点与排序](../../../../raw/current/scripts/map/forest_map.lua#L705-L721)
- **优先使用**　查出口是否接对，先找格型编号，再核对任务的 `maze_tiles` 与被选目录。单独改 `room` 的地皮不会替换其他目录。[入口与家族表](../../../../raw/current/scripts/map/maze_layouts.lua#L157-L173)、[选取实际布局](../../../../raw/current/scripts/map/object_layout.lua#L168-L173)
- **重要副作用**　给定格位时，非零地皮直接写入地图，实体另经坐标变换入表。原始对象数只能用来核对模板。[定位写地皮](../../../../raw/current/scripts/map/object_layout.lua#L370-L400)、[后续筛除](../../../../raw/current/scripts/map/forest_map.lua#L901-L926)
- **修改边界**　`Labyrinth` 另走 `RunMaze`，在类型为 0 的点直接登记带 `chest_labyrinth` 的箱子。改这里的五种网格模板不能调整那条路径。[另一套迷宫](../../../../raw/current/scripts/map/forest_map.lua#L655-L678)

## 关键流程

### 任务和房间如何配对

1. 原版分别加载[洞穴任务集](../../../../raw/current/scripts/map/tasksets.lua#L78)、[遗迹任务](../../../../raw/current/scripts/map/tasks.lua#L133)和[遗迹房间](../../../../raw/current/scripts/map/rooms.lua#L70)。`cave_default` 的主列表含 `ArchiveMaze`、`Residential`、`Military`、`AtriumMaze`，另有 `MilitaryPits`、`Residential2`、`Residential3` 等可选项。未改表时主列表先入列，可选表原地洗牌后取 8 项。[档案馆](../../../../raw/current/scripts/map/tasksets/caves.lua#L3-L19)、[主列表与可选列表](../../../../raw/current/scripts/map/tasksets/caves.lua#L38-L68)、[任务集 ID](../../../../raw/current/scripts/map/tasksets/caves.lua#L101)、[入列顺序](../../../../raw/current/scripts/map/level.lua#L123-L145)、[原地洗牌](../../../../raw/current/scripts/util.lua#L866-L872)
2. `Task` 保留 `maze_tiles` 和 `maze_tile_size`，建图时传给任务图节点。房间的 `Maze`、`MazeEntrance` 转成全局标签，分别按任务 ID 收集房间 ID。自定义任务只填房型表还不够。[字段](../../../../raw/current/scripts/map/task.lua#L28-L29)、[建图](../../../../raw/current/scripts/map/storygen.lua#L1285)、[图上存储](../../../../raw/current/scripts/map/network.lua#L48-L49)、[标签转换](../../../../raw/current/scripts/map/maptags.lua#L32-L36)、[房间所属任务](../../../../raw/current/scripts/map/storygen.lua#L1311-L1316)、[全局分组](../../../../raw/current/scripts/map/storygen.lua#L1196-L1204)
3. 有 `Maze` 组才调 `GetPointsForMetaMaze`，格边长参数缺省为 8。返回非空横坐标数组后才读房型表，并用同任务首个 `MazeEntrance` 的质心算距离平方。这里直接索引入口，缺入口不能指望回退到任意房间。[调用与前提](../../../../raw/current/scripts/map/forest_map.lua#L706-L721)

### 出口编号和模板选择

以北、东、南、西分别为 1、2、4、8，方向相加得编号。下表列**逻辑出口**，字母后缀指所用旋转，例如 7 对应北东南三面，缺西。0 是 `NO_EXITS`，逆表从 1 起，不能把 0 当有效布局名传给 `Place`。[编号及逆表](../../../../raw/current/scripts/constants.lua#L1400-L1436)、[路径及强制旋转](../../../../raw/current/scripts/map/maze_layouts.lua#L54-L117)、[放置入口](../../../../raw/current/scripts/map/object_layout.lua#L516-L520)

| 文件名 | 编号与出口 | 布局键与强制旋转 |
|---|---|---|
| `one` | 1 北、2 东、4 南、8 西 | `SINGLE_*`，按该方向 |
| `two` | 3 北东、6 东南、12 南西、9 西北 | `L_*`，依次北、东、南、西 |
| `long` | 5 南北、10 东西 | `TUNNEL_NS` 朝北、`TUNNEL_EW` 朝东 |
| `three` | 7 北东南、14 东南西、13 南西北、11 西北东 | `THREE_WAY_N/E/S/W`，依次北、东、南、西 |
| `four` | 15 四向 | `FOUR_WAY` 朝北 |

常规工厂把五个文件展开为 15 个键，特殊工厂把一个指定文件展开为四个单出口键。两者均填起始与填充掩码。普通格正值从 `rooms` 抽目录，负值取反查出口并从 `bosses` 抽目录。没有 `archive` 和 `special` 的任务还会先把最近点改为正的 15，即便原值为负也按普通四通选。特殊任务先分配专用格，见[[reference/mechanisms/worldgen/maze-archive-atrium#特殊格的先后顺序|档案馆与中庭的端点规则]]。[常规掩码](../../../../raw/current/scripts/map/maze_layouts.lua#L120-L126)、[特殊布局](../../../../raw/current/scripts/map/maze_layouts.lua#L134-L149)、[档案馆剩余点](../../../../raw/current/scripts/map/forest_map.lua#L747-L757)、[中庭及普通分支](../../../../raw/current/scripts/map/forest_map.lua#L801-L822)

`LayoutForDefinition` 在迷宫分支用 `Layouts[name]` 确认出口键，再从 `AllLayouts` 取所选家族的同名键并深拷贝。缺省 `choices` 会从整个家族表抽取，无法保证抽到支持该出口的家族。显式候选应非空且覆盖所需键，尤其不要让只支持单出口的特殊布局参与普通三通抽取。[查表顺序](../../../../raw/current/scripts/map/object_layout.lua#L145-L178)、[从表中选值](../../../../raw/current/scripts/util.lua#L259-L277)

### Tiled 采样和定位写入

- `StaticLayout.Get` 载入指定模块，按 `ceil(64 / tilewidth)` 取步长。对下表每份 32×32、单格 16×16 像素的图，从 `BG_TILES` 第 4、8、…、32 行各取第 1、5、…、29 列，得到 8×8 格。表中统计采样后的编号，0 跳过，1 是 `IMPASSABLE`，其余按一基 `GROUND_TYPES` 解释。[地皮表](../../../../raw/current/scripts/map/static_layout.lua#L27-L37)、[载入与采样](../../../../raw/current/scripts/map/static_layout.lua#L40-L74)
- 名含 `FG_OBJECTS` 的对象层都进入转换。过滤停用项并解析代理后，矩形中心按 64 像素换一格，再减半幅得到相对坐标。对象属性的点分键可以形成嵌套表。[对象读取](../../../../raw/current/scripts/map/static_layout.lua#L75-L110)、[代理](../../../../raw/current/scripts/prefabswaps.lua#L91-L92)、[停用判定](../../../../raw/current/scripts/prefabswaps.lua#L235-L236)
- `areas` 中命中的对象类型按面积和对象记录调用函数，字符串结果在矩形内选点，表结果可自带坐标和属性。展开后清除匹配的区域键。遗迹的 `rubble` 返回空，`debris` 按面积的四分之一向下取整抽 `rocks`。键须完全相同，不能凭名字含 `rubble` 就删对象。[区域展开](../../../../raw/current/scripts/map/object_layout.lua#L187-L225)、[清除区域键](../../../../raw/current/scripts/map/object_layout.lua#L230-L241)、[遗迹回调](../../../../raw/current/scripts/map/maze_layouts.lua#L5-L9)、[循环次数](../../../../raw/current/scripts/util.lua#L312-L319)
- `Place` 指定位置后，强制旋转覆盖随机变换，两轴翻转符号再取反。非零格写在位置加一基列行处，跳过 `ReserveSpace`。对边长 8 的方阵，实体以位置加 (4.5, 4.5) 为中心，叠加变换后的偏移。新图回调再预留实体点，换算世界坐标并带出 `data`、`id`、`scenario`。[旋转与双轴取反](../../../../raw/current/scripts/map/object_layout.lua#L330-L371)、[地皮与半边长](../../../../raw/current/scripts/map/object_layout.lua#L391-L404)、[定位分支](../../../../raw/current/scripts/map/object_layout.lua#L415-L434)、[实体落点](../../../../raw/current/scripts/map/object_layout.lua#L445-L481)、[写入生成记录](../../../../raw/current/scripts/map/forest_map.lua#L623-L650)

## 通用房型与石窟起点

`room` 提供出口键表，也是 `AllLayouts.default` 的数据源。`hallway`、`room_open` 另有自己的键。检索本版 Lua 的 `maze_tiles` 赋值、出口常量和定位调用，遗迹任务明确给出的候选未列这三族。下表是**已装表**的数据，均无直接 `scenario`。9、25、27、29、3 分别为 `WOODFLOOR`、`BRICK`、`TILES`、`TRIM`、`ROCKY`。[装表](../../../../raw/current/scripts/map/maze_layouts.lua#L157-L170)、[住宅及军事候选](../../../../raw/current/scripts/map/tasks/ruins.lua#L52-L85)、[另一住宅任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L200)、[特殊任务候选](../../../../raw/current/scripts/map/tasks/ruins.lua#L229-L247)

| 房型与源码 | 采样地皮编号 × 格数 | 对象类型与数量（省略 ×1） |
|---|---|---|
| [room/one](../../../../raw/current/scripts/map/static_layouts/rooms/room/one.lua#L5-L81) | 0×26、9×38 | `pigtorch` |
| [room/two](../../../../raw/current/scripts/map/static_layouts/rooms/room/two.lua#L5-L81) | 0×24、9×40 | `pigtorch` |
| [room/long](../../../../raw/current/scripts/map/static_layouts/rooms/room/long.lua#L5-L81) | 0×24、9×40 | `pigtorch` |
| [room/three](../../../../raw/current/scripts/map/static_layouts/rooms/room/three.lua#L5-L81) | 0×22、9×42 | `pigtorch` |
| [room/four](../../../../raw/current/scripts/map/static_layouts/rooms/room/four.lua#L5-L81) | 0×20、9×44 | `pigtorch` |
| [hallway/one](../../../../raw/current/scripts/map/static_layouts/rooms/hallway/one.lua#L5-L81) | 0×56、9×2、25×6 | `pigtorch` |
| [hallway/two](../../../../raw/current/scripts/map/static_layouts/rooms/hallway/two.lua#L5-L81) | 0×48、29×16 | `pigtorch` |
| [hallway/long](../../../../raw/current/scripts/map/static_layouts/rooms/hallway/long.lua#L5-L81) | 0×48、29×16 | `pigtorch` |
| [hallway/three](../../../../raw/current/scripts/map/static_layouts/rooms/hallway/three.lua#L5-L81) | 0×42、9×22 | `pigtorch` |
| [hallway/four](../../../../raw/current/scripts/map/static_layouts/rooms/hallway/four.lua#L5-L81) | 0×36、27×28 | `pigtorch` |
| [room_open/one](../../../../raw/current/scripts/map/static_layouts/rooms/room_open/one.lua#L5-L78) | 3×20、27×44 | 空 |
| [room_open/two](../../../../raw/current/scripts/map/static_layouts/rooms/room_open/two.lua#L5-L78) | 3×12、27×52 | 空 |
| [room_open/long](../../../../raw/current/scripts/map/static_layouts/rooms/room_open/long.lua#L5-L78) | 3×10、27×54 | 空 |
| [room_open/three](../../../../raw/current/scripts/map/static_layouts/rooms/room_open/three.lua#L5-L78) | 3×12、27×52 | 空 |
| [room_open/four](../../../../raw/current/scripts/map/static_layouts/rooms/room_open/four.lua#L5-L78) | 3×18、27×46 | 空 |

**石窟起点的反例**　[grotto_start](../../../../raw/current/scripts/map/static_layouts/grotto/grotto_start.lua#L5-L8) 是 8×8、单格 64×64 像素，[背景](../../../../raw/current/scripts/map/static_layouts/grotto/grotto_start.lua#L38-L46)为 33 格 `CAVE`（12）和 31 格零。[FG_OBJECTS_DEBUG](../../../../raw/current/scripts/map/static_layouts/grotto/grotto_start.lua#L50-L135) 含 4 个 `cavelight_small`、2 个 `cavelight`、`multiplayer_portal` 与 `spawnpoint_master` 各 1，[普通对象层为空](../../../../raw/current/scripts/map/static_layouts/grotto/grotto_start.lua#L147-L152)，未声明场景脚本。若交给同一转换器，带 DEBUG 后缀的层也匹配。

查本版 scripts 下 Lua 的 `grotto_start`、`static_layouts/grotto/`、动态路径拼接及迷宫工厂实参，未见原版载入这份起点。实际的 `GrottoPoolBig` 和 `GrottoPoolSmall` 分别引用顶层水池文件，见[水池映射](../../../../raw/current/scripts/map/layouts.lua#L1193-L1194)、[月亮蘑菇林布置](../../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L127-L136)。不能用调试层里的传送门推断洞穴默认出生点。

## 常见陷阱与限制

`LightHut` 确实在房间的 `countstaticlayouts` 里写了 `THREE_WAY_N`，该路径走不带候选的 `Convert`。但检索本版 Lua 的 `LightHut`，住宅任务那一行是注释。需要稳定选择目录时，对照[[reference/mechanisms/worldgen/maze-residential|住宅房间与走廊]]或[[reference/mechanisms/worldgen/maze-military|军事区和坑道]]的任务表。[房间定义](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L238-L245)、[住宅列表](../../../../raw/current/scripts/map/tasks/ruins.lua#L44-L49)、[静态布局调用](../../../../raw/current/scripts/map/graphnode.lua#L259-L268)、[Convert](../../../../raw/current/scripts/map/object_layout.lua#L509-L513)

## 验证记录

- 源码审阅覆盖洞穴任务标签、正负格型、家族选择、采样定位、通用模板和石窟起点的引用范围。
- 未覆盖引擎内部取点算法、各朝向实地通行性及模组额外挂载。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
