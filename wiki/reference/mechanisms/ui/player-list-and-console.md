---
title: 玩家列表、头像弹窗与控制台历史
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 区分服务器浏览快照、选人大厅和游戏内玩家状态屏，定位头像页切换、控制台上下键回看和开发分支的历史列表。
aliases: [玩家列表, 大厅静音, 查看玩家资料, PlayerList, ViewPlayersModalScreen, PlayerAvatarPopup, PlayerAvatarPortrait, 控制台历史, ConsoleHistoryWidget, 远程执行]
tags: [mechanism, ui, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - components/playeravatardata.lua
  - consolescreensettings.lua
  - frontend.lua
  - gamelogic.lua
  - languages/chinese_s.po
  - mainfunctions.lua
  - screens/consolescreen.lua
  - screens/lobbyscreen.lua
  - screens/playerhud.lua
  - screens/playerinfopopupscreen.lua
  - screens/playerstatusscreen.lua
  - screens/redux/lobbyscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/serverlistingscreen.lua
  - screens/serverlistingscreen.lua
  - screens/viewplayersmodalscreen.lua
  - skinsutils.lua
  - widgets/button.lua
  - widgets/consolehistorywidget.lua
  - widgets/playeravatarpopup.lua
  - widgets/playerlist.lua
  - widgets/redux/chatsidebar.lua
  - widgets/redux/playeravatarportrait.lua
  - widgets/redux/playerlist.lua
  - widgets/redux/templates.lua
  - widgets/truescrolllist.lua
  - widgets/widget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 玩家列表、头像弹窗与控制台历史

## 快速判断

- **加入前看玩家**。Redux 多人主菜单把服务器列表类交给在线页面入口。查看玩家按钮从选中服务器拿数据，弹出共用的 `ViewPlayersModalScreen`。[screens/redux/multiplayermainscreen.lua:18](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L18) [screens/redux/multiplayermainscreen.lua:859](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L859) [screens/redux/serverlistingscreen.lua:15](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L15) [screens/redux/serverlistingscreen.lua:2238](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L2238) [screens/redux/serverlistingscreen.lua:607-611](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L607-L611)
- **选人大厅看谁在线**。恢复加载失败时进入 Redux 大厅，侧栏挂 Redux `PlayerList`，定时重取客户端表。游戏内玩家状态屏由 HUD 单独创建并复用，查看玩家时可进一步打开信息屏。[mainfunctions.lua:2079-2087](../../../../raw/current/scripts/mainfunctions.lua#L2079-L2087) [screens/redux/lobbyscreen.lua:511](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L511) [widgets/redux/chatsidebar.lua:3-4](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L3-L4) [widgets/redux/chatsidebar.lua:29-31](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L29-L31) [widgets/redux/playerlist.lua:443-466](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L443-L466) [screens/playerhud.lua:1406-1415](../../../../raw/current/scripts/screens/playerhud.lua#L1406-L1415) [screens/playerstatusscreen.lua:684-690](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L684-L690)
- **控制台能翻记录但没有列表**。控制台屏的上下键处理会取历史。可视 `ConsoleHistoryWidget` 只在 `BRANCH == "dev"` 时作为编辑框的子控件创建。[screens/consolescreen.lua:111-145](../../../../raw/current/scripts/screens/consolescreen.lua#L111-L145) [screens/consolescreen.lua:312-317](../../../../raw/current/scripts/screens/consolescreen.lua#L312-L317)

## 关键流程

### 浏览服务器时的名单从哪里来

Redux 服务器列表在存在选中项、未缓存且 `players_data` 非空时尝试解析，转换颜色并缓存。解析调用失败或无结果会缓存 `false`，读取时不返回名单。只有表能打开弹窗。旧服务器列表模块也导入同一弹窗，其打开条件写的是结果非 `nil`。[screens/redux/serverlistingscreen.lua:678-704](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L678-L704) [screens/redux/serverlistingscreen.lua:607-611](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L607-L611) [screens/serverlistingscreen.lua:23](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L23) [screens/serverlistingscreen.lua:493-497](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L493-L497)

弹窗按传入表长度显示人数，容量缺省显示问号。它逐项创建行，名字走姓名过滤，行控件装入 `ScrollableList`。平台 ID 有效才把焦点转给档案按钮，PS4 另隐藏该按钮。空表时隐藏列表，默认焦点转给对话框操作区。手柄模式不建确定按钮，未被基类处理的取消松键会弹屏。这里展示传入时的名单，排查数据陈旧要先看服务器列表缓存。[screens/viewplayersmodalscreen.lua:9-18](../../../../raw/current/scripts/screens/viewplayersmodalscreen.lua#L9-L18) [screens/viewplayersmodalscreen.lua:20-45](../../../../raw/current/scripts/screens/viewplayersmodalscreen.lua#L20-L45) [screens/viewplayersmodalscreen.lua:109-116](../../../../raw/current/scripts/screens/viewplayersmodalscreen.lua#L109-L116) [screens/viewplayersmodalscreen.lua:143-165](../../../../raw/current/scripts/screens/viewplayersmodalscreen.lua#L143-L165) [screens/viewplayersmodalscreen.lua:168-196](../../../../raw/current/scripts/screens/viewplayersmodalscreen.lua#L168-L196)

### 大厅「玩家」列表如何复用行

1. `ChatSidebar` 先建列表再建聊天框，后续把列表向下的焦点接到聊天框，向上反向接回。Redux 大厅位于栈顶时，`OnUpdate` 按 0.25 秒间隔刷新侧栏，侧栏 `Refresh` 调列表刷新。[widgets/redux/chatsidebar.lua:29-31](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L29-L31) [widgets/redux/chatsidebar.lua:152-163](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L152-L163) [frontend.lua:765-767](../../../../raw/current/scripts/frontend.lua#L765-L767) [screens/redux/lobbyscreen.lua:25](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L25) [screens/redux/lobbyscreen.lua:758-764](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L758-L764)
2. 客户端表为空值则给空表，玩家托管时直接返回。非玩家托管时从所得表移除第一个带 `performance` 的记录。刷新重设数据及人数，最大人数来自 `GetServerMaxPlayers`。标题的 `LOBBYSCREEN.PLAYERLIST` 译为「玩家」。[widgets/redux/playerlist.lua:392-395](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L392-L395) [languages/chinese_s.po:436455-436457](../../../../raw/current/scripts/languages/chinese_s.po#L436455-L436457) [widgets/redux/playerlist.lua:443-466](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L443-L466)
3. 初次构建用单列、6 个可见行的 `ScrollingGrid`，指定 `UpdatePlayerListing` 为应用函数。模板把它交给 `TrueScrollList`，`SetItemsData` 重算边界并刷新已有行。更新时先重绑 `userid`，空行清掉对应标志，角色取非空 `prefab`，再退到 `lobbycharacter`。[widgets/redux/playerlist.lua:15-30](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L15-L30) [widgets/redux/playerlist.lua:413-440](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L413-L440) [widgets/redux/templates.lua:2048-2066](../../../../raw/current/scripts/widgets/redux/templates.lua#L2048-L2066) [widgets/truescrolllist.lua:286-299](../../../../raw/current/scripts/widgets/truescrolllist.lua#L286-L299) [widgets/truescrolllist.lua:456-464](../../../../raw/current/scripts/widgets/truescrolllist.lua#L456-L464) [widgets/redux/playerlist.lua:264-307](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L264-L307)
4. 档案按钮对空行、本人或无效平台 ID 隐藏，点击走 `ViewNetProfile`。静音按钮另看空行和本人。有用户 ID 时点击切换状态并调 `SetPlayerMuted`，刷新从 `data.muted` 重读。未静音时图标实例会立即取语音状态，并在没有任务时按 1 秒周期更新。静音或禁用会取消任务。[widgets/redux/playerlist.lua:309-345](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L309-L345) [widgets/redux/playerlist.lua:190-230](../../../../raw/current/scripts/widgets/redux/playerlist.lua#L190-L230) [languages/chinese_s.po:441880-441882](../../../../raw/current/scripts/languages/chinese_s.po#L441880-L441882) [languages/chinese_s.po:441930-441932](../../../../raw/current/scripts/languages/chinese_s.po#L441930-L441932)

旧 `screens/lobbyscreen` 模块把另一份 `PlayerList` 建在 `sidebar_root`，使用 4 个行控件与 `ScrollableList`。刷新比较人数、同一位置的用户 ID 及主机标记，变化时重走 `BuildPlayerList`，已有滚动列表则换数据。未变化时按身份匹配，更新角色徽章和名字。这套比较条件不控制 Redux 侧栏。[screens/lobbyscreen.lua:14](../../../../raw/current/scripts/screens/lobbyscreen.lua#L14) [screens/lobbyscreen.lua:350](../../../../raw/current/scripts/screens/lobbyscreen.lua#L350) [screens/lobbyscreen.lua:895-906](../../../../raw/current/scripts/screens/lobbyscreen.lua#L895-L906) [widgets/playerlist.lua:378-398](../../../../raw/current/scripts/widgets/playerlist.lua#L378-L398) [widgets/playerlist.lua:420-445](../../../../raw/current/scripts/widgets/playerlist.lua#L420-L445)

### 从游戏内状态屏打开头像

- HUD 在没有缓存时建 `PlayerStatusScreen`。激活重新初始化并让列表获焦，按 0.5 秒间隔检查客户端表，人数或身份变化时重建。失活逐行停用静音图标任务，解除自动暂停。`OnDestroy` 覆盖了默认销毁，清焦点、停止跟鼠标并隐藏，保留屏幕供下次使用。[screens/playerhud.lua:1406-1415](../../../../raw/current/scripts/screens/playerhud.lua#L1406-L1415) [screens/playerstatusscreen.lua:41-80](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L41-L80) [screens/playerstatusscreen.lua:138-167](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L138-L167) [screens/playerstatusscreen.lua:503-509](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L503-L509)
- 行内查看按钮先弹出状态屏，再带名字和客户端记录调 HUD。若已有换装弹窗，切换方法先关它并结束此次处理。普通路径进入 `OpenPlayerInfoScreen`，先关旧信息屏。带 `dressable` 标签的目标实例分流到 HUD 右侧换装控件，其余创建 `PlayerInfoPopupScreen`，暂停屏打开时插到栈顶下方，否则正常压栈。[screens/playerstatusscreen.lua:686-690](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L686-L690) [screens/playerhud.lua:449-456](../../../../raw/current/scripts/screens/playerhud.lua#L449-L456) [screens/playerhud.lua:721-740](../../../../raw/current/scripts/screens/playerhud.lua#L721-L740) [screens/playerhud.lua:473-478](../../../../raw/current/scripts/screens/playerhud.lua#L473-L478)
- 信息屏缺外部数据时取拥有者的 `playeravatardata:GetData()`。该组件没有自带数据时查询用户记录。空角色名解析为 `notselected`，直接建头像页。其余若实例或数据对应的角色有技能树定义，会先建技能树。切标签时销毁另一页，再在 `root` 下创建新页。退出信息屏会撤销镜头偏移、解除自动暂停并关闭 `PLAYERINFO`。[screens/playerinfopopupscreen.lua:12-19](../../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L12-L19) [components/playeravatardata.lua:103-109](../../../../raw/current/scripts/components/playeravatardata.lua#L103-L109) [screens/playerinfopopupscreen.lua:41-58](../../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L41-L58) [screens/playerinfopopupscreen.lua:141-164](../../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L141-L164) [screens/playerinfopopupscreen.lua:166-191](../../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L166-L191) [screens/playerinfopopupscreen.lua:208-222](../../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L208-L222)
- `PlayerAvatarPopup` 是控件。构造执行 `SetPlayer`，先布局再填数据。非 `notselected` 才创建 Redux `PlayerAvatarPortrait`。数据转换返回基础皮肤、衣物表、头像背景、徽章和活动等级。肖像控件收到空串或 `random` 时显示徽章并隐藏模型，其他角色换肤并显示模型。无用户 ID 时外层还会隐藏装饰框和等级。[widgets/playeravatarpopup.lua:9](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L9) [widgets/playeravatarpopup.lua:19-38](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L19-L38) [widgets/playeravatarpopup.lua:49-87](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L49-L87) [widgets/playeravatarpopup.lua:219-229](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L219-L229) [skinsutils.lua:1612-1623](../../../../raw/current/scripts/skinsutils.lua#L1612-L1623) [widgets/redux/playeravatarportrait.lua:96-127](../../../../raw/current/scripts/widgets/redux/playeravatarportrait.lua#L96-L127) [widgets/redux/playeravatarportrait.lua:56-59](../../../../raw/current/scripts/widgets/redux/playeravatarportrait.lua#L56-L59)

## 典型接入

### 控制台历史的显示、回填与执行

前端走到控制台已启用且打开键松开的分支时压入 `ConsoleScreen`。激活后显示日志、让编辑框获焦并进入编辑。上下键处理在松键时回填历史字符串和远程标志。首次向上取末项，向下越过最新项清空编辑框。[frontend.lua:458-461](../../../../raw/current/scripts/frontend.lua#L458-L461) [screens/consolescreen.lua:26-34](../../../../raw/current/scripts/screens/consolescreen.lua#L26-L34) [screens/consolescreen.lua:104-145](../../../../raw/current/scripts/screens/consolescreen.lua#L104-L145)

**排查列表选错命令**。开发分支的列表按历史逆序每次最多建 10 个按钮。选中时在编辑框实例上发 `onhistoryupdated`，携带换算后的历史下标。屏幕更新 `history_idx`、文字与远程开关。点击时把选中按钮的 `name` 写入编辑框，`Button:SetText` 已把命令串赋给该字段。随后在历史控件自己的实例发 `onconsolehistoryitemclicked`，监听方用屏幕已有下标重读模式。单纯 `Hide` 禁用控件并恢复日志位置，`Dismiss` 还清掉选择和按钮子项。[widgets/consolehistorywidget.lua:10](../../../../raw/current/scripts/widgets/consolehistorywidget.lua#L10) [widgets/consolehistorywidget.lua:109-141](../../../../raw/current/scripts/widgets/consolehistorywidget.lua#L109-L141) [widgets/consolehistorywidget.lua:148-159](../../../../raw/current/scripts/widgets/consolehistorywidget.lua#L148-L159) [widgets/button.lua:345-348](../../../../raw/current/scripts/widgets/button.lua#L345-L348) [widgets/consolehistorywidget.lua:169-186](../../../../raw/current/scripts/widgets/consolehistorywidget.lua#L169-L186) [screens/consolescreen.lua:319-327](../../../../raw/current/scripts/screens/consolescreen.lua#L319-L327) [screens/consolescreen.lua:339-356](../../../../raw/current/scripts/screens/consolescreen.lua#L339-L356)

**排查按回车却没执行**。开发分支的 `OnTextEntered` 遇历史列表可见，先隐藏列表、重新编辑并返回。正常提交才排零延迟任务，屏幕失活会撤销未执行的任务。任务运行后关闭控制台并请求保存。[screens/consolescreen.lua:257](../../../../raw/current/scripts/screens/consolescreen.lua#L257) [screens/consolescreen.lua:184-208](../../../../raw/current/scripts/screens/consolescreen.lua#L184-L208) [screens/consolescreen.lua:36-49](../../../../raw/current/scripts/screens/consolescreen.lua#L36-L49)

**区分记录与执行端**。入口先把非空字符串和当前开关交给历史管理器，再决定执行路径。「远程」开关为真、当前是客户端且满足服务器管理员或 `IsConsole()` 时调用 `SendRemoteExecute`，其余走本地 `ExecuteConsoleCommand`。历史里的标记不证明服务器执行成功。[screens/consolescreen.lua:60-86](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L86) [languages/chinese_s.po:428215-428222](../../../../raw/current/scripts/languages/chinese_s.po#L428215-L428222) [screens/consolescreen.lua:160-174](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L174) [mainfunctions.lua:2185-2201](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2201)

游戏逻辑实例化并加载 `ConsoleScreenSettings`。写入前去首尾空白，跳过空串和 `c_repeatlastcommand()`，重复命令更新模式并移到末尾。新增时从头淘汰，保留上限 20 条。保存要看脏标记，开发分支用独立存储名。[gamelogic.lua:1267](../../../../raw/current/scripts/gamelogic.lua#L1267) [gamelogic.lua:1285](../../../../raw/current/scripts/gamelogic.lua#L1285) [consolescreensettings.lua:1](../../../../raw/current/scripts/consolescreensettings.lua#L1) [consolescreensettings.lua:16-59](../../../../raw/current/scripts/consolescreensettings.lua#L16-L59) [consolescreensettings.lua:73-95](../../../../raw/current/scripts/consolescreensettings.lua#L73-L95)

## 常见陷阱与限制

- **头像资料按钮缺失**。信息屏传入允许显示的标志仍需未接手柄且平台 ID 有效。大厅行按钮用的是前述另一套条件。[widgets/playeravatarpopup.lua:71-76](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L71-L76) [widgets/playeravatarpopup.lua:175-178](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L175-L178) [widgets/playeravatarpopup.lua:194-197](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L194-L197)
- **不能从方法定义推断头像每半秒刷新**。`PlayerAvatarPopup:OnUpdate` 内确有活动、目标距离和按用户 ID 重读的分支。前端更新栈顶屏和已登记且启用的控件。核对该头像构造、信息屏挂载及 Lua 的 `playeravatar:StartUpdating`、`playeravatar:OnUpdate` 调用，未确认这条路径启动更新。改造时先验证构造和切页时的 `UpdateData`，勿依赖自动轮询或离开距离后的自动关闭。[widgets/playeravatarpopup.lua:15](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L15) [widgets/playeravatarpopup.lua:271-311](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L271-L311) [frontend.lua:889-897](../../../../raw/current/scripts/frontend.lua#L889-L897) [widgets/widget.lua:485-490](../../../../raw/current/scripts/widgets/widget.lua#L485-L490) [screens/playerinfopopupscreen.lua:166-181](../../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L166-L181)
- **HUD 开关字段不同**。创建和关闭使用 `self.playerinfoscreen`，`IsPlayerInfoPopUpOpen` 读的是 `self.PlayerInfoPopupScreen`，`IsPlayerAvatarPopUpOpen` 又读 `self.playeravatarpopup`。排查返回值要对照实际屏幕实例。[screens/playerhud.lua:728-740](../../../../raw/current/scripts/screens/playerhud.lua#L728-L740) [screens/playerhud.lua:1203-1212](../../../../raw/current/scripts/screens/playerhud.lua#L1203-L1212)

## 验证记录

- 源码审阅覆盖浏览名单、大厅刷新与静音、状态屏复用、信息屏换页及控制台历史的记录和分流。
- 未核平台档案实际打开、头像更新调度、引擎远程授权与持久化成功情况。
- 未运行游戏。

相关页见 [[reference/mechanisms/ui/chat-input-and-queues|聊天输入与消息队列]]、[[reference/mechanisms/ui/commands-and-voting|用户指令与投票]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
