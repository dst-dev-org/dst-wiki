---
title: 洞穴绿蘑菇林、天坑与毒菌蟾蜍场地
created: "2026-12-12"
updated: "2026-12-20"
type: mechanism
summary: 按 cave_default 追踪绿蘑菇林、出口配房和场地布局，排查起点覆盖、鱼缸标签与自定义地皮对布点的影响。
aliases: [GreenForest, GreenMushNoise, GreenMushSinkhole, BGSinkhole, CaveExitTask, SinkholeCopses, ToadstoolArena, Hutch_Fishbowl, 洞穴起点布局]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/locations.lua
  - languages/chinese_s.po
  - map/tasksets/caves.lua
  - map/level.lua
  - map/rooms.lua
  - map/tasks/caves.lua
  - map/graphnode.lua
  - map/storygen.lua
  - map/network.lua
  - map/rooms/cave/generic.lua
  - map/layouts.lua
  - map/startlocations.lua
  - map/forest_map.lua
  - map/maptags.lua
  - map/rooms/cave/greenmush.lua
  - map/rooms/cave/sinkhole.lua
  - map/object_layout.lua
  - map/room_functions.lua
  - map/rooms/cave/toadstoolarena.lua
  - map/static_layouts/toadstool_arena.lua
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴绿蘑菇林、天坑与毒菌蟾蜍场地

## 快速判断

