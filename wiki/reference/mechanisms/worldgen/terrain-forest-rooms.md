---
title: 森林生物房间、空白地形与虫洞配对
created: "2026-12-12"
updated: "2026-12-20"
type: mechanism
summary: 分清森林默认与经典任务选用的生物房间、备用地形模板，以及任务集布置虫洞和洞口的路径。
aliases: [BeeClearing, BeeQueenBee, BeefalowPlain, SpiderVillage, BurntForestStart, SafeSwamp, TallbirdNests, BGDirt, BGImpassableRock, WormholeGrass, wormhole_MARKER, GrassySinkhole]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/locations.lua
  - map/levels/forest.lua
  - map/levels.lua
  - map/tasksets/forest.lua
  - map/rooms.lua
  - map/rooms/forest/bee.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/rooms/forest/beefalo.lua
  - map/tasks.lua
  - map/rooms/forest/spider.lua
  - map/tasks/forest.lua
  - map/graphnode.lua
  - map/rooms/forest/starts.lua
  - map/rooms/forest/tallbird.lua
  - map/rooms/forest/terrain_dirt.lua
  - map/rooms/forest/terrain_impassable.lua
  - map/storygen.lua
  - constants.lua
  - map/tasks/maxwell.lua
  - map/tasks/caves.lua
  - map/tasksets/caves.lua
  - map/forest_map.lua
  - map/maptags.lua
  - map/rooms/forest/wormhole.lua
  - map/level.lua
  - map/static_layouts/wormhole_grass.lua
  - map/static_layouts/cave_entrance.lua
  - map/layouts.lua
  - map/network.lua
reliability: verified
validation: source-reviewed
status: active
---

# 森林生物房间、空白地形与虫洞配对

## 快速判断

