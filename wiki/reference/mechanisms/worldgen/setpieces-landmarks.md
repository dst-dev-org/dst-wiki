---
title: 雕像、聚落、虫洞与海上地标的放置路径
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 分辨随机地标、房间定额、虫洞标记、中庭载入补放和 Waterlogged 旧档回退，定位地标缺失的阶段。
aliases: [雕像布局, Warzone_1, TorchPigking, 遗迹墙布局, WormholeGrass, TentaclePillarToAtriumOuter, Waterlogged2, 海上地标补图, waterplant1]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/levels/forest.lua
  - map/rooms/cave/ruins.lua
  - map/tasksets/forest.lua
  - prefabs/tentacle_pillar.lua
  - map/ocean_retrofit_island.lua
  - map/static_layout.lua
  - map/level.lua
  - map/static_layouts/sculptures_2.lua
  - map/static_layouts/sculptures_3.lua
  - map/static_layouts/sculptures_4.lua
  - map/static_layouts/warzone_1.lua
  - map/static_layouts/warzone_2.lua
  - map/static_layouts/warzone_3.lua
  - map/layouts.lua
  - map/object_layout.lua
  - map/storygen.lua
  - map/forest_map.lua
  - map/static_layouts/torch_pigking.lua
  - map/static_layouts/torch_rabbit_cave.lua
  - map/static_layouts/walls_corner.lua
  - map/static_layouts/walls_corner2.lua
  - map/static_layouts/walls_straight.lua
  - map/static_layouts/walls_straight2.lua
  - map/rooms/forest/pigs.lua
  - map/tasks/forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/tasksets/caves.lua
  - map/tasks/ruins.lua
  - map/graphnode.lua
  - map/static_layouts/wormhole_grass.lua
  - map/static_layouts/tentacle_pillar.lua
  - map/static_layouts/tentacle_pillar_atrium_outer.lua
  - map/locations.lua
  - map/network.lua
  - map/static_layouts/tentacle_pillar_atrium.lua
  - map/static_layouts/waterlogged2.lua
  - map/static_layouts/waterlogged3.lua
  - map/static_layouts/waterlogged4.lua
  - map/static_layouts/waterplant1.lua
  - map/static_layouts/waterplant2.lua
  - map/ocean_gen.lua
  - savefileupgrades.lua
  - gamelogic.lua
  - map/retrofit_savedata.lua
  - map/rooms/forest/terrain_ocean.lua
  - map/bunches.lua
  - map/bunch_spawner.lua
reliability: verified
validation: source-reviewed
status: active
---

# 雕像、聚落、虫洞与海上地标的放置路径

## 快速判断

