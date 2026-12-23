---
title: 小丑牌局、检查专用镜、裂隙确认与交易小店弹窗
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 区分 HUD 小游戏、建造容器确认和交易小店菜单，查关闭时上报什么、何时等待回包。
aliases: [小丑牌局, 检查专用镜谜题, 野心的代价, 奇妙的东西, 木牌弹窗, BalatroWidget, InspectaclesScreen, RiftConfirmScreen, BirdInteractScreen, WoodenSignPopup]
tags: [mechanism, ui, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - languages/chinese_s.po
  - screens/playerhud.lua
  - frontend.lua
  - screens/redux/balatroscreen.lua
  - screens/redux/inspectaclesscreen.lua
  - containers.lua
  - screens/tradescreen.lua
  - prefabs/balatro_machine.lua
  - prefabs/balatro_util.lua
  - stategraphs/SGwilson.lua
  - popupmanager.lua
  - widgets/redux/balatrowidget.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - entityscript.lua
  - prefabs/hats.lua
  - components/inspectaclesparticipant.lua
  - prefabs/player_classified.lua
  - widgets/redux/inspectacleswidget.lua
  - prefabs/charlie_hand.lua
  - prefabs/wagstaff_npc.lua
  - components/playercontroller.lua
  - screens/redux/riftconfirmscreen.lua
  - networkclientrpc.lua
  - actions.lua
  - components/constructionbuilder.lua
  - screens/redux/playersummaryscreen.lua
  - screens/redux/birdinteractscreen.lua
  - screens/redux/woodensignpopup.lua
reliability: verified
validation: source-reviewed
status: active
---

# 小丑牌局、检查专用镜、裂隙确认与交易小店弹窗

## 快速判断

- **优先使用**　小丑与检查专用镜由玩家 HUD 创建游戏屏，先关同类旧实例，再按暂停屏位置插入。两者在建出游戏控件后都把默认焦点交给它。[chinese_s.po:341720](../../../../raw/current/scripts/languages/chinese_s.po#L341720-L341722) [chinese_s.po:346900](../../../../raw/current/scripts/languages/chinese_s.po#L346900-L346902) [playerhud.lua:759](../../../../raw/current/scripts/screens/playerhud.lua#L759-L790) [balatroscreen.lua:27](../../../../raw/current/scripts/screens/redux/balatroscreen.lua#L27-L30) [inspectaclesscreen.lua:38](../../../../raw/current/scripts/screens/redux/inspectaclesscreen.lua#L38-L42)
- **重要副作用**　牌局通过过程消息换牌，销毁时不上传分数。检查专用镜销毁时提交一个由解题表是否为空决定的数字。公共收发路径见 [[reference/mechanisms/ui/dialogs-and-subscreens|弹窗与子面板切换]]。[balatroscreen.lua:45](../../../../raw/current/scripts/screens/redux/balatroscreen.lua#L45-L64) [inspectaclesscreen.lua:44](../../../../raw/current/scripts/screens/redux/inspectaclesscreen.lua#L44-L56)
- **修改边界**　裂隙确认挂在建造容器。「奇妙的东西」与木牌弹窗在前端交易小店文件里，不能按名字把它们接到世界里的鸟笼或木牌上。[containers.lua:622](../../../../raw/current/scripts/containers.lua#L622-L644) [tradescreen.lua:545](../../../../raw/current/scripts/screens/tradescreen.lua#L545-L565) [tradescreen.lua:1343](../../../../raw/current/scripts/screens/tradescreen.lua#L1343-L1356)

## 关键流程

### 牌局弃牌后为什么会等回包

1. 机器激活后登记当前用户，轮次设为 1，抽取三个候选小丑与五张牌，监听操作者的移除、关闭和过程消息，转入 `playingbalatro`。角色读取机器的初始数据打开弹窗，客户端把顺序参数还原为两个表。[balatro_machine.lua:731](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L731-L746) [balatro_machine.lua:220](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L220-L237) [balatro_util.lua:38](../../../../raw/current/scripts/prefabs/balatro_util.lua#L38-L39) [balatro_machine.lua:639](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L639-L660) [SGwilson.lua:7403](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L7403-L7410) [popupmanager.lua:207](../../../../raw/current/scripts/popupmanager.lua#L207-L214)
2. `BalatroWidget` 把选择发成 `CHOOSE_JOKER`。机器检查消息类型和当前操作者，选择需为有效候选且尚未选定。`DISCARD_CARDS` 还要求已选小丑、轮次小于 3、弃牌值通过无符号整数检查。通过后先加一轮，即使跳过也会推进。[balatrowidget.lua:755](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L755-L761) [balatro_machine.lua:544](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L544-L584) [balatro_machine.lua:615](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L615-L636)
3. 控件在发送正值前先开始等待。机器对非零值换牌并发 `NEW_CARDS`，控件的 `inst` 监听玩家的 `client_popupmessage`，按 ID 填 `newslots` 并进入 `ReceiveDeal` 清等待状态。零值跳过，发送后本地直接进入该函数。等待累计超过 1.5 秒会尝试动画关闭。[balatrowidget.lua:1555](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L1555-L1576) [balatro_machine.lua:588](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L588-L609) [balatrowidget.lua:346](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L346-L379) [balatrowidget.lua:13](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L13) [balatrowidget.lua:1933](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L1933-L1944)
4. 进入第 3 轮由机器记录分数档。关闭时检查当前用户，已选小丑却还没有成绩会取 `#REWARDS`，按档位有无对应项走奖励序列或无奖励回调，再解绑玩家监听、通知退出并重置当前局。角色也会因看不见目标或距离检查失败退出，退出时通知隐藏并恢复控制。[balatro_machine.lua:611](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L611-L613) [balatro_machine.lua:508](../../../../raw/current/scripts/prefabs/balatro_machine.lua#L508-L542) [SGwilson.lua:7412](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L7412-L7449)

取消或返回松开由游戏控件接收，调用父屏动画关闭。停止更新和音效后，背景的 `animover` 回调弹出父屏。屏幕销毁时清目标的本地静音标记、弹出混音、读取分数供调试，再发无参数关闭。屏幕里的自动暂停调用是注释。默认销毁链移除 UI 实体时一并清监听与任务。[balatrowidget.lua:2053](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L2053-L2062) [balatroscreen.lua:74](../../../../raw/current/scripts/screens/redux/balatroscreen.lua#L74-L79) [balatrowidget.lua:680](../../../../raw/current/scripts/widgets/redux/balatrowidget.lua#L680-L689) [balatroscreen.lua:32](../../../../raw/current/scripts/screens/redux/balatroscreen.lua#L32-L63) [screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L22) [widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L334) [entityscript.lua:1747](../../../../raw/current/scripts/entityscript.lua#L1747-L1754) [entityscript.lua:1258](../../../../raw/current/scripts/entityscript.lua#L1258-L1271)

### 检查专用镜如何辨认解题状态

- **进入**　帽子使用回调要求有持有者、参与组件、能看见目标且足够接近。`NONE` 或 `FREE` 开头的游戏直接调用结束流程。其余转入 `inspectacles_open` 并请求显示，停止使用时有持有者与参与组件才发隐藏请求。[hats.lua:5075](../../../../raw/current/scripts/prefabs/hats.lua#L5075-L5076) [hats.lua:5004](../../../../raw/current/scripts/prefabs/hats.lua#L5004-L5041) [inspectaclesparticipant.lua:164](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L164-L194) [popupmanager.lua:189](../../../../raw/current/scripts/popupmanager.lua#L189-L201)
- **填题**　组件向 `player_classified` 写游戏编号与坐标。其脏事件回调在父对象上发 `inspectaclesgamechanged`。本地玩家的参与组件按编号清缓存或重建题面。控件从 `GetCLIENTDetails` 取题，重置数据游标、建界面并将焦点指向中心格。[inspectaclesparticipant.lua:199](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L199-L223) [player_classified.lua:1270](../../../../raw/current/scripts/prefabs/player_classified.lua#L1270) [player_classified.lua:493](../../../../raw/current/scripts/prefabs/player_classified.lua#L493-L501) [inspectaclesparticipant.lua:133](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L133-L149) [inspectacleswidget.lua:77](../../../../raw/current/scripts/widgets/redux/inspectacleswidget.lua#L77-L87)
- **关闭**　操作会写入或移除父屏 `solution` 中的项。`CheckSolvedState` 发现表空且未判解开才开始成功动画，更新完成后关闭。背景点击或取消也可走关闭动画，在背景 `animover` 回调中以 `PopScreen(self.parentscreen)` 指定要弹出的屏。若构造时缺少参与组件，屏幕不创建游戏控件也不请求自动暂停，只在持有者上安排零延时任务。任务执行时无 `game`，调用无参 `PopScreen()` 尝试弹出当时的栈顶。若 HUD 把本屏插在暂停屏下方且暂停屏仍在栈顶，被弹出的是暂停屏，检查专用镜屏还留在栈内。[playerhud.lua:759](../../../../raw/current/scripts/screens/playerhud.lua#L759-L763) [playerhud.lua:473](../../../../raw/current/scripts/screens/playerhud.lua#L473-L479) [playerhud.lua:1163](../../../../raw/current/scripts/screens/playerhud.lua#L1163-L1166) [frontend.lua:965](../../../../raw/current/scripts/frontend.lua#L965-L971) [frontend.lua:1099](../../../../raw/current/scripts/frontend.lua#L1099-L1127) [inspectacleswidget.lua:278](../../../../raw/current/scripts/widgets/redux/inspectacleswidget.lua#L278-L287) [inspectacleswidget.lua:318](../../../../raw/current/scripts/widgets/redux/inspectacleswidget.lua#L318-L330) [inspectacleswidget.lua:109](../../../../raw/current/scripts/widgets/redux/inspectacleswidget.lua#L109-L146) [inspectaclesscreen.lua:7](../../../../raw/current/scripts/screens/redux/inspectaclesscreen.lua#L7-L42) [inspectaclesscreen.lua:66](../../../../raw/current/scripts/screens/redux/inspectaclesscreen.lua#L66-L84)
- **判定**　检查专用镜屏实际执行 `OnDestroy` 时才上报。仅建过游戏控件时撤销自动暂停请求，随后无论是否建过控件，都按 `solution` 表空传 0、非空传 1。主模拟组件收到匹配关闭时以 0 兜底，`CheckGameSolution` 检查是否为 0。`FinishCurrentGame` 仍会拒绝非主模拟、隐藏、无当前游戏或分片不符的情况，通过后才调用奖励、清游戏、应用冷却并刷新。[inspectaclesscreen.lua:44](../../../../raw/current/scripts/screens/redux/inspectaclesscreen.lua#L44-L56) [inspectaclesparticipant.lua:57](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L57-L64) [inspectaclesparticipant.lua:122](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L122-L131) [inspectaclesparticipant.lua:221](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L221-L223) [inspectaclesparticipant.lua:346](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L346-L355)

### 裂隙确认为什么没弹出或没执行

暗影和月亮建造容器共用配置，宿主分配各自文案，简中标题同为「野心的代价」。按钮处理检查操作者有 HUD、容器非空、能取到工地与配方，逐项用容器新增数量加已有槽数量比较需求。满足才压确认框。未接管时按钮函数直接尝试动作，手柄场景动作也会查 `overrideactionfn`。[charlie_hand.lua:369](../../../../raw/current/scripts/prefabs/charlie_hand.lua#L369-L378) [wagstaff_npc.lua:1744](../../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1744-L1753) [chinese_s.po:446410](../../../../raw/current/scripts/languages/chinese_s.po#L446410-L446412) [chinese_s.po:446430](../../../../raw/current/scripts/languages/chinese_s.po#L446430-L446432) [containers.lua:575](../../../../raw/current/scripts/containers.lua#L575-L601) [containers.lua:615](../../../../raw/current/scripts/containers.lua#L615-L644) [playercontroller.lua:1088](../../../../raw/current/scripts/components/playercontroller.lua#L1088-L1105)

`RiftConfirmScreen` 继承 Redux 弹窗，构造与销毁配对调用自动暂停。输入先交普通弹窗的基类。未消费时，只有距构造的静态 tick 差大于 1 才记下按键。无记录的松开直接吞掉，有记录才清标记并交按钮控制函数，避免打开弹窗的那次松开立即取消。[riftconfirmscreen.lua:1](../../../../raw/current/scripts/screens/redux/riftconfirmscreen.lua#L1-L35)

返回仅弹屏。确认先尝试动作再弹屏，有主模拟容器直接执行，否则需容器副本不忙才发按钮 RPC。服务端要求控制器启用、角色非忙、玩家开着该容器并通过按钮检查，重新调用按钮函数。动作还要对应正在建造的目标和非空容器，`FinishConstruction` 检查工地启用与 `constructing` 状态再进入 `construct_pst`。弹窗消失无法证明裂隙已开启。[containers.lua:603](../../../../raw/current/scripts/containers.lua#L603-L638) [networkclientrpc.lua:551](../../../../raw/current/scripts/networkclientrpc.lua#L551-L566) [actions.lua:4522](../../../../raw/current/scripts/actions.lua#L4522-L4533) [constructionbuilder.lua:110](../../../../raw/current/scripts/components/constructionbuilder.lua#L110-L125)

## 典型接入

### 修改交易小店的小游戏入口

玩家总览的交易按钮转入 `TradeScreen`。未在退出且基类放行时，按下 `CONTROL_MENU_R2` 置一次性激活跳过标志并压 `BirdInteractScreen`。其「奇妙的东西」菜单有四种鸟相关入口和小猫入口，按钮先弹出该屏再调用相应动画控件的点击函数。普通取消松开只弹屏。交易屏再次激活会清跳过标志并提前返回。[playersummaryscreen.lua:12](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L12) [playersummaryscreen.lua:316](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L316-L321) [tradescreen.lua:1281](../../../../raw/current/scripts/screens/tradescreen.lua#L1281-L1286) [tradescreen.lua:1328](../../../../raw/current/scripts/screens/tradescreen.lua#L1328-L1357) [birdinteractscreen.lua:29](../../../../raw/current/scripts/screens/redux/birdinteractscreen.lua#L29-L53) [chinese_s.po:446495](../../../../raw/current/scripts/languages/chinese_s.po#L446495-L446497) [tradescreen.lua:157](../../../../raw/current/scripts/screens/tradescreen.lua#L157-L163) [tradescreen.lua:214](../../../../raw/current/scripts/screens/tradescreen.lua#L214-L220) [tradescreen.lua:535](../../../../raw/current/scripts/screens/tradescreen.lua#L535-L541)

`WoodenSignPopup` 使用交易木板背景，默认焦点给底部动作区。多按钮才有取消触发末项的兜底。小店暂停营业分支只传一个确认按钮，点击后先调用 `PopScreen()` 关闭当前木牌弹窗，再调用 `FadeBack()` 启动退出交易屏的淡出流程，随后将 `self.quitting` 置为 `true`。此版 `IS_OPEN_FOR_BUSINESS` 为真，正常激活不进入这条分支。[woodensignpopup.lua:65](../../../../raw/current/scripts/screens/redux/woodensignpopup.lua#L65-L100) [tradescreen.lua:32](../../../../raw/current/scripts/screens/tradescreen.lua#L32) [tradescreen.lua:545](../../../../raw/current/scripts/screens/tradescreen.lua#L545-L565) [chinese_s.po:447660](../../../../raw/current/scripts/languages/chinese_s.po#L447660-L447662)

## 常见陷阱与限制

检查专用镜的组件移除函数用 `OnClosePopup_Bridge` 去移除 `inspectaclesgamechanged`，注册时传的却是 `OnInspectaclesGameChanged_Bridge`。移除函数按事件、来源和回调移除监听。若只移组件而保留玩家实体，应核对这个回调配对。[entityscript.lua:1249](../../../../raw/current/scripts/entityscript.lua#L1249-L1256) 整个实体被移除时另有统一清理。[inspectaclesparticipant.lua:20](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L20-L46) [entityscript.lua:1747](../../../../raw/current/scripts/entityscript.lua#L1747-L1754)

## 验证记录

- 源码审阅覆盖五类宿主、输入与动画、牌局换牌、解题判定、建造提交和监听清理。
- 未覆盖奖励全表、裂隙后续世界事件、实际网络时延和资源播放。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
