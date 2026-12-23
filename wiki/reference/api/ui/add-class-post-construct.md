---
title: AddClassPostConstruct 修改新建的界面实例
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在会新建目标界面的本地游戏进程包装原版类构造器，在原构造完成后修改每次构造的实例。
aliases: [AddClassPostConstruct, 修改已有界面类, 界面构造后修改实例, 修改暂停菜单选项按钮, 界面构造 Hook 没触发]
tags: [modding, ui, callback, post-init, server-client]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, class.lua, mods.lua, main.lua, mainfunctions.lua, worldgen_main.lua, modindex.lua, prefabs/player_common.lua, screens/playerhud.lua, screens/redux/pausescreen.lua, screens/redux/optionsscreen.lua, frontend.lua, widgets/redux/modstab.lua, widgets/menu.lua, widgets/button.lua, widgets/text.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddClassPostConstruct 修改新建的界面实例

## 快速判断

- 要在原版窗口创建完子控件后修改界面，使用 `AddClassPostConstruct`，目标写成游戏消费者 `require` 的同一个模块名。界面类和非界面类都要求模块返回类表，且消费者构造新实例时读取该表的 `_ctor`。[模块返回值与包装](../../../../raw/current/scripts/modutil.lua#L153-L165) [类调用](../../../../raw/current/scripts/class.lua#L181-L197) [实际界面入口](../../../../raw/current/scripts/screens/playerhud.lua#L41)
- 注册会立即替换当前 Lua 状态中这个类表的 `_ctor`。已持有同一类表的调用方，随后创建实例时也会读到新构造器。已创建的界面保留原状。[构造器包装](../../../../raw/current/scripts/modutil.lua#L153-L159) [类调用](../../../../raw/current/scripts/class.lua#L181-L197)
- 游戏内界面要在实际创建它的本地游戏进程登记。暂停菜单的示例走 `modmain.lua`，等本地玩家 HUD 打开窗口才有实例。改动限于登记所在的 Lua 状态，服务器上的登记不会带到连接它的客户端。[常规入口](../../../../raw/current/scripts/mods.lua#L539-L545) [本地 HUD](../../../../raw/current/scripts/prefabs/player_common.lua#L1036-L1043) [暂停菜单构造](../../../../raw/current/scripts/screens/playerhud.lua#L1468-L1505)

## 关键接口

| 接口或时点 | 调用与效果 |
|---|---|
| `AddClassPostConstruct(package, postfn)` | 调用模组环境注入的函数。`package` 是交给 `require` 的模块名。API 直接取模块返回值，只断言它是 `table`。目标要实际提供可调用的 `_ctor`，且构造新对象时会调用该字段。登记成功无返回值。全局类入口见 [[reference/api/ui/add-global-class-post-construct#关键接口|AddGlobalClassPostConstruct]]。[模组环境接线](../../../../raw/current/scripts/mods.lua#L317-L319) [公开接口](../../../../raw/current/scripts/modutil.lua#L351-L354) [加载与断言](../../../../raw/current/scripts/modutil.lua#L153-L165) |
| `postfn(self, ...)` | `self` 是正在构造的实例，`...` 是传给构造器的同一组实参。原 `_ctor` 正常返回后执行 `postfn`，然后类调用才把实例交给调用方。构造器和回调的返回值都被丢弃。若原构造或前一层回调报错，后续层走不到。[包装顺序](../../../../raw/current/scripts/modutil.lua#L153-L159) [创建并返回实例](../../../../raw/current/scripts/class.lua#L181-L197) |
| 重复登记 | 每次捕获登记当下的 `_ctor` 再包一层。同一类表上依次登记 A、B 时，正常的新建顺序是原构造、A、B。同一函数登记两次也会被调用两次。希望每次构造只执行一次的逻辑应只登记一次。[包装实现](../../../../raw/current/scripts/modutil.lua#L153-L165) |
| 派生类 | `Class` 浅拷贝基类成员，再用子类自己的构造函数赋值 `_ctor`。只包装基类时，子类若在构造中通过 `Base._ctor(self, ...)` 动态调用被包装的基类构造，基类回调就在该调用返回前运行，子类构造其余部分仍可能尚未执行。要在特定子类的完整构造之后接入，登记该子类模块。[建立继承关系](../../../../raw/current/scripts/class.lua#L83-L100) [子类构造字段](../../../../raw/current/scripts/class.lua#L181-L205) [暂停界面的基类调用](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L19-L25) |

### 游戏运行、前端部分加载与生成世界

`InsertPostInitFunctions` 在 `isworldgen` 提前返回之前、不受 `isfrontend` 条件控制地注入本接口。入口可调用与目标模块可加载、目标实例会构造是不同的条件，应以实际消费端选择入口。[前端条件段](../../../../raw/current/scripts/modutil.lua#L178-L193) [本接口注入](../../../../raw/current/scripts/modutil.lua#L346-L354) [生成环境的返回位置](../../../../raw/current/scripts/modutil.lua#L430-L438)

| 加载路径 | 对登记的影响 |
|---|---|
| 常规游戏加载 | `LoadMods()` 在同一模组环境先尝试 `modworldgenmain.lua`，再执行 `modmain.lua`。游戏内暂停菜单示例在 `modmain.lua` 登记，并要求有界面的本地玩家实际启用该模组。[启动入口](../../../../raw/current/scripts/main.lua#L389-L399) [创建环境](../../../../raw/current/scripts/mods.lua#L476-L480) [入口顺序](../../../../raw/current/scripts/mods.lua#L539-L545) |
| 前端部分加载 | `FrontendLoadMod` 把 `modservercreationmain.lua` 交给以 `isfrontend = true` 创建的环境，把 `modworldgenmain.lua` 交给另一份未传该参数的环境。从模组界面确认启用时，`Start()` 已创建 `TheFrontEnd`，当前的 `ModsTab` 也已存在。此时登记只影响之后走被包装构造器的实例。[创建两份环境](../../../../raw/current/scripts/mods.lua#L384-L389) [各自的入口文件](../../../../raw/current/scripts/mods.lua#L405-L406) [前端对象的创建](../../../../raw/current/scripts/mainfunctions.lua#L1440-L1448) [现有模组页触发加载](../../../../raw/current/scripts/widgets/redux/modstab.lua#L974-L983) [构造器包装](../../../../raw/current/scripts/modutil.lua#L153-L159) |
| 实际生成世界 | `LoadMods(true)` 只走 `modworldgenmain.lua`。此时仍注入 Hook，注册会立即加载目标模块，因此不要把依赖游戏界面的示例挪到会在实际生成世界执行的入口。[生成入口](../../../../raw/current/scripts/worldgen_main.lua#L144-L148) [入口条件](../../../../raw/current/scripts/mods.lua#L539-L545) [立即加载目标](../../../../raw/current/scripts/modutil.lua#L161-L165) |

## 典型接入

### 给本地游戏内暂停菜单的“选项”加可见标记

在本地测试模组根目录保存以下两份文件，在要看见改动的游戏客户端启用模组，再进入世界。`client_only_mod = true` 将示例归入客户端模组。这两份文件复用原版菜单与文本，无需额外资源。[模组分类](../../../../raw/current/scripts/modindex.lua#L144-L161) [入口文件加载](../../../../raw/current/scripts/mods.lua#L550-L571)

`modinfo.lua`

```lua
name = "Pause Menu Hook Demo"
description = "Marks the Options button in the local pause menu."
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
AddClassPostConstruct("screens/redux/pausescreen", function(screen)
    local options_label = GLOBAL.STRINGS.UI.PAUSEMENU.OPTIONS
    screen.menu:EditItem(screen.options_button_index, options_label .. " [UI]")
end)
```

- 本地 `PlayerHud` 引用的正是 `screens/redux/pausescreen`，此模块直接返回 `PauseScreen` 类表。暂停控制进入创建分支时，先构造 `PauseScreen()`，再由 `PushScreen` 把实例加入屏幕栈。`PauseScreen()` 无额外实参，因此示例回调只声明 `screen`。HUD 控件的构造接入与本地玩家绑定时机见 [[reference/api/ui/set-mod-hud-focus#典型接入|SetModHUDFocus 接入示例]]。[引用模块](../../../../raw/current/scripts/screens/playerhud.lua#L41) [模块返回类表](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L277) [实际构造](../../../../raw/current/scripts/screens/playerhud.lua#L1468-L1505) [界面挂载](../../../../raw/current/scripts/frontend.lua#L982-L1002)
- 原构造调用 `BuildMenu()`，该方法记下“选项”的索引并建立 `self.menu`。`EditItem` 将文字交给现有按钮。省略后两项会保留原字号与点击回调，点击仍走原版打开选项页的逻辑。`UpdateText()` 只更新标题、正文和暂停服务器按钮，现有“选项”按钮保留标记。[构造末尾调用 BuildMenu](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L50-L56) [选项及索引](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L96-L107) [挂载菜单](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L142-L148) [文字与回调编辑](../../../../raw/current/scripts/widgets/menu.lua#L296-L315) [按钮文字](../../../../raw/current/scripts/widgets/button.lua#L345-L349) [文本控件](../../../../raw/current/scripts/widgets/text.lua#L114-L117) [状态刷新](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L168-L190)
- 确认应用选项时，`OptionsScreen:Save()` 调用 `Apply()`。`Apply()` 从屏幕栈找到已有的 `PauseScreen`，在该实例上调用 `BuildMenu()`。该方法销毁旧菜单，按原译名创建新的“选项”按钮。屏幕实例本身继续使用，构造回调要等新实例创建时才会再跑。[确认保存](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L690-L701) [保存时应用](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L790-L792) [重建调用](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L923-L924) [在栈中查找现有窗口](../../../../raw/current/scripts/frontend.lua#L1161-L1169) [销毁旧菜单](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L59-L71) [新选项名称](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L96-L107) [新菜单](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L141-L148)
- 新打开暂停菜单时，预期“选项”的原译名后出现 ` [UI]`。进入“选项”，例如调整音乐音量，确认“应用”并返回同一个暂停窗口，预期标记消失。关闭暂停窗口后再开启，新实例应再次显示标记。标记没出现时，先确认本地进程加载了 `modmain.lua`，再核对登记的模块名与消费者的 `require` 是否一致。这类失败最常见的原因是登记发生在首个实例构造之后：该实例已用旧构造器建好，回调不会补跑。处置是关闭这个窗口再重新打开，用登记后构造的新实例检查回调，或把登记移到 `modmain.lua` 早期，让它先于任何实例构造。禁用本测试模组并重启游戏后，新开的暂停菜单应恢复原译名。[音量设置](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1736-L1742) [应用入口](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L653-L661) [构造器包装](../../../../raw/current/scripts/modutil.lua#L153-L159) [键鼠打开暂停菜单的条件](../../../../raw/current/scripts/screens/playerhud.lua#L1478-L1502) [关闭暂停菜单](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L196-L202) [移除窗口实例](../../../../raw/current/scripts/frontend.lua#L1099-L1118)

## 常见陷阱与限制

- 模块返回工厂函数时，登记会触发类型断言，例如 `prefabs/player_common` 返回 `MakePlayerCharacter`。如果模块返回普通实例表，即使通过断言，包装也落在该实例上。后续构造新实例仍读取类表的 `_ctor`。[工厂函数定义](../../../../raw/current/scripts/prefabs/player_common.lua#L1968) [模块返回工厂](../../../../raw/current/scripts/prefabs/player_common.lua#L2975) [类型断言与写入位置](../../../../raw/current/scripts/modutil.lua#L153-L165) [类调用](../../../../raw/current/scripts/class.lua#L181-L197)
- 原构造器、回调的调用发生在实际构造时。若 `_ctor` 或 `postfn` 缺失或不可调用，问题会在构造时暴露。回调开始时 `self` 已完成目标构造，调用方可能还未做后置接线，例如本例的 `PushScreen`。[包装器](../../../../raw/current/scripts/modutil.lua#L153-L165) [构造并入栈](../../../../raw/current/scripts/screens/playerhud.lua#L1468-L1505)
- 同一进程中反复执行登记代码可能重复包裹类。该接口没有提供注销句柄，前端卸载清理地图数据、模组依赖和前端资源，也没有还原这个 `_ctor` 的步骤。[公开包装器](../../../../raw/current/scripts/modutil.lua#L351-L354) [前端卸载](../../../../raw/current/scripts/mods.lua#L413-L429)

## 验证记录

- 源码审阅覆盖 Steam build `26797476` 的注入、加载阶段与登记时机、构造器包装和继承条件，以及暂停菜单的首次构造、选项应用后的菜单重建和关闭后重开。
- 适用性边界覆盖模块返回工厂函数的反例。完整接入示例只覆盖暂停菜单，未核验热重载或多个模组同时改写同一控件的结果。
- 游戏运行未执行。新开、应用选项后返回和关闭重开的对照是按源码推得的预期。

相关入口见 [[reference/api/loading/modimport#关键流程|模组脚本加载阶段]] 与 [[reference/api/modinfo/fields|modinfo 字段]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/ui/index|界面 API]]。
