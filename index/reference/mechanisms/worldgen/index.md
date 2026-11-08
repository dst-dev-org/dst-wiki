---
title: 世界生成与场景脚本索引
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 世界生成与场景脚本

查模组如何注册房间、任务、任务集、预设和起点，见 [[index/reference/api/worldgen/index|世界生成 API]]。查场景脚本执行器的组件接口，见 [[reference/components/scenariorunner|scenariorunner]]。

## 生成算法、关卡与房间

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/worldgen/generation-graph-placement|任务图连边与布局坐标]] | 从房间栈和图边追到 WorldSim 定位，按布局类型检查圆形坐标、空间预留和实体落点。 | 任务图连边、房间栈、布局坐标、圆形布局、Graph、Edge、Stack、placement、RunForceDirected、ResetextentsForPoly / active |
| [[reference/mechanisms/worldgen/generation-terrain|房间地皮回调与海面生成]] | 定位房间改地皮和填海的执行阶段，核对 RUNCA 参数、海面预填距离、噪声阈值与旧档补海条件。 | 房间地皮回调、海面生成、旧档补海、custom_tiles、RUNCA、Roomify、MakeSetpieceBlockerRoom、PlaceLightBeam、ocean_gen_config、has_ocean、map/customise / active |
| [[reference/mechanisms/worldgen/generation-selection|入口房间与随机布景分配]] | 分清入口房间集合与陷阱、保护资源候选池，追查 Rare 重抽、任务背景过滤、节点分配和重试范围。 | 入口房间、随机布景分配、保护资源、陷阱候选池、blockersets、protected_resources、traps、AddSetPeices、level_set_piece_blocker、ChooseSetPieces / active |
| [[reference/mechanisms/worldgen/terrain-presets|洞穴预设与原版任务集的选用边界]] | 从洞穴预设追到房间布点，区分默认月岛、同名绿洲布局、未入原版任务集的跳岛任务与内部熔炉模式。 | DST_CAVE、DST_CAVE_PLUS、TERRARIA_CAVE、cave_default、DLCtasks、Oasis、IslandHop_Start、island_hopping、moonisland_tasks、LavaArenaTask、lavaarena_taskset、房间分布权重 / active |
| [[reference/mechanisms/worldgen/terrain-cave-rooms|洞穴绿蘑菇林、天坑与毒菌蟾蜍场地]] | 按 cave_default 追踪绿蘑菇林、出口配房和场地布局，排查起点覆盖、鱼缸标签与自定义地皮对布点的影响。 | GreenForest、GreenMushNoise、GreenMushSinkhole、BGSinkhole、CaveExitTask、SinkholeCopses、ToadstoolArena、Hutch_Fishbowl、洞穴起点布局 / active |
| [[reference/mechanisms/worldgen/terrain-forest-rooms|森林生物房间、空白地形与虫洞配对]] | 分清森林默认与经典任务选用的生物房间、备用地形模板，以及任务集布置虫洞和洞口的路径。 | BeeClearing、BeeQueenBee、BeefalowPlain、SpiderVillage、BurntForestStart、SafeSwamp、TallbirdNests、BGDirt、BGImpassableRock、WormholeGrass、wormhole_MARKER、GrassySinkhole / active |

