---
title: HUD 通知、网络指示器与地图按钮怎样响应
created: 2026-12-12
updated: 2026-12-12
type: mechanism
summary: 追踪图鉴、洞察和牛装扮提示的显示与收起，区分保存动画、网络异常、地图入口与服务器暂停文字的宿主，定位公告和气泡的实际调用边界。
aliases: [图鉴更新提示, 获得洞察, YotbToast, SkillTreeToast, ScrapbookToast, ManageToast, Desync, Ping, SavingIndicator, MapControls, ServerPauseWidget, AnnouncementWidget, SpeechBubble]
tags: [mechanism, ui, event, lifecycle, network]
dst_build: "steam-buildid:27075228"
sources:
  - screens/playerhud.lua
  - screens/mapscreen.lua
  - screens/quagmire_recipebookscreen.lua
  - screens/redux/pausescreen.lua
  - screens/redux/scrapbookscreen.lua
  - widgets/controls.lua
  - widgets/scrapbooktoast.lua
  - widgets/skilltreetoast.lua
  - widgets/yotbtoast.lua
  - widgets/uianimbutton.lua
  - widgets/redux/skilltreewidget.lua
  - widgets/redux/serverpausewidget.lua
  - widgets/redux/chatqueue.lua
  - widgets/mapcontrols.lua
  - widgets/imagebutton.lua
  - widgets/savingindicator.lua
  - widgets/desync.lua
  - widgets/ping.lua
  - widgets/announcementwidget.lua
  - widgets/eventannouncer.lua
  - widgets/speechbubble.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - components/autosaver.lua
  - components/skilltreeupdater.lua
  - components/playercontroller.lua
  - components/groomer.lua
  - prefabs/player_classified.lua
  - prefabs/player_common.lua
  - prefabs/world_network.lua
  - prefabs/beefalo_groomer.lua
  - prefabs/lavaarena_boarlord.lua
  - actions.lua
  - entityscript.lua
  - frontend.lua
  - mainfunctions.lua
  - networking.lua
  - chathistory.lua
  - scrapbookpartitions.lua
  - playerprofile.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# HUD 通知、网络指示器与地图按钮怎样响应

## 快速判断

