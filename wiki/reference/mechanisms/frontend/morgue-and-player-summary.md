---
title: 登录弹窗、讣告与玩家总览「物品收藏」
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 核对旧登录弹窗的参数错位，沿「资料」定位讣告，区分物品收藏入口、库存等待与重试。
aliases: [旧登录弹窗, 讣告, 历史, MorgueScreen, PlayerSummaryScreen, 物品收藏, 库存下载失败]
tags: [mechanism, ui, network]
dst_build: "steam-buildid:27519578"
sources:
  - screens/redux/mainscreen.lua
  - screens/redux/networkloginpopup.lua
  - screens/mainscreen.lua
  - screens/networkloginpopup.lua
  - class.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/multiplayermainscreen.lua
  - screens/redux/compendiumscreen.lua
  - screens/redux/panels/obituariespanel.lua
  - screens/morguescreen.lua
  - screens/redux/morguescreen.lua
  - gamelogic.lua
  - playerdeaths.lua
  - characterutil.lua
  - screens/redux/playersummaryscreen.lua
  - screens/redux/festivaleventscreen.lua
  - skinsutils.lua
  - screens/redux/genericwaitingpopup.lua
  - languages/chinese_s.po
  - frontend.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - entityscript.lua
reliability: verified
validation: source-reviewed
status: active
---

# 登录弹窗、讣告与玩家总览「物品收藏」

## 快速判断

