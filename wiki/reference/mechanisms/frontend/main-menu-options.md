---
title: 主菜单入口、公告刷新与系统选项
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 从启动主屏追到多人菜单，区分公告与统计面板的平台条件，定位选项预览、确认和撤销。
aliases: [MainScreen, MultiplayerMainScreen, MotdManager, 主菜单公告, MOTD 图片不刷新, OptionsScreen, 显示模式回退]
tags: [mechanism, ui, callback]
dst_build: "steam-buildid:27519578"
sources:
  - gamelogic.lua
  - screens/redux/mainscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - frontend.lua
  - screens/mainscreen.lua
  - screens/multiplayermainscreen.lua
  - screens/optionsscreen.lua
  - motdmanager.lua
  - widgets/redux/mainmenu_motdpanel.lua
  - widgets/redux/mainmenu_statspanel.lua
  - screens/redux/optionsscreen.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - entityscript.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 主菜单入口、公告刷新与系统选项

## 快速判断

- **职责与适用**　前端加载时，PS4 取专用主屏，其他平台在非专服分支取 Redux 主屏。`LOAD_FRONTEND` 先加载前端资源，有主屏类才用 `Profile` 构造并显示。[gamelogic.lua:39](../../../../raw/current/scripts/gamelogic.lua#L39-L44) [gamelogic.lua:1191](../../../../raw/current/scripts/gamelogic.lua#L1191-L1196)
- **优先使用**　登录前查 `MainScreen`，进入多人菜单后查 `MultiplayerMainScreen`。后者把菜单设为默认焦点，持有离线标志和会话数据，`fixed_root` 下的 `motd_panel` 可能是两种控件。[screens/redux/mainscreen.lua:16](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L16-L17) [screens/redux/multiplayermainscreen.lua:506](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L506-L525) [screens/redux/multiplayermainscreen.lua:568](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L568) [screens/redux/multiplayermainscreen.lua:624](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L624-L635)
- **重要副作用**　打开「选项」会记录焦点、禁用菜单，经淡出回调压入新屏并隐藏原屏。重新激活时若保存过焦点，菜单尝试恢复到原控件。[languages/chinese_s.po:437500](../../../../raw/current/scripts/languages/chinese_s.po#L437500-L437502) [screens/redux/multiplayermainscreen.lua:963](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L963-L972) [screens/redux/multiplayermainscreen.lua:721](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L721-L727) [frontend.lua:1071](../../../../raw/current/scripts/frontend.lua#L1071-L1078) [screens/redux/multiplayermainscreen.lua:1044](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1044-L1055)
- **修改边界**　旧 `screens/mainscreen` 在会话回调里直接压入旧多人菜单，后者走旧 `OptionsScreen(self)`。旧设置页关闭时根据淡出进度决定何时弹栈，保存时把音量等交给 `Profile`。此链和上述启动选择分开核对。[screens/mainscreen.lua:16](../../../../raw/current/scripts/screens/mainscreen.lua#L16-L17) [screens/mainscreen.lua:209](../../../../raw/current/scripts/screens/mainscreen.lua#L209-L218) [screens/multiplayermainscreen.lua:30](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L30) [screens/multiplayermainscreen.lua:580](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L580-L585) [screens/optionsscreen.lua:422](../../../../raw/current/scripts/screens/optionsscreen.lua#L422-L432) [screens/optionsscreen.lua:513](../../../../raw/current/scripts/screens/optionsscreen.lua#L513-L527)

## 关键接口

| 入口 | 调用条件与结果 |
|---|---|
| `MainScreen:OnLoginButton(push_mp_main_screen)` | 「开始游戏！」回调在未进行完整性检查时禁用按钮，传 `true`。进入内部函数 `GoToMultiplayerMainMenu(offline)` 时设置离线模式和缓存外观。要求推屏时交给 `DeserializeAllLocalUserSessions`，返回假值即直接调用不带数据的回调。未要求推屏时走淡出淡入分支。[screens/redux/mainscreen.lua:112](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L112) [languages/chinese_s.po:437505](../../../../raw/current/scripts/languages/chinese_s.po#L437505-L437507) [screens/redux/mainscreen.lua:141](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L141-L146) [screens/redux/mainscreen.lua:208](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L208-L228) |
| `MotdManager:Initialize()` | 管理器由前端持有，主屏 `DoInit` 调用初始化。`IsSteam() or IsRail()` 成立时依次发起读本地缓存和取公告，Lua 没有把请求包在读缓存的回调里。[frontend.lua:254](../../../../raw/current/scripts/frontend.lua#L254) [screens/redux/mainscreen.lua:40](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L40-L47) [motdmanager.lua:22](../../../../raw/current/scripts/motdmanager.lua#L22-L31) [motdmanager.lua:101](../../../../raw/current/scripts/motdmanager.lua#L101-L110) |
| `MultiplayerMainScreen:Settings(default_section)` | 导入 Redux 设置屏。切屏时构造参数为菜单自身和展开后的数据。语言面板要求前屏名为 `MultiplayerMainScreen` 且为主机平台或 Steam。`"LANG"` 触发菜单首项点击，接入前先核对面板是否建立。[screens/redux/multiplayermainscreen.lua:14](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L14) [screens/redux/multiplayermainscreen.lua:899](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L899-L901) [screens/redux/multiplayermainscreen.lua:726](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L726) [screens/redux/optionsscreen.lua:389](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L389-L395) [screens/redux/optionsscreen.lua:517](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L517-L521) [screens/redux/optionsscreen.lua:552](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L552-L561) |

## 关键流程

### 公告有标题，图片还在转

1. 管理器初始为加载中。构造公告面板时，若仍在加载就显示指示器，并用面板的 `inst` 监听 `TheGlobalInstance` 发出的 `motd_info_loaded`。否则直接调用 `OnMotdLoaded`。[motdmanager.lua:15](../../../../raw/current/scripts/motdmanager.lua#L15-L20) [motdmanager.lua:91](../../../../raw/current/scripts/motdmanager.lua#L91-L99) [widgets/redux/mainmenu_motdpanel.lua:41](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L41-L46)
2. 请求成功且响应码 200、正文长度大于 1 才尝试解码。成功整理后按格子复用元数据，图片地址变更或文件丢失会清掉旧文件引用。`SetMotdInfo` 建排序键并保存。随后先载缓存图、发信息完成事件，再启动缺图下载。[motdmanager.lua:496](../../../../raw/current/scripts/motdmanager.lua#L496-L508) [motdmanager.lua:511](../../../../raw/current/scripts/motdmanager.lua#L511-L536) [motdmanager.lua:41](../../../../raw/current/scripts/motdmanager.lua#L41-L56) [motdmanager.lua:556](../../../../raw/current/scripts/motdmanager.lua#L556-L560)
3. 信息请求失败时，初次之外最多再调 4 次，各用全局对象延迟 1 秒。耗尽同样调用 `SetLoadingDone`。事件载荷里的 `success` 只测信息表非空引用，初始空表也满足。面板回调重读信息和排序键，任一为 `nil` 就显示同步失败。缓存读回只赋信息表，因此首次失败时即使有缓存也可能缺排序键。[motdmanager.lua:4](../../../../raw/current/scripts/motdmanager.lua#L4) [motdmanager.lua:546](../../../../raw/current/scripts/motdmanager.lua#L546-L553) [motdmanager.lua:94](../../../../raw/current/scripts/motdmanager.lua#L94) [motdmanager.lua:102](../../../../raw/current/scripts/motdmanager.lua#L102-L108) [widgets/redux/mainmenu_motdpanel.lua:126](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L126-L137)
4. 图片回调成功时写文件名并保存，失败时按 `retries < 2` 再试，耗尽设 `no_image`。两种终点都发 `motd_image_loaded`。格子监听全局事件，只在当前数据的 `id` 与 `cell_id` 匹配时更新，清掉下载指示器。[motdmanager.lua:565](../../../../raw/current/scripts/motdmanager.lua#L565-L588) [widgets/redux/mainmenu_motdpanel.lua:242](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L242) [widgets/redux/mainmenu_motdpanel.lua:98](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L98-L112)
5. 面板按顺序找链接按钮可见的格子，无匹配则转给菜单。多人屏基类未消费的输入继续交面板，多分页点时松开 `CONTROL_MENU_L2` 或 `CONTROL_MENU_R2` 可循环切换。[widgets/redux/mainmenu_motdpanel.lua:115](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L115-L124) [widgets/redux/mainmenu_motdpanel.lua:450](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L450-L451) [screens/redux/multiplayermainscreen.lua:677](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L677-L681) [widgets/redux/mainmenu_motdpanel.lua:484](../../../../raw/current/scripts/widgets/redux/mainmenu_motdpanel.lua#L484-L499)

### 没有启用公告的平台怎样刷新

`IsEnabled()` 为假时，菜单在同一位置创建统计面板。公告同步失败的处理仍留在公告面板。菜单重新激活会按方法是否存在调用面板的 `OnBecomeActive`，统计面板据每日礼物状态更新 `hide_items`，刷新物品和 `PlayerHistory:GetRows()` 提供的名字。[screens/redux/multiplayermainscreen.lua:624](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L624-L635) [screens/redux/multiplayermainscreen.lua:1068](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1068-L1070) [widgets/redux/mainmenu_statspanel.lua:73](../../../../raw/current/scripts/widgets/redux/mainmenu_statspanel.lua#L73-L86) [widgets/redux/mainmenu_statspanel.lua:89](../../../../raw/current/scripts/widgets/redux/mainmenu_statspanel.lua#L89-L107)

- 不支持离线皮肤，且满足「前端离线或网络不在线」时，物品区显示离线说明并把 `UpdateItems` 设为空函数。[widgets/redux/mainmenu_statspanel.lua:148](../../../../raw/current/scripts/widgets/redux/mainmenu_statspanel.lua#L148-L153)
- 其余情况下，下载已停止又未取得库存就显示失败并返回。仍需隐藏或尚未取得库存才安排 2 秒后再查，重排时取消上一任务。可展示后按时间戳降序、同时间按物品 ID 升序，跳过 `mysterybox`，至多显示 4 项。[widgets/redux/mainmenu_statspanel.lua:170](../../../../raw/current/scripts/widgets/redux/mainmenu_statspanel.lua#L170-L210) [widgets/redux/mainmenu_statspanel.lua:9](../../../../raw/current/scripts/widgets/redux/mainmenu_statspanel.lua#L9) [widgets/redux/mainmenu_statspanel.lua:234](../../../../raw/current/scripts/widgets/redux/mainmenu_statspanel.lua#L234-L245)

## 典型接入

### 排查改选项后退回的位置和数值

先在 Redux 设置屏对比原值 `options` 与编辑副本 `working`。`IsDirty` 还会查 `dirty` 标志。按应用时，`ApplyChanges` 先检查有无改变，再看显示器、模式索引或全屏值有无不同。[screens/redux/optionsscreen.lua:472](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L472) [screens/redux/optionsscreen.lua:819](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L819-L839) [screens/redux/optionsscreen.lua:1064](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1064) [screens/redux/optionsscreen.lua:653](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L653-L660)

| 操作 | 在回调里检查什么 |
|---|---|
| 应用普通改动 | 确认时 `Save` 复制编辑值、设置档案字段、执行 `Apply` 再调 `Profile:Save`。保存回调走 `Close`，淡出结束先弹确认框，再由 `FadeBack` 弹设置屏。取消确认只弹框。[screens/redux/optionsscreen.lua:690](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L690-L709) [screens/redux/optionsscreen.lua:737](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L737-L745) [screens/redux/optionsscreen.lua:790](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L790-L793) [screens/redux/optionsscreen.lua:663](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L663-L665) [frontend.lua:1087](../../../../raw/current/scripts/frontend.lua#L1087-L1095) |
| 应用显示模式改动 | `ConfirmGraphicsChanges` 在非 `applying` 时先调 `ChangeGraphicsMode`，实际切模式受 `show_graphics` 控制。确认保存后刷新菜单并弹框，取消则恢复编辑状态、再次调用切模式并弹框。这两个按钮回调都留在选项页。[screens/redux/optionsscreen.lua:841](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L841-L879) |
| 松开取消键 | 基类未处理且无改动时直接关闭。有改动先问是否还原，确认才恢复设备、编辑副本、映射及控件并退出，否定只关确认框。[screens/redux/optionsscreen.lua:612](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L612-L623) [screens/redux/optionsscreen.lua:667](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L667-L686) [screens/redux/optionsscreen.lua:795](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L795-L807) |

游戏内暂停菜单的设置按钮与焦点恢复见 [[reference/mechanisms/ui/pause-options-button-input|游戏内暂停菜单的按钮输入与弹窗焦点归还]]。

## 常见陷阱与限制

- **切屏后仍有公告回调。** `FadeToScreen` 隐藏旧屏，弹栈才触发 `OnDestroy`。多人菜单销毁沿基类 `Kill` 递归移除控件，实例移除时解绑事件并取消自身任务。信息重试挂在全局对象上，不能靠杀掉格子取消。[frontend.lua:1073](../../../../raw/current/scripts/frontend.lua#L1073-L1076) [frontend.lua:1122](../../../../raw/current/scripts/frontend.lua#L1122-L1135) [screens/redux/multiplayermainscreen.lua:713](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L713-L716) [widgets/screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) [widgets/widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L334) [entityscript.lua:1749](../../../../raw/current/scripts/entityscript.lua#L1749-L1754) [motdmanager.lua:549](../../../../raw/current/scripts/motdmanager.lua#L549)
- **映射回调重复。** 设置页 `DoInit` 另外向 `TheInput` 注册映射处理器并保留句柄。扩展时保留 `OnDestroy` 中停止映射、逐个移除处理器及调用基类的顺序。[screens/redux/optionsscreen.lua:1214](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1214-L1225) [screens/redux/optionsscreen.lua:1108](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1108-L1117)

登录弹窗传参和多人菜单的资料、收藏入口见 [[reference/mechanisms/frontend/morgue-and-player-summary|登录弹窗、讣告与玩家总览「物品收藏」]]。

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的前端入口、公告和统计面板分支、设置确认与清理，另查旧菜单的直接调用点。
- 未运行游戏，未验证实际网络响应、平台专用主屏、显示设备切换及档案写入结果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
