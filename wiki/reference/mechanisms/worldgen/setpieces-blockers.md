---
title: 入口阻塞、守卫资源与陷阱布局
created: 2026-12-12
updated: 2026-12-12
type: mechanism
summary: 区分任务入口房间和 protected、traps 随机候选，核对蜘蛛巢、高脚鸟巢、触手、猎犬与陷阱箱的实际挂载。
aliases: [入口阻塞布局, SpiderBlocker, TentacleBlocker, TallbirdBlocker, tenticle_reeds, 法杖猎犬陷阱, 冬季陷阱布局]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:26797476"
sources:
  - map/storygen.lua
  - worldgen_main.lua
  - map/room_functions.lua
  - map/layouts.lua
  - map/tasksets/forest.lua
  - map/tasks/forest.lua
  - map/static_layout.lua
  - map/graphnode.lua
  - map/rooms/forest/blockers.lua
  - map/static_layouts/spider_blocker_easy.lua
  - map/static_layouts/spider_blocker_easy_b.lua
  - map/static_layouts/spider_blocker.lua
  - map/static_layouts/spider_blocker_b.lua
  - map/static_layouts/spider_blocker_c.lua
  - map/static_layouts/tallbird_blocker_small.lua
  - map/static_layouts/tallbird_blocker.lua
  - map/static_layouts/tallbird_blocker_b.lua
  - map/static_layouts/tentacles_blocker_small.lua
  - map/static_layouts/tentacles_blocker.lua
  - map/protected_resources.lua
  - map/traps.lua
  - map/static_layouts/spider_forest.lua
  - map/static_layouts/wasphive_grass_easy.lua
  - map/static_layouts/tenticle_reeds.lua
  - map/static_layouts/tallbird_rocks.lua
  - map/static_layouts/trap_firestaff.lua
  - map/static_layouts/trap_icestaff.lua
  - map/static_layouts/trap_spoilfood.lua
  - map/static_layouts/trap_winter.lua
  - map/static_layouts/trap_winter_deciduous.lua
  - map/static_layouts/trap_forceinsane.lua
  - map/blockersets.lua
  - scenarios/staff_hounds.lua
  - scenarios/chest_winter.lua
  - scenarios/chest_insanity.lua
  - scenarios/chest_foodspoil.lua
reliability: verified
validation: source-reviewed
status: active
---

# 入口阻塞、守卫资源与陷阱布局

## 快速判断

