---
title: "地表与洞穴世界网络（forest_network、cave_network）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位 TheWorld.net 怎样接入地表或洞穴，为当前世界同步时钟、季节、会话和环境状态，以及客户端何时开始读取。"
aliases: ["forest_network", "cave_network", "世界网络实体", "地表世界网络", "洞穴世界网络", "TheWorld.net", "MakeWorldNetwork", "AddShardClient", "世界状态同步"]
tags: [prefab, network, network-sync, lifecycle, post-init, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/forest_network.lua", "prefabs/cave_network.lua", "prefabs/world_network.lua", "prefabs/world.lua", "prefabs/forest.lua", "prefabs/cave.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "components/shardstate.lua", "shardnetworking.lua", "networking.lua", "playerhistory.lua", "components/clock.lua", "components/seasons.lua", "components/worldstate.lua", "components/autosaver.lua", "components/worldtemperature.lua", "components/weather.lua", "components/caveweather.lua", "components/lunarhailbirdsoundmanager.lua", "components/birdspawner.lua", "components/fumarolelocaltemperature.lua", "components/temperatureoverrider.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 地表与洞穴世界网络（forest_network、cave_network）

## 快速判断

- **职责与适用。** 两个内部注册经 `MakeWorldNetwork` 构造，挂到 [[reference/prefabs/runtime-worlds|本地世界本体]]的 `TheWorld.net`，并以各自实体的 GUID 承载当前世界的网络数据。主模拟与联机客户端装配同一工厂的共用组件，具体写入与读取门禁由组件各自实现。[宿主与公共工厂](../../../raw/current/scripts/prefabs/world_network.lua#L38-L65) [时钟字段和门禁](../../../raw/current/scripts/components/clock.lua#L70-L95) [时钟事件分派](../../../raw/current/scripts/components/clock.lua#L286-L309)
- **优先使用。** 读取日常状态看 [[reference/components/worldstate|worldstate]]；追数据来源时看网络实体上的 `clock`、`seasons` 和对应变体组件。主分片和次分片之间的交换入口见 [[reference/prefabs/runtime-shard-network|分片网络实体]]。[网络组件](../../../raw/current/scripts/prefabs/world_network.lua#L52-L65) [本地状态表](../../../raw/current/scripts/prefabs/world.lua#L529-L533)
- **重要副作用。** 网络实体挂接到世界后安排零延迟静态任务。非主模拟由此进入世界 `PostInit`；非专服路径会启动玩家历史监听，本地玩家尚未存在时还会发送恢复会话请求。[调度](../../../raw/current/scripts/prefabs/world_network.lua#L67-L72) [实际门禁](../../../raw/current/scripts/prefabs/world_network.lua#L19-L34)
- **修改边界。** 工厂要求既有 `TheWorld` 且 `TheWorld.net` 为空。Lua 显式调用 `AddShardClient` 和 `AddNetwork`，宿主靠世界字段登记，构造段没有设置玩家专属网络目标。客户端接收实体的具体引擎回调与底层路由待核。[宿主与网络装配](../../../raw/current/scripts/prefabs/world_network.lua#L38-L54)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `forest_network` | 由 `prefabs/forest_network.lua` 调用 `MakeWorldNetwork`，公共组件装配完成后执行地表回调。 | 挂 `weather`、`moonstorms`、`sharkboimanagerhelper`、`wagpunk_floor_helper`、`lunarhailbirdsoundmanager`。雷与闪电的 Prefab 列表是依赖声明。[地表依赖与变体](../../../raw/current/scripts/prefabs/forest_network.lua#L8-L24) [地表世界依赖](../../../raw/current/scripts/prefabs/forest.lua#L224) |
| `cave_network` | 由 `prefabs/cave_network.lua` 调用同一工厂，传入洞穴回调。 | 挂 `caveweather`、`quaker`、`nightmareclock`、`fumarolelocaltemperature`，并将洞穴温度修正交给公共 `worldtemperature`。[洞穴变体](../../../raw/current/scripts/prefabs/cave_network.lua#L8-L17) [洞穴世界依赖](../../../raw/current/scripts/prefabs/cave.lua#L1-L8) |

两个加载名都列在 Prefab 加载表中。共用文件按调用方传入的名称返回 `Prefab(name, ...)`，文件末尾导出工厂函数。表中的中文是职责描述，精确核对当前简中 `STRINGS.NAMES` 与 `SKIN_NAMES` 键，两个注册名均无对应条目，名称核验口径见 [[reference/prefabs/runtime-worlds#注册与构造|运行时世界注册]]。[洞穴加载](../../../raw/current/scripts/prefablist.lua#L255-L259) [地表加载](../../../raw/current/scripts/prefablist.lua#L461-L464) [工厂返回](../../../raw/current/scripts/prefabs/world_network.lua#L72-L78) [相关实体名键](../../../raw/current/scripts/languages/chinese_s.po#L355265-L355267)

### 创建、读档与双端后置初始化

1. `PopulateWorld` 主模拟分支按 `savedata.map.prefab .. "_network"` 创建地表或洞穴网络实体，接着建分片网络实体。两个构造完成后，分别向已有存档数据的实例调用 `SetPersistData`。世界网络保存时取 `TheWorld.net` 的数据写 `world_network.persistdata`。两个变体都设置 `persists = false`，走这条世界存档专门路径。[建网与读档](../../../raw/current/scripts/gamelogic.lua#L579-L592) [保存入口](../../../raw/current/scripts/mainfunctions.lua#L1170-L1180) [构造字段](../../../raw/current/scripts/prefabs/world_network.lua#L42-L50)
2. 构造先登记 `TheWorld.net`，调用 `AddShardClient`、`AddNetwork` 并加 `CLASSIFIED` 标签。先装 `shardstate` 再标记 `SetPristine`，然后装其他公共组件并执行变体回调。主模拟的世界加载路径调用世界 `PostInit`，后者先调 `net:PostInit()`。网络实体执行 `LongUpdate(0)`、刷新本地 dirty netvar，再分发组件 `OnPostInit`。[构造顺序](../../../raw/current/scripts/prefabs/world_network.lua#L38-L68) [加载后置调用](../../../raw/current/scripts/gamelogic.lua#L951-L959) [世界分派](../../../raw/current/scripts/prefabs/world.lua#L335-L346) [网络后置函数](../../../raw/current/scripts/prefabs/world_network.lua#L1-L10)
3. 实体自己的零延迟静态任务在非主模拟补调世界 `PostInit`。若该客户端世界已停用，任务立即退出，连恢复请求和玩家历史监听也一起跳过。其他情况下，非专服路径仅在 `ThePlayer == nil` 时发送恢复请求，随后调用 `PlayerHistory:StartListening()`，由它给世界登记定时任务。[静态任务条件](../../../raw/current/scripts/prefabs/world_network.lua#L19-L34) [调度](../../../raw/current/scripts/prefabs/world_network.lua#L67-L72) [历史任务](../../../raw/current/scripts/playerhistory.lua#L14-L18)

## 关联机制导航

| 类型／对象 | 写入、读取和适用条件 | Wiki／源码入口及证据 |
|---|---|---|
| `shardstate` | 构造用 `TheWorld.meta.session_identifier` 初始化网络字段。主模拟监听 `ms_newmastersessionid` 写更新值。非主模拟读 `mastersessioniddirty`，更新客户端缓存会话 ID，并发起本地玩家会话序列化；实际序列化仍要求有效玩家与非空用户 ID。 | [事件入口](../../../raw/current/scripts/shardnetworking.lua#L151-L155) [写入与 dirty 消费](../../../raw/current/scripts/components/shardstate.lua#L15-L54) [序列化门禁](../../../raw/current/scripts/networking.lua#L301-L319) |
| `clock` | 主模拟接世界所在分片的时钟事件，常规更新由主分片推进到下一相位。客户端在本段内本地计时，跨时段等同步；主模拟所在次分片读取 `secondary_clockupdate` 后把数据写到自身世界网络字段。各端的时钟事件供本地 `worldstate` 消费，洞穴相位写进 `cavephase` 等洞穴字段。 | [主模拟与次分片接线](../../../raw/current/scripts/components/clock.lua#L259-L309) [时段与相位分支](../../../raw/current/scripts/components/clock.lua#L322-L378) [事件输出](../../../raw/current/scripts/components/clock.lua#L381-L398) [本地状态消费](../../../raw/current/scripts/components/worldstate.lua#L59-L80) [监听分派](../../../raw/current/scripts/components/worldstate.lua#L213-L215) |
| `seasons` | 主模拟处理世界发来的季节变更，次分片主模拟还读 `secondary_seasonsupdate` 写回本世界的网络字段。各端在季节字段变更后发 `seasontick`，世界状态取季节与剩余天数。 | [次分片写入](../../../raw/current/scripts/components/seasons.lua#L424-L433) [主模拟监听](../../../raw/current/scripts/components/seasons.lua#L466-L478) [本地季节事件](../../../raw/current/scripts/components/seasons.lua#L241-L253) [状态消费](../../../raw/current/scripts/components/worldstate.lua#L116-L125) [季节监听](../../../raw/current/scripts/components/worldstate.lua#L245-L246) |
| `autosaver`、`worldreset`、`worldvoter` | 公共装配保留保存、重置、投票三个入口。以保存为例，主分片接收世界保存事件，次分片主模拟可转发保存请求并消费跨分片快照更新；收到保存提示时有本地玩家和 HUD 才显示提示。 | [三个组件的宿主](../../../raw/current/scripts/prefabs/world_network.lua#L56-L61) [保存表现与请求转发](../../../raw/current/scripts/components/autosaver.lua#L134-L155) [主次分片监听](../../../raw/current/scripts/components/autosaver.lua#L187-L210) |
| `worldtemperature`、`fumarolelocaltemperature` | 洞穴工厂写入公共温度组件的温度倍率和基准。位置温度查询先取有效局部覆盖，随后尝试洞穴喷气孔组件，再回退到世界状态温度。 | [洞穴传参](../../../raw/current/scripts/prefabs/cave_network.lua#L8-L15) [温度修正入口](../../../raw/current/scripts/components/worldtemperature.lua#L194-L198) [喷气孔的查询实现](../../../raw/current/scripts/components/fumarolelocaltemperature.lua#L140-L163) [实际查询次序](../../../raw/current/scripts/components/temperatureoverrider.lua#L18-L36) |
| 地表 `lunarhailbirdsoundmanager` | 地表世界的 `birdspawner` 把档位交给网络组件写入字段；联机客户端读 dirty 事件后驱动本地焦点上的声音，非专服主模拟在设置时直接驱动声音。 | [地表主模拟组件](../../../raw/current/scripts/prefabs/forest.lua#L642-L649) [档位写入调用](../../../raw/current/scripts/components/birdspawner.lua#L97-L101) [读取与声音](../../../raw/current/scripts/components/lunarhailbirdsoundmanager.lua#L37-L73) |

## 常见陷阱与限制

- 构造时 `TheWorld.net` 已赋值，通用 `PostInit` 与客户端会话恢复仍有各自的门禁。次分片服务器也是其本地世界的主模拟，世界网络实体的跨分片输入由 `TheWorld.shard` 所在同步链送达。[构造与静态任务](../../../raw/current/scripts/prefabs/world_network.lua#L19-L54) [世界端标志](../../../raw/current/scripts/prefabs/world.lua#L426-L431) [接收后的时钟写入](../../../raw/current/scripts/components/clock.lua#L259-L270)
- 移除网络实体经通用移除流程，注销监听、取消待执行任务并调用组件清理。两个天气组件在非专服上各自移除已创建的天气 FX。实体自有移除回调在世界尚存在时断言它仍是 `TheWorld.net`，然后清空该字段；世界退场的引擎移除顺序待核。[通用移除](../../../raw/current/scripts/entityscript.lua#L1738-L1766) [地表 FX 门禁](../../../raw/current/scripts/components/weather.lua#L211-L216) [地表 FX 清理](../../../raw/current/scripts/components/weather.lua#L853-L867) [洞穴 FX 门禁](../../../raw/current/scripts/components/caveweather.lua#L153-L155) [洞穴 FX 清理](../../../raw/current/scripts/components/caveweather.lua#L578-L585) [网络实体清理](../../../raw/current/scripts/prefabs/world_network.lua#L12-L17)

## 验证记录

- 源码审阅。2026-11-29，Steam buildid 26797476。核对两个包装注册、共同工厂、主模拟及非主模拟的 Lua 初始化、会话与时钟／季节读写、存读档入口和移除。变体组件的完整天气、震动、梦魇及其他玩法未展开。客户端引擎侧的实例到达时点、底层路由和整场销毁顺序待核。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