## 洞穴网格与石窟

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/worldgen/maze-cells|洞穴迷宫的出口拼装与石窟起点]] | 按 Maze 标签和出口编号追查洞穴网格的选型、旋转与落点，区分已注册的通用房型和未见挂载的石窟起点。 | maze_tiles、MAZE_CELL_EXITS、GetPointsForMetaMaze、迷宫出口方向、grotto_start / active |
| [[reference/mechanisms/worldgen/maze-military|遗迹军事区与坑道的网格房型]] | 对照 Military 与可选的 MilitaryPits，按格型查走廊、军械房、不可通行地皮和遗迹刷新器。 | MilitaryPits、MilitaryMaze、room_armoury、pit_room_armoury、坑道地皮、军械房 / active |
| [[reference/mechanisms/worldgen/maze-residential|遗迹住宅的背景节点、走廊与房间]] | 从 Residential 的背景节点和 Residential2 的显式房间追到住宅网格，区分空走廊、家具与猴桶来源。 | RuinedCity、Residential2、hallway_residential、room_residential、住宅走廊、住宅猴桶 / active |
| [[reference/mechanisms/worldgen/maze-archive-atrium|远古档案馆与中庭的特殊格和走廊]] | 区分 ArchiveMaze 随机端点与 AtriumMaze 近远端点，定位钥匙房、走廊宝箱和旧档补建所用布局。 | ArchiveMaze、AtriumMaze、archive_end、archive_fourblock、archive_hallway、atrium_hallway、档案馆钥匙房、中庭走廊 / active |

## 地标、奇遇与开局布局

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/worldgen/layouts-starts|静态布局采样、开局与谜题]] | 从 Tiled 地皮和对象属性追到生成记录，区分 plus 开局、测试谜题与仅登记的起点。 | Tiled、BG_TILES、FG_OBJECTS、DefaultPlusStart、MaxPuzzle2、开局宝箱、BargainStart、PreSummerStart、NightmareStart、nightmare_start_easy、PermaWinterNight、BlueMushyStart、RuinsStart2、MaxPuzzle3、ResurrectionStoneWinter、ResurrectionStoneLit / active |
| [[reference/mechanisms/worldgen/layouts-chess|棋盘布景与入口阻挡房]] | 从森林预设的随机布景和任务房间两条路径，判断棋盘、雕像与入口阻挡物何时参与生成。 | Chessy_2、Maxwell1、ChessSpot1、ChessBlocker、棋盘布局、Chessy_5、Chessy_6、Maxwell2、Maxwell3、Maxwell4、Maxwell6、Maxwell7、ChessSpot2、ChessSpot3、ChessBlockerB、ChessBlockerC / active |
| [[reference/mechanisms/worldgen/layouts-caves|洞穴聚落、天坑与遗迹布景]] | 按洞穴任务、房间和标签定位兔人聚落、天坑、遗迹营房与蝙蝠洞，区分仅登记的补给基地。 | RabbitTown、Mudlights、EvergreenSinkhole、Barracks2、bat_boss_cave2、洞穴布局、RabbitHermit、RabbitCity、GrassySinkhole、PondSinkhole、MushBase、SinkBase / active |
| [[reference/mechanisms/worldgen/layouts-ocean|盐池、月岛与猴岛补图]] | 区分盐池预填、海岸房间和月岛任务，追踪旧档修补的尺寸回退与猴岛动态选名。 | BrinePool2、BullkelpFarmSmall、MoonFissures、retrofit_moonisland_small、monkeyisland_retrofitlarge_01、海岛补图、BrinePool3、AbandonedWarf2、AbandonedWarf3、MoonAltarRockGlass、MoonAltarRockIdol、MoonAltarRockSeed、moontrees_1、retrofit_brinepool_tiny、retrofit_moonisland_medium、monkeyisland_retrofitlarge_02、monkeyisland_retrofitsmall_02 / active |
| [[reference/mechanisms/worldgen/layouts-encounters|资源守卫、墓地与地表聚落]] | 按 Sandbox 背景筛选和任务入口追查守卫资源、开发者墓地、猪人聚落及未见选用的奇遇。 | pigguard_berries、hound_rocks、lures_and_worms、Dev Graveyard、PigTown、InsaneWormhole、资源奇遇、pigguard_berries_easy、pigguard_grass、pigguard_grass_easy、leif_forest、grass_spots、eyebone_grave、PigGuardsEasy、PigGuardsB、MacTuskCity、MacTuskTown、MaxMermShrine、InsaneEyebone、InsaneFlint、InsaneEnclosedWormhole、insane_rabbit_king / active |
| [[reference/mechanisms/worldgen/setpieces-skeletons|骷髅奇遇、补给点与静态布局解析]] | 从 poi 与 boons 的抽取追到任务筛选、地皮采样和区域展开，排查冬季骷髅缺席、同名覆盖及物品损耗。 | 骷髅奇遇、骨架奇遇、静态布局地皮、skeleton_mushjack、small_boon、pointsofinterest、AddSingleSetPeice / active |
| [[reference/mechanisms/worldgen/setpieces-blockers|入口阻塞、守卫资源与陷阱布局]] | 区分任务入口房间和 protected、traps 随机候选，核对蜘蛛巢、高脚鸟巢、触手、猎犬与陷阱箱的实际挂载。 | 入口阻塞布局、SpiderBlocker、TentacleBlocker、TallbirdBlocker、tenticle_reeds、法杖猎犬陷阱、冬季陷阱布局 / active |
| [[reference/mechanisms/worldgen/setpieces-landmarks|雕像、聚落、虫洞与海上地标的放置路径]] | 分辨随机地标、房间定额、虫洞标记、中庭载入补放和 Waterlogged 旧档回退，定位地标缺失的阶段。 | 雕像布局、Warzone_1、TorchPigking、遗迹墙布局、WormholeGrass、TentaclePillarToAtriumOuter、Waterlogged2、海上地标补图、waterplant1 / active |
| [[reference/mechanisms/worldgen/setpieces-starts|全黑开局、冬季起点与遗留测试布局]] | 追踪 LIGHTS_OUT 的起点和箱子，区分冬季、冒险与测试布局的登记、房间引用和实际选用条件。 | 全黑开局布局、DarknessStart、冬季起点、WinterStartMedium、ThisMeansWarStart、TeleportatoCrankLayout、SaneWormhole、SymmetryTest、TEST_ROOM / active |

