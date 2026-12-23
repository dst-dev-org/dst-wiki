---
title: 按钮、旋转器、单选组与标签页的选择回调
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 查点击和选项切换何时通知宿主、动画旋转器为何可能重复回调，以及服务器列表两套界面的焦点与标签页接线。
aliases: [AnimButton, UIAnimButton, UIAnim, AnimSpinner, NumericSpinner, RadioButtons, DropDown, TabGroup, HeaderTabs, ListCursor, WheelItem, 旋转器回调两次, 标签高亮却没切页]
tags: [mechanism, ui]
dst_build: "steam-buildid:27519578"
sources:
  - languages/chinese_s.po
  - screens/playerhud.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/optionsscreen.lua
  - screens/redux/pausescreen.lua
  - screens/redux/scarecrowpopupgridloadout.lua
  - screens/redux/serverlistingscreen.lua
  - screens/redux/wardrobepopupgridloadout.lua
  - screens/serverlistingscreen.lua
  - screens/skinsscreen.lua
  - screens/tradescreen.lua
  - screens/wardrobepopup.lua
  - widgets/animbutton.lua
  - widgets/animspinner.lua
  - widgets/button.lua
  - widgets/controls.lua
  - widgets/crafttabs.lua
  - widgets/dressuppanel.lua
  - widgets/dropdown.lua
  - widgets/listcursor.lua
  - widgets/numericspinner.lua
  - widgets/radiobuttons.lua
  - widgets/redux/dressuppanel.lua
  - widgets/redux/headertabs.lua
  - widgets/redux/serversettingstab.lua
  - widgets/redux/templates.lua
  - widgets/spinner.lua
  - widgets/tab.lua
  - widgets/tabgroup.lua
  - widgets/templates.lua
  - widgets/uianim.lua
  - widgets/uianimbutton.lua
  - widgets/wheel.lua
  - widgets/wheelitem.lua
reliability: verified
validation: source-reviewed
status: active
---

# 按钮、旋转器、单选组与标签页的选择回调

## 快速判断

