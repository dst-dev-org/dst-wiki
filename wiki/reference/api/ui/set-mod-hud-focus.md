---
title: SetModHUDFocus 为模组 HUD 控件申请玩法输入焦点
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在具有本地玩家 HUD 的游戏进程里按登记键申请和释放 HUD 输入焦点，让玩家控制器按 HUD 门禁处理玩法输入。
aliases: [SetModHUDFocus, HUD 焦点, 模组面板阻止角色移动, HUD 控件关闭后无法移动]
tags: [modding, ui, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, screens/playerhud.lua, prefabs/player_common.lua, prefabs/player_classified.lua, components/playercontroller.lua, frontend.lua, input.lua, widgets/screen.lua, widgets/widget.lua, widgets/textbutton.lua, widgets/button.lua, widgets/controls.lua, widgets/votedialog.lua, widgets/worldresettimer.lua]
reliability: verified
validation: source-reviewed
status: active
---

# SetModHUDFocus 为模组 HUD 控件申请玩法输入焦点

## 快速判断

- 自定义 HUD 面板需要暂时阻止常规角色移动或世界点击时，在面板接管输入时调用 `SetModHUDFocus(id, true)`，在关闭时用同一个 `id` 释放。登记经由当前进程的 `ThePlayer.HUD`，影响 `PlayerHud:HasInputFocus()`。玩家控制器和原版手柄投票提示都会读取这项判定。[公开入口](../../../../raw/current/scripts/modutil.lua#L919-L926) [HUD 判断](../../../../raw/current/scripts/screens/playerhud.lua#L1094-L1112) [控制器判断](../../../../raw/current/scripts/components/playercontroller.lua#L494-L505) [投票提示刷新](../../../../raw/current/scripts/widgets/votedialog.lua#L219-L236)
- 控件收键仍走前端的 Widget 焦点链。模组登记只改 HUD 的表，控件需先挂进 UI 层级，再通过自身的焦点和输入回调接收操作。[HUD 登记](../../../../raw/current/scripts/screens/playerhud.lua#L1114-L1132) [前端分发](../../../../raw/current/scripts/frontend.lua#L420-L456) [Widget 分发](../../../../raw/current/scripts/widgets/widget.lua#L124-L138)

## 关键接口

| 接口或条件 | 效果与依据 |
|---|---|
| `SetModHUDFocus(focusid, hasfocus)` | 在模组环境中调用，无返回值。`env.modname` 由加载器设置，API 把它和两个实参转给当前 HUD。使用稳定的非空字符串作 `focusid`，并显式传 `true` 或 `false`。实现按 Lua 真值判断第二个实参。缺少 `ThePlayer` 或 `ThePlayer.HUD` 时打印 `WARNING: SetModHUDFocus called when there is no active player HUD`，这次登记不会排队。[模组环境](../../../../raw/current/scripts/mods.lua#L263-L292) [注入](../../../../raw/current/scripts/mods.lua#L317-L319) [公开入口](../../../../raw/current/scripts/modutil.lua#L919-L926) |
| 同一 HUD 上的键与释放 | HUD 以 `modname`、`focusid` 两级索引保存 `true`。同模组同键重复申请幂等，一次释放即移除该键，未知键重复释放无副作用。不同模组可使用相同字符串，同一模组内会并存的控件需用不同键。清掉模组最后一项才移除该模组的子表，清掉最后一个模组才把 `hud.modfocus` 置空。[登记与清理](../../../../raw/current/scripts/screens/playerhud.lua#L1114-L1132) |

## 关键流程

1. `PlayerHud:HasInputFocus()` 将模组登记与原版条件合并。栈顶为其他界面、正在处理文字输入、控制器物品栏打开，或合成／法轮／指令轮盘／升级模块界面满足手柄条件时，也能使它为真。因此释放最后一个模组键后，原版 UI 仍可能占用 HUD 输入焦点。[HUD 判断](../../../../raw/current/scripts/screens/playerhud.lua#L1094-L1112)
2. `PlayerController:IsEnabled()` 先检查 `classified` 和 `iscontrollerenabled`。这两个条件满足且 HUD 有焦点时，第一返回值是 `false`，第二返回值由合成界面已打开且没有文字处理控件、法轮打开、升级模块界面拥有输入焦点，或明确允许玩法的指令轮盘已打开决定。模组登记本身不参与第二返回值的计算。[控制器判断](../../../../raw/current/scripts/components/playercontroller.lua#L494-L505)
3. `OnControl()` 在两个返回值都为假时提前结束。若第二值放行，仍可能处理动作键、攻击键和角色指令轮盘键，世界左右键分支则仍要求第一值为真。`OnUpdate()` 在没有放行时清理正在直接行走或拖拽行走的状态，并跳过后续常规行走；第二值为真时可到达后续行走判断。地图控件另有 `IsMapControlsEnabled()` 条件，本身不读取 HUD 输入焦点。[控制输入](../../../../raw/current/scripts/components/playercontroller.lua#L604-L613) [放行及世界点击](../../../../raw/current/scripts/components/playercontroller.lua#L632-L657) [行走清理](../../../../raw/current/scripts/components/playercontroller.lua#L2705-L2719) [后续行走](../../../../raw/current/scripts/components/playercontroller.lua#L3037-L3077) [地图门禁](../../../../raw/current/scripts/components/playercontroller.lua#L507-L512)
4. `TheInput.mouse_enabled` 为假时，`Input:OnControl()` 跳过 `CONTROL_PRIMARY` 与 `CONTROL_SECONDARY`，这两种事件既不交给前端，也不发布给一般控制事件订阅者。通过这层门禁的事件先交给前端，前端按自身门禁交给栈顶界面，并把鼠标主键映射为 `CONTROL_ACCEPT`。前端未消费的事件才继续发布给订阅者，其中包括本地玩家控制器。[输入分发](../../../../raw/current/scripts/input.lua#L163-L170) [前端分发](../../../../raw/current/scripts/frontend.lua#L420-L456) [本地控制器订阅](../../../../raw/current/scripts/components/playercontroller.lua#L316-L324)

## 典型接入

### 用一个 HUD 按钮切换玩法输入门禁

把以下两份文件放进本地测试模组根目录，在实际操作的客户端启用后，用键鼠进入世界。示例复用原版 `TextButton` 的字体和贴图。`modmain.lua` 在常规游戏加载时登记构造回调，等新 HUD 有 `root` 后挂载按钮，等实际点击时才申请焦点。此时 HUD 应已由 `SetMainCharacter()` 绑定到本地玩家，回调也检查该绑定。[客户端模组分类](../../../../raw/current/scripts/modindex.lua#L144-L161) [常规加载](../../../../raw/current/scripts/mods.lua#L539-L545) [构造回调](../../../../raw/current/scripts/modutil.lua#L153-L165) [HUD 构造](../../../../raw/current/scripts/screens/playerhud.lua#L68-L76) [构造及绑定顺序](../../../../raw/current/scripts/prefabs/player_common.lua#L740-L751) [回填 HUD](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936) [按钮资源](../../../../raw/current/scripts/widgets/textbutton.lua#L5-L14)

`modinfo.lua`
```lua
name = "HUD Focus Demo"
description = "Toggles ordinary world controls from a local HUD button."
author = "Example"
version = "1.0.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
client_only_mod = true
```

`modmain.lua`
```lua
local TextButton = require("widgets/textbutton")
local focus_id = "world_input_demo"

AddClassPostConstruct("screens/playerhud", function(hud)
    local button = hud.root:AddChild(TextButton("Mod HUD Focus Demo"))
    button:SetHAnchor(GLOBAL.ANCHOR_MIDDLE)
    button:SetVAnchor(GLOBAL.ANCHOR_MIDDLE)
    button:SetPosition(0, 150, 0)
    button:SetControl(GLOBAL.CONTROL_PRIMARY)
    button:SetText("Block world input")

    local blocking = false
    local function set_blocking(value)
        local player = GLOBAL.ThePlayer
        if player ~= nil and player.HUD == hud then
            SetModHUDFocus(focus_id, value)
        elseif value then
            return
        end
        blocking = value
        button:SetText(blocking and "Release world input" or "Block world input")
    end
    local function release()
        if blocking then
            set_blocking(false)
        end
    end
    button:SetOnClick(function()
        if button:IsVisible() then
            set_blocking(not blocking)
        end
    end)

    local on_hide = button.OnHide
    button.OnHide = function(self, ...)
        release()
        return on_hide(self, ...)
    end
    local kill = button.Kill
    button.Kill = function(self, ...)
        release()
        return kill(self, ...)
    end
    local hide_hud = hud.Hide
    hud.Hide = function(self, ...)
        release()
        return hide_hud(self, ...)
    end
end)
```

- 用鼠标悬停建立按钮焦点，左键按下再松开触发回调。先确认未暂停、没有其他界面占用输入时角色能正常用移动键行走。点击 `Block world input`，把鼠标移到按钮以外再按移动键，角色应无法常规行走。此时仍应能点击 `Release world input` 并恢复移动。若看不见按钮，先确认本地启用模组且已新建 HUD，再检查按钮的界面坐标。若按钮可见但左键无响应，先确认 HUD 在栈顶且鼠标启用。原版 HUD 获得 UI 焦点时若检测到手柄，会禁用鼠标。若释放后仍走不了，先关其他界面并核对是否还有其他焦点登记。[鼠标焦点](../../../../raw/current/scripts/frontend.lua#L931-L945) [左键回调](../../../../raw/current/scripts/widgets/button.lua#L47-L92) [HUD 获得 UI 焦点](../../../../raw/current/scripts/screens/playerhud.lua#L290-L293) [鼠标开关](../../../../raw/current/scripts/input.lua#L69-L71) [HUD 判定](../../../../raw/current/scripts/screens/playerhud.lua#L1094-L1112) [行走门禁](../../../../raw/current/scripts/components/playercontroller.lua#L3037-L3077)
- 隐藏对照可分两次操作。把鼠标移到按钮上并按住左键，分别在测试逻辑中调用 `button:Hide()` 或 `hud:Hide()`，再在隐藏期间松开。预期隐藏时先释放已有登记，松开即使触发点击回调，也不会再次申请。恢复显示后，按钮应显示 `Block world input`，重新完整点击可再次申请。[按钮可见性](../../../../raw/current/scripts/widgets/widget.lua#L101-L103) [松开行为](../../../../raw/current/scripts/widgets/button.lua#L81-L87) [HUD 显隐](../../../../raw/current/scripts/screens/playerhud.lua#L350-L364)

## 常见陷阱与限制

- 在原版投票弹窗刷新时，HUD 有输入焦点会让 `VoteDialog:RefreshController()` 隐藏手柄投票提示，并把显示延迟重设为 `2.5 * FRAMES`。HUD 存在且失去输入焦点后，`OnUpdate()` 才扣减延迟。提示恢复还取决于手柄模式、是否可投票等显示条件。如果提示持续缺失，先核对模组的焦点键是否已释放，再检查原版 HUD 焦点条件。[投票弹窗挂载示例](../../../../raw/current/scripts/widgets/controls.lua#L223-L224) [提示刷新](../../../../raw/current/scripts/widgets/votedialog.lua#L219-L236) [延迟扣减](../../../../raw/current/scripts/widgets/votedialog.lua#L121-L127)
- 当前 HUD 在 `Controls.worldresettimer` 字段挂载 `PlayerDeathNotification`，原来的 `WorldResetTimer` 构造已注释。若模组显式挂载保留的 `WorldResetTimer` 类，其 `RefreshButtons()` 会在 HUD 有输入焦点时禁用已创建的重置按钮，或隐藏手柄布局下的重置操作提示。[当前 HUD 挂载](../../../../raw/current/scripts/widgets/controls.lua#L123-L130) [旧控件布局与提示](../../../../raw/current/scripts/widgets/worldresettimer.lua#L57-L86) [旧控件刷新](../../../../raw/current/scripts/widgets/worldresettimer.lua#L100-L120)
- 隐藏或卸下自定义控件时先释放自己的键。`Widget:Hide()` 只调用该 Widget 的 `OnHide()`，原版同步 HUD 可见性时可调用 `hud:Hide()`，它直接隐藏 `root`，所以示例也包装了 `hud.Hide`。`RemoveChild()` 只脱离层级，若用它移除，应在调用前释放。示例的 `Kill` 包装也会在 HUD 销毁时由递归销毁路径调用。[隐藏与移除](../../../../raw/current/scripts/widgets/widget.lua#L282-L334) [HUD 可见性同步](../../../../raw/current/scripts/prefabs/player_classified.lua#L834-L840) [HUD 隐藏](../../../../raw/current/scripts/screens/playerhud.lua#L350-L364) [HUD 销毁](../../../../raw/current/scripts/screens/playerhud.lua#L248-L258) [屏幕销毁](../../../../raw/current/scripts/widgets/screen.lua#L20-L22)
- 隐藏后的 Widget 可能仍有焦点。`PlayerHud:OnControl()` 先向子树分发，再判断 HUD 是否隐藏，按钮匹配控制键时也没有检查可见性。示例在切换前调用 `button:IsVisible()`，同时检查按钮和各级父节点的显示状态，防止保留焦点的按钮在隐藏期间重新申请登记。[HUD 分发顺序](../../../../raw/current/scripts/screens/playerhud.lua#L1433-L1441) [Widget 分发](../../../../raw/current/scripts/widgets/widget.lua#L124-L131) [隐藏](../../../../raw/current/scripts/widgets/widget.lua#L311-L316) [按钮分支](../../../../raw/current/scripts/widgets/button.lua#L56-L91) [递归可见性](../../../../raw/current/scripts/widgets/widget.lua#L101-L103)
- 开始构造与 `ThePlayer.HUD` 绑定有时差。退出时 `DeactivateHUD` 从屏幕栈销毁旧 HUD 后才清空 `inst.HUD`；原版无缝换角色路径也先注销旧 HUD，再更换 `ThePlayer` 并建新 HUD。登记跟随各自 HUD 实例，延迟回调应核对原 HUD 仍是当前 HUD，避免用旧控件的回调改到新 HUD。实际生成世界的环境在注入本接口前就返回，前端部分加载也不执行本例的 `modmain.lua`。[生命周期](../../../../raw/current/scripts/prefabs/player_common.lua#L740-L760) [旧 HUD 注销](../../../../raw/current/scripts/prefabs/player_common.lua#L781-L786) [无缝换角色](../../../../raw/current/scripts/prefabs/player_common.lua#L791-L814) [销毁顺序](../../../../raw/current/scripts/frontend.lua#L1105-L1118) [生成环境](../../../../raw/current/scripts/modutil.lua#L431-L438) [前端加载](../../../../raw/current/scripts/mods.lua#L374-L406)

## 验证记录

- 源码审阅覆盖 Steam build `26797476` 的公开入口、键和清理、玩法输入门禁与放行分支、独立 UI 分发及鼠标主次键门禁、原版投票提示及重置控件的实际挂载，以及示例的安装、可见时点击切换、隐藏时释放与阻止重新申请、销毁清理。游戏未运行，示例的可见与隐藏对照均为源码推得的预期。未覆盖手柄导航和其他模组同时改写控件的结果。

构造回调见 [[reference/api/ui/add-class-post-construct|AddClassPostConstruct]]，玩法输入主链路见 [[reference/components/playercontroller|playercontroller]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/ui/index|界面 API]]。