- **优先使用**　需要控制任务入口时先查任务的 `entrance_room` 与房间模板。守卫资源和陷阱走两次独立的候选抽取，分别受 `protected` 与 `traps` 是否为 `never` 控制。[入口](../../../../raw/current/scripts/map/storygen.lua#L1238-L1256) [随机池](../../../../raw/current/scripts/worldgen_main.lua#L337-L355)
- **重要副作用**　下表“入口房间与布局键”中的十个房间由 `MakeSetpieceBlockerRoom` 创建。它们以 `IMPASSABLE` 为基础地皮，带 `ForceConnected`、`RoadPoison` 标签，各请求一次指定布局来布置地皮和对象。替换布局时要保留通路设计。[房间工厂](../../../../raw/current/scripts/map/room_functions.lua#L86-L93) [放置参数](../../../../raw/current/scripts/map/layouts.lua#L548-L596)
- **修改边界**　下列阻塞项能从任务定义追到布局，但本版地表 `default` 与 `classic` 主列表、可选列表未选入这些阻塞任务。查[[reference/api/worldgen/add-task-set|任务集]]时要逐字匹配任务 ID。[默认](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L35) [经典](../../../../raw/current/scripts/map/tasksets/forest.lua#L80-L101) [有入口的任务](../../../../raw/current/scripts/map/tasks/forest.lua#L396-L439)

## 关键接口

边长表示正方形原网格 → 采样后地皮格。本页均为 16 像素网格，0 表示本布局未指定地皮。对象数量按 `FG_OBJECTS` 定义计，普通节点还需预留成功且对象落在陆地。详见[[reference/mechanisms/worldgen/setpieces-skeletons#从布局到实体记录|布局解析与场景挂载]]。[地皮索引](../../../../raw/current/scripts/map/static_layout.lua#L31-L32) [采样与筛选](../../../../raw/current/scripts/map/static_layout.lua#L55-L78) [落点](../../../../raw/current/scripts/map/graphnode.lua#L238-L268)

### 入口房间与布局键

每行按房间 → 布局查找；后三列来自布局注册和数据文件。十个布局都用 `NORMAL` 起始掩码、`IGNORE_IMPASSABLE_BARREN_RESERVED` 填充掩码、`CENTER` 位置，没有显式 `scenario`。[高脚鸟](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L97-L99) [蜘蛛](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L216-L220) [触手](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L277-L278) [统一参数](../../../../raw/current/scripts/map/layouts.lua#L548-L596)

| 房间 → 布局 | 文件 | 边长与地皮 | 对象特征 |
|---|---|---|---|
| SpiderfieldEasyA → SpiderBlockerEasy | [spider_blocker_easy](../../../../raw/current/scripts/map/static_layouts/spider_blocker_easy.lua#L5-L274) | 40→10，0、FOREST | 4 巢，有阶段 2、3，另有常青树 |
| SpiderfieldEasyB → SpiderBlockerEasyB | [spider_blocker_easy_b](../../../../raw/current/scripts/map/static_layouts/spider_blocker_easy_b.lua#L5-L348) | 40→10，0、FOREST | 8 巢，有阶段 1、2、3，另有常青树 |
| SpiderfieldA → SpiderBlocker | [spider_blocker](../../../../raw/current/scripts/map/static_layouts/spider_blocker.lua#L5-L437) | 40→10，0、IMPASSABLE、FOREST | 11 巢，阶段 3，19 棵常青树 |
| SpiderfieldB → SpiderBlockerB | [spider_blocker_b](../../../../raw/current/scripts/map/static_layouts/spider_blocker_b.lua#L5-L437) | 40→10，0、IMPASSABLE、FOREST | 11 巢，阶段 3，19 棵常青树 |
| SpiderfieldC → SpiderBlockerC | [spider_blocker_c](../../../../raw/current/scripts/map/static_layouts/spider_blocker_c.lua#L5-L418) | 40→10，0、FOREST | 10 巢，有阶段 2、3，另有常青树 |
| TallbirdfieldSmallA → TallbirdBlockerSmall | [tallbird_blocker_small](../../../../raw/current/scripts/map/static_layouts/tallbird_blocker_small.lua#L5-L184) | 24→6，IMPASSABLE、ROCKY | 4 个 `tallbirdnest`、两种岩石 |
| TallbirdfieldA → TallbirdBlocker | [tallbird_blocker](../../../../raw/current/scripts/map/static_layouts/tallbird_blocker.lua#L5-L233) | 40→10，0、IMPASSABLE、ROCKY | 7 巢、两种岩石 |
| TallbirdfieldB → TallbirdBlockerB | [tallbird_blocker_b](../../../../raw/current/scripts/map/static_layouts/tallbird_blocker_b.lua#L5-L233) | 40→10，0、IMPASSABLE、ROCKY | 7 巢、两种岩石 |
| TentaclelandSmallA → TentacleBlockerSmall | [tentacles_blocker_small](../../../../raw/current/scripts/map/static_layouts/tentacles_blocker_small.lua#L5-L205) | 24→6，0、MARSH | 6 根触手、沼泽灌木和树 |
| TentaclelandA → TentacleBlocker | [tentacles_blocker](../../../../raw/current/scripts/map/static_layouts/tentacles_blocker.lua#L5-L529) | 40→10，0、IMPASSABLE、MARSH | 31 根触手、沼泽灌木和树 |

### 保护资源与陷阱

以下前四项由 `protected_resources` 导出，均无显式场景。其余查 `traps`，按表中状态区分已导出与仅有数据的项。`Any` 可跨任务背景，地皮组匹配的是任务 `room_bg`。[守卫布局](../../../../raw/current/scripts/map/protected_resources.lua#L8-L28) [导出](../../../../raw/current/scripts/map/protected_resources.lua#L69-L98) [陷阱表](../../../../raw/current/scripts/map/traps.lua#L8-L48) [按名汇总](../../../../raw/current/scripts/map/traps.lua#L51-L60) [匹配](../../../../raw/current/scripts/worldgen_main.lua#L285-L315)

| 文件 | 查找键与抽取组 | 边长与地皮 | 核心对象与场景 |
|---|---|---|---|
| [spider_forest](../../../../raw/current/scripts/map/static_layouts/spider_forest.lua#L5-L798) | `spider_forest`，FOREST | 32→8，FOREST | 常青树和 12 个蜘蛛巢，巢属性可见 `data.sleeping` 或 `data.growable.stage` |
| [wasphive_grass_easy](../../../../raw/current/scripts/map/static_layouts/wasphive_grass_easy.lua#L5-L589) | `wasphive_grass_easy`，GRASS | 12→3，GRASS | 3 个 `wasphive`、46 个 `grass` |
| [tenticle_reeds](../../../../raw/current/scripts/map/static_layouts/tenticle_reeds.lua#L5-L69) [对象层](../../../../raw/current/scripts/map/static_layouts/tenticle_reeds.lua#L81-L1511) | `tenticle_reeds`，MARSH | 32→8，MARSH | 76 根触手和 55 个芦苇点，保留原拼写 `tenticle` |
| [tallbird_rocks](../../../../raw/current/scripts/map/static_layouts/tallbird_rocks.lua#L5-L730) | `tallbird_rocks`，ROCKY | 32→8，ROCKY | 17 个高脚鸟巢和 `rock1`、`rock2`、`rock_flintless` |
| [trap_firestaff](../../../../raw/current/scripts/map/static_layouts/trap_firestaff.lua#L5-L138) | `Fire Hounds`，Any | 32→8，0 | `firestaff` 带 `staff_hounds`，另有 5 个 `firehound` |
| [trap_icestaff](../../../../raw/current/scripts/map/static_layouts/trap_icestaff.lua#L5-L138) | `Ice Hounds`，Any | 32→8，0 | `icestaff` 带 `staff_hounds`，另有 5 个 `icehound` |
| [trap_spoilfood](../../../../raw/current/scripts/map/static_layouts/trap_spoilfood.lua#L5-L237) | `Rotted Base`，MARSH | 32→8，MARSH | 箱子带 `chest_foodspoil`，周围有池塘、猪头、腐烂食物和芦苇 |
| [trap_winter](../../../../raw/current/scripts/map/static_layouts/trap_winter.lua#L5-L215) | `Chilled Base` 注册已注释 | 32→8，0 | 箱子带 `chest_winter`，冰箱、温度计和常青树 |
| [trap_winter_deciduous](../../../../raw/current/scripts/map/static_layouts/trap_winter_deciduous.lua#L5-L204) | `Chilled Decid Base` 注册已注释 | 32→8，0 | 箱子带 `chest_winter`，冰箱、温度计和落叶树 |
| [trap_forceinsane](../../../../raw/current/scripts/map/static_layouts/trap_forceinsane.lua#L5-L259) | 未见有效布局注册 | 32→8，0、CARPET、CHECKER | 箱子带 `chest_insanity`，周围 16 朵 `flower_evil` |

## 典型接入

### 判断入口为什么没有出现

1. 从任务定义倒追任务集。`Lots-o-Spiders`、`Lots-o-Tallbirds` 和 `Tentacle-Blocked Spider Swamp` 分别取三类房间集合。`Lots-o-Tentacles` 直接指定 `TentaclelandA`。[巢穴集合](../../../../raw/current/scripts/map/blockersets.lua#L15-L21) [触手集合](../../../../raw/current/scripts/map/blockersets.lua#L31-L33) [任务引用](../../../../raw/current/scripts/map/tasks/forest.lua#L396-L439)
   同一集合也可能抽到表外房间。例如 [Tallbirdfield](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L81-L93) 在 `ROCKY` 上按计数和分布放置对象，[SpiderfieldEasy 与 Spiderfield](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L180-L212) 在 `FOREST` 上散布对象，[Tentacleland](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L259-L273) 在 `MARSH` 上散布对象。这些房间均未请求表中的静态布局。
2. 查看 `entrance_room_chance`。例如 `Easy Blocked Dig that rock` 设 0.5，随机值低于阈值才继续；表型入口再抽一个房间名，标为入口后压入房间列表。单独给同名普通任务加资源不会启用这个变体。[任务变体](../../../../raw/current/scripts/map/tasks/forest.lua#L130-L135) [抽选和标记](../../../../raw/current/scripts/map/storygen.lua#L1238-L1256)
3. 如果目标是沿途随机资源，按[[reference/mechanisms/worldgen/setpieces-skeletons#从候选到节点|候选筛选]]核对任务背景与可分配节点。这一路会排除入口，不能用它指定入口位置。[节点门禁](../../../../raw/current/scripts/map/storygen.lua#L228-L250)

### 判断法杖为何没有触发猎犬

场景挂在法杖上。`staff_hounds.OnLoad` 以法杖为中心搜索半径 20 的 `hound`，排除 `pet_hound`、`INLIMBO`，对有状态图的匹配者设置休眠并强制入睡。实际捕获的集合可能不同于表中五个对象。法杖收到 `onputininventory` 时处理持有者、请求降水、安排有效猎犬延迟苏醒并清场景。[就近捕获](../../../../raw/current/scripts/scenarios/staff_hounds.lua#L2-L14) [有效性与触发](../../../../raw/current/scripts/scenarios/staff_hounds.lua#L17-L45) [监听与移除](../../../../raw/current/scripts/scenarios/staff_hounds.lua#L48-L64)

## 常见陷阱与限制

- `chest_winter`、`chest_insanity` 和 `chest_foodspoil` 都能在 `OnLoad` 初始化陷阱，但只有表中有效候选能经本页所述抽取链送出。不要靠脚本文件是否存在判断布局可达性。[冬季](../../../../raw/current/scripts/scenarios/chest_winter.lua#L52-L53) [理智](../../../../raw/current/scripts/scenarios/chest_insanity.lua#L61-L62) [腐烂](../../../../raw/current/scripts/scenarios/chest_foodspoil.lua#L58-L59)

## 验证记录

- 源码审阅覆盖 2026-12-12 的 Steam buildid 26797476，核对布局数据、入口与候选分组、场景宿主和猎犬监听。
- 未挂载结论限于本版 Lua 的布局名、模块路径、`StaticLayout.Get` 动态路径、房间、任务集与生成器。未验证外部模组和最终通行性。
- 未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
