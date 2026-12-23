---
title: 暂停确认、输入弹窗与子面板切换
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 核对暂停与交易使用的弹窗版本、输入回调的取值和 Subscreener 切页后的焦点。
aliases: [弹窗取消键无效, 暂停确认框, 密码输入框, 套装详情, PopupDialogScreen, InputDialogScreen, Subscreener]
tags: [mechanism, ui, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - screens/playerhud.lua
  - screens/redux/pausescreen.lua
  - languages/chinese_s.po
  - screens/imagepopupdialog.lua
  - frontend.lua
  - screens/redux/subscreener.lua
  - screens/redux/popupdialog.lua
  - widgets/redux/templates.lua
  - screens/pausescreen.lua
  - screens/popupdialog.lua
  - networking.lua
  - screens/redux/inputdialog.lua
  - screens/redux/serverlistingscreen.lua
  - screens/inputdialog.lua
  - screens/redux/textlistpopup.lua
  - screens/textlistpopupdialog.lua
  - screens/serverlistingscreen.lua
  - widgets/redux/itemexplorer.lua
  - screens/redux/setpopupdialog.lua
  - screens/skinsscreen.lua
  - screens/setpopupdialog.lua
  - screens/redux/playersummaryscreen.lua
  - screens/tradescreen.lua
  - screens/mainscreen_ps4.lua
  - screens/bigpopupdialog.lua
  - screens/endgamedialog.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - prefabs/player_common.lua
  - networkclientrpc.lua
  - popupmanager.lua
  - entityscript.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暂停确认、输入弹窗与子面板切换

## 快速判断

- **优先使用**　从宿主的 `require` 和实际构造点查屏幕。玩家 HUD 的暂停和非房主「离开服务器」确认都在 `screens/redux/`。交易警告却经 `ImagePopupDialogScreen` 继承 `screens/popupdialog`。[playerhud.lua:41](../../../../raw/current/scripts/screens/playerhud.lua#L41) [pausescreen.lua:6](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L6) [pausescreen.lua:228](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L228-L233) [chinese_s.po:441310](../../../../raw/current/scripts/languages/chinese_s.po#L441310-L441312) [imagepopupdialog.lua:10](../../../../raw/current/scripts/screens/imagepopupdialog.lua#L10-L13)
- **重要副作用**　前端压屏会停用旧栈顶、把新屏挂到 `screenroot` 并激活，未追踪鼠标时设默认焦点。弹出指定实例可移除中间层，栈顶变化才重新聚焦并激活露出的屏幕。[frontend.lua:973](../../../../raw/current/scripts/frontend.lua#L973-L1004) [frontend.lua:1105](../../../../raw/current/scripts/frontend.lua#L1105-L1144)
- **修改边界**　同屏切页用 `Subscreener` 管理现有子控件的显隐。若要让被盖住的屏幕停止接收前端控制，先核实实际走了哪种压屏路径。[subscreener.lua:73](../../../../raw/current/scripts/screens/redux/subscreener.lua#L73-L98) [frontend.lua:965](../../../../raw/current/scripts/frontend.lua#L965-L987)

## 关键流程

### 非房主按取消，谁决定是否退回暂停屏

1. `PlayerHud:OnControl` 通过基类、显隐和控制器拦截后，在松开 `CONTROL_PAUSE` 时分流。接手柄会清理瞄准、制作等状态再压暂停屏。未接手柄时，若本次已经关掉制作、法术轮盘等，`closed` 会阻止继续压屏。[playerhud.lua:1433](../../../../raw/current/scripts/screens/playerhud.lua#L1433-L1447) [playerhud.lua:1468](../../../../raw/current/scripts/screens/playerhud.lua#L1468-L1505)
2. 暂停菜单的断开项调用 `doconfirmquit`。按 `TheNet:GetIsHosting()` 选文案，两个分支都把确认接到 `doquit`，取消接到 `PopScreen()`。确认分支有自动暂停标志保护、禁用菜单并调用 `DoRestart(true)`。销毁暂停屏时还会检查同一标志。[pausescreen.lua:129](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L129-L132) [pausescreen.lua:204](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L204-L235) [pausescreen.lua:259](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L259-L266)
3. Redux 的 `PopupDialogScreen` 默认焦点给 `dialog`。基类未处理时，才调用模板生成的控制函数。按钮表中没有显式 `controller_control` 且按钮多于一个，模板才给末项补 `CONTROL_CANCEL`。模板只在松开时匹配按钮，且 `CONTROL_MENU_START` 还要求已连接手柄。通过检查后执行首个匹配项的 `cb`。给任一按钮显式指定控制键后，想保留取消要一起配好。[popupdialog.lua:52](../../../../raw/current/scripts/screens/redux/popupdialog.lua#L52-L86) [templates.lua:1939](../../../../raw/current/scripts/widgets/redux/templates.lua#L1939-L1977)
4. 旧 `screens/pausescreen` 的退出代码配旧弹窗，旧弹窗基类放行后直接在取消松开且多按钮时执行末项。两版普通弹窗第 4、5 参数也不同，旧为 `scale_bg, spacing_override`，新为 `spacing_override, longness`。HUD 的实际导入决定改哪一版。[pausescreen.lua:10](../../../../raw/current/scripts/screens/pausescreen.lua#L10) [pausescreen.lua:113](../../../../raw/current/scripts/screens/pausescreen.lua#L113-L139) [popupdialog.lua:38](../../../../raw/current/scripts/screens/popupdialog.lua#L38-L42) [popupdialog.lua:96](../../../../raw/current/scripts/screens/popupdialog.lua#L96-L111)

暂停屏的 `inst` 监听 `TheWorld` 的 `serverpauseddirty`，`UpdateText` 按服务器状态与 `will_autopause` 更新文字。[pausescreen.lua:48](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L48-L50) [pausescreen.lua:168](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L168-L181) 按钮获焦和返回后的悬停变化见 [[reference/mechanisms/ui/pause-options-button-input|暂停菜单按钮与焦点归还]]。

### HUD 弹窗的压屏与消息

- 游戏内的 `ShowPopUp` 由有用户 ID 的主模拟玩家发往对应客户端。接收端按弹窗编号和模组名找注册对象，再调 `popup.fn(ThePlayer, show, ...)`。实际建屏看各 `fn` 和 HUD。[player_common.lua:1561](../../../../raw/current/scripts/prefabs/player_common.lua#L1561-L1565) [networkclientrpc.lua:1440](../../../../raw/current/scripts/networkclientrpc.lua#L1440-L1446) [popupmanager.lua:75](../../../../raw/current/scripts/popupmanager.lua#L75-L81)
- `OpenScreenUnderPause` 只检查当前活动屏名是否为 `PauseScreen`。命中时挂到前端屏幕根、插入栈顶下方，保持暂停屏在前，不走普通压屏的即时激活步骤。[playerhud.lua:473](../../../../raw/current/scripts/screens/playerhud.lua#L473-L479) [playerhud.lua:1163](../../../../raw/current/scripts/screens/playerhud.lua#L1163-L1166) [frontend.lua:965](../../../../raw/current/scripts/frontend.lua#L965-L1004)
- 在世界中调用 `POPUPS` 项的 `Close`，远端走 `RPC.ClosePopup`，主模拟直接对玩家发 `ms_closepopup`。服务端收到无效编号等会返回，已定位弹窗但参数校验失败则仍关闭、丢弃参数。消息是否改变游戏由对应监听者决定。[popupmanager.lua:11](../../../../raw/current/scripts/popupmanager.lua#L11-L19) [networkclientrpc.lua:1096](../../../../raw/current/scripts/networkclientrpc.lua#L1096-L1110)
- 过程消息另走 `SendMessageToServer` 与 `SendMessageToClient`，落到玩家的 `ms_popupmessage` 和 `client_popupmessage`。远端走对应 `RecievePopupMessage`，与关闭事件分开。[popupmanager.lua:21](../../../../raw/current/scripts/popupmanager.lua#L21-L41) [networkclientrpc.lua:1112](../../../../raw/current/scripts/networkclientrpc.lua#L1112-L1121) [networkclientrpc.lua:1448](../../../../raw/current/scripts/networkclientrpc.lua#L1448-L1454)
- 普通屏幕默认 `OnDestroy` 调 `Kill`，停止更新并清子控件。UI 实体移除时还会清除事件回调和未执行任务。[screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L22) [widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L334) [entityscript.lua:1747](../../../../raw/current/scripts/entityscript.lua#L1747-L1754)

## 关键接口

| 需求 | 调用入口与边界 |
|---|---|
| 加入有密码的服务器 | `networking` 使用 Redux 输入框。需要密码且未提供非空覆盖值时弹「服务器需要密码」。回车处理拒绝空串并恢复编辑，加入按钮回调直接弹屏再把实例 `GetActualString()` 交给 `send_response`。该方法读编辑控件的 `GetLineEditString`，不同于 `GetText` 返回的模块缓存。[networking.lua:1](../../../../raw/current/scripts/networking.lua#L1) [networking.lua:517](../../../../raw/current/scripts/networking.lua#L517-L554) [chinese_s.po:445470](../../../../raw/current/scripts/languages/chinese_s.po#L445470-L445472) [inputdialog.lua:75](../../../../raw/current/scripts/screens/redux/inputdialog.lua#L75-L81) [inputdialog.lua:99](../../../../raw/current/scripts/screens/redux/inputdialog.lua#L99-L110) |
| 找举报文本框 | Redux 服务器列表的 `Report` 方法构造旧输入框，提交回调取 `InputDialogScreen:GetText()`。旧模块在 `OnControl` 先缓存 `GetString()`，基类未消费且正在编辑时再交编辑框，之后才有取消松开调用第二按钮的分支。Redux 输入框在同样的回退阶段还让 `CONTROL_MENU_START` 松开调用首项，要求已有第二项，此处分支没有普通弹窗模板的手柄连接检查。[inputdialog.lua:124](../../../../raw/current/scripts/screens/redux/inputdialog.lua#L124-L132) HUD 也导入旧输入框，但导入本身不构成创建。[serverlistingscreen.lua:4](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L4-L6) [serverlistingscreen.lua:495](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L495-L523) [inputdialog.lua:93](../../../../raw/current/scripts/screens/inputdialog.lua#L93-L99) [inputdialog.lua:117](../../../../raw/current/scripts/screens/inputdialog.lua#L117-L147) [playerhud.lua:44](../../../../raw/current/scripts/screens/playerhud.lua#L44) |
| 查看服务器标签 | 详情按钮实际接 `ViewServerTags`，有标签时拆字符串、排除世界状态标签，传条目表在前、标题在后。Redux `TextListPopup` 默认向按钮表追加返回项，手柄下隐藏动作栏。旧 `TextListPopupDialogScreen` 标注弃用，旧列表给它传标题在前、字符串在后。旧版默认焦点给滚动列表，取消松开时直接调 `Close`。[textlistpopupdialog.lua:116](../../../../raw/current/scripts/screens/textlistpopupdialog.lua#L116-L135) [serverlistingscreen.lua:2232](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L2232-L2235) [serverlistingscreen.lua:580](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L580-L590) [textlistpopup.lua:9](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L9-L44) [textlistpopup.lua:131](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L131-L145) [textlistpopupdialog.lua:11](../../../../raw/current/scripts/screens/textlistpopupdialog.lua#L11-L13) [serverlistingscreen.lua:476](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L476) |
| 检查套装里缺哪件 | `ItemExplorer` 的套装按钮打开 Redux `SetPopupDialog`，标记 `owned_by_wardrobe`。多组合才建选择器，切换改 `current_set` 并刷新，逐件查询 `TheInventory:CheckOwnership`。旧 `SkinsScreen` 内的同名弹窗固定读第一组。[itemexplorer.lua:257](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L257-L265) [itemexplorer.lua:542](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L542-L546) [setpopupdialog.lua:55](../../../../raw/current/scripts/screens/redux/setpopupdialog.lua#L55-L73) [setpopupdialog.lua:124](../../../../raw/current/scripts/screens/redux/setpopupdialog.lua#L124-L144) [skinsscreen.lua:16](../../../../raw/current/scripts/screens/skinsscreen.lua#L16) [skinsscreen.lua:268](../../../../raw/current/scripts/screens/skinsscreen.lua#L268-L269) [setpopupdialog.lua:66](../../../../raw/current/scripts/screens/setpopupdialog.lua#L66-L82) |

### 专用弹窗的关闭责任

- 玩家总览交易按钮进入 `TradeScreen`。警告表非空时压入图片弹窗，确认先弹出再走 `Trade(true)`，取消只弹出。图片版会移除并销毁继承的背景、换大窗，把传入控件挂到容器。[playersummaryscreen.lua:12](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L12) [playersummaryscreen.lua:316](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L316-L321) [tradescreen.lua:624](../../../../raw/current/scripts/screens/tradescreen.lua#L624-L638) [imagepopupdialog.lua:15](../../../../raw/current/scripts/screens/imagepopupdialog.lua#L15-L45)
- PS4 主屏文件中的显示调整提示构造 `BigPopupDialogScreen`。构造签名虽有 `timeout`，函数体没有把它存成 `self.timeout`。更新逻辑只在该字段已有值时递减并在到期后调回调，不能据形参承诺自动关闭。[mainscreen_ps4.lua:234](../../../../raw/current/scripts/screens/mainscreen_ps4.lua#L234-L246) [bigpopupdialog.lua:14](../../../../raw/current/scripts/screens/bigpopupdialog.lua#L14-L73) [bigpopupdialog.lua:77](../../../../raw/current/scripts/screens/bigpopupdialog.lua#L77-L91)
- `EndGameDialog` 在建按钮时包裹回调，先 `PopScreen(self)` 再调业务 `cb`，逐项覆盖默认焦点。若复用这种包装，业务回调里再无参弹屏可能移走下一层。[endgamedialog.lua:11](../../../../raw/current/scripts/screens/endgamedialog.lua#L11-L12) [endgamedialog.lua:57](../../../../raw/current/scripts/screens/endgamedialog.lua#L57-L79) [frontend.lua:1121](../../../../raw/current/scripts/frontend.lua#L1121-L1135)

## 典型接入

### 同屏切页后手柄进不了内容区

先核对 `Subscreener(owner, menu_ctor, sub_screens)`。它是辅助类，构造时用 `menu_ctor(owner, self)` 建菜单，按 `menu.items` 排键，初始 `active_key` 为空。宿主需让按钮键与子控件表对应，先选一个有效键，再用 `GetKeyRelativeToCurrent` 做循环导航。使用 `MenuContainer` 时条目要带 `key`，预填 `cb` 会触发断言，返回的容器由宿主挂载。[subscreener.lua:5](../../../../raw/current/scripts/screens/redux/subscreener.lua#L5-L22) [subscreener.lua:42](../../../../raw/current/scripts/screens/redux/subscreener.lua#L42-L67) [subscreener.lua:120](../../../../raw/current/scripts/screens/redux/subscreener.lua#L120-L148)

`OnMenuButtonSelected` 取消旧选择、标记按钮、隐藏所有子页再显示目标，随后重接方向。纵向菜单向右进入、向左返回，横向改成向下进入、向上返回。可见按钮才会被主动聚焦，写入 `active_key` 后才执行选后回调。把需要新键的刷新放到这一步。选页本身不销毁未选中的页，默认屏幕销毁才沿 `Kill` 清子控件。[subscreener.lua:69](../../../../raw/current/scripts/screens/redux/subscreener.lua#L69-L118) [screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L22) [widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L334)

## 常见陷阱与限制

在本版 scripts 的 Lua 中按模块路径、`EndGameDialog` 和 `:Report()` 检索，未定位到旧暂停屏和结束弹窗的直接生产入口，也未从该举报方法反查到可点击按钮。旧列表、旧皮肤页和 PS4 文件仅作各自调用分支的证据。

## 验证记录

- 源码审阅覆盖暂停与弹屏时序、按钮与输入分支、专窗构造和子页焦点。
- 未覆盖动态加载、平台实机、网络响应及美术资源可用性。
- 未运行游戏。

面板切换实例见 [[reference/mechanisms/ui/compendium-panels|主菜单资料面板]]。游戏内弹窗的消息消费者分别见 [[reference/mechanisms/ui/plant-registry|植物登记表]]、[[reference/mechanisms/ui/wardrobe-loadouts|衣柜与目标换装]]、[[reference/mechanisms/ui/special-interactions|小游戏与裂隙确认]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