- **职责与适用**　从 [[reference/mechanisms/frontend/main-menu-options|Redux 主屏进入多人菜单]] 后，「资料」和「物品收藏」是并列按钮。前者含「讣告」，后者对应 `PlayerSummaryScreen`，看角色外观和新物品从后者进入。[screens/redux/multiplayermainscreen.lua:15](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L15-L16) [screens/redux/multiplayermainscreen.lua:963](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L963-L972) [languages/chinese_s.po:436755](../../../../raw/current/scripts/languages/chinese_s.po#L436755-L436757) [languages/chinese_s.po:428170](../../../../raw/current/scripts/languages/chinese_s.po#L428170-L428172) [languages/chinese_s.po:442130](../../../../raw/current/scripts/languages/chinese_s.po#L442130-L442132)
- **优先使用**　改当前讣告行追 `CompendiumScreen → ObituariesPanel`，独立的 `MorgueScreen` 有另外的宿主和默认选项。[screens/redux/multiplayermainscreen.lua:877](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L877-L879) [screens/redux/compendiumscreen.lua:59](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L59-L65) [screens/redux/panels/obituariespanel.lua:39](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L39-L53)
- **重要副作用**　物品收藏重新激活时先更新人物、按钮和最近物品，随后还会检查库存失败弹窗。按钮恢复可用并不能证明取得了库存。[screens/redux/playersummaryscreen.lua:359](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L359-L376) [screens/redux/playersummaryscreen.lua:435](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L435-L445) [skinsutils.lua:1849](../../../../raw/current/scripts/skinsutils.lua#L1849-L1861)
- **修改边界**　旧主屏向旧登录窗传四个实参，旧窗在 `self` 后只接三个参数。Redux 主屏的同名弹窗调用按三个参数对应传入。[screens/mainscreen.lua:17](../../../../raw/current/scripts/screens/mainscreen.lua#L17) [screens/mainscreen.lua:327](../../../../raw/current/scripts/screens/mainscreen.lua#L327-L330) [screens/networkloginpopup.lua:11](../../../../raw/current/scripts/screens/networkloginpopup.lua#L11) [screens/redux/mainscreen.lua:17](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L17) [screens/redux/mainscreen.lua:292](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L292-L295) [screens/redux/networkloginpopup.lua:3](../../../../raw/current/scripts/screens/redux/networkloginpopup.lua#L3-L7)

## 关键接口

### 排查旧登录窗没有离线按钮，取消后按钮没有恢复

`Class` 的调用元方法创建实例后把实参原样接在实例后转交构造器。逐位核对旧 `NetworkLoginPopup(onLogin, checkVersion, onCancel, hadPendingConnection)`。[class.lua:175](../../../../raw/current/scripts/class.lua#L175-L192) [screens/mainscreen.lua:224](../../../../raw/current/scripts/screens/mainscreen.lua#L224-L242) [screens/mainscreen.lua:330](../../../../raw/current/scripts/screens/mainscreen.lua#L330)

| 旧窗形参 | 旧主屏实际传入 | 执行结果 |
|---|---|---|
| `onLogin` | `onLogin` | 更新时账号不再等待且库存不在下载即调 `OnLogin`。普通路径有 `logged` 防重入，禁用控件、停更新并调用登录回调。[screens/networkloginpopup.lua:77](../../../../raw/current/scripts/screens/networkloginpopup.lua#L77-L88) [screens/networkloginpopup.lua:116](../../../../raw/current/scripts/screens/networkloginpopup.lua#L116-L123) |
| `onCancel` | `checkVersion` | 松开取消键且基类未处理时，禁用、取消账号登录、弹屏，最后调保存的回调。这里调用的是返回版本状态的函数，返回值被丢弃，未调到旧主屏恢复两个按钮的函数。[screens/networkloginpopup.lua:106](../../../../raw/current/scripts/screens/networkloginpopup.lua#L106-L113) [screens/networkloginpopup.lua:126](../../../../raw/current/scripts/screens/networkloginpopup.lua#L126-L131) [screens/mainscreen.lua:224](../../../../raw/current/scripts/screens/mainscreen.lua#L224-L240) |
| `hideOfflineButton` | `onCancel` 函数 | 函数为真值，跳过离线按钮，仍建立取消按钮及默认菜单焦点。第四个实参没有对应形参。[screens/networkloginpopup.lua:54](../../../../raw/current/scripts/screens/networkloginpopup.lua#L54-L78) |

对照实际 Redux 入口，主屏传入 `onLogin, onCancel, hadPendingConnection`，第三项控制是否添加离线按钮。主屏的登录回调会先处理封禁和升级。走到「有令牌且通信成功，或强制离线」分支时，已有待连接请求就只弹屏，否则弹屏后进入多人菜单。[screens/redux/networkloginpopup.lua:10](../../../../raw/current/scripts/screens/redux/networkloginpopup.lua#L10-L20) [screens/redux/mainscreen.lua:230](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L230-L258)

## 关键流程

### 三个看似相同的历史入口

| 宿主 | 记录与默认焦点 | 更新和退出 |
|---|---|---|
| Redux 多人菜单的「资料」 | `panel_root` 下挂 `ObituariesPanel(self)` 和 `EncountersPanel()`，默认选择 `historyoftravels`，焦点交子菜单。讣告按钮用复数 `obituaries`。[screens/redux/compendiumscreen.lua:23](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L23) [screens/redux/compendiumscreen.lua:54](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L54-L65) [screens/redux/compendiumscreen.lua:71](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L71-L90) | 讣告面板构造时取 `Morgue:GetRows()`，由滚动网格的 `apply_fn` 绑定行。其他面板和切换见 [[reference/mechanisms/ui/compendium-panels|主菜单「资料」的七个面板与刷新时机]]。[screens/redux/panels/obituariespanel.lua:44](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L44) [screens/redux/panels/obituariespanel.lua:250](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L250-L265) |
| 旧多人菜单「历史」 | `OnHistoryButton` 压入旧独立屏。取死亡记录和玩家历史，先对后者做 `SortBackwards("sort_date")`，默认选中单数 `obituary`，焦点在讣告按钮。[languages/chinese_s.po:438400](../../../../raw/current/scripts/languages/chinese_s.po#L438400-L438402) [screens/multiplayermainscreen.lua:31](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L31) [screens/multiplayermainscreen.lua:746](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L746-L756) [screens/multiplayermainscreen.lua:568](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L568-L574) [screens/morguescreen.lua:224](../../../../raw/current/scripts/screens/morguescreen.lua#L224-L241) | `SetTab` 切两个根控件显隐，`UpdatePlayerHistory` 对遭遇列表调 `SetList`。取消经 `OK` 淡出弹栈，销毁时把传送门交还前屏。[screens/morguescreen.lua:616](../../../../raw/current/scripts/screens/morguescreen.lua#L616-L634) [screens/morguescreen.lua:692](../../../../raw/current/scripts/screens/morguescreen.lua#L692-L710) [screens/morguescreen.lua:652](../../../../raw/current/scripts/screens/morguescreen.lua#L652-L655) |
| 独立 `screens/redux/morguescreen` 定义 | 同样取两张表，使用 `Subscreener` 和 `ScrollingGrid`，默认选择 `encounters`，焦点在菜单。[screens/redux/morguescreen.lua:439](../../../../raw/current/scripts/screens/redux/morguescreen.lua#L439-L458) [screens/redux/morguescreen.lua:483](../../../../raw/current/scripts/screens/redux/morguescreen.lua#L483-L493) | `UpdatePlayerHistory` 对遭遇列表用 `SetItemsData`，取消禁用后 `FadeBack`。按本快照 Lua 的字面模块路径及 `MorgueScreen` 构造点检索，未找到这份独立 Redux 屏的直接挂载。[screens/redux/morguescreen.lua:530](../../../../raw/current/scripts/screens/redux/morguescreen.lua#L530-L533) [screens/redux/morguescreen.lua:544](../../../../raw/current/scripts/screens/redux/morguescreen.lua#L544-L559) |

### 为什么死因、天数和服务器列显示不同

`Morgue` 由 `PlayerDeaths` 创建，`GetRows` 直接返回 `persistdata`。当前资料面板复用行时，数据为空就隐藏内容，否则重新显示并用 `days_survived` 和 `character` 填列。服务器名先过本地词语过滤，隐藏偏好可以覆盖显示值。[gamelogic.lua:1263](../../../../raw/current/scripts/gamelogic.lua#L1263) [playerdeaths.lua:35](../../../../raw/current/scripts/playerdeaths.lua#L35-L37) [screens/redux/panels/obituariespanel.lua:222](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L222-L247)

查死因时区分 Lua 的 `nil` 和字符串 `"NIL"`。`GetKilledByFromMorgueRow` 遇缺值返回空串，玩家击杀直接返回原名。其他情况会把行内 `killed_by` 改为大写，`"NIL"` 按角色分到 `CHARLIE` 或 `DARKNESS`，再查名称表。想查记录为何被裁剪，见 [[reference/mechanisms/core/shard-storage#死亡记录为何没有出现在讣告里|死亡记录保存与裁剪]]。[characterutil.lua:108](../../../../raw/current/scripts/characterutil.lua#L108-L125)

## 典型接入

### 可以进入物品收藏，但开箱或库存仍不可用

1. 多人菜单的 `OnPlayerSummaryButton` 在不支持离线皮肤，且满足「前端离线或网络不在线」时弹提示。其余情况停音乐并切到玩家总览，传入菜单和 `Profile`。总览内的开箱按钮又独立检查离线状态，离线仍弹提示。[screens/redux/multiplayermainscreen.lua:862](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L862-L875) [screens/redux/multiplayermainscreen.lua:721](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L721-L727) [screens/redux/playersummaryscreen.lua:478](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L478-L489)
2. 总览构造时暂停异步文件存在性检查，建立角色群、`bottom_root` 下的物品区与菜单，默认聚焦菜单。`waiting_for_inventory` 中的按钮先禁用。激活时恢复此前记录的焦点，`_RefreshClientData` 刷新人偶、启用这批按钮并更新物品和标题。[screens/redux/playersummaryscreen.lua:27](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L27-L55) [screens/redux/playersummaryscreen.lua:325](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L325-L335) [screens/redux/playersummaryscreen.lua:352](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L352-L356) [screens/redux/playersummaryscreen.lua:366](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L366-L374) [screens/redux/playersummaryscreen.lua:435](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L435-L445)
3. 物品区若在不支持离线皮肤的离线状态构造，更新函数为空。其余情况遇 `hide_items` 或库存未下载就显示载入中，取消旧刷新任务并在屏幕实例上安排 2 秒后重查。可展示时按时间戳降序、同时间按 ID 升序，跳过 `mysterybox`，最多填 6 项。[screens/redux/playersummaryscreen.lua:101](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L101) [screens/redux/playersummaryscreen.lua:117](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L117-L123) [screens/redux/playersummaryscreen.lua:135](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L135-L170) [screens/redux/playersummaryscreen.lua:182](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L182-L192)
4. `DisplayInventoryFailedPopup` 在未标记 `leave_from_fail` 且库存未就绪时另行处理。无令牌再按数据收集设置选择提示或重启选项。有令牌的重试会先设标志再弹掉失败框，建立等待窗与周期检查，发起 `StartGetAllItems` 后清标志。下载停止便调等待窗 `Close`，经 `OnCancel` 执行回调取消轮询再弹栈。[skinsutils.lua:1849](../../../../raw/current/scripts/skinsutils.lua#L1849-L1872) [skinsutils.lua:1875](../../../../raw/current/scripts/skinsutils.lua#L1875-L1892) [skinsutils.lua:1896](../../../../raw/current/scripts/skinsutils.lua#L1896-L1922) [screens/redux/genericwaitingpopup.lua:67](../../../../raw/current/scripts/screens/redux/genericwaitingpopup.lua#L67-L77)

### 从总览打开的衣柜和收藏列表有什么区别

`_RefreshPuppets` 从档案取得最近角色和搭配，再给角色群重排和设置点击动作。点人物直接传 `user_profile, prefab` 给 Redux 衣柜。菜单的 `OnSkinsButton` 则经 `_FadeToScreen` 记焦点、禁用菜单，传总览本身和档案到 `CollectionScreen`。[screens/redux/playersummaryscreen.lua:1](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L1) [screens/redux/playersummaryscreen.lua:17](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L17-L18) [screens/redux/playersummaryscreen.lua:249](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L249-L273) [screens/redux/playersummaryscreen.lua:466](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L466-L476)

角色与牛的预设如何应用，见 [[reference/mechanisms/frontend/dressup-and-skin-presets|角色与皮弗娄牛装扮、服装预设和起始物品珍宝]]。

## 常见陷阱与限制

- **把节庆进度按钮当成同一调用。** 多人菜单在节庆活动中还有受离线皮肤支持或前端在线条件约束的进度控件，复用 `OnPlayerSummaryButton`。已进入节庆屏后，其进度回调直接交给节庆屏自己的切屏方法，构造器首参表达式为 `self.user_profile`，展开的第二参才是 `Profile`。[screens/redux/multiplayermainscreen.lua:637](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L637-L643) [screens/redux/multiplayermainscreen.lua:767](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L767-L773) [screens/redux/festivaleventscreen.lua:42](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L42-L46) [screens/redux/festivaleventscreen.lua:183](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L183-L189)
- **把失活当作退出。** 失活回调禁用小动物控件。取消关闭总览时另走停音乐或取消音乐任务、`FadeBack`，弹栈销毁沿 `Kill` 移除实例及其任务。回到多人菜单时，菜单的 `OnShow` 调用 `PauseFileExistsAsync(false)`。[screens/redux/playersummaryscreen.lua:379](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L379-L385) [screens/redux/playersummaryscreen.lua:448](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L448-L455) [screens/redux/playersummaryscreen.lua:492](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L492-L506) [frontend.lua:1087](../../../../raw/current/scripts/frontend.lua#L1087-L1095) [frontend.lua:1122](../../../../raw/current/scripts/frontend.lua#L1122-L1135) [widgets/screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) [widgets/widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L334) [entityscript.lua:1751](../../../../raw/current/scripts/entityscript.lua#L1751-L1754) [screens/redux/multiplayermainscreen.lua:687](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L687-L700)

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的登录参数、历史入口与当前行绑定、物品收藏的激活、库存等待及关闭。
- 未运行游戏，未验证动态装载、活动可用性、账号服务、库存响应及实际渲染。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
