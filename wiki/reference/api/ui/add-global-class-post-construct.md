---
title: AddGlobalClassPostConstruct 修改全局类的新实例
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 加载模块后优先按游戏全局表中的精确键取值，只有读到 `nil` 才回退到模块返回值，在所选类的原构造结束后修改新实例。
aliases: [AddGlobalClassPostConstruct, 修改全局界面类, 全局类构造 Hook, 修改暂停界面遮罩, 全局类 Hook 没触发]
tags: [global, modding, ui, post-init]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, class.lua, main.lua, worldgen_main.lua, frontend.lua, mainfunctions.lua, modindex.lua, widgets/image.lua, widgets/imagebutton.lua, widgets/widget.lua, screens/playerhud.lua, screens/redux/pausescreen.lua, screens/redux/optionsscreen.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddGlobalClassPostConstruct 修改全局类的新实例

## 快速判断

- 先加载指定模块，再按精确键名读取游戏全局表。只有读到 `nil` 才回退到模块返回值。若读到 `false` 等非表值，登记会报错。要直接取模块返回的类表，可用 [[reference/api/ui/add-class-post-construct|AddClassPostConstruct]]。[两种入口如何选类](../../../../raw/current/scripts/modutil.lua#L161-L176)
- 登记立即加载模块并改写所选类表的 `_ctor`。同一进程中，后续走这个构造字段的调用都会经过包装，即使消费者早已用局部变量保存了同一个类表。用实例或构造实参限定所需修改。[包装](../../../../raw/current/scripts/modutil.lua#L153-L175) [类表如何调用构造器](../../../../raw/current/scripts/class.lua#L181-L197)
- 在目标进程构造目标实例之前登记。包装器挂在类表上，已有实例不会补跑回调，调用方随后仍可配置子控件或覆盖回调写入的值。[构造字段的读取时机](../../../../raw/current/scripts/class.lua#L181-L197) [按钮构造随后配置图片](../../../../raw/current/scripts/widgets/imagebutton.lua#L4-L10)

## 关键接口

| 接口或条件 | 行为与证据 |
|---|---|
| `AddGlobalClassPostConstruct(package, classname, postfn)` | 直接调用模组环境注入的函数。`package` 是传给 `require` 的模块名，`classname` 是游戏全局表里的精确键名。`modutil` 取自己的 `_G`，即模组可经 `GLOBAL` 访问的游戏全局表。登记成功无返回值。[创建模组环境](../../../../raw/current/scripts/mods.lua#L258-L292) [注入调用](../../../../raw/current/scripts/mods.lua#L317-L319) [公开包装](../../../../raw/current/scripts/modutil.lua#L346-L349) |
| 目标选择 | 先执行 `require(package)`，随后 `rawget(_G, classname)`。该读取只看全局表自身的键，绕过元表。只有读到 `nil` 才再调用 `require(package)` 并使用它的返回值。第一次加载报错会中断登记。[选择顺序](../../../../raw/current/scripts/modutil.lua#L167-L175) |
| 断言与实际调用 | 所选值必须是 `table`。若全局值是 `false`、字符串等非表值，即使模块返回合法类也会断言失败。若全局值是表，就包装该表，即使它与模块返回的类不同。回调要实际触发，消费者须构造所选类或调用其包装后的 `_ctor`，且原 `_ctor` 与 `postfn` 都须可调用。[断言及原构造调用](../../../../raw/current/scripts/modutil.lua#L153-L175) [类调用](../../../../raw/current/scripts/class.lua#L181-L197) |
| `postfn(self, ...)` | 原构造正常返回后，回调收到同一实例和原构造实参。包装丢弃原构造和回调的返回值，随后类调用返回实例。两种入口共用包装器，重复登记与派生类的影响见 [[reference/api/ui/add-class-post-construct#关键接口|构造顺序及继承]]。[共同包装器](../../../../raw/current/scripts/modutil.lua#L153-L175) [实例返回](../../../../raw/current/scripts/class.lua#L181-L197) |

### 登记阶段与实际构造

- 常规游戏启动加载启用的模组，并在非 worldgen 路径执行 `modmain.lua`。本页示例登记在有本地 HUD 的客户端。前端部分加载只尝试 `modservercreationmain.lua` 和 `modworldgenmain.lua`，要修改该阶段构造的实例，须核对目标模块与消费者的实际执行顺序。[常规启动](../../../../raw/current/scripts/main.lua#L389-L399) [加载模组入口](../../../../raw/current/scripts/mods.lua#L539-L545) [前端部分加载](../../../../raw/current/scripts/mods.lua#L374-L406)
- 接口在 `isworldgen` 提前返回前注入，且本接口登记段不以 `isfrontend` 为条件。实际生成世界会调用 `LoadMods(true)` 并跳过 `modmain.lua`。登记会立即加载指定模块，因此把界面示例放在 `modmain.lua`，目标能否在其他阶段加载要按模块依赖单独核对。[注入函数与前端条件](../../../../raw/current/scripts/modutil.lua#L178-L193) [接口登记](../../../../raw/current/scripts/modutil.lua#L346-L349) [提前返回](../../../../raw/current/scripts/modutil.lua#L430-L438) [生成入口](../../../../raw/current/scripts/worldgen_main.lua#L144-L148) [加载分支](../../../../raw/current/scripts/mods.lua#L539-L545)
- `frontend.lua` 声明全局类 `FrontEnd`，`Start()` 构造它并存入 `TheFrontEnd`。即使登记成功，若 `TheFrontEnd` 已经创建，该对象就不会重新执行构造。要判断前端管理器的效果，先核对登记是否早于 `Start()` 里的构造；打开另一个窗口时调用的是已有管理器的 `PushScreen`。[类声明](../../../../raw/current/scripts/frontend.lua#L43-L46) [前端管理器创建](../../../../raw/current/scripts/mainfunctions.lua#L1440-L1448) [使用已有前端管理器](../../../../raw/current/scripts/screens/playerhud.lua#L1501-L1505)

## 典型接入

### 给本地游戏内暂停界面加一层淡黑遮罩

把以下两份文件放入本地测试模组根目录，在要观察效果的客户端启用模组，进入世界。`client_only_mod = true` 将模组归入客户端模组。示例使用暂停界面已有的 `images/global.xml` 与 `square.tex`，无需另加资源。[客户端模组分类](../../../../raw/current/scripts/modindex.lua#L144-L161) [模组装载](../../../../raw/current/scripts/mods.lua#L550-L571) [原版遮罩资源](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L29-L38)

`modinfo.lua`

```lua
name = "Pause Overlay Hook Demo"
description = "Adds a faint dark overlay behind the local pause menu."
author = "Example"
version = "1.0.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
client_only_mod = true
all_clients_require_mod = false
```

`modmain.lua`

```lua
local PauseScreen = GLOBAL.require("screens/redux/pausescreen")

AddGlobalClassPostConstruct("widgets/image", "Image", function(image, atlas, tex)
    if atlas == nil and tex == nil then
        local set_tint = image.SetTint
        function image:SetTint(r, g, b, a)
            local button = self:GetParent()
            local screen = button and button:GetParent()
            if a == 0 and PauseScreen.is_instance(screen)
                and screen.black == button and button.image == self then
                a = 0.25
            end
            return set_tint(self, r, g, b, a)
        end
    end
end)
```

1. `widgets/image` 把 `Image` 写进全局表并返回同一个类表。`ImageButton` 将返回值保存在局部变量，构造时调用 `Image()`，然后才挂载图片和设置贴图。示例限定无贴图参数的实例，在图片构造回调中只安装实例方法，等后续调用 `SetTint` 时再查父节点。[全局类声明](../../../../raw/current/scripts/widgets/image.lua#L3-L15) [模块返回](../../../../raw/current/scripts/widgets/image.lua#L233) [按钮消费图片类](../../../../raw/current/scripts/widgets/imagebutton.lua#L1-L10) [挂载后设置父节点](../../../../raw/current/scripts/widgets/widget.lua#L300-L309)
2. 本地 HUD 读取 `screens/redux/pausescreen` 返回的类，打开暂停菜单时先构造再入栈。暂停界面创建 `self.black`，随后把其中铺满屏幕的图片设为透明黑色。此时父子关系及 `screen.black` 已存在，实例方法才把 `a` 从 `0` 改为 `0.25` 并交给原 `SetTint`，原点击回调仍负责关闭暂停界面。[HUD 导入](../../../../raw/current/scripts/screens/playerhud.lua#L41) [构造并入栈](../../../../raw/current/scripts/screens/playerhud.lua#L1468-L1505) [返回暂停界面类](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L277) [全屏图片和点击回调](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L29-L38) [父节点读取](../../../../raw/current/scripts/widgets/widget.lua#L243-L245) [实例检查](../../../../raw/current/scripts/class.lua#L197-L202) [底层染色](../../../../raw/current/scripts/widgets/image.lua#L142-L145)
3. 用键鼠打开暂停菜单，预期菜单后方的游戏画面略暗，点击菜单外仍会关闭。进入选项、调整设置并确认应用，再返回同一个暂停界面，预期遮罩仍在。`Apply()` 重建的是菜单与其背景，`self.black` 属于原暂停实例的构造部分。关闭后重开会新建遮罩。若原透明效果始终没变化，先确认本地进程实际执行了 `modmain.lua`，再检查 `Image` 全局与按钮引用是否仍是同一个类表。禁用测试模组并重启游戏后，原背景应恢复透明。[设置确认与保存](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L690-L701) [保存应用](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L790-L792) [重建原暂停实例的菜单](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L923-L924) [重建对象](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L59-L71) [新菜单与背景](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L135-L148) [暂停关闭](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L196-L202)

## 常见陷阱与限制

- **局部类也可能被回退选中。** `widgets/imagebutton` 声明的是 `local ImageButton`，模块返回该类，暂停界面也用模块返回值构造按钮。登记 `AddGlobalClassPostConstruct("widgets/imagebutton", "ImageButton", postfn)` 时，若实际游戏全局表中的 `ImageButton` 键缺失，就会包装该返回类。其他脚本写入同名键后，应重新核对选类结果。只需取返回类时可用 `AddClassPostConstruct`。[局部声明](../../../../raw/current/scripts/widgets/imagebutton.lua#L1-L7) [模块返回](../../../../raw/current/scripts/widgets/imagebutton.lua#L359) [暂停界面导入](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L1-L4) [实际构造](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L29-L38) [回退条件](../../../../raw/current/scripts/modutil.lua#L161-L175)
- **构造回调的修改可被后续重建覆盖。** 同一个暂停界面应用选项时保留 `self.black`，却重新生成菜单与按钮。若在暂停界面构造后改的是“选项”按钮的文字，原按钮随菜单销毁，新按钮会按原译名构造。用构造回调修改哪个对象，就要分别查该对象的创建与重建入口。[原暂停菜单项](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L96-L107) [[reference/api/ui/add-class-post-construct#典型接入|暂停菜单按钮的重建对照]]

## 验证记录

- 源码审阅覆盖 Steam build `26797476` 的全局名查找、模块回退、登记阶段与实际构造，以及本地暂停界面遮罩的构造、挂载、染色与菜单重建。
- 未覆盖其他界面的可见效果、前端各入口相对于具体界面的时序、热重载或多个模组同时改写同一类的结果。
- 游戏运行未执行。遮罩变化、点击关闭与菜单重建的对照为源码推得的预期。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/ui/index|界面 API]]。
