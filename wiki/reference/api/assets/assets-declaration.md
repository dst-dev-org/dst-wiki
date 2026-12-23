---
title: Assets 声明模组资源
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在 modmain.lua 为需要使用资源的进程声明模组图集、贴图或动画，核对实际加载时机与使用资源的代码。
aliases: [Assets, Asset, 声明模组资源, modmain 资源加载, 自定义图集与贴图, FrontEndAssets, PreloadAssets]
tags: [modding, engine, ui]
dst_build: "steam-buildid:27519578"
sources: [main.lua, mods.lua, modindex.lua, modutil.lua, prefabs.lua, mainfunctions.lua, util.lua, gamelogic.lua, worldgen_main.lua, constants.lua, prefablist.lua, prefabs/frontend.lua, prefabs/flint.lua, screens/redux/mainscreen.lua, widgets/image.lua, widgets/redux/modstab.lua, class.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# Assets 声明模组资源

## 快速判断

- 菜单或界面代码需要自带图集时，在实际加载该模组的进程中，通过 `modmain.lua` 的模组环境字段 `Assets` 声明 XML 与配套 TEX。随后由图像控件选择图集里的图元。[入口装载](../../../../raw/current/scripts/mods.lua#L526-L545) [模组资源壳](../../../../raw/current/scripts/mods.lua#L673-L680) [图像控件](../../../../raw/current/scripts/widgets/image.lua#L84-L94)
- 资源随某个 Prefab 定义使用时，可把数组交给该定义的第三个参数。以原版燧石为例，定义声明动画 ZIP，工厂设置 bank、build 和待播动画。新增实体的文件声明见 [[reference/api/assets/prefab-files|PrefabFiles]]，组装可拾取物品见 [[cookbook/new-item#最小-demo|新物品骨架]]。[燧石资源](../../../../raw/current/scripts/prefabs/flint.lua#L1-L4) [工厂消费](../../../../raw/current/scripts/prefabs/flint.lua#L15-L28) [定义返回](../../../../raw/current/scripts/prefabs/flint.lua#L66)
- 模组开关触发的前端部分加载使用独立的入口与环境。普通游戏启动后显示主菜单时，也可能已经完成常规 `Assets` 登记。按实际消费阶段选择下方对应的路径。[开关触发](../../../../raw/current/scripts/widgets/redux/modstab.lua#L974-L983) [部分加载](../../../../raw/current/scripts/mods.lua#L374-L410) [常规主菜单](../../../../raw/current/scripts/gamelogic.lua#L1214-L1219)

## 关键接口

| 接口或字段 | 写法、消费者与边界 |
|---|---|
| `Assets` | 模组环境字段，按从 1 起连续的数组写入 `Asset` 条目。已有数组时追加。普通加载用 `setfenv` 在模组环境运行入口，登记器之后读取 `mod.Assets`。写成 `local Assets` 时，该局部绑定对登记器不可见。独立的普通 `require` 模块若负责组织条目，可以返回数组供入口合入。用 [[reference/api/loading/modimport#关键接口|modimport]] 导入的文件共享入口环境。[入口执行](../../../../raw/current/scripts/mods.lua#L565-L579) [环境绑定](../../../../raw/current/scripts/util.lua#L788-L795) [普通加载器](../../../../raw/current/scripts/main.lua#L129-L153) [导入](../../../../raw/current/scripts/mods.lua#L301-L315) [字段读取](../../../../raw/current/scripts/mods.lua#L675-L679) |
| `Asset(type, file, param)` | 运行时模组环境注入的构造器，只保存 `type`、`file`、`param`。已核实例包括 `ATLAS` 指向图集 XML、`IMAGE` 指向配套 TEX、`ANIM` 指向动画 ZIP。路径通常相对模组根目录，未使用的 `param` 可省略。具体类型与可选参数的引擎语义以各消费者为准。[注入](../../../../raw/current/scripts/modutil.lua#L830-L834) [构造器](../../../../raw/current/scripts/prefabs.lua#L25-L29) [图集与纹理](../../../../raw/current/scripts/prefabs/frontend.lua#L38-L39) [动画 ZIP](../../../../raw/current/scripts/prefabs/flint.lua#L1-L4) |
| `Prefab(name, fn, assets, deps)` | 第三个参数是该定义的资源数组，第四个参数填依赖的 Prefab 注册名。定义文件返回的 Prefab 各自登记资源，模组级 `Assets` 则挂在内部 `MOD_<模组目录名>` 的资源壳上。该壳的工厂为 `nil`，其依赖来自本轮收集的模组 Prefab 名。[构造器](../../../../raw/current/scripts/prefabs.lua#L6-L19) [登记返回的定义](../../../../raw/current/scripts/mainfunctions.lua#L189-L201) [模组收集及交接](../../../../raw/current/scripts/mods.lua#L654-L680) |

## 关键流程

1. **从声明到登记。** 启用模组进入普通加载，`LoadMods` 加入它的 Lua 与资产搜索路径，运行入口。到 `LoadAssets` 的常规前端或后端分支时，`ModManager:RegisterPrefabs` 遍历已启用模组。即使没有 `PrefabFiles`，也会为这个模组创建 `MOD_` 壳，缺省的资源表在 `Prefab` 构造时成为空表。每个壳用 `RegisterSinglePrefab` 登记，再把壳名交给 `TheSim:LoadPrefabs`。[入口顺序](../../../../raw/current/scripts/main.lua#L389-L399) [加入搜索路径](../../../../raw/current/scripts/mods.lua#L526-L545) [前端分支](../../../../raw/current/scripts/gamelogic.lua#L200-L207) [前端初次加载](../../../../raw/current/scripts/gamelogic.lua#L234-L247) [后端分支](../../../../raw/current/scripts/gamelogic.lua#L297-L307) [遍历与壳](../../../../raw/current/scripts/mods.lua#L638-L680) [空表缺省值](../../../../raw/current/scripts/prefabs.lua#L6-L12)
2. **解析文件路径。** 常规壳强制搜索路径，并用本模组根作为优先提示。通过 `ShouldIgnoreResolve` 判断后，需要解析的条目走 `resolvefilepath`，通知 `TheSim:OnAssetPathResolve`，再把结果回填到条目的 `file`。解析器用原始入参路径作缓存键，命中时直接返回，跳过本模组根提示。缓存未命中并进入搜索时，先剥掉路径开头的一个 `/`（如有），再用处理后的路径尝试优先目录、逆序搜索 `package.assetpath`（可带 manifest），最后直接检查处理后的路径。普通加载为每个模组追加资产目录，游戏的初始搜索列表已有空前缀项。给自有文件取独特路径，避免同名文件受缓存或其他目录影响。[壳的搜索参数](../../../../raw/current/scripts/mods.lua#L675-L679) [模组搜索列表](../../../../raw/current/scripts/mods.lua#L528-L537) [初始搜索列表](../../../../raw/current/scripts/main.lua#L1-L4) [解析及回填](../../../../raw/current/scripts/mainfunctions.lua#L129-L166) [路径处理及搜索](../../../../raw/current/scripts/util.lua#L598-L618) [缓存读写](../../../../raw/current/scripts/util.lua#L624-L644)
3. **交给引擎并等待使用。** `RegisterPrefabsImpl` 遍历资源数组后，将完整的 `prefab.assets` 和 `prefab.deps` 交给 `TheSim:RegisterPrefab`。例如 `INV_IMAGE`、`MINIMAP_IMAGE` 和专用服务器上的 `SOUND` 会跳过这里的 Lua 路径解析，但条目仍在传给引擎的表中。资源壳登记完成后，模组管理器调用 `TheSim:LoadPrefabs`。对应控件或工厂决定使用哪个图像或动画。卸载路径可见 Lua 按已记录的壳名调用 `TheSim:UnloadPrefabs` 并卸载模组 manifest。[解析例外与引擎登记](../../../../raw/current/scripts/mainfunctions.lua#L95-L142) [加载和记录](../../../../raw/current/scripts/mods.lua#L675-L680) [卸载入口](../../../../raw/current/scripts/mods.lua#L684-L705)

### 前端部分加载与提前载入

| 场景 | 对应声明与入口 |
|---|---|
| 普通启动后显示主菜单，或加载游戏世界 | 使用 `modmain.lua` 中的 `Assets`。主菜单路径先跑 `LoadAssets("FRONTEND")` 再构造菜单。读取存档时先跑 `LoadAssets("BACKEND", savedata)` 再初始化世界。实际生成世界走 `LoadMods(true)`，会跳过 `modmain.lua`，且 `Asset` 注入在 worldgen 提前返回之后。[主菜单](../../../../raw/current/scripts/gamelogic.lua#L1191-L1196) [首次主菜单](../../../../raw/current/scripts/gamelogic.lua#L1214-L1219) [读取存档](../../../../raw/current/scripts/gamelogic.lua#L1035-L1055) [世界生成入口](../../../../raw/current/scripts/worldgen_main.lua#L144-L148) [分支](../../../../raw/current/scripts/mods.lua#L539-L545) [注入门禁](../../../../raw/current/scripts/modutil.lua#L430-L437) [Asset 注入](../../../../raw/current/scripts/modutil.lua#L830-L834) |
| 模组选项需要在部分加载期间读取自己的资源 | 在为 `modservercreationmain.lua` 创建的前端环境中，`ReloadFrontEndAssets()` 在该环境有 `FrontEndAssets` 时才交接数组。内部先卸载旧的同名壳，再用模组根提示尝试解析路径、注册 `MODFRONTEND_` 壳并按壳名调用加载。这个阶段以另一份环境执行 `modworldgenmain.lua`，随后移除临时搜索路径。部分卸载也会调用 `ModUnloadFrontEndAssets`。[环境和临时路径](../../../../raw/current/scripts/mods.lua#L384-L410) [环境函数](../../../../raw/current/scripts/modutil.lua#L186-L193) [替换及加载](../../../../raw/current/scripts/mainfunctions.lua#L209-L239) [部分卸载](../../../../raw/current/scripts/mods.lua#L421-L429) |
| 常规加载前就要使用一组资产 | 在非 worldgen 模式注入的 `ReloadPreloadAssets()` 显式读取环境的 `PreloadAssets`，并交给独立的 `MODPRELOAD_` 壳。源码注释举加载界面提示图标为例。常规 `Assets` 由普通模组资源阶段读取。[用途与环境函数](../../../../raw/current/scripts/modutil.lua#L195-L208) [替换及加载](../../../../raw/current/scripts/mainfunctions.lua#L242-L271) [普通资源入口](../../../../raw/current/scripts/mods.lua#L673-L680) |

## 典型接入

### 换成本地客户端的自有主菜单标题

原版常规前端流程会加载 `PREFABFILES` 中的 `frontend` 定义，再加载含 `frontend` 的 `FRONTEND_PREFABS`。该定义声明 `images/frontscreen.xml` 与 `images/frontscreen.tex`。主菜单原构造调用 `DoInit`，在其中用 `Image("images/frontscreen.xml", "title.tex")` 显示标题。这里的第一个参数是图集路径，第二个参数是图集内的图元名。控件解析图集字符串，随后把解析结果和图元名交给 `ImageWidget:SetTexture`。原版文件用于说明消费方式，自有资源用下面的独立图集检查。[定义文件清单](../../../../raw/current/scripts/prefablist.lua#L474) [前端名单](../../../../raw/current/scripts/constants.lua#L417) [登记和加载](../../../../raw/current/scripts/gamelogic.lua#L234-L247) [资源声明](../../../../raw/current/scripts/prefabs/frontend.lua#L38-L39) [定义返回](../../../../raw/current/scripts/prefabs/frontend.lua#L381) [菜单构造](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L35-L45) [标题](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L71-L74) [Image 消费](../../../../raw/current/scripts/widgets/image.lua#L3-L15) [纹理交接](../../../../raw/current/scripts/widgets/image.lua#L84-L94)

在 Steam PC 客户端建一个本地测试模组，沿用 [[cookbook/mod-starter#modinfolua|起步元信息]]，将 `client_only_mod` 设为 `true` 并保留 `all_clients_require_mod = false`。在本机启用它，并自备 `images/dstwiki_main_title.xml` 和 `images/dstwiki_main_title.tex`。XML 应引用配套的实际纹理文件，且其中一个图元的名字为 `dstwiki_title_mark.tex`。选择明显有别于原版标题的画面，保留接近原版的显示尺寸以沿用原控件的缩放。[客户端分类](../../../../raw/current/scripts/modindex.lua#L154-L161) [已启用模组的目录](../../../../raw/current/scripts/modindex.lua#L273-L285) [实际菜单模块](../../../../raw/current/scripts/gamelogic.lua#L39-L44)

测试模组根目录的 `modmain.lua` 完整内容如下。若合入已有模组，把这两项加入原 `Assets` 数组。目标模块返回 `MainScreen` 类，[[reference/api/ui/add-class-post-construct#关键接口|构造 Hook]] 在原构造结束后修改标题控件。这时已有 `screen.title`，普通前端资源步骤也已运行。

```lua
local atlas = "images/dstwiki_main_title.xml"
local texture = "images/dstwiki_main_title.tex"

Assets = {
    Asset("ATLAS", atlas),
    Asset("IMAGE", texture),
}

AddClassPostConstruct("screens/redux/mainscreen", function(screen)
    screen.title:SetTexture(atlas, "dstwiki_title_mark.tex")
end)
```

- 在要显示自有标题的本机完整重启。预计新主菜单会使用新的图元，原标题控件的位置、缩放与染色沿用原设置。启用模组并退出前，仅走部分加载的当次模组界面不能用来验收 `modmain.lua`。结束测试时禁用该模组并重启。[重启入口](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1014-L1017) [Hook 注入](../../../../raw/current/scripts/modutil.lua#L351-L354) [构造顺序](../../../../raw/current/scripts/modutil.lua#L153-L165) [类的构造调用](../../../../raw/current/scripts/class.lua#L181-L197) [菜单模块返回](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L463) [标题控件属性](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L71-L74)
- 若要单独检查声明是否交到资源壳，在回调里、`SetTexture` 前临时打印 `#GLOBAL.Prefabs["MOD_" .. modname].assets`。这个独立测试模组按源码预计为 2。把声明改写为 `local Assets` 后完整重启，预计读到 0，此结果用于检查 Lua 侧登记数据。显示结果另行观察，因为控件仍会尝试解析图集路径并向引擎请求纹理。[模组环境](../../../../raw/current/scripts/mods.lua#L289-L298) [Prefab 表初始化](../../../../raw/current/scripts/main.lua#L289) [壳构造](../../../../raw/current/scripts/mods.lua#L675-L680) [默认数组](../../../../raw/current/scripts/prefabs.lua#L6-L12) [登记数据](../../../../raw/current/scripts/mainfunctions.lua#L133-L142) [控件独立解析](../../../../raw/current/scripts/widgets/image.lua#L84-L94)

## 常见陷阱与限制

- 登记时提示找不到资产，先检查 `Asset` 里填写的磁盘路径、所在模组与文件是否确实存在。普通 `ATLAS` 或 `IMAGE` 在缓存未命中且各搜索路径均找不到文件时，`resolvefilepath` 抛出的 Lua 错误消息为 `Could not find an asset matching <路径> in any of the search paths.`。本次模组资源壳的调用在解析时中断，尚未执行其 `TheSim:RegisterPrefab` 和 `TheSim:LoadPrefabs`。XML 能找到但标题依然缺失时，继续检查 XML 指向的纹理文件和图元拼写。[登记与解析顺序](../../../../raw/current/scripts/mainfunctions.lua#L129-L150) [路径报错](../../../../raw/current/scripts/util.lua#L638-L645) [加载顺序](../../../../raw/current/scripts/mods.lua#L675-L679) [图集参数与图元参数](../../../../raw/current/scripts/widgets/image.lua#L84-L94)
- 地图标记和物品栏图标还各有一条登记与查找链。需要给引擎的图标消费者登记名称时，见 [[reference/api/assets/register-icon-atlases|地图和物品栏图集接入]]。

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖声明环境、资源壳与 Prefab 自带资源、路径解析、前端两类阶段与预载、原版图集消费以及自有标题示例接入。
- 未覆盖引擎侧资产类型全表、驻留与卸载细节，以及跨端资源行为。
- 游戏运行未执行。自有 XML／TEX 的载入、显示和停用后的恢复仍待客户端验证。

原版菜单、HUD 与世界会话资源可查 [[reference/prefabs/runtime-session-shells#关联机制导航|会话资源壳与地图渲染实体]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/api/assets/index|Prefab 与资源声明 API]]。
