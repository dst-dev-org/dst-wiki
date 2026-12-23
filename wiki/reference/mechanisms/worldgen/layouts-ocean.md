---
title: 盐池、月岛与猴岛补图
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分盐池预填、海岸房间和月岛任务，追踪旧档修补的尺寸回退与猴岛动态选名。
aliases: ["BrinePool2","BullkelpFarmSmall","MoonFissures","retrofit_moonisland_small","monkeyisland_retrofitlarge_01","海岛补图","BrinePool3","AbandonedWarf2","AbandonedWarf3","MoonAltarRockGlass","MoonAltarRockIdol","MoonAltarRockSeed","moontrees_1","retrofit_brinepool_tiny","retrofit_moonisland_medium","monkeyisland_retrofitlarge_02","monkeyisland_retrofitsmall_02"]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/static_layouts/brinepool2.lua
  - map/layouts.lua
  - map/static_layouts/brinepool3.lua
  - map/static_layouts/bullkelpfarmsmall.lua
  - map/static_layouts/abandonedwarf2.lua
  - map/static_layouts/abandonedwarf3.lua
  - map/static_layouts/moonaltarrockglass.lua
  - map/static_layouts/moonaltarrockidol.lua
  - map/static_layouts/moonaltarrockseed.lua
  - map/static_layouts/fissures_1.lua
  - map/static_layouts/moontrees_1.lua
  - map/static_layouts/retrofit_brinepool_tiny.lua
  - map/static_layouts/retrofit_moonisland_medium.lua
  - map/static_layouts/retrofit_moonisland_small.lua
  - map/static_layouts/monkeyisland_retrofitlarge_01.lua
  - map/static_layouts/monkeyisland_retrofitlarge_02.lua
  - map/static_layouts/monkeyisland_retrofitsmall_02.lua
  - map/tasksets/forest.lua
  - map/forest_map.lua
  - gamelogic.lua
  - map/retrofit_savedata.lua
  - map/ocean_retrofit_island.lua
  - map/static_layout.lua
  - map/ocean_gen.lua
  - map/rooms/forest/terrain_ocean.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/level.lua
  - map/storygen.lua
  - savefileupgrades.lua
reliability: verified
validation: source-reviewed
status: active
---

# 盐池、月岛与猴岛补图

## 快速判断

