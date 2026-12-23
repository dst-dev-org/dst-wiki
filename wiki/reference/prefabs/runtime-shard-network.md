---
title: "分片网络实体（shard_network）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位服务端 TheWorld.shard 的创建、主次分片间的状态交换，以及次分片怎样把时钟、季节和保存信号交给本世界组件。"
aliases: ["shard_network", "分片网络实体", "TheWorld.shard", "AddShardNetwork", "主次分片", "跨分片同步", "分片时钟同步"]
tags: [prefab, network, network-sync, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/shard_network.lua", "prefabs/world.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "shardnetworking.lua", "components/shard_clock.lua", "components/clock.lua", "components/shard_seasons.lua", "components/seasons.lua", "components/shard_autosaver.lua", "components/autosaver.lua", "components/shard_players.lua", "components/worldreset.lua", "components/shard_daywalkerspawner.lua", "components/daywalkerspawner.lua", "components/forestdaywalkerspawner.lua", "components/shard_mermkingwatcher.lua", "components/mermkingmanager.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 分片网络实体（shard_network）

## 快速判断

- **职责与适用。** `shard_network` 是挂到 `TheWorld.shard` 的内部实体，世界加载在主模拟上创建它。主分片和次分片服务器都各有本地实例；联机客户端走 [[reference/prefabs/runtime-world-networks|TheWorld.net 的世界网络]] 读取本世界同步状态。[加载门禁](../../../raw/current/scripts/gamelogic.lua#L579-L592) [宿主断言与网络能力](../../../raw/current/scripts/prefabs/shard_network.lua#L19-L30) [两种服务端标志](../../../raw/current/scripts/prefabs/world.lua#L426-L431)
- **优先使用。** 查跨分片时间或季节对齐时，从当前世界的 `clock`／`seasons` 追到主分片上的 `shard_clock`／`shard_seasons` 写入，再核对次分片上的 dirty 回调与本地消费端。[主分片时钟入口](../../../raw/current/scripts/components/clock.lua#L424-L439) [跨分片时钟读写](../../../raw/current/scripts/components/shard_clock.lua#L42-L111) [跨分片季节读写](../../../raw/current/scripts/components/shard_seasons.lua#L41-L105)
- **重要副作用。** 构造后安排零延迟模拟任务，执行 `LongUpdate(0)`、刷新本地 dirty netvar，再运行组件的 `OnPostInit`。存档以独立字段保存该实例提供的持久数据，读档重建实例后再恢复数据。[任务与后置函数](../../../raw/current/scripts/prefabs/shard_network.lua#L1-L10) [任务调度](../../../raw/current/scripts/prefabs/shard_network.lua#L44-L48) [存档](../../../raw/current/scripts/mainfunctions.lua#L1183-L1194) [读回](../../../raw/current/scripts/gamelogic.lua#L583-L592)
- **修改边界。** `AddShardNetwork` 用于这个服务器侧实体，Lua 组件按主分片身份分别接线。引擎如何配对分片实体和传输这些字段待核。[分片身份](../../../raw/current/scripts/prefabs/world.lua#L426-L431) [网络能力](../../../raw/current/scripts/prefabs/shard_network.lua#L19-L32) [主次分片时钟监听](../../../raw/current/scripts/components/shard_clock.lua#L105-L111)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `shard_network` | 由同名加载文件直接返回 `Prefab("shard_network", fn)`。`fn` 要求 `TheWorld` 已存在、`TheWorld.shard` 为空且当前为主模拟。 | 赋值 `TheWorld.shard` 后禁用休眠和一般实体保存，调用 `AddShardNetwork`、加 `CLASSIFIED` 标签并标记 `SetPristine`，然后装载分片组件。[加载条目](../../../raw/current/scripts/prefablist.lua#L1139-L1143) [工厂与注册](../../../raw/current/scripts/prefabs/shard_network.lua#L19-L51) |

「分片网络实体」为职责描述。按当前简中 `STRINGS.NAMES.SHARD_NETWORK` 与 `SKIN_NAMES.shard_network` 精确核对，无对应条目。相关运行时世界使用的中文名键见 [[reference/prefabs/runtime-worlds#注册与构造|运行时世界注册]]。[世界名键](../../../raw/current/scripts/languages/chinese_s.po#L355265-L355267)

### 创建顺序与持久数据

1. 加载先创建本地 [[reference/prefabs/runtime-worlds|世界本体]] 并读回其持久数据。主模拟随后创建对应地图的世界网络实体，再建 `shard_network`，其后才按存档分别恢复两个网络实体的数据。创建门禁检查主模拟，主分片身份留给各组件处理。[世界身份](../../../raw/current/scripts/gamelogic.lua#L391-L398) [主次分片标志](../../../raw/current/scripts/prefabs/world.lua#L426-L431) [三个实体的加载顺序](../../../raw/current/scripts/gamelogic.lua#L579-L592)
2. `shard_network` 自己排模拟任务运行 `PostInit`。世界本体的 `PostInit` 会调用 `net:PostInit()`，而分片实体的 `LongUpdate(0)` 和 dirty 刷新由自己的任务触发。[分片任务](../../../raw/current/scripts/prefabs/shard_network.lua#L1-L10) [调度](../../../raw/current/scripts/prefabs/shard_network.lua#L44-L48) [世界后置初始化](../../../raw/current/scripts/prefabs/world.lua#L335-L346)
3. 通常的实体存档要求 `persists` 为真。世界保存函数另外读取 `TheWorld.shard`，实例存在且有持久数据时写 `shard_network.persistdata`。以日行者地点为例，`shard_daywalkerspawner` 在主分片提供 `OnSave`／`OnLoad`，由实例的持久数据流程调度。[一般存档门禁](../../../raw/current/scripts/mainfunctions.lua#L1114-L1123) [分片数据存档](../../../raw/current/scripts/mainfunctions.lua#L1183-L1194) [组件保存调度](../../../raw/current/scripts/entityscript.lua#L1936-L1955) [组件恢复调度](../../../raw/current/scripts/entityscript.lua#L2000-L2021) [地点持久数据](../../../raw/current/scripts/components/shard_daywalkerspawner.lua#L42-L77)

## 关联机制导航

| 类型／对象 | 写入、读取和适用条件 | Wiki／源码入口及证据 |
|---|---|---|
| `shard_clock` | 主分片的世界 `clock` 发 `master_clockupdate`，本地分片组件接事件写字段。有其他同步字段变化时把相位剩余时间一并写入网络值，否则该值走 `set_local`。次分片读 `clockdirty` 并发 `secondary_clockupdate`，当地世界网络的 `clock` 写入本地世界网络字段。 | [主分片发布](../../../raw/current/scripts/components/clock.lua#L424-L439) [分片写入与读取](../../../raw/current/scripts/components/shard_clock.lua#L42-L111) [次分片消费](../../../raw/current/scripts/components/clock.lua#L259-L270) [次分片接线](../../../raw/current/scripts/components/clock.lua#L294-L309) |
| `shard_seasons` | 主分片上的世界 `seasons` 在季节或季长 dirty 回调时发 `master_seasonsupdate`，分片组件写季节与长度字段。次分片读取 `seasonsdirty`，以 `secondary_seasonsupdate` 把数据交本地世界网络的 `seasons`。 | [主分片发布](../../../raw/current/scripts/components/seasons.lua#L221-L265) [分片写入与读取](../../../raw/current/scripts/components/shard_seasons.lua#L41-L105) [次分片消费](../../../raw/current/scripts/components/seasons.lua#L424-L433) [次分片接线](../../../raw/current/scripts/components/seasons.lua#L466-L478) |
| `shard_autosaver` | 主分片的 `autosaver` 在保存路径发当前快照编号，`shard_autosaver` 写入该值。次分片以 `secondary_autosaverupdate` 把值交本地世界网络的保存组件，由后者按快照编号和加载状态决定保存、回滚等路径。 | [主分片发布](../../../raw/current/scripts/components/autosaver.lua#L103-L112) [分片组件](../../../raw/current/scripts/components/shard_autosaver.lua#L20-L48) [次分片处理](../../../raw/current/scripts/components/autosaver.lua#L162-L180) [次分片接线](../../../raw/current/scripts/components/autosaver.lua#L199-L210) |
| `shard_players`、`shard_worldreset`、`shard_worldvoter`、`shard_sinkholes` | 各组件挂分片实体。人数例子中，主分片汇总本地玩家与引擎返回的次分片人数，写玩家数和鬼魂数。分片字段 dirty 后发本地世界事件 `ms_playercounts`。主分片的世界重置组件启用相应重置条件时读取当前计数并监听更新。 | [装配](../../../raw/current/scripts/prefabs/shard_network.lua#L34-L37) [人数汇总](../../../raw/current/scripts/components/shard_players.lua#L28-L57) [读出与监听](../../../raw/current/scripts/components/shard_players.lua#L97-L127) [启用与读取](../../../raw/current/scripts/components/worldreset.lua#L185-L205) |
| `shard_daywalkerspawner`、`shard_mermkingwatcher`、`shard_wagbossinfo`、`shard_charlieinfo` | 这组分片组件保存或传递跨世界状态。日行者地点由主分片收到 `daywalker` 击败事件后切换，地表和洞穴生成器读取地点名作资格判断。鱼人王例子中，主分片接收其他分片的存在状态并汇总，次分片读 dirty 结果发本地事件，本地管理器也能读取汇总值。 | [装配](../../../raw/current/scripts/prefabs/shard_network.lua#L39-L42) [击败事件入口](../../../raw/current/scripts/shardnetworking.lua#L222-L230) [地点写入](../../../raw/current/scripts/components/shard_daywalkerspawner.lua#L25-L60) [地表资格](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L56-L64) [洞穴资格](../../../raw/current/scripts/components/daywalkerspawner.lua#L194-L207) [鱼人王字段写入](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L12-L37) [鱼人王来源](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L152-L166) [次分片读](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L207-L214) [次分片接线](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L240-L247) [本地管理器读取](../../../raw/current/scripts/components/mermkingmanager.lua#L288-L296) |

## 常见陷阱与限制

- 主分片与次分片的接线取决于 `ismastershard`；服务器与联机客户端的分界取决于 `ismastersim`。客户端所见的时间和季节来自所在世界的网络组件，跨分片 dirty 回调先更新次分片的服务端状态。[主模拟断言](../../../raw/current/scripts/prefabs/shard_network.lua#L19-L30) [时钟两层接线](../../../raw/current/scripts/components/clock.lua#L259-L309) [季节两层接线](../../../raw/current/scripts/components/seasons.lua#L449-L478)
- 移除实体时通用流程清理监听、任务并调用组件移除回调；分片实体自己的回调在 `TheWorld` 仍存在时确认 `TheWorld.shard` 指向自身，再清空该字段。世界尚存与否是此回调的门禁，退出或换分片时的引擎移除顺序待核。[通用移除](../../../raw/current/scripts/entityscript.lua#L1738-L1766) [调用实体回调](../../../raw/current/scripts/entityscript.lua#L1787-L1804) [分片清理](../../../raw/current/scripts/prefabs/shard_network.lua#L12-L17)

## 验证记录

- 源码审阅。2026-11-29，Steam buildid 26797476。核对注册、实例门禁、宿主、读写端、任务、持久数据与 Lua 清理；回查时钟、季节、快照、人数、日行者和鱼人王的局部接线。其余组件的完整玩法，以及引擎侧分片传输、连接恢复和整体销毁的时序未展开。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
