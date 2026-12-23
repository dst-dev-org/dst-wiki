---
title: AddStartLocation 注册世界生成起点
created: "2026-12-03"
updated: "2026-12-20"
type: api
summary: 在 modworldgenmain.lua 注册并选择世界生成起点，为新世界的 START 节点指定房间和静态布局。
aliases: [AddStartLocation, 添加世界起点, 自定义出生点选项, start_location, start_setpeice, start_node]
tags: [modding, worldgen]
dst_build: "steam-buildid:27519578"
sources:
  - modutil.lua
  - mods.lua
  - worldgen_main.lua
  - map/startlocations.lua
  - map/customize.lua
  - map/forest_map.lua
  - map/storygen.lua
  - map/network.lua
  - map/graphnode.lua
  - map/object_layout.lua
  - map/layouts.lua
  - map/rooms/forest/terrain_forest.lua
  - widgets/redux/worldsettings/settingslist.lua
  - widgets/redux/worldsettings/worldsettingsmenu.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddStartLocation 注册世界生成起点

## 快速判断

- **优先使用**　在 `modworldgenmain.lua` 用 `AddStartLocation` 登记起点，在地表或洞穴的世界生成选项中选择它，或通过 [[reference/api/worldgen/add-level|世界预设]] 给 `overrides.start_location` 写入登记名。[公开包装器](../../../../raw/current/scripts/modutil.lua#L306-L309) [前端选项](../../../../raw/current/scripts/map/customize.lua#L394-L403) [生成读取](../../../../raw/current/scripts/map/forest_map.lua#L402-L423)
- **重要副作用**　起点为新世界生成图的 `START` 节点提供房间定义和静态布局。指定布局会替换该起点房间的 `countstaticlayouts`，并删除 `countprefabs.spawnpoint` 这个键。原版地表默认起点使用 `Clearing`，它的 `countprefabs.spawnpoint_multiplayer` 会保留。[起点节点](../../../../raw/current/scripts/map/storygen.lua#L942-L976) [布局替换](../../../../raw/current/scripts/map/storygen.lua#L653-L662) [原版地表起点](../../../../raw/current/scripts/map/startlocations.lua#L94-L99) [Clearing 的计数项](../../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L309-L316)
- **修改边界**　前端列选项时按 `data.location` 筛选。实际生成按 `overrides.start_location` 查名，读取返回的定义副本。前端与生成的加载边界见 [[reference/api/worldgen/add-room#关键流程|世界生成 API 的加载路径]]，拆文件可用 [[reference/api/loading/modimport|modimport]]。[选项筛选与按名读取](../../../../raw/current/scripts/map/startlocations.lua#L9-L40) [生成消费](../../../../raw/current/scripts/map/forest_map.lua#L412-L423)

## 关键接口

| 接口或字段 | 用法与生效条件 |
|---|---|
| `AddStartLocation(name, data)` | 模组环境函数，无返回值。用唯一字符串名登记。查重覆盖模组及原版，两者按 Lua 表键精确匹配。重名调用 `moderror` 并拒绝写入。成功时按模组名存入原表，随后尝试刷新当前建房界面的世界页。[包装器](../../../../raw/current/scripts/modutil.lua#L306-L309) [查名](../../../../raw/current/scripts/map/startlocations.lua#L33-L40) [刷新与登记](../../../../raw/current/scripts/map/startlocations.lua#L54-L88) [报错分支](../../../../raw/current/scripts/modutil.lua#L105-L117) |
| `data.name`、`data.location` | 分别用于界面显示和筛选，例如「林中出生点」和 `"forest"`。`location` 是世界位置键，选项值仍是第一个参数的登记名。该位置筛选发生在选项列表，生成器按所存名字查找起点时不重新核对位置。[列表项构造](../../../../raw/current/scripts/map/startlocations.lua#L9-L40) [生成按名读取](../../../../raw/current/scripts/map/forest_map.lua#L412-L423) |
| `data.start_node` | 用一个已登记的房间名或非空房间名数组。生成时从数组随机取一项，并用 [[reference/api/worldgen/add-room|房间定义]] 构造起点房间。自建起点房间时提供 `contents` 表，空表 `{}` 也可。配置了 `start_setpeice` 时，布局注入需要这张表。未给出 `start_node` 时仍会读旧字段 `existing_start_node`。两者都缺失时建立原生草地起点房间。[读取与旧字段回退](../../../../raw/current/scripts/map/forest_map.lua#L416-L422) [命名房间与草地分支](../../../../raw/current/scripts/map/storygen.lua#L942-L965) [布局注入](../../../../raw/current/scripts/map/storygen.lua#L653-L658) |
| `data.start_setpeice` | 保留这个字段拼写。使用已登记的静态布局名或非空布局名数组，Lua 从该数组另取一项。布局名会写入起点节点的静态布局计数表，由后续布局生成消费。原生示例使用 `DefaultStart` 和 `CaveStart`。[原版实例](../../../../raw/current/scripts/map/startlocations.lua#L94-L119) [读取](../../../../raw/current/scripts/map/forest_map.lua#L416-L418) [写入计数表](../../../../raw/current/scripts/map/storygen.lua#L653-L662) [布局消费](../../../../raw/current/scripts/map/graphnode.lua#L251-L270) [原版静态布局](../../../../raw/current/scripts/map/layouts.lua#L381-L395) |

## 关键流程

1. **前端选取。** `start_location` 是原版地表和洞穴世界生成选项，简中标签为「出生点」。配置导出器把本页世界的 `location` 传给 `GetGenStartLocations`。列表按位置收集原版和模组定义，为空时用原版 `default` 作为显示选项。界面修改落入设置项，收集生成选项时取得最终值。[选项定义](../../../../raw/current/scripts/map/customize.lua#L394-L403) [简中标签](../../../../raw/current/scripts/languages/chinese_s.po#L433855-L433857) [传位置取选项](../../../../raw/current/scripts/map/customize.lua#L819-L827) [导出筛选](../../../../raw/current/scripts/map/customize.lua#L911-L926) [按位置列起点](../../../../raw/current/scripts/map/startlocations.lua#L9-L31) [界面取值](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L301-L310) [记录修改](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L510-L516) [汇总选项](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L315-L327)
2. **取定义再建起点。** `forest_map.Generate` 复制关卡覆盖项，缺失 `start_location` 时用 `"default"`，再把房间和布局传给 `Story`。生成主区域后，若配置了 [[reference/api/worldgen/add-task-set#关键接口|任务集的 valid_start_tasks]]，它从这个非空任务名数组随机取一个名字。空表会调用 `math.random(0)`。省略该字段或抽中的任务在图里找不到时，使用主区域起始任务。若抽中的任务已在图中，它会在该任务内抽取入口。没有合格入口时，`GetRandomNodeForEntrance` 在回退检查之前触发断言。合格节点须未标记 `entrance = true`，且入口权重缺省或为正。[参数读取](../../../../raw/current/scripts/map/forest_map.lua#L402-L423) [主区域调用](../../../../raw/current/scripts/map/storygen.lua#L849-L852) [任务选取与回退](../../../../raw/current/scripts/map/storygen.lua#L916-L940) [入口资格与断言](../../../../raw/current/scripts/map/network.lua#L567-L576)

   接着创建独立的 `START` 节点，按房间名取定义副本并走房间回调，再处理起点布局并把节点接到选中的入口。指定房间名控制起点房间模板，任务和连接由关卡及生成图决定。[创建房间及连边](../../../../raw/current/scripts/map/storygen.lua#L942-L976) [取房间](../../../../raw/current/scripts/map/storygen.lua#L98-L116)
3. **从节点数据到布局。** 有 `start_setpeice` 时，Lua 在起点房间记录该布局一次，并替换原有布局计数表。生成图之后仍须通过地图提交。地图提交后，生成图逐节点调用 `ConvertGround`，再由节点调用 `obj_layout.Convert`，由 Lua 转换实体清单并调用保留和放置逻辑。起点房间日志出现在这些步骤之前。[布局注入](../../../../raw/current/scripts/map/storygen.lua#L653-L662) [起点日志与节点连接](../../../../raw/current/scripts/map/storygen.lua#L942-L976) [生成图和原生布点入口](../../../../raw/current/scripts/map/forest_map.lua#L503-L509) [地图提交](../../../../raw/current/scripts/map/forest_map.lua#L530-L537) [地形转换入口](../../../../raw/current/scripts/map/forest_map.lua#L850-L854) [遍历节点](../../../../raw/current/scripts/map/network.lua#L681-L685) [节点布局消费](../../../../raw/current/scripts/map/graphnode.lua#L247-L270) [布局转换](../../../../raw/current/scripts/map/object_layout.lua#L509-L514)

## 典型接入

### 给地表增加一个可选的密林出生点

在仅启用该测试模组的新地表世界中使用。按 [[cookbook/mod-starter#最小-demo|模组起步文件]] 准备 `modinfo.lua`，以下是模组根目录的完整 `modworldgenmain.lua`。前端和实际生成均启用该模组。示例复用原版 `DeepForest` 房间和 `DefaultStart` 静态布局，无需另加资源。使用原版生存预设，在地表世界生成选项的「出生点」中选「密林出生点测试」，再创建世界。[密林房间定义](../../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L123-L138) [原生起点布局](../../../../raw/current/scripts/map/layouts.lua#L381-L390) [前端位置筛选](../../../../raw/current/scripts/map/startlocations.lua#L9-L22) [生成时加载模组](../../../../raw/current/scripts/worldgen_main.lua#L136-L148)

```lua
local start_id = modname .. "_DeepForestStart"

AddStartLocation(start_id, {
    name = "密林出生点测试",
    location = "forest",
    start_node = "DeepForest",
    start_setpeice = "DefaultStart",
})
```

- **预期**　前端地表出生点列表出现示例名。选中后，生成日志应打印 `Has start node` 和 `DeepForest`。这条日志确认选中了房间名，打印发生在查房间、注入布局和创建节点之前。生成若因地图提交失败而重试，日志可能重复。布局替换会以 `DefaultStart` 覆盖 `DeepForest` 原来的 `LivingTree` 布局计数，作用范围是这次取出的起点房间副本。[列表构造](../../../../raw/current/scripts/map/startlocations.lua#L16-L22) [房间日志与节点](../../../../raw/current/scripts/map/storygen.lua#L942-L976) [取房间副本与布局替换](../../../../raw/current/scripts/map/storygen.lua#L107-L116) [替换规则](../../../../raw/current/scripts/map/storygen.lua#L653-L662) [原布局](../../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L123-L131) [生成重试](../../../../raw/current/scripts/worldgen_main.lua#L418-L435)
- **对照与撤销**　保持该模组启用，在同一地表预设保留默认出生点另建世界，预期对应日志为 `Has start node` 和 `Clearing`。将示例的 `location` 改为 `"cave"` 后重新加载模组，地表列表会缺少该示例项，排查时先对照当前位置和登记值。撤销时移除登记，并在新测试世界使用原版出生点。[原版地表默认值](../../../../raw/current/scripts/map/startlocations.lua#L94-L99) [位置筛选](../../../../raw/current/scripts/map/startlocations.lua#L9-L22) [日志位置](../../../../raw/current/scripts/map/storygen.lua#L942-L949)

## 常见陷阱与限制

- **登记名与数据字段写错。** 缺省起点键才会补成 `"default"`。有值但找不到定义时，生成器随后访问空的 `start_loc`，会报 Lua 错误。把 `start_setpeice` 写成 `start_setpiece` 时，正确字段仍为空，起点布局注入步骤会跳过，房间选取仍可继续。[默认及读字段](../../../../raw/current/scripts/map/forest_map.lua#L412-L423) [有布局才注入](../../../../raw/current/scripts/map/storygen.lua#L653-L662)
- **自建起点房间。** `START` 直接把房间副本的 `contents` 用作 `terrain_contents`。补空表发生在任务的入口房间和房间配方取用路径。若配置了 `start_setpeice` 而起点房间副本缺少 `contents`，布局注入会索引 `nil` 并中止生成。地图重试处理的是生成函数正常返回 `nil` 的情况。自建陆地起点的地块 ID 和实际落点限制见 [[reference/api/worldgen/add-room#常见陷阱与限制|房间地块与落点排查]]。[起点房间取内容](../../../../raw/current/scripts/map/storygen.lua#L942-L947) [布局注入](../../../../raw/current/scripts/map/storygen.lua#L653-L658) [任务入口房间补表](../../../../raw/current/scripts/map/storygen.lua#L1245-L1254) [任务房间配方补表](../../../../raw/current/scripts/map/storygen.lua#L1269-L1278) [地图重试](../../../../raw/current/scripts/worldgen_main.lua#L418-L435)
- **新增起点与房间修改。** 本版模组 API 的注入段提供 `AddStartLocation`，未提供 `AddStartLocationPreInit`。要介入按名取用的房间副本，用 [[reference/api/worldgen/add-task#关键接口|AddRoomPreInit]]，其作用范围还包括生成中别处同名房间的取用。房间回调在地图尝试内执行，抛错时会记录 `error calling` 和堆栈，并中止生成。见 [[reference/api/worldgen/add-task#关键流程|PreInit 的错误处理]]。若只需要新增一组出生点，使用独立登记名和需要的房间模板。[公开注入段](../../../../raw/current/scripts/modutil.lua#L237-L309) [房间回调与取用](../../../../raw/current/scripts/map/storygen.lua#L98-L116) [起点取房间](../../../../raw/current/scripts/map/storygen.lua#L942-L947) [回调错误与日志](../../../../raw/current/scripts/mods.lua#L153-L166) [生成端抛错](../../../../raw/current/scripts/mods.lua#L590-L598) [生成图入口](../../../../raw/current/scripts/map/forest_map.lua#L503-L509)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖模组注入、按位置列选项、生成中的定义读取、房间及布局消费、缺失内容表和房间回调异常，以及示例日志及对照分支。以 `AddStartLocationPreInit`、`StartLocationPreInit` 检索同版 scripts 下 Lua 文件，均无命中。
- 未覆盖原生布局布点结果、玩家运行时落点和种子差异。
- 未运行游戏。前端条目和起点日志为按本版 Lua 源码推导的预期。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/api/worldgen/index|世界生成 API]]。
