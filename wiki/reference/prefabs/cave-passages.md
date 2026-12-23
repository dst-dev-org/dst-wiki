---
title: "洞穴入口与楼梯"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "堵口挖开、洞穴与地表分片如何按门户编号匹配、常规迁移动作与落点。另查自动化朋友传送门的控制台创建、自动绑定和接收号写入时机。"
aliases: ["cave_entrance", "cave_entrance_open", "cave_entrance_ruins", "cave_exit", "被堵住的洞穴", "洞穴", "被堵住的陷洞", "楼梯", "洞穴入口", "洞穴出口", "洞穴上下楼", "地表洞穴配对", "洞穴分片迁移", "migration_portal", "自动化朋友传送门", "通用迁移门户", "c_migrationportal", "cave_entrance_fantasy", "cave_entrance_gothic", "cave_entrance_open_fantasy", "cave_entrance_open_gothic", "cave_exit_fantasy", "cave_exit_gothic", "精灵之环", "雄伟走廊"]
tags: [prefab, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cave_entrance.lua", "prefabs/cave_exit.lua", "components/worldmigrator.lua", "shardnetworking.lua", "components/playerspawner.lua", "componentutil.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "map/static_layouts/cave_entrance.lua", "map/static_layouts/cave_exit.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/migration_portal.lua", "prefablist.lua", "prefabs/world.lua", "consolecommands.lua", "entityscript.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "prefabs/reskin_tool.lua", "networkclientrpc.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴入口与楼梯

## 快速判断

- 地表被堵住的洞穴可采掘，挖通后以开口实体替换，沿用迁移编号与绑定。洞穴楼梯指回主分片。正常迁移动作候选要求门户活跃与目标分片可用。已缓冲动作的提交条件见下文。[挖通与换件](../../../raw/current/scripts/prefabs/cave_entrance.lua#L56-L71)、[开口接线](../../../raw/current/scripts/prefabs/cave_entrance.lua#L222-L227)、[楼梯接线](../../../raw/current/scripts/prefabs/cave_exit.lua#L69-L78)、[门户状态](../../../raw/current/scripts/components/worldmigrator.lua#L104-L124)
- 找具体出口时查[入口与出口的跨分片配对](#入口与出口的跨分片配对)。迁移消息带来源门户编号，收端按来源分片和编号查门，再决定落点。[来源数据](../../../raw/current/scripts/components/playerspawner.lua#L81-L100)、[落点](../../../raw/current/scripts/componentutil.lua#L1097-L1140)
- 通用门户 `migration_portal` 可由 `c_migrationportal` 创建，工厂未预设目标分片名。手工配对时留意初始化 `SetID` 会一并写入接收号，见[通用迁移门户](#通用迁移门户)。[创建与接线](../../../raw/current/scripts/consolecommands.lua#L1304-L1311)、[编号](../../../raw/current/scripts/components/worldmigrator.lua#L21-L53)

## 注册与构造

| 注册名 | 简中名与职责 | 依据 |
|---|---|---|
| `cave_entrance` | 被堵住的洞穴。地表堵口，挂 `MINE` 并禁用此形态的迁移 | [注册](../../../raw/current/scripts/prefabs/cave_entrance.lua#L243)、[工厂](../../../raw/current/scripts/prefabs/cave_entrance.lua#L149-L173)、[地表布局例](../../../raw/current/scripts/map/static_layouts/cave_entrance.lua#L65)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L343465-L343467) |
| `cave_entrance_open` | 洞穴。挖开后的实际迁移实体 | [注册](../../../raw/current/scripts/prefabs/cave_entrance.lua#L245)、[构造](../../../raw/current/scripts/prefabs/cave_entrance.lua#L203-L227)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L343470-L343472) |
| `cave_entrance_ruins` | 被堵住的陷洞。同厂堵口变体，沿用挖开逻辑，改用铥矿战利品 | [注册](../../../raw/current/scripts/prefabs/cave_entrance.lua#L244)、[工厂](../../../raw/current/scripts/prefabs/cave_entrance.lua#L178-L196)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L343480-L343482) |
| `cave_exit` | 楼梯。洞穴侧出口，目标分片名为 `Master` | [注册](../../../raw/current/scripts/prefabs/cave_exit.lua#L83)、[目标接线](../../../raw/current/scripts/prefabs/cave_exit.lua#L69-L78)、[洞穴布局例](../../../raw/current/scripts/map/static_layouts/cave_exit.lua#L84)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L343485-L343487) |
| `migration_portal` | 自动化朋友传送门。简中名称键 `STRINGS.NAMES.MIGRATION_PORTAL`，通用跨分片迁移实体 | [注册](../../../raw/current/scripts/prefabs/migration_portal.lua#L69)、[名称键选择](../../../raw/current/scripts/entityscript.lua#L840-L844)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348220-L348222) |

洞穴入口与楼梯的端分界是先建网络实体、碰撞、动画和地图图标，主模拟才挂 `worldmigrator` 等组件。客户端托管且当前既非主分片也非副分片时，主模拟保留实体，同时移除碰撞并隐藏模型、地图图标与点击入口。[入口端分界与隐藏](../../../raw/current/scripts/prefabs/cave_entrance.lua#L95-L137)、[楼梯端分界与隐藏](../../../raw/current/scripts/prefabs/cave_exit.lua#L32-L74)

### 堵口、开口与楼梯的皮肤

| `base_prefab` | 精灵之环 | 雄伟走廊 |
|---|---|---|
| `cave_entrance` | `cave_entrance_fantasy` | `cave_entrance_gothic` |
| `cave_entrance_open` | `cave_entrance_open_fantasy` | `cave_entrance_open_gothic` |
| `cave_exit` | `cave_exit_fantasy` | `cave_exit_gothic` |

六项均为 `type = "item"`。两种堵口皮肤的 build 名分别等于同主题开口皮肤键。初始化把该名设为 `linked_skinname`，堵口挖尽时将它与 `skin_id` 一起交给 `SpawnPrefab("cave_entrance_open", ...)`。开口登记的 `granted_items` 包含同主题楼梯皮肤，库存链接把堵口、楼梯各自映射到同主题开口的皮肤键。楼梯仍由 `cave_exit` 注册，跨分片配对仍读取门户编号与绑定。[皮肤声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3158-L3225) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L450-L464) [精确简中键](../../../raw/current/scripts/languages/chinese_s.po#L398325-L398352) [安装与清除](../../../raw/current/scripts/prefabskin.lua#L1852-L1870) [挖通换件](../../../raw/current/scripts/prefabs/cave_entrance.lua#L56-L71) [库存链接](../../../raw/current/scripts/skins_defs_data.lua#L4787-L4790)

清洁扫把先在本端调用 `ReskinEntity`。迁移组件 `IsLinked()` 且绑定分片可用时，才向该分片发送换肤请求，传本端门户 `id`、本端当前 `skinname` 的主题后缀（无皮肤时传空串）、`skin_id` 与 `TheNet:GetSessionIdentifier()` 的返回值。收端在本分片按门户 `id` 查找，以收端实体的实际 `prefab` 拼出皮肤键，收到空串时传 `nil` 请求清除皮肤。[玩家迁移落点](#入口与出口的跨分片配对)按来源分片与 `receivedPortal` 匹配。[发起换肤](../../../raw/current/scripts/prefabs/reskin_tool.lua#L252-L277) [绑定门禁](../../../raw/current/scripts/components/worldmigrator.lua#L153-L155) [可用分片](../../../raw/current/scripts/shardnetworking.lua#L16-L18) [收端处理](../../../raw/current/scripts/networkclientrpc.lua#L1590-L1600)

## 堵口挖通

- 两种堵口的初始采掘工作量都是 `ROCKS_MINE=6`。普通堵口给石头 ×2、燧石 ×3，陷洞堵口给铥矿 ×1、铥矿碎片 ×2。归零时出岩石碎裂 FX 并掉物，然后生成 `cave_entrance_open`；新实体继承位置和 `id`、`auto`、`linkedWorld`、`receivedPortal`，最后移除旧堵口。[基准](../../../raw/current/scripts/tuning.lua#L856)、[普通堵口](../../../raw/current/scripts/prefabs/cave_entrance.lua#L163-L173)、[陷洞堵口](../../../raw/current/scripts/prefabs/cave_entrance.lua#L185-L196)、[换件顺序](../../../raw/current/scripts/prefabs/cave_entrance.lua#L56-L78)
- 收端找到的对应门若仍是堵口，抵达端也能用 `migration_activate_other` 触发同一个完成回调。此时没有实际采掘者，仍走开洞、掉落与替换流程。[到达事件](../../../raw/current/scripts/componentutil.lua#L1113-L1127)、[事件转发](../../../raw/current/scripts/components/worldmigrator.lua#L235-L237)、[堵口监听](../../../raw/current/scripts/prefabs/cave_entrance.lua#L168-L173)、[陷洞监听](../../../raw/current/scripts/prefabs/cave_entrance.lua#L185-L194)、[完成回调](../../../raw/current/scripts/prefabs/cave_entrance.lua#L56-L71)、[无工作者入口](../../../raw/current/scripts/prefabs/cave_entrance.lua#L91-L93)

## 入口与出口的跨分片配对

1. `worldmigrator` 创建后排队初始化。缺本地编号时用自增编号，`SetID` 同时把接收号 `receivedPortal` 设成同值，随后注册到当前分片的 `ShardPortals`。地表普通入口和开口指定 `Caves`，洞穴楼梯指定 `Master`。默认自动绑定可按分片名关联已连接分片；实际落点还要看接收号匹配。[编号与初始化](../../../raw/current/scripts/components/worldmigrator.lua#L21-L53)、[接收号](../../../raw/current/scripts/components/worldmigrator.lua#L130-L147)、[登记](../../../raw/current/scripts/components/playerspawner.lua#L191-L205)、[绑定](../../../raw/current/scripts/shardnetworking.lua#L125-L142)、[连接变更](../../../raw/current/scripts/shardnetworking.lua#L101-L116)、[地表](../../../raw/current/scripts/prefabs/cave_entrance.lua#L224)、[洞穴](../../../raw/current/scripts/prefabs/cave_exit.lua#L74)
2. 开口和楼梯监听迁移可用、不可用、满员事件切动画。堵口本身启用标志为 false，目标未绑定或不可用也可使迁移不可用。正常 `MIGRATE` 候选读取 `migrator` 标签，由门户活跃状态赋予。目标失联等状态变化可撤去标签，分片组件仍可留存原绑定。当前快照的 `Shard_IsWorldFull` 仍是空实现，满员动画接线存在，实际容量判据无法从这段 Lua 得出。[状态和标签](../../../raw/current/scripts/components/worldmigrator.lua#L13-L19)、[启用及状态分支](../../../raw/current/scripts/components/worldmigrator.lua#L86-L89)、[可用判定](../../../raw/current/scripts/components/worldmigrator.lua#L104-L124)、[连接与满员查询](../../../raw/current/scripts/shardnetworking.lua#L16-L22)、[失联状态更新](../../../raw/current/scripts/shardnetworking.lua#L97-L115)、[动作候选](../../../raw/current/scripts/componentactions.lua#L1004-L1008)、[入口监听](../../../raw/current/scripts/prefabs/cave_entrance.lua#L222-L227)、[楼梯监听](../../../raw/current/scripts/prefabs/cave_exit.lua#L73-L78)
3. 角色的 `migrate` 动画结束时提交缓冲动作。`MIGRATE.fn` 检查操作者、目标及其 `worldmigrator` 组件，再调用 `Activate`，此处不会重新检查 `migrator` 标签。玩家激活时 `linkedWorld == nil` 才因缺目标返回 `NODESTINATION`。若门户在缓冲期间转为不可用而绑定仍在，玩家尚未开始消失流程时仍可发出迁移请求。Lua 发出请求，实际跨分片到达由引擎处理。源端生成消失效果、记录来源分片与门户号、序列化会话并移除旧实体，随后调用 `TheShard:StartMigration`。[角色状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L19657-L19677)、[动作执行](../../../raw/current/scripts/actions.lua#L4110-L4116)、[激活](../../../raw/current/scripts/components/worldmigrator.lua#L198-L211)、[消失与回调](../../../raw/current/scripts/components/playerspawner.lua#L134-L157)、[序列化与迁移](../../../raw/current/scripts/components/playerspawner.lua#L81-L104)
4. 玩家到另一分片后，按 `linkedWorld == 来源分片` 且 `receivedPortal == 来源门户号` 查当前分片门户。找到后先缓存门位置并尝试找门边可走点，再触发到达事件，以便堵口可能被替换后仍可使用坐标。无合适偏移时落门位置。找不到门则查迁移记录有没有目标坐标，否则用分片出生点。正常洞穴门户的玩家激活只发送门户号和目标分片，没有目标坐标。[匹配](../../../raw/current/scripts/components/worldmigrator.lua#L145-L147)、[收端查门和兜底](../../../raw/current/scripts/componentutil.lua#L1097-L1140)、[收端传送玩家](../../../raw/current/scripts/components/playerspawner.lua#L238-L269)、[源端字段](../../../raw/current/scripts/components/worldmigrator.lua#L203-L209)

## 通用迁移门户

- `migration_portal` 公共端创建联网实体、虫洞图标与 `portal_friends` 动画。主模拟挂 `inspectable`、`worldmigrator`，监听迁移可用、不可用、满员及发起事件切换动画。它在 Prefab 加载表、世界工厂依赖表中出现，已找到的具体生成调用是 `c_migrationportal`。在当前 Lua 按 `migration_portal` 定向回查，未找到常规地图布点。[构造与事件](../../../raw/current/scripts/prefabs/migration_portal.lua#L8-L69)、[加载表](../../../raw/current/scripts/prefablist.lua#L763)、[世界依赖](../../../raw/current/scripts/prefabs/world.lua#L216)、[命令](../../../raw/current/scripts/consolecommands.lua#L1304-L1311)
- 新组件默认 `auto = true`，没有指定 `shard_name`，未绑定时初始化尝试选符合条件的已连接分片。控制台函数将传参分成 `SetDestinationWorld(worldId)` 或 `SetReceivedPortal(worldId, portalId)`，只写新建这端的数据。函数生成同一帧尚未分配本地 `id` 时，之后排队执行的 `SetID` 会用本地 `id` 覆盖先写的 `receivedPortal`。目标分片可用后按通用 `MIGRATE` 路径提交，收端按来源分片及门户号找落点。双向定点要求两边各自匹配，只有源端能发请求仍可能落到目标分片出生点。[默认值与初始化](../../../raw/current/scripts/components/worldmigrator.lua#L21-L53)、[自动绑定](../../../raw/current/scripts/shardnetworking.lua#L125-L143)、[传参](../../../raw/current/scripts/consolecommands.lua#L1304-L1311)、[接收号与匹配](../../../raw/current/scripts/components/worldmigrator.lua#L91-L98)、[编号覆盖](../../../raw/current/scripts/components/worldmigrator.lua#L134-L147)、[动作](../../../raw/current/scripts/actions.lua#L4110-L4116)、[迁移及兜底](#入口与出口的跨分片配对)
- 组件保存 `id`、`linkedWorld`、`receivedPortal`、`auto`。读档先用 `SetID` 装回本地号，再恢复保存的接收号，兼容旧键 `recievedPortal`。初始化时若发现本地编号重复，会报告失败并跳过该门的注册。[存读档](../../../raw/current/scripts/components/worldmigrator.lua#L239-L258)、[重复号与注册](../../../raw/current/scripts/components/worldmigrator.lua#L21-L36)

## 关联机制导航

- [[reference/components/worldmigrator]] 管门户编号、目标分片与可用状态。[[reference/components/playerspawner]] 接迁移和注册事件，并在新分片安排落点。
- 开口用 `childspawner` 管蝙蝠，监听地表日相位。白天补员、停放并尝试召回在外蝙蝠，非白天切到放出。放出还需 `BATCAVE_ENABLED` 对应设置与门户活跃或满员条件。洞口交互和蝙蝠放出是两条链。[日相位](../../../raw/current/scripts/prefabs/cave_entrance.lua#L36-L54)、[放出许可](../../../raw/current/scripts/prefabs/cave_entrance.lua#L87-L89)、[外部计时与监听](../../../raw/current/scripts/prefabs/cave_entrance.lua#L210-L236)
- 碎岩表现和矿物用途见 [[reference/prefabs/rock_break_fx]]、[[reference/prefabs/thulecite]]。同分片虫洞见 [[reference/prefabs/wormholes]]。

## 验证记录

- 同版定向核对六项洞穴通道皮肤的注册、译名、库存链接与堵口换开口时的皮肤传递，以及扫把触发的跨分片换肤请求。皮肤资源未实测。

- 以 Steam build 26797476 核对通用门户的注册、命令、编号、动作、存读档。原四个洞穴注册、堵口换件、门户事件配对、迁移调用与收端坐标沿用同内容 Lua 与译名锚点。
- 未覆盖分片传输的引擎实现、所有洞穴布点、通用门户的常规世界生成入口、连接中断的联机表现或模组改绑。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
