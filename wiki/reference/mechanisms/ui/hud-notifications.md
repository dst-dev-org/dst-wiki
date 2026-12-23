---
title: HUD 通知、网络指示器与地图按钮怎样响应
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 追踪图鉴、洞察和牛装扮提示的显示与收起，区分保存动画、网络异常、地图入口与服务器暂停文字的宿主，定位公告和气泡的实际调用边界。
aliases: [图鉴更新提示, 获得洞察, YotbToast, SkillTreeToast, ScrapbookToast, ManageToast, Desync, Ping, SavingIndicator, MapControls, ServerPauseWidget, AnnouncementWidget, SpeechBubble]
tags: [mechanism, ui, event, lifecycle, network]
dst_build: "steam-buildid:27519578"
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
  - widgets/giftitemtoast.lua
  - components/uianim.lua
  - components/playeractionpicker.lua
reliability: verified
validation: source-reviewed
status: active
---

# HUD 通知、网络指示器与地图按钮怎样响应

## 快速判断

- **先找实际父节点。** 游戏中左上提示、右上保存动画和右下地图按钮属于玩家 HUD 的 `Controls`。服务器暂停文字直接挂在前端 `screenroot`。要改暂停文字的位置，先查当前栈顶屏幕的偏移回调。[HUD 绑定](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936) · [保存和提示](../../../../raw/current/scripts/widgets/controls.lua#L100-L125) · [地图](../../../../raw/current/scripts/widgets/controls.lua#L247-L252) · [前端挂载](../../../../raw/current/scripts/frontend.lua#L180) · [压栈重定位](../../../../raw/current/scripts/frontend.lua#L987-L994)
- **分开检查显隐与槽位。** `opened` 记录提示自身的展开状态，`Controls.toastlocations` 记录排位。四种提示共用 `ManageToast`。展开不保证分到槽位，收起时若还在回程动画中，提示也可能仍占着槽位。[排位](../../../../raw/current/scripts/widgets/controls.lua#L445-L477) · [图鉴显隐](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L56-L78)
- **核对导入与构造。** `PlayerHud` 导入 `EventAnnouncer`，但同名字段实际承接两个普通 `Widget` 构成的容器。网络公告入口送往 `ChatHistory`。要改玩家头顶或屏幕边缘的文字，先确认具体发话者的显示路径。[导入](../../../../raw/current/scripts/screens/playerhud.lua#L59) · [容器](../../../../raw/current/scripts/screens/playerhud.lua#L236-L241) · [网络入口](../../../../raw/current/scripts/networking.lua#L31-L37)

## 关键流程

### 左上提示的显示与清除

`Controls` 从普通 `widgets` 路径导入四个提示模块，返回的是接收 `(owner, controls)` 的 `Widget` 子类。按节点名识别图鉴时用 `ScrapbookToast`，也可直接取 `controls.scrapbook_notification`。它们内部创建 `UIAnimButton`，其中图鉴和技能按钮绑定了打开屏幕的回调。若暂停菜单已经打开，`OpenScreenUnderPause` 会把新屏插到顶屏下方，不能把创建时刻当作获焦时刻。[导入](../../../../raw/current/scripts/widgets/controls.lua#L36-L39) · [图鉴按钮](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L12-L19) · [技能按钮](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L12-L19) · [装扮按钮](../../../../raw/current/scripts/widgets/yotbtoast.lua#L12-L19) · [礼物按钮](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L12-L19) · [插入位置](../../../../raw/current/scripts/screens/playerhud.lua#L473-L478)

`Controls.topleft_root` 下的礼物、牛装扮、技能和图鉴提示加入同一个 `toastitems`。它们各用**自己的** `inst` 监听数据事件和 `TheWorld` 的 `continuefrompause`。礼物的数据源是传入的 `owner`，后三者监听 `ThePlayer`。从 redux 暂停菜单继续游戏时，菜单弹栈并解除暂停后发这个世界事件。图鉴重读配置并重新判定显隐，礼物、技能与牛装扮更新手柄帮助。[子控件](../../../../raw/current/scripts/widgets/controls.lua#L103-L125) · [继续游戏](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L196-L201) · [图鉴监听](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L39-L63) · [技能监听](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L26-L30) · [牛装扮监听](../../../../raw/current/scripts/widgets/yotbtoast.lua#L24-L28) · [礼物监听](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L24-L45)

| 提示 | 怎样触发 | 怎样收起或清除 |
|---|---|---|
| [图鉴已更新](../../../../raw/current/scripts/languages/chinese_s.po#L363630-L363632) | `UpdatePlayerScreens` 在条目类型匹配 `SCRAPBOOK_CATS` 时发 `scrapbookupdated`。提示置 `hasnewupdate`，配置 `Profile:GetScrapbookHudDisplay()` 开启、两个隐藏标志都为假且尚未展开时，请求加入槽表，随后播放声音并显示按钮。[事件产生](../../../../raw/current/scripts/scrapbookpartitions.lua#L100-L113) · [配置读取](../../../../raw/current/scripts/playerprofile.lua#L609-L614) · [显示条件](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L66-L78) | 点击请求 `OpenScrapbookScreen`，HUD 创建 redux 图鉴。图鉴 `OnBecomeActive` 在玩家上发 `scrapbookopened`，提示才清待更新标志，若已展开则立即隐藏按钮、请求移除并置 `opened = false`。单独设置隐藏标志也会让已展开的提示按此顺序收起，但保留待更新状态。[点击](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L30-L36) · [导入](../../../../raw/current/scripts/screens/playerhud.lua#L47-L48) · [打开](../../../../raw/current/scripts/screens/playerhud.lua#L743-L747) · [成为活动屏](../../../../raw/current/scripts/screens/redux/scrapbookscreen.lua#L2439-L2442) · [两个分支](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L56-L78) |
| [获得洞察！](../../../../raw/current/scripts/languages/chinese_s.po#L369255-L369257) | 例如在 `AddSkillXP` 的本机界面分支，未忽略经验且有可用技能点时置 `ThePlayer.new_skill_available_popup` 并发 `newskillpointupdated`。标记为真、`owner.player_classified` 存在且两个隐藏标志均为假时，尚未展开的提示请求加入槽表并置 `opened = true`。按钮初始禁用，已在展开位置就直接调 `EnableClick`，否则等下移动画结束再调。[设置标记](../../../../raw/current/scripts/components/skilltreeupdater.lua#L170-L199) · [按钮](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L18-L28) · [展开与收起](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L85-L119) · [启用](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L50-L57) | 点击调用 `OpenPlayerInfoScreen()`，无参走玩家信息弹窗。技能树控件对本机非只读目标清标记并再次通知。收起时先置 `opened = false` 并禁用按钮。已在原位就立即请求移除，否则等回程完成。[点击](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L39-L41) · [HUD 分支](../../../../raw/current/scripts/screens/playerhud.lua#L721-L730) · [清标记](../../../../raw/current/scripts/widgets/redux/skilltreewidget.lua#L163-L168) · [禁用](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L77-L81) |
| [全新的皮弗娄牛装扮选项！](../../../../raw/current/scripts/languages/chinese_s.po#L435740-L435742) | 新款式解锁动作调用玩家方法，活动开启且有载体时置 `hasyotbskin`。载体在父玩家有 HUD 时发 `yotbskinupdate`。提示重读该网络布尔值。值为真、两个隐藏标志均为假且尚未展开时，请求加入槽表并置 `opened = true`，需要位移时才下移。[动作分支](../../../../raw/current/scripts/actions.lua#L5628-L5644) · [活动条件](../../../../raw/current/scripts/prefabs/player_common.lua#L71-L80) · [字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1573) · [监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1253) · [事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L943-L950) · [重读](../../../../raw/current/scripts/widgets/yotbtoast.lua#L46-L74) | `Groomer:BeginChanging` 调用已设置的回调，若操作玩家有载体则清标志。提示收起时先置 `opened = false`。已在原位就立即请求移除，否则等回程完成。该类创建时禁用按钮，下移没有接技能提示的启用回调，不应把它当作点击领取入口。[回调挂接](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L241-L242) · [调用](../../../../raw/current/scripts/components/groomer.lua#L141-L143) · [清标志](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L151-L153) · [构造](../../../../raw/current/scripts/widgets/yotbtoast.lua#L12-L42) · [动画](../../../../raw/current/scripts/widgets/yotbtoast.lua#L49-L74) |
| 礼物 `GiftItemToast` | `giftreceiverupdate` 先按 `numitems` 更新显隐，再按 `active` 切换点击。数量大于零且两个隐藏标志均为假时，尚未展开的提示请求加入槽表。若要求立即显示或已到位，会清 `do_instant`，按钮已启用才调 `OnClickEnabled`。[礼物事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L954-L961) · [处理顺序](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L24-L31) · [数量](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L129-L137) | 数量归零会禁用按钮。归零或任一隐藏标志为真时，已展开的提示收起，已归位就立即请求移除，否则等回程完成。`active` 为假会禁用点击，单凭这一项不会收起提示。[礼物显隐](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L67-L112) · [启用](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L162-L172) · [禁用](../../../../raw/current/scripts/widgets/giftitemtoast.lua#L191-L196) |

礼物、技能和牛装扮切换展开状态时都会无参调用 `root:CancelMoveTo()`，清掉上一次位移的完成回调。需要动画时下移 1 秒，回程 0.5 秒。[根节点位移](../../../../raw/current/scripts/widgets/widget.lua#L173-L184) · [取消和替换回调](../../../../raw/current/scripts/components/uianim.lua#L95-L112)

### 手柄、焦点和点击

- 打开手柄物品栏或制作菜单时，HUD 批量调用 `ToggleController(true)`，关闭时传 `false`。另一路由 `Controls:TriggerToggleCrafting(hide)` 向提示及实现了 `ToggleCrafting` 的状态栏传参，`true` 表示隐藏。未阻断时，隐藏或显示组合栏会分别传 `true` 或 `false`。组合栏已显示时，进入或解除动作阻断也会这样通知，与 `craftingshown_toggle` 无关。阻断期间再切换组合栏则跳过这一路。[制作菜单](../../../../raw/current/scripts/screens/playerhud.lua#L1214-L1242) · [物品栏](../../../../raw/current/scripts/screens/playerhud.lua#L1066-L1090) · [阻断通知](../../../../raw/current/scripts/widgets/controls.lua#L1062-L1083)、[显示组合栏](../../../../raw/current/scripts/widgets/controls.lua#L1086-L1102)、[隐藏组合栏](../../../../raw/current/scripts/widgets/controls.lua#L1104-L1122)、[TriggerToggleCrafting](../../../../raw/current/scripts/widgets/controls.lua#L1124-L1131) · [图鉴重判](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L87-L94) · [技能重判](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L127-L134) · [牛装扮重判](../../../../raw/current/scripts/widgets/yotbtoast.lua#L83-L90)
- HUD 失焦和获焦会传 `ToggleHUDFocus`。技能提示更新手柄帮助时要求已接手柄、已展开且 HUD 有焦点，逐帧检查当前检查动作是否为空，有可执行动作时隐藏帮助。动作阻断会让 `GetInspectButtonAction` 返回 `nil`，提示本身是否展开还要看上述隐藏标志。失去条件时可隐藏并停更，移除手柄后再走此检查会销毁已有帮助文本。牛装扮帮助另看攻击目标。[检查候选](../../../../raw/current/scripts/components/playercontroller.lua#L2373-L2382) · [HUD 焦点](../../../../raw/current/scripts/screens/playerhud.lua#L277-L305) · [技能帮助](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L144-L188) · [牛装扮帮助](../../../../raw/current/scripts/widgets/yotbtoast.lua#L101-L126)
- `UIAnimButton:OnControl` 先查启用、焦点和选中状态，匹配按下后在松开时调 `onclick`。HUD 收到 `CONTROL_INSPECT` 按下时先检查信息窗切换条件，再查投票。两处都未消费且无手柄目标才尝试 `InspectSelf`。`CONTROL_INSPECT_SELF` 按下则直接尝试。自查要求 HUD 可见、控制器启用、未被动作选择器阻断、无人机电击遮罩未显示且能查到本机客户端记录。条件不足返回 `false`。返回 `true` 只表示调用了信息窗切换方法，也可能只关掉换装窗。若继续走到末段，复活、礼物后才检查技能提示。即使自查失败，技能的 `CheckControl` 仍可在 `shown` 且按下 `CONTROL_INSPECT_SELF` 时消费输入。这个分支未调用图鉴或牛装扮的同名方法。[按钮输入](../../../../raw/current/scripts/widgets/uianimbutton.lua#L48-L81) · [检查自身](../../../../raw/current/scripts/screens/playerhud.lua#L1417-L1462) · [切换方法](../../../../raw/current/scripts/screens/playerhud.lua#L449-L456) · [末段分派](../../../../raw/current/scripts/screens/playerhud.lua#L1521-L1530) · [技能方法](../../../../raw/current/scripts/widgets/skilltreetoast.lua#L138-L140) · [图鉴方法](../../../../raw/current/scripts/widgets/scrapbooktoast.lua#L98-L100) · [牛装扮方法](../../../../raw/current/scripts/widgets/yotbtoast.lua#L94-L98)

全动作阻断状态切换时，玩家有 HUD 才调用 `BlockCraftingActions`，再由玩家发 `blockallactions` 布尔值。移除仍在阻断的选择器时，可以直接发 `false`，不能据此断定 HUD 已恢复显示。[状态切换](../../../../raw/current/scripts/components/playeractionpicker.lua#L80-L99) · [移除选择器](../../../../raw/current/scripts/components/playeractionpicker.lua#L27-L39)

### 保存与网络指示器

**保存动画看定时任务。** 普通世界网络实体装 `autosaver`，由该实体监听自身 `issavingdirty`。值为真且本机玩家有 HUD 时，若该 HUD 还没有结束任务就调 `saving:StartSave()`，已有则取消旧任务。两种情况都重新安排 3 秒后的结束任务，届时检查 HUD 实体仍有效才调 `EndSave`，再清除任务记录。[组件](../../../../raw/current/scripts/prefabs/world_network.lua#L54-L57) · [同步位](../../../../raw/current/scripts/components/autosaver.lua#L32) · [监听](../../../../raw/current/scripts/components/autosaver.lua#L188) · [调度](../../../../raw/current/scripts/components/autosaver.lua#L134-L147) · [结束](../../../../raw/current/scripts/components/autosaver.lua#L38-L42)

`SavingIndicator` 初始隐藏并关闭暂停更新。开始时显示父控件、播前奏、排 0.5 秒后显示文字并接循环。结束方法隐藏文字并播尾声，未调用父控件的 `Hide`。这些时长描述界面任务，不能用动画结束确认存档写盘成功。[构造](../../../../raw/current/scripts/widgets/savingindicator.lua#L5-L25) · [模拟任务](../../../../raw/current/scripts/widgets/widget.lua#L34-L43) · [动画起止](../../../../raw/current/scripts/widgets/savingindicator.lua#L36-L44)

**网络图标看状态优先级。** `TheNet:GetIsClient()` 为真时，`Controls` 直接创建左上 `desyncroot` 并挂 `Desync(owner)`。该控件先隐藏并启动更新，用自己的 `inst` 监听玩家的 `desync_waiting`、`desync_buffering` 和 `desync_resumed`。[宿主与平台分支](../../../../raw/current/scripts/widgets/controls.lua#L398-L407) · [初始化与事件](../../../../raw/current/scripts/widgets/desync.lua#L19-L47)

1. 首次性能检查延迟为 3 秒，之后按 0.5 秒间隔重新计时。默认取玩家的 `netscore`，等于 1 为警告，大于 1 为警报。`WIN32_RAIL` 入口还调用 `ShowHostPerf()`，改为顺序遍历客户端表，遇到正 `performance` 可直接选主机警告或警报，处理到本人记录也可能提前返回。[常量和图标](../../../../raw/current/scripts/widgets/desync.lua#L5-L16) · [检查时机](../../../../raw/current/scripts/widgets/desync.lua#L50-L58) · [选择分支](../../../../raw/current/scripts/widgets/desync.lua#L87-L122)
2. 等待或缓冲期间，性能变化可以更新缓存。恢复事件调用无参 `SetState()`，回落到当前性能状态，仍可能显示警告。更新函数先检查性能再看显隐，闪烁周期交界才处理切图或隐藏。[优先级](../../../../raw/current/scripts/widgets/desync.lua#L125-L151) · [闪烁与隐藏](../../../../raw/current/scripts/widgets/desync.lua#L50-L82)

### 地图入口与暂停文字

| 要改的行为 | 应查位置 |
|---|---|
| 隐藏右下整组或单独隐藏地图键 | `Controls:OnUpdate` 非重启路径下，有手柄则隐藏整组并按需清焦点，否则显示并刷新本地化键名。另一路 `OnPlayerHUDDirty` 在地图控件不可见或模式禁止小地图时会先弹出活动地图，再调 `HideMapButton`，这个方法只隐藏地图键并移动暂停键。[整组](../../../../raw/current/scripts/widgets/controls.lua#L607-L631) · [同步字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1485-L1489) · [监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1228) · [同步显隐](../../../../raw/current/scripts/prefabs/player_classified.lua#L834-L848) · [刷新与按钮布局](../../../../raw/current/scripts/widgets/mapcontrols.lua#L51-L71) |
| 点击地图键或松开地图控制键 | 图像按钮获焦且可用时走匹配按下、松开回调。地图点击与 HUD 松开 `CONTROL_MAP` 都能到 `Controls:ToggleMap`。有玩家和 HUD 时，`quagmire` 选择食谱，其他模式还要允许小地图。对应分支有活动地图则弹出，新开要求控制器存在、载体可读、控制器启用、地图控件可见且 HUD 存在。若活动屏为玩家状态页先弹出它。[按钮](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L216) · [回调](../../../../raw/current/scripts/widgets/mapcontrols.lua#L5-L11) · [键位](../../../../raw/current/scripts/screens/playerhud.lua#L1529-L1539) · [切换](../../../../raw/current/scripts/widgets/controls.lua#L1006-L1025) · [控制条件](../../../../raw/current/scripts/components/playercontroller.lua#L507-L511) |
| 地图屏里的第二套按钮 | HUD 以活动屏名字 `MapScreen` 判断是否打开，普通地图和食谱都用此名。没有接入手柄时，两屏各自挂右下控件，缩放父层监听 `owner.HUD.inst` 的 `refreshhudsize`。地图隐藏暂停键，食谱再隐藏两个旋转键。[判断](../../../../raw/current/scripts/screens/playerhud.lua#L1178-L1185) · [地图父层](../../../../raw/current/scripts/screens/mapscreen.lua#L17-L35) · [食谱命名](../../../../raw/current/scripts/screens/quagmire_recipebookscreen.lua#L8-L10) · [食谱父层](../../../../raw/current/scripts/screens/quagmire_recipebookscreen.lua#L30-L47) |
| 旋转与打开暂停菜单 | 转向按钮调用玩家控制器的 `RotLeft/RotRight`，先检查相机可控或有 `using_drone_remote` 标签。未暂停的无速度参数路径每次改目标角 45 度，暂停时还要求地图打开才转并立即对齐。暂停按钮在 `IsPaused()` 为假时压入 redux 暂停菜单。[回调与按钮绑定](../../../../raw/current/scripts/widgets/mapcontrols.lua#L3-L48) · [相机分支](../../../../raw/current/scripts/components/playercontroller.lua#L1478-L1512) · [[reference/mechanisms/ui/pause-options-button-input|暂停菜单按钮与焦点]] |

服务器暂停文字由 `OnServerPauseDirty` 分发。传给前端的是 `pause and source or autopause and "autopause" or nil`，单独的 `gameautopause` 没有文字。前端创建并初始隐藏 `widgets/redux/serverpausewidget`，更新时按自动暂停、`[Host]`、本机用户名、其他非 `nil` 来源的顺序选文案，`nil` 时清空并隐藏。[暂停参数](../../../../raw/current/scripts/mainfunctions.lua#L793) · [状态分发](../../../../raw/current/scripts/mainfunctions.lua#L825-L834) · [导入](../../../../raw/current/scripts/frontend.lua#L14) · [创建](../../../../raw/current/scripts/frontend.lua#L73-L75) · [转发](../../../../raw/current/scripts/frontend.lua#L1637-L1638) · [文字分支](../../../../raw/current/scripts/widgets/redux/serverpausewidget.lua#L18-L35) · [自动暂停译文](../../../../raw/current/scripts/languages/chinese_s.po#L441300-L441302)

HUD 收到的是 `pause`，是否显示底幕另看 `Profile:GetHidePauseUnderlay()`。压入新屏以及弹出后栈顶变化且仍有屏幕时，前端重置文字偏移并检查新顶屏的 `OffsetServerPausedWidget`。玩家 HUD 用自己的公告容器位置提供偏移。[底幕与偏移](../../../../raw/current/scripts/screens/playerhud.lua#L1790-L1802) · [压入](../../../../raw/current/scripts/frontend.lua#L987-L994) · [弹出后](../../../../raw/current/scripts/frontend.lua#L1132-L1140)

## 典型接入

### 改公告控件后，游戏里的消息仍没变

1. 先按入口分流。网络公告有消息时调用 `ChatHistory:OnAnnouncement`，`join_server` 为真会提前返回。正常写入历史后通知监听者。HUD 网络队列由 `Controls` 引入 redux 版，队列订阅聊天历史，`Kill` 时显式退订。[历史入口](../../../../raw/current/scripts/chathistory.lua#L27-L29) · [写入和通知](../../../../raw/current/scripts/chathistory.lua#L169-L174) · [队列版本](../../../../raw/current/scripts/widgets/controls.lua#L32) · [网络队列](../../../../raw/current/scripts/widgets/controls.lua#L235-L243) · [订阅与释放](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L41-L59)
2. 另看独立的 `EventAnnouncer` 类。构造时预建普通 `AnnouncementWidget`，`ShowNewAnnouncement` 补默认颜色后才调用子控件。子控件写文字和图标，默认停留 7 秒、再淡出 2 秒，透明度降到零或以下就停更并隐藏。直接调用子控件需传颜色表，方法虽给文字颜色回退值，下一行仍访问原参数的第 4 项。[预建](../../../../raw/current/scripts/widgets/eventannouncer.lua#L5-L31) · [普通公告](../../../../raw/current/scripts/widgets/eventannouncer.lua#L105-L121) · [子控件赋值](../../../../raw/current/scripts/widgets/announcementwidget.lua#L135-L149) · [淡出](../../../../raw/current/scripts/widgets/announcementwidget.lua#L36-L45)
3. 还有借用容器的发话者。例如 `lavaarena_boarlord` 的对话回调在玩家和 HUD 有效时，给 `HUD.eventannouncer` 添加自建文字和头像动画。结束时可延迟销毁，新对话可取消待执行任务。子根移除时监听者恢复父层位置并按活动屏更新暂停文字偏移。[接线](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L107-L117) · [实际构造](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L21-L38) · [清理任务](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L11-L16) · [解绑位置与续话](../../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L56-L83)

## 常见陷阱与限制

- **多个提示同时存在时检查槽表。** `ManageToast(self)` 顺序检查四格，先遇到自身就停，先遇到空位就写入并定位。四格全满时不分配新位置，调用方仍继续展开。`ManageToast(self, true)` 找到目标后才把后续各格依次前移并清空末格，位置不同的提示用 0.3 秒移到新位置。例如连续两格 `[A, B]` 移除 B 后仍保留 A，移除未登记的 C 不改变排位。[四个槽位](../../../../raw/current/scripts/widgets/controls.lua#L103-L109) · [逐格处理](../../../../raw/current/scripts/widgets/controls.lua#L445-L477)
- **数字延迟和气泡只核到独立类。** 在本版 `scripts` 的 Lua 文件中检索模块路径、类名、构造和公告方法，未定位 `Ping`、`SpeechBubble` 或 `EventAnnouncer` 的 HUD 实例化调用。`Ping` 若实例化会逐帧读 `GetAveragePing()`，负值归零，变化时按 100 和 300 两个分界更新文字颜色。它的判据不能套给 `Desync`。[数字控件](../../../../raw/current/scripts/widgets/ping.lua#L8-L35)
- **气泡换目标时核对字段。** `SpeechBubble` 构造读取 `bubble_atlast`、`target_symbol`，`SetTarget` 却写 `self.symbol`。逐帧投影仍读 `target_symbol`，遇符号列表取离屏幕中心最近的投影。目标有效时按 HUD 缩放限制位置，投影出屏显示头像。构造和设文字各主动刷新一次，`OnShow` 开始持续更新，`OnHide` 停止。[构造](../../../../raw/current/scripts/widgets/speechbubble.lua#L17-L42) · [文字和目标](../../../../raw/current/scripts/widgets/speechbubble.lua#L48-L65) · [更新与投影](../../../../raw/current/scripts/widgets/speechbubble.lua#L75-L110) · [出屏和限位](../../../../raw/current/scripts/widgets/speechbubble.lua#L146-L176)
- **收起提示与销毁 HUD 的清理范围不同。** 收起后控件仍需接收下一次通知。HUD 销毁时转到 `Screen.OnDestroy`，沿子树执行 `Kill`，控件实体移除时清掉其事件回调和任务。前端的暂停文字不在这棵 HUD 子树内。[HUD 销毁](../../../../raw/current/scripts/screens/playerhud.lua#L248-L257) · [屏幕](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) · [递归清理](../../../../raw/current/scripts/widgets/widget.lua#L291-L333) · [实体移除](../../../../raw/current/scripts/entityscript.lua#L1749-L1754)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。提示先定位再补位，回程已到位立即移除。切换动作阻断也可通知提示，自查失败返回 false 后技能提示仍可能消费输入。仅静态核对，未实机测试。
- 源码审阅覆盖提示标志、监听源、输入和排位，保存与网络状态、地图及暂停屏切换，以及公告、气泡的构造边界。
- 未覆盖原生引擎的网络事件派发、全部活动流程或外部动态加载。
- 未运行游戏，未实测动画时序、平台表现或资源可用性。

排查右上角的角色专属数值或世界坐标进度环，见 [[reference/mechanisms/ui/character-and-pet-meters|角色与宠物徽章怎样刷新，动作进度环何时消失]]。

返回 [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]]。
