---
title: 联机大厅选人、就绪倒计时与角色资料
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 追踪恢复失败后的选角、装扮与生成请求，区分等待面板、图鉴传记、收藏进度和菜单好友控件。
aliases: [选择冒险家, 大厅选人, LobbyScreen, CharacterSelect, CharacterBioScreen, CharacterProgress, FriendsManager, lobbyplayerspawndelay]
tags: [mechanism, ui, network]
dst_build: "steam-buildid:27519578"
sources:
  - mainfunctions.lua
  - screens/redux/lobbyscreen.lua
  - widgets/redux/characterdetailswidget.lua
  - screens/redux/purchasepackscreen.lua
  - worldsettings_overrides.lua
  - languages/chinese_s.po
  - playerprofile.lua
  - skinsutils.lua
  - gamemodes.lua
  - widgets/waitingforplayers.lua
  - dlcsupport.lua
  - widgets/redux/characterselect.lua
  - widgets/redux/characterbutton.lua
  - widgets/redux/loadoutselect.lua
  - networking.lua
  - prefabs/lavaarena_network.lua
  - components/worldcharacterselectlobby.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - entityscript.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/compendiumscreen.lua
  - screens/redux/panels/characterdetailspanel.lua
  - screens/redux/characterbioscreen.lua
  - widgets/redux/characterbio.lua
  - screens/redux/playersummaryscreen.lua
  - screens/redux/collectionscreen.lua
  - widgets/redux/characterprogress.lua
  - screens/redux/mainscreen.lua
  - widgets/friendsmanager.lua
  - widgets/onlinestatus.lua
  - screens/lobbyscreen.lua
  - screens/skinsscreen.lua
  - screens/characterloadoutselectscreen.lua
  - widgets/characterselect.lua
  - screens/characterloadoutpopup.lua
reliability: verified
validation: source-reviewed
status: active
---

# 联机大厅选人、就绪倒计时与角色资料

## 快速判断

