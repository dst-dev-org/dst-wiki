---
title: 自定义 HUD 与可拖拽的交互控件
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 在本地玩家的 Controls 下挂一次计数面板，按父节点缩放换算拖拽位移，在松手、隐藏或销毁时释放玩法输入焦点。
aliases: [自定义 HUD, 可交互 Widget, 拖拽面板, HUD 缩放, 按钮点击穿透, AddClassPostConstruct, ImageButton]
tags: [cookbook, modding, ui, post-init, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modindex.lua
  - modutil.lua
  - main.lua
  - constants.lua
  - fonts.lua
  - prefabs/player_common.lua
  - screens/playerhud.lua
  - widgets/controls.lua
  - widgets/widget.lua
  - widgets/screen.lua
  - widgets/imagebutton.lua
  - widgets/button.lua
  - widgets/text.lua
  - widgets/scrollablelist.lua
  - input.lua
  - frontend.lua
  - components/playercontroller.lua
reliability: verified
validation: source-reviewed
status: active
---

# 自定义 HUD 与可拖拽的交互控件

## 适用条件

给使用键鼠的本地玩家放一个随 HUD 缩放的计数器。点「+1」只改本机文字，按住「Move」拖动整个面板。换一套 Controls 就从零开始。适合练习常驻 Widget，有独立开关和返回操作的界面再考虑下方的 Screen。

在实际操作的客户端启用。联机房主也有本地 HUD，不能用主模拟标记排除房主。用 [专服判断](../../raw/current/scripts/mods.lua#L438-L439) 跳过无界面的进程。[本地玩家初值为空](../../raw/current/scripts/main.lua#L332-L333)，等到交互时才读取。计数和坐标都不上传，不作玩法判定，也不写存档。

## 最小 demo

新建客户端模组，根目录只需下列两个文件。已有模组保留自己的元数据和入口，合入登记代码即可。把 `my_mod_` 换成自己的唯一前缀，按需调初始位置、按钮文案和字号。按钮复用 [ImageButton 默认图集](../../raw/current/scripts/widgets/imagebutton.lua#L43-L58) 和 [原版字体](../../raw/current/scripts/fonts.lua#L7)，无需另带图片或字体。

### modinfo.lua

```lua
name = "my_mod_counter"
description = "Local HUD counter with a drag handle"
author = "Your Name"
version = "1.0.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
client_only_mod = true
```

[API 版本](../../raw/current/scripts/mods.lua#L6) · [信息字段检查](../../raw/current/scripts/modindex.lua#L619-L647) · [客户端分类](../../raw/current/scripts/modindex.lua#L144-L161)。客户端独用与强制全员安装互斥，见 [组合检查](../../raw/current/scripts/modindex.lua#L684-L685)。

### modmain.lua

放在运行时入口顶层。`AddClassPostConstruct` 当场加载模块并包装构造器，原构造结束后才执行附加函数。目标路径就是 HUD 实际 [导入的模块](../../raw/current/scripts/screens/playerhud.lua#L4)，它 [返回 Controls 类](../../raw/current/scripts/widgets/controls.lua#L1210)。[运行时加载](../../raw/current/scripts/mods.lua#L539-L545) · [环境字段](../../raw/current/scripts/mods.lua#L267-L298) · [注入接口](../../raw/current/scripts/mods.lua#L317) · [Hook 名称](../../raw/current/scripts/modutil.lua#L351-L353) · [构造包装](../../raw/current/scripts/modutil.lua#L153-L164)。

```lua
if GLOBAL.TheNet:IsDedicated() or GLOBAL.rawget(env, "my_mod_hooked") then
    return
end

local Widget = require("widgets/widget")
local ImageButton = require("widgets/imagebutton")
local Text = require("widgets/text")

local function Attach(controls, owner)
    if controls.my_mod_panel ~= nil then
        return
    end

    local hud = owner.HUD
    local root = controls.top_root
    local panel = root:AddChild(Widget("my_mod_panel"))
    controls.my_mod_panel = panel
    panel:SetPosition(-240, -150, 0)

    local count = 0
    local label = panel:AddChild(Text(GLOBAL.NEWFONT, 34, "0"))
    label:SetPosition(0, 60, 0)
    label:SetClickable(false)

    local function MakeButton(text, y)
        local btn = panel:AddChild(ImageButton())
        btn:SetControl(GLOBAL.CONTROL_PRIMARY)
        btn:SetTextSize(28)
        btn:SetText(text)
        btn:SetPosition(0, y, 0)
        return btn
    end

    local add = MakeButton("+1", 0)
    local grip = MakeButton("Move", -80)
    grip.move_on_click = false

    local function IsCurrent()
        return owner == GLOBAL.ThePlayer and owner.HUD == hud
            and GLOBAL.TheFrontEnd:GetActiveScreen() == hud
            and panel:IsVisible() and panel:IsEnabled()
    end

    add:SetOnClick(function()
        if IsCurrent() then
            count = count + 1
            label:SetString(tostring(count))
        end
    end)

    local drag
    local focus_id = "my_mod_counter_drag"
    local function StopDrag()
        if drag == nil then
            return
        end
        drag = nil
        panel:StopUpdating()
        hud:SetModFocus(modname, focus_id, false)
        if grip.down then
            grip:ClearFocus()
        end
    end

    grip:SetOnDown(function()
        if drag == nil and IsCurrent() and not hud:HasInputFocus() then
            drag = { mouse = GLOBAL.TheInput:GetScreenPosition(),
                     pos = panel:GetPosition(), scale = root:GetWorldScale() }
            SetModHUDFocus(focus_id, true)
            panel:StartUpdating()
        end
    end)
    grip:SetOnClick(StopDrag)

    function panel:OnUpdate(dt)
        if drag == nil then
            return
        end
        if not IsCurrent() or not GLOBAL.TheInput:IsMouseDown(GLOBAL.MOUSEBUTTON_LEFT) then
            StopDrag()
            return
        end
        local s = root:GetWorldScale()
        if s.x <= 0 or s.y <= 0 or s.x ~= drag.scale.x or s.y ~= drag.scale.y then
            StopDrag()
            return
        end
        local now = GLOBAL.TheInput:GetScreenPosition()
        self:SetPosition(drag.pos.x + (now.x - drag.mouse.x) / s.x,
                         drag.pos.y + (now.y - drag.mouse.y) / s.y, 0)
    end

    panel.OnHide = StopDrag
    panel.OnDisable = StopDrag
    local kill = panel.Kill
    function panel:Kill()
        StopDrag()
        if controls.my_mod_panel == self then
            controls.my_mod_panel = nil
        end
        return kill(self)
    end
end

AddClassPostConstruct("widgets/controls", Attach)
env.my_mod_hooked = true
```

### 接入时序与拖拽换算

1. 玩家激活时先压入 HUD，再调用 `SetMainCharacter`。该函数先回填 `owner.HUD`，再构造 `Controls(owner)` 并把结果交给 `self.root:AddChild`。所以回调可取 `owner.HUD` 与传入的 `controls`，别在此时经 `hud.controls` 找新对象。环境标记防重复包装，实例字段防同一宿主重复加子树。[激活](../../raw/current/scripts/prefabs/player_common.lua#L740-L751) · [绑定顺序](../../raw/current/scripts/screens/playerhud.lua#L928-L936) · [构造参数](../../raw/current/scripts/widgets/controls.lua#L55-L57) · [挂子节点](../../raw/current/scripts/widgets/widget.lua#L300-L308)。
2. `top_root` 的外层是顶端居中的比例缩放节点，内层叠加 HUD 缩放。上例向左、向下偏移，按钮和文字都用面板局部坐标。[建根](../../raw/current/scripts/widgets/controls.lua#L503-L510) · [内层与缩放](../../raw/current/scripts/widgets/controls.lua#L554-L572) · [构造期设置](../../raw/current/scripts/widgets/controls.lua#L417) · [分辨率变化时刷新](../../raw/current/scripts/widgets/controls.lua#L616-L620)。
3. `GetScreenPosition()` 读屏幕位置，`GetPosition()` 读局部位置。父链无旋转、拖动中锚点固定时，屏幕位移逐轴除以**面板父节点**世界缩放，再加按下时面板原位置。比如横向缩放为 1.5，右移 90 个屏幕单位就把局部 x 加 60。保留了抓取点偏移。若检测到缩放改变，松开后重新拖。另见 [读鼠标](../../raw/current/scripts/input.lua#L246-L248)、[局部位置与世界缩放](../../raw/current/scripts/widgets/widget.lua#L340-L349)、[写位置](../../raw/current/scripts/widgets/widget.lua#L362-L369) 和 [原版滚动条换算](../../raw/current/scripts/widgets/scrollablelist.lua#L448-L467)。
4. 只在拖动期间更新面板。移出手柄时 [按钮失焦会重置按下态](../../raw/current/scripts/widgets/button.lua#L133-L140)，松手未必再触发点击。面板仍按 [鼠标左键状态](../../raw/current/scripts/input.lua#L293-L294) 收尾，不依赖手柄保持焦点。前端按节点的 `enabled` 更新，故直接禁用面板时立即停，祖先隐藏或禁用则由下一次更新检查。[可见性](../../raw/current/scripts/widgets/widget.lua#L101-L102) · [启用链](../../raw/current/scripts/widgets/widget.lua#L233-L240) · [前端更新](../../raw/current/scripts/frontend.lua#L889-L897) · [停更与注册](../../raw/current/scripts/widgets/widget.lua#L485-L490)。

## 按需求扩展

### 按钮已响应，为什么还要申请焦点

- **消费这次操作**。前端按悬停目标建立控件焦点，主键进入栈顶时映射成确认。按钮的 `SetControl(GLOBAL.CONTROL_PRIMARY)` 同时要求该输入来自主键。可用且有焦点的 ImageButton 匹配后处理按下／释放并返回真，前端消费后普通控制事件不再发布。裸鼠标事件有独立分发路径，不能靠一个全局鼠标监听的返回值代替。[悬停](../../raw/current/scripts/frontend.lua#L931-L943) · [焦点传递](../../raw/current/scripts/widgets/widget.lua#L632-L655) · [控件分发](../../raw/current/scripts/widgets/widget.lua#L124-L131) · [映射](../../raw/current/scripts/frontend.lua#L431-L456) · [主键限制](../../raw/current/scripts/widgets/button.lua#L47-L53) · [按下和点击](../../raw/current/scripts/widgets/imagebutton.lua#L174-L221) · [两条输入路径](../../raw/current/scripts/input.lua#L163-L182)。
- **拖动期间限制角色操作**。`SetModHUDFocus` 总是查调用当时的本地 HUD。获得后 `HasInputFocus()` 已为真，别在每帧拿它作为继续拖动的条件。释放时对先前保存的 HUD 按同一模组名和 ID 调 `SetModFocus`，避免切换玩家后误清新 HUD。这个登记影响玩家控制器的门禁，不能保证屏蔽一切按键。详见 [[reference/api/ui/set-mod-hud-focus#关键流程|玩法输入的放行分支]]。[登记包装](../../raw/current/scripts/modutil.lua#L919-L925) · [焦点表](../../raw/current/scripts/screens/playerhud.lua#L1094-L1131) · [控制器判定](../../raw/current/scripts/components/playercontroller.lua#L494-L504) · [消费两个返回值](../../raw/current/scripts/components/playercontroller.lua#L604-L613)。

### 改为点击打开独立 Screen

在同一 `modmain.lua` 的 `Attach` 内，用下段替换整个 `add:SetOnClick(...)` 登记。按钮换成「Open」，点击时创建一张带关闭按钮的独立屏。它不再增加计数，可一并删去原计数和文字。只在栈顶响应关闭，取消键按下时消费、松开时退栈。

```lua
local Screen = require("widgets/screen")
add:SetText("Open")
add:SetOnClick(function()
    if not IsCurrent() or hud:HasInputFocus() then
        return
    end
    local front = GLOBAL.TheFrontEnd
    local screen = Screen("my_mod_popup")
    local box = screen:AddChild(Widget("my_mod_box"))
    box:SetScaleMode(GLOBAL.SCALEMODE_PROPORTIONAL)
    box:SetHAnchor(GLOBAL.ANCHOR_MIDDLE)
    box:SetVAnchor(GLOBAL.ANCHOR_MIDDLE)
    local close = box:AddChild(ImageButton())
    close:SetText("Close")
    screen.default_focus = close
    local function Close()
        if front:GetActiveScreen() == screen then
            front:PopScreen(screen)
        end
    end
    close:SetOnClick(Close)
    function screen:OnControl(control, down)
        if Screen.OnControl(self, control, down) then
            return true
        end
        if control == GLOBAL.CONTROL_CANCEL then
            if not down then Close() end
            return true
        end
        return false
    end
    front:PushScreen(screen)
end)
```

Screen 继承 Widget，当前端把新屏压栈，原屏转为非活动状态。新屏在 HUD 之上时已满足 HUD 的输入焦点条件，不再为弹窗多占一个拖拽 ID。`PopScreen(screen)` 找到目标后调用 `OnDestroy`，默认走 `Kill`。屏幕属于前端栈，单独移除 HUD 面板不会顺带关闭它。若要求联动关闭，保留该屏实例并由拥有者显式退栈。[构造与销毁](../../raw/current/scripts/widgets/screen.lua#L4-L21) · [默认焦点](../../raw/current/scripts/widgets/screen.lua#L32-L42) · [压栈](../../raw/current/scripts/frontend.lua#L973-L1002) · [指定实例退栈](../../raw/current/scripts/frontend.lua#L1099-L1117) · [[reference/mechanisms/ui/dialogs-and-subscreens#hud-弹窗的压屏与消息|原版 HUD 弹窗]]。

## 边界与验证

- 要暂时藏起本面板，调 `panel:Hide()`，保留计数。永久移除调 `panel:Kill()`，保留原销毁链，下一套 Controls 仍会安装。仅从父节点移除不会执行同样的清理。示例不注册全局移动监听。撤掉整个构造包装时停用模组并重新加载，不在运行中覆写别人的构造器。[隐藏](../../raw/current/scripts/widgets/widget.lua#L311-L315) · [禁用](../../raw/current/scripts/widgets/widget.lua#L271-L274) · [移除与递归销毁](../../raw/current/scripts/widgets/widget.lua#L282-L297) · [Kill](../../raw/current/scripts/widgets/widget.lua#L325-L334) · [HUD 销毁](../../raw/current/scripts/screens/playerhud.lua#L248-L257)。
- 建议在两档 HUD 大小下分别点按、慢拖和快速移出松手，观察计数、抓取偏移及能否恢复行走。拖动时打开别的屏、隐藏面板、重进世界，检查没有遗留焦点或重复按钮。独立屏另测按钮与取消键两条退出路径。
- 按 Steam build `26797476` 静态核对加载、控件构造、输入和清理链，包括 [文字刷新](../../raw/current/scripts/widgets/text.lua#L114-L116)、[按钮文字](../../raw/current/scripts/widgets/button.lua#L335-L349)、[点击与按下绑定](../../raw/current/scripts/widgets/button.lua#L243-L261)、[清除控件焦点](../../raw/current/scripts/widgets/widget.lua#L615-L628) 及 [左键常量](../../raw/current/scripts/constants.lua#L396)。未运行游戏，未实测引擎缩放、命中区或切屏时序。未处理拖出屏幕后的限位、分屏及手柄导航。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
