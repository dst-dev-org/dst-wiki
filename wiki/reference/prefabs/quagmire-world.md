---
title: "暴食世界与网络实体（quagmire、quagmire_network）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "暴食世界由世界数据的地点或现有存档选中。本文追踪厨房起始布局、主客端网络装配、配方表替换和事件包接线。"
aliases: ["quagmire", "quagmire_network", "暴食", "The Gorge", "暴食世界", "暴食独立地图", "暴食预设", "暴食网络实体", "Quagmire_Kitchen"]
tags: [prefab, worldgen, network, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire.lua", "prefabs/quagmire_network.lua", "prefabs/world.lua", "map/levels/quagmire.lua", "map/locations.lua", "map/startlocations.lua", "map/tasksets/quagmire.lua", "map/tasks/quagmire.lua", "map/layouts.lua", "map/forest_map.lua", "map/storygen.lua", "map/static_layouts/events/quagmire_kitchen.lua", "worldgen_main.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "components/quagmire_map.lua", "components/quagmire_music.lua", "components/quagmire_hangriness.lua", "components/quagmire_recipebook.lua", "components/quagmire_recipeprices.lua", "components/worldcharacterselectlobby.lua", "quagmire_recipebook.lua", "recipe.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食世界与网络实体（quagmire、quagmire_network）

## 快速判断

- `quagmire` 是独立世界实体，`quagmire_network` 挂在 `TheWorld.net`，承载大厅、饕餮饥饿度、音乐和菜谱数据。新图的世界 Prefab 取自地点，读档取 `savedata.map.prefab`。[世界选名](../../../raw/current/scripts/worldgen_main.lua#L386-L394) [读档生成](../../../raw/current/scripts/gamelogic.lua#L391-L398) [网络挂载](../../../raw/current/scripts/prefabs/quagmire_network.lua#L38-L62)
- 查建房入口及专服默认预设限制，见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。源码保留暴食预设、厨房布局和原版工厂，当前服务器能否建房、加载事件数据并进入对局须另验。
- 主模拟与非主模拟都会在共用初始化中清空本端全局配方表，再登记碾磨石配方和交易配方。查阶段与大厅起跑门禁见 [[reference/prefabs/quagmire-stages#大厅倒数与生成许可|暴食阶段]]，查配方中的钥匙和货币见 [[reference/prefabs/quagmire-portal-and-keys#三种钥匙的配方与目标|三种钥匙]]、[[reference/prefabs/quagmire-coins-and-safe#货币的配方消费者|货币配方]]。[两端调用](../../../raw/current/scripts/prefabs/world.lua#L551-L569) [共用回调](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L207) [配方表实现](../../../raw/current/scripts/recipe.lua#L223-L227)
- 主模拟专属世界回调交给暴食事件包。主模拟／非主模拟的分界与专服／有前端的分界各自独立。[共用工厂分界](../../../raw/current/scripts/prefabs/world.lua#L551-L572) [主端回调](../../../raw/current/scripts/prefabs/quagmire.lua#L260-L264)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `quagmire` | `prefabs/quagmire.lua` 用 `MakeWorld("quagmire", …)` 传入资源及依赖、`quagmire` 标签与前置、地形碰撞、共用和主端回调 | `MakeWorld` 在已有 `TheWorld` 时提前返回，正常路径设置本端 `TheWorld`。世界实体本身不联网。工厂还将实体名设为 `world` 供 post-init 使用，读入流程另写 `world.worldprefab` 为选中的实际注册名。[注册](../../../raw/current/scripts/prefabs/quagmire.lua#L264) [实际返回](../../../raw/current/scripts/prefabs/world.lua#L626) [世界占用与核心构造](../../../raw/current/scripts/prefabs/world.lua#L418-L460) [post-init 名](../../../raw/current/scripts/prefabs/world.lua#L551-L555) [实际世界名](../../../raw/current/scripts/gamelogic.lua#L391-L398) |
| `quagmire_network` | 创建前要求已有世界且 `TheWorld.net == nil`，登记后设不休眠、`persists = false`，添加 Network 和 `CLASSIFIED` | 加组件前调用 `SetPristine`。构造段在主端与非主端均安装同一组组件；组件内部再分端。移除时若世界仍在，断言它是当前 `TheWorld.net` 后清引用。[注册](../../../raw/current/scripts/prefabs/quagmire_network.lua#L67) [构造](../../../raw/current/scripts/prefabs/quagmire_network.lua#L38-L62) [移除](../../../raw/current/scripts/prefabs/quagmire_network.lua#L12-L17) |

`prefablist.lua` 分列两个加载文件。暴食是预设 `STRINGS.UI.CUSTOMIZATIONSCREEN.PRESETLEVELS.QUAGMIRE` 的简中名，网络实体沿用注册名。[加载表世界](../../../raw/current/scripts/prefablist.lua#L968) [加载表网络](../../../raw/current/scripts/prefablist.lua#L997) [预设键](../../../raw/current/scripts/map/levels/quagmire.lua#L23-L28) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L433565-L433567)

## 关联机制导航

### 地点、厨房布局与实体生成

1. 内置 `QUAGMIRE` 预设的 `location = "quagmire"`。新档把档位模式解析为 `level_type`，并把世界选项传为 `level_data`。生成器从后者的 `Level.location` 得到世界 Prefab，把它写进 `savedata.map.prefab`，再由 `PopulateWorld` 生成该世界。已存在的世界档走读档分支。独立客户端加载下载的地图也先加载后端资源，再初始化其本端世界。[预设](../../../raw/current/scripts/map/levels/quagmire.lua#L23-L28) [生成与读档分流](../../../raw/current/scripts/gamelogic.lua#L1092-L1113) [选地点](../../../raw/current/scripts/worldgen_main.lua#L386-L394) [写入世界名](../../../raw/current/scripts/worldgen_main.lua#L442-L443) [实际生成](../../../raw/current/scripts/gamelogic.lua#L391-L398) [客户端地图入口](../../../raw/current/scripts/mainfunctions.lua#L1506-L1510) [客户端装配次序](../../../raw/current/scripts/gamelogic.lua#L1035-L1044)
2. 暴食地点默认配 `quagmire_taskset`、`quagmire_startlocation`，要求 `quagmire_portal`。任务集的起始任务用 `Blank`，起始地点选 `Quagmire_Kitchen` 静态布局。森林生成器传入起始布局名，StoryGen 在起始节点登记一份。布局中有 [[reference/prefabs/quagmire-portal-and-keys|远古大门与铁门]]、[[reference/prefabs/quagmire-altar-and-buried-park|饕餮祭坛与摆件]]、[[reference/prefabs/quagmire-coins-and-safe|保险箱]]。生成器将远古大门纳入起点实体检查，主世界装配时由存档实体记录生成场地实体。[暴食地点](../../../raw/current/scripts/map/locations.lua#L60-L79) [任务集](../../../raw/current/scripts/map/tasksets/quagmire.lua#L2-L12) [任务房间](../../../raw/current/scripts/map/tasks/quagmire.lua#L3-L11) [起始地点](../../../raw/current/scripts/map/startlocations.lua#L140-L145) [起始参数](../../../raw/current/scripts/map/forest_map.lua#L412-L422) [一份布局](../../../raw/current/scripts/map/storygen.lua#L654-L656) [布局接线](../../../raw/current/scripts/map/layouts.lua#L992-L997) [大门、祭坛、保险箱记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L119-L170) [起点检查](../../../raw/current/scripts/map/forest_map.lua#L1017-L1026) [生成实体](../../../raw/current/scripts/gamelogic.lua#L613-L629)

### 世界逻辑与网络实体

| 类型／对象 | 调用与条件 | 证据 |
|---|---|---|
| Lua 地图扩展与碰撞 | `common_preinit` 加载 `components/quagmire_map` 扩展 Map。世界装配调用 `World:CreateTilePhysics()`，暴食以自定义回调替换 `MakeWorld` 的两组默认碰撞，只为 `LAND_OCEAN_LIMITS` 登记一组 `ImpassableTiles` 碰撞集合。 | [地图回调](../../../raw/current/scripts/prefabs/quagmire.lua#L135-L146) [Map 扩展](../../../raw/current/scripts/components/quagmire_map.lua#L4-L11) [世界分派](../../../raw/current/scripts/prefabs/world.lua#L368-L383) [调用](../../../raw/current/scripts/gamelogic.lua#L528) |
| 世界组件 | 两端共用 `ambientlighting`（固定 RGB 各为 `200/255`）并让全局菜谱书监听世界的发现与估价事件。有前端才添加 Wave、`ambientsound`、`colourcube`，并在本地玩家激活时报告一起游戏的好友。世界基础组件和主模拟的 `playerspawner`、`worldstaticlayouts` 等来自 `MakeWorld`。 | [暴食共用回调](../../../raw/current/scripts/prefabs/quagmire.lua#L148-L177) [菜谱书监听](../../../raw/current/scripts/quagmire_recipebook.lua#L233-L236) [世界基础组件](../../../raw/current/scripts/prefabs/world.lua#L529-L565) [主端挂载](../../../raw/current/scripts/prefabs/world.lua#L568-L605) |
| 全局配方 | 两个模拟端均在 `common_postinit` 调用 `RemoveAllRecipes()`，重置本端的 `AllRecipes`、有建造标签的配方表和序号。该回调随后登记碾磨石栏的面粉、盐、调料和各交易栏的配方，最后恢复 `mod_protect_Recipe` 的原值。 | [两端调用](../../../raw/current/scripts/prefabs/world.lua#L551-L569) [清表](../../../raw/current/scripts/recipe.lua#L223-L227) [替换入口](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L207) [碾磨石译名](../../../raw/current/scripts/languages/chinese_s.po#L350750-L350752) [恢复开关](../../../raw/current/scripts/prefabs/quagmire.lua#L250-L258) |
| 网络生成与恢复 | `PopulateWorld` 的主模拟分支按 `savedata.map.prefab.."_network"` 生成，再将存在的 `savedata.world_network.persistdata` 交给网络实体。网络 Prefab 的构造把实例登记到本端 `TheWorld.net`。 | [主端网络生成与恢复](../../../raw/current/scripts/gamelogic.lua#L583-L593) [网络实体装配](../../../raw/current/scripts/prefabs/quagmire_network.lua#L38-L62) |
| 网络组件 | `autosaver`、[[reference/components/quagmire_music#关键接口|quagmire_music]]、[[reference/components/quagmire_recipebook#关键接口|quagmire_recipebook]]、[[reference/components/quagmire_recipeprices#关键接口|quagmire_recipeprices]]、[[reference/components/quagmire_hangriness#关键流程|quagmire_hangriness]]、`worldcharacterselectlobby`。源码要求饥饿度组件先于大厅组件安装。 | [挂载顺序](../../../raw/current/scripts/prefabs/quagmire_network.lua#L52-L57) [音乐主端回调](../../../raw/current/scripts/components/quagmire_music.lua#L83-L92) [发现和估价主端监听](../../../raw/current/scripts/components/quagmire_recipebook.lua#L193-L198) [估价监听](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L183-L189) [饥饿端分界](../../../raw/current/scripts/components/quagmire_hangriness.lua#L148-L163) [大厅监听](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L275-L293) |
| 世界与网络初始化 | 通用 `DoInitGame` 在 `global_error_widget == nil` 的分支调用 `TheWorld:PostInit()`，独立客户端的 `LoadMapFile` 也经 `LOAD_FILE` 进入同一初始化流程。网络实体另以零延时安排 `DoPostInit`，在非主模拟且世界未停用时也调用 `TheWorld:PostInit()`。世界回调检查当前 `inst.net`，存在才先调用网络实体的 `PostInit`，后者做 `LongUpdate(0)`、刷新本地 dirty netvars 并遍历组件 `OnPostInit`。各端实际调用次数随装配时序，待运行核验。 | [客户端入口](../../../raw/current/scripts/mainfunctions.lua#L1506-L1510) [加载文件分流](../../../raw/current/scripts/gamelogic.lua#L1184-L1187) [加载文件入口](../../../raw/current/scripts/gamelogic.lua#L1035-L1044) [世界回调入口](../../../raw/current/scripts/gamelogic.lua#L951-L959) [世界回调](../../../raw/current/scripts/prefabs/world.lua#L335-L345) [网络初始化](../../../raw/current/scripts/prefabs/quagmire_network.lua#L1-L9) [零延时分支](../../../raw/current/scripts/prefabs/quagmire_network.lua#L19-L34) [任务登记](../../../raw/current/scripts/prefabs/quagmire_network.lua#L59-L62) |
| 恢复请求与移除 | 网络实体的 `DoPostInit` 在非主模拟且世界已停用时提前返回。执行到非专服分支时，尚无本地玩家则请求恢复，随后开启玩家历史监听。移除网络实体时若世界仍在则清 `TheWorld.net`。移除世界时清理小地图、镜头焦点与全局引用。 | [网络回调](../../../raw/current/scripts/prefabs/quagmire_network.lua#L12-L34) [世界移除](../../../raw/current/scripts/prefabs/world.lua#L357-L365) |

## 常见陷阱与限制

- 在一局已有世界时另生成 `quagmire`，会命中 `TheWorld` 占用保护。完整装配路径从正确的世界数据开始，并由加载流程创建相应网络实体。[世界保护](../../../raw/current/scripts/prefabs/world.lua#L418-L431) [网络生成](../../../raw/current/scripts/gamelogic.lua#L583-L589)
- `quagmire.master_postinit` 及多处暴食主端逻辑通过 `requireeventfile` 加载 `quagmire_event_server/` 下的模块。当前快照内可见这些接线，世界专属组件的后续装配及运行条件需对应事件包。阶段、献祭和结算分别见 [[reference/prefabs/quagmire-stages|阶段]]、[[reference/prefabs/quagmire-altar-and-buried-park|饕餮祭坛]]。[世界回调](../../../raw/current/scripts/prefabs/quagmire.lua#L260-L264) [事件包加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖两个注册、地点与起始布局、两端世界和网络装配、网络恢复、移除引用及配方表替换。事件包内装配、引擎资源可用性与专服建房保留为待核验项。
- 游戏未运行。新档生成、旧档恢复、有前端主机、独立客户端及专服组局没有本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
