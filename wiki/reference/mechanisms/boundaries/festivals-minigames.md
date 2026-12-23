---
title: 熔炉、暴食活动界面与交易小店小游戏
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 区分节日历史查询、活动模式 HUD 与大厅 WXP 结算，定位交易小店的五个小游戏屏及上报条件。
aliases: [熔炉成就, 暴食食谱书, WXP, EventAchievements, 交易小店小游戏, CrowGameScreen, CrowKidGameScreen, RedbirdGameScreen, SnowbirdGameScreen, KitcoonGameScreen]
tags: [mechanism, ui, data]
dst_build: "steam-buildid:27519578"
sources:
  - components/lavaarenaeventstate.lua
  - constants.lua
  - eventachievements.lua
  - gamemodes.lua
  - lavaarena_achievement_quest_defs.lua
  - lavaarena_achievements.lua
  - main.lua
  - progressionconstants.lua
  - quagmire_achievements.lua
  - screens/crowgamescreen.lua
  - screens/crowkidgamescreen.lua
  - screens/kitcoongamescreen.lua
  - screens/kitcoonnamepopup.lua
  - screens/playerhud.lua
  - screens/quagmire_recipebookscreen.lua
  - screens/redbirdgamescreen.lua
  - screens/redux/achievementspopup.lua
  - screens/redux/compendiumscreen.lua
  - screens/redux/festivaleventscreen.lua
  - screens/redux/lobbyscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/panels/historyoftravelspanel.lua
  - screens/redux/playersummaryscreen.lua
  - screens/snowbirdgamescreen.lua
  - screens/tradescreen.lua
  - widgets/controls.lua
  - widgets/crafting.lua
  - widgets/craftslot.lua
  - widgets/crafttabs.lua
  - widgets/kitcoonfood.lua
  - widgets/kitcoonpoop.lua
  - widgets/kitcoonpouch.lua
  - widgets/kitcoonpuppet.lua
  - widgets/mazegametile.lua
  - widgets/minigametile.lua
  - widgets/mousecrafting.lua
  - widgets/mvploadingwidget.lua
  - widgets/quagmire_recipepopup.lua
  - widgets/redux/achievementspanel.lua
  - widgets/redux/endofmatchpopup.lua
  - widgets/redux/festivaleventscreeninfo.lua
  - widgets/redux/lavaarena_book.lua
  - widgets/redux/lavaarena_questhistory_panel.lua
  - widgets/redux/quagmire_book.lua
  - widgets/redux/wxplobbypanel.lua
  - widgets/statusdisplays_quagmire.lua
  - widgets/tilebg_quagmire.lua
  - wxputils.lua
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉、暴食活动界面与交易小店小游戏

## 快速判断