- **职责与适用**　普通森林任务集分别用 `set_pieces` 放月岛地标、`ocean_prefill_setpieces` 预填盐池、`ocean_population` 交给海面房间布置海带。[任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L50-L73) [合入关卡](../../../../raw/current/scripts/map/level.lua#L92-L109)
- **优先使用**　排查新图看 `has_ocean` 下的预填、海水转换和填充顺序。排查旧档先查主模拟载图时的 `DoRetrofitting` 和升级标记。[新图](../../../../raw/current/scripts/map/forest_map.lua#L883-L897) [旧档](../../../../raw/current/scripts/gamelogic.lua#L514-L523)
- **重要副作用**　旧档盐池修补有先清空三组实体再找落点的分支。猴岛补图会移除选中区域里的部分已有记录。[盐池](../../../../raw/current/scripts/map/retrofit_savedata.lua#L102-L112) [猴岛](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L525-L540)
- **修改边界**　以下文件均用 64 像素网格，未见对象绑定 `scenario`。17、18、20 分别对应 `OCEAN_COASTAL_SHORE`、`OCEAN_COASTAL`、`OCEAN_BRINEPOOL`，33、34 为 `PEBBLEBEACH`、`METEOR`，45、46 为 `MONKEY_DOCK`、`MONKEY_GROUND`。[映射](../../../../raw/current/scripts/map/static_layout.lua#L33-L36) 详见 [[reference/mechanisms/worldgen/layouts-starts#从网格到生成记录|采样与对象层]]、[[reference/mechanisms/worldgen/layouts-starts#判读引用|引用范围]]。

## 关键流程

### 新图的海面预填与房间填充

有海洋时，`Ocean_PlaceSetPieces` 先以 `IMPASSABLE` 为目标处理预填项，转水后 `PopulateOcean` 再逐房间按水域类型填充。`OceanCoastal` 的 `countstaticlayouts` 里小型海带场请求 6 次，另有 `distributeprefabs.bullkelp_plant`，两者要分开排查。[调用顺序](../../../../raw/current/scripts/map/forest_map.lua#L884-L897) [逐房间](../../../../raw/current/scripts/map/ocean_gen.lua#L784-L789) [计数入口](../../../../raw/current/scripts/map/ocean_gen.lua#L719-L726) [海岸房](../../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L15-L31)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [brinepool2](../../../../raw/current/scripts/map/static_layouts/brinepool2.lua#L5-L8) | 22×22 · [0、20](../../../../raw/current/scripts/map/static_layouts/brinepool2.lua#L38-L60) | [BrinePool2](../../../../raw/current/scripts/map/layouts.lua#L1095) | 24 个 `saltstack_area`、5 个 `cookiecutter_spawner` 标记。默认预填请求 2 次，也用于修补。 [对象](../../../../raw/current/scripts/map/static_layouts/brinepool2.lua#L72-L380) |
| [brinepool3](../../../../raw/current/scripts/map/static_layouts/brinepool3.lua#L5-L8) | 20×20 · [0、20](../../../../raw/current/scripts/map/static_layouts/brinepool3.lua#L38-L58) | [BrinePool3](../../../../raw/current/scripts/map/layouts.lua#L1102) | 21 个 `saltstack_area`、5 个 `cookiecutter_spawner` 标记。默认预填请求 2 次，也用于修补。 [对象](../../../../raw/current/scripts/map/static_layouts/brinepool3.lua#L70-L345) |
| [bullkelpfarmsmall](../../../../raw/current/scripts/map/static_layouts/bullkelpfarmsmall.lua#L5-L8) | 4×4 · [0](../../../../raw/current/scripts/map/static_layouts/bullkelpfarmsmall.lua#L38-L42) | [BullkelpFarmSmall](../../../../raw/current/scripts/map/layouts.lua#L1074) | 海岸房。7 个 `kelp_area`，采样全 0，布对象时不在此处改地皮。 [对象](../../../../raw/current/scripts/map/static_layouts/bullkelpfarmsmall.lua#L54-L120) |
| [abandonedwarf2](../../../../raw/current/scripts/map/static_layouts/abandonedwarf2.lua#L5-L8) | 10×10 · [0、9、17](../../../../raw/current/scripts/map/static_layouts/abandonedwarf2.lua#L38-L48) | [AbandonedWarf2](../../../../raw/current/scripts/map/layouts.lua#L1062) | 仅登记。`miniflare`，地皮含 `WOODFLOOR`。 [对象](../../../../raw/current/scripts/map/static_layouts/abandonedwarf2.lua#L60-L71) |
| [abandonedwarf3](../../../../raw/current/scripts/map/static_layouts/abandonedwarf3.lua#L5-L8) | 12×12 · [0、9、17](../../../../raw/current/scripts/map/static_layouts/abandonedwarf3.lua#L38-L50) | [AbandonedWarf3](../../../../raw/current/scripts/map/layouts.lua#L1068) | 仅登记。`miniflare` 与 `bullkelp_plant`，同样混用木地板与岸边地皮。 [对象](../../../../raw/current/scripts/map/static_layouts/abandonedwarf3.lua#L62-L172) |

普通盐池和小海带场的区域函数各按 `math.random() < 0.9` 返回 `saltstack` 或 `bullkelp_plant`，未通过就返回空值。一次 `Ocean_PlaceSetPieces` 按名称先取布局并展开一次，再按 `count` 多次放入同一对布局和对象列表，打乱后尝试落位。不要把重复请求理解为逐份重抽区域。函数最后返回遍历总数 `total`，实际成功数 `num_placed` 出现在日志里。[配置](../../../../raw/current/scripts/map/layouts.lua#L1074-L1077) [盐池](../../../../raw/current/scripts/map/layouts.lua#L1095-L1105) [请求](../../../../raw/current/scripts/map/tasksets/forest.lua#L61-L65) [展开与计数](../../../../raw/current/scripts/map/ocean_gen.lua#L633-L657)

### 新图的月岛任务

三种祭坛岩分别向 `MoonIsland_Mine` 请求一块。`MoonFissures` 请求一块，候选列出了 `MoonIsland_Fissures`、`MoonIsland_Mine`、`MoonIsland_Forest`，默认主列表包含后两者。指定任务的 `set_pieces` 从已选任务取交集；`MoonIsland_Mine` 虽有 `level_set_piece_blocker`，该标记过滤的是另一条关卡布景分配路径。[默认主列表](../../../../raw/current/scripts/map/tasksets/forest.lua#L17-L22) [地标](../../../../raw/current/scripts/map/tasksets/forest.lua#L55-L59) [任务限制](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L363-L372) [过滤](../../../../raw/current/scripts/map/level.lua#L152-L165) [指定任务](../../../../raw/current/scripts/map/level.lua#L187-L214) [节点筛选](../../../../raw/current/scripts/map/storygen.lua#L228-L260)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [moonaltarrockglass](../../../../raw/current/scripts/map/static_layouts/moonaltarrockglass.lua#L5-L8) | 2×2 · [0、34](../../../../raw/current/scripts/map/static_layouts/moonaltarrockglass.lua#L38-L40) | [MoonAltarRockGlass](../../../../raw/current/scripts/map/layouts.lua#L1044) | 矿区。`moon_altar_rock_glass`。 [对象](../../../../raw/current/scripts/map/static_layouts/moonaltarrockglass.lua#L52) |
| [moonaltarrockidol](../../../../raw/current/scripts/map/static_layouts/moonaltarrockidol.lua#L5-L8) | 2×2 · [0、34](../../../../raw/current/scripts/map/static_layouts/moonaltarrockidol.lua#L38-L40) | [MoonAltarRockIdol](../../../../raw/current/scripts/map/layouts.lua#L1045) | 矿区。`moon_altar_rock_idol`。 [对象](../../../../raw/current/scripts/map/static_layouts/moonaltarrockidol.lua#L52) |
| [moonaltarrockseed](../../../../raw/current/scripts/map/static_layouts/moonaltarrockseed.lua#L5-L8) | 2×2 · [0、34](../../../../raw/current/scripts/map/static_layouts/moonaltarrockseed.lua#L38-L40) | [MoonAltarRockSeed](../../../../raw/current/scripts/map/layouts.lua#L1046) | 矿区。`moon_altar_rock_seed`。 [对象](../../../../raw/current/scripts/map/static_layouts/moonaltarrockseed.lua#L52) |
| [fissures_1](../../../../raw/current/scripts/map/static_layouts/fissures_1.lua#L5-L8) | 3×3 · [34](../../../../raw/current/scripts/map/static_layouts/fissures_1.lua#L38-L41) | [MoonFissures](../../../../raw/current/scripts/map/layouts.lua#L1050) | 任务布景，单块有三处 `moon_fissure`。 [对象](../../../../raw/current/scripts/map/static_layouts/fissures_1.lua#L53-L75) |
| [moontrees_1](../../../../raw/current/scripts/map/static_layouts/moontrees_1.lua#L5-L8) | 5×5 · [4、12](../../../../raw/current/scripts/map/static_layouts/moontrees_1.lua#L38-L43) | 未见挂载 | `tree_area` 与 `moon_tree_petal_worldgen`。相近的注册键 `moontrees_2` 指向另一份文件。[对照](../../../../raw/current/scripts/map/layouts.lua#L1034-L1038) [对象](../../../../raw/current/scripts/map/static_layouts/moontrees_1.lua#L55-L154) |

## 典型接入

### 旧档缺盐池时追踪重建

升级项 5.031 给带海洋的森林档设置修补标记。`DoRetrofitting` 清标记并调用 `FixNoBrinePools`。`cookiecutter_spawner` 记录数 ≤4 **或** `saltstack` 数 ≤20 时，先清空这两组和 `cookiecutter`。[升级条件](../../../../raw/current/scripts/savefileupgrades.lua#L985-L993) [执行入口](../../../../raw/current/scripts/map/retrofit_savedata.lua#L183-L187) [数量判断](../../../../raw/current/scripts/map/retrofit_savedata.lua#L102-L111)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [retrofit_brinepool_tiny](../../../../raw/current/scripts/map/static_layouts/retrofit_brinepool_tiny.lua#L5-L8) | 4×4 · [20](../../../../raw/current/scripts/map/static_layouts/retrofit_brinepool_tiny.lua#L38-L42) | [retrofit_brinepool_tiny](../../../../raw/current/scripts/map/layouts.lua#L1266) | 修补专用。5 个 `saltstack_area` 和一个 `cookiecutter_spawner`。区域函数固定返回 `saltstack`。[配置](../../../../raw/current/scripts/map/layouts.lua#L1266-L1269) [对象](../../../../raw/current/scripts/map/static_layouts/retrofit_brinepool_tiny.lua#L54-L109) |

- 在去掉边缘的扫描区找到盐池地皮，先请求 20 个微型布局。再按 `8 - floor(已加微型数/2)` 的正差额尝试 `BrinePool1`。没找到时在 `OCEAN_ROUGH` 或 `OCEAN_SWELL` 上按 4、2、2 请求 `BrinePool1/2/3`。[扫描](../../../../raw/current/scripts/map/retrofit_savedata.lua#L77-L82) [两支](../../../../raw/current/scripts/map/retrofit_savedata.lua#L111-L139)
- 实际尝试数受候选位置数限制。写入单个 `saltstack` 前还会跳过离船距离平方小于 `4.25²` 的位置。布局计数不能用来反推补齐的实体数。[位置与计数](../../../../raw/current/scripts/map/retrofit_savedata.lua#L54-L74) [检查](../../../../raw/current/scripts/map/retrofit_savedata.lua#L88-L96) [回调](../../../../raw/current/scripts/map/retrofit_savedata.lua#L10-L18)

### 旧档补岛时追踪尺寸回退

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [retrofit_moonisland_medium](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_medium.lua#L5-L8) | 48×48 · [0、3、17、18、33、34](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_medium.lua#L38-L86) | [retrofit_moonisland_medium](../../../../raw/current/scripts/map/layouts.lua#L1244) | 月岛中型。`moon_fissure`、`tree_area`、`fissure_area`，另直接带三种祭坛岩。 [对象](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_medium.lua#L98) [另见](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_medium.lua#L840) [后段](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_medium.lua#L961) [补充](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_medium.lua#L3604-L3626) |
| [retrofit_moonisland_small](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L5-L8) | 18×18 · [17、18、33、34](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L38-L56) | [retrofit_moonisland_small](../../../../raw/current/scripts/map/layouts.lua#L1233) | 月岛小型。`moon_fissure`、`hotspring`、树与裂隙区域、`moonglass_rock`。 [对象](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L68-L123) [另见](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L385) [后段](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L583) [补充](../../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L1327) |
| [monkeyisland_retrofitlarge_01](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_01.lua#L5-L8) | 36×36 · [0、17、18、45、46](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_01.lua#L38-L74) | [monkeyisland_retrofitlarge_01](../../../../raw/current/scripts/map/layouts.lua#L1324) | 大型 01。`monkeyisland_portal`、`boat_pirate`、`boat`、`dock_tile_registrator`、`monkeyqueen` 和 `monkeyhut_area`。 [对象](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_01.lua#L86-L141) [另见](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_01.lua#L467-L475) [后段](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_01.lua#L4797) [补充](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_01.lua#L4946) |
| [monkeyisland_retrofitlarge_02](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_02.lua#L5-L8) | 36×36 · [0、17、18、45、46](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_02.lua#L38-L74) | [monkeyisland_retrofitlarge_02](../../../../raw/current/scripts/map/layouts.lua#L1336) | 大型 02。传送门、`boat_pirate`、码头记录、`monkeyqueen` 和 `monkeyhut_area`。 [对象](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_02.lua#L86-L108) [另见](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_02.lua#L467-L475) [后段](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_02.lua#L4039) [补充](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitlarge_02.lua#L4177) |
| [monkeyisland_retrofitsmall_02](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_02.lua#L5-L8) | 26×26 · [0、17、18、45、46](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_02.lua#L38-L64) | [monkeyisland_retrofitsmall_02](../../../../raw/current/scripts/map/layouts.lua#L1360) | 小型 02。同类传送门、船、码头记录、`monkeyqueen` 和 `monkeyhut_area`。 [对象](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_02.lua#L76-L98) [另见](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_02.lua#L324-L332) [后段](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_02.lua#L2756) [补充](../../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_02.lua#L2905) |

**月岛**　5.00 升级项为先前无海洋的森林档设 `retrofit_oceantiles`。转水后按大、中、小短路尝试，传入的区域参数依次是 92、50、20。检查两轴均从 0 到该参数，含端点；中、小图的 48、18 是布局边长，不能用作检查参数。候选按离地图中心的距离平方排序，取首项后写对象密度与拓扑。中小图的树区域有随机门槛，裂隙区域固定给出 `moon_fissure`。[标记](../../../../raw/current/scripts/savefileupgrades.lua#L900-L917) [消费](../../../../raw/current/scripts/map/retrofit_savedata.lua#L170-L180) [区域检查](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L99-L106) [排序与回退](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L125-L143) [区域](../../../../raw/current/scripts/map/layouts.lua#L1233-L1251)

**猴岛**　5.12 升级项设置补图标记。先抽一次 1 或 2，拼在 `large_0` 或 `small_0` 后。先大后小，每个尺寸先试纯 `OCEAN_ROUGH`，再放宽到 `OCEAN_ROUGH` 或 `OCEAN_SWELL`，全程沿用同一个编号。注册表还包括小型 01。[标记](../../../../raw/current/scripts/savefileupgrades.lua#L1240-L1242) [消费](../../../../raw/current/scripts/map/retrofit_savedata.lua#L226-L228) [水域](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L471-L489) [拼名](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L554-L563) [注册](../../../../raw/current/scripts/map/layouts.lua#L1324-L1367)

检查候选时，区域内命中 `boat` 等阻挡名单就拒绝该位置；通过时先删除查到的实体记录，再 `Place` 并按配置补拓扑。`monkeyhut_area` 每个标记返回两个 `monkeyhut`，`monkeyisland_prefabs` 另按面积抽植物等对象。[区域检索](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L7-L22) [名单与执行](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L511-L546) [区域函数](../../../../raw/current/scripts/map/layouts.lua#L73-L97)

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对海面布局、月岛任务、旧档升级标记、数量判断、补图顺序与动态键。
- 未覆盖　引擎选址、具体存档的升级路径、最终拓扑及生成密度。
- 游戏运行　未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