- **优先使用**　`SURVIVAL_TOGETHER` 继承地表的 `default`，`SURVIVAL_TOGETHER_CLASSIC` 覆盖为 `classic` 并设 `hideinfrontend=true`。[生存预设](../../../../raw/current/scripts/map/levels/forest.lua#L255-L260) [经典预设](../../../../raw/current/scripts/map/levels/forest.lua#L600-L607) [位置合并](../../../../raw/current/scripts/map/levels.lua#L399-L411) 对照 `classic` 时先查主任务与可选任务，再决定改哪个房间。两者都有蜂群和草原主任务，`Kill the spiders` 则都在可选表中。[位置](../../../../raw/current/scripts/map/locations.lua#L2-L12) [默认](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L39) [经典](../../../../raw/current/scripts/map/tasksets/forest.lua#L80-L104)
- **重要副作用**　两个任务集都通过 `set_pieces` 分配虫洞和洞口布局。调整 `Wormhole`、`Sinkhole` 房间的 `countprefabs` 不会改动任务集的布局请求数。[默认配置](../../../../raw/current/scripts/map/tasksets/forest.lua#L50-L54) [经典配置](../../../../raw/current/scripts/map/tasksets/forest.lua#L112-L115)
- **修改边界**　`map/rooms` 加载下述八组定义，房间注册与任务选入要分别核对。下列为原版模板，在 `modworldgenmain.lua` 调整时见 [[reference/api/worldgen/add-room|AddRoom]] 与 [[reference/api/worldgen/add-task|AddRoomPreInit]]。[生物和虫洞](../../../../raw/current/scripts/map/rooms.lua#L42-L51) [起点和地形](../../../../raw/current/scripts/map/rooms.lua#L73-L81)

## 关键流程

### 生物房间如何入列

表中地皮省略 `WORLD_TILES.` 前缀，分布值指 `distributepercent`，权重指 `distributeprefabs` 内的相对值。计数列的是 `countprefabs` 请求。普通节点的先后次序、可用点不足与后续过滤见 [[reference/mechanisms/worldgen/terrain-presets#房间计数与布点|房间计数与布点]]。

| 房间与地皮 | 计数或分布 | 任务入口 |
|---|---|---|
| [BeeClearing](../../../../raw/current/scripts/map/rooms/forest/bee.lua#L2-L9) · GRASS | `fireflies` 1、`flower` 6、`beehive` 1 | [Beeeees!](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L65-L76) 一份，可选 [Frogs and bugs](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L245-L256) 也取一份 |
| [BeeQueenBee](../../../../raw/current/scripts/map/rooms/forest/bee.lua#L14-L29) · GRASS | `beequeenhive`、`beehive` 各 1，`wasphive` 1–2。分布 0.45，`flower` 5、两种浆果丛 0.5 与 0.25、`sapling` 0.2 | `Beeeees!` 另取一份，不能只改上行蜂巢计数来调整这个房间 |
| [BeefalowPlain](../../../../raw/current/scripts/map/rooms/forest/beefalo.lua#L2-L9) · SAVANNA | 分布 0.05，`grass` 0.01、`beefalo` 0.02 | [Great Plains](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L37-L47) 取 2–4 份，因 [SIZE_VARIATION](../../../../raw/current/scripts/map/tasks.lua#L5) 为 3。[For a nice walk](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L110-L121) 另取一份 |
| [SpiderVillage](../../../../raw/current/scripts/map/rooms/forest/spider.lua#L28-L48) · ROCKY | `goldnugget` 4–6、`spiderden` 6–8。分布 0.1，`rock1`、`rock2`、`rocks` 各 1 | [Kill the spiders](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L174-L185) 选中后取两份 |
| [SpiderCity](../../../../raw/current/scripts/map/rooms/forest/spider.lua#L5-L23) · FOREST | `goldnugget` 4–6。分布 0.3，`evergreen_sparse` 3、`spiderden` 0.3 | [Lots-o-Spiders](../../../../raw/current/scripts/map/tasks/forest.lua#L409-L420) 取一份并配两份 `SpiderVillage`，该任务在两份森林名单中都未列 |
| [SpiderVillageSwamp](../../../../raw/current/scripts/map/rooms/forest/spider.lua#L52-L72) · MARSH | 金块和蛛巢计数同 `SpiderVillage`。分布 0.1，`marsh_tree`、`marsh_bush` 各 1 | [Tentacle-Blocked Spider Swamp](../../../../raw/current/scripts/map/tasks/forest.lua#L396-L406)、[Spider swamp](../../../../raw/current/scripts/map/tasks/forest.lua#L463-L473) 各取一份，两任务也未入两份名单 |

要改蛛巢初始数据，检查 `contents.prefabdata.spiderden`。`SpiderCity` 把 `math.random() < 0.2` 分支写成 `growable.stage=3`，否则为 2。两种 Village 对应 2 和 1。普通计数与散布均会携带该函数，陆地检查通过后写实体数据时才调用。这里核到生成记录中的阶段字段。[计数传递](../../../../raw/current/scripts/map/graphnode.lua#L407-L415) [分布传递](../../../../raw/current/scripts/map/graphnode.lua#L457-L463) [检查地皮](../../../../raw/current/scripts/map/graphnode.lua#L238-L244) [写入记录](../../../../raw/current/scripts/map/graphnode.lua#L208-L228)

### 备用起点与地形

以下模板可按名查到。`map/tasks/forest` 登记的任务与实际 `default`、`classic` 名单之间有差异，不能通过文件名或 Start 后缀判断是否启用。[加载](../../../../raw/current/scripts/map/tasks.lua#L127-L135) [登记](../../../../raw/current/scripts/map/tasks.lua#L57-L59) [默认起始任务](../../../../raw/current/scripts/map/tasksets/forest.lua#L37-L39) [经典名单](../../../../raw/current/scripts/map/tasksets/forest.lua#L103-L108)

| 模板 | 地皮和内容 | 作用边界 |
|---|---|---|
| [BurntForestStart](../../../../raw/current/scripts/map/rooms/forest/starts.lua#L2-L15) | FOREST，`firepit` 1，分布 0.6，`charcoal` 0.2，`evergreen` 配 `burnt=true` | [The charcoal forest](../../../../raw/current/scripts/map/tasks/forest.lua#L632-L642) 取一份，未入两套森林名单。树的权重写成函数，见下方限制 |
| [SafeSwamp](../../../../raw/current/scripts/map/rooms/forest/starts.lua#L19-L26) | MARSH，分布 0.2，`marsh_tree` 与 `marsh_bush` 各 1 | [Swamp start](../../../../raw/current/scripts/map/tasks/forest.lua#L383-L393) 取两份，未入两套森林名单 |
| [TallbirdNests](../../../../raw/current/scripts/map/rooms/forest/tallbird.lua#L2-L15) | ROCKY，分布 0.1，`rock1`、`rock2` 各 2，`tallbirdnest` 1.8，`rock_ice` 0.5，另有少量蛛巢和蓝蘑菇权重 | [Lots-o-Tallbirds](../../../../raw/current/scripts/map/tasks/forest.lua#L436-L447) 取 2–4 份，未入两套森林名单 |
| [BGDirt](../../../../raw/current/scripts/map/rooms/forest/terrain_dirt.lua#L2-L12) | DIRT，分布 0.1，`rock1` 与 `rock2` 各 1，`rock_ice` 0.2 | 在所查任务、起点和背景取名处未见启用。设置 `room_bg=DIRT` 另需核对 `background_room`，例如 [Badlands](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L125-L136) 用 `BGBadlands` |
| [BGImpassable、Nothing](../../../../raw/current/scripts/map/rooms/forest/terrain_impassable.lua#L2-L19) | 均为 IMPASSABLE、`NODE_TYPE.Blank`、空内容 | 跨任务成环命中分隔分支时，生成的 [LOOP_BLANK 图](../../../../raw/current/scripts/map/storygen.lua#L1156-L1166) 指定 `BGImpassable` 为背景。[成环条件](../../../../raw/current/scripts/map/storygen.lua#L899-L909) [MaxHome](../../../../raw/current/scripts/map/tasks/maxwell.lua#L35-L43) 也写这个键。`Nothing` 在 [Spider swamp 后的代码](../../../../raw/current/scripts/map/tasks/forest.lua#L463-L483) 仅见注释引用 |
| [BGImpassableRock](../../../../raw/current/scripts/map/rooms/forest/terrain_impassable.lua#L8-L12) | ABYSS_NOISE、`NODE_TYPE.Blank`、空内容 | [CentipedeCaveIslandTask](../../../../raw/current/scripts/map/tasks/caves.lua#L220-L234) 以它为背景，属于 `ruins_island`。洞穴主表列的是 [CentipedeCaveTask](../../../../raw/current/scripts/map/tasksets/caves.lua#L30-L36)。[通用分区](../../../../raw/current/scripts/map/storygen.lua#L799-L803) 排除该岛，另接此岛的 [实验开关](../../../../raw/current/scripts/map/forest_map.lua#L516-L524) 为假 |

`TallbirdNests` 和 `BGDirt` 都有 `ExitPiece`、`Chester_Eyebone`，另各有 `Astral_1`、`Astral_2`。`ExitPiece` 保留为节点标签，旧部件逻辑还取决于关卡的 `ordered_story_setpieces`。另三种标签分别尝试追加 `chester_eyebone` 和两种 `moon_altar_astral_marker`，各键处理后置为 `false`。同一 Story 中其他房间可能先消耗相应机会。[标签返回](../../../../raw/current/scripts/map/maptags.lua#L59-L60) [眼骨](../../../../raw/current/scripts/map/maptags.lua#L83-L88) [两种标记](../../../../raw/current/scripts/map/maptags.lua#L182-L194) [处理队列](../../../../raw/current/scripts/map/storygen.lua#L1175-L1195) [旧布局入口](../../../../raw/current/scripts/map/storygen.lua#L173-L189)

### 虫洞与洞口

`forest/wormhole` 注册的六个模板都用 0.3 分布值，直接在 `countprefabs` 配一个物件，没有自带 `countstaticlayouts`。前四项各配一个 `wormhole_MARKER`，后两项各配一个 `cave_entrance`。

| 模板 | 地皮 | 部分分布权重 |
|---|---|---|
| [Wormhole_Swamp](../../../../raw/current/scripts/map/rooms/forest/wormhole.lua#L6-L17) | MARSH | `marsh_tree` 2、`marsh_bush` 4、`rocks` 2 |
| [Wormhole_Plains](../../../../raw/current/scripts/map/rooms/forest/wormhole.lua#L21-L33) | SAVANNA | `grass` 3、`rocks` 2、两种岩石各 0.5 |
| [Wormhole_Burnt](../../../../raw/current/scripts/map/rooms/forest/wormhole.lua#L37-L53) | FOREST | `evergreen` 7 并带 `burnt=true`，`rocks` 3 |
| [Wormhole](../../../../raw/current/scripts/map/rooms/forest/wormhole.lua#L57-L72)、[Sinkhole](../../../../raw/current/scripts/map/rooms/forest/wormhole.lua#L76-L91) | FOREST | 三种常青树 normal、short、tall 分别 1、5、1 |
| [GrassySinkhole](../../../../raw/current/scripts/map/rooms/forest/wormhole.lua#L95-L108) | GRASS | `deciduoustree` 7、`rocks` 3 |

洞穴的 `GrassySinkhole` 是同名布局，见 [[reference/mechanisms/worldgen/terrain-cave-rooms#绿蘑菇林和天坑|天坑布局]]。在两套森林任务的实际房间选择中未见这六个键生效。可对照 [Great Plains](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L37-L44) 和 [Beeeees!](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L65-L73) 中注释掉的虫洞行。要调整现行分配，追下面三步。

1. 两套森林 `set_pieces` 都请求 `WormholeGrass` 8 份、`CaveEntrance` 10 份。`ChooseSetPieces` 对每个布局分别把候选与已选任务求交，无候选会断言。每抽一个任务就从本次候选中删除，数量或候选先耗尽就停止。[候选与分配](../../../../raw/current/scripts/map/level.lua#L187-L214)
2. `InsertAdditionalSetPieces` 的 `set_pieces` 分支排除 `entrance=true`、类型为字符串 `"blank"` 或地皮不可通行的节点。若 `restrict_to="background"`，节点类型还须是字符串 `"background"`。数值 `NODE_TYPE.Blank` 为 1，单凭这个值不会被字符串检查排除，另一路 `random_set_pieces` 才直接比较该枚举。选中后写入节点的 `countstaticlayouts`，无合适节点会警告并跳出当前任务的 `set_pieces` 循环。布局各含一个 [虫洞标记](../../../../raw/current/scripts/map/static_layouts/wormhole_grass.lua#L57) 或 [洞口](../../../../raw/current/scripts/map/static_layouts/cave_entrance.lua#L65)。[节点筛选与中断](../../../../raw/current/scripts/map/storygen.lua#L225-L251) [枚举](../../../../raw/current/scripts/constants.lua#L1346-L1354) [随机分支](../../../../raw/current/scripts/map/storygen.lua#L263-L277) [写入](../../../../raw/current/scripts/map/storygen.lua#L256-L260) [虫洞映射](../../../../raw/current/scripts/map/layouts.lua#L643) [洞口映射](../../../../raw/current/scripts/map/layouts.lua#L718)
3. 生成后处理按 `ipairs` 顺序两两取标记，为两端分配连续 ID，互写 `teleporter.target` 再加入 `wormhole_prefab` 对应列表。森林位置默认传 `wormhole`。若有标记表却没有目标 prefab 键会断言，若数量为奇数，末个未配对标记随标记表清除。因此八份请求不能直接当作八对虫洞。[参数](../../../../raw/current/scripts/map/forest_map.lua#L461-L462) [交给根图](../../../../raw/current/scripts/map/storygen.lua#L76-L78) [后处理调用](../../../../raw/current/scripts/map/forest_map.lua#L899) [顺序](../../../../raw/current/scripts/map/network.lua#L770-L776) [配对与清理](../../../../raw/current/scripts/map/network.lua#L901-L933)

## 常见陷阱与限制

`BurntForestStart` 把 `evergreen` 的分布权重写成返回 4–7 的函数。普通分布的替换步骤原样保留非表值，选取时直接做加法。若函数值未被替换或过滤就参与求和，会触发算术类型错误。复用前应在房间副本上先求出数值。不要照搬 `countprefabs` 可直接写函数的用法。[模板](../../../../raw/current/scripts/map/rooms/forest/starts.lua#L9-L15) [替换](../../../../raw/current/scripts/map/graphnode.lua#L316-L327) [分布调用](../../../../raw/current/scripts/map/graphnode.lua#L453-L459) [求和](../../../../raw/current/scripts/map/forest_map.lua#L22-L44) [计数函数](../../../../raw/current/scripts/map/graphnode.lua#L359-L366)

## 验证记录

- 源码审阅覆盖上述模板、两套森林名单、任务选房、背景与起点取名、布局分配、标记配对。未见启用限原版 map 目录对应键、任务引用和生成时动态取房路径。
- 未覆盖模组注入、特定种子选点、备用任务单独启用后的运行表现及读档后实体状态。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。


返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