- **先找实际父节点。** 游戏中左上提示、右上保存动画和右下地图按钮属于玩家 HUD 的 `Controls`。服务器暂停文字直接挂在前端 `screenroot`。要改暂停文字的位置，先查当前栈顶屏幕的偏移回调。[HUD 绑定](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936) · [保存和提示](../../../../raw/current/scripts/widgets/controls.lua#L100-L125) · [地图](../../../../raw/current/scripts/widgets/controls.lua#L247-L252) · [前端挂载](../../../../raw/current/scripts/frontend.lua#L179) · [压栈重定位](../../../../raw/current/scripts/frontend.lua#L986-L993)
- **分开检查显隐与槽位。** `opened` 记录提示自身的展开状态，`Controls.toastlocations` 记录排位。三种提示都向 `ManageToast` 请求加入或移除，展开不保证分到槽位，收起也不保证槽表中已移除该提示。[排位](../../../../raw/current/scripts/widgets/controls.lua#L443-L465) · [图鉴显隐](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L56-L78)
- **核对导入与构造。** `PlayerHud` 导入 `EventAnnouncer`，但同名字段实际承接两个普通 `Widget` 构成的容器。网络公告入口送往 `ChatHistory`。要改玩家头顶或屏幕边缘的文字，先确认具体发话者的显示路径。[导入](../../../../raw/current/scripts/screens/playerhud.lua#L59) · [容器](../../../../raw/current/scripts/screens/playerhud.lua#L236-L241) · [网络入口](../../../../raw/current/scripts/networking.lua#L31-L37)

## 关键流程

### 左上提示的显示与清除

`Controls` 从普通 `widgets` 路径导入三个提示模块，返回的是接收 `(owner, controls)` 的 `Widget` 子类。它们内部创建 `UIAnimButton`，其中图鉴和技能按钮绑定了打开屏幕的回调。若暂停菜单已经打开，`OpenScreenUnderPause` 会把新屏插到顶屏下方，不能把创建时刻当作获焦时刻。[导入](../../../../raw/current/scripts/widgets/controls.lua#L36-L39) · [图鉴按钮](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L12-L19) · [技能按钮](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L12-L19) · [装扮按钮](../../../../raw/current/scripts/widgets/yotbtoast.lua#L12-L19) · [插入位置](../../../../raw/current/scripts/screens/playerhud.lua#L473-L478)

`Controls.topleft_root` 下的礼物、牛装扮、技能和图鉴提示加入同一个 `toastitems`。后三者各用**自己的** `inst` 监听 `ThePlayer` 的数据事件和 `TheWorld` 的 `continuefrompause`。从 redux 暂停菜单继续游戏时，菜单弹栈并解除暂停后发这个世界事件。图鉴重读配置并重新判定显隐，技能与牛装扮更新手柄帮助。[子控件](../../../../raw/current/scripts/widgets/controls.lua#L103-L125) · [继续游戏](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L196-L201) · [图鉴监听](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L39-L63) · [技能监听](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L26-L30) · [牛装扮监听](../../../../raw/current/scripts/widgets/yotbtoast.lua#L24-L28)

| 提示 | 怎样触发 | 怎样收起或清除 |
|---|---|---|
| [图鉴已更新](../../../../raw/current/scripts/languages/chinese_s.po#L360820-L360822) | `UpdatePlayerScreens` 在条目类型匹配 `SCRAPBOOK_CATS` 时发 `scrapbookupdated`。提示置 `hasnewupdate`，配置 `Profile:GetScrapbookHudDisplay()` 开启、两个隐藏标志都为假且尚未展开时，请求加入槽表，随后播放声音并显示按钮。[事件产生](../../../../raw/current/scripts/scrapbookpartitions.lua#L100-L113) · [配置读取](../../../../raw/current/scripts/playerprofile.lua#L609-L614) · [显示条件](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L66-L78) | 点击请求 `OpenScrapbookScreen`，HUD 创建 redux 图鉴。图鉴 `OnBecomeActive` 在玩家上发 `scrapbookopened`，提示才清待更新标志，若已展开则立即隐藏按钮、请求移除并置 `opened = false`。单独设置隐藏标志也会让已展开的提示按此顺序收起，但保留待更新状态。[点击](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L30-L36) · [导入](../../../../raw/current/scripts/screens/playerhud.lua#L47-L48) · [打开](../../../../raw/current/scripts/screens/playerhud.lua#L743-L747) · [成为活动屏](../../../../raw/current/scripts/screens/redux/scrapbookscreen.lua#L2439-L2442) · [两个分支](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L56-L78) |
| [获得洞察！](../../../../raw/current/scripts/languages/chinese_s.po#L366435-L366437) | 例如在 `AddSkillXP` 的本机界面分支，未忽略经验且有可用技能点时置 `ThePlayer.new_skill_available_popup` 并发 `newskillpointupdated`。标记为真、`owner.player_classified` 存在且两个隐藏标志均为假时，尚未展开的提示请求加入槽表并置 `opened = true`。按钮初始禁用，正常下移动画结束才调 `EnableClick`。[设置标记](../../../../raw/current/scripts/components/skilltreeupdater.lua#L170-L199) · [按钮](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L18-L28) · [展开与收起](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L85-L113) · [启用](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L50-L57) | 点击调用 `OpenPlayerInfoScreen()`，无参走玩家信息弹窗。技能树控件对本机非只读目标清标记并再次通知。收起时先置 `opened = false` 并禁用按钮。只有需要移回原位时才安排回程动画，在完成回调中请求移除。[点击](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L39-L41) · [HUD 分支](../../../../raw/current/scripts/screens/playerhud.lua#L721-L730) · [清标记](../../../../raw/current/scripts/widgets/redux/skilltreewidget.lua#L163-L168) · [禁用](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L77-L81) |
| [全新的皮弗娄牛装扮选项！](../../../../raw/current/scripts/languages/chinese_s.po#L432250-L432252) | 新款式解锁动作调用玩家方法，活动开启且有载体时置 `hasyotbskin`。载体在父玩家有 HUD 时发 `yotbskinupdate`。提示重读该网络布尔值。值为真、两个隐藏标志均为假且尚未展开时，请求加入槽表并置 `opened = true`，需要位移时才下移。[动作分支](../../../../raw/current/scripts/actions.lua#L5620-L5636) · [活动条件](../../../../raw/current/scripts/prefabs/player_common.lua#L71-L80) · [字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1573) · [监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1253) · [事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L943-L950) · [重读](../../../../raw/current/scripts/widgets/yotbtoast.lua#L46-L70) | `Groomer:BeginChanging` 调用已设置的回调，若操作玩家有载体则清标志。提示收起时先置 `opened = false`。只有需要移回原位时才在回程动画的完成回调中请求移除。该类创建时禁用按钮，下移没有接技能提示的启用回调，不应把它当作点击领取入口。[回调挂接](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L241-L242) · [调用](../../../../raw/current/scripts/components/groomer.lua#L141-L143) · [清标志](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L151-L153) · [构造](../../../../raw/current/scripts/widgets/yotbtoast.lua#L12-L42) · [动画](../../../../raw/current/scripts/widgets/yotbtoast.lua#L49-L70) |

### 手柄、焦点和点击

- 打开手柄物品栏时，HUD 批量调用 `ToggleController(true)`，关闭时传 `false`。`HideCraftingAndInventory` 与 `ShowCraftingAndInventory` 在状态改变时分别传 `ToggleCrafting(true/false)`。因此仅检测手柄是否接入不足以判断这些提示是否展开。[物品栏](../../../../raw/current/scripts/screens/playerhud.lua#L1066-L1090) · [制作和物品栏](../../../../raw/current/scripts/widgets/controls.lua#L1051-L1089) · [图鉴重判](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L87-L94) · [技能重判](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L121-L128) · [牛装扮重判](../../../../raw/current/scripts/widgets/yotbtoast.lua#L79-L86)
- HUD 失焦和获焦会传 `ToggleHUDFocus`。技能提示更新手柄帮助时要求已接手柄、已展开且 HUD 有焦点，逐帧检查当前检查动作是否为空，有可执行动作时隐藏帮助。失去条件时可隐藏并停更，移除手柄后再走此检查会销毁已有帮助文本。牛装扮帮助另看攻击目标。[HUD 焦点](../../../../raw/current/scripts/screens/playerhud.lua#L277-L305) · [技能帮助](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L138-L182) · [牛装扮帮助](../../../../raw/current/scripts/widgets/yotbtoast.lua#L97-L122)
- `UIAnimButton:OnControl` 先查启用、焦点和选中状态，匹配按下后在松开时调 `onclick`。HUD 处理 `CONTROL_INSPECT_SELF` 按下时则先尝试 `InspectSelf`，要求 HUD 可见、控制器启用、无人机电击遮罩未显示且能查到本机客户端记录。若继续走到末段，复活、礼物后才检查技能提示。技能的 `CheckControl` 只按 `shown`、按下与控制码决定是否返回真。这个分支未调用图鉴或牛装扮的同名方法。[按钮输入](../../../../raw/current/scripts/widgets/uianimbutton.lua#L48-L81) · [检查自身](../../../../raw/current/scripts/screens/playerhud.lua#L1417-L1460) · [末段分派](../../../../raw/current/scripts/screens/playerhud.lua#L1519-L1528) · [技能方法](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L132-L134) · [图鉴方法](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L98-L100) · [牛装扮方法](../../../../raw/current/scripts/widgets/yotbtoast.lua#L90-L94)

### 保存与网络指示器

**保存动画看定时任务。** 普通世界网络实体装 `autosaver`，由该实体监听自身 `issavingdirty`。值为真且本机玩家有 HUD 时，若该 HUD 还没有结束任务就调 `saving:StartSave()`，已有则取消旧任务。两种情况都重新安排 3 秒后的结束任务，届时检查 HUD 实体仍有效才调 `EndSave`，再清除任务记录。[组件](../../../../raw/current/scripts/prefabs/world_network.lua#L54-L57) · [同步位](../../../../raw/current/scripts/components/autosaver.lua#L32) · [监听](../../../../raw/current/scripts/components/autosaver.lua#L188) · [调度](../../../../raw/current/scripts/components/autosaver.lua#L134-L147) · [结束](../../../../raw/current/scripts/components/autosaver.lua#L38-L42)

`SavingIndicator` 初始隐藏并关闭暂停更新。开始时显示父控件、播前奏、排 0.5 秒后显示文字并接循环。结束方法隐藏文字并播尾声，未调用父控件的 `Hide`。这些时长描述界面任务，不能用动画结束确认存档写盘成功。[构造](../../../../raw/current/scripts/widgets/savingindicator.lua#L5-L25) · [模拟任务](../../../../raw/current/scripts/widgets/widget.lua#L34-L43) · [动画起止](../../../../raw/current/scripts/widgets/savingindicator.lua#L36-L44)

**网络图标看状态优先级。** `TheNet:GetIsClient()` 为真时，`Controls` 直接创建左上 `desyncroot` 并挂 `Desync(owner)`。该控件先隐藏并启动更新，用自己的 `inst` 监听玩家的 `desync_waiting`、`desync_buffering` 和 `desync_resumed`。[宿主与平台分支](../../../../raw/current/scripts/widgets/controls.lua#L398-L407) · [初始化与事件](../../../../raw/current/scripts/widgets/desync.lua#L19-L47)

1. 首次性能检查延迟为 3 秒，之后按 0.5 秒间隔重新计时。默认取玩家的 `netscore`，等于 1 为警告，大于 1 为警报。`WIN32_RAIL` 入口还调用 `ShowHostPerf()`，改为顺序遍历客户端表，遇到正 `performance` 可直接选主机警告或警报，处理到本人记录也可能提前返回。[常量和图标](../../../../raw/current/scripts/widgets/desync.lua#L5-L16) · [检查时机](../../../../raw/current/scripts/widgets/desync.lua#L50-L58) · [选择分支](../../../../raw/current/scripts/widgets/desync.lua#L87-L122)
2. 等待或缓冲期间，性能变化可以更新缓存。恢复事件调用无参 `SetState()`，回落到当前性能状态，仍可能显示警告。更新函数先检查性能再看显隐，闪烁周期交界才处理切图或隐藏。[优先级](../../../../raw/current/scripts/widgets/desync.lua#L125-L151) · [闪烁与隐藏](../../../../raw/current/scripts/widgets/desync.lua#L50-L82)

### 地图入口与暂停文字

| 要改的行为 | 应查位置 |
|---|---|
| 隐藏右下整组或单独隐藏地图键 | `Controls:OnUpdate` 非重启路径下，有手柄则隐藏整组并按需清焦点，否则显示并刷新本地化键名。另一路 `OnPlayerHUDDirty` 在地图控件不可见或模式禁止小地图时会先弹出活动地图，再调 `HideMapButton`，这个方法只隐藏地图键并移动暂停键。[整组](../../../../raw/current/scripts/widgets/controls.lua#L597-L621) · [同步字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1485-L1489) · [监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1228) · [同步显隐](../../../../raw/current/scripts/prefabs/player_classified.lua#L834-L848) · [刷新与按钮布局](../../../../raw/current/scripts/widgets/mapcontrols.lua#L51-L71) |
| 点击地图键或松开地图控制键 | 图像按钮获焦且可用时走匹配按下、松开回调。地图点击与 HUD 松开 `CONTROL_MAP` 都能到 `Controls:ToggleMap`。有玩家和 HUD 时，`quagmire` 选择食谱，其他模式还要允许小地图。对应分支有活动地图则弹出，新开要求控制器存在、载体可读、控制器启用、地图控件可见且 HUD 存在。若活动屏为玩家状态页先弹出它。[按钮](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L216) · [回调](../../../../raw/current/scripts/widgets/mapcontrols.lua#L5-L11) · [键位](../../../../raw/current/scripts/screens/playerhud.lua#L1527-L1537) · [切换](../../../../raw/current/scripts/widgets/controls.lua#L996-L1015) · [控制条件](../../../../raw/current/scripts/components/playercontroller.lua#L504-L508) |
| 地图屏里的第二套按钮 | HUD 以活动屏名字 `MapScreen` 判断是否打开，普通地图和食谱都用此名。没有接入手柄时，两屏各自挂右下控件，缩放父层监听 `owner.HUD.inst` 的 `refreshhudsize`。地图隐藏暂停键，食谱再隐藏两个旋转键。[判断](../../../../raw/current/scripts/screens/playerhud.lua#L1178-L1185) · [地图父层](../../../../raw/current/scripts/screens/mapscreen.lua#L17-L35) · [食谱命名](../../../../raw/current/scripts/screens/quagmire_recipebookscreen.lua#L8-L10) · [食谱父层](../../../../raw/current/scripts/screens/quagmire_recipebookscreen.lua#L30-L47) |
| 旋转与打开暂停菜单 | 转向按钮调用玩家控制器的 `RotLeft/RotRight`，先检查相机可控或有 `using_drone_remote` 标签。未暂停的无速度参数路径每次改目标角 45 度，暂停时还要求地图打开才转并立即对齐。暂停按钮在 `IsPaused()` 为假时压入 redux 暂停菜单。[回调与按钮绑定](../../../../raw/current/scripts/widgets/mapcontrols.lua#L3-L48) · [相机分支](../../../../raw/current/scripts/components/playercontroller.lua#L1474-L1508) · [[reference/mechanisms/ui/pause-options-button-input|暂停菜单按钮与焦点]] |

服务器暂停文字由 `OnServerPauseDirty` 分发。传给前端的是 `pause and source or autopause and "autopause" or nil`，单独的 `gameautopause` 没有文字。前端创建并初始隐藏 `widgets/redux/serverpausewidget`，更新时按自动暂停、`[Host]`、本机用户名、其他非 `nil` 来源的顺序选文案，`nil` 时清空并隐藏。[暂停参数](../../../../raw/current/scripts/mainfunctions.lua#L793) · [状态分发](../../../../raw/current/scripts/mainfunctions.lua#L825-L834) · [导入](../../../../raw/current/scripts/frontend.lua#L14) · [创建](../../../../raw/current/scripts/frontend.lua#L72-L74) · [转发](../../../../raw/current/scripts/frontend.lua#L1636-L1637) · [文字分支](../../../../raw/current/scripts/widgets/redux/serverpausewidget.lua#L18-L35) · [自动暂停译文](../../../../raw/current/scripts/languages/chinese_s.po#L437795-L437797)

HUD 收到的是 `pause`，是否显示底幕另看 `Profile:GetHidePauseUnderlay()`。压入新屏以及弹出后栈顶变化且仍有屏幕时，前端重置文字偏移并检查新顶屏的 `OffsetServerPausedWidget`。玩家 HUD 用自己的公告容器位置提供偏移。[底幕与偏移](../../../../raw/current/scripts/screens/playerhud.lua#L1788-L1800) · [压入](../../../../raw/current/scripts/frontend.lua#L986-L993) · [弹出后](../../../../raw/current/scripts/frontend.lua#L1131-L1139)

## 典型接入

### 改公告控件后，游戏里的消息仍没变

1. 先按入口分流。网络公告有消息时调用 `ChatHistory:OnAnnouncement`，`join_server` 为真会提前返回。正常写入历史后通知监听者。HUD 网络队列由 `Controls` 引入 redux 版，队列订阅聊天历史，`Kill` 时显式退订。[历史入口](../../../../raw/current/scripts/chathistory.lua#L27-L29) · [写入和通知](../../../../raw/current/scripts/chathistory.lua#L169-L174) · [队列版本](../../../../raw/current/scripts/widgets/controls.lua#L32) · [网络队列](../../../../raw/current/scripts/widgets/controls.lua#L235-L243) · [订阅与释放](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L41-L59)
2. 另看独立的 `EventAnnouncer` 类。构造时预建普通 `AnnouncementWidget`，`ShowNewAnnouncement` 补默认颜色后才调用子控件。子控件写文字和图标，默认停留 7 秒、再淡出 2 秒，透明度降到零或以下就停更并隐藏。直接调用子控件需传颜色表，方法虽给文字颜色回退值，下一行仍访问原参数的第 4 项。[预建](../../../../raw/current/scripts/widgets/eventannouncer.lua#L5-L31) · [普通公告](../../../../raw/current/scripts/widgets/eventannouncer.lua#L105-L121) · [子控件赋值](../../../../raw/current/scripts/widgets/announcementwidget.lua#L135-L149) · [淡出](../../../../raw/current/scripts/widgets/announcementwidget.lua#L36-L45)
3. 还有借用容器的发话者。例如 `lavaarena_boarlord` 的对话回调在玩家和 HUD 有效时，给 `HUD.eventannouncer` 添加自建文字和头像动画。结束时可延迟销毁，新对话可取消待执行任务。子根移除时监听者恢复父层位置并按活动屏更新暂停文字偏移。[接线](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L107-L117) · [实际构造](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L21-L38) · [清理任务](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L11-L16) · [解绑位置与续话](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L56-L83)

## 常见陷阱与限制

- **多个提示同时存在时检查槽表。** `ManageToast(self)` 只在找到首个空位时写入提示并设置位置。四格全满时不会分配新位置，调用方仍继续执行展开分支。`ManageToast(self, true)` 的移除分支每轮都会设 `collapse = true`，随后若下一格有提示就把它移到当前格。例如只有前两格为 A、B 时，请求移除 B，第一轮就把 B 移到首格覆盖 A 并清空第二格。之后不再检查首格，最终表中留下的是 B。[四个槽位](../../../../raw/current/scripts/widgets/controls.lua#L103-L109) · [逐格处理](../../../../raw/current/scripts/widgets/controls.lua#L443-L466)
- **数字延迟和气泡只核到独立类。** 在本版 `scripts` 的 Lua 文件中检索模块路径、类名、构造和公告方法，未定位 `Ping`、`SpeechBubble` 或 `EventAnnouncer` 的 HUD 实例化调用。`Ping` 若实例化会逐帧读 `GetAveragePing()`，负值归零，变化时按 100 和 300 两个分界更新文字颜色。它的判据不能套给 `Desync`。[数字控件](../../../../raw/current/scripts/widgets/ping.lua#L8-L35)
- **气泡换目标时核对字段。** `SpeechBubble` 构造读取 `bubble_atlast`、`target_symbol`，`SetTarget` 却写 `self.symbol`。逐帧投影仍读 `target_symbol`，遇符号列表取离屏幕中心最近的投影。目标有效时按 HUD 缩放限制位置，投影出屏显示头像。构造和设文字各主动刷新一次，`OnShow` 开始持续更新，`OnHide` 停止。[构造](../../../../raw/current/scripts/widgets/speechbubble.lua#L17-L42) · [文字和目标](../../../../raw/current/scripts/widgets/speechbubble.lua#L48-L65) · [更新与投影](../../../../raw/current/scripts/widgets/speechbubble.lua#L75-L110) · [出屏和限位](../../../../raw/current/scripts/widgets/speechbubble.lua#L146-L176)
- **收起提示与销毁 HUD 的清理范围不同。** 收起后控件仍需接收下一次通知。HUD 销毁时转到 `Screen.OnDestroy`，沿子树执行 `Kill`，控件实体移除时清掉其事件回调和任务。前端的暂停文字不在这棵 HUD 子树内。[HUD 销毁](../../../../raw/current/scripts/screens/playerhud.lua#L248-L257) · [屏幕](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) · [递归清理](../../../../raw/current/scripts/widgets/widget.lua#L291-L333) · [实体移除](../../../../raw/current/scripts/entityscript.lua#L1741-L1746)

## 验证记录

- 源码审阅覆盖提示标志、监听源、输入和排位，保存与网络状态、地图及暂停屏切换，以及公告、气泡的构造边界。
- 未覆盖原生引擎的网络事件派发、全部活动流程或外部动态加载。
- 未运行游戏，未实测动画时序、平台表现或资源可用性。

排查右上角的角色专属数值或世界坐标进度环，见 [[reference/mechanisms/ui/character-and-pet-meters|角色与宠物徽章怎样刷新，动作进度环何时消失]]。

返回 [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]]。
