---
title: "熔炉世界、网络实体与选角大厅"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "从熔炉世界和固定场地的生成入口追到世界网络装配、选角大厅和玩家出生许可。"
aliases: ["lavaarena", "lavaarena_network", "熔炉世界", "熔炉预设", "熔炉选角大厅", "LavaArenaLayout"]
tags: [prefab, worldgen, network, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena.lua", "prefabs/world.lua", "prefabs/lavaarena_network.lua", "entityscript.lua", "gamemodes.lua", "map/levels/lavaarena.lua", "map/locations.lua", "map/startlocations.lua", "map/forest_map.lua", "map/storygen.lua", "map/graphnode.lua", "map/layouts.lua", "map/static_layouts/events/lava_arena.lua", "gamelogic.lua", "mainfunctions.lua", "networking.lua", "components/playerspawner.lua", "prefabs/spawnpoint_multiplayer.lua", "components/autosaver.lua", "components/ambientlighting.lua", "components/ambientsound.lua", "components/colourcube.lua", "components/worldcharacterselectlobby.lua", "components/lavaarenamusic.lua", "screens/redux/lobbyscreen.lua", "widgets/waitingforplayers.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉世界、网络实体与选角大厅

## 快速判断

- 职责与适用。熔炉模式的世界实体 `lavaarena` 通过 `MakeWorld` 装配场地环境，`lavaarena_network` 挂在 `TheWorld.net` 上并装配选角大厅、回合状态和音乐。简中预设名与模式名均为「熔炉」。[世界工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [网络挂载](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L41-L55) [预设译名](../../../raw/current/scripts/languages/chinese_s.po#L433550-L433552) [模式译名](../../../raw/current/scripts/languages/chinese_s.po#L434960-L434962)
- 优先使用。找开房、模式选项与存档选世界的门禁，见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。查固定场地与等待玩家的时序，见下文。
- 重要副作用。大厅倒计时启动时禁止新玩家连接，并清空就绪表。公共出生校验等倒计时归零后才放行。[大厅启动](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L141-L161) [出生许可](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L337-L339) [网络校验](../../../raw/current/scripts/networking.lua#L185-L191)
- 修改边界。世界主模拟回调请求活动模块，公共 Lua 可追到调用，实际对局装配需同版活动实现。回合与结算的公共消费端见 [[reference/prefabs/lavaarena-wave-stages#回合同步与结果消费|熔炉波次与结果消费]]。[主模拟回调](../../../raw/current/scripts/prefabs/lavaarena.lua#L154-L155) [模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lavaarena` | `MakeWorld("lavaarena", ...)` 以传入名注册，设置世界标签并走 `common_preinit`、`common_postinit`，主模拟随后进入 `master_postinit`。 | 世界本体是本地实体，构造时设置 `TheWorld`。预初始化改写 `FALLOFF_IDS.FALLOFF` 对应项名称并设地图采样方法，抓取地块碰撞时由 `CreateTilePhysics` 转入熔炉专用回调，使用不可通行地块集合。[世界名与自定义回调](../../../raw/current/scripts/prefabs/lavaarena.lua#L154-L158) [预初始化与碰撞](../../../raw/current/scripts/prefabs/lavaarena.lua#L100-L116) [共享工厂](../../../raw/current/scripts/prefabs/world.lua#L418-L460) [碰撞派发](../../../raw/current/scripts/prefabs/world.lua#L368-L374) [主客分界](../../../raw/current/scripts/prefabs/world.lua#L551-L569) [主端回调](../../../raw/current/scripts/prefabs/world.lua#L604-L605) [实际注册](../../../raw/current/scripts/prefabs/world.lua#L626) |
| `lavaarena_network` | `fn` 要求世界已存在且 `TheWorld.net` 为空，设置 `TheWorld.net = inst`。实体联网、带 `CLASSIFIED`、不可休眠，且 `persists = false`。`SetPristine` 后两端均挂四个组件，无主模拟提前返回。 | `PopulateWorld` 先创建世界本体，主模拟再按 `savedata.map.prefab.."_network"` 创建网络实体。若有世界网络持久化数据，在实例化 `savedata.ents` 中的实体之前恢复。网络实体自身不作为普通持久化实体，世界保存时显式取其组件数据。移除时若世界仍存在，先断言引用匹配再清空。共享世界移除入口清理小地图、世界全局与焦点实体。[实际注册](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L65) [构造](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L38-L60) [世界本体生成](../../../raw/current/scripts/gamelogic.lua#L391) [主端网络生成与读档](../../../raw/current/scripts/gamelogic.lua#L583-L588) [存档实体实例化](../../../raw/current/scripts/gamelogic.lua#L615-L619) [写入世界网络数据](../../../raw/current/scripts/mainfunctions.lua#L1170-L1174) [网络移除](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L12-L16) [世界移除](../../../raw/current/scripts/prefabs/world.lua#L357-L365) |

## 关联机制导航

### 固定布局与出生坐标

1. 世界预设 `LAVAARENA` 使用 `location = "lavaarena"`。地点覆盖项指向 `lavaarena_taskset` 和同名 `start_location`，把 `lavaarena_portal` 列入必需 Prefab。起始地点用 `Blank` 作节点，`LavaArenaLayout` 作 `start_setpeice`，森林生成把二者传给故事生成；起始节点为该布局登记一份。[世界生成预设](../../../raw/current/scripts/map/levels/lavaarena.lua#L19-L24) [地点配置](../../../raw/current/scripts/map/locations.lua#L40-L57) [起始地点](../../../raw/current/scripts/map/startlocations.lua#L133-L137) [生成参数](../../../raw/current/scripts/map/forest_map.lua#L412-L418) [起始布局计数](../../../raw/current/scripts/map/storygen.lua#L653-L659)
2. 节点布置时按计数转换静态布局。 `LavaArenaLayout` 使用 `CENTER` 和 `disable_transform = true`，把 `spawnpoint_master` 和远古大门放在相同坐标。生成尾部校验将熔炉远古大门记录视为一种有效起点；实际公共出生坐标另走 `spawnpoint_master` 发出的 `ms_registerspawnpoint`，由 `playerspawner` 注册，在固定出生模式优先选主点。服务端新建玩家交 `SpawnAtNextLocation` 定位。[布局消费](../../../raw/current/scripts/map/graphnode.lua#L260-L268) [布局注册](../../../raw/current/scripts/map/layouts.lua#L979-L985) [场地坐标](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L239-L259) [生成校验](../../../raw/current/scripts/map/forest_map.lua#L1017-L1025) [固定出生配置](../../../raw/current/scripts/gamemodes.lua#L59-L67) [出生点 Prefab](../../../raw/current/scripts/prefabs/spawnpoint_multiplayer.lua#L9-L27) [主点登记](../../../raw/current/scripts/components/playerspawner.lua#L178-L188) [事件监听](../../../raw/current/scripts/components/playerspawner.lua#L214-L216) [固定点选择](../../../raw/current/scripts/components/playerspawner.lua#L44-L64) [新玩家落点](../../../raw/current/scripts/networking.lua#L269-L270)

布局对象分别见 [[reference/prefabs/lavaarena-arena-fixtures|熔炉远古大门与场地设施]]、[[reference/prefabs/lavaarena-wave-stages#熔炉传送门与场地数据|熔炉传送门与场地数据]]。

### 组件与主客端初始化

| 宿主 | 直接装配与消费端 | 证据 |
|---|---|---|
| 世界专用组件与引擎设施 | `ambientlighting` 接恒定环境光请求，`lavaarenamobtracker` 在公共回调安装。非专服另设岩浆波浪、`ambientsound` 的混响和地块声音覆盖，以及 `colourcube`。本地玩家激活时更新好友同玩状态。 | [熔炉公共回调](../../../raw/current/scripts/prefabs/lavaarena.lua#L119-L149) [环境光覆盖](../../../raw/current/scripts/components/ambientlighting.lua#L252-L257) [地块声覆盖](../../../raw/current/scripts/components/ambientsound.lua#L197-L198) [色彩覆盖](../../../raw/current/scripts/components/colourcube.lua#L412-L420) |
| 共用 `MakeWorld` | 公共 Lua 组件包括 `worldsettings`、`worldstate`、`groundcreep`、`walkableplatformmanager`、`waterphysics`，非专服另挂 `oceancolor`、`nutrients_visual_manager`、`hudindicatablemanager`。主模拟的共用装配包括 `playerspawner` 等；组件列表见工厂，再进入熔炉主端回调。 | [公共组件与客户端表现](../../../raw/current/scripts/prefabs/world.lua#L529-L569) [主端组件与回调](../../../raw/current/scripts/prefabs/world.lua#L574-L609) |
| 网络实体的 `autosaver` | 世界网络实体两端装配；公共组件的 `issavingdirty` 在有本地 HUD 时显示保存提示。主 shard 接世界保存请求与开关，实际写档交 `ShardGameIndex:SaveCurrent()`。 | [挂载](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L52-L55) [保存消费者](../../../raw/current/scripts/components/autosaver.lua#L85-L86) [HUD](../../../raw/current/scripts/components/autosaver.lua#L134-L147) [主 shard 接线](../../../raw/current/scripts/components/autosaver.lua#L187-L199) |
| 网络实体的 `worldcharacterselectlobby`、`lavaarenaeventstate` | 大厅同步就绪、倒计时与关服锁。回合数、胜负与任务 JSON 的公共消费者见 [[reference/prefabs/lavaarena-wave-stages#回合同步与结果消费|回合同步与结果消费]]。 | [挂载](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L53-L55) [大厅同步字段](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L31-L39) |
| 网络实体的 `lavaarenamusic` | 世界玩家激活后向焦点声音发射器接 `leveldirty`；按档位查战斗曲目，有匹配条目才播放。已激活玩家停用时关闭 `bgm`、清引用并注销监听。主模拟的档位接线交给活动模块。 | [曲目与同步字段](../../../raw/current/scripts/components/lavaarenamusic.lua#L11-L13) [档位字段](../../../raw/current/scripts/components/lavaarenamusic.lua#L30-L32) [播放与停用清理](../../../raw/current/scripts/components/lavaarenamusic.lua#L39-L67) [监听与主端回调](../../../raw/current/scripts/components/lavaarenamusic.lua#L75-L80) |

主模拟加载中先实例化世界与网络。通用 `DoInitGame` 在 `global_error_widget == nil` 时调用 `TheWorld:PostInit()`。网络实体另排零时静态任务，非主模拟在此补调世界 `PostInit`，但若世界已停用就立即退出整个任务，恢复请求和 `PlayerHistory` 监听都跳过。两条路径进入世界 `PostInit` 后均会调用已挂接的网络实体的同名函数，执行 `LongUpdate(0)`、刷新本地 dirty netvar 并通知网络组件的 `OnPostInit`。静态任务走到非专服分支时，`ThePlayer` 为空才发送恢复请求，随后启动 `PlayerHistory` 监听。[网络生成](../../../raw/current/scripts/gamelogic.lua#L583-L588) [加载门禁](../../../raw/current/scripts/gamelogic.lua#L951-L959) [世界 PostInit](../../../raw/current/scripts/prefabs/world.lua#L335-L345) [网络 PostInit](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L1-L8) [静态任务与恢复请求](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L19-L32) [调度](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L60)

### 选角大厅到玩家出生

1. `ResumeRequestLoadComplete(false)` 删除本地用户会话并打开 Redux 大厅。熔炉启用 `lobbywaitforallplayers`。大厅在关服锁未置位时加入熔炉活动册、选角、装扮和等待面板；关服锁置位时走关服提示。装扮面板向服务器发送所选角色与皮肤，网络端将请求转换为世界事件 `ms_requestedlobbycharacter`。组件检查大厅允许选角、请求数据及对应客户端后写入选择并取消该玩家的就绪。[进入大厅](../../../raw/current/scripts/mainfunctions.lua#L2079-L2087) [模式属性](../../../raw/current/scripts/gamemodes.lua#L95-L98) [大厅组装](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L479-L497) [选角请求](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L313-L318) [网络事件](../../../raw/current/scripts/networking.lua#L297-L298) [服务端接收](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L187-L200)
2. 等待面板运行 `playerreadytostart` 命令，服务端切换调用者的就绪槽。客户端加入或断开时清空整张就绪表。大厅允许选角且就绪数达到当前玩家客户端数时开始计时，非玩家的服务端记录在非客户端托管房间被过滤。倒计时以墙钟更新，常规分支初值 6 秒，`dev` 分支为 1 秒。等待界面显示值额外减 1，并截到不小于 0。[就绪控件](../../../raw/current/scripts/widgets/waitingforplayers.lua#L54-L62) [就绪命令](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L110-L124) [上下线清表](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L203-L208) [断线入口](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L224-L228) [客户端过滤](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L45-L55) [启动条件](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L164-L185) [计时初值](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L11-L14) [墙钟更新](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L345-L350) [显示换算](../../../raw/current/scripts/widgets/waitingforplayers.lua#L101-L110)
3. `spawncharacterdelaydirty` 转发世界事件 `lobbyplayerspawndelay`，Redux 大厅在 active 且时间为 0 时走 `StartGame`，经选角回调发出生请求。服务端校验在没有世界或网络实体，以及已安装大厅而 `CanPlayersSpawn()` 为假时踢出请求用户。墙钟归零后改由常规更新等待，直到有人已生成或已无玩家连接，才清 `IsMatchStarting`；倒计时启动时设置的新连入门禁不由该更新重新开启。[倒计时事件](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L258-L268) [大厅消费](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L515-L523) [选角回调](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L27-L35) [发送请求](../../../raw/current/scripts/mainfunctions.lua#L2073-L2076) [拒绝分支](../../../raw/current/scripts/networking.lua#L185-L191) [归零判定](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L337-L339) [开局标记清理](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L353-L368)

大厅公共接口与事件见 [[reference/components/worldcharacterselectlobby#关键接口|worldcharacterselectlobby]]。其存档字段 `match_started` 仅记录倒计时是否已归零；读到真值会恢复两个计时字段为 0，排任务再次禁止新连入。就绪表、进行中的倒计时和波次进度不在该组件的存档字段内。[存读档](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L375-L390)

## 常见陷阱与限制

- 场地布局、选角大厅、模式名只提供各自的入口。公共快照中按加载器实际请求核查，缺少 `lavaarena_event_server/prefabs/lavaarena.lua` 和 `lavaarena_event_server/components/lavaarenamusic.lua`。世界规则和音乐档位何时由服务器写入，需对应活动实现；普通建服和世界预设条件沿用 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[加载路径](../../../raw/current/scripts/entityscript.lua#L77-L86) [世界请求](../../../raw/current/scripts/prefabs/lavaarena.lua#L154-L155) [音乐请求](../../../raw/current/scripts/components/lavaarenamusic.lua#L79-L80)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖两项注册、布局与固定出生、主客端装配、选角倒计时、保存和移除入口。
- 活动包、引擎内部恢复会话和连接控制、资源打包与播放未核验。
- 未运行游戏。专服或客户端托管、独立客户端加入及完整开局均无本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
