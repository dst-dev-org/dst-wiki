---
title: "暴食阶段 Prefab 与对局结算（quagmirestage_*）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "八个暴食阶段注册委派给事件包。公开脚本可核验大厅生成许可、饕餮饥饿同步和结算结果消费，阶段顺序与输赢判定保留待核验。"
aliases: ["quagmirestage_allplayersspawned", "quagmirestage_cravings", "quagmirestage_delay", "quagmirestage_dialog", "quagmirestage_endofmatch", "quagmirestage_pushevent", "quagmirestage_resetgame", "quagmirestage_wait", "暴食阶段", "暴食开局", "暴食胜负", "暴食结算", "暴食重开"]
tags: [prefab, event, state-machine, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_eventstages.lua", "prefabs/quagmire.lua", "prefabs/quagmire_network.lua", "entityscript.lua", "actions.lua", "gamemodes.lua", "components/worldcharacterselectlobby.lua", "networking.lua", "components/quagmire_hangriness.lua", "components/quagmire_music.lua", "screens/playerhud.lua", "screens/redux/lobbyscreen.lua", "mainfunctions.lua", "quagmire_achievements.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食阶段 Prefab 与对局结算（quagmirestage_*）

## 快速判断

- `quagmirestage_*` 是内部阶段注册。八个包装工厂用同一事件包查找各自构造函数。阶段状态、监听对象与清理条件须查这些函数的实际实现。[八个注册](../../../raw/current/scripts/prefabs/quagmire_eventstages.lua#L1-L16) [加载接口](../../../raw/current/scripts/entityscript.lua#L77-L86)
- 要查什么时候允许玩家生成，从 [[#大厅倒数与生成许可|大厅倒数与生成许可]] 追大厅计时及服务器请求验证。要查比赛结果如何显示，从 [[#对局结果与重置入口|对局结果与重置入口]] 追结果数据、通知和界面。
- 献祭动作进入祭坛组件，菜品匹配规则需要服务器事件模块。查远古钥匙、大门激活和玩家离场的证据，见大门页。[祭坛动作](../../../raw/current/scripts/actions.lua#L2345-L2349) [[reference/prefabs/quagmire-altar-and-buried-park#献祭动作与同步|饕餮祭坛]] [[reference/prefabs/quagmire-portal-and-keys#远古钥匙与离场证据|远古钥匙与离场]]

## 注册与构造

`prefablist.lua` 导入 `quagmire_eventstages`。文件遍历后缀列表，注册 `quagmirestage_..` 名，实例构造时才调用 `event_server_data("quagmire", "prefabs/quagmire_eventstages")[v.."fn"]()`。包装器没有独立的组件、端门禁或阶段对照表之外的行为。世界在依赖表里列出其中七个。[加载文件](../../../raw/current/scripts/prefablist.lua#L980) [包装工厂](../../../raw/current/scripts/prefabs/quagmire_eventstages.lua#L1-L16) [世界声明](../../../raw/current/scripts/prefabs/quagmire.lua#L25-L32)

| 注册名 | 事件包函数键 | 世界依赖表 |
|---|---|---|
| `quagmirestage_allplayersspawned` | `allplayersspawnedfn` | 有 |
| `quagmirestage_cravings` | `cravingsfn` | 有 |
| `quagmirestage_delay` | `delayfn` | 有 |
| `quagmirestage_dialog` | `dialogfn` | 有 |
| `quagmirestage_endofmatch` | `endofmatchfn` | 有 |
| `quagmirestage_pushevent` | `pusheventfn` | 全局加载文件注册 |
| `quagmirestage_resetgame` | `resetgamefn` | 有 |
| `quagmirestage_wait` | `waitfn` | 有 |

## 关联机制导航

### 大厅倒数与生成许可

[[reference/prefabs/quagmire-world#世界逻辑与网络实体|暴食网络实体]] 先挂 `quagmire_hangriness` 再挂 `worldcharacterselectlobby`。暴食模式属性 `lobbywaitforallplayers` 为真，大厅 UI 提交选角到服务器，监听世界事件 `lobbyplayerspawndelay`，在通知时间为 0 时调用 `StartGame`。[网络挂载](../../../raw/current/scripts/prefabs/quagmire_network.lua#L52-L57) [模式属性](../../../raw/current/scripts/gamemodes.lua#L128-L132) [选角请求](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L313-L324) [大厅事件](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L515-L523)

| 阶段 | 条件与可见效果 | 证据 |
|---|---|---|
| 等待选角与准备 | 主端允许选角须倒数未启用且服务器未锁定关闭。准备人数达到当前玩家客户端数后开始倒数，专服客户端表会剔除带 `performance` 的宿主条目。新连接和断开会清空准备列表。 | [客户端计数](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L45-L56) [检查与倒数](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L141-L185) [连接／断开](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L203-L229) [选角许可](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L300-L307) |
| 倒数与生成许可 | 通用大厅计时常量为 6 秒，`dev` 下为 1 秒。开始时关闭新玩家接入、置比赛启动标志并清空准备列表。墙钟倒数减到 0 时停止墙钟更新，服务器的 `CanPlayersSpawn()` 此时为真。世界或网络实体缺失、或已挂大厅组件而其仍不允许生成时，服务器请求验证拒绝并踢出请求者。 | [倒数常量](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L11-L14) [开始倒数](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L154-L162) [广播与切换更新](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L258-L269) [生成许可及更新](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L337-L350) [服务器门禁](../../../raw/current/scripts/networking.lua#L185-L192) |
| 开局标志的清理与存读 | 通用更新等待至少一名玩家生成，或已无玩家客户端连接，然后清除比赛启动标志并停止该更新。它保存的是倒数是否已到 0。读到 `match_started` 时恢复倒数为 0，并安排关闭新玩家接入。 | [开局清理](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L353-L369) [存读字段](../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L375-L392) |

### 饥饿倒计时与献祭结果

- `quagmire_hangriness` 在正的 `levelstart` 时启动更新，停止分支停更并委托事件包处理 `OnLevelStop`。主端的匹配与不匹配回调各自将计算委托给事件包，随后写出 `matched` 值并在世界上发 `quagmirehangrinessmatched`。组件数据归 [[reference/components/quagmire_hangriness#关键流程|quagmire_hangriness]]。[匹配分支](../../../raw/current/scripts/components/quagmire_hangriness.lua#L87-L119) [开停更新](../../../raw/current/scripts/components/quagmire_hangriness.lua#L121-L137) [主端 Start／Stop](../../../raw/current/scripts/components/quagmire_hangriness.lua#L199-L211)
- 本地推算使用分段加速度，主端定期调用事件包的 `DoSync`。数值变化先钳在 0 至 6000，主端 `_serverdata.OnDoDelta` 返回真时触发轰鸣；饥饿分级为 3、轰鸣和吞咽音效都是公开层能观察的信号。它们所对应的失败判定与阶段切换需另查主端实现。[扣减与音效](../../../raw/current/scripts/components/quagmire_hangriness.lua#L62-L80) [分级](../../../raw/current/scripts/components/quagmire_hangriness.lua#L177-L182) [预测与同步](../../../raw/current/scripts/components/quagmire_hangriness.lua#L217-L260)

### 对局结果与重置入口

| 消费者 | 实际可核验的条件和结果 | 证据 |
|---|---|---|
| 暴食成就与大厅 | 成就 `quag_win_first` 读取已生成的 `data.outcome.won`；其他胜局成就可附带献祭成功／失败次数或调味等约束。大厅在可用奖励或 MVP 数据时可添加结算面板，读 `outcome.won` 选胜负标题；统计路径另读暴食的局数、用时、得分和成功／失败献祭次数。 | [胜局成就](../../../raw/current/scripts/quagmire_achievements.lua#L152-L181) [计数成就](../../../raw/current/scripts/quagmire_achievements.lua#L199-L224) [胜负标题](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L54-L62) [显示条件](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L479-L493) [暴食统计](../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L526-L545) |
| 通用换局与清理 | 调用 `StartNextInstance` 时收集世界提供的比赛结果或前端缓存。服务器通过 `NotifyLoadingState` 通知加载，然后把结果交 `SimReset`。重置标记 `SimTearingDown` 并调用引擎 Reset；客户端收到加载状态时停用世界，暴食使用的隐藏生成界面分支在 `Loading` 时可解包结果给前端。 | [收集、通知、重置](../../../raw/current/scripts/mainfunctions.lua#L1534-L1554) [重置参数与引擎调用](../../../raw/current/scripts/mainfunctions.lua#L1563-L1583) [客户端接收](../../../raw/current/scripts/mainfunctions.lua#L2213-L2227) [服务端通知](../../../raw/current/scripts/mainfunctions.lua#L2245-L2247) [暴食界面属性](../../../raw/current/scripts/gamemodes.lua#L128-L132) |
| 通用 HUD 与音乐 | 公共 HUD 监听世界 `endofmatch`，按 `data.victory` 延迟 2.5 秒或 0 秒显示使用熔炉文案的提示。暴食音乐另有胜利声监听，玩家停用时取消 BGM 和监听。暴食阶段具体会发哪些事件，需按对应阶段的事件包实现核对。 | [HUD 监听](../../../raw/current/scripts/screens/playerhud.lua#L87) [HUD 分支](../../../raw/current/scripts/screens/playerhud.lua#L460-L470) [暴食音乐监听与清理](../../../raw/current/scripts/components/quagmire_music.lua#L51-L76) |

## 常见陷阱与限制

- 注册表的后缀清单供生成构造器使用。用阶段名追原版胜负或重开的调用者时，要补事件包中的执行顺序、触发条件、监听任务及取消路径。当前快照按注册全名、`quagmirestage_`、`quagmire_eventstages` 查到注册、七项世界依赖和构造委派；运行时创建时机留待核验。[阶段文件](../../../raw/current/scripts/prefabs/quagmire_eventstages.lua#L1-L16) [依赖表](../../../raw/current/scripts/prefabs/quagmire.lua#L25-L32)
- 大厅完成倒数、献祭匹配、胜局成就和换局通知分别发生在不同接口。核验整局失败条件、离场结果如何计入结算和阶段对象何时清理，须取 `quagmire_event_server/prefabs/quagmire`、`prefabs/quagmire_eventstages` 及实际消费者对应的事件模块。[世界接线](../../../raw/current/scripts/prefabs/quagmire.lua#L260-L264) [阶段委派](../../../raw/current/scripts/prefabs/quagmire_eventstages.lua#L11-L16) [事件包路径规则](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖八个注册、七个世界依赖、可见大厅时序与存读、饥饿同步、结果消费与通用重置。缺少事件包各阶段构造及调用代码，未核验场内实际推进、成功／失败和重开触发。
- 游戏未运行。全员就绪与失败退出、献祭开门、比赛结算和重开均无本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
