---
title: 洞穴预设与原版任务集的选用边界
created: "2026-12-12"
updated: "2026-12-20"
type: mechanism
summary: 从洞穴预设追到房间布点，区分默认月岛、同名绿洲布局、未入原版任务集的跳岛任务与内部熔炉模式。
aliases: [DST_CAVE, DST_CAVE_PLUS, TERRARIA_CAVE, cave_default, DLCtasks, Oasis, IslandHop_Start, island_hopping, moonisland_tasks, LavaArenaTask, lavaarena_taskset, 房间分布权重]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - worldgen_main.lua
  - map/level.lua
  - util.lua
  - map/levels.lua
  - map/levels/caves.lua
  - widgets/redux/worldsettings/worldsettingstab.lua
  - map/customize.lua
  - map/locations.lua
  - map/tasksets/caves.lua
  - map/tasks.lua
  - map/tasksets.lua
  - map/tasksets/forest.lua
  - map/tasksets/lavaarena.lua
  - map/tasksets/quagmire.lua
  - map/tasks/DLCtasks.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/rooms/forest/DLCrooms.lua
  - map/layouts.lua
  - map/tasks/island_hopping.lua
  - map/rooms/forest/blockers.lua
  - map/storygen.lua
  - map/tasks/moonisland_tasks.lua
  - map/tasks/forest.lua
  - map/forest_map.lua
  - gamemodes.lua
  - languages/chinese_s.po
  - map/network.lua
  - map/levels/lavaarena.lua
  - map/tasks/lavaarena.lua
  - map/rooms.lua
  - map/startlocations.lua
  - map/static_layouts/events/lava_arena.lua
  - map/graphnode.lua
  - map/object_layout.lua
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴预设与原版任务集的选用边界

## 快速判断

