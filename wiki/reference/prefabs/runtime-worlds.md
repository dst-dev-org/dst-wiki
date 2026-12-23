---
title: "运行时世界（world、forest、cave）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪地表和洞穴怎样按地图存档构造本地 TheWorld，再按端装配组件、接入网络实体并清理世界宿主。"
aliases: ["world", "forest", "cave", "世界", "地表世界", "洞穴世界", "TheWorld", "MakeWorld", "worldprefab"]
tags: [prefab, lifecycle, worldgen, post-init, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/world.lua", "prefabs/forest.lua", "prefabs/cave.lua", "gamelogic.lua", "worldgen_main.lua", "map/locations.lua", "map/forest_map.lua", "mainfunctions.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 运行时世界（world、forest、cave）

## 快速判断

- **职责与适用。** 这三个注册是内部世界实体。地表 `forest` 与洞穴 `cave` 共用 `MakeWorld`，各端的世界本体是本地实体 `TheWorld`，持有地图、世界状态和本端组件。[工厂与端标志](../../../raw/current/scripts/prefabs/world.lua#L418-L460) [公共装配](../../../raw/current/scripts/prefabs/world.lua#L529-L569)
- **优先使用。** 判断所在地表或洞穴时看构造传入的 `forest`／`cave` 标签，追查地图装入的工厂用 `worldprefab`。工厂把通用 Prefab 名设成 `world`，用于通用与具体世界的后置回调。[地表注册](../../../raw/current/scripts/prefabs/forest.lua#L748-L751) [洞穴注册](../../../raw/current/scripts/prefabs/cave.lua#L584-L587) [实际地图名](../../../raw/current/scripts/gamelogic.lua#L391-L398) [通用名](../../../raw/current/scripts/prefabs/world.lua#L551-L555) [回调分派](../../../raw/current/scripts/mainfunctions.lua#L387-L407)
- **重要副作用。** 世界工厂创建小地图和本地焦点，将摄像机目标设到焦点。加载流程还在主模拟接上 [[reference/prefabs/runtime-world-networks|本世界的联网实体]] 和 [[reference/prefabs/runtime-shard-network|分片网络实体]]。[小地图与焦点](../../../raw/current/scripts/prefabs/world.lua#L538-L549) [网络实体的创建顺序](../../../raw/current/scripts/gamelogic.lua#L579-L592)
- **修改边界。** 已有 `TheWorld` 时，共用工厂提前返回；运行中的 `TheWorld`、`TheWorld.net`、`TheWorld.shard` 各有构造入口。下面以原版存档和工厂为入口说明这些内部实体。[重复世界门禁](../../../raw/current/scripts/prefabs/world.lua#L418-L445) [加载入口](../../../raw/current/scripts/gamelogic.lua#L391-L398)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `world` | `MakeWorld("world", prefabs, assets)` 以传入名注册。 | 基础工厂没有地表或洞穴的专属回调与标签参数。其他 `MakeWorld` 注册把 `world` 列入依赖。[通用加载条目](../../../raw/current/scripts/prefablist.lua#L1492) [依赖表构造](../../../raw/current/scripts/prefabs/world.lua#L405-L416) [最终注册](../../../raw/current/scripts/prefabs/world.lua#L626-L629) |
| `forest` | 地表加载文件调用共用工厂，传入 `forest` 标签、公共与主模拟回调及地表地块碰撞回调。 | 地表公共段装配波浪与环境光，非专服再装客户端环境表现；主模拟段挂地表管理器。[地表加载条目](../../../raw/current/scripts/prefablist.lua#L462) [注册](../../../raw/current/scripts/prefabs/forest.lua#L748-L751) [公共段](../../../raw/current/scripts/prefabs/forest.lua#L614-L639) [主模拟段](../../../raw/current/scripts/prefabs/forest.lua#L642-L681) |
| `cave` | 洞穴加载文件调用共用工厂，传入 `cave` 标签、公共与主模拟回调及洞穴地块碰撞回调。 | 洞穴公共段设置地下淡出高度，非专服再装洞穴混响、调色和瀑布声控制；主模拟段挂洞穴管理器。[洞穴加载条目](../../../raw/current/scripts/prefablist.lua#L250) [注册](../../../raw/current/scripts/prefabs/cave.lua#L584-L587) [公共段](../../../raw/current/scripts/prefabs/cave.lua#L333-L353) [主模拟段](../../../raw/current/scripts/prefabs/cave.lua#L518-L579) |

按注册名精确核对 `world`、`forest`、`cave`、`forest_network`、`cave_network`、`shard_network` 的简中实体名键，仅 `STRINGS.NAMES.WORLD` 命中，译为「世界」。`SetPrefabName("world")` 在三个世界工厂的公共路径上运行，实体名初始化按该键取值，模拟侧工厂分派保留已设置的 `inst.prefab` 并另行分派具体注册名的回调。这里的「地表」「洞穴」是对原版地点的描述。[译文](../../../raw/current/scripts/languages/chinese_s.po#L355265-L355267) [实体命名](../../../raw/current/scripts/entityscript.lua#L840-L844) [公共路径](../../../raw/current/scripts/prefabs/world.lua#L551-L555) [工厂分派](../../../raw/current/scripts/mainfunctions.lua#L387-L407)

### 地点到世界实例

1. 世界生成读取 `level.location`，把地点名交给地图生成函数写入 `save.map.prefab`。原版的地点注册包括 `forest` 和 `cave`。新生成的世界和读档都交给 `DoInitGame`；其 `PopulateWorld` 用 `savedata.map.prefab` 选择工厂，再把同一个值存到 `world.worldprefab`。[地点注册](../../../raw/current/scripts/map/locations.lua#L2-L38) [地点入参](../../../raw/current/scripts/worldgen_main.lua#L389-L394) [调用地图生成](../../../raw/current/scripts/worldgen_main.lua#L421-L422) [编码地图名](../../../raw/current/scripts/map/forest_map.lua#L589-L596) [新世界和读档入口](../../../raw/current/scripts/gamelogic.lua#L1035-L1069) [分派与实例字段](../../../raw/current/scripts/gamelogic.lua#L391-L398)
2. `MakeWorld` 先保存 `TheWorld`、初始化空的 `net`／`shard`，再从 `TheNet:GetIsMasterSimulation()` 取 `ismastersim`；`ismastershard` 同时要求主模拟和 `not TheShard:IsSecondary()`。构造后续依次装核心能力、初始化地图定义、创建世界状态与本地辅助实体，运行变体的公共回调；仅主模拟运行主模拟回调。装配在读入存档地块和拓扑之前。[世界与引擎能力](../../../raw/current/scripts/prefabs/world.lua#L418-L460) [组件与回调](../../../raw/current/scripts/prefabs/world.lua#L529-L609) [地图装入](../../../raw/current/scripts/gamelogic.lua#L473-L488) [拓扑和存档数据](../../../raw/current/scripts/gamelogic.lua#L541-L545)
3. 加载期间在地图最终化前调用 `CreateTilePhysics`，交给变体回调或共用实现。主模拟在读回世界本体持久数据后按实际地图名创建网络实体，随后才加载通常的存档实体并进行引用后处理。因而构造回调中 `TheWorld` 已可用，网络实体、拓扑和读档对象各有稍晚的可用时点。[碰撞派发](../../../raw/current/scripts/prefabs/world.lua#L368-L384) [地图最终化](../../../raw/current/scripts/gamelogic.lua#L517-L529) [持久数据与网络装配](../../../raw/current/scripts/gamelogic.lua#L579-L592) [普通实体与后处理](../../../raw/current/scripts/gamelogic.lua#L613-L629)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 引擎组件 `Transform`、`Map`、`Pathfinder`、`GroundCreep`、`SoundEmitter` | 承载本地地图与场景能力。地图碰撞通过 `CreateTilePhysics` 分派。 | 公共构造。地表分别布置陆地边界和不可通行地块碰撞集，洞穴对不可通行地块设置 `LAND_OCEAN_LIMITS` 碰撞集。 | [引擎组件](../../../raw/current/scripts/prefabs/world.lua#L443-L460) [地表碰撞](../../../raw/current/scripts/prefabs/forest.lua#L599-L611) [洞穴碰撞](../../../raw/current/scripts/prefabs/cave.lua#L324-L330) |
| `worldsettings`、`worldstate`、`groundcreep`、`walkableplatformmanager`、`waterphysics` | 公共 Lua 装配。世界把 `worldstate.data` 保存为 `TheWorld.state`，加载流程在通常存档实体落地后更新平台管理器。 | 公共构造，保存的数据则由相应宿主读档。 | [[reference/components/worldstate|worldstate]] [基础组件及状态引用](../../../raw/current/scripts/prefabs/world.lua#L529-L536) [平台与水物理装配](../../../raw/current/scripts/prefabs/world.lua#L563-L566) [平台后更新](../../../raw/current/scripts/gamelogic.lua#L613-L629) |
| `oceancolor`、`nutrients_visual_manager`、`hudindicatablemanager` | 本地海色、养分表现和 HUD 指示管理。加载读取 `map.has_ocean` 后向已挂载的海色组件传入该值。 | 非专服公共构造。 | [装配门禁](../../../raw/current/scripts/prefabs/world.lua#L557-L561) [海色初始化](../../../raw/current/scripts/gamelogic.lua#L431-L435) |
| 主模拟公共组件 | `shardtransactionsteps`、`klaussackloot`、`undertile`、`worldsettingstimer`、`timer`、`farming_manager`、`dockmanager`、`vinebridgemanager`、`worldroutes`、`playerspawner`、`nightlightmanager`、`winonateleportpadmanager`、`corpsepersistmanager`、`stalkermanager`、`charlie_tracker`、`virtualroommanager`、`worldstaticlayouts`、`skeletonsweeper`、`uniqueprefabids`。 | 前置组件在专属主模拟回调之前安装，`uniqueprefabids` 在其后安装；世界的读档后处理通知 `worldstaticlayouts` 放置布局。 | [公共主模拟装配](../../../raw/current/scripts/prefabs/world.lua#L568-L609) [布局后处理](../../../raw/current/scripts/prefabs/world.lua#L399-L401) |
| 变体组件 | 地表与洞穴都挂 `ambientlighting`；非专服分别配置波浪环境和洞穴声光环境。主模拟挂各自的刷怪、生态、裂隙和地图管理组件，洞穴的 `hounded` 接洞穴蠕虫波配置。 | 详见分支清单。两种世界的 `worldoverseer` 都受 `METRICS_ENABLED` 门禁；地表两项冬季盛宴专属管理器另受活动开关约束。 | [地表公共段](../../../raw/current/scripts/prefabs/forest.lua#L614-L639) [地表主端](../../../raw/current/scripts/prefabs/forest.lua#L642-L682) [地表活动与管理器](../../../raw/current/scripts/prefabs/forest.lua#L684-L745) [洞穴公共段](../../../raw/current/scripts/prefabs/cave.lua#L333-L353) [洞穴主端](../../../raw/current/scripts/prefabs/cave.lua#L518-L579) |
| 关联实体 `minimap`、`focalpoint` | 工厂直接创建，分别保存到 `inst.minimap` 和 `TheFocalPoint`。摄像机以本地焦点为目标。 | 公共路径，世界移除回调显式移除两者。 | [[reference/prefabs/runtime-entity-proxy-and-focalpoint#本地玩家与相机焦点|本地玩家与相机焦点]] [创建与摄像机](../../../raw/current/scripts/prefabs/world.lua#L538-L549) [移除](../../../raw/current/scripts/prefabs/world.lua#L357-L365) |

### 初始化、状态与清理

- **初始化通知。** 加载在没有 `global_error_widget` 时先调用模组 `SimPostInit`，再进世界 `PostInit`。世界先调用已挂接的 `net:PostInit()`，随后执行自身 `LongUpdate(0)` 并分发组件 `OnPostInit`。主模拟还监听季节、周期及季内天数，初次立即向 `TheNet` 写服务器季节和列表数据，后续由任务合并推送。[加载门禁](../../../raw/current/scripts/gamelogic.lua#L951-L959) [世界 PostInit 与输出](../../../raw/current/scripts/prefabs/world.lua#L316-L354)
- **存档。** `worldprefab` 写回 `save.map.prefab`，世界本体持久数据写到 `save.map.persistdata`；世界网络和分片网络各有自己的存档位置。运行时 `inst.prefab == "world"` 仍可保留实际地图注册的读档选择。[保存世界身份与数据](../../../raw/current/scripts/mainfunctions.lua#L1147-L1162) [分开保存网络数据](../../../raw/current/scripts/mainfunctions.lua#L1170-L1194)
- **停用与销毁。** `DeactivateWorld` 标记世界停用，禁发 RPC、发出 `deactivateworld` 并暂停。真正的实体移除经通用移除流程处理回调和任务；世界自有移除回调依次移除小地图、断言并清空 `TheWorld`，再移除并清空 `TheFocalPoint`。两个网络实体各有独立的清理回调；Lua 可确认这些回调的行为，整场退出或换分片时的引擎移除顺序待核。[停用](../../../raw/current/scripts/gamelogic.lua#L690-L701) [通用移除](../../../raw/current/scripts/entityscript.lua#L1738-L1766) [回调与 retire](../../../raw/current/scripts/entityscript.lua#L1787-L1804) [世界回调](../../../raw/current/scripts/prefabs/world.lua#L357-L365)

## 常见陷阱与限制

- `ismastersim` 表示当前模拟有游戏逻辑权威，主、次分片的游戏服务器均可满足。需要主分片才执行的逻辑还要看 `ismastershard`。非专服门禁单独控制表现装配，房主进程可同时承担主模拟与表现。[权威标志](../../../raw/current/scripts/prefabs/world.lua#L426-L431) [非专服与主模拟分界](../../../raw/current/scripts/prefabs/world.lua#L557-L569)
- 共用基础注册 `world` 与地图实际选择的 `forest`／`cave` 在注册、依赖和后置回调中各有用途。按世界类型分支时，读取变体标签；按装入的具体游戏地图追踪时，读存档或加载后写入的 `worldprefab`。[依赖入口](../../../raw/current/scripts/prefabs/world.lua#L405-L416) [标签与通用名](../../../raw/current/scripts/prefabs/world.lua#L434-L441) [通用名初始化](../../../raw/current/scripts/prefabs/world.lua#L551-L555) [实际注册](../../../raw/current/scripts/gamelogic.lua#L391-L398)

## 验证记录

- 源码审阅。2026-11-29，Steam buildid 26797476。核对原版 `world`、`forest`、`cave` 的注册、地点入档、加载与后置回调、主客端装配、持久数据和 Lua 移除流程。变体管理器的内部玩法、客户端引擎侧进图触发和整场销毁顺序未展开。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
