---
title: 游戏内暂停菜单的按钮输入与弹窗焦点归还
created: 2026-12-07
updated: "2026-12-20"
type: mechanism
summary: 查游戏内暂停菜单「设置」按钮如何由鼠标或手柄获焦并确认，以及远端客户端取消断开联线后输入和焦点怎样回到暂停菜单。
aliases: [暂停菜单设置按钮, 暂停菜单选项按钮, 鼠标能点击但手柄选不到, 手柄选中按钮却无法确认, ImageButton, 断开联线确认框, 取消弹窗后焦点回到哪个按钮]
tags: [mechanism, ui]
dst_build: "steam-buildid:27519578"
sources: [screens/playerhud.lua, screens/redux/pausescreen.lua, screens/redux/optionsscreen.lua, screens/redux/popupdialog.lua, widgets/redux/templates.lua, widgets/menu.lua, widgets/imagebutton.lua, widgets/button.lua, widgets/screen.lua, widgets/widget.lua, input.lua, frontend.lua, update.lua, constants.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 游戏内暂停菜单的按钮输入与弹窗焦点归还

## 快速判断

本地玩家 HUD 打开的游戏内 `PauseScreen` 中，鼠标主键和手柄确认共用「设置」项的 `ImageButton`。该项的键是 `STRINGS.UI.PAUSEMENU.OPTIONS`，此 build 的简中界面显示「设置」。鼠标由悬停命中建立焦点，手柄由默认焦点和菜单项之间的方向连接进入。两种路径都会把逻辑上的 `CONTROL_ACCEPT` 交给同一个按钮，按钮在有效按下后收到有效松开时执行打开设置页的回调。[HUD 打开暂停菜单](../../../../raw/current/scripts/screens/playerhud.lua#L1468-L1505) · [简中词条](../../../../raw/current/scripts/languages/chinese_s.po#L441370-L441372) · [前端控制转换](../../../../raw/current/scripts/frontend.lua#L431-L441) · [按钮的确认处理](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L223)

远端客户端从暂停菜单选「断开联线」，再在「离开服务器」确认框选「先别…」，原暂停界面会回到栈顶并接收后续界面控制。暂停页激活时尝试恢复打开弹窗时保存的焦点，鼠标追踪中的悬停命中随后可以改变它。[远端客户端的确认框](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L228-L233) · [出栈与恢复活动](../../../../raw/current/scripts/frontend.lua#L1123-L1144) · [焦点保存和恢复](../../../../raw/current/scripts/widgets/screen.lua#L28-L43) · [悬停获焦](../../../../raw/current/scripts/frontend.lua#L931-L945)

## 关键流程

### 找到实际控件

`PauseScreen:BuildMenu()` 读取 `STRINGS.UI.PAUSEMENU.OPTIONS`，记录 `options_button_index`，在 `proot` 下挂载纵向的 `Menu`。这项只有文字和 `cb`，`Menu` 用 `carny_xlong` 样式生成 `ImageButton`，分别通过 `SetText(text)` 和 `SetOnClick(cb)` 写入。调试时从 `screen.menu.items[screen.options_button_index]` 取当前实例。[设置项及索引](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L96-L107) · [菜单挂载](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L142-L152) · [菜单项入参](../../../../raw/current/scripts/widgets/menu.lua#L15-L24) · [样式与实例](../../../../raw/current/scripts/widgets/menu.lua#L193-L210) · [文字和回调接线](../../../../raw/current/scripts/widgets/menu.lua#L241-L260) · [按钮写入文字](../../../../raw/current/scripts/widgets/button.lua#L345-L349)

`serverpauseddirty` 触发的 `UpdateText()` 更新标题、说明及已有的暂停服务器项。应用设置时，如果原暂停页仍在栈中，`OptionsScreen:Apply()` 会调用它的 `BuildMenu()`，销毁旧菜单和子控件，按当前词条重新创建设置按钮。[暂停状态监听](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L48) · [状态刷新的对象](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L168-L190) · [应用设置时重建](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L923-L924) · [重建入口](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L59-L71) · [子控件清理](../../../../raw/current/scripts/widgets/widget.lua#L291-L298) · [控件销毁](../../../../raw/current/scripts/widgets/widget.lua#L325-L334)

### 鼠标悬停与手柄导航怎样进入同一个按钮

| 输入 | 焦点怎样进入 | 谁把确认交给按钮 |
|---|---|---|
| 鼠标 | 正常刷新时，鼠标启用才由 `Input:OnUpdate()` 从 `TheSim:GetEntitiesAtScreenPoint()` 更新命中列表。前端启用鼠标追踪且未锁焦点时，`DoHoverFocusUpdate()` 对首个命中实体的 `widget` 调用 `SetFocus()`。若命中按钮的子控件，`SetFocusFromChild()` 沿父链建立焦点并清掉同级旧焦点。[输入与前端更新顺序](../../../../raw/current/scripts/update.lua#L81-L96) · [鼠标命中更新](../../../../raw/current/scripts/input.lua#L519-L524) · [悬停获焦](../../../../raw/current/scripts/frontend.lua#L931-L945) · [控件父链获焦](../../../../raw/current/scripts/widgets/widget.lua#L632-L685) | `Input:OnControl()` 在鼠标启用时把 `CONTROL_PRIMARY` 交给前端。前端标记 `isprimary`，再把它作为 `CONTROL_ACCEPT` 分发。原始 `OnMouseButton` 是另一条入口，会设 `tracking_mouse` 并走栈顶的 `OnMouseButton` 树，按钮的 `onclick` 接在逻辑控制事件上。[两种输入入口](../../../../raw/current/scripts/input.lua#L163-L184) · [前端转换](../../../../raw/current/scripts/frontend.lua#L426-L441) · [原始鼠标事件](../../../../raw/current/scripts/frontend.lua#L1288-L1300) · [鼠标事件树](../../../../raw/current/scripts/widgets/widget.lua#L56-L62) |
| 手柄 | `PauseScreen` 把 `default_focus` 指向菜单。入栈时前端在未追踪鼠标时调用 `SetDefaultFocus()`，屏幕激活也会用有效的 `last_focus` 或回落到默认焦点。`Menu:SetFocus()` 在无显式索引时取上次获焦项，原版新菜单没有记录时取首项。前端轮询方向控制并调用 `OnFocusMove`，菜单项用 `SetFocusChangeDir` 串接上下相邻项。该方向的目标可见且自身 `enabled` 时才转交焦点。若原有焦点未消费方向移动，前端在仍追踪鼠标时可用这次方向按下切回默认焦点。[默认焦点配置](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L142-L152) · [入栈默认焦点](../../../../raw/current/scripts/frontend.lua#L998-L999) · [设置默认焦点](../../../../raw/current/scripts/widgets/screen.lua#L70-L75) · [屏幕激活](../../../../raw/current/scripts/widgets/screen.lua#L32-L43) · [默认菜单项](../../../../raw/current/scripts/widgets/menu.lua#L70-L85) · [方向连接](../../../../raw/current/scripts/widgets/menu.lua#L102-L116) · [方向轮询](../../../../raw/current/scripts/frontend.lua#L864-L871) · [前端方向分发](../../../../raw/current/scripts/frontend.lua#L404-L417) · [方向目标门禁](../../../../raw/current/scripts/widgets/widget.lua#L72-L103) | 手柄确认对应 `CONTROL_ACCEPT`，与鼠标主键转成的值相同。前端把它交给栈顶屏幕。[确认控制值](../../../../raw/current/scripts/constants.lua#L147) · [前端控制分发](../../../../raw/current/scripts/frontend.lua#L431-L441) |

两条确认路径都受前端控制禁用状态约束，例如该按钮触发的淡出或显示全局错误界面。前端还允许正在处理文字输入但未获焦的控件先消费事件。暂停界面先交给继承的 `Widget:OnControl()`，事件沿当前焦点分支经过 `proot` 和菜单，到达该项后由 `ImageButton:OnControl()` 消费。`Button` 提供默认 `CONTROL_ACCEPT`、`mouseonly = false` 和 `SetOnClick()`，此实例实际执行确认的是 `ImageButton` 的覆写。[前端门禁](../../../../raw/current/scripts/frontend.lua#L398-L402) · [文字控件的优先分发](../../../../raw/current/scripts/frontend.lua#L426-L441) · [暂停界面先分发子树](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L237-L245) · [控件焦点分发](../../../../raw/current/scripts/widgets/widget.lua#L124-L138) · [按钮默认控制](../../../../raw/current/scripts/widgets/button.lua#L21-L27) · [继承关系](../../../../raw/current/scripts/widgets/imagebutton.lua#L1-L10) · [回调存储](../../../../raw/current/scripts/widgets/button.lua#L243-L245)

### 松开时怎样执行回调

1. `ImageButton:OnControl()` 要求按钮有焦点且 `IsEnabled()` 为真，后者会查父链。按钮已处于 `selected` 状态时，需要 `AllowOnControlWhenSelected` 才放行。通过这些条件后，事件需匹配 `ResolveVirtualControls(self.control)` 的结果。原版 `CONTROL_ACCEPT` 按原值匹配。遇到 `mouseonly` 按钮时还要求前端的 `isprimary` 为真。[控件启用条件](../../../../raw/current/scripts/widgets/widget.lua#L233-L241) · [控件事件门禁](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L180) · [实控制值解析](../../../../raw/current/scripts/input.lua#L339-L349)
2. 匹配的按下把 `self.down` 置为真。匹配的松开仍通过上述门禁且 `self.down` 为真时，按钮清除按下状态、复位，再调用已接好的 `self.onclick()`。没有按下状态时，匹配的松开仍可返回 `true` 表示消费。按钮失焦会经过基类清掉按下状态，因此把焦点移到另一项后再松开，原按钮这次按下不会打开设置页。[按下与松开](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L223) · [失焦转给基类](../../../../raw/current/scripts/widgets/imagebutton.lua#L141-L145) · [清除按下状态](../../../../raw/current/scripts/widgets/button.lua#L126-L140)
3. 「设置」的回调启动 `FADE_OUT`。前端更新执行淡出结束回调时才 `PushScreen(OptionsScreen())`，随后淡入，并写入暂停界面的 `last_focus`，指向设置项。若设置页应用操作重建原暂停菜单，`BuildMenu()` 会指向新创建的设置项。[设置回调](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L96-L107) · [登记过渡回调](../../../../raw/current/scripts/frontend.lua#L1038-L1045) · [淡出完成后取出并执行回调](../../../../raw/current/scripts/frontend.lua#L688-L694) · [设置页重建入口](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L923-L924) · [复位保存的焦点指针](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L142-L152)

### 取消断开联线确认后焦点回到哪里

在已入场且 `TheNet:GetIsHosting()` 为假的远端客户端上，`BuildMenu()` 读取 `DISCONNECT`（「断开联线」），`doconfirmquit()` 每次新建弹窗时读取 `CLIENTQUITTITLE`（「离开服务器」）、`CLIENTQUITBODY` 和 `NO`（「先别…」）。`Menu` 构造时给按钮调用 `SetText()`。取消后继续使用原菜单，再开弹窗时重新读取弹窗词条。前述 `UpdateText()` 只刷新暂停页标题、说明和暂停服务器项。文字有误先查构造入参。按钮不可见时查 `shown` 父链，已获焦但缺高亮时查获焦反馈，见「典型接入」。[打开项](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L132) · [客户端分支](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L228-L233) · [菜单写入文字](../../../../raw/current/scripts/widgets/menu.lua#L259) · [打开项译文](../../../../raw/current/scripts/languages/chinese_s.po#L441330-L441332) · [弹窗标题译文](../../../../raw/current/scripts/languages/chinese_s.po#L441310-L441312) · [取消项译文](../../../../raw/current/scripts/languages/chinese_s.po#L441365-L441367)

1. **打开前**，栈顶 `PauseScreen` 的「断开联线」按钮在有效确认松开时调用 `doconfirmquit()`。`PushScreen()` 先调用暂停页的 `OnBecomeInactive()`，把最深焦点记入 `last_focus`。手柄可把焦点移到按钮本身。鼠标命中按钮子控件时，记录的可以是该子控件。[点击回调](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L132) · [入栈先通知失活](../../../../raw/current/scripts/frontend.lua#L983-L985) · [保存焦点](../../../../raw/current/scripts/widgets/screen.lua#L28-L30) · [最深焦点](../../../../raw/current/scripts/widgets/widget.lua#L592-L602)
2. **弹窗活动中**，`PopupDialogScreen` 挂到 `screenroot` 并成为栈顶和 UI 根。默认焦点经 `dialog` 转给横向按钮菜单。通过前端门禁的控制先交给弹窗的焦点树。鼠标悬停或手柄移到「先别…」后，该 `ImageButton` 在有效确认松开时执行 `NO` 的 `PopScreen()`。[挂载与激活](../../../../raw/current/scripts/frontend.lua#L987-L1001) · [UI 根](../../../../raw/current/scripts/widgets/screen.lua#L32-L43) · [弹窗构造和输入](../../../../raw/current/scripts/screens/redux/popupdialog.lua#L52-L81) · [按钮菜单](../../../../raw/current/scripts/widgets/redux/templates.lua#L1808-L1811) · [焦点转交](../../../../raw/current/scripts/widgets/widget.lua#L659-L665) · [前端分发](../../../../raw/current/scripts/frontend.lua#L431-L441)

   这两项都未指定 `controller_control`，模板把 `CONTROL_CANCEL` 配给末项 `NO`。焦点树未消费该控制时，弹窗在松开时直接调用同一个 `NO` 回调，焦点可在别处。模板的手柄连接门禁只用于 `CONTROL_MENU_START`。[弹窗后备分发](../../../../raw/current/scripts/screens/redux/popupdialog.lua#L77-L81) · [绑定与松开判定](../../../../raw/current/scripts/widgets/redux/templates.lua#L1944-L1971)
3. **取消后**，无参 `PopScreen()` 让栈顶弹窗失活并销毁。原 `PauseScreen` 回到栈顶，经 `SetFocus()`、`OnBecomeActive()` 后接收后续界面控制。它又收到栈顶的 `OnUpdate()`，但 `doconfirmquit()` 留下的 `self.active = false` 使其跳过 `SetPause(true)`。取消回调只弹出确认框。关闭暂停页的 `unpause()` 才会在这条路径中调用 `SetPause(false)`。[出栈与激活](../../../../raw/current/scripts/frontend.lua#L1123-L1144) · [栈顶更新](../../../../raw/current/scripts/frontend.lua#L765-L766) · [暂停字段赋值](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L204-L205) · [暂停页更新与激活](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L247-L257) · [关闭暂停页](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L196-L202)

手柄方向导航消费输入时，前端关闭鼠标追踪。在以手柄导航并确认、期间鼠标追踪保持关闭、原按钮仍有效且取消时无新的焦点移动的情境下，暂停页激活会对保存的「断开联线」按钮调用 `SetFocus()`。保存对象缺失或实体失效时，激活方法回落到 `default_focus`，本例设为暂停菜单，由菜单选取记住的菜单项或初始项。[方向导航与追踪](../../../../raw/current/scripts/frontend.lua#L404-L417) · [恢复焦点与默认分支](../../../../raw/current/scripts/widgets/screen.lua#L32-L43) · [暂停菜单的默认焦点](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L142-L152) · [菜单默认项](../../../../raw/current/scripts/widgets/menu.lua#L70-L85)

`PopScreen()` 在恢复焦点后刷新指针命中并调用 `Update(0)`。这次 `Update()` 在 `IsControlsDisabled()` 为假时调用 `DoHoverFocusUpdate()`。悬停更新本身要求鼠标追踪开启且焦点未锁定，然后根据首个命中实体的 `widget` 设焦点。没有命中实体或首个命中实体没有 `widget` 时，悬停改给栈顶自身设焦点。命中原按钮或其子控件可使按钮获焦。[刷新后更新](../../../../raw/current/scripts/frontend.lua#L1132-L1144) · [刷新命中](../../../../raw/current/scripts/input.lua#L515-L517) · [Update 的调用门禁](../../../../raw/current/scripts/frontend.lua#L769) · [更新调用悬停](../../../../raw/current/scripts/frontend.lua#L879) · [悬停命中](../../../../raw/current/scripts/frontend.lua#L931-L945)

## 典型接入

- 按钮不可见时，检查它和父节点的 `shown`，以及淡出遮罩是否盖住界面。`Hide()` 和 `Show()` 设置 `shown`，方向导航会通过 `IsVisible()` 检查整条父链。鼠标能点击但手柄选不到时，再查焦点是否经过 `screen.menu`，以及邻项自身是否启用。确认另走上文的前端和按钮门禁。[显隐实现](../../../../raw/current/scripts/widgets/widget.lua#L311-L323) · [淡出遮罩](../../../../raw/current/scripts/frontend.lua#L624-L629) · [菜单方向连接](../../../../raw/current/scripts/widgets/menu.lua#L102-L116) · [方向目标门禁](../../../../raw/current/scripts/widgets/widget.lua#L72-L103)
- 排查「手柄已聚焦但按不动」时，核对父链启用状态、`selected` 状态，以及当前实例绑定的控制值。若改成 `button:SetControl(CONTROL_PRIMARY)`，基类会把控制值存成 `CONTROL_ACCEPT` 并设置 `mouseonly = true`。这样鼠标主键通过 `isprimary` 门禁，手柄确认进不了点击分支。[控制键设置](../../../../raw/current/scripts/widgets/button.lua#L47-L54) · [按钮的设备门禁](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L180)
- 焦点已经到达按钮但缺少高亮时，检查获焦反馈。原版「设置」用独立的 hover 纹理，常规获焦缩放分支要求正常与获焦纹理相同。配置了 `hover_overlay` 才会显示该覆盖层。按钮启用且未处于 `selected` 状态时，基类设置获焦文字色，并在前端 `GetFadeLevel() <= 0` 时播放悬停音。确认仍按 `ImageButton:OnControl()` 的门禁判断。[设置项纹理](../../../../raw/current/scripts/widgets/menu.lua#L208-L210) · [获焦显示](../../../../raw/current/scripts/widgets/imagebutton.lua#L108-L139) · [文字与声音](../../../../raw/current/scripts/widgets/button.lua#L111-L124) · [确认门禁](../../../../raw/current/scripts/widgets/imagebutton.lua#L174-L180)
- 给同一按钮改文字与处理重建时机，沿用 API13 的 [[reference/api/ui/add-class-post-construct#给本地游戏内暂停菜单的选项加可见标记|给暂停菜单的设置项加标记]]。处理自定义 HUD 面板对角色控制的影响时，见 [[reference/api/ui/set-mod-hud-focus#关键流程|HUD 的玩法输入门禁]]。
- 排查弹窗关闭后的输入归属时，先记下暂停页实例。用手柄移到「断开联线」并确认，再移到「先别…」并确认，期间保持鼠标静止，末次确认时松开方向控制。预期 `GetActiveScreen()` 依次返回暂停页、弹窗、原暂停页，取消后暂停页的 `GetDeepestFocus()` 返回「断开联线」按钮。重开后将焦点留在另一项，检查 `CONTROL_CANCEL` 松开是否也回到原暂停页。换用鼠标时，取消后按光标命中检查最深焦点。[活动屏幕查询](../../../../raw/current/scripts/frontend.lua#L1157-L1159) · [最深焦点](../../../../raw/current/scripts/widgets/widget.lua#L592-L602) · [出栈时的焦点和命中刷新](../../../../raw/current/scripts/frontend.lua#L1132-L1144)

## 验证记录

- Steam build `26797476` 源码覆盖设置项的文字、显隐、反馈和确认，以及远端断开联线弹窗的构造、确认与取消控制、焦点和暂停页更新门禁。
- 未覆盖物理键位、指针命中几何、实际暂停效果、设置页退出和确认断开。游戏未运行，接入步骤为源码预期。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]]。