- **优先使用**　排查新世界缺少某个房间时，先读生成参数中的 `location` 与 `overrides.task_set`，再按任务集的 `tasks` 和 `optionaltasks` 查任务名。[新世界入口](../../../../raw/current/scripts/worldgen_main.lua#L386-L406) [取任务集](../../../../raw/current/scripts/map/level.lua#L89-L106)
- **重要副作用**　`ChooseTasks` 把任务集字段写到关卡，执行关卡回调，再按名复制主任务。主任务回调结束后才从打乱的可选名单中补入任务。[任务回调](../../../../raw/current/scripts/map/level.lua#L43-L50) [任务顺序](../../../../raw/current/scripts/map/level.lua#L108-L149) [原地洗牌](../../../../raw/current/scripts/util.lua#L866-L872) [按名复制](../../../../raw/current/scripts/map/level.lua#L219-L225)
- **修改边界**　`modworldgenmain.lua` 的公开接入见 [[reference/api/worldgen/add-level|AddLevel]]、[[reference/api/worldgen/add-task-set|AddTaskSet]] 与 [[reference/api/worldgen/add-task|AddTask]]。下文按原版生成参数、不改回调、非调试替换路径追踪。[载入模块](../../../../raw/current/scripts/worldgen_main.lua#L136-L148) [调试分支](../../../../raw/current/scripts/worldgen_main.lua#L402-L410)

## 关键流程

### 洞穴的三张预设表

`map/levels` 实际加载 `levels/caves`。原版 `AddLevel` 将 `DST_CAVE`、`DST_CAVE_PLUS` 放进旧关卡表，文件后半还向世界生成和世界设置两张表分别登记。旧默认表在主机分支改用 `DST_CAVE_PS4` 名称键。不要把这个分支套到后面的生成预设上。[载入](../../../../raw/current/scripts/map/levels.lua#L797-L802) [旧登记](../../../../raw/current/scripts/map/levels/caves.lua#L1-L36) [旧表](../../../../raw/current/scripts/map/levels.lua#L711-L717) [设置表](../../../../raw/current/scripts/map/levels.lua#L746-L752) [生成表](../../../../raw/current/scripts/map/levels.lua#L766-L772)

前端合并预设按钮按两种类别各查一次 ID，缺项分别回退到该类别默认项。按原版生存模式的洞穴位置筛选，设置与生成列表均按登记顺序取首项 `DST_CAVE` 作默认值。[设置列表](../../../../raw/current/scripts/map/levels.lua#L205-L214) [设置默认](../../../../raw/current/scripts/map/levels.lua#L307-L312) [生成列表](../../../../raw/current/scripts/map/levels.lua#L361-L370) [生成默认](../../../../raw/current/scripts/map/levels.lua#L461-L466)

以下三组均为 `SURVIVAL`、`cave`，版本字段为 4，生成侧 `background_node_range` 为 `{0,1}`。[前端消费](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L340-L353) [类别路由](../../../../raw/current/scripts/map/levels.lua#L605-L613)

| ID | 生成覆盖 | 设置覆盖 |
|---|---|---|
| [DST_CAVE](../../../../raw/current/scripts/map/levels/caves.lua#L41-L54) | 空表 | 空表 |
| [DST_CAVE_PLUS](../../../../raw/current/scripts/map/levels/caves.lua#L57-L84) | `boons`、`cave_spiders` 为 `often`，`rabbits`、`berrybush`、`carrot`、`flower_cave`、`wormlights` 为 `rare` | `flower_cave_regrowth` 为 `rare` |
| [TERRARIA_CAVE](../../../../raw/current/scripts/map/levels/caves.lua#L87-L116) | `boons` 为 `often` | `weather`、`wormattacks`、`bats_setting`、`spider_dropper` 为 `often`，三项花与蘑菇树再生为 `fast` |

正常按 ID 取生成预设时，`MergeLocationWorldGen` 过滤掉位置默认值中的设置项，再与预设合并。传 `nolocation` 时跳过合并。由此可以解释为何空覆盖表仍会得到 `cave_default`、起点 `caves` 和 `RestrictNodesByKey`。改洞穴生成数量与改再生速率应核对各自的键。[查找和合并](../../../../raw/current/scripts/map/levels.lua#L399-L437) [选项归类](../../../../raw/current/scripts/map/customize.lua#L746-L756) [任务集选项](../../../../raw/current/scripts/map/customize.lua#L401) [洞穴位置](../../../../raw/current/scripts/map/locations.lua#L23-L36) [任务集注册](../../../../raw/current/scripts/map/tasksets/caves.lua#L101)

### 哪些任务进入原版地图

`AddTask` 把定义写进任务表，`GetGenTasks` 按任务集 ID 返回副本。`map/tasks` 和 `map/tasksets` 分开加载，下面按原版五组名单核对。[注册任务](../../../../raw/current/scripts/map/tasks.lua#L57-L59) [任务模块](../../../../raw/current/scripts/map/tasks.lua#L127-L136) [任务集模块](../../../../raw/current/scripts/map/tasksets.lua#L77-L80) [取副本](../../../../raw/current/scripts/map/tasksets.lua#L9-L16) [森林默认](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L36) [经典](../../../../raw/current/scripts/map/tasksets/forest.lua#L80-L102) [洞穴](../../../../raw/current/scripts/map/tasksets/caves.lua#L1-L68) [熔炉](../../../../raw/current/scripts/map/tasksets/lavaarena.lua#L2-L9) [暴食](../../../../raw/current/scripts/map/tasksets/quagmire.lua#L2-L9)

- **绿洲**　`DLCtasks` 加载森林定义并另注册 `Oasis`，要求 `Badlands` 3、`PondyGrass` 1、`BuzzardyBadlands` 2，背景为 `BGBadlands`。上述名单都未选该任务。默认森林的 `Lightning Bluff` 选 `LightningBluffOasis` 房间，其 `countstaticlayouts` 才引用同名 `Oasis` 布局。要迁移绿洲地标，先看这条房间链。[任务定义](../../../../raw/current/scripts/map/tasks/DLCtasks.lua#L1-L12) [实际任务](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L140-L150) [房间](../../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L363-L369) [居中布局](../../../../raw/current/scripts/map/layouts.lua#L967-L972)
- **跳岛**　`IslandHop_` 下 Start、Hounds、Forest、Savanna、Rocky、Merm 依次请求 SpiderMarsh、SpiderForest、Waspnests、BeefalowPlain、Rocky、SlightlyMermySwamp，各为 2–3 个。Start 写 `LOCKS.NONE`，后五项写 `LOCKS.MEAT` 与 `ForceDisconnectedRoom` 入口。它们已注册，在上述任务集都未入列。`entrance_room` 由另一个分支加入，不占 `room_choices` 的份数。[前三项](../../../../raw/current/scripts/map/tasks/island_hopping.lua#L5-L40) [后三项](../../../../raw/current/scripts/map/tasks/island_hopping.lua#L43-L79) [入口定义](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L287-L292) [装配入口](../../../../raw/current/scripts/map/storygen.lua#L1238-L1256)
- **月岛**　`moonisland_tasks` 只转引 `dst_tasks_forestworld`，`tasks/forest` 也引用同一路径。`default` 主名单有 `MoonIsland_` 的 IslandShards、Beach、Forest、Baths、Mine，`classic` 未列。五项同属 `island1`，以 ISLAND_TIER2、3、4 衔接。Story 按 `region_id` 分组，主体生成后再生成该区域，补布局并连接两端。[转引](../../../../raw/current/scripts/map/tasks/moonisland_tasks.lua#L2) [森林入口](../../../../raw/current/scripts/map/tasks/forest.lua#L2) [碎片和海滩](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L303-L339) [林地、矿区和浴场](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L344-L396) [分区](../../../../raw/current/scripts/map/storygen.lua#L56-L68) [生成调用](../../../../raw/current/scripts/map/forest_map.lua#L503-L516) [连接](../../../../raw/current/scripts/map/storygen.lua#L799-L816)
- **熔炉**　`lavaarena` 是 `internal` 模式，常规模式选择列表在未开启 `DEBUG_MODE` 时过滤它。`LAVAARENA` 生成预设选同名小写位置，默认指定 `lavaarena_taskset`。其主任务和合法起始任务均只列 `LavaArenaTask`，无锁、无授钥，房间和背景都用 `Blank`，地皮为 `IMPASSABLE`。[熔炉译名](../../../../raw/current/scripts/languages/chinese_s.po#L433550-L433552) [模式](../../../../raw/current/scripts/gamemodes.lua#L59-L65) [列表](../../../../raw/current/scripts/gamemodes.lua#L213-L218) [预设](../../../../raw/current/scripts/map/levels/lavaarena.lua#L19-L32) [位置](../../../../raw/current/scripts/map/locations.lua#L40-L56) [任务](../../../../raw/current/scripts/map/tasks/lavaarena.lua#L2-L10) [空房间](../../../../raw/current/scripts/map/rooms.lua#L113-L117)

熔炉的场地来自起点。`lavaarena` 起点指定 `Blank` 和 `LavaArenaLayout`，生成器取起点字段，在新建的 `START` 节点上写布局。布局居中且禁用变换，数据含 `lavaarena_portal`，生成末端的起点检查也接受该对象。仅把任务加到森林无法同时选中这套起点。[起点](../../../../raw/current/scripts/map/startlocations.lua#L133-L137) [传参](../../../../raw/current/scripts/map/forest_map.lua#L415-L418) [取房间](../../../../raw/current/scripts/map/storygen.lua#L942-L947) [新建节点](../../../../raw/current/scripts/map/storygen.lua#L967-L976) [写布局](../../../../raw/current/scripts/map/storygen.lua#L653-L659) [映射](../../../../raw/current/scripts/map/layouts.lua#L979-L984) [传送门](../../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L250) [检查](../../../../raw/current/scripts/map/forest_map.lua#L1017-L1025)

### 房间计数与布点

下面按普通任务房间追踪。扩展房间见 [[reference/api/worldgen/add-room|AddRoom]]，特殊起点见 [[reference/api/worldgen/add-start-location|AddStartLocation]]。

1. `room_choices` 的值是房间个数。函数先求值，再逐次按名复制模板，执行房间回调，必要时调用 `contents.fn`。节点继承地皮 `value` 和 `contents`。[取副本](../../../../raw/current/scripts/map/storygen.lua#L98-L115) [展开](../../../../raw/current/scripts/map/storygen.lua#L1262-L1280) [节点数据](../../../../raw/current/scripts/map/storygen.lua#L1311-L1330)
   - 主区域 `mainland` 建图后执行 `AddBGNodes`。这一步按非入口节点随机抽取背景数量，用 `background_room` 模板添加背景节点。入口则另接两个辅助节点。[主区域](../../../../raw/current/scripts/map/storygen.lua#L849-L851) [背景区间](../../../../raw/current/scripts/map/storygen.lua#L86-L93) [模板与数量](../../../../raw/current/scripts/map/storygen.lua#L981-L1016) [入口分支](../../../../raw/current/scripts/map/storygen.lua#L1057-L1082)
   - `BuildStory` 完成后才调用 `AddRegionsToMainland`。后加区域执行 `AddCoveNodes` 和 `InsertAdditionalSetPieces` 再连接两端，未再调用 `AddBGNodes`。因此月岛的 `MoonIsland_Beach` 虽指定 `MoonIsland_Blank` 入口，也不会经此步骤补两个辅助节点。[生成管线](../../../../raw/current/scripts/map/storygen.lua#L1395-L1400) [追加时机](../../../../raw/current/scripts/map/forest_map.lua#L503-L516) [区域生成](../../../../raw/current/scripts/map/storygen.lua#L799-L816) [月岛入口](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L324-L333)
2. `GetExtrasForRoom` 调用房间标签处理器，`ITEM` 进额外物件队列，`TAG` 留给节点标签，`STATIC` 进额外布局队列。共享状态由当前 Story 创建。返回物件名时还没有完成布点。[共享状态](../../../../raw/current/scripts/map/storygen.lua#L81-L83) [标签分流](../../../../raw/current/scripts/map/storygen.lua#L1175-L1195)
3. `ConvertGround` 对 `countstaticlayouts` 逐份调用 `Convert`，也处理额外布局。布局查名、转对象表后尝试预留与放置，找不到位置可以只打警告。布局数量是请求数。[调用](../../../../raw/current/scripts/map/forest_map.lua#L852-L854) [图遍历](../../../../raw/current/scripts/map/network.lua#L681-L684) [节点消费](../../../../raw/current/scripts/map/graphnode.lua#L259-L275) [按名取布局](../../../../raw/current/scripts/map/object_layout.lua#L142-L161) [转换](../../../../raw/current/scripts/map/object_layout.lua#L509-L513) [失败分支](../../../../raw/current/scripts/map/object_layout.lua#L481-L484)
4. `PopulateVoronoi` 会跳过已填充节点、不可通行地皮及缺少计数和分布表的节点。`countprefabs` 先汇总需求，点数小于总需求向下取整值就提前返回。普通无过滤计数分支先占点，余点再处理标签物件。[调用](../../../../raw/current/scripts/map/forest_map.lua#L880-L883) [逐节点调用](../../../../raw/current/scripts/map/network.lua#L729-L742) [入口与点数](../../../../raw/current/scripts/map/graphnode.lua#L330-L371) [计数与额外物件](../../../../raw/current/scripts/map/graphnode.lua#L407-L443)
5. 对剩余点，以 `distributepercent` 判定是否尝试分布，再从经过替换和地皮过滤的 `distributeprefabs` 中按相对权重选项。`AddEntity` 还会检查陆地，后续有地皮清理和按世界选项削减的步骤。表中的权重、计数都不能直接换成最终实体数。[分布](../../../../raw/current/scripts/map/graphnode.lua#L449-L463) [地皮与权重](../../../../raw/current/scripts/map/forest_map.lua#L16-L49) [陆地条件](../../../../raw/current/scripts/map/graphnode.lua#L238-L244) [后处理](../../../../raw/current/scripts/map/forest_map.lua#L901-L927)

对引擎返回的子区域，图还会调用 `PopulateChildren`。它从背景名另查原始房间表，按背景分布取物。诊断 `RoomPreInit` 对部分区域无效时，应区分这个分支与 `Story:GetRoom` 取副本的路径。[背景取表](../../../../raw/current/scripts/map/network.lua#L734-L760) [子区域分布](../../../../raw/current/scripts/map/graphnode.lua#L518-L545)

## 常见陷阱与限制

`GenerateNew` 在进入循环前已经选任务和分配布局。`forest_map.Generate` 返回 `nil` 时重试，连首次最多 5 次，沿用传入的任务列表。排查可选任务缺席时，先核对本次选择结果。这个重试条件不涵盖 Lua 断言中止。[选取](../../../../raw/current/scripts/worldgen_main.lua#L402-L406) [循环](../../../../raw/current/scripts/worldgen_main.lua#L418-L435)

## 验证记录

- 源码审阅覆盖原版预设、位置合并、五组任务名单及普通房间布点。未入列判断核对了任务集主表、可选表与脚本中的任务名及跳岛前缀。
- 未覆盖模组注入、活动服务器开放状态、引擎选点和特定种子的实际结果。
- 未运行游戏。

相关页面见 [[reference/mechanisms/worldgen/terrain-cave-rooms|洞穴房间与起点]]、[[reference/mechanisms/worldgen/terrain-forest-rooms|森林房间与虫洞]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