- **优先使用**　改新洞穴先按 `cave_default` 区分主任务、可选任务和起始任务，再用 [[reference/api/worldgen/add-task|AddRoomPreInit 或任务回调]] 定位目标。`GreenForest`、十个出口和三个 `ToadStoolTask` 都在主名单，可选任务另抽 8 项。[位置](../../../../raw/current/scripts/map/locations.lua#L23-L33) [名单](../../../../raw/current/scripts/map/tasksets/caves.lua#L5-L80) [取用顺序](../../../../raw/current/scripts/map/level.lua#L123-L147) [加载房间族](../../../../raw/current/scripts/map/rooms.lua#L55-L67)
- **重要副作用**　出口 5–10 各搭配一个固定的绿蘑菇林或天坑房间。改这些房间会影响相应出口，即使没有选中可选森林或草地任务。[出口组装](../../../../raw/current/scripts/map/tasks/caves.lua#L544-L566)
- **修改边界**　以下为模板的 `WORLD_TILES` 后缀、`distributepercent` 与部分相对权重。布局按请求数列出，普通节点的实际选点条件见 [[reference/mechanisms/worldgen/terrain-presets#房间计数与布点|房间计数与布点]]。自定义地皮和起点各有独立分支。[节点提前返回](../../../../raw/current/scripts/map/graphnode.lua#L330-L341) [起点布局](../../../../raw/current/scripts/map/storygen.lua#L653-L659)

## 关键流程

### 出口的配房与玩家起点

1. `CaveExitTask1` 至 `10` 按下标生成。前四项需 `ENTRANCE_INNER`，后六项需 `ENTRANCE_OUTER`。每项请求一个 `CaveExitRoom` 外加一个 `startrooms[i]`，背景用 `BGSinkhole`。下标 5–10 依次是 `SinkholeForest`、`SinkholeCopses`、`SinkholeOasis`、`GrasslandSinkhole`、`GreenMushSinkhole`、`GreenMushRabbits`。实际出口布局 `CaveExit` 在 `CaveExitRoom` 上。[注册循环](../../../../raw/current/scripts/map/tasks/caves.lua#L544-L566) [出口房间](../../../../raw/current/scripts/map/rooms/cave/generic.lua#L15-L22) [布局](../../../../raw/current/scripts/map/layouts.lua#L719-L722)
2. `caves` 起点从同样十项 `start_node` 候选中抽模板，另从 `valid_start_tasks` 抽任务名，两者不共用下标。省略任务名数组或抽到的名称未匹配图中任务时，改用主区域建图选出的 `mainland.startingTask`。若已匹配，立即在该任务内按权重选节点，排除 `entrance=true` 和 `random_node_entrance_weight` 非正的节点，权重缺省为 1。此时候选为空会在回退检查前触发断言。[起点表](../../../../raw/current/scripts/map/startlocations.lua#L115-L129) [抽模板](../../../../raw/current/scripts/map/forest_map.lua#L415-L418) [主区域起始任务](../../../../raw/current/scripts/map/storygen.lua#L879-L913) [选任务与回退](../../../../raw/current/scripts/map/storygen.lua#L916-L940) [候选与断言](../../../../raw/current/scripts/map/network.lua#L567-L576)
3. `_AddPlayerStartNode` 取模板副本，新加 `START`。`AddStartingSetPiece` 在指定了起点布局时重建 `countstaticlayouts`，再放入 `CaveStart` 一份。例如选中 `SinkholeCopses` 时，起点副本原有的三份 `EvergreenSinkhole` 请求被替换，普通任务中的副本不随之改变。改出生处的布局可查 [[reference/api/worldgen/add-start-location|AddStartLocation]]。[取副本](../../../../raw/current/scripts/map/storygen.lua#L107-L115) [取起点房](../../../../raw/current/scripts/map/storygen.lua#L942-L947) [写入并连边](../../../../raw/current/scripts/map/storygen.lua#L967-L976) [重置](../../../../raw/current/scripts/map/storygen.lua#L653-L659) [起点布局](../../../../raw/current/scripts/map/layouts.lua#L391-L394)

### 绿蘑菇林和天坑

下表两族模板都带 `Hutch_Fishbowl`。普通任务的 `GetExtrasForRoom` 使用该 Story 的标签状态，首次处理会将开关设为 `false` 并返回物件 `hutch_fishbowl`，后续同标签不再追加物件。开关在选物时就被消耗，不能据此保证每个带标签的节点都有鱼缸。[状态](../../../../raw/current/scripts/map/storygen.lua#L81-L83) [初值](../../../../raw/current/scripts/map/maptags.lua#L2-L7) [处理器](../../../../raw/current/scripts/map/maptags.lua#L175-L180) [队列](../../../../raw/current/scripts/map/storygen.lua#L1175-L1192) [实际尝试](../../../../raw/current/scripts/map/graphnode.lua#L429-L443)

`GreenForest` 的 `room_bg` 为 `FUNGUSGREEN`，下列模板的初始地皮也为 `FUNGUSGREEN`。主任务取 Forest 两份、Ponds、Sinkhole、Meadow、Rabbits、Noise 各一份，另有 `PitRoom` 两份。可选 `FungalNoiseForest` 与 `FungalNoiseMeadow` 分别再引用 Forest 与 Meadow。[主任务](../../../../raw/current/scripts/map/tasks/caves.lua#L287-L301) [可选分支](../../../../raw/current/scripts/map/tasks/caves.lua#L428-L455)

| 模板 | 分布值与关键权重 | 静态布局或例外 |
|---|---|---|
| [GreenMushForest](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L10-L28) | 0.35，`mushtree_small` 6、`cave_fern` 2.5 | `rabbithouse` 是 0.02 的普通权重 |
| [GreenMushPonds](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L34-L53) | 0.3，`mushtree_small` 3、`pond` 0.5 | 这里选择地表池塘键 `pond` |
| [GreenMushSinkhole](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L59-L89) | 0.2，`mushtree_small` 1、`cave_fern` 3.5 | `EvergreenSinkhole` ×1 |
| [GreenMushMeadow](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L95-L112) | 0.25，`mushtree_small` 与 `green_mushroom` 各 2 | `cave_fern` 3.5 |
| [GreenMushRabbits](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L118-L148) | 0.2，`mushtree_small` 2、`rabbithouse` 0.005 | 同时请求 [RabbitTown 布局](../../../../raw/current/scripts/map/layouts.lua#L727) ×1 |
| [GreenMushNoise](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L154-L183) | 表中有 0.25 与两项权重 2 | 实际优先执行下述 `RUNCA` |
| [BGGreenMush 与 BGGreenMushRoom](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L188-L211) | 0.25，`mushtree_small` 6、`cave_fern` 2.5 | 主任务背景取前者，后者经 `Roomify` |

天坑模板初始地皮为 `SINKHOLE`。`UndergroundForest` 可选任务取 Forest 3、Copses 1、Sparse 1，`PleasantSinkhole` 取 Grassland 3、Oasis 1、Sparse 1，两项各另带 `PitRoom` 2。`SoggySinkhole` 虽有定义，`cave_default` 主表与可选表未列它。[两项可选任务](../../../../raw/current/scripts/map/tasks/caves.lua#L383-L408) [另一项定义](../../../../raw/current/scripts/map/tasks/caves.lua#L413-L423) [任务集](../../../../raw/current/scripts/map/tasksets/caves.lua#L5-L68)

| 模板 | 分布值与关键权重 | 布局或用途 |
|---|---|---|
| [SinkholeForest](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L8-L24) | 0.55，`evergreen` 6.3、`spiderden` 0.3 | 以分布生成林木 |
| [SinkholeCopses](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L30-L52) | 0.15，`evergreen` 0.3、`spiderden` 0.03 | `EvergreenSinkhole` ×3 |
| [SparseSinkholes](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L58-L75) | 0.15，三种 `cavelight` 各 0.06 | 还作 [RabbitSpiderWar 背景](../../../../raw/current/scripts/map/tasks/caves.lua#L517-L526) |
| [SinkholeOasis](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L81-L106) | 0.15，`pond` 0.05、`stalagmite` 0.02 | `PondSinkhole` ×1 |
| [GrasslandSinkhole](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L112-L126) | 0.05，`grass` 2、三种 `cavelight` 各 0.6 | `GrassySinkhole` ×1 |
| [BGSinkhole 与 BGSinkholeRoom](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L132-L155) | 0.15，`evergreen` 0.3、`cave_fern` 0.75 | 原表已经指定 `NODE_TYPE.Room` |

`EvergreenSinkhole`、`GrassySinkhole`、`PondSinkhole` 分别装配树区、草区、池塘区，三者都定义灯光区域。这些区域物件与上表的散布权重分别配置。`GrassySinkhole` 此处按布局键解析，地表的同名房间见 [[reference/mechanisms/worldgen/terrain-forest-rooms#虫洞与洞口|虫洞与洞口]]。[布局区域](../../../../raw/current/scripts/map/layouts.lua#L733-L750) [布局查找](../../../../raw/current/scripts/map/object_layout.lua#L145-L161)

`Roomify` 深复制并把类型设为 `Room`。生成背景时 `Room` 转 `BackgroundRoom`，未指定类型的模板先补 `Default` 再转 `Background`。因此不要靠名称末尾有没有 Room 判断类型。`BGGreenMushRoom`、`BGSinkholeRoom` 都出现在 `CavesTEST`，不能据此替换正式任务的背景键。[复制](../../../../raw/current/scripts/map/room_functions.lua#L99-L102) [缺省](../../../../raw/current/scripts/map/storygen.lua#L107-L115) [背景类型](../../../../raw/current/scripts/map/storygen.lua#L1022-L1038) [测试任务](../../../../raw/current/scripts/map/tasks/caves.lua#L6-L44)

### 毒菌蟾蜍场地

`ToadStoolTask1`、`3` 各选两份 `ToadstoolArenaBGMud` 与一份 `ToadstoolArenaMud`，`2` 选两份 `ToadstoolArenaBGCave` 与一份 `ToadstoolArenaCave`。第一项需 CAVE、TIER2，另两项需 CAVE、TIER3。这里带 BG 的模板同样在 `room_choices` 中，三个任务的 `background_room` 都写 `Blank`。[任务组成](../../../../raw/current/scripts/map/tasks/caves.lua#L152-L185) [空白模板](../../../../raw/current/scripts/map/rooms.lua#L113-L117)

- 四个模板的 `tags` 都为空表。MUD 组 BG 分布 0.12，`pond_cave` 0.2、`cave_fern` 1。场地分布 0.1，`flower_cave` 1、`wormlight_plant` 0.02。[泥地组](../../../../raw/current/scripts/map/rooms/cave/toadstoolarena.lua#L7-L55)
- CAVE 组 BG 与场地分布分别为 0.12 和 0.1，均有三种高石笋各 0.4、`pond_cave` 0.15、`batcave` 0.01。[岩洞组](../../../../raw/current/scripts/map/rooms/cave/toadstoolarena.lua#L60-L102)
- 两种非 BG 模板各请求一份 `ToadstoolArena`。按主任务组成合计三次请求，布局居中并禁用变换，物件层写 `toadstool_cap`。不能由请求数推断已有三只活体。[毒菌蟾蜍译名](../../../../raw/current/scripts/languages/chinese_s.po#L353225-L353227) [布局](../../../../raw/current/scripts/map/layouts.lua#L777-L781) [物件](../../../../raw/current/scripts/map/static_layouts/toadstool_arena.lua#L114)

## 常见陷阱与限制

调 `GreenMushNoise` 普通分布表之前，先看 `custom_tiles`。生成器在节点布点前调用 `SetTilesViaFunction`，完成后置 `populated=true`，普通 `PopulateVoronoi` 随即会在入口跳过此节点。标签处理阶段即使已经给它排入物件，也不能依赖普通队列在这里布点。[保存函数](../../../../raw/current/scripts/map/graphnode.lua#L127-L133) [调用](../../../../raw/current/scripts/map/forest_map.lua#L570-L573) [标记](../../../../raw/current/scripts/map/graphnode.lua#L304-L313) [跳过](../../../../raw/current/scripts/map/graphnode.lua#L330-L334)

`RUNCA` 参数是 8 次迭代、随机种子模式、2 个随机点。五行转换表的前三行指定 `FUNGUSGREEN`，后两行指定 `SINKHOLE`，各有 20 的物件额度。Lua 以 `type-1` 作索引并严格检查小于表长，因此索引 5 不进入分支。每次只取 `items[1]`（前者 `mushtree_small`，后者 `evergreen`），调用后减额度。不能把数组当作等概率物件池，也不能把额度当成实际生成量。[参数](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L158-L166) [转换与扣减](../../../../raw/current/scripts/map/room_functions.lua#L3-L23)

## 验证记录

- 源码审阅覆盖洞穴主任务与可选表、循环注册的出口、起点装配、房间表、标签、地皮函数及布局映射。
- 未覆盖引擎返回的地皮类别分布、布局成功数、特定种子中的鱼缸位置和场地运行时状态。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。


返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
