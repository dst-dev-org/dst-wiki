---
title: 地皮表现、世界生成替换与平台加载补丁
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分生成时的噪声地皮与资源替换、运行时的边缘和蛛网图层，追查平台命令补丁与火焰等级表的实际入口。
aliases: [地皮边缘, 蛛网图层, 噪声地皮, PrefabSwaps, prefabswaps_start, dlcsupport_worldgen, platformpostload, FireLevel]
tags: [mechanism, worldgen, data, fx, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - dlcsupport_worldgen.lua
  - falloffdefs.lua
  - firelevel.lua
  - groundcreepdefs.lua
  - noisetilefunctions.lua
  - platformpostload.lua
  - prefabswaps.lua
  - main.lua
  - constants.lua
  - screens/worldgenscreen.lua
  - dlcsupport.lua
  - worldgen_main.lua
  - map/forest_map.lua
  - map/network.lua
  - map/static_layout.lua
  - map/graphnode.lua
  - util/weighted_list.lua
  - tilegroups.lua
  - tilemanager.lua
  - worldtiledefs.lua
  - modutil.lua
  - prefabs/world.lua
  - prefabs/forest.lua
  - prefabs/cave.lua
  - gamelogic.lua
  - usercommands.lua
  - builtinusercommands.lua
  - components/worldvoter.lua
  - prefabs/fire.lua
  - components/firefx.lua
reliability: verified
validation: source-reviewed
status: active
---

# 地皮表现、世界生成替换与平台加载补丁

## 快速判断

- **职责与适用**　生成器用噪声选实际地皮，世界实例按地皮组和贴图建表现层。若地皮类型正确但边缘异常，先查渲染层及相邻地皮条件。[生成回调](../../../../raw/current/scripts/map/forest_map.lua#L374-L394) [渲染层](../../../../raw/current/scripts/prefabs/world.lua#L500-L525)
- **优先使用**　布局里明明有对象、生成时却少了一类，先查 `PrefabSwaps` 选中了哪些资源组，再查布局按什么名字过滤。自定义房间的注册另见 [[reference/api/worldgen/add-room|AddRoom]]。[资源选择](../../../../raw/current/scripts/worldgen_main.lua#L391-L394) [布局过滤](../../../../raw/current/scripts/map/static_layout.lua#L75-L81)
- **重要副作用**　原版生成入口在重试循环前选一次资源组。即使同一轮中重新生成地图，也不会由这段循环重新抽组。[选组](../../../../raw/current/scripts/worldgen_main.lua#L394) [重试](../../../../raw/current/scripts/worldgen_main.lua#L418-L435)
- **修改边界**　`platformpostload` 接在内置用户命令加载之后。查地图填充后的替换应看 `GlobalPostPopulate`，查 WIN32_RAIL 投票差异才看平台补丁。[命令加载](../../../../raw/current/scripts/gamelogic.lua#L15-L16) [补丁入口](../../../../raw/current/scripts/gamelogic.lua#L1310) [地图处理](../../../../raw/current/scripts/map/network.lua#L770-L776)

## 关键流程

### 服务器传入哪些生成参数

`WorldGenScreen` 的服务器分支检查档案和关卡数据，遍历 `DLC_LIST`，用索引 `i` 对应的 `IsDLCEnabled(i)` 填入 `world_gen_data.DLCEnabled`，随生成参数一起编码并交给 `TheSim:GenerateNewWorld`。运行时这个查询转调引擎。[参数打包](../../../../raw/current/scripts/screens/worldgenscreen.lua#L95-L114) [列表](../../../../raw/current/scripts/dlcsupport.lua#L7-L10) [运行时查询](../../../../raw/current/scripts/dlcsupport.lua#L137-L138)

`worldgen_main` 载入的 `dlcsupport_worldgen` 改用局部表。模块初始化时解码 `GEN_PARAMETERS`，`SetDLCEnabled` 保存传入表，空参数用空表，`IsDLCEnabled(index)` 查不到时返回假。`LoadParametersAndGenerate` 再从解码结果设置一次，随后才调用 `GenerateNew`。按本版全部 Lua 的 `IsDLCEnabled`、`DLCEnabled` 直连用法，生成模块中可见读取并打印 `REIGN_OF_GIANTS` 状态。未据此确认具体地皮或资源组受该值控制。[载入](../../../../raw/current/scripts/worldgen_main.lua#L121) [表与查询](../../../../raw/current/scripts/dlcsupport_worldgen.lua#L3-L24) [生成入口](../../../../raw/current/scripts/worldgen_main.lua#L521-L532)

### 资源组在什么时候决定

`AddPrefabSwap` 按类别收集方案，首个方案强制作主项，新增主项会清除同类已有主项标志。模块初次加载时先将非主项内的名字列为停用。真正选择时深拷贝基础组，标记选中方案，再按所有未激活方案里的名字重建停用表。[登记](../../../../raw/current/scripts/prefabswaps.lua#L12-L24) [初始停用](../../../../raw/current/scripts/prefabswaps.lua#L143-L159) [复制](../../../../raw/current/scripts/prefabswaps.lua#L168-L169) [重建](../../../../raw/current/scripts/prefabswaps.lua#L223-L236)

| 类别 | 主项 | 备选及限制 |
|---|---|---|
| `grass` | `grass` | `grassgekko`，排除 `cave`。[草](../../../../raw/current/scripts/prefabswaps.lua#L33-L46) |
| `twigs` | `sapling` | `twiggytree` 与 `ground_twigs` 属同一组。[树枝](../../../../raw/current/scripts/prefabswaps.lua#L50-L62) |
| `berries` | `berrybush` | `berrybush_juicy`。[浆果](../../../../raw/current/scripts/prefabswaps.lua#L66-L78) |

当前三类主项与备选的权重均为 3 与 1。主项始终具有候选资格，其他方案受排除和必需地点限制。地点取 `level.location`，在选任务和布局之前传入。[地点与任务顺序](../../../../raw/current/scripts/worldgen_main.lua#L386-L406) [候选资格](../../../../raw/current/scripts/prefabswaps.lua#L162-L165)

- `SelectPrefabSwaps` 的第三参数非空时优先按类别匹配有效方案的 `name`，未命中则回退主项。`GenerateNew` 正常调用只传地点和 `level.overrides`。紧随其后的强制多汁浆果示例在块注释内。[覆盖分支](../../../../raw/current/scripts/prefabswaps.lua#L171-L190) [实际调用](../../../../raw/current/scripts/worldgen_main.lua#L394-L402)
- 未传覆盖表时，`prefabswaps_start` 为 `classic` 就选主项，为 `highly random` 就在合格方案里按随机下标抽取。其余情况把合格项和各自权重交给 `WeightedList`。因此权重 3 与 1 描述的是默认分支的方案抽取，无法推算地图上两类植株的数量比。[选择分支](../../../../raw/current/scripts/prefabswaps.lua#L190-L219) [权重登记](../../../../raw/current/scripts/util/weighted_list.lua#L27-L31) [取项](../../../../raw/current/scripts/util/weighted_list.lua#L41-L49)
- `GenerateNew` 以 `forest_map.Generate` 的返回值判断是否重试，连续得到空值时第 5 次放弃。每次调用均重新向 `WorldSim` 提交噪声解析与地面校验函数。[重试条件](../../../../raw/current/scripts/worldgen_main.lua#L418-L435) [回调注册](../../../../raw/current/scripts/map/forest_map.lua#L391-L394)

### 为什么同一个真实预制物会有多个临时名字

| 时机 | 数据处理 | 追查入口 |
|---|---|---|
| 读静态布局 | `FG_OBJECTS` 对象层先按原始类型过滤，再把 `perma_grass`、`perma_sapling`、`ground_twigs` 分别还原成 `grass`、`sapling`、`twigs`。因此停用 `grass` 不会自动滤掉 `perma_grass`。 | [别名](../../../../raw/current/scripts/prefabswaps.lua#L87-L100) [先后次序](../../../../raw/current/scripts/map/static_layout.lua#L75-L81)。布局选取见 [[reference/mechanisms/worldgen/layouts-encounters|资源守卫与地表聚落]]，坐标转换见 [[reference/mechanisms/worldgen/maze-cells|洞穴迷宫]]。 |
| 房间分布生成 | 在有 `distributepercent` 和 `distributeprefabs` 的分支，分布表先经过停用过滤与代理还原，再参与随机布点。对平铺权重表，重命名用赋值写回同名键，不能当作权重相加。 | [入口](../../../../raw/current/scripts/map/graphnode.lua#L449-L459) [两轮处理](../../../../raw/current/scripts/map/graphnode.lua#L82-L103) [写回](../../../../raw/current/scripts/map/graphnode.lua#L68-L76) |
| 填充后合并 | `GlobalPostPopulate` 处理虫洞标记后，先将定制代理如 `lunar_island_rock1` 下的记录追加给 `rock1` 并删代理键，再处理随机代理。 | [定制映射](../../../../raw/current/scripts/prefabswaps.lua#L107-L119) [顺序](../../../../raw/current/scripts/map/network.lua#L770-L776) [合并](../../../../raw/current/scripts/map/network.lua#L936-L951) |
| 填充后随机替换 | `worldgen_chesspieces` 下每条记录单独抽 `knight`、`bishop` 或 `rook`，随后移除代理键。外层还会按 `GetVisualTileAtPosition` 的结果检查，若判为不可通行则移除记录。 | [抽取表](../../../../raw/current/scripts/prefabswaps.lua#L126-L139) [逐条转移](../../../../raw/current/scripts/map/network.lua#L956-L966) [后续检查](../../../../raw/current/scripts/map/forest_map.lua#L899-L909) |

## 关键接口

### 噪声如何变成地皮

`GetTileForNoiseTile(tile, noise)` 在返回表中按地皮 ID 选函数，找不到才用 `default`，它和 `GROUND_NOISE` 指向同一函数。`ValidateGroundTile` 是独立回调，噪声地皮返回 `DIRT`，其余非陆地返回 `ROCKY`，其余保留原值。不能把这两套回退混为一条固定的执行顺序。[函数表](../../../../raw/current/scripts/noisetilefunctions.lua#L115-L126) [两套回调](../../../../raw/current/scripts/map/forest_map.lua#L372-L394)

| 输入地皮 | 查询数值边界时的例子 |
|---|---|
| `VENT_NOISE`、`DIRT_NOISE` | 前者小于 0.35 返回 `CAVE`，否则 `VENT`。后者小于 0.4 返回 `DIRT`，否则 `DESERT_DIRT`。[通风口](../../../../raw/current/scripts/noisetilefunctions.lua#L1-L6) [泥地](../../../../raw/current/scripts/noisetilefunctions.lua#L27-L32) |
| `ABYSS_NOISE`、`CAVE_NOISE` | 前者只在 [0.75, 0.85) 返回 `CAVE`。后者在 [0.25, 0.4) 返回 `CAVE`、[0.4, 0.7) 返回 `UNDERROCK`。各自的其他值都返回 `IMPASSABLE`。[洞穴分段](../../../../raw/current/scripts/noisetilefunctions.lua#L35-L54) |
| `FUNGUSMOON_NOISE`、`FUNGUS_NOISE` | 前者在 `FUNGUS` 和 `FUNGUSMOON` 间交替，后者还会返回 `MUD`、`DIRT`、`UNDERROCK` 或 `IMPASSABLE`，不能共用阈值表。[月亮蘑菇](../../../../raw/current/scripts/noisetilefunctions.lua#L9-L24) [蘑菇](../../../../raw/current/scripts/noisetilefunctions.lua#L57-L72) |
| `METEORCOAST_NOISE`、`METEORMINE_NOISE` | 前者在 [0.55, 0.75) 返回 `METEOR`，后者在 [0.4, 0.6) 和不小于 0.8 时返回 `METEOR`。[两套陨石地皮](../../../../raw/current/scripts/noisetilefunctions.lua#L75-L94) |
| `GROUND_NOISE`、`default` | 例如 [0.25, 0.26) 返回 `ROAD`，达到 0.75 返回 `MARSH`。区间宽度不代表地图面积比例。[通用分段](../../../../raw/current/scripts/noisetilefunctions.lua#L97-L112) |

### 地皮边缘和蛛网图层怎样装入世界

运行时先加载 `tiledefs` 和 `tilegroups`，随后加载 `falloffdefs`、`groundcreepdefs`。两者通过 `tilemanager` 将配置分别追加到 `worldtiledefs` 的 `falloff`、`creep` 表。两张表的 ID 空间分开，`FALLOFF` 和 `WEBCREEP` 各自都是 1。[顺序](../../../../raw/current/scripts/main.lua#L220-L223) [ID](../../../../raw/current/scripts/constants.lua#L778-L786) [容器](../../../../raw/current/scripts/worldtiledefs.lua#L210-L215) [管理器](../../../../raw/current/scripts/tilemanager.lua#L1-L3)

| 边缘配置 | 本格组及期望值 | 邻格组及期望值 |
|---|---|---|
| [FALLOFF](../../../../raw/current/scripts/falloffdefs.lua#L5-L13) | `LandTilesWithDefaultFalloff` 真 | 同组假 |
| [DOCK_FALLOFF](../../../../raw/current/scripts/falloffdefs.lua#L17-L25) | `DockTiles` 真 | `TransparentOceanTiles` 真 |
| [OCEANICE_FALLOFF](../../../../raw/current/scripts/falloffdefs.lua#L29-L37) | `OceanIceTiles` 真 | `TransparentOceanTiles` 真 |
| [INVISIBLE](../../../../raw/current/scripts/falloffdefs.lua#L41-L49) | `LandTilesInvisible` 真 | `LandTilesWithDefaultFalloff` 真 |

- `MONKEY_DOCK` 被排除在默认边缘组之外，另归码头组。世界初始化时还将标记为不可见的地皮加入不可见组并从默认边缘组排除。`Map:AddFalloffTexture` 接收渲染层句柄和表中两组条件。[分组](../../../../raw/current/scripts/tilegroups.lua#L132-L141) [不可见地皮](../../../../raw/current/scripts/prefabs/world.lua#L469-L472) [提交](../../../../raw/current/scripts/prefabs/world.lua#L511-L525)
- `TileManager.AddFalloffTexture` 检查保护标志，定义文件登记前关闭、完成后恢复。模组环境的 `AddFalloffTexture` 包装也负责切换保护。校验需要名字与噪声纹理。未设置全局 `lfs` 时还检查两组及各自非空的期望值，假值也是合法配置。[保护开关](../../../../raw/current/scripts/falloffdefs.lua#L3) [恢复](../../../../raw/current/scripts/falloffdefs.lua#L53) [包装](../../../../raw/current/scripts/modutil.lua#L406-L410) [校验与插入](../../../../raw/current/scripts/tilemanager.lua#L232-L255)
- `AddGroundCreep` 取得 `WEBCREEP` 的 `web` 与 `web_noise`，补全贴图和图集，追加素材。`MakeWorld` 逐层调用 `GroundCreep:AddRenderLayer`。这条注册路径负责图层，本身没有设置某个蛛巢的覆盖半径。[定义](../../../../raw/current/scripts/groundcreepdefs.lua#L3-L7) [路径与素材](../../../../raw/current/scripts/tilemanager.lua#L23-L50) [登记](../../../../raw/current/scripts/tilemanager.lua#L269-L284) [世界素材](../../../../raw/current/scripts/prefabs/world.lua#L64-L65) [图层](../../../../raw/current/scripts/prefabs/world.lua#L500-L508)
- 地表和洞穴都使用 `MakeWorld`。上述两种图层在非专服组件条件和非主模拟提前返回之前装配。这里能确认各端会走到的 Lua 注册路径，不判断专服实际绘图。[地表](../../../../raw/current/scripts/prefabs/forest.lua#L748) [洞穴](../../../../raw/current/scripts/prefabs/cave.lua#L584) [构造](../../../../raw/current/scripts/prefabs/world.lua#L405) [执行域](../../../../raw/current/scripts/prefabs/world.lua#L557-L569)

## 常见陷阱与限制

### WIN32_RAIL 的踢出投票为什么满足比例仍不通过

`platformpostload` 在该平台取得 `kick` 命令并替换 `voteresultfn`，同时注入命令显示名、参数名和别名，移除 `bug` 命令。函数通过哈希查命令，查找时模组表优先。下述条件以未被模组覆盖的内置命令为准。[平台分支](../../../../raw/current/scripts/platformpostload.lua#L4-L27) [表情命令](../../../../raw/current/scripts/platformpostload.lua#L30-L44) [查找](../../../../raw/current/scripts/usercommands.lua#L113-L131) [注入与移除](../../../../raw/current/scripts/usercommands.lua#L543-L570)

默认选项顺序为赞成、反对。主分片收票，未超时且仍有人待投时继续等。进入 `FinishVote` 时，命令必须存在。若 `params.user` 是非空字符串，还要能解析出用户名或取得备用用户名。内置 `kick` 允许有未投票者，平台结果函数要求赞成票至少为反对票的两倍，返回选项 1 和赞成票数。随后仍须满足 `voteminpasscount = 3`。因此两赞成一反对能通过比例检查，但达不到最低票数。投票通过后执行回调，`params.user` 不为 `nil` 时才调用 `TheNet:Kick`。[选项顺序](../../../../raw/current/scripts/components/worldvoter.lua#L30) [读取选项](../../../../raw/current/scripts/components/worldvoter.lua#L117-L118) [主分片收票与结算](../../../../raw/current/scripts/components/worldvoter.lua#L363-L418) [比值](../../../../raw/current/scripts/platformpostload.lua#L5-L14) [内置配置](../../../../raw/current/scripts/builtinusercommands.lua#L139-L153) [判定与执行](../../../../raw/current/scripts/usercommands.lua#L440-L474)

### 改 FireLevel 为什么未必改变火焰表现

`FireLevel` 类构造器只保存燃料阈值、燃烧速率、亮度、颜色、热量和蔓延等传入字段。全体 Lua 不区分大小写检索 `firelevel`，除类定义外命中的是各文件局部的复数表名等，未见直接载入该模块或实例化该类的调用。[类定义](../../../../raw/current/scripts/firelevel.lua#L2-L21)

例如 `fire` 构造器在非主模拟提前返回后才给 `firefx.levels` 赋局部表。`FireFX:SetLevel` 切档时从该表读取动画和灯光配置，半径还可由 `radius_levels` 覆盖。具体接入见 [[reference/components/firefx|火焰表现组件]]。[注册](../../../../raw/current/scripts/prefabs/fire.lua#L75) [本地表](../../../../raw/current/scripts/prefabs/fire.lua#L18-L25) [赋值](../../../../raw/current/scripts/prefabs/fire.lua#L47-L54) [半径优先级](../../../../raw/current/scripts/components/firefx.lua#L65-L66) [切档](../../../../raw/current/scripts/components/firefx.lua#L88-L115)

## 验证记录

- 源码审阅　2026-12-12，Steam buildid 26797476。核对生成参数、噪声分段、资源组选择与落点后处理、世界图层、平台命令和火焰表。
- 未覆盖　原生地形采样分布、最终生成数量与画面、动态加载和模组改写后的命令结算。
- 游戏运行　未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

声音文件预读时的 DLC 安装检查见 [[reference/mechanisms/core/audio-mixing|声音预加载与混音切换]]。返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
