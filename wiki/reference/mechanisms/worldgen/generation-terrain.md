---
title: 房间地皮回调与海面生成
created: "2026-12-12"
updated: "2026-12-20"
type: mechanism
summary: 定位房间改地皮和填海的执行阶段，核对 RUNCA 参数、海面预填距离、噪声阈值与旧档补海条件。
aliases: [房间地皮回调, 海面生成, 旧档补海, custom_tiles, RUNCA, Roomify, MakeSetpieceBlockerRoom, PlaceLightBeam, ocean_gen_config, has_ocean, map/customise]
tags: [mechanism, worldgen, callback, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/room_functions.lua
  - map/rooms.lua
  - map/rooms/cave/greenmush.lua
  - map/rooms/cave/rabbits.lua
  - map/rooms/forest/blockers.lua
  - map/tasks/caves.lua
  - map/tasksets/caves.lua
  - map/tasksets/forest.lua
  - map/storygen.lua
  - map/graphnode.lua
  - map/network.lua
  - map/forest_map.lua
  - map/customise.lua
  - map/customize.lua
  - map/locations.lua
  - map/levels.lua
  - map/ocean_gen_config.lua
  - map/ocean_gen.lua
  - map/retrofit_savedata.lua
  - savefileupgrades.lua
  - gamelogic.lua
reliability: verified
validation: source-reviewed
status: active
---

# 房间地皮回调与海面生成

## 快速判断

- **职责与适用**　想按房间站点改地皮，追 `custom_tiles`。想改变整张图的海水分区，追 `has_ocean` 和 `Ocean_ConvertImpassibleToWater`。两处都在新图生成期操作地图，但执行阶段不同。[节点回调](../../../../raw/current/scripts/map/forest_map.lua#L570-L575) [加载海面函数](../../../../raw/current/scripts/map/forest_map.lua#L11) [海面入口](../../../../raw/current/scripts/map/forest_map.lua#L883-L897)
- **优先使用**　先确认任务选中了房间，再看节点的 `custom_tiles_data.data`。要改海面布局出现条件，先分清填海前的 `ocean_prefill_setpieces` 与填海后的 `ocean_population`。[节点参数](../../../../raw/current/scripts/map/graphnode.lua#L304-L314) [地表任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L61-L73)
- **重要副作用**　`custom_tiles` 回调正常返回后，`SetTilesViaFunction` 置 `self.populated = true`，该节点的 `PopulateVoronoi` 随后在入口返回，跳过普通计数、散布、标签物件队列及本次 `PopulateExtra`。[置位](../../../../raw/current/scripts/map/graphnode.lua#L304-L314) [提前返回](../../../../raw/current/scripts/map/graphnode.lua#L330-L334) 填海会再分类海洋地皮，预填时成功写入的地皮仍可能改变。[重分类](../../../../raw/current/scripts/map/ocean_gen.lua#L294-L317)
- **修改边界**　默认地表位置带 `has_ocean = true`，洞穴位置未设置此键。新图最终检查从关卡覆盖项传下来的值。旧档补海另有存档标记。[位置](../../../../raw/current/scripts/map/locations.lua#L2-L34) [传值](../../../../raw/current/scripts/map/forest_map.lua#L453-L454) [旧档路径](../../../../raw/current/scripts/map/retrofit_savedata.lua#L170-L180)

## 关键接口

### 房间模板、节点与回调

`map/rooms` 先加载房间辅助函数，再引入具体房间。`Story:GetRoom` 取注册模板的深拷贝，缺少类型时补 `NODE_TYPE.Default`，随后才运行房间修改回调。[载入](../../../../raw/current/scripts/map/rooms.lua#L2) [洞穴房间](../../../../raw/current/scripts/map/rooms.lua#L58-L61) [拷贝与修改](../../../../raw/current/scripts/map/storygen.lua#L98-L115)

| 入口 | 实际作用和接入边界 |
|---|---|
| `Roomify(data)` | 深拷贝后设为 `NODE_TYPE.Room`。`BGGreenMush` 和 `BGGreenMushRoom` 共用初始数据，后者由工厂生成。`GreenForest` 选前者做背景，`AddBGNodes` 还会按模板类型转成 `Background` 或 `BackgroundRoom`。[工厂](../../../../raw/current/scripts/map/room_functions.lua#L99-L102) [两次注册](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L210-L211) [任务](../../../../raw/current/scripts/map/tasks/caves.lua#L287-L300) [背景转换](../../../../raw/current/scripts/map/storygen.lua#L1025-L1037) |
| `MakeSetpieceBlockerRoom(blocker_name)` | 返回 `IMPASSABLE` 模板，带 `ForceConnected`、`RoadPoison` 和一次同键布局请求。入参是布局键，例如房间 `SanityWall` 传入 `SanityBlocker`。工厂本身没有把房间选为入口。[模板](../../../../raw/current/scripts/map/room_functions.lua#L86-L93) [注册](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L224) |
| `custom_tiles.GeneratorFunction(id, entities, data)` | 任务房的 `custom_tiles` 传给节点后转存为 `custom_tiles_data`，清掉节点 `data` 中旧字段。执行前向内层 `data` 写入 `node`、`width` 和 `height`。调用处未合并 `DefaultArgs`，应显式提供所需参数。回调正常返回即标记节点已布点，即使回调没有放置任何物件，普通布点也不会补跑。[传递](../../../../raw/current/scripts/map/storygen.lua#L1318-L1328) [转存](../../../../raw/current/scripts/map/graphnode.lua#L131-L133) [调用与置位](../../../../raw/current/scripts/map/graphnode.lua#L304-L314) [布点检查](../../../../raw/current/scripts/map/graphnode.lua#L330-L334) |
| `PlaceLightBeam` | 导出的是测试函数和默认表。函数空点分支引用 `self.id`，另一路读取 `pos.x` 和 `pos.z`，函数内未提供这两个对象，也没有实际放置循环。不能据此当作可用的光束房间模板。[测试函数](../../../../raw/current/scripts/map/room_functions.lua#L37-L64) [导出](../../../../raw/current/scripts/map/room_functions.lua#L83) |

### 旧拼写与生效开关

`map/customise.lua` 直接返回 `require("map/customize")` 的结果。修改配置分类要看后者。`has_ocean` 列在 `WORLDGEN_MISC`，写入杂项表时归到 `WORLDGEN`。`MergeLocationWorldGen` 通过 `GetCategoryForOption` 排除 `SETTINGS`，再合并位置与关卡数据。`forest_map` 复制实际 `level.overrides`，将存在的 `has_ocean` 传入生成参数。[兼容转发](../../../../raw/current/scripts/map/customise.lua#L4) [杂项键](../../../../raw/current/scripts/map/customize.lua#L429-L435) [分类](../../../../raw/current/scripts/map/customize.lua#L761-L771) [查询](../../../../raw/current/scripts/map/customize.lua#L1060-L1068) [合并](../../../../raw/current/scripts/map/levels.lua#L399-L411) [复制](../../../../raw/current/scripts/map/forest_map.lua#L402-L405)

## 典型接入

### 洞穴房间怎样用 RUNCA 铺地并放物件

默认洞穴任务集的主列表包含 `GreenForest`。它请求一间 `GreenMushNoise`，房间明确传入 8 次迭代、随机种子模式与 2 个随机点。`RabbitSinkhole` 则用质心模式并配置 `centroid`，其所属的 `RabbitTown` 在可选任务中。两间房都另配了 `contents.distributeprefabs`，但 `RUNCA` 正常返回后，该节点不会再按这张表散布物件。[任务集](../../../../raw/current/scripts/map/tasksets/caves.lua#L5-L15) [可选任务](../../../../raw/current/scripts/map/tasksets/caves.lua#L47-L59) [注册](../../../../raw/current/scripts/map/tasksets/caves.lua#L101) [绿林任务](../../../../raw/current/scripts/map/tasks/caves.lua#L287-L300) [兔镇任务](../../../../raw/current/scripts/map/tasks/caves.lua#L472-L478) [随机点示例](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L154-L183) [质心示例](../../../../raw/current/scripts/map/rooms/cave/rabbits.lua#L84-L127)

1. 道路处理之后、拓扑编码之前，生成器遍历节点调用 `SetTilesViaFunction`。没有回调数据时直接返回。`RUNCA` 先把三个参数交给 `WorldSim:RunCA`，有 `translate` 才读取站点结果。[执行时点](../../../../raw/current/scripts/map/forest_map.lua#L567-L573) [编码](../../../../raw/current/scripts/map/forest_map.lua#L597) [运行入口](../../../../raw/current/scripts/map/room_functions.lua#L3-L11)
2. 令 `k = points_type[i] - 1`。源码只测 `k < #data.translate`，通过后读取 `translate[k]` 并写地皮。最后一个数组项不会通过这个严格小于判断，也没有检查索引下界。准备翻译表时须对照引擎实际返回的类别。[索引与写入](../../../../raw/current/scripts/map/room_functions.lua#L13-L23)
3. 当层内 `item_count > 0` 时取 `items[1]` 调用 `AddEntity`，调用后扣一次数量。`AddEntity` 遇到非陆地会提前返回，因此这是尝试额度。若有 `translate` 却没有站点，函数直接返回，后面的质心改地皮和添加首个物品也会跳过。[扣减与质心](../../../../raw/current/scripts/map/room_functions.lua#L7-L31) [陆地检查](../../../../raw/current/scripts/map/graphnode.lua#L238-L244)
4. 即使上一步因站点为空而返回，外层仍会置 `populated`。后续 `Node:PopulateVoronoi` 跳过 `countprefabs`、标签加入的 `terrain_contents_extra.prefabs` 和 `distributeprefabs`。散布分支用剩余位置按世界选项补量的 `PopulateExtra` 也不会执行。[调用时点](../../../../raw/current/scripts/map/forest_map.lua#L883) [标记](../../../../raw/current/scripts/map/graphnode.lua#L304-L314) [返回](../../../../raw/current/scripts/map/graphnode.lua#L330-L334) [计数](../../../../raw/current/scripts/map/graphnode.lua#L360-L366) [标签入队](../../../../raw/current/scripts/map/storygen.lua#L1175-L1191) [节点字段](../../../../raw/current/scripts/map/storygen.lua#L1316-L1329) [队列消费](../../../../raw/current/scripts/map/graphnode.lua#L430-L438) [散布与补量](../../../../raw/current/scripts/map/graphnode.lua#L449-L479) [剩余位置](../../../../raw/current/scripts/map/graphnode.lua#L567-L586)

这个标记只拦住该节点的普通布点。此前的 `ConvertGround` 在有 `terrain_contents` 时仍会处理已配置的 `countstaticlayouts` 和标签布局 `terrain_contents_extra.static_layouts`。图层随后还会单独调用 `PopulateChildren`，它检查 `children_populated`，有可处理的背景子站点时仍可走自己的 `PopulateExtra`。[地皮转换阶段](../../../../raw/current/scripts/map/forest_map.lua#L852-L853) [布局处理](../../../../raw/current/scripts/map/graphnode.lua#L247-L275) [图层调用](../../../../raw/current/scripts/map/network.lua#L729-L742) [子站点检查](../../../../raw/current/scripts/map/graphnode.lua#L498-L506) [子站点布点](../../../../raw/current/scripts/map/graphnode.lua#L518-L556)

## 关键流程

### 海面如何从预填变为最终地皮

陆上 `PopulateVoronoi` 之后，海面分支先绑定 `WorldSim`。用 `IMPASSABLE` 搜索预填位置，转换海水后才按海洋房间填充，再处理码头。`Story:ProcessOceanContent` 事先按名字取房间副本，`PopulateOcean` 使用各房间的 `value` 选海洋地皮，房间若有布局则再调用同一个放置函数。[调用顺序](../../../../raw/current/scripts/map/forest_map.lua#L883-L899) [绑定地图](../../../../raw/current/scripts/map/ocean_gen.lua#L11-L12) [准备房间](../../../../raw/current/scripts/map/storygen.lua#L192-L216) [按地皮填充](../../../../raw/current/scripts/map/ocean_gen.lua#L784-L789) [再次放置](../../../../raw/current/scripts/map/ocean_gen.lua#L719-L726)

| 转换步骤 | 传入本版配置时的行为 |
|---|---|
| 沿陆地铺浅海 | `shallowRadius = 4` 控制方形填充。另一轮从陆地四邻开始，按 `fillOffset = 8` 格递归偏移，`fillDepth = 4` 限制深度，越界或遇陆地即停。`depthShallow`、`depthMed` 在转换尾部虽赋值，却未传入实际执行的填充步骤。[配置](../../../../raw/current/scripts/map/ocean_gen_config.lua#L6-L15) [陆地判断](../../../../raw/current/scripts/map/ocean_gen.lua#L15-L17) [两轮填充](../../../../raw/current/scripts/map/ocean_gen.lua#L193-L216) [递归](../../../../raw/current/scripts/map/ocean_gen.lua#L80-L100) [顺序](../../../../raw/current/scripts/map/ocean_gen.lua#L397-L409) |
| 剩余不可通行地皮 | 水噪声严格超过 0.55 先写 `OCEAN_SWELL`，否则再判断危险海域噪声是否超过 0.65，写 `OCEAN_HAZARDOUS` 或 `OCEAN_ROUGH`。直接用珊瑚噪声写盐池的分支已注释。[噪声参数](../../../../raw/current/scripts/map/ocean_gen_config.lua#L19-L32) [判断](../../../../raw/current/scripts/map/ocean_gen.lua#L241-L255) |
| 混合重分类 | 用 `kernelSize = 15`、`sigma = 3.0` 分别生成盐池、危险海域和 `ellevels` 混合图。高程大于 0.45 进入浅海分支，原 `OCEAN_WATERLOG` 保留，原盐池还要通过衰减后的盐池阈值。其余高程大于 0.05 的写涌浪，剩下按危险海域阈值分类。[核参数](../../../../raw/current/scripts/map/ocean_gen_config.lua#L37-L45) [高程与阈值](../../../../raw/current/scripts/map/ocean_gen_config.lua#L54-L63) [混合与分支](../../../../raw/current/scripts/map/ocean_gen.lua#L266-L317) |
| 收边 | `AddShoreline` 检查一格邻域，符合条件的非盐池海洋地皮改为 `OCEAN_COASTAL_SHORE`。最后绘制虚空边界，边缘地皮仍可能被覆盖。[海岸线](../../../../raw/current/scripts/map/ocean_gen.lua#L412-L420) [边界示例](../../../../raw/current/scripts/map/ocean_gen.lua#L343-L365) [先后顺序](../../../../raw/current/scripts/map/ocean_gen.lua#L404-L409) |

### 区分预填失败与后续覆盖

`ocean_prefill_setpieces_min_land_dist` 默认为 5 格，布局自身的 `min_dist_from_land` 优先。检查范围是向四周扩出的方形区域，四角通过后还要逐格匹配目标地皮且未被预留。找到位置才调用放置回调并预留布局占地。日志的 `num_placed` 统计成功次数，函数返回的 `total` 统计尝试次数。[默认值](../../../../raw/current/scripts/map/ocean_gen_config.lua#L15) [地皮检查](../../../../raw/current/scripts/map/ocean_gen.lua#L427-L428) [扩边](../../../../raw/current/scripts/map/ocean_gen.lua#L484-L505) [预留](../../../../raw/current/scripts/map/ocean_gen.lua#L558-L576) [计数](../../../../raw/current/scripts/map/ocean_gen.lua#L635-L657)

## 常见陷阱与限制

- 配置中写的是 `noise_persistance_grave`，读取方拼作 `noise_persistence_grave`。沿原表读取时后者回退到 0.5。仅改前者不会改变该次噪声参数。[配置拼写](../../../../raw/current/scripts/map/ocean_gen_config.lua#L22-L24) [读取](../../../../raw/current/scripts/map/ocean_gen.lua#L229-L237)
- 旧档升级项 5.00 遇到地表且未带真值 `has_ocean` 时设置 `retrofit_oceantiles`。主模拟在地图完成初始化前调用修补，消耗标记并改用 `world_map` 执行同一套海水转换。这里不经过新图的预填调用。[升级项](../../../../raw/current/scripts/savefileupgrades.lua#L900-L917) [主模拟](../../../../raw/current/scripts/gamelogic.lua#L519-L529) [标记与转换](../../../../raw/current/scripts/map/retrofit_savedata.lua#L170-L180)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的房间工厂、节点回调与布点边界、海面配置读取与旧档转换。
- 全量 Lua 按 `RUNCA`、`PlaceLightBeam`、`custom_tiles` 及模块路径查接入，未见房间挂载 `PlaceLightBeam`。未核验引擎返回的类别范围、混合算法内部与实际落点分布。
- 未运行游戏或载入旧档。

相关机制见 [[reference/mechanisms/worldgen/generation-graph-placement|任务图连边与布局坐标]]、[[reference/mechanisms/worldgen/generation-selection|入口房间与随机布景分配]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
