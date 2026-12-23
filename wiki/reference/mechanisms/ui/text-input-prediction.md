---
title: 文本框编辑、Steam Deck 键盘与词预测候选栏
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查文本框如何取得输入、转交下一格和更新候选按钮，以及 Steam Deck 上编辑状态与虚拟键盘的退出条件。
aliases: [输入兑换码, 多格输入框, TextEditLinked, textedit_steamdeck, WordPredictionWidget, 候选栏消失, 虚拟键盘关不掉, onwordpredictionupdated]
tags: [mechanism, ui]
dst_build: "steam-buildid:27519578"
sources:
  - entityscript.lua
  - input.lua
  - languages/chinese_s.po
  - screens/chatinputscreen.lua
  - screens/consolescreen.lua
  - screens/redeemdialog.lua
  - screens/redux/playersummaryscreen.lua
  - widgets/textedit.lua
  - widgets/textedit_steamdeck.lua
  - widgets/texteditlinked.lua
  - widgets/widget.lua
  - widgets/wordpredictionwidget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 文本框编辑、Steam Deck 键盘与词预测候选栏

## 快速判断

- 客户端加载 `widgets/textedit` 时，`IsSteamDeck()` 成立就返回专用实现。`TextEditLinked` 继承本次加载得到的类，分格输入也受这次选择影响。[widgets/textedit.lua:2-10](../../../../raw/current/scripts/widgets/textedit.lua#L2-L10) [widgets/texteditlinked.lua:2-5](../../../../raw/current/scripts/widgets/texteditlinked.lua#L2-L5)
- 聊天要改候选栏位置，先看 `ChatInputScreen` 挂在 `root` 下的 `chat_edit`。这里传入宽度、用户模式和负的纵向偏移，再加两份词典。词典匹配和补全内容见 [[reference/mechanisms/core/chat-text|聊天文本过滤、词预测、补全与 Emoji]]。[screens/chatinputscreen.lua:234](../../../../raw/current/scripts/screens/chatinputscreen.lua#L234) [screens/chatinputscreen.lua:262-264](../../../../raw/current/scripts/screens/chatinputscreen.lua#L262-L264)
- 区分三件事。`editing` 表示文本框在编辑，`force_edit` 决定是否要求前端强制处理文本，Steam Deck 的 `vk_text_widget` 另记虚拟键盘正在服务谁。[widgets/textedit.lua:102-126](../../../../raw/current/scripts/widgets/textedit.lua#L102-L126) [widgets/textedit_steamdeck.lua:99-125](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L99-L125) [input.lua:214-230](../../../../raw/current/scripts/input.lua#L214-L230)
- 候选由编辑框子控件管理。退出编辑会清空候选，历史记录切换也能单独把候选栏隐藏。排查「看不见但仍截键」时检查预测状态。[widgets/textedit.lua:140-147](../../../../raw/current/scripts/widgets/textedit.lua#L140-L147) [widgets/wordpredictionwidget.lua:34-42](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L34-L42) [widgets/wordpredictionwidget.lua:153-167](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L153-L167)

## 关键流程

### 虚拟键盘为什么没打开

1. Steam Deck 从未编辑转到编辑时先调 `TheInput:OpenVirtualKeyboard(self)`。没有已登记控件时，`Input` 才取世界坐标和区域宽高向代理申请，代理成功后登记控件。即使返回 `false`，调用处也继续设置 `editing`、焦点、选中图和调试键开关。[widgets/textedit_steamdeck.lua:99-108](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L99-L108) [input.lua:214-230](../../../../raw/current/scripts/input.lua#L214-L230)
2. 浮动键盘关闭通知送到 `Input`，先通知登记的文本框，再清空引用。文本框仍在编辑才调用 `SetEditing(false)`，恢复悬停或闲置外观、撤销强制输入并收起已有预测，最后按状态刷新光标和提示。[input.lua:200-204](../../../../raw/current/scripts/input.lua#L200-L204) [widgets/textedit_steamdeck.lua:89-92](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L89-L92) [widgets/textedit_steamdeck.lua:124-151](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L124-L151)
3. 文本框先销毁时走另一条路。`Widget:Kill` 停更、清子项并移除 `inst`，`Remove` 派发 `onremove` 后才清事件回调。Steam Deck 构造时在自身 `inst` 上监听该事件，`AbortVirtualKeyboard` 只在参数与登记对象一致时清引用并请求关闭。[widgets/widget.lua:325-333](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) [entityscript.lua:1747-1754](../../../../raw/current/scripts/entityscript.lua#L1747-L1754) [widgets/textedit_steamdeck.lua:42](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L42) [input.lua:207-210](../../../../raw/current/scripts/input.lua#L207-L210)

### 候选怎样排版和接收按键

- 两套 `EnableWordPrediction(layout, dictionary)` 都跳过 `disabled` 模式。只有还没有 `prediction_widget` 时才建子项并按区域尺寸定位，后续可加词典。重复传入新宽度或 `disabled` 不会重建或拆掉原控件。[widgets/textedit.lua:638-654](../../../../raw/current/scripts/widgets/textedit.lua#L638-L654) [widgets/textedit_steamdeck.lua:579-595](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L579-L595)
- 非粘贴输入先让预测控件尝试消费制表符。普通文字需文本框显示且在编辑、没有达到长度上限，并通过转换后的字符校验。交给引擎后若仍在编辑就刷新已有预测。区域溢出触发的退格和格式化在此次刷新之后。[widgets/textedit.lua:248-280](../../../../raw/current/scripts/widgets/textedit.lua#L248-L280) [widgets/textedit_steamdeck.lua:211-242](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L211-L242)
- `RefreshPredictions` 以字符串与编辑光标重算，杀掉旧候选按钮。带 `reset` 时起始下标归一，左右箭头先禁用。每个展示项用 `Button` 承载，宽度不足时根据展开状态和行数上限换行，否则启用右箭头、销毁放不下的按钮并停止。箭头按一个匹配项移动起点后重排。[widgets/wordpredictionwidget.lua:224-241](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L224-L241) [widgets/wordpredictionwidget.lua:250-262](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L250-L262) [widgets/wordpredictionwidget.lua:303-335](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L303-L335) [widgets/wordpredictionwidget.lua:79-83](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L79-L83) [widgets/wordpredictionwidget.lua:96-102](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L96-L102)
- 模式串是否含 `enter`、`tab` 决定两种补全。两者都无时不预选，按钮获焦选中、失焦撤选。键盘模式下尝试按按钮名恢复选择，否则选第一个。左右键在现有按钮间移动，退格与删除会重算且放行。[widgets/wordpredictionwidget.lua:41-42](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L41-L42) [widgets/wordpredictionwidget.lua:143-167](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L143-L167) [widgets/wordpredictionwidget.lua:285-301](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L285-L301) [widgets/wordpredictionwidget.lua:328-343](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L328-L343)
- 有预测时，允许的确认键在 `CONTROL_ACCEPT` 松开时应用，制表符在文本输入路径应用。点击也用 `active_prediction_btn + start_index - 1` 将可见序号换回完整序号。解析有新串才回写文字和光标并 `Dismiss`。取消键松开则直接收起，此时先消费取消，可使编辑框继续编辑。[widgets/wordpredictionwidget.lua:176-207](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L176-L207) [widgets/wordpredictionwidget.lua:271-283](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L271-L283) [widgets/textedit.lua:413-416](../../../../raw/current/scripts/widgets/textedit.lua#L413-L416) [widgets/textedit.lua:658-665](../../../../raw/current/scripts/widgets/textedit.lua#L658-L665) [widgets/textedit_steamdeck.lua:353-373](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L353-L373) [widgets/textedit_steamdeck.lua:599-606](../../../../raw/current/scripts/widgets/textedit_steamdeck.lua#L599-L606)

### 控制台历史与预测互相遮挡

控制台给编辑框启用预测，浏览历史时由 `console_edit.inst` 发 `onconsolehistoryupdated`。预测控件把监听也挂在这个实例上，回调只隐藏可见候选栏。相反方向，刷新末尾即使没有预测也在编辑框实例派发 `onwordpredictionupdated`。`BRANCH == "dev"` 下控制台挂历史控件并监听此事件，历史可见才隐藏它，且非游戏中还会关闭远程执行选择。[screens/consolescreen.lua:271](../../../../raw/current/scripts/screens/consolescreen.lua#L271) [screens/consolescreen.lua:121-126](../../../../raw/current/scripts/screens/consolescreen.lua#L121-L126) [widgets/wordpredictionwidget.lua:34-39](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L34-L39) [widgets/wordpredictionwidget.lua:349-357](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L349-L357) [screens/consolescreen.lua:312-336](../../../../raw/current/scripts/screens/consolescreen.lua#L312-L336)

`Dismiss` 另会清预测器、清按钮表与选中项、销毁候选子项、写入并保存展开设置，最后隐藏且禁用自身。它没有解除编辑框上的历史事件监听。若单独替换候选控件，要考虑旧回调所在的编辑框是否还活着。[widgets/wordpredictionwidget.lua:210-221](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L210-L221) [entityscript.lua:1749-1754](../../../../raw/current/scripts/entityscript.lua#L1749-L1754)

## 典型接入

### 「输入兑换码」怎样跨格

Redux 玩家总览把兑换按钮放入菜单并加入等待库存的列表，建菜单时先禁用，`_RefreshClientData` 启用列表内控件。可用后点击通过 `_FadeToScreen` 构造 `RedeemDialog`。弹窗在 `proot` 上创建输入组，激活时首格获焦，非主机或首次激活还进入编辑。[screens/redux/playersummaryscreen.lua:333-335](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L333-L335) [screens/redux/playersummaryscreen.lua:352-356](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L352-L356) [screens/redux/playersummaryscreen.lua:435-441](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L435-L441) [screens/redux/playersummaryscreen.lua:466-471](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L466-L471) [screens/redeemdialog.lua:46-53](../../../../raw/current/scripts/screens/redeemdialog.lua#L46-L53) [screens/redeemdialog.lua:92-98](../../../../raw/current/scripts/screens/redeemdialog.lua#L92-L98) [languages/chinese_s.po:443140-443142](../../../../raw/current/scripts/languages/chinese_s.po#L443140-L443142)

默认五组各四位，`IsConsole()` 时改成一组、长度限 24 并允许连字符。各格直接挂在传入的 `parent` 上，用强制编辑、限长、字符白名单、大小写转换和前后指针串接。调整格数时同时检查下面三条路径。[screens/redeemdialog.lua:11-17](../../../../raw/current/scripts/screens/redeemdialog.lua#L11-L17) [screens/redeemdialog.lua:31-35](../../../../raw/current/scripts/screens/redeemdialog.lua#L31-L35) [screens/redeemdialog.lua:121-135](../../../../raw/current/scripts/screens/redeemdialog.lua#L121-L135) [screens/redeemdialog.lua:227-230](../../../../raw/current/scripts/screens/redeemdialog.lua#L227-L230)

| 操作 | 应检查的结果 |
|---|---|
| 满格后继续输入 | 收到下一次输入才按已有串的字节长度判满。当前格退出编辑、下一格进入编辑并递归转交该次输入。已到末格就返回假。[widgets/texteditlinked.lua:16-32](../../../../raw/current/scripts/widgets/texteditlinked.lua#L16-L32) |
| 空格中按退格 | 编辑中按下、当前串为空且有前格时，切回前格、重设前格的字符串并转发退格键。[widgets/texteditlinked.lua:35-46](../../../../raw/current/scripts/widgets/texteditlinked.lua#L35-L46) |
| 长粘贴 | 有 `OnLargePaste` 且剪贴板长度大于单格上限时走专门回调。弹窗先按白名单过滤，再从第一格切段写入直至用完或到达格数上限。这里的过滤会丢掉 `i/I/o/O`，逐键输入的转换表才会将其转成 `1/0`。[widgets/texteditlinked.lua:51-66](../../../../raw/current/scripts/widgets/texteditlinked.lua#L51-L66) [screens/redeemdialog.lua:202-224](../../../../raw/current/scripts/screens/redeemdialog.lua#L202-L224) [screens/redeemdialog.lua:127-132](../../../../raw/current/scripts/screens/redeemdialog.lua#L127-L132) [widgets/textedit.lua:262-264](../../../../raw/current/scripts/widgets/textedit.lua#L262-L264) |

## 常见陷阱与限制

- 移植多格框到中文输入时，`TextEditLinked` 的 `string.len` 与基类 `utf8len` 计量不同，不能按兑换码的 ASCII 格数推断多字节输入何时换格。[widgets/texteditlinked.lua:18-27](../../../../raw/current/scripts/widgets/texteditlinked.lua#L18-L27) [widgets/textedit.lua:253-255](../../../../raw/current/scripts/widgets/textedit.lua#L253-L255)
- 候选栏过窄时先看能否容下第一个按钮。非纯鼠标模式会直接在按钮表上取选中项调用 `Select`，表为空时有取空值风险。[widgets/wordpredictionwidget.lua:306-328](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L306-L328) [widgets/wordpredictionwidget.lua:339-343](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L339-L343)

## 验证记录

- 2026-12-12 按 Steam build 26797476 审阅文本框分流、键盘登记与移除、候选栏重排和事件、兑换码分格。
- 未核虚拟键盘代理内部行为、极窄布局实效、兑换后端及其他输入法。
- 未运行游戏。

换装搜索框延时更新见 [[reference/mechanisms/ui/templates-and-media|两套界面模板、物品图标与加载和媒体控件]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