- **职责与适用**　`ResumeRequestLoadComplete` 的失败分支删除本地用户对应会话，压入 redux 大厅，淡入并在 `TheWorld` 发 `entercharacterselect`。成功分支没有这段选人操作。[恢复结果](../../../../raw/current/scripts/mainfunctions.lua#L2079-L2087) [选角与等待控件](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L8-L11)
- **优先使用**　「选择冒险家」页定的是 `lobbycharacter`，装扮页才定实际请求用的 `character_for_game`。要改入场角色，核对两处回调和随机分支。[标题与点击](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L170-L174) [简中名](../../../../raw/current/scripts/languages/chinese_s.po#L436480-L436482) [选角](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L216-L218) [装扮确认](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L281-L310)
- **重要副作用**　客户端确认装扮时，大厅先记录皮肤与角色，再调 `SetCollectionTimestamp` 更新内存中的收藏时间戳。该方法调用 `Save()`，自身不设置 `dirty`。只有调用时 `Profile.dirty` 已为真，才会调用 `SavePersistentString` 请求写盘。随后检查角色拥有权。未拥有时弹出提示并返回假，既不进入下一页，也不会执行后面的 `_SaveLoadout`。[时间戳](../../../../raw/current/scripts/playerprofile.lua#L420-L424) [写入条件](../../../../raw/current/scripts/playerprofile.lua#L1606-L1614) [拥有权](../../../../raw/current/scripts/skinsutils.lua#L1474-L1486) [顺序](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L283-L311) [导航回调](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L502-L504)
- **修改边界**　`GetGameModeProperty` 优先取世界组件中非 `nil` 的设置（包括 `false`）。原版六项世界覆盖不写 `lobbywaitforallplayers`，通常由服务器模式决定。在等待分支，提交大厅选择、切换就绪和发送生成请求是三个操作。[世界设置](../../../../raw/current/scripts/gamemodes.lua#L3-L9) [覆盖项](../../../../raw/current/scripts/worldsettings_overrides.lua#L4200-L4246) [属性解析](../../../../raw/current/scripts/gamemodes.lua#L205-L210) [选择请求](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L313-L323) [就绪命令](../../../../raw/current/scripts/widgets/waitingforplayers.lua#L54-L62) [生成请求](../../../../raw/current/scripts/mainfunctions.lua#L2073-L2076)

## 关键流程

### 屏幕栈、面板和焦点

1. 非等待分支安排选角、装扮两页。等待分支可先插入战绩。服务器因准备关闭而锁定时接锁定页，获焦后出断开提示。未锁定时才安排选角、装扮、等待，`lavaarena` 还会在选角前插活动页。[面板组合](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L479-L498) [锁定页](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L42-L50)
2. 屏幕创建聊天侧栏并调 `ToNextPanel(1)`。索引实际改变时先禁用屏幕，安排零延时任务，当次调用内隐藏旧面板、创建并隐藏新面板。任务执行时销毁旧面板、启用屏幕、显示当前面板并把焦点交还给面板根节点。首面板返回走退出确认，其余退一页。聊天中拦截焦点移动。[初始进入](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L511-L513) [切换顺序](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L636-L670) [焦点](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L684-L698) [取消与左右导航](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L701-L719)
3. 选角页向 redux `CharacterSelect` 传头像按钮、额外 `random` 与共享工厂 `BuildCharacterDetailsWidget`。候选从原版和模组列表排除无缝换角项，再去模组例外。既无离线皮肤支持又非联网模式时过滤受限角色，附加项最后加入。可见不保证已拥有，头像另显示锁。[挂载](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L180-L193) [可选表](../../../../raw/current/scripts/dlcsupport.lua#L105-L108) [过滤](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L30-L49) [锁定显示](../../../../raw/current/scripts/widgets/redux/characterbutton.lua#L69-L76)
4. 有效头像获焦时调用 `SetPortrait` 写入详情的 `currentcharacter`，非空才刷新图文。点击或手柄释放 Start 触发下一步，提交时重读该字段，空值回退到 `"random"`。失焦缓存，重获焦时先用缓存，再看大厅选择、当前详情或 `wilson`。装扮面板按所选角色创建 `LoadoutSelect`，再次激活刷新子屏库存。[按键接线](../../../../raw/current/scripts/widgets/redux/characterbutton.lua#L11-L17) [头像回调](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L52-L71) [详情](../../../../raw/current/scripts/widgets/redux/characterdetailswidget.lua#L54-L78) [缓存与确认](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L195-L218) [装扮](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L234-L249) [库存](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L273-L278) [宿主转发](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L591-L596)

自 27519578 起，大厅和商品购买页都用这份详情工厂。只改选角时，在大厅传入的构造器或该选择器的实例上接入。只给工厂传角色参数不会填充显示内容，传 `nil` 给 `SetPortrait` 也不会清掉上一次的图文。[大厅导入](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L13) [构造](../../../../raw/current/scripts/widgets/redux/characterdetailswidget.lua#L11-L52) [刷新与返回](../../../../raw/current/scripts/widgets/redux/characterdetailswidget.lua#L54-L91) [商店构造](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L706-L710) [商店选人](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L1113-L1119)

### 装扮、等待与生成

- **确定角色**　通过拥有权检查后，随机分支从可选列表移除未拥有角色并排除例外，抽取实际角色和基础皮肤。非随机调用 `_SaveLoadout`，仅允许皮肤时把选择写入 Profile。非等待分支直接调 `StartGame` 并返回假，不再前进一页。[分支](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L293-L324) [保存条件](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L410-L413) [标脏与浅拷贝](../../../../raw/current/scripts/playerprofile.lua#L301-L311)
- **提交大厅选择**　等待分支若 `lobbycharacter` 是随机，发给大厅的仍是 `"random"`。其他选择附上皮肤与衣物。Lua 的 `RequestedLobbyCharacter` 在世界派发 `ms_requestedlobbycharacter`。以 `lavaarena` 网络实体为例，主模拟上的大厅组件监听世界，要求有数据、倒计时未启动、未锁服且能找到客户端，才设置大厅角色、撤下该用户就绪状态并尝试倒计时。[请求](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L313-L320) [事件](../../../../raw/current/scripts/networking.lua#L297-L298) [组件挂载](../../../../raw/current/scripts/prefabs/lavaarena_network.lua#L53) [监听](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L279-L286) [门槛](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L305-L306) [处理](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L187-L200) [取消就绪](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L77-L81)
- **切换就绪**　等待页挂 `WaitingForPlayers`。人未满且尚未确认时先弹提示。放行后本地翻转勾选并禁用，执行 `playerreadytostart`，虽然传 `ready="true"`，服务端函数按调用者 ID 切换。控件监听 `TheWorld.net` 上的就绪状态变化事件，值吻合时撤等待任务、恢复操作，超时路径重读组件。[等待控件](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L339-L348) [点击](../../../../raw/current/scripts/widgets/waitingforplayers.lua#L46-L63) [命令](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L110-L124) [切换实现](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L86-L103) [回读](../../../../raw/current/scripts/widgets/waitingforplayers.lua#L75-L87)
- **启动倒计时**　组件在允许选择且已就绪数不小于当前玩家客户端数时进入 `StarTimer`。非客户端托管时计数用的列表先去掉首个带 performance 字段的项。启动后禁止新连接、设置开赛标志、清除就绪状态并用 `OnWallUpdate` 递减时间。[计数对象](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L45-L55) [触发](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L164-L184) [启动](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L141-L161) [递减](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L345-L350)
- **请求生成**　`StartGame` 把实际角色与装扮交给回调，停大厅音乐，进入 `OnUserPickedCharacter`。淡出回调弹屏，收集初始物品皮肤与技能选择，技能全零时用 nil，随后请求生成。[传参](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L27-L34) [回调包装](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L436-L439) [淡出与提交](../../../../raw/current/scripts/mainfunctions.lua#L2041-L2076)
- **主模拟边界**　`VerifySpawnNewPlayerOnServerRequest` 在世界或网络实体缺失，或有大厅组件但不允许生成时踢出并返回假。组件查浮点倒计时是否等于零。`SpawnNewPlayerOnServerFromSim` 查到玩家后设置装扮、处理新生回调与技能、请求放置并序列化。Lua 入口之间的引擎调度未核。[校验](../../../../raw/current/scripts/networking.lua#L185-L191) [生成条件](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L337-L339) [生成侧处理](../../../../raw/current/scripts/networking.lua#L249-L270)

## 典型接入

### 等待页显示零，为什么还没进入世界

倒计时网络字节的 `spawncharacterdelaydirty` 让组件向世界发 `lobbyplayerspawndelay`。等待控件显示 `max(0, time - 1)`，因此原值为 1 时已经显示 0。大厅自身也监听世界，同一事件为活动状态时禁用并隐藏返回键，原值为 0 才调 `StartGame`。不要拿显示字符串判断生成时机。[网络变量](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L31-L39) [转发](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L258-L268) [显示](../../../../raw/current/scripts/widgets/waitingforplayers.lua#L101-L115) [实际触发](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L515-L523)

倒计时前若在等待页返回，本人客户端表里仍有大厅角色时会禁用屏幕、发空角色并挂重试回调。等待页更新再次尝试，客户端表缺失或角色已清空时才允许返回。大厅销毁停音乐后走基类，普通控件销毁递归清子控件并移除实例，实例移除清事件和任务。[撤选与重试](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L343-L370) [更新转发](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L758-L768) [销毁](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L602-L604) [屏幕基类](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) [普通控件](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) [移除](../../../../raw/current/scripts/entityscript.lua#L1747-L1754) [解除跨对象监听](../../../../raw/current/scripts/entityscript.lua#L1258-L1271)

### 找角色传记或收藏百分比

- **传记**　多人菜单进图鉴，角色详情面板使用同款网格，但按宿主名走前端可见列表。点选以当前头像进入 `CharacterBioScreen`，焦点转给 `CharacterBio` 的滚动区。文本来自角色头衔、自述、说明、引语和传记。可转衣柜，取消淡回。[图鉴](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L877-L878) [面板](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L59-L62) [图鉴依赖](../../../../raw/current/scripts/screens/redux/panels/characterdetailspanel.lua#L11-L13) [选中后切屏](../../../../raw/current/scripts/screens/redux/panels/characterdetailspanel.lua#L28-L43) [可见列表](../../../../raw/current/scripts/dlcsupport.lua#L110-L121) [简介类](../../../../raw/current/scripts/screens/redux/characterbioscreen.lua#L15-L17) [挂载](../../../../raw/current/scripts/screens/redux/characterbioscreen.lua#L24-L27) [焦点与返回](../../../../raw/current/scripts/screens/redux/characterbioscreen.lua#L60-L78) [滚动区](../../../../raw/current/scripts/widgets/redux/characterbio.lua#L12-L21) [组文](../../../../raw/current/scripts/widgets/redux/characterbio.lua#L63-L68)
- **收藏**　多人菜单进入玩家总览受离线皮肤支持和网络状态限制。总览皮肤按钮初建时禁用，激活时通过 `_RefreshClientData` 启用。点击进入收藏屏，`skins` 子页把 `CharacterProgress` 作为网格单元，返回刷新及交易队列更新会让网格重读库存。[总览门槛](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L862-L874) [等待库存](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L327-L330) [禁用](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L352-L353) [激活](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L359-L371) [启用](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L435-L440) [按钮](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L314) [切屏](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L474-L475) [子页](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L54-L59) [构造器](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L85-L104) [返回](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L182-L184) [队列更新](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L240-L241) [转发](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L206-L211) [逐格刷新](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L130-L136)
- **计算**　遍历亲和表中可展示项，按共享 build 去重，已拥有的 build 从缺少集合移除。进度为已拥有数除以两集合总数，分母为零取 0。文字格式化为整数百分比，动画使用原比例，换角色也会重算。[计数](../../../../raw/current/scripts/skinsutils.lua#L1328-L1350) [比例](../../../../raw/current/scripts/widgets/redux/characterprogress.lua#L42-L57) [换人](../../../../raw/current/scripts/widgets/redux/characterprogress.lua#L74-L77)

## 常见陷阱与限制

- **好友管理已挂却不可见**　主屏和多人菜单激活时都取 `FriendsManager()`。模块返回单例获取函数，开关为假，创建后隐藏并注册。再次获取时自定义 `Kill` 只从父控件子表摘下并隐藏。好友和队伍页显示读网络表、隐藏停更。网络模块用实例 `onremove` 注销，不能把这里的隐藏当成注销。[主屏](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L406-L420) [多人菜单](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1034-L1051) [开关](../../../../raw/current/scripts/widgets/friendsmanager.lua#L8) [隐藏与注册](../../../../raw/current/scripts/widgets/friendsmanager.lua#L438-L454) [单例](../../../../raw/current/scripts/widgets/friendsmanager.lua#L543-L556) [子页](../../../../raw/current/scripts/widgets/friendsmanager.lua#L464-L471) [好友](../../../../raw/current/scripts/widgets/friendsmanager.lua#L307-L317) [队伍](../../../../raw/current/scripts/widgets/friendsmanager.lua#L40-L56) [注销与邀请](../../../../raw/current/scripts/networking.lua#L958-L974)
- **在线文字**　大厅仅 dev 分支创建 `OnlineStatus`，多人菜单传入 `true` 以允许显示借用提示。控件启动更新，离线模式或平台未登录时，后写的离线文字可覆盖借用提示。[分支](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L23) [大厅](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L473-L475) [菜单](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L598) [更新](../../../../raw/current/scripts/widgets/onlinestatus.lua#L25-L40)
- **旧选角入口**　旧大厅用旧 `CharacterSelect`。旧皮肤屏另能推 `CharacterLoadoutSelectScreen`，它从旧控件读取 `herocharacter` 再推装扮弹窗。该弹窗取消先重置，关闭时取皮肤并通知装扮控件再出栈。这条链与恢复失败入口分开。[旧导入](../../../../raw/current/scripts/screens/lobbyscreen.lua#L13) [旧挂载](../../../../raw/current/scripts/screens/lobbyscreen.lua#L248-L251) [旧皮肤入口](../../../../raw/current/scripts/screens/skinsscreen.lua#L61-L62) [依赖](../../../../raw/current/scripts/screens/characterloadoutselectscreen.lua#L6-L7) [选人到弹窗](../../../../raw/current/scripts/screens/characterloadoutselectscreen.lua#L41-L55) [旧头像字段](../../../../raw/current/scripts/widgets/characterselect.lua#L125-L151) [重置关闭](../../../../raw/current/scripts/screens/characterloadoutpopup.lua#L73-L88)

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的恢复失败分支、两类面板流程、收藏时间戳写入条件、就绪与生成侧入口、角色资料和好友控件。
- 未核引擎网络桥接、活动实际开放状态、档案实际写盘、库存后端与旧菜单可达性。
- 未运行游戏。

查入服前的筛选和重试见 [[reference/mechanisms/frontend/server-browser-connection|浏览游戏、快速加入与联机等待弹窗]]。

- 2026-12-20，Steam build 27519578：按本轮 Update 报告与预检稿合入（正文修订与引用文件迁移；ui-28、ui-29、ui-30）；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
