---
title: 用户指令的权限、节流与投票结算
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查暂停菜单和玩家状态屏怎样选择指令，区分直接执行、投票、回调限额与掷骰冷却，追到手柄投票和主分片结算。
aliases: [用户指令, 斜线命令, UserCommandPickerScreen, UserCommands, 投票踢人, 投票回档, 掷骰子冷却, ControllerVoteScreen, worldvoter, playervoter]
tags: [mechanism, ui, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - builtinusercommands.lua
  - components/playervoter.lua
  - components/worldvoter.lua
  - gamelogic.lua
  - languages/chinese_s.po
  - mainfunctions.lua
  - networking.lua
  - prefabs/player_common.lua
  - prefabs/world_network.lua
  - screens/chatinputscreen.lua
  - screens/controllervotescreen.lua
  - screens/playerhud.lua
  - screens/playerstatusscreen.lua
  - screens/redux/pausescreen.lua
  - screens/redux/usercommandpickerscreen.lua
  - screens/usercommandpickerscreen.lua
  - shardnetworking.lua
  - tuning.lua
  - update.lua
  - usercommands.lua
  - voteutil.lua
  - widgets/controls.lua
  - widgets/votedialog.lua
  - widgets/wheel.lua
  - widgets/widget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 用户指令的权限、节流与投票结算

## 快速判断

- **按钮缺失**先查入口。Redux 暂停菜单传空目标打开服务器操作，玩家状态屏传目标用户 ID。两处都加载 Redux 选择屏，`kick`、`ban` 在玩家行另有按钮。[screens/redux/pausescreen.lua:10](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L10) [screens/redux/pausescreen.lua:89-93](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L89-L93) [screens/playerstatusscreen.lua:9](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L9) [screens/playerstatusscreen.lua:568-586](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L568-L586) [screens/playerstatusscreen.lua:823-827](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L823-L827)
- **按钮可见却不能执行**查 `getexectype`。菜单查询排除 `INVALID`，仍可包含 `DISABLED` 或 `DENY`。满足直接执行权限时先返回 `ALLOW`，带投票配置的指令也可能不发起投票。[usercommands.lua:258-279](../../../../raw/current/scripts/usercommands.lua#L258-L279) [usercommands.lua:500-509](../../../../raw/current/scripts/usercommands.lua#L500-L509)
- **点了以后没立刻生效**先分清本地排队、向服务器发送指令和发起投票。客户端确认框的确定回调会重进执行判定，投票通过则从结算函数直接调用回调。[usercommands.lua:316-344](../../../../raw/current/scripts/usercommands.lua#L316-L344) [usercommands.lua:466-477](../../../../raw/current/scripts/usercommands.lua#L466-L477)

## 关键流程

### 菜单和斜线如何进入同一套判定

游戏逻辑加载 `usercommands` 和内建注册表。内建 `AddUserCommand` 按名称的小哈希登记，别名项指向主名。查找先查模组表再查内建表，解析别名。默认显示名可取 `STRINGS.UI.BUILTINCOMMANDS` 下对应大写键。[gamelogic.lua:15-17](../../../../raw/current/scripts/gamelogic.lua#L15-L17) [usercommands.lua:516-526](../../../../raw/current/scripts/usercommands.lua#L516-L526) [usercommands.lua:112-131](../../../../raw/current/scripts/usercommands.lua#L112-L131) [usercommands.lua:99-105](../../../../raw/current/scripts/usercommands.lua#L99-L105) [usercommands.lua:191-193](../../../../raw/current/scripts/usercommands.lua#L191-L193)

| 入口 | 实际行为 |
|---|---|
| 暂停菜单 | 有服务器操作才加按钮，点下隐藏暂停屏，选择屏销毁回调再显示。[screens/redux/pausescreen.lua:89-93](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L89-L93) [screens/redux/usercommandpickerscreen.lua:159-163](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L159-L163) |
| 玩家状态屏 | 非专用服占位行才检查踢出和封禁入口，封禁还受 `BAN_ENABLED` 限制。有其他用户操作才显示额外入口。[screens/playerstatusscreen.lua:696-707](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L696-L707) [screens/playerstatusscreen.lua:762-774](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L762-L774) |
| 指令轮盘 | `Controls` 另将用户指令项绑定到无目标的 Redux 选择屏。轮盘按项调用 `execute`，该项没有返回真值，随后执行关轮盘回调。[widgets/controls.lua:42](../../../../raw/current/scripts/widgets/controls.lua#L42) [widgets/controls.lua:323-325](../../../../raw/current/scripts/widgets/controls.lua#L323-L325) [widgets/controls.lua:396](../../../../raw/current/scripts/widgets/controls.lua#L396) [widgets/controls.lua:1175-1176](../../../../raw/current/scripts/widgets/controls.lua#L1175-L1176) [widgets/controls.lua:1186](../../../../raw/current/scripts/widgets/controls.lua#L1186) [widgets/wheel.lua:108-116](../../../../raw/current/scripts/widgets/wheel.lua#L108-L116) |
| 两版选择屏 | 均按目标有无取用户或服务器操作并去掉 `kick`、`ban`。本版 Lua 直接导入命中均为 Redux。旧版按显示名排，Redux 优先 `menusort`，同值比显示名。[screens/usercommandpickerscreen.lua:142-155](../../../../raw/current/scripts/screens/usercommandpickerscreen.lua#L142-L155) [screens/redux/usercommandpickerscreen.lua:166-178](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L166-L178) |
| 游戏内斜线 | 输入屏去斜线后交 `RunTextUserCommand`。按空格拆分，缺少必填项或用户菜单目标解析失败会中止。多余词合到 `params.rest`。菜单则直接传参数表，两者通过访问检查后进入 `runcommand`。[screens/chatinputscreen.lua:162-172](../../../../raw/current/scripts/screens/chatinputscreen.lua#L162-L172) [usercommands.lua:134-175](../../../../raw/current/scripts/usercommands.lua#L134-L175) [usercommands.lua:404-429](../../../../raw/current/scripts/usercommands.lua#L404-L429) |

Redux 屏按初始动作建按钮，滚动列表作为默认焦点，获焦显示说明，点击先弹出再按名称查动作。普通动作只在有目标时填 `user`。`toggle_servername` 另走偏好切换。刷新间隔设为 0.5 秒，按名称匹配已有按钮，区分命令禁用、已有投票、发起受限等悬停原因。手柄首次找到可用项才强制聚焦。淡出值大于零或刷新后无动作会弹屏。动态增减候选时，别把刷新按钮状态当成重建按钮集合。[screens/redux/usercommandpickerscreen.lua:52](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L52) [screens/redux/usercommandpickerscreen.lua:61-93](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L61-L93) [screens/redux/usercommandpickerscreen.lua:107-108](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L107-L108) [screens/redux/usercommandpickerscreen.lua:245-264](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L245-L264) [screens/redux/usercommandpickerscreen.lua:10](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L10) [screens/redux/usercommandpickerscreen.lua:268-283](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L268-L283) [screens/redux/usercommandpickerscreen.lua:194-241](../../../../raw/current/scripts/screens/redux/usercommandpickerscreen.lua#L194-L241)

### 权限先后与投票资格

1. `params.user` 先转客户端 ID。优先合法列表序号，再按用户 ID、区分大小写的名字、忽略大小写的名字匹配。专用服会跳过带 `performance` 的主机记录。提供用户却无法解析会中止。[usercommands.lua:592-654](../../../../raw/current/scripts/usercommands.lua#L592-L654) [usercommands.lua:663-665](../../../../raw/current/scripts/usercommands.lua#L663-L665) [usercommands.lua:282-289](../../../../raw/current/scripts/usercommands.lua#L282-L289)
2. 用户菜单有目标时先拒绝缺失目标、未允许的管理员或自己。访问谓词失败为 `INVALID`，启动谓词失败为 `DISABLED`。随后比较等级，管理员 3、管理者 `MODERATOR` 2，普通用户是否取 1 还看客户端记录与发起限制。普通权限指令按是否带投票取 1 或 0。[usercommands.lua:195-209](../../../../raw/current/scripts/usercommands.lua#L195-L209) [usercommands.lua:258-272](../../../../raw/current/scripts/usercommands.lua#L258-L272)
3. 等级不足时，需要指令支持投票、世界投票器启用且调用者有玩家投票器，否则无效。已有投票、发起人受限或人数等检查失败为 `DENY`，余下返回 `VOTE`。主分片初始化时默认投票开关开启或开发分支才在这里将启用位置真。[usercommands.lua:273-279](../../../../raw/current/scripts/usercommands.lua#L273-L279) [components/worldvoter.lua:491-497](../../../../raw/current/scripts/components/worldvoter.lua#L491-L497) [components/worldvoter.lua:509-515](../../../../raw/current/scripts/components/worldvoter.lua#L509-L515)
4. 以「踢」为例，`kick` 要求 `MODERATOR`，需确认，禁止自己与管理员目标。走投票时最少通过票数为 3，因排除目标，发起人数检查至少要 4 人，专用服按客户端表长度减一。发起人 `playerage` 达 20 天即可过年龄检查，低于 20 但无人比他更老也可通过，包括并列最高。内建额外检查直接通过。[languages/chinese_s.po:427675-427677](../../../../raw/current/scripts/languages/chinese_s.po#L427675-L427677) [builtinusercommands.lua:127-149](../../../../raw/current/scripts/builtinusercommands.lua#L127-L149) [usercommands.lua:212-255](../../../../raw/current/scripts/usercommands.lua#L212-L255) [screens/playerstatusscreen.lua:663](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L663) [voteutil.lua:81-82](../../../../raw/current/scripts/voteutil.lua#L81-L82)

### 直接执行在哪一端排队

客户端 `ALLOW` 分支把 `localfn` 排入本地队列。有 `serverfn` 则另行把主名与声明参数拼成文本发送，遇缺失参数停止，不附加 `rest`。服务器 `Networking_SlashCmd` 从实体或用户记录找调用者，再按文本路径以 `onserver=true` 处理，通过直接执行判定才排 `serverfn`。[usercommands.lua:334-344](../../../../raw/current/scripts/usercommands.lua#L334-L344) [usercommands.lua:178-188](../../../../raw/current/scripts/usercommands.lua#L178-L188) [networking.lua:24-28](../../../../raw/current/scripts/networking.lua#L24-L28) [usercommands.lua:418-429](../../../../raw/current/scripts/usercommands.lua#L418-L429)

`queuelocalcommandexec` 优先用调用者 ID，回退到参数目标 ID 或 `unknown`。同一键在本轮最多入队 10 个回调，超额丢弃并只警告一次。`WallUpdate` 处理 RPC 队列后调 `HandleUserCmdQueue`，有任务时按顺序执行，随后清空队列、计数与警告表。这个上限约束入队，不能当成每秒发包数。[usercommands.lua:14-47](../../../../raw/current/scripts/usercommands.lua#L14-L47) [update.lua:33-45](../../../../raw/current/scripts/update.lua#L33-L45)

### 从发起投票到结算

**发起**。客户端走 `VOTE` 时向 `TheNet:StartVote` 交指令哈希和目标 ID。Lua 另一端的 `Shard_StartVote` 在主分片向世界发 `ms_startvote`。世界网络实体的 `worldvoter` 在主分片监听开始、停止、收票事件。它会挡已有对话数据和受限发起人，取发起人客户端记录调 `CanUserStartVote`。这个函数检查指令支持投票并复查发起条件，其范围小于客户端的整套 `getexectype`。[usercommands.lua:329-333](../../../../raw/current/scripts/usercommands.lua#L329-L333) [shardnetworking.lua:165-187](../../../../raw/current/scripts/shardnetworking.lua#L165-L187) [prefabs/world_network.lua:61](../../../../raw/current/scripts/prefabs/world_network.lua#L61) [components/worldvoter.lua:457-474](../../../../raw/current/scripts/components/worldvoter.lua#L457-L474) [components/worldvoter.lua:322-337](../../../../raw/current/scripts/components/worldvoter.lua#L322-L337) [usercommands.lua:396-401](../../../../raw/current/scripts/usercommands.lua#L396-L401)

**名单与同步**。启动成功按指令超时或默认值设置倒计时，上限 255。遍历客户端表初始化待投状态，专用服跳过主机占位，`kick` 目标标为不能投。主分片推送选民表并刷新选项计数和玩家选择，倒计时与选项计数各有网络变量。客户端监听倒计时变化以显示或撤下对话框，票数可见时才发票数更新事件。[components/worldvoter.lua:338-352](../../../../raw/current/scripts/components/worldvoter.lua#L338-L352) [components/worldvoter.lua:205-214](../../../../raw/current/scripts/components/worldvoter.lua#L205-L214) [components/worldvoter.lua:169-172](../../../../raw/current/scripts/components/worldvoter.lua#L169-L172) [components/worldvoter.lua:181-196](../../../../raw/current/scripts/components/worldvoter.lua#L181-L196) [components/worldvoter.lua:60-67](../../../../raw/current/scripts/components/worldvoter.lua#L60-L67) [components/worldvoter.lua:449-453](../../../../raw/current/scripts/components/worldvoter.lua#L449-L453) [components/worldvoter.lua:484](../../../../raw/current/scripts/components/worldvoter.lua#L484) [components/worldvoter.lua:291-305](../../../../raw/current/scripts/components/worldvoter.lua#L291-L305) [components/worldvoter.lua:135-156](../../../../raw/current/scripts/components/worldvoter.lua#L135-L156)

**提交**。本地玩家或主模拟端在设定归属且还没有控制器时添加 `playervoter`。HUD 按钮需投票已开始、面板就位且有玩家投票器。`SubmitVote` 检查选项范围与 `classified` 待投值，先派发本地选择变化、排 3 秒刷新，再调 `TheNet:Vote`。收到 `voteselectiondirty` 会重新读取并取消待刷新任务，移除组件时也清任务。主分片收票只接受名册中待投者和有效选项。[prefabs/player_common.lua:1019-1026](../../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1026) [widgets/votedialog.lua:83-89](../../../../raw/current/scripts/widgets/votedialog.lua#L83-L89) [components/playervoter.lua:1-5](../../../../raw/current/scripts/components/playervoter.lua#L1-L5) [components/playervoter.lua:74-83](../../../../raw/current/scripts/components/playervoter.lua#L74-L83) [components/playervoter.lua:21-35](../../../../raw/current/scripts/components/playervoter.lua#L21-L35) [components/playervoter.lua:40-67](../../../../raw/current/scripts/components/playervoter.lua#L40-L67) [components/worldvoter.lua:363-370](../../../../raw/current/scripts/components/worldvoter.lua#L363-L370)

**结算**。票未齐且未超时就等。提前收齐会设置 2 秒延时，倒计时先到零仍可先结算。主分片先保存目标参数，取消倒计时并隐藏投票框，再调用 `FinishVote`。以 `kick` 的默认是非选项为例，允许未投票，第一项需独占最高且至少 3 票。3 比 2 可通过，3 比 3 或 2 比 0 均不通过。通过后写入获胜选项和票数，公告后以空调用者执行定义的回调。[components/worldvoter.lua:21-30](../../../../raw/current/scripts/components/worldvoter.lua#L21-L30) [components/worldvoter.lua:117-119](../../../../raw/current/scripts/components/worldvoter.lua#L117-L119) [components/worldvoter.lua:394-420](../../../../raw/current/scripts/components/worldvoter.lua#L394-L420) [components/worldvoter.lua:547-561](../../../../raw/current/scripts/components/worldvoter.lua#L547-L561) [components/worldvoter.lua:269-288](../../../../raw/current/scripts/components/worldvoter.lua#L269-L288) [voteutil.lua:33-44](../../../../raw/current/scripts/voteutil.lua#L33-L44) [voteutil.lua:54-60](../../../../raw/current/scripts/voteutil.lua#L54-L60) [usercommands.lua:440-477](../../../../raw/current/scripts/usercommands.lua#L440-L477) [builtinusercommands.lua:139-154](../../../../raw/current/scripts/builtinusercommands.lua#L139-L154)

## 典型接入

### 手柄投票提示消失或退出后丢面板

- `Controls` 在非分屏时把 `VoteDialog` 挂在右上角。控件的 `inst` 从世界接显示、隐藏、计时与票数，从玩家接 `playervotechanged`。检查键按下时，HUD 先检查 `IsPlayerInfoPopUpOpen()` 等条件，再让投票框判断。手柄模式、可投、面板就位、缩放和提示等待结束、可见且 `IsPlayerAvatarPopUpOpen()` 返回假等条件都要满足。可执行的检查动作也可能压掉提示。注意这两个 HUD 查询使用的字段与信息屏实际保存的字段不同，见 [[reference/mechanisms/ui/player-list-and-console#常见陷阱与限制|HUD 开关字段]]。[widgets/controls.lua:137-138](../../../../raw/current/scripts/widgets/controls.lua#L137-L138) [widgets/controls.lua:197-205](../../../../raw/current/scripts/widgets/controls.lua#L197-L205) [widgets/controls.lua:223-224](../../../../raw/current/scripts/widgets/controls.lua#L223-L224) [widgets/votedialog.lua:110-114](../../../../raw/current/scripts/widgets/votedialog.lua#L110-L114) [screens/playerhud.lua:1446-1456](../../../../raw/current/scripts/screens/playerhud.lua#L1446-L1456) [widgets/votedialog.lua:219-239](../../../../raw/current/scripts/widgets/votedialog.lua#L219-L239)
- 提示可见时打开 `ControllerVoteScreen`，借走原投票框的 `root`，缩放完成后选上次有效按钮或首项。新屏从 HUD 实例听尺寸变化，从世界听隐藏。关闭时先清按钮焦点回调、销毁提示，再把根节点交还并清屏引用，最后弹屏。改造时用取消和世界结束投票两条路径检查归还顺序，避免弹屏销毁仍借用的子树。[widgets/votedialog.lua:341-346](../../../../raw/current/scripts/widgets/votedialog.lua#L341-L346) [widgets/votedialog.lua:359-388](../../../../raw/current/scripts/widgets/votedialog.lua#L359-L388) [screens/controllervotescreen.lua:36-62](../../../../raw/current/scripts/screens/controllervotescreen.lua#L36-L62) [screens/controllervotescreen.lua:65-91](../../../../raw/current/scripts/screens/controllervotescreen.lua#L65-L91) [widgets/widget.lua:300-308](../../../../raw/current/scripts/widgets/widget.lua#L300-L308) [widgets/votedialog.lua:405-409](../../../../raw/current/scripts/widgets/votedialog.lua#L405-L409) [widgets/widget.lua:325-333](../../../../raw/current/scripts/widgets/widget.lua#L325-L333)

## 常见陷阱与限制

- **「掷骰子」有独立冷却**。`roll` 的启动检查与本地回调都要求游戏时间严格超过截止值，未设时与 0 比。主分片的 `Shard_OnDiceRollRequest` 另按用户记账，超过截止值才清旧记录。两处均用 30 秒配置。结果公告另经 `Networking_RollAnnouncement`。[languages/chinese_s.po:427755-427757](../../../../raw/current/scripts/languages/chinese_s.po#L427755-L427757) [builtinusercommands.lua:205-241](../../../../raw/current/scripts/builtinusercommands.lua#L205-L241) [mainfunctions.lua:590-593](../../../../raw/current/scripts/mainfunctions.lua#L590-L593) [shardnetworking.lua:194-217](../../../../raw/current/scripts/shardnetworking.lua#L194-L217) [tuning.lua:3594](../../../../raw/current/scripts/tuning.lua#L3594) [networking.lua:135-136](../../../../raw/current/scripts/networking.lua#L135-L136)
- **投票结束也会限制再发起**。失败或被停止时给发起人配置 30 秒限制，成功配置为 0，只有正时长才排解除任务。此限制与已经投过某一票分开。[components/worldvoter.lua:358-360](../../../../raw/current/scripts/components/worldvoter.lua#L358-L360) [components/worldvoter.lua:417-420](../../../../raw/current/scripts/components/worldvoter.lua#L417-L420) [components/worldvoter.lua:223-236](../../../../raw/current/scripts/components/worldvoter.lua#L223-L236) [components/worldvoter.lua:258-262](../../../../raw/current/scripts/components/worldvoter.lua#L258-L262) [tuning.lua:3588-3590](../../../../raw/current/scripts/tuning.lua#L3588-L3590)
- **投票不会带回原来的回档次数**。「回档」的直接执行可携带 `numsaves`，发起投票时只送哈希和目标，结算用目标 ID 与名字重建参数。服务器回调延迟 5 秒，在主模拟端发回档请求，缺次数时传 `nil`。[languages/chinese_s.po:427765-427767](../../../../raw/current/scripts/languages/chinese_s.po#L427765-L427767) [builtinusercommands.lua:246-256](../../../../raw/current/scripts/builtinusercommands.lua#L246-L256) [builtinusercommands.lua:268-281](../../../../raw/current/scripts/builtinusercommands.lua#L268-L281) [usercommands.lua:329-333](../../../../raw/current/scripts/usercommands.lua#L329-L333) [components/worldvoter.lua:413-418](../../../../raw/current/scripts/components/worldvoter.lua#L413-L418)

## 验证记录

- 源码审阅覆盖菜单、指令解析、队列、掷骰、踢出与回档分支、投票界面和主分片收票结算。
- 未核原生网络内部调度、跨分片全链路、实际回档结果及所有内建指令。
- 未运行游戏。

相关页见 [[reference/mechanisms/ui/chat-input-and-queues|聊天输入与消息队列]]、[[reference/mechanisms/ui/player-list-and-console|玩家列表、头像与控制台历史]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