- **职责与适用**　熔炉与暴食都是内部模式，非调试时原版模式列表会过滤这两项。排查活动 HUD 和大厅界面，先看服务器模式、世界事件和结算数据。[gamemodes.lua:59](../../../../raw/current/scripts/gamemodes.lua#L59-L64) [gamemodes.lua:100](../../../../raw/current/scripts/gamemodes.lua#L100-L105) [gamemodes.lua:213](../../../../raw/current/scripts/gamemodes.lua#L213-L218)
- **优先使用**　从主菜单「资料」查旅行历史中的节日记录，从玩家总览的交易按钮找小游戏。四个鸟类屏和猫浣熊屏各自接收玩家档案，独立于节日开关。[screens/redux/multiplayermainscreen.lua:963](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L963-L972) [screens/redux/playersummaryscreen.lua:316](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L316) [screens/tradescreen.lua:157](../../../../raw/current/scripts/screens/tradescreen.lua#L157-L220)
- **重要副作用**　支持离线皮肤时可离线进总览，交易小店仍会在前端离线时弹出提示，确认后退出。[screens/redux/multiplayermainscreen.lua:862](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L862-L873) [screens/tradescreen.lua:1222](../../../../raw/current/scripts/screens/tradescreen.lua#L1222-L1244)
- **修改边界**　大厅处理本人 `match_xp` 时会改写本地 WXP 缓存。鸟类小游戏按条件向 `TheItems` 上报。仅凭缓存、上报请求或礼物弹窗，无法确认服务端鉴权结果或奖励是否到账。[widgets/redux/wxplobbypanel.lua:78](../../../../raw/current/scripts/widgets/redux/wxplobbypanel.lua#L78-L82) [screens/crowgamescreen.lua:957](../../../../raw/current/scripts/screens/crowgamescreen.lua#L957-L982)

## 关键流程

### 节日数据怎样进入历史页

此版 `WORLD_FESTIVAL_EVENT` 默认为 `NONE`，主菜单不会据此生成活动按钮，历史表仍列熔炉第 2 季、暴食第 1 季、熔炉第 1 季。[constants.lua:861](../../../../raw/current/scripts/constants.lua#L861-L874) [constants.lua:1159](../../../../raw/current/scripts/constants.lua#L1159-L1160) [screens/redux/multiplayermainscreen.lua:991](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L991-L994)

`ModSafeStartup` 加载熔炉首季成就、暴食首季成就与熔炉次季任务。每套数据都按活动和季次存表。只有活动标识匹配且季次包含最新季时才重建按 ID 查询的活动表，并在提供 `impl` 时接入测试函数。[main.lua:389](../../../../raw/current/scripts/main.lua#L389) [main.lua:413](../../../../raw/current/scripts/main.lua#L413-L418) [lavaarena_achievements.lua:508](../../../../raw/current/scripts/lavaarena_achievements.lua#L508-L510) [quagmire_achievements.lua:451](../../../../raw/current/scripts/quagmire_achievements.lua#L451-L453) [lavaarena_achievement_quest_defs.lua:114](../../../../raw/current/scripts/lavaarena_achievement_quest_defs.lua#L114-L117) [eventachievements.lua:14](../../../../raw/current/scripts/eventachievements.lua#L14-L31) [constants.lua:1171](../../../../raw/current/scripts/constants.lua#L1171-L1172)

1. 「资料」的旅行历史按历史表建按钮。点击时，前端离线或网络不在线会弹提示。否则用活动和季次请求 `TheItems:GetEventStatus`，回调后延至下一次调度关闭等待窗，成功才压入 `AchievementsPopup`，失败显示错误。[screens/redux/multiplayermainscreen.lua:877](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L877-L878) [screens/redux/compendiumscreen.lua:59](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L59-L60) [screens/redux/panels/historyoftravelspanel.lua:209](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L209-L212) [screens/redux/panels/historyoftravelspanel.lua:160](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L160-L187) [wxputils.lua:43](../../../../raw/current/scripts/wxputils.lua#L43-L44)
2. 弹窗用 `TheInventory` 的分季 WXP 等级填徽章。熔炉首季走分类成就面板，按分类读取解锁状态。次季走熔炉图鉴，非活动期仍有社区解锁和任务历史，后者解析已解锁任务名。[screens/redux/achievementspopup.lua:41](../../../../raw/current/scripts/screens/redux/achievementspopup.lua#L41-L57) [wxputils.lua:23](../../../../raw/current/scripts/wxputils.lua#L23-L24) [widgets/redux/achievementspanel.lua:213](../../../../raw/current/scripts/widgets/redux/achievementspanel.lua#L213-L221) [eventachievements.lua:55](../../../../raw/current/scripts/eventachievements.lua#L55-L56) [widgets/redux/lavaarena_book.lua:28](../../../../raw/current/scripts/widgets/redux/lavaarena_book.lua#L28-L42) [widgets/redux/lavaarena_questhistory_panel.lua:47](../../../../raw/current/scripts/widgets/redux/lavaarena_questhistory_panel.lua#L47-L57) [eventachievements.lua:84](../../../../raw/current/scripts/eventachievements.lua#L84-L85)
3. 暴食走 `QuagmireBook`，默认显示食谱，可切换到成就面板。松开取消键时，若基类未处理该输入，历史弹窗会关闭。[screens/redux/achievementspopup.lua:63](../../../../raw/current/scripts/screens/redux/achievementspopup.lua#L63-L65) [widgets/redux/quagmire_book.lua:38](../../../../raw/current/scripts/widgets/redux/quagmire_book.lua#L38-L40) [widgets/redux/quagmire_book.lua:87](../../../../raw/current/scripts/widgets/redux/quagmire_book.lua#L87-L90) [screens/redux/achievementspopup.lua:81](../../../../raw/current/scripts/screens/redux/achievementspopup.lua#L81-L86) [screens/redux/achievementspopup.lua:99](../../../../raw/current/scripts/screens/redux/achievementspopup.lua#L99-L100)

活动按钮另走 `OnFestivalEventButton`，受离线皮肤支持、在线状态和模组警告选择影响。进入活动屏后按活动选图鉴，旁边的图片和外链按钮另按锦标赛开关选择。此版 `Server_IsTournamentActive` 返回假，按这里的实现会取熔炉社区信息。[screens/redux/multiplayermainscreen.lua:777](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L777-L811) [screens/redux/multiplayermainscreen.lua:767](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L767-L773) [screens/redux/festivaleventscreen.lua:51](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L51-L73) [widgets/redux/festivaleventscreeninfo.lua:11](../../../../raw/current/scripts/widgets/redux/festivaleventscreeninfo.lua#L11-L22) [constants.lua:1206](../../../../raw/current/scripts/constants.lua#L1206-L1212)

### 局内界面和大厅结算分别看什么

| 宿主 | 挂载条件与结果 |
|---|---|
| 暴食 HUD | `TheNet:GetServerGameMode() == "quagmire"` 时，底部状态控件的 `SetGhostMode` 和 `ToggleCrafting` 是空方法，渴望显示另挂。玩家与 HUD 存在时，`ToggleMap` 会关闭已打开的地图屏，否则须有允许地图操作的玩家控制器才能打开食谱书。它沿用 `MapScreen` 名称，挂暴食图鉴。[widgets/controls.lua:204](../../../../raw/current/scripts/widgets/controls.lua#L204-L208) [widgets/statusdisplays_quagmire.lua:7](../../../../raw/current/scripts/widgets/statusdisplays_quagmire.lua#L7-L21) [widgets/controls.lua:1006](../../../../raw/current/scripts/widgets/controls.lua#L1006-L1015) [screens/quagmire_recipebookscreen.lua:8](../../../../raw/current/scripts/screens/quagmire_recipebookscreen.lua#L8-L10) [screens/quagmire_recipebookscreen.lua:28](../../../../raw/current/scripts/screens/quagmire_recipebookscreen.lua#L28) |
| 熔炉胜负提示 | 胜负变量更新或玩家激活时，`lavaarenaeventstate` 在状态值大于零、非专服且本地玩家有效时向世界发 `endofmatch`。HUD 监听该事件，胜利延迟 2.5 秒，其他情况延迟为零，执行时还没有弹窗才挂标题和正文控件。[components/lavaarenaeventstate.lua:62](../../../../raw/current/scripts/components/lavaarenaeventstate.lua#L62-L73) [screens/playerhud.lua:87](../../../../raw/current/scripts/screens/playerhud.lua#L87) [screens/playerhud.lua:460](../../../../raw/current/scripts/screens/playerhud.lua#L460-L468) [widgets/redux/endofmatchpopup.lua:16](../../../../raw/current/scripts/widgets/redux/endofmatchpopup.lua#L16-L21) |
| 大厅面板队列 | 先看 `GetGameModeProperty("lobbywaitforallplayers")`，世界设置优先，熔炉与暴食模式表均设为真。条件成立时，`Settings.match_results` 有本人 WXP 条目或 `mvp_cards` 为真值就加入结算面板。随后才检查关服锁，未锁且模式为 `lavaarena` 才追加熔炉图鉴。[gamemodes.lua:205](../../../../raw/current/scripts/gamemodes.lua#L205-L210) [gamemodes.lua:95](../../../../raw/current/scripts/gamemodes.lua#L95) [gamemodes.lua:130](../../../../raw/current/scripts/gamemodes.lua#L130) [screens/redux/lobbyscreen.lua:479](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L479-L491) [screens/redux/lobbyscreen.lua:380](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L380) |
| 大厅面板内容 | `WxpPanel` 在有 MVP 数据时创建卡片控件，列表非空才逐张构造。`WxpLobbyPanel` 在线才取本人结果，空表时回读活动 WXP。有 `match_xp` 时按 `TheItems` 的等级函数比较升级，处理后把本人结果改写为新经验和成就。此处是客户端显示与缓存处理，不能据此认定账号已获奖。[screens/redux/lobbyscreen.lua:57](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L57-L71) [widgets/mvploadingwidget.lua:56](../../../../raw/current/scripts/widgets/mvploadingwidget.lua#L56-L67) [widgets/redux/wxplobbypanel.lua:33](../../../../raw/current/scripts/widgets/redux/wxplobbypanel.lua#L33-L37) [widgets/redux/wxplobbypanel.lua:78](../../../../raw/current/scripts/widgets/redux/wxplobbypanel.lua#L78-L82) [widgets/redux/wxplobbypanel.lua:94](../../../../raw/current/scripts/widgets/redux/wxplobbypanel.lua#L94-L101) [wxputils.lua:31](../../../../raw/current/scripts/wxputils.lua#L31-L40) |

### 交易小店的五个小游戏屏

不支持离线皮肤时，前端离线或 `TheNet:IsOnlineMode()` 为假都会使主菜单拦下玩家总览入口。通过后，总览的交易按钮将当前屏和档案传给 `TradeScreen`。小店的 `OnUpdate` 单独检查 `TheFrontEnd:GetIsOfflineMode()`。前端离线时，若尚无 `sorry_popup` 就弹出离线提示，随后提前结束本次更新。确认提示后先关闭弹窗，再调用 `Quit` 退出小店。[screens/redux/multiplayermainscreen.lua:862](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L862-L873) [screens/redux/playersummaryscreen.lua:466](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L466-L471) [screens/tradescreen.lua:92](../../../../raw/current/scripts/screens/tradescreen.lua#L92-L97) [screens/tradescreen.lua:1222](../../../../raw/current/scripts/screens/tradescreen.lua#L1222-L1244) [screens/tradescreen.lua:831](../../../../raw/current/scripts/screens/tradescreen.lua#L831-L837)

动画控件收到点击且小店未在退出时，回调会淡出并转入对应游戏屏。手柄菜单复用这些点击回调，详见 [[reference/mechanisms/ui/special-interactions#修改交易小店的小游戏入口|交易小店菜单]]。[screens/tradescreen.lua:1343](../../../../raw/current/scripts/screens/tradescreen.lua#L1343-L1355)

乌鸦、小红鸟、雪鸟共用 `MiniGameTile`。格子启用且未标为已点击时，松开确认键经 `clickFn` 将格子索引交回屏幕处理。小乌鸦另用 `MazeGameTile` 显示迷宫，由屏幕处理方向键。[widgets/minigametile.lua:149](../../../../raw/current/scripts/widgets/minigametile.lua#L149-L159) [screens/crowgamescreen.lua:102](../../../../raw/current/scripts/screens/crowgamescreen.lua#L102-L105) [screens/redbirdgamescreen.lua:68](../../../../raw/current/scripts/screens/redbirdgamescreen.lua#L68-L72) [screens/snowbirdgamescreen.lua:83](../../../../raw/current/scripts/screens/snowbirdgamescreen.lua#L83-L87) [screens/crowkidgamescreen.lua:270](../../../../raw/current/scripts/screens/crowkidgamescreen.lua#L270-L273) [widgets/mazegametile.lua:25](../../../../raw/current/scripts/widgets/mazegametile.lua#L25-L33) [screens/crowkidgamescreen.lua:692](../../../../raw/current/scripts/screens/crowkidgamescreen.lua#L692-L713)

| 屏幕 | 调用物品服务的条件与参数 |
|---|---|
| 乌鸦 `CrowGameScreen` | 常规选格状态下没有剩余可用道具且棋盘无可走格时，`ReportCrowGame` 上传分数和移动次数。[screens/crowgamescreen.lua:931](../../../../raw/current/scripts/screens/crowgamescreen.lua#L931-L957) |
| 小乌鸦 `CrowKidGameScreen` | 刷新界面时，分数恰为 25 或 100 且对应标志尚未置位，先标记再用 `ReportCrowKidGame` 上传分数和步数。[screens/crowkidgamescreen.lua:580](../../../../raw/current/scripts/screens/crowkidgamescreen.lua#L580-L604) |
| 小红鸟 `RedbirdGameScreen` | 棋盘无可走格，且满足普通蛋至少 6 个、腐坏蛋至少 1 个两项中的任一项，才用 `ReportRedbirdGame` 上传分数和两类蛋的数量。[screens/redbirdgamescreen.lua:731](../../../../raw/current/scripts/screens/redbirdgamescreen.lua#L731-L751) [screens/redbirdgamescreen.lua:765](../../../../raw/current/scripts/screens/redbirdgamescreen.lua#L765-L774) |
| 雪鸟 `SnowbirdGameScreen` | `GS_REVIEWING` 中生命为零且分数至少 10 才用 `ReportSnowbirdGame` 上传分数。[screens/snowbirdgamescreen.lua:660](../../../../raw/current/scripts/screens/snowbirdgamescreen.lua#L660-L680) |

上报和展示礼物分两步。例如乌鸦屏在回调状态为 `REPORT_CROW_ACCEPTED` 时提供开礼物按钮，点击后用回传的 `item_type` 构造感谢弹窗。退出乌鸦屏另走 `Quit`，在淡回时清除移动格控件。[screens/crowgamescreen.lua:957](../../../../raw/current/scripts/screens/crowgamescreen.lua#L957-L982) [screens/crowgamescreen.lua:1064](../../../../raw/current/scripts/screens/crowgamescreen.lua#L1064-L1072)

猫浣熊屏 `KitcoonGameScreen` 处理的是档案中的宠物状态。主菜单也挂 `KitcoonPuppet`，但传入的交互开关为 `nil`。游戏屏启用交互，没有外观记录时显示名牌，点击未激活的玩偶会弹命名框。确认后回调把去掉首尾空白的名称写入 `Profile` 并启动玩偶。[screens/redux/multiplayermainscreen.lua:622](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L622) [screens/kitcoongamescreen.lua:46](../../../../raw/current/scripts/screens/kitcoongamescreen.lua#L46-L63) [widgets/kitcoonpuppet.lua:277](../../../../raw/current/scripts/widgets/kitcoonpuppet.lua#L277-L285) [widgets/kitcoonpuppet.lua:118](../../../../raw/current/scripts/widgets/kitcoonpuppet.lua#L118-L139) [screens/kitcoonnamepopup.lua:111](../../../../raw/current/scripts/screens/kitcoonnamepopup.lua#L111-L117)

- **喂食、休眠与清理**　食物按钮空闲且 `TryQueueEat` 成功才调度喂食，排队要求玩偶处于 `idle_loop` 且未休眠。睡袋在已有外观时切换休眠。点击粪便会通知玩偶和屏幕，消失动画结束后销毁控件。[widgets/kitcoonpuppet.lua:384](../../../../raw/current/scripts/widgets/kitcoonpuppet.lua#L384-L394) [widgets/kitcoonfood.lua:19](../../../../raw/current/scripts/widgets/kitcoonfood.lua#L19-L29) [widgets/kitcoonpouch.lua:21](../../../../raw/current/scripts/widgets/kitcoonpouch.lua#L21-L33) [widgets/kitcoonpoop.lua:24](../../../../raw/current/scripts/widgets/kitcoonpoop.lua#L24-L28) [widgets/kitcoonpoop.lua:41](../../../../raw/current/scripts/widgets/kitcoonpoop.lua#L41-L44)
- **更新与退出**　屏幕更新时，无外观记录则隐藏年龄，有记录则按休眠状态显示年龄或休眠提示。退出回调在玩偶活跃且未休眠时按剩余粪便扣减快乐值并写回档案。[screens/kitcoongamescreen.lua:104](../../../../raw/current/scripts/screens/kitcoongamescreen.lua#L104-L108) [screens/kitcoongamescreen.lua:115](../../../../raw/current/scripts/screens/kitcoongamescreen.lua#L115-L134) [widgets/kitcoonpuppet.lua:413](../../../../raw/current/scripts/widgets/kitcoonpuppet.lua#L413-L422)

## 常见陷阱与限制

- **旧制作栏的动态加载**　`Controls` 引入旧 `CraftTabs`，实际挂载 Redux 制作菜单并让旧字段指向它。旧链经 `MouseCrafting` 加载 `Crafting`，后者在加载时按暴食模式拼接 `_quagmire` 选择格子背景，不能靠完整文件名判断零引用。旧 `CraftSlot` 构造时记下模式，首次启用弹窗才选择暴食配方提示，刷新会读取建造者副本。[widgets/controls.lua:15](../../../../raw/current/scripts/widgets/controls.lua#L15-L16) [widgets/controls.lua:301](../../../../raw/current/scripts/widgets/controls.lua#L301-L306) [widgets/crafttabs.lua:9](../../../../raw/current/scripts/widgets/crafttabs.lua#L9-L11) [widgets/mousecrafting.lua:9](../../../../raw/current/scripts/widgets/mousecrafting.lua#L9-L15) [widgets/crafting.lua:8](../../../../raw/current/scripts/widgets/crafting.lua#L8) [widgets/crafting.lua:19](../../../../raw/current/scripts/widgets/crafting.lua#L19) [widgets/tilebg_quagmire.lua:13](../../../../raw/current/scripts/widgets/tilebg_quagmire.lua#L13-L19) [widgets/craftslot.lua:22](../../../../raw/current/scripts/widgets/craftslot.lua#L22) [widgets/craftslot.lua:29](../../../../raw/current/scripts/widgets/craftslot.lua#L29-L33) [widgets/quagmire_recipepopup.lua:98](../../../../raw/current/scripts/widgets/quagmire_recipepopup.lua#L98-L110)
- **旧 XP 表与 WXP**　`progressionconstants.lua` 返回按天算 XP、按等级取角色奖励等函数。在本快照 `scripts/**/*.lua` 文本中按模块名和七个导出函数名忽略大小写检索，并检查含 `progression` 的加载语句，未见其他文件直接引用该模块或这些函数。WXP 换算看 `wxputils` 对 `TheItems` 的调用。[progressionconstants.lua:35](../../../../raw/current/scripts/progressionconstants.lua#L35-L42) [progressionconstants.lua:54](../../../../raw/current/scripts/progressionconstants.lua#L54-L64) [progressionconstants.lua:70](../../../../raw/current/scripts/progressionconstants.lua#L70-L96) [wxputils.lua:31](../../../../raw/current/scripts/wxputils.lua#L31-L36)

## 验证记录

- 2026-12-12 按 Steam build 26797476 核对节日入口、历史查询、HUD 与大厅分支、小游戏挂载及上报调用。
- 未覆盖引擎内加载、任意动态拼名、活动服务可用性及奖励实际到账。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/boundaries/index|非玩法与源码边界]]。