## 场景脚本

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/worldgen/containers-lifecycle|容器场景的装箱时机与一次性陷阱]] | 查首次装箱、读档重挂与迷宫箱效果，开箱或敲击判定正常返回后即使落空也清场景 | 容器场景生命周期、开箱陷阱、chestfunctions、AddChestItems、InitializeChestTrap、OnOpenChestTrap、chest_openfunctions、chest_labyrinth、chest_labyrinth_mimic / active |
| [[reference/mechanisms/worldgen/containers-loot|宝箱与容器的战利品表和陷阱变体]] | 按预设及布局追踪开局箱、冰箱、弃船钓具盒、背包和四箱物资，区分季节、蜂群、鬼魂陷阱的效果与挂载范围 | 开局箱物资、弃船钓具盒、checkmate 四箱、chest_tools、chest_crafting、chest_totaldarkness_start、chest_presummer、chest_cavefood、container_giveloot、tacklecontainer_fishing、chestloot_checkmate_light、chestloot_checkmate_rot、chestloot_checkmate_refined、chestloot_checkmate_magic、chest_summer、chest_winter、chest_bees、chest_ghosts / active |
| [[reference/mechanisms/worldgen/events-starts|开局场景的蜘蛛巢、背包、冰箱与王座镜头]] | 查 plus 起点重设蜘蛛巢的范围、仅登记的背包布局如何填充，以及夏季冰箱和王座镜头的触发前提。 | newgameplus、packloot_nightmare、packloot_winter_start_medium、icebox_summer、camera_maxwellthrone、噩梦背包缺蓝图 / active |
| [[reference/mechanisms/worldgen/events-objects|世界物件的随机损耗、点火与幽灵触发]] | 查奇遇物件的损耗优先级、墙体受损与点火的挂载边界，区分拾取眼骨时的缓存和墓地最后完工后的重扫。 | random_damage、damagewalls、item_degrade、lightonfire、eyebone_ghost、graveyard_ghosts、挖完墓地刷鬼 / active |

返回 [[index/reference/mechanisms/index|内部机制]]。