- **优先使用**　先看布局名由谁提供。生存预设把雕像与交战场景放进随机列表，住宅墙段由房间请求，虫洞标记由任务集指定。[地表预设](../../../../raw/current/scripts/map/levels/forest.lua#L255-L292) [住宅房间](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L208-L218) [地表任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L50-L52)
- **重要副作用**　中庭外圈在主模拟加载实体时才补放，成功生成对象后会清理周围部分实体。旧存档海域补图直接修改地图与存档对象表。[外圈](../../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L489-L536) [海域](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L391-L405)
- **修改边界**　下表均无显式 `scenario`，仍有区域展开、传送配对和读档回调。边长指正方形原网格 → 采样后地皮格，0 表示未指定，数量按源对象层计。地面与洞穴部分为 16 像素网格，海域部分为 64 像素。见[[reference/mechanisms/worldgen/setpieces-skeletons#从布局到实体记录|采样与对象展开]]。[地皮索引](../../../../raw/current/scripts/map/static_layout.lua#L31-L37) [采样](../../../../raw/current/scripts/map/static_layout.lua#L55-L78)

## 关键接口

### 地表随机地标

`SURVIVAL_TOGETHER` 的 `required_setpieces` 列 `Sculptures_1` 和 `Maxwell5`。另从包含下列六项的整个 `random_set_pieces` 数组抽四次。有可用任务且 `required_setpieces` 不为 `nil`才进入这段抽取，抽中后不删除候选。两类条目都进入任务的 `random_set_pieces`。[名单](../../../../raw/current/scripts/map/levels/forest.lua#L261-L289) [抽取与派发](../../../../raw/current/scripts/map/level.lua#L152-L184)

| 文件 | 布局键 | 边长与地皮 | 核心对象 |
|---|---|---|---|
| [sculptures_2](../../../../raw/current/scripts/map/static_layouts/sculptures_2.lua#L5-L208) | `Sculptures_2` | 16→4，GRASS、CARPET、CHECKER | `statue_marble_muse`、花、主教和骑士雕塑，另有两个 `sculpture_random` 区域 |
| [sculptures_3](../../../../raw/current/scripts/map/static_layouts/sculptures_3.lua#L5-L73) | `Sculptures_3` | 12→3，0、CHECKER | `statue_marble_pawn` 和 `sculpture_rook` |
| [sculptures_4](../../../../raw/current/scripts/map/static_layouts/sculptures_4.lua#L5-L73) | `Sculptures_4` | 12→3，0、CHECKER | 两个 `sculpture_knight` |
| [warzone_1](../../../../raw/current/scripts/map/static_layouts/warzone_1.lua#L5-L142) | `Warzone_1` | 16→4，0 | `pigman`、`merm` 各 4 |
| [warzone_2](../../../../raw/current/scripts/map/static_layouts/warzone_2.lua#L5-L109) | `Warzone_2` | 16→4，0、GRASS | 1 猪人、3 鱼人、1 猪屋 |
| [warzone_3](../../../../raw/current/scripts/map/static_layouts/warzone_3.lua#L5-L120) | `Warzone_3` | 16→4，0、MARSH | 4 猪人、1 鱼人、1 鱼人屋 |

- `Sculptures_2` 每个随机区域各取一项，选择范围为缪斯、兵卒、骑士或主教相应对象。三处交战布局只列对阵对象，不能由布局名推断运行时一定开战。[雕像及回调](../../../../raw/current/scripts/map/layouts.lua#L948-L957) [逐区域调用](../../../../raw/current/scripts/map/object_layout.lua#L189-L198) [交战布局](../../../../raw/current/scripts/map/layouts.lua#L859-L861)
- `InsertAdditionalSetPieces` 的随机分支打乱节点，排除入口和 `NODE_TYPE.Blank`，找不到就中止该任务的这段循环。同名同节点再次赋值仍为 1。验收时还要区分 `required_prefabs` 的实体计数，缺少指定实体且未禁用、检查生效时可能让本轮生成返回空。[随机分支](../../../../raw/current/scripts/map/storygen.lua#L263-L293) [指定实体](../../../../raw/current/scripts/map/tasksets/forest.lua#L40-L48) [计数](../../../../raw/current/scripts/map/forest_map.lua#L936-L943) [缺少时处理](../../../../raw/current/scripts/map/forest_map.lua#L971-L980)

### 聚落与遗迹房间

| 文件 | 布局与宿主 | 边长与地皮 | 核心对象 |
|---|---|---|---|
| [torch_pigking](../../../../raw/current/scripts/map/static_layouts/torch_pigking.lua#L5-L125) | [TorchPigking](../../../../raw/current/scripts/map/layouts.lua#L317)，`PigCity` | 32→8，0、GRASS、WOODFLOOR | 4 个 `pigtorch` 和 `pigking` |
| [torch_rabbit_cave](../../../../raw/current/scripts/map/static_layouts/torch_rabbit_cave.lua#L5-L81) | [TorchRabbitking](../../../../raw/current/scripts/map/layouts.lua#L732)，仅查到登记 | 32→8，WOODFLOOR、IMPASSABLE（索引 24） | 仅有 `monkeybarrel` |
| [walls_corner](../../../../raw/current/scripts/map/static_layouts/walls_corner.lua#L5-L182) | `CornerWall`，`Vacant` | 16→4，0、TRIM | 6 个 `wall_ruins` 和 4 个 `brokenwall_ruins` |
| [walls_corner2](../../../../raw/current/scripts/map/static_layouts/walls_corner2.lua#L5-L182) | `CornerWall2`，`Vacant` | 16→4，0、TRIM | 6 段墙和 4 段破墙 |
| [walls_straight](../../../../raw/current/scripts/map/static_layouts/walls_straight.lua#L5-L104) | `StraightWall`，`Vacant` | 16→4，0、TRIM | 3 段墙和 1 段破墙 |
| [walls_straight2](../../../../raw/current/scripts/map/static_layouts/walls_straight2.lua#L5-L104) | `StraightWall2`，`Vacant` | 16→4，0、TRIM | 3 段墙和 1 段破墙 |

- `PigCity` 请求一次 `TorchPigking`，`Pigs in the city` 和 `Land of Plenty` 引用该房间。地表默认任务集未列这两个任务。其 `Speak to the king` 选的是 `PigKingdom`，对应 `DefaultPigking`。[城市](../../../../raw/current/scripts/map/rooms/forest/pigs.lua#L76-L85) [任务一](../../../../raw/current/scripts/map/tasks/forest.lua#L199-L203) [任务二](../../../../raw/current/scripts/map/tasks/forest.lua#L645-L651) [默认任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L35) [默认任务](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L80-L84) [王国](../../../../raw/current/scripts/map/rooms/forest/pigs.lua#L52-L60)
- `cave_default` 主列表中的 `Residential` 请求 3 个 `Vacant`，可选的 `Residential2`、`Residential3` 分别请求 1 个、3–4 个。每个 `Vacant` 分别为四种墙段各取 2–3 次。布局中的 `data.health.percent` 给完整墙对象指定比例，另有独立破墙对象。[主列表](../../../../raw/current/scripts/map/tasksets/caves.lua#L38-L48) [可选项](../../../../raw/current/scripts/map/tasksets/caves.lua#L62-L68) [登记](../../../../raw/current/scripts/map/tasksets/caves.lua#L101) [住宅](../../../../raw/current/scripts/map/tasks/ruins.lua#L40-L47) [变体](../../../../raw/current/scripts/map/tasks/ruins.lua#L188-L211) [墙段登记](../../../../raw/current/scripts/map/layouts.lua#L842-L846) [次数](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L213-L218) [次数求值](../../../../raw/current/scripts/map/graphnode.lua#L259-L268)

## 关键流程

### 虫洞配对与中庭外圈

| 文件 | 布局键 | 边长与地皮 | 核心对象 |
|---|---|---|---|
| [wormhole_grass](../../../../raw/current/scripts/map/static_layouts/wormhole_grass.lua#L5-L57) | [WormholeGrass](../../../../raw/current/scripts/map/layouts.lua#L643) | 8→2，0 | 1 个 `wormhole_MARKER` |
| [tentacle_pillar](../../../../raw/current/scripts/map/static_layouts/tentacle_pillar.lua#L5-L65) | [TentaclePillar](../../../../raw/current/scripts/map/layouts.lua#L655) | 16→4，0、MARSH | 1 个 `wormhole_MARKER` |
| [tentacle_pillar_atrium_outer](../../../../raw/current/scripts/map/static_layouts/tentacle_pillar_atrium_outer.lua#L5-L710) | [TentaclePillarToAtriumOuter](../../../../raw/current/scripts/map/layouts.lua#L657) | 56→14，0、MARSH、UNDERROCK | 24 段 `atrium_fence`、洞穴花、蕨和石笋 |

1. 默认地表任务集请求 8 个 `WormholeGrass`，洞穴请求 10 个 `TentaclePillar`，均为标记请求数。每种布局按任务交集分配，任务耗尽时停止。[地表](../../../../raw/current/scripts/map/tasksets/forest.lua#L50-L52) [洞穴](../../../../raw/current/scripts/map/tasksets/caves.lua#L87-L89) [分配](../../../../raw/current/scripts/map/level.lua#L187-L214)
2. `GlobalPostPopulate` 按标记数组的遍历顺序两两分配 ID 并互写 `data.teleporter.target`，写入根图指定的实体数组。末尾落单的标记不入对，随后清除标记表。默认地表目标为 `wormhole`，洞穴为 `tentacle_pillar`。直接放置的[[reference/mechanisms/worldgen/setpieces-starts#冒险物件与测试房间|SaneWormhole]]对象不走这条标记路径。[默认值](../../../../raw/current/scripts/map/locations.lua#L2-L32) [传递](../../../../raw/current/scripts/map/forest_map.lua#L461-L462) [根图](../../../../raw/current/scripts/map/storygen.lua#L76-L78) [后处理](../../../../raw/current/scripts/map/forest_map.lua#L899) [调用](../../../../raw/current/scripts/map/network.lua#L770-L772) [配对](../../../../raw/current/scripts/map/network.lua#L901-L933)
3. `TentaclePillarToAtrium` 另有一次请求。内圈的 `tentacle_pillar_atrium` 带固定 ID、传送目标和 `data.spawn_outer`。主模拟的代理实体在 `OnLoad` 检查该标志，再按实体位置读取外圈布局。没有标志就返回。[任务候选](../../../../raw/current/scripts/map/tasksets/caves.lua#L97) [内外圈](../../../../raw/current/scripts/map/layouts.lua#L656-L657) [属性](../../../../raw/current/scripts/map/static_layouts/tentacle_pillar_atrium.lua#L73-L83) [代理与加载](../../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L512-L543)
4. 外圈只在原为陆地的地皮写非零项，对象也检查陆地，`fumarolearea` 内替换指定洞穴花。生成成功后先清理目标点半径 2.5 内符合条件的实体，再定位新实体。清理排除内圈布局对象种类和指定标签。[排除项](../../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L424-L438) [地皮](../../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L443-L461) [对象](../../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L489-L505)

### 海域预填充与旧存档补图

| 文件 | 使用状态 | 边长与地皮 | 核心对象 |
|---|---|---|---|
| [waterlogged2](../../../../raw/current/scripts/map/static_layouts/waterlogged2.lua#L5-L229) | `Waterlogged2`，补图候选 | 25→25，0、OCEAN_COASTAL、OCEAN_WATERLOG | 3 个 `watertree_pillar`、12 个 `treearea` |
| [waterlogged3](../../../../raw/current/scripts/map/static_layouts/waterlogged3.lua#L5-L169) | `Waterlogged3`，补图候选 | 20→20，同上 | 2 个 `watertree_pillar`、7 个 `treearea`、1 个空类型 |
| [waterlogged4](../../../../raw/current/scripts/map/static_layouts/waterlogged4.lua#L5-L142) | `Waterlogged4`，补图候选 | 15→15，同上 | 2 个 `watertree_pillar`、6 个空类型，无 `treearea` |
| [waterplant1](../../../../raw/current/scripts/map/static_layouts/waterplant1.lua#L5-L93) | 未见布局登记 | 10→10，0、OCEAN_SWELL | 4 个 `waterplant` |
| [waterplant2](../../../../raw/current/scripts/map/static_layouts/waterplant2.lua#L5-L104) | 未见布局登记 | 10→10，0、OCEAN_SWELL | 5 个 `waterplant` |

- **新世界**　地表 `default` 海面预填充对水木只列 `Waterlogged1`，请求 3 次。`Ocean_PlaceSetPieces` 按名称先转换一次再按次数入队，位置可能找不到，不能把编号 2–4 当作这里的随机变体。[清单](../../../../raw/current/scripts/map/tasksets/forest.lua#L61-L65) [海洋开关](../../../../raw/current/scripts/map/forest_map.lua#L883-L887) [入队与放置](../../../../raw/current/scripts/map/ocean_gen.lua#L633-L656)
- **旧存档**　地表升级步骤 5.07 设置补图标志，5.08 以现有 `watertree_pillar` 数除以 3 向下取整估算已有布局数，不足 3 时设置补差标志。主模拟载入地图后分别处理这两个标志，常规调用默认尝试 3 次，补差调用传入差额。[升级](../../../../raw/current/scripts/savefileupgrades.lua#L1186-L1212) [时点](../../../../raw/current/scripts/gamelogic.lua#L514-L521) [分支](../../../../raw/current/scripts/map/retrofit_savedata.lua#L208-L218) [默认值](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L292-L294)
- **回退顺序**　每次依次拼接 `Waterlogged1` 到 `Waterlogged4`，每个编号先试全 `OCEAN_ROUGH`，再试允许混入 `OCEAN_SWELL` 的区域，首次成功就结束这一轮。区域内若有船等阻止对象，`FindEntsInArea` 返回空值。可用时先移除列出的旧对象，再定点放置。注意候选循环取的是打乱后第一个位置，不能保证逐个试遍。[阻止条件](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L7-L22) [海域判断](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L331-L359) [选址与写入](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L363-L409) [动态名称与回退](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L411-L421)

## 常见陷阱与限制

- 四个水木布局都配置了 `treearea` 回调，能返回 `oceantree`、`oceanvine`、`oceanvine_deco` 等。4 号没有相应区域键，不能按六个空字符串对象推算六次回调。[回调绑定](../../../../raw/current/scripts/map/layouts.lua#L1288-L1320) [内容](../../../../raw/current/scripts/map/layouts.lua#L19-L45) [返回](../../../../raw/current/scripts/map/layouts.lua#L63-L69) [按键匹配](../../../../raw/current/scripts/map/object_layout.lua#L189-L198)
- 海草在 `OceanRough` 房间有另一条来源。`waterplant_spawner_rough` 进入成簇生成流程，按配置尝试布置 `waterplant`。观察到海草不能证明使用了两张同名静态图。[房间](../../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L56-L78) [定义](../../../../raw/current/scripts/map/bunches.lua#L70-L79) [执行入口](../../../../raw/current/scripts/map/forest_map.lua#L931-L932) [按键生成](../../../../raw/current/scripts/map/bunch_spawner.lua#L156-L178)

## 验证记录

- 源码审阅覆盖 2026-12-12 的 Steam buildid 26797476，核对地标数据、普通与动态查名、图后处理、主模拟外圈与旧档补图。
- 未见登记或选用限于本版 Lua 的模块路径、布局表、房间、任务集、关卡、补图及预制物调用。未检验空类型对象的最终处理、外部模组与实际放置成功率。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
