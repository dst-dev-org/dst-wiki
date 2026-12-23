---
title: HUD 与大厅的聊天输入、历史和消息队列
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查游戏内输入怎样分流斜线指令，聊天历史如何驱动 HUD 淡出、输入屏回看与 Redux 大厅多行滚动。
aliases: [聊天记录消失, 聊天刷屏, 悄悄话, 大厅聊天, ChatHistory, ChatInputScreen, ChatQueue, ScrollableChatQueue, ChatSidebar, LobbyChatQueue]
tags: [mechanism, ui, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - chathistory.lua
  - constants.lua
  - frontend.lua
  - languages/chinese_s.po
  - main.lua
  - mainfunctions.lua
  - networkclientrpc.lua
  - networking.lua
  - screens/chatinputscreen.lua
  - screens/lobbyscreen.lua
  - screens/playerhud.lua
  - screens/redux/lobbyscreen.lua
  - widgets/chatqueue.lua
  - widgets/controls.lua
  - widgets/lobbychatqueue.lua
  - widgets/redux/chatline.lua
  - widgets/redux/chatqueue.lua
  - widgets/redux/chatscrolllist.lua
  - widgets/redux/chatsidebar.lua
  - widgets/redux/lobbychatline.lua
  - widgets/redux/lobbychatqueue.lua
  - widgets/redux/scrollablechatqueue.lua
  - widgets/screen.lua
  - widgets/widget.lua
reliability: verified
validation: source-reviewed
status: active
---

# HUD 与大厅的聊天输入、历史和消息队列

## 快速判断

- **改常驻显示**找玩家 HUD 创建的 `Controls`。其 `chat_queue_root` 下的 `networkchatqueue` 是禁止点击的 Redux `ChatQueue`。上方受直播选项限制的 `sidepanel` 分支也用同一导入，别把它当成普通网络聊天的开关。[screens/playerhud.lua:929-936](../../../../raw/current/scripts/screens/playerhud.lua#L929-L936) [widgets/controls.lua:32](../../../../raw/current/scripts/widgets/controls.lua#L32) [widgets/controls.lua:228-243](../../../../raw/current/scripts/widgets/controls.lua#L228-L243)
- **改回看或输入**找独立的 `ChatInputScreen`。激活时输入框获焦进入编辑，有本地 HUD 时隐藏常驻队列。输入屏自己挂了 Redux `ScrollableChatQueue`，两者各有历史监听。[screens/chatinputscreen.lua:8](../../../../raw/current/scripts/screens/chatinputscreen.lua#L8) [screens/chatinputscreen.lua:25-37](../../../../raw/current/scripts/screens/chatinputscreen.lua#L25-L37) [screens/chatinputscreen.lua:268-270](../../../../raw/current/scripts/screens/chatinputscreen.lua#L268-L270) [widgets/redux/scrollablechatqueue.lua:31-37](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L31-L37) [widgets/redux/chatqueue.lua:39-45](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L39-L45)
- **改选人大厅**沿恢复加载失败时压入的 Redux `LobbyScreen`，找其根节点的 `ChatSidebar`。侧栏分别建玩家列表和聊天区域，后者挂 `LobbyChatQueue`。编辑中大厅会吃掉移动焦点的输入。[mainfunctions.lua:2079-2087](../../../../raw/current/scripts/mainfunctions.lua#L2079-L2087) [screens/redux/lobbyscreen.lua:1](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L1) [screens/redux/lobbyscreen.lua:511](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L511) [screens/redux/lobbyscreen.lua:693-698](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L693-L698) [widgets/redux/chatsidebar.lua:3-4](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L3-L4) [widgets/redux/chatsidebar.lua:29-31](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L29-L31) [widgets/redux/chatsidebar.lua:117-131](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L117-L131)

## 关键流程

### 输入在哪一步变成指令

1. HUD 控制处理走到松键分支后，普通与悄悄话分别传 `false`、`true`，指令和表情入口则预填斜线或冒号。编辑框设长度上限，提交回调把 `DoRun` 排为零延迟任务。再次调用提交方法会先撤掉旧任务，待执行时屏幕的 `OnControl` 直接消费输入。[screens/playerhud.lua:1529](../../../../raw/current/scripts/screens/playerhud.lua#L1529) [screens/playerhud.lua:1569-1584](../../../../raw/current/scripts/screens/playerhud.lua#L1569-L1584) [screens/chatinputscreen.lua:247-252](../../../../raw/current/scripts/screens/chatinputscreen.lua#L247-L252) [screens/chatinputscreen.lua:79-82](../../../../raw/current/scripts/screens/chatinputscreen.lua#L79-L82) [screens/chatinputscreen.lua:182-193](../../../../raw/current/scripts/screens/chatinputscreen.lua#L182-L193)
2. `Run` 去首尾空白并跳过空串。斜线开头先去掉斜线交给 `RunTextUserCommand`，其余内容按 `utf8len` 检查不超过 150，带 `self.whisper` 调 `TheNet:Say`。任务随后关闭屏幕，失活会取消仍挂起的任务并在 HUD 存在时恢复常驻队列。[screens/chatinputscreen.lua:162-185](../../../../raw/current/scripts/screens/chatinputscreen.lua#L162-L185) [constants.lua:2354](../../../../raw/current/scripts/constants.lua#L2354) [screens/chatinputscreen.lua:40-50](../../../../raw/current/scripts/screens/chatinputscreen.lua#L40-L50)
3. 大厅「聊天」框去空白后对非空且未超长的输入先尝试滚到底，再直接 `Say`，随后清空并重新编辑。这个回调没有上述斜线分支。[widgets/redux/chatsidebar.lua:71-90](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L71-L90) [languages/chinese_s.po:436365-436367](../../../../raw/current/scripts/languages/chinese_s.po#L436365-L436367)

### 收到消息后谁能看见

`Networking_Say` 拒绝超长消息。非表情且实体有 `talker` 时先调说话组件，有消息再交历史。历史的 `OnSay` 在 `join_server` 时直接返回。悄悄话须找到发送实体和本地 HUD，并且有目标指示或在视距阈值内。普通悄悄话记录带本地标志，名字前的标记译作「[悄悄话]」。[networking.lua:53-67](../../../../raw/current/scripts/networking.lua#L53-L67) [main.lua:495-498](../../../../raw/current/scripts/main.lua#L495-L498) [chathistory.lua:61-75](../../../../raw/current/scripts/chathistory.lua#L61-L75) [chathistory.lua:95-105](../../../../raw/current/scripts/chathistory.lua#L95-L105) [languages/chinese_s.po:427860-427862](../../../../raw/current/scripts/languages/chinese_s.po#L427860-L427862)

`main` 加载的 `ChatHistory` 是共享实例。正常追加通过检查后，写指针按 100 条循环，保留本次覆盖掉的记录供滚动校正，读取下标 1 表示最新消息。非静默追加才遍历按函数登记的监听表。静默追加也会改变后续回看的内容。[main.lua:259](../../../../raw/current/scripts/main.lua#L259) [chathistory.lua:370](../../../../raw/current/scripts/chathistory.lua#L370) [chathistory.lua:4-13](../../../../raw/current/scripts/chathistory.lua#L4-L13) [chathistory.lua:136-177](../../../../raw/current/scripts/chathistory.lua#L136-L177) [chathistory.lua:230-247](../../../../raw/current/scripts/chathistory.lua#L230-L247)

### 同一份历史怎样显示

**常驻 HUD** 为 7 个 `ChatLine` 分配行位。收到通知后移动过期时间表，最新项按 `GetStaticTime()` 起算 10 秒，之后用 2 秒淡出。完整刷新从最新消息开始折行，倒序填行，多个显示行可共用一个历史下标。平时更新只改透明度。皮肤公告在行控件里另用按钮和物品文字。[widgets/redux/chatqueue.lua:4-14](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L4-L14) [widgets/redux/chatqueue.lua:32-36](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L32-L36) [widgets/redux/chatqueue.lua:62-94](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L62-L94) [widgets/redux/chatqueue.lua:97-137](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L97-L137) [widgets/redux/chatline.lua:126-160](../../../../raw/current/scripts/widgets/redux/chatline.lua#L126-L160)

**输入屏** 用 14 行视窗，另建一行处理非整数偏移。滚动键交给 `ChatScrollList`，刷新时以整数行重算数据、小数部分偏移列表。这里有历史下标就把不透明度设为 1，不套 HUD 倒计时。[widgets/redux/scrollablechatqueue.lua:5-6](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L5-L6) [widgets/redux/scrollablechatqueue.lua:68-89](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L68-L89) [widgets/redux/chatscrolllist.lua:157-169](../../../../raw/current/scripts/widgets/redux/chatscrolllist.lua#L157-L169) [widgets/redux/scrollablechatqueue.lua:242-253](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L242-L253)

- `min_scroll`、`max_scroll` 记录最近一次试滚的结果。目标位置为整数时，列表用目标值加方向试探下一行，当前显示位置可仍在向目标靠近。回调先置 `min_scroll=true`、`max_scroll=false`，试探值大于 0 时直接拒绝，否则清掉 `min_scroll`。向旧消息试滚时，行数不足会留下 `max_scroll=true` 并拒绝，行数够则按下一条消息是否缺失设置该标志。[widgets/redux/chatscrolllist.lua:104-111](../../../../raw/current/scripts/widgets/redux/chatscrolllist.lua#L104-L111) [widgets/redux/chatscrolllist.lua:120-145](../../../../raw/current/scripts/widgets/redux/chatscrolllist.lua#L120-L145) [widgets/redux/scrollablechatqueue.lua:111-140](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L111-L140)
- 收到新消息通知时，若 `max_scroll` 为真且能取到被挤掉的消息行数，就按「删去行数减新增行数」请求即时滚动。否则仅在 `min_scroll` 为假时请求即时滚动 `-lines`，其中 `lines` 是新增行数。即时模式同步移动目标和显示位置，仍受整行试滚检查限制。中途被拒会保留已移动的部分，`PushMessage` 最后仍强制刷新。[widgets/redux/scrollablechatqueue.lua:40-56](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L40-L56) [widgets/redux/scrollablechatqueue.lua:230-239](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L230-L239) [widgets/redux/chatscrolllist.lua:139-153](../../../../raw/current/scripts/widgets/redux/chatscrolllist.lua#L139-L153)
- 例如未接手柄时，向新消息滚一行，目标从 −1 回到 0，两个标志均为假。此时若新增一行且历史足够回滚，目标会退到 −1。若回到 0 后先再向前滚一次，越界被拒并留下 `min_scroll=true`，下次收到通知就只刷新。[widgets/redux/chatscrolllist.lua:26](../../../../raw/current/scripts/widgets/redux/chatscrolllist.lua#L26) [widgets/redux/chatscrolllist.lua:172-187](../../../../raw/current/scripts/widgets/redux/chatscrolllist.lua#L172-L187) [widgets/redux/scrollablechatqueue.lua:111-123](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L111-L123)

**Redux 大厅** 的队列构造时先注册监听，再从旧到新静默重放。首条消息才建 `ScrollableList`，每条建一个 `LobbyChatLine`。排版得到的额外行数决定补多少占位控件，续行显隐会调节主行的显示计数。超过历史容量按整条移除主行及其续行，原先在末尾才主动跟到底。[widgets/redux/lobbychatqueue.lua:11-46](../../../../raw/current/scripts/widgets/redux/lobbychatqueue.lua#L11-L46) [widgets/redux/lobbychatqueue.lua:108-133](../../../../raw/current/scripts/widgets/redux/lobbychatqueue.lua#L108-L133) [widgets/redux/lobbychatline.lua:248-257](../../../../raw/current/scripts/widgets/redux/lobbychatline.lua#L248-L257) [widgets/redux/lobbychatline.lua:301-318](../../../../raw/current/scripts/widgets/redux/lobbychatline.lua#L301-L318) [widgets/redux/lobbychatqueue.lua:135-173](../../../../raw/current/scripts/widgets/redux/lobbychatqueue.lua#L135-L173)

## 典型接入

### 打开聊天时仍想保留未过期的提示

在 HUD 已创建的客户端，沿 `networkchatqueue` 的隐藏和恢复检查。隐藏只停逐帧更新，监听仍可触发完整刷新，恢复也不会把过期时间重置。改造时保留隐藏期间的消息监听与计时，分别用刚到和已经过期的消息检查回到 HUD 时的显示。[widgets/redux/chatqueue.lua:41-58](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L41-L58) [widgets/redux/chatqueue.lua:66-94](../../../../raw/current/scripts/widgets/redux/chatqueue.lua#L66-L94)

若替换控件，应让旧实例走 `Kill`。输入屏正常弹出经 `OnDestroy` 销毁控件树，各队列在自己的 `Kill` 中按原函数移除历史监听。仅把旧控件藏起来会留下回调。[frontend.lua:1109-1116](../../../../raw/current/scripts/frontend.lua#L1109-L1116) [widgets/screen.lua:20-21](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) [widgets/widget.lua:325-333](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) [widgets/redux/scrollablechatqueue.lua:224-227](../../../../raw/current/scripts/widgets/redux/scrollablechatqueue.lua#L224-L227) [widgets/redux/lobbychatqueue.lua:49-52](../../../../raw/current/scripts/widgets/redux/lobbychatqueue.lua#L49-L52) [chathistory.lua:241-246](../../../../raw/current/scripts/chathistory.lua#L241-L246)

## 常见陷阱与限制

- **区分旧队列和 Redux**。本版 Lua 按模块名检索，`widgets/chatqueue` 和 `screens/lobbyscreen` 均未见直接导入。旧 `widgets/chatqueue` 在收到消息时移动私有数组，用 `GetTime` 算到期。旧大厅模块自己建旧 `LobbyChatQueue` 并提供转发方法，往数组末尾追加后取最近 20 个下标范围组行。这里限制的是组行范围。Redux 大厅实际裁剪条件是 `message_count > ChatHistory.MAX_CHAT_HISTORY`。[widgets/chatqueue.lua:126-151](../../../../raw/current/scripts/widgets/chatqueue.lua#L126-L151) [screens/lobbyscreen.lua:10](../../../../raw/current/scripts/screens/lobbyscreen.lua#L10) [screens/lobbyscreen.lua:477-480](../../../../raw/current/scripts/screens/lobbyscreen.lua#L477-L480) [screens/lobbyscreen.lua:509-510](../../../../raw/current/scripts/screens/lobbyscreen.lua#L509-L510) [widgets/lobbychatqueue.lua:5](../../../../raw/current/scripts/widgets/lobbychatqueue.lua#L5) [widgets/lobbychatqueue.lua:80-106](../../../../raw/current/scripts/widgets/lobbychatqueue.lua#L80-L106) [widgets/redux/lobbychatqueue.lua:152-161](../../../../raw/current/scripts/widgets/redux/lobbychatqueue.lua#L152-L161)
- **切换实例与请求补发要分开查**。当前资源集为 `BACKEND` 时会把历史连同写指针编码进实例参数。新实例有该数据且不走前端重置时恢复，重设请求起点。[mainfunctions.lua:1575-1578](../../../../raw/current/scripts/mainfunctions.lua#L1575-L1578) [main.lua:500-513](../../../../raw/current/scripts/main.lua#L500-L513) [chathistory.lua:339-351](../../../../raw/current/scripts/chathistory.lua#L339-L351)
- **不能假定打开聊天就会补拉历史**。本版 scripts 的 Lua 精搜 `RequestChatHistory` 只定位到方法定义。方法需要有效请求起点和可用的旧侧非本地消息哈希。服务器 RPC 校验参数且玩家未标记时，先写 `sent_chat_history` 再尝试发送。扫描跳过本地记录，遇空位可直接返回，空结果也不发送。客户端 `RecieveChatHistory` 先清请求起点，有原起点才解包并按下标插入。[chathistory.lua:263-297](../../../../raw/current/scripts/chathistory.lua#L263-L297) [networkclientrpc.lua:1137-1148](../../../../raw/current/scripts/networkclientrpc.lua#L1137-L1148) [chathistory.lua:300-326](../../../../raw/current/scripts/chathistory.lua#L300-L326) [networkclientrpc.lua:1492-1493](../../../../raw/current/scripts/networkclientrpc.lua#L1492-L1493) [chathistory.lua:329-336](../../../../raw/current/scripts/chathistory.lua#L329-L336) [chathistory.lua:186-201](../../../../raw/current/scripts/chathistory.lua#L186-L201)

## 验证记录

- 源码审阅覆盖输入分流、历史通知、三种 Redux 显示、旧版模块接线、实例参数和补发接口。
- 未核原生网络送达、补发触发来源及各平台输入实效。
- 未运行游戏。

相关页见 [[reference/mechanisms/core/chat-text|聊天文本过滤、词预测、补全与 Emoji]]、[[reference/mechanisms/ui/commands-and-voting|用户指令与投票]]、[[reference/mechanisms/ui/player-list-and-console|玩家列表、头像与控制台历史]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
