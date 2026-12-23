---
title: "熔炉波次阶段与熔炉传送门"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对熔炉阶段注册、熔炉传送门布局和主端接线，以及回合、胜负和对局结果的公共消费端。"
aliases: ["lavaarenastage_allplayersspawned", "lavaarenastage_attack", "lavaarenastage_blank", "lavaarenastage_delay", "lavaarenastage_dialog", "lavaarenastage_endofmatch", "lavaarenastage_endofround", "lavaarenastage_goto", "lavaarenastage_resetgame", "lavaarenastage_startround", "lavaarenastage_wait", "lavaarena_spawner", "熔炉传送门", "熔炉波次", "熔炉结算"]
tags: [prefab, event, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_eventstages.lua", "prefabs/lavaarena_spawner.lua", "prefabs/lavaarena.lua", "prefabs/lavaarena_network.lua", "prefablist.lua", "entityscript.lua", "map/static_layouts/events/lava_arena.lua", "map/static_layout.lua", "map/object_layout.lua", "map/forest_map.lua", "main.lua", "mainfunctions.lua", "gamelogic.lua", "constants.lua", "components/savedrotation.lua", "components/lavaarenamobtracker.lua", "components/lavaarenaeventstate.lua", "prefabs/lavaarena_boaron.lua", "prefabs/lavaarena_battlestandard.lua", "screens/playerstatusscreen.lua", "screens/playerhud.lua", "screens/redux/lobbyscreen.lua", "lavaarena_communityprogression.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉波次阶段与熔炉传送门

## 快速判断

- 职责与适用。阶段族 `lavaarenastage_*` 是活动阶段的注册入口，实际构造由活动模块提供。熔炉传送门 `lavaarena_spawner` 是布局中的刷怪点宿主，公共构造提供联网场景实体和本地装饰。[阶段注册](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L3-L16) [场地刷怪点](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L197-L235) [传送门构造](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L82-L107)
- 优先使用。查成局前的固定布局、选角与玩家出生许可，见 [[reference/prefabs/lavaarena-world#选角大厅到玩家出生|选角大厅到玩家出生]]。查当前回合显示或胜负提示，走 `TheWorld.net.components.lavaarenaeventstate` 对应消费链。[状态挂载](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L53-L55) [回合读取](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L50-L51) [胜负事件](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L62-L73)
- 重要副作用。阶段工厂在调用时按后缀请求活动构造函数。若查具体出怪、掉落、胜负裁定或重置，需同版活动包支持。[动态构造](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L14-L16) [加载路径](../../../raw/current/scripts/entityscript.lua#L77-L86)
- 修改边界。官方简中 `STRINGS.NAMES.LAVAARENA_SPAWNER` 为「熔炉传送门」。布局进场的「远古大门」使用另一注册，见 [[reference/prefabs/lavaarena-arena-fixtures#远古大门与场心|远古大门与场心]]。[中文键](../../../raw/current/scripts/languages/chinese_s.po#L347375-L347377) [远古大门布局](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L250-L259)

## 注册与构造

阶段文件用 `pairs` 遍历后缀表，使每个 `v` 注册为 `lavaarenastage_..v`，构造时调用 `event_server_data("lavaarena", "prefabs/lavaarena_eventstages")[v.."fn"]()`。该包装内没有主客判定。表中书写顺序不保证 `pairs` 的注册遍历次序，实际阶段调度需查活动实现。阶段的简中名称键在本版译名检索中无匹配，以下按注册名定位。[动态注册与构造](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L2-L19)

| 注册名 | 后缀来源与构造 | 世界依赖与证据 |
|---|---|---|
| `lavaarenastage_attack`、`lavaarenastage_delay`、`lavaarenastage_dialog`、`lavaarenastage_allplayersspawned`、`lavaarenastage_wait` | 各自交同后缀加 `fn` 的活动构造函数。 | 都列入世界依赖。[后缀与包装](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L3-L16) [attack 至 allplayersspawned](../../../raw/current/scripts/prefabs/lavaarena.lua#L18-L21) [wait](../../../raw/current/scripts/prefabs/lavaarena.lua#L23) |
| `lavaarenastage_endofround`、`lavaarenastage_endofmatch`、`lavaarenastage_resetgame`、`lavaarenastage_startround` | 用同一包装分别请求对应活动构造函数。 | 都列入世界依赖。[后缀与包装](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L8-L16) [endofround 至 resetgame](../../../raw/current/scripts/prefabs/lavaarena.lua#L24-L26) [startround](../../../raw/current/scripts/prefabs/lavaarena.lua#L22) |
| `lavaarenastage_goto`、`lavaarenastage_blank` | 后缀表仍注册两项；公共 `prefablist` 列阶段文件。 | 世界的阶段依赖列表只有上两组九项。公共代码层可确认注册及依赖声明，运行时选择须核查阶段驱动。[后缀与包装](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L11-L16) [世界依赖表](../../../raw/current/scripts/prefabs/lavaarena.lua#L18-L26) [加载文件候选](../../../raw/current/scripts/prefablist.lua#L644) |
| `lavaarena_spawner` | 场地联网实体，先设置落地动画。非专服在 `SetPristine` 前增加划痕和尖牙；非主模拟随后返回，主模拟请求活动模块 `master_postinit`。 | 世界声明依赖，固定布局直接设置三条传送门记录。[实际注册](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L112) [构造](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L82-L107) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L12) [布局](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L197-L235) |

## 关联机制导航

### 熔炉传送门与场地数据

- 布局为传送门提供 `data.spawnerid` 的 `east`、`south`、`west` 及相应 `data.savedrotation.rotation`。布局转换按点号拆字段并把可转数字的值转成数值，生成时将属性中的 `data` 写入存档记录。`SpawnSaveRecord` 创建实体后将 `saved.data` 交给 `SetPersistData`，后续批量加载还会将数据交给 `LoadPostPass`。后处理先将各项数据分发给已有且提供 `LoadPostPass` 的对应组件，再把完整存档表交给实体的 `OnLoadPostPass`（若已设置）。`savedrotation` 在其组件后处理内应用角度。刷怪点公共工厂未安装该组件，也未读取 `spawnerid`。角度是否应用、刷怪点如何按 ID 登记及轮到哪个点，需查活动实现。[位置与属性](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L197-L235) [属性解析](../../../raw/current/scripts/map/static_layout.lua#L93-L110) [属性传递](../../../raw/current/scripts/map/object_layout.lua#L481) [写入记录](../../../raw/current/scripts/map/forest_map.lua#L633-L650) [交给持久化入口](../../../raw/current/scripts/mainfunctions.lua#L503) [后处理调度](../../../raw/current/scripts/gamelogic.lua#L625-L629) [实体后处理](../../../raw/current/scripts/entityscript.lua#L1972-L1983) [角度消费者](../../../raw/current/scripts/components/savedrotation.lua#L12-L17) [场地工厂](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L82-L107)
- 公共装饰用 `lavaarena_spawner`、`lavaarena_spawndecor` 两套动画。非专服创建不联网、不保存的划痕及尖牙并通过 `entity:SetParent` 附到宿主，尖牙另加入 `highlightchildren`。四种 `lavaarena_spawnerdecor_fx_*` 是依赖项，实际效果入口见 [[reference/prefabs/lavaarena_creature_teleport_small_fx#注册与构造|熔炉生物传送与刷怪点特效]]。[资源与依赖](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L3-L12) [划痕实体](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L27-L43) [尖牙实体与父挂](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L48-L78) [端门禁](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L97-L107)
- 世界公共回调挂 `lavaarenamobtracker`；例如 `boaron` 在主客分界前注册自身，战旗的公共范围效果入口可用 `ForEachMob` 遍历跟踪集合。实体 `onremove` 时从集合删除并注销监听。公共 `GetNumMobs()` 返回的 `count` 初值为 0，加入／移除集合的路径未更新它。实际波次是否按清怪推进需查活动调度。[挂载](../../../raw/current/scripts/prefabs/lavaarena.lua#L124) [战猪接线](../../../raw/current/scripts/prefabs/lavaarena_boaron.lua#L45-L57) [战旗消费者](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L37-L38) [跟踪与清理](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L3-L26) [遍历](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L84-L87)

### 回合同步与结果消费

| 公共数据或事件 | 实际消费条件与效果 | 证据 |
|---|---|---|
| `lavaarenaeventstate.round` 与 `GetCurrentRound()` | `GetCurrentRound()` 把客户端读值下限抬到 1。玩家状态界面在服务器模式为 `lavaarena` 时用它填充回合文案。主端状态写入由同名活动模块接线。 | [同步字段](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L29-L39) [getter](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L50-L51) [界面消费](../../../raw/current/scripts/screens/playerstatusscreen.lua#L302-L303) [主端接线](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L75-L76) |
| `victorystate` → 世界 `endofmatch` | 监听胜负值变更及世界 `playeractivated`。状态值大于 0、非专服且本地 `ThePlayer` 有效时才推送，枚举值 `Victory = 1` 对应 `victory = true`。HUD 收到后，胜利延迟 2.5 秒、失败延迟 0 秒，并在弹窗尚未创建时生成相应文案的提示。 | [枚举](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L11-L15) [推送与监听](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L62-L73) [HUD 监听](../../../raw/current/scripts/screens/playerhud.lua#L87) [HUD 消费](../../../raw/current/scripts/screens/playerhud.lua#L460-L468) |
| 进度与每玩家任务 JSON | 网络状态按最大玩家数分配任务槽，并调用社区进度对象的 `RegisterForWorld`。只有熔炉节庆启用且非专服时才订阅进度和任务槽的 dirty 事件。该快照的节庆初值为 `none`，进入熔炉世界本身不会满足订阅判定。任务槽读到非空 JSON 后，成功解析的数据还须满足 `data.userid == TheNet:GetUserID()` 才写入本地用户任务。 | [同步字段及槽位](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L35-L39) [注册调用](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L79) [节庆初值](../../../raw/current/scripts/constants.lua#L861-L867) [节庆判定](../../../raw/current/scripts/constants.lua#L1146-L1147) [订阅门禁](../../../raw/current/scripts/lavaarena_communityprogression.lua#L520-L539) [进度消费](../../../raw/current/scripts/lavaarena_communityprogression.lua#L463-L465) [本地任务匹配](../../../raw/current/scripts/lavaarena_communityprogression.lua#L485-L509) |
| 对局结果字段与下一个实例 | `StartNextInstance` 分别取世界 getter 的 MVP、WXP、统计及胜负结果，各项为假值或缺省时回落到 `TheFrontEnd.match_results` 对应字段。它把结果写入 `params.match_results` 交给 `SimReset`。服务端分支用加载通知发送 JSON，客户端仅在 `hide_worldgen_loading_screen` 生效、收到 `Loading` 且有非 `nil` 结果时解码到前端缓存。若下一次切换走 `StartNextInstance`，该缓存可作为回退数据进入实例参数，启动时由 Lua 入口将实例参数解码为 `Settings`。Redux 大厅从 `Settings.match_results` 取结果，且仅在 `lobbywaitforallplayers` 启用，并有本用户的 WXP 项或 `mvp_cards` 为真值时加入结果面板。面板按 `outcome.won` 选标题。 | [结果交接](../../../raw/current/scripts/mainfunctions.lua#L1534-L1553) [实例重置](../../../raw/current/scripts/mainfunctions.lua#L1580-L1582) [客户端缓存](../../../raw/current/scripts/mainfunctions.lua#L2213-L2227) [服务端通知](../../../raw/current/scripts/mainfunctions.lua#L2245-L2246) [启动入口](../../../raw/current/scripts/main.lua#L493) [设置解码](../../../raw/current/scripts/mainfunctions.lua#L984-L987) [结果面板门禁](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L479-L481) [面板标题及卡片](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L54-L66) |

## 常见陷阱与限制

- 加载器实际请求 `lavaarena_event_server/prefabs/lavaarena_eventstages`、`lavaarena_event_server/prefabs/lavaarena_spawner` 与 `lavaarena_event_server/components/lavaarenaeventstate`。本快照对应目录与三个同名 `.lua` 均未找到。阶段顺序、刷怪数量和时机、掉落生成、波次清场与重置、结果计算及其服务端写入均待活动实现复核。公共状态转发与界面消费如上。模式及世界前置见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86) [阶段工厂请求](../../../raw/current/scripts/prefabs/lavaarena_eventstages.lua#L15-L16) [刷怪点请求](../../../raw/current/scripts/prefabs/lavaarena_spawner.lua#L107) [状态请求](../../../raw/current/scripts/components/lavaarenaeventstate.lua#L75-L76)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 11 个阶段及熔炉传送门注册、布局属性、怪物跟踪、回合与结果消费者。
- 活动包、资源实物、引擎网络传输及公共快照外的动态生成者未核验。
- 未运行游戏。波次推进、刷怪、奖励、清场、重置与再次开局均无本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
