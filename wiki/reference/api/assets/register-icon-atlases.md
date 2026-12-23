---
title: AddMinimapAtlas 与 RegisterInventoryItemAtlas 接入图标
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在运行时 modmain.lua 接入自定义地图和物品栏图集，按显示端排查图标缺失或选错图集。
aliases: [AddMinimapAtlas, RegisterInventoryItemAtlas, 自定义地图图标, 小地图图标不显示, 自定义物品栏图标, 物品栏图标不显示, 按图元名查图集]
tags: [modding, ui, engine, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, main.lua, worldgen_main.lua, prefabs/minimap.lua, prefabs/world.lua, prefabs/grass.lua, screens/mapscreen.lua, widgets/mapwidget.lua, simutil.lua, components/inventoryitem.lua, components/inventoryitem_replica.lua, entityscript.lua, widgets/itemtile.lua, widgets/image.lua, mainfunctions.lua, gamelogic.lua, util.lua, screens/consolescreen.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddMinimapAtlas 与 RegisterInventoryItemAtlas 接入图标

## 快速判断

- **给实体加地图标记**，在模组的 `modmain.lua` 用 `AddMinimapAtlas` 预先登记 XML 路径，在实体的公共构造段用 `MiniMapEntity:SetIcon` 指定图元。打开地图的一端需要执行模组登记。地图渲染实体与地图界面的生命周期见 [[reference/prefabs/runtime-session-shells#关联机制导航|会话资源壳与地图渲染实体]]。[图集读取](../../../../raw/current/scripts/prefabs/minimap.lua#L42-L51) [实体用法](../../../../raw/current/scripts/prefabs/grass.lua#L207-L236) [地图界面取纹理](../../../../raw/current/scripts/widgets/mapwidget.lua#L79-L82)
- **给物品栏的默认图标指定图集**，用 `RegisterInventoryItemAtlas` 把带后缀的图元名关联到 XML。普通物品栏格在实例没有优先图集时，到显示端的本地表查找；这条链断掉时，症状通常是图标空白或错图且不报错，画面交由引擎处理，模组侧没有日志可查。让每个需要显示此自定义图标的客户端加载模组，在查找前执行登记，并用 `Assets` 声明该端使用的资源。[登记与查找](../../../../raw/current/scripts/simutil.lua#L661-L704) [实例优先级](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L169) [物品栏格取图](../../../../raw/current/scripts/widgets/itemtile.lua#L64-L75) [资源交接](../../../../raw/current/scripts/mods.lua#L673-L680)

## 关键接口

| 接口／配置项 | 参数与登记行为 |
|---|---|
| `AddMinimapAtlas(atlaspath)` | 模组环境内直接调用，参数为可解析的 XML 图集路径。逐次追加到当前模组的 `postinitdata.MinimapAtlases`，Lua 层每次都追加，无返回值。实际读取在 `minimap` 构造时。[登记](../../../../raw/current/scripts/modutil.lua#L511-L515) [消费者](../../../../raw/current/scripts/prefabs/minimap.lua#L44-L51) |
| `MiniMapEntity:SetIcon(icon)` | 对已经通过 `inst.entity:AddMiniMapEntity()` 建立的实体标记操作。传图集里的图元名，使用图元名自带的后缀。原版草丛在公共构造段传 `"grass.png"`，随后才进入主模拟分支。[原版接入](../../../../raw/current/scripts/prefabs/grass.lua#L207-L236) |
| `RegisterInventoryItemAtlas(atlas, imagename)` | 模组环境内直接调用，无返回值。第一个参数是 XML 图集路径。包装器把第二个参数命名为 `prefabname`，底层直接拿它做图元查找键，保留传入值。默认物品图元通常为 `"<Prefab 注册名>.tex"`，登记时把 `.tex` 一起传入。[包装器](../../../../raw/current/scripts/modutil.lua#L954-L957) [查找键](../../../../raw/current/scripts/simutil.lua#L661-L673) [默认图元](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L157) |
| `GLOBAL.GetInventoryItemAtlas(imagename, no_fallback)` | 从模组代码访问游戏全局查找函数，返回已登记或默认查到的图集路径。在未命中缓存且禁止默认回退时，原版四组图集都没有该图元可返回 `nil`。普通物品栏格通过 replica 使用默认回退。[模组环境的 GLOBAL](../../../../raw/current/scripts/mods.lua#L288-L292) [全局查找](../../../../raw/current/scripts/simutil.lua#L675-L704) [replica 调用](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L163-L169) |

## 关键流程

### 两个接口何时可用

| 阶段 | 调用及效果 |
|---|---|
| 普通游戏加载 | 两个入口都注入非 worldgen 模组环境。普通启动调用 `LoadMods()`，同一个模组环境先执行 `modworldgenmain.lua` 再执行 `modmain.lua`。把运行时图集登记放在 `modmain.lua` 顶层，可在世界及其地图渲染实体构造前完成登记。查绘制问题时，以显示图标的本地进程为准。[启动](../../../../raw/current/scripts/main.lua#L389-L399) [环境注入](../../../../raw/current/scripts/mods.lua#L317-L319) [入口顺序](../../../../raw/current/scripts/mods.lua#L524-L546) [地图渲染实体创建](../../../../raw/current/scripts/prefabs/world.lua#L538-L544) |
| 实际世界生成 | `LoadMods(true)` 跳过 `modmain.lua`。`InsertPostInitFunctions` 在两个包装器之前早返，因而 worldgen 模组环境内没有这两个同名入口。生成脚本加载的 `simutil` 也定义了全局库存登记函数，该查找表属于生成时的 Lua 环境。[生成入口](../../../../raw/current/scripts/worldgen_main.lua#L104-L109) [生成加载](../../../../raw/current/scripts/worldgen_main.lua#L144-L148) [早返](../../../../raw/current/scripts/modutil.lua#L430-L439) [查找表作用域](../../../../raw/current/scripts/simutil.lua#L661-L673) |
| 模组界面的前端部分加载 | 这条路径只运行 `modservercreationmain.lua` 和 `modworldgenmain.lua`，各用临时环境。非 worldgen 时两个包装器可以存在。调用地图登记只追加到对应临时环境的列表，运行时地图从启用模组环境取表。调用物品栏登记则会直接写当前 Lua 环境的共享查找表，有可能提前占键。[临时环境与入口](../../../../raw/current/scripts/mods.lua#L374-L410) [正常环境留存](../../../../raw/current/scripts/mods.lua#L476-L480) [地图取表](../../../../raw/current/scripts/mods.lua#L840-L858) [库存写入](../../../../raw/current/scripts/modutil.lua#L954-L957) [首次写入](../../../../raw/current/scripts/simutil.lua#L661-L673) |

### 地图如何取得图标

世界工厂在公共构造段生成本地的 `TheWorld.minimap`。它持有 `MiniMap` 渲染器，按顺序装入三份原版图集，再取启用模组的列表，对每条路径执行 `resolvefilepath` 并交给 `MiniMap:AddAtlas`。单次登记只改列表，已创建的地图需要重新走构造才能通过这条路径读到新项。[创建与分支](../../../../raw/current/scripts/prefabs/world.lua#L538-L570) [渲染器创建与图集安装](../../../../raw/current/scripts/prefabs/minimap.lua#L33-L51) [登记实现](../../../../raw/current/scripts/modutil.lua#L511-L515) [取表实现](../../../../raw/current/scripts/mods.lua#L840-L858)

地图界面打开后取渲染器的纹理句柄作为画面。实体上的 `MiniMapEntity` 负责提交图标名，世界持有的 `MiniMap` 负责加载图集。Lua 在主模拟和专用服分支之前创建渲染实体，实际绘制条件由引擎处理。[标记配置](../../../../raw/current/scripts/prefabs/grass.lua#L207-L236) [世界构造位置](../../../../raw/current/scripts/prefabs/world.lua#L538-L570) [界面打开](../../../../raw/current/scripts/screens/mapscreen.lua#L116-L122) [地图界面消费](../../../../raw/current/scripts/widgets/mapwidget.lua#L32-L44) [纹理句柄](../../../../raw/current/scripts/widgets/mapwidget.lua#L55-L57) [刷新画面](../../../../raw/current/scripts/widgets/mapwidget.lua#L79-L82)

### 物品栏如何选择图集

1. **实例优先数据。** `GetImage()` 依次尝试在本地旗标下匹配到的图元覆写、replica 的本地 `OverrideImage`、已同步的图元、`inst.prefab..".tex"`。`GetAtlas()` 依次尝试匹配到的本地图集覆写、已同步的显式图集、按 `GetImage()` 查找。组件 `atlasname` 赋值会通过 replica 解析并设置显式图集。普通物品栏格将这对值交给 `Image:SetTexture`，分层图标走自己的图层数据。[本地覆写条件](../../../../raw/current/scripts/entityscript.lua#L2071-L2092) [图元及图集优先级](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L169) [组件回调](../../../../raw/current/scripts/components/inventoryitem.lua#L1-L7) [字段绑定](../../../../raw/current/scripts/components/inventoryitem.lua#L92-L96) [分层图标](../../../../raw/current/scripts/widgets/itemtile.lua#L15-L39) [普通图标](../../../../raw/current/scripts/widgets/itemtile.lua#L64-L75) [传给图像控件](../../../../raw/current/scripts/widgets/image.lua#L84-L95)
2. **查表及默认缓存。** 同一 Lua 环境里，每个图元键保留首次写入的图集。重复登记相同图集保持原值。试图登记到不同图集时会打印冲突提示并保留原值。未命中时按顺序用 `AtlasContains` 检查 `inventoryimages1.xml` 至 `inventoryimages3.xml`。前三份都没有时，默认取 `inventoryimages4.xml`。传 `no_fallback = true` 时才检查第四份是否包含该图元。任何非 `nil` 查找结果都会进入同一张表，包括默认回退，所以先发生的查询也可以占键，且已缓存的结果优先于 `no_fallback`。[首次写入和回退条件](../../../../raw/current/scripts/simutil.lua#L661-L704)
3. **资源加载。** 登记函数只写图元名和路径的映射。`Image:SetTexture` 会对字符串图集路径调用 `resolvefilepath`，再把图集和图元交给引擎。如果 `Assets` 登记阶段已解析同一路径，控件可直接命中路径缓存。下面的示例用模组 `Assets` 为两类图标声明 XML 和配套纹理，常规资源流程把它们交给引擎。地图仍由 `MiniMap:AddAtlas` 安装到渲染器。资源声明和路径缓存见 [[reference/api/assets/assets-declaration#关键流程|Assets 加载流程]]。[映射写入](../../../../raw/current/scripts/simutil.lua#L661-L673) [资源壳加载](../../../../raw/current/scripts/mods.lua#L673-L680) [资源登记与路径解析](../../../../raw/current/scripts/mainfunctions.lua#L129-L150) [控件调用](../../../../raw/current/scripts/widgets/image.lua#L84-L95) [路径缓存](../../../../raw/current/scripts/util.lua#L624-L645) [地图安装](../../../../raw/current/scripts/prefabs/minimap.lua#L44-L51)

## 典型接入

### 让已有可拾取 Prefab 在地图与物品栏使用自定义图标

从一个已能加载及拾取、尚无 `MiniMapEntity` 的模组物品开始，骨架见 [[cookbook/new-item|新物品骨架]]。下例以 `dstwiki_icon_probe` 为该物品的注册名，使用普通单层物品栏图标。保留默认 `inventoryitem.imagename`、`atlasname`。采用新物品骨架时，删去骨架中的 `ChangeImageName("flint")`。[组件默认值](../../../../raw/current/scripts/components/inventoryitem.lua#L58-L78) [命名回退](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L169)

用自己的图集工具导出下列两对文件并放在模组的 `images/` 下。XML 中文理引用应指向配套文件，图元名与代码完全一致。示例用 `.png` 作为地图图元名的后缀，两张图集实际引用的整张纹理文件都用 `.tex`。

| XML 图集路径 | 配套纹理路径 | XML 内图元名 |
|---|---|---|
| `images/dstwiki_probe_map.xml` | `images/dstwiki_probe_map.tex` | `dstwiki_probe_map.png` |
| `images/dstwiki_probe_inv.xml` | `images/dstwiki_probe_inv.tex` | `dstwiki_icon_probe.tex` |

追加到现有 `modmain.lua` 顶层，放在既有 `Assets` 初始化之后、消费图集的代码之前。保留已有的 Prefab 与资源声明。[Asset 注入](../../../../raw/current/scripts/modutil.lua#L830-L834) [模组资源读取](../../../../raw/current/scripts/mods.lua#L654-L679)

```lua
Assets = Assets or {}
local map_atlas = "images/dstwiki_probe_map.xml"
local item_atlas = "images/dstwiki_probe_inv.xml"

table.insert(Assets, Asset("ATLAS", map_atlas))
table.insert(Assets, Asset("IMAGE", "images/dstwiki_probe_map.tex"))
table.insert(Assets, Asset("ATLAS", item_atlas))
table.insert(Assets, Asset("IMAGE", "images/dstwiki_probe_inv.tex"))

AddMinimapAtlas(map_atlas)
RegisterInventoryItemAtlas(item_atlas, "dstwiki_icon_probe.tex")
```

在该物品的 Prefab 工厂中，已有 `inst` 和 `Transform` 后、`SetPristine()` 与主模拟早返之前插入以下两句。[公共构造用法](../../../../raw/current/scripts/prefabs/grass.lua#L207-L236)

```lua
inst.entity:AddMiniMapEntity()
inst.MiniMapEntity:SetIcon("dstwiki_probe_map.png")
```

从新启动的游戏进程进入启用该模组的测试世界。在角色附近已探索的地面放置测试物品并打开地图，检查该位置是否出现自定义标记。拾起后检查物品栏格的图标。若库存图集选错，在看得到背包的客户端以本地执行模式运行 `print(GetInventoryItemAtlas("dstwiki_icon_probe.tex", true))`，预期返回 `images/dstwiki_probe_inv.xml`。若回显正确但图标仍未出现，查实例显式覆写、实际 XML 图元与配套纹理。测试后移除两处接入、删除测试物品并重新启动，以清空本次进程的登记和默认缓存。[加载世界前的资源阶段](../../../../raw/current/scripts/gamelogic.lua#L1035-L1056) [地图刷新](../../../../raw/current/scripts/screens/mapscreen.lua#L116-L122) [物品栏取图](../../../../raw/current/scripts/widgets/itemtile.lua#L64-L75) [本地控制台](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L175) [查找与缓存](../../../../raw/current/scripts/simutil.lua#L661-L704)

## 常见陷阱与限制

- **地图标记缺失。** 先核对显示地图的一端是否加载了模组、XML 是否在地图构造前登记，以及 `SetIcon` 的名称是否对应实际图元。搜索路径下找不到文件时，`resolvefilepath` 会报错，可能在加载模组资源或地图安装阶段出现。引擎如何选择重名地图图元超出这条 Lua 调用链，给自制图集与图元使用独有前缀可避免碰撞。[模组路径加入](../../../../raw/current/scripts/mods.lua#L524-L537) [资源路径解析](../../../../raw/current/scripts/mainfunctions.lua#L133-L150) [地图图集安装](../../../../raw/current/scripts/prefabs/minimap.lua#L44-L51) [路径错误](../../../../raw/current/scripts/util.lua#L638-L645)
- **物品栏仍取原版或错误图集。** `RegisterInventoryItemAtlas` 要接收完整图元名。用组件 `ChangeImageName` 改名时传不带 `.tex` 的名称，replica 的 setter 会补后缀。键名一致后再查是否已被其他登记或默认查找占用，以及 `atlasname` 或本地图集覆写是否已有值。若需为单个物品指定图集，实例显式图集可以优先于查找表。[组件改名](../../../../raw/current/scripts/components/inventoryitem.lua#L470-L473) [图元与显式图集](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L169) [首次写入](../../../../raw/current/scripts/simutil.lua#L661-L704)
- **联机时其他客户端的物品栏图标空白或错图，且不报错。** 先查该显示端是否加载模组。只在服务端调用 `RegisterInventoryItemAtlas`，改的是服务端的表。若该端没有登记这条图元名，物品格在本地表及前三份原版图集都未命中时，才回退到 `images/inventoryimages4.xml`。此时 Lua 仍把原图元名交给引擎，普通物品格没有另传备用纹理。回退只保证选到图集路径，图元缺失时的画面和日志取决于引擎。若本端选中了自定义图集，核对该端实际使用的 XML、配套 TEX 和图元名。字符串图集路径未命中路径缓存且搜不到文件时，`resolvefilepath` 会报错。[显示端取图](../../../../raw/current/scripts/widgets/itemtile.lua#L64-L75) [实例与查找优先级](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L169) [本地登记与回退](../../../../raw/current/scripts/simutil.lua#L661-L704) [传给引擎](../../../../raw/current/scripts/widgets/image.lua#L84-L95) [路径解析失败分支](../../../../raw/current/scripts/util.lua#L638-L645)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖公开入口、加载环境、地图安装与界面消费、物品栏显示端查表、回退和实例优先级，并逐项核对示例的宿主、资源和验收路径。
- 未运行游戏。未核验自备 XML／TEX 的实际内容、引擎图集载入与重名规则、地图可见性，以及独立服务器或远端客户端显示。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/assets/index|Prefab 与资源声明 API]]。