- 客户端判断「选中」先找消费者。`RadioButtons` 比较选项 `data`，`NumericSpinner` 用数值本身作下标和选中数据，`HeaderTabs` 则可只改按钮外观。[widgets/radiobuttons.lua:144-159](../../../../raw/current/scripts/widgets/radiobuttons.lua#L144-L159) [widgets/numericspinner.lua:20-41](../../../../raw/current/scripts/widgets/numericspinner.lua#L20-L41) [widgets/redux/headertabs.lua:43-46](../../../../raw/current/scripts/widgets/redux/headertabs.lua#L43-L46)
- 要处理按下与松开，请核对实际按钮类。`UIAnimButton` 有自己的输入门禁，按住时失焦会由基类清除 `down`。普通暂停菜单的焦点链见 [[reference/mechanisms/ui/pause-options-button-input|游戏内暂停菜单的按钮输入与弹窗焦点归还]]。[widgets/uianimbutton.lua:35-41](../../../../raw/current/scripts/widgets/uianimbutton.lua#L35-L41) [widgets/uianimbutton.lua:48-79](../../../../raw/current/scripts/widgets/uianimbutton.lua#L48-L79) [widgets/button.lua:133-139](../../../../raw/current/scripts/widgets/button.lua#L133-L139)
- 切换一次却回调两次，先查 `AnimSpinner:SetSelectedIndex` 与外层 `Next/Prev`。对声音、计数等只应触发一次的副作用，建议在宿主比较上次实际值。[widgets/animspinner.lua:87-93](../../../../raw/current/scripts/widgets/animspinner.lua#L87-L93) [widgets/animspinner.lua:116-118](../../../../raw/current/scripts/widgets/animspinner.lua#L116-L118) [widgets/animspinner.lua:166-168](../../../../raw/current/scripts/widgets/animspinner.lua#L166-L168)
- HUD 指令轮的 `WheelItem` 返回数据工厂表，创建和销毁按钮由 `Wheel` 负责。表中的执行函数只说明客户端请求入口，不能据此确认命令成功或聊天送达。[widgets/wheelitem.lua:7-20](../../../../raw/current/scripts/widgets/wheelitem.lua#L7-L20) [widgets/wheelitem.lua:22-41](../../../../raw/current/scripts/widgets/wheelitem.lua#L22-L41) [widgets/wheel.lua:43-55](../../../../raw/current/scripts/widgets/wheel.lua#L43-L55) [widgets/wheel.lua:108-118](../../../../raw/current/scripts/widgets/wheel.lua#L108-L118)

## 关键接口

### 同一交易界面的两种动画按钮

`UIAnim` 在自身实体添加 `AnimState`，`GetAnimState` 返回该状态。下面两类都派生自 `Button`，都挂 `UIAnim`，但动画配置和字段不同。[widgets/uianim.lua:3-9](../../../../raw/current/scripts/widgets/uianim.lua#L3-L9)

| 宿主和入口 | 配置、切换与中断 |
|---|---|
| `TradeScreen` 的机器重置和交易按钮 | 通过 Redux 的 `TEMPLATES.old.AnimTextButton` 取得 `AnimButton`，模板设置点击回调和文字。`button.anim` 的 bank、build 共用 `animname`，状态表可指定 `idle/over/disabled`。获焦时须可用且未选中才切到悬停，失焦时选中或禁用状态会阻止回闲置。[screens/tradescreen.lua:304-323](../../../../raw/current/scripts/screens/tradescreen.lua#L304-L323) [widgets/redux/templates.lua:22](../../../../raw/current/scripts/widgets/redux/templates.lua#L22) [widgets/templates.lua:970-983](../../../../raw/current/scripts/widgets/templates.lua#L970-L983) [widgets/animbutton.lua:5-24](../../../../raw/current/scripts/widgets/animbutton.lua#L5-L24) [widgets/animbutton.lua:28-45](../../../../raw/current/scripts/widgets/animbutton.lua#L28-L45) |
| `TradeScreen` 的乌鸦按钮 | `fixed_root` 直接挂 `UIAnimButton`，分传 bank、build，内部保存 `uianim` 与 `animstate`。交易界面给两段动画设循环，点击时还检查 `quitting`。[screens/tradescreen.lua:150-161](../../../../raw/current/scripts/screens/tradescreen.lua#L150-L161) [widgets/uianimbutton.lua:5-17](../../../../raw/current/scripts/widgets/uianimbutton.lua#L5-L17) |
| `UIAnimButton:OnControl` | 需启用、有焦点、未选中且控制键匹配。首次按下置 `down`，有 `whiledown` 才在此启动更新，并调用存在的 `ondown`。松开仍有按下记录才置假、调 `onclick` 并停更。禁用与选中另有动画分支。[widgets/uianimbutton.lua:48-81](../../../../raw/current/scripts/widgets/uianimbutton.lua#L48-L81) [widgets/uianimbutton.lua:85-96](../../../../raw/current/scripts/widgets/uianimbutton.lua#L85-L96) |

### 单选组与下拉列表

- Redux 服务器设置把 `RadioButtons` 挂在隐私组上。`SetSelected(data)` 找到首个匹配项即转下标。合法下标会重绘，只有新旧 `data` 不同才向回调传新数据。这里的回调刷新群组控件、更新槽位并标记配置有改动。[widgets/redux/serversettingstab.lua:115-122](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L115-L122) [widgets/radiobuttons.lua:135-159](../../../../raw/current/scripts/widgets/radiobuttons.lua#L135-L159) [widgets/radiobuttons.lua:195-202](../../../../raw/current/scripts/widgets/radiobuttons.lua#L195-L202)
- `UpdateButtons` 复用已有按钮，为缺项新建，重绑文本和点击、同步选中图，杀掉末尾多余项。焦点方向按横排或竖排在启用按钮间接线。禁用选项后要分别查数据选中值与手柄可达性。[widgets/radiobuttons.lua:70-99](../../../../raw/current/scripts/widgets/radiobuttons.lua#L70-L99) [widgets/radiobuttons.lua:103-121](../../../../raw/current/scripts/widgets/radiobuttons.lua#L103-L121)
- `DropDown` 将字符串转成带 `isselected` 的数据，`ScrollableList` 回填可见行的文字和索引。多选按下确认即切换，撤选时调用存在的 `onunselectfn`。单选在松开时先清选择，再设文本并收起。`Close` 隐藏列表并切换箭头，不销毁行。[widgets/dropdown.lua:22](../../../../raw/current/scripts/widgets/dropdown.lua#L22) [widgets/dropdown.lua:65-82](../../../../raw/current/scripts/widgets/dropdown.lua#L65-L82) [widgets/dropdown.lua:134-157](../../../../raw/current/scripts/widgets/dropdown.lua#L134-L157) [widgets/dropdown.lua:212-219](../../../../raw/current/scripts/widgets/dropdown.lua#L212-L219) [widgets/dropdown.lua:243-248](../../../../raw/current/scripts/widgets/dropdown.lua#L243-L248)
- 这个下拉框只按模块行为说明。全快照 Lua 搜索 `widgets/dropdown`、`DropDown`，旧皮肤屏的导入行是注释，未确认实际装配入口。[screens/skinsscreen.lua:9](../../../../raw/current/scripts/screens/skinsscreen.lua#L9)

## 关键流程

### 数值旋转器与动画旋转器何时通知

1. 暂停页打开 Redux 设置。以「音效音量」为例，`CreateNumericSpinner` 返回包裹控件的 `spinner`。模板经 `StandardNumericSpinner` 建 `NumericSpinner`，此处范围为 0 到 10，未传可编辑开关。设置页直接覆写 `OnChanged`，把数据写进 `working.fxvolume` 后应用音量并刷新菜单。[screens/redux/pausescreen.lua:8](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L8) [screens/redux/pausescreen.lua:98](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L98) [screens/redux/optionsscreen.lua:1407-1410](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1407-L1410) [widgets/redux/templates.lua:1207](../../../../raw/current/scripts/widgets/redux/templates.lua#L1207) [widgets/redux/templates.lua:1300-1305](../../../../raw/current/scripts/widgets/redux/templates.lua#L1300-L1305) [screens/redux/optionsscreen.lua:1728-1734](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1728-L1734) [languages/chinese_s.po:440135-440137](../../../../raw/current/scripts/languages/chinese_s.po#L440135-L440137)
2. 数值类用 `min/max` 覆写下标边界。另开可编辑模式时设数字字符过滤，读取选中下标时还需未在更新、文本可转数字才用上下限夹住输入。基类 `SetSelectedIndex` 更新文字和状态后退出更新标志，`Next` 在实际换项时随后传旧下标给 `Changed`。[widgets/numericspinner.lua:7-15](../../../../raw/current/scripts/widgets/numericspinner.lua#L7-L15) [widgets/numericspinner.lua:24-33](../../../../raw/current/scripts/widgets/numericspinner.lua#L24-L33) [widgets/numericspinner.lua:44-49](../../../../raw/current/scripts/widgets/numericspinner.lua#L44-L49) [widgets/spinner.lua:495-515](../../../../raw/current/scripts/widgets/spinner.lua#L495-L515) [widgets/spinner.lua:421-440](../../../../raw/current/scripts/widgets/spinner.lua#L421-L440)
3. 以旧屏 `screens/wardrobepopup` 内部接线为例，它挂载的是 `widgets/dressuppanel` 的 `DressupPanel`。仅当 `TheNet:IsOnlineMode()` 为真时，面板才创建旋转器组，把各槽位的选项交给 `AnimSpinner`，给 `SWAP_ICON` 设皮肤替换。基础槽回调在角色非 `random` 时重读选中项并刷新模型。`widgets/redux/dressuppanel` 另有自己的旋转器构造。[screens/wardrobepopup.lua:5](../../../../raw/current/scripts/screens/wardrobepopup.lua#L5) [screens/wardrobepopup.lua:44](../../../../raw/current/scripts/screens/wardrobepopup.lua#L44) [widgets/animspinner.lua:62-71](../../../../raw/current/scripts/widgets/animspinner.lua#L62-L71) [widgets/dressuppanel.lua:40-41](../../../../raw/current/scripts/widgets/dressuppanel.lua#L40-L41) [widgets/dressuppanel.lua:60-72](../../../../raw/current/scripts/widgets/dressuppanel.lua#L60-L72) [widgets/dressuppanel.lua:139](../../../../raw/current/scripts/widgets/dressuppanel.lua#L139) [widgets/dressuppanel.lua:346-349](../../../../raw/current/scripts/widgets/dressuppanel.lua#L346-L349) [widgets/dressuppanel.lua:367](../../../../raw/current/scripts/widgets/dressuppanel.lua#L367) [widgets/dressuppanel.lua:384-398](../../../../raw/current/scripts/widgets/dressuppanel.lua#L384-L398) [widgets/redux/dressuppanel.lua:260-263](../../../../raw/current/scripts/widgets/redux/dressuppanel.lua#L260-L263)
4. `AnimSpinner:SetSelectedIndex` 夹住索引并更新文字。配置了原符号且选项含 build 和 symbol 才按皮肤标志选择覆盖方式。它清掉 `updating` 后主动 `Changed(self:GetSelectedData())`，外层有效切换又调一次同样的 `Changed`。若回调正常返回且未改变接线，两次都可能传到同一监听。[widgets/animspinner.lua:125-126](../../../../raw/current/scripts/widgets/animspinner.lua#L125-L126) [widgets/animspinner.lua:133-150](../../../../raw/current/scripts/widgets/animspinner.lua#L133-L150) [widgets/animspinner.lua:157-168](../../../../raw/current/scripts/widgets/animspinner.lua#L157-L168) [widgets/animspinner.lua:74-93](../../../../raw/current/scripts/widgets/animspinner.lua#L74-L93) [widgets/animspinner.lua:99-118](../../../../raw/current/scripts/widgets/animspinner.lua#L99-L118) [widgets/spinner.lua:558-572](../../../../raw/current/scripts/widgets/spinner.lua#L558-L572)

当前游戏内衣柜要从 `PlayerHud:OpenWardrobeScreen(target)` 排查。没有目标时构造玩家的 Redux 网格弹窗，目标非空时构造稻草人的 Redux 网格弹窗，再交给 `OpenScreenUnderPause`。两者都在 `proot` 上挂 `LoadoutSelect`，上述旋转器的通知次数不能推到这两条路径。[screens/playerhud.lua:61-64](../../../../raw/current/scripts/screens/playerhud.lua#L61-L64) [screens/playerhud.lua:519](../../../../raw/current/scripts/screens/playerhud.lua#L519) [screens/playerhud.lua:527-541](../../../../raw/current/scripts/screens/playerhud.lua#L527-L541) [screens/playerhud.lua:552](../../../../raw/current/scripts/screens/playerhud.lua#L552) [screens/redux/wardrobepopupgridloadout.lua:5](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L5) [screens/redux/wardrobepopupgridloadout.lua:89](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L89) [screens/redux/scarecrowpopupgridloadout.lua:5](../../../../raw/current/scripts/screens/redux/scarecrowpopupgridloadout.lua#L5) [screens/redux/scarecrowpopupgridloadout.lua:44](../../../../raw/current/scripts/screens/redux/scarecrowpopupgridloadout.lua#L44)

### 指令轮重建与执行

`Controls` 在 `commandwheelroot` 建轮盘，把取消和执行后回调都接到关闭指令轮。站立和骑乘分别构造表情分组，再按骑乘状态选表。表情入口的检查函数排除 `playerghost`，`Wheel` 按 `checkenabled` 的返回值判断禁用。只有 `IsConsole()` 且平台不是 `SWITCH` 时，指令轮才插入私语和普通聊天项。[widgets/controls.lua:323-325](../../../../raw/current/scripts/widgets/controls.lua#L323-L325) [widgets/controls.lua:393-396](../../../../raw/current/scripts/widgets/controls.lua#L393-L396) [widgets/controls.lua:1133-1145](../../../../raw/current/scripts/widgets/controls.lua#L1133-L1145) [widgets/controls.lua:1164-1186](../../../../raw/current/scripts/widgets/controls.lua#L1164-L1186) [widgets/wheel.lua:248-254](../../../../raw/current/scripts/widgets/wheel.lua#L248-L254) [widgets/wheel.lua:218](../../../../raw/current/scripts/widgets/wheel.lua#L218)

`SetItems` 替换同名数据集时销毁旧项持有的控件，遇到嵌套表还递归装配。点击子轮入口先关闭当前轮再打开指定名称。叶项执行函数返回真会阻止后续 `OnExecute`。表情项调用用户命令入口，聊天项则打开虚拟键盘，回传文本非空才调用 `TheNet:Say`。[widgets/wheel.lua:43-55](../../../../raw/current/scripts/widgets/wheel.lua#L43-L55) [widgets/wheel.lua:67](../../../../raw/current/scripts/widgets/wheel.lua#L67) [widgets/wheel.lua:108-118](../../../../raw/current/scripts/widgets/wheel.lua#L108-L118) [widgets/wheelitem.lua:10-18](../../../../raw/current/scripts/widgets/wheelitem.lua#L10-L18) [widgets/wheelitem.lua:22-36](../../../../raw/current/scripts/widgets/wheelitem.lua#L22-L36)

## 典型接入

### 服务器筛选与详情怎样切换

Redux 多人主菜单将 Redux 服务器列表类交给在线界面入口。其侧栏挂 `HeaderTabs`，两项回调都转 `ToggleShowFilters`。构造器原地包装每个 `entry.cb`，先清除旧选择、选中新按钮并置前，再调原回调。菜单接收转发焦点。[screens/redux/multiplayermainscreen.lua:18](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L18) [screens/redux/multiplayermainscreen.lua:859](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L859) [screens/redux/serverlistingscreen.lua:2143-2155](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L2143-L2155) [widgets/redux/headertabs.lua:11-22](../../../../raw/current/scripts/widgets/redux/headertabs.lua#L11-L22) [widgets/redux/headertabs.lua:36-40](../../../../raw/current/scripts/widgets/redux/headertabs.lua#L36-L40)

宿主依据 `filters_shown` 和 `forcehide` 决定实际分支。打开时显筛选、隐详情，关闭时有选中服务器才显示详情。手柄已连接且原区域有焦点时转交焦点。两支各自调用 `SelectButton` 校准按钮，该方法按循环下标选中并置前，不执行菜单回调。自定义页只调这个方法会出现标签亮了但内容没切换的现象。[screens/redux/serverlistingscreen.lua:368-388](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L368-L388) [widgets/redux/headertabs.lua:43-46](../../../../raw/current/scripts/widgets/redux/headertabs.lua#L43-L46)

列表行名为 `cursor` 也要查构造。Redux 行用 `TEMPLATES.ListItemBackground`，旧文件才直接挂 `ListCursor` 并绑定按下和点击。后者接上 `SetParentList` 后可转发滚动与焦点移动，`SetSelected` 改标志和选中图透明度。[screens/redux/serverlistingscreen.lua:1028-1038](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1028-L1038) [screens/serverlistingscreen.lua:881-885](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L881-L885) [screens/serverlistingscreen.lua:1133](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L1133) [widgets/listcursor.lua:20-21](../../../../raw/current/scripts/widgets/listcursor.lua#L20-L21) [widgets/listcursor.lua:36-66](../../../../raw/current/scripts/widgets/listcursor.lua#L36-L66) [widgets/listcursor.lua:69-83](../../../../raw/current/scripts/widgets/listcursor.lua#L69-L83)

## 常见陷阱与限制

- `Spinner:Changed` 按参数去 `options` 取旧数据。动画旋转器两处传入的都是新数据，因此回调第二参不保证是原选项。要做差量更新，宿主应自行保留旧值。[widgets/spinner.lua:558-562](../../../../raw/current/scripts/widgets/spinner.lua#L558-L562) [widgets/animspinner.lua:91-93](../../../../raw/current/scripts/widgets/animspinner.lua#L91-L93) [widgets/animspinner.lua:166-168](../../../../raw/current/scripts/widgets/animspinner.lua#L166-L168)
- `TabGroup` 走另一套流程。`AddTab` 挂 `Tab`，`OpenTab` 只选存在且在 `shown` 中为真的项。确认松开可撤选，选择时组内先全部撤选，再调 `selectfn`，最后才写 `selected = true`。旧 `CraftTabs` 用它建页签，当前 `Controls` 虽导入旧类，实际制作菜单挂的是 Redux `CraftingMenu`。[widgets/tabgroup.lua:95-107](../../../../raw/current/scripts/widgets/tabgroup.lua#L95-L107) [widgets/tabgroup.lua:154-158](../../../../raw/current/scripts/widgets/tabgroup.lua#L154-L158) [widgets/tab.lua:47-58](../../../../raw/current/scripts/widgets/tab.lua#L47-L58) [widgets/tab.lua:164-176](../../../../raw/current/scripts/widgets/tab.lua#L164-L176) [widgets/crafttabs.lua:89](../../../../raw/current/scripts/widgets/crafttabs.lua#L89) [widgets/crafttabs.lua:179](../../../../raw/current/scripts/widgets/crafttabs.lua#L179) [widgets/controls.lua:15-16](../../../../raw/current/scripts/widgets/controls.lua#L15-L16) [widgets/controls.lua:301-304](../../../../raw/current/scripts/widgets/controls.lua#L301-L304)

## 验证记录

- 2026-12-12 按 Steam build 26797476 审阅按钮、旋转器、单选和页签的输入与回调、列表行、指令轮及所列宿主。
- 未核动画资源、所有旧界面的可达性、网络命令执行结果与平台输入实效。
- 未运行游戏。

服务器行复用见 [[reference/mechanisms/ui/layout-and-scrolling|网格布局、分页列表与裁剪滚动]]。交易选择器见 [[reference/mechanisms/ui/templates-and-media|两套界面模板、物品图标与加载和媒体控件]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
