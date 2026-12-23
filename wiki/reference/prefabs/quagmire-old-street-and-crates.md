---
title: "暴食的炊具套装、旧街废墟与公园布景"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位锅具、烤箱与烤架套装的配方和拆箱接线，以及旧街碎石的本地生成、街灯光源和公园铁栅栏的布局及寻路障碍。"
aliases: ["quagmire_crate", "quagmire_crate_grill", "quagmire_crate_grill_small", "quagmire_crate_oven", "quagmire_crate_pot_hanger", "quagmire_old_rubble", "quagmire_rubble_bike", "quagmire_rubble_carriage", "quagmire_rubble_cathedral", "quagmire_rubble_chimney", "quagmire_rubble_chimney2", "quagmire_rubble_clock", "quagmire_rubble_clocktower", "quagmire_rubble_empty", "quagmire_rubble_house", "quagmire_rubble_pubdoor", "quagmire_rubble_roof", "quagmire_lamp_post", "quagmire_lamp_short", "quagmire_parkspike", "quagmire_parkspike_short", "锅具套装", "烤箱套装", "烤架套装", "大型烤架套装", "暴食炊具木箱", "暴食旧街废墟", "街灯", "小街灯", "铁栅栏"]
tags: [prefab, event, recipe, network-sync, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_crates.lua", "prefabs/quagmire_oldstructures.lua", "prefabs/quagmire_lamp_post.lua", "prefabs/quagmire_parkspike.lua", "prefabs/quagmire.lua", "mainfunctions.lua", "entityscript.lua", "componentactions.lua", "actions.lua", "fx.lua", "map/layouts.lua", "map/static_layout.lua", "map/object_layout.lua", "map/static_layouts/events/quagmire_kitchen.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的炊具套装、旧街废墟与公园布景

## 快速判断

- 炊具套装是带物品物理的木箱族，四款交易配方走类型专用注册，共用基础箱的显示名回调。套装表和拆包动作门禁可查公开脚本，开箱实际掉落和事件流程仍需主端扩展。[木箱构造](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L37-L94) [拆包门禁](../../../raw/current/scripts/actions.lua#L4382-L4390)
- 旧街结构是联网的布局宿主。带装饰开关的实例在客户端和非专用主机各自生成非联网、不入档的 `quagmire_old_rubble`，专用服务器跳过碎石任务。街灯在构造时亮灯，铁栅栏另向寻路器登记墙点。[碎石生成](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L32-L61) [任务门禁](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L82-L92) [亮灯](../../../raw/current/scripts/prefabs/quagmire_lamp_post.lua#L12-L29) [墙点](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L6-L16)
- 进入暴食的模式与地图前提见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。查询具体产物时，交易配方、厨房对象表、运行时调用分别见下文。

## 注册与构造

加载清单分别指向 `quagmire_crates`、`quagmire_oldstructures`、`quagmire_lamp_post`、`quagmire_parkspike`。套装名由 `_kitid` 对应的 `STRINGS.NAMES.QUAGMIRE_CRATE_*` 给出，废墟与街灯核对各自的可显示键。两种铁栅栏都覆写名称为 `quagmire_parkspike`，简中为“铁栅栏”。[木箱文件](../../../raw/current/scripts/prefablist.lua#L979) [布景文件](../../../raw/current/scripts/prefablist.lua#L993-L1000) [套装译文](../../../raw/current/scripts/languages/chinese_s.po#L350285-L350302) [废墟译文](../../../raw/current/scripts/languages/chinese_s.po#L350920-L350967) [街灯译文](../../../raw/current/scripts/languages/chinese_s.po#L350740-L350747) [铁栅栏译文](../../../raw/current/scripts/languages/chinese_s.po#L350810-L350812) [名称覆写消费者](../../../raw/current/scripts/entityscript.lua#L687-L692)

### 炊具木箱

`MakeCrate` 先以无参数注册基础箱，再按 `KIT_NAMES` 枚举四个后缀。公共工厂设置 `quagmire_crate` bank／build 与 `idle`、物品物理和网络，预置 `bundle`、`unwrappable` 标签，再设置 `_kitid`、`displaynamefn`。类型专用注册的工厂在 `SetPristine` 前调用 `SetPrefabName("quagmire_crate")`，主模拟的扩展仍收到该工厂捕获的 `kit` 和三张映射表。`SpawnPrefabFromSim` 按归一化后的请求名取 `Prefabs[name]` 并调用工厂，再用 `inst:SetPrefabName(inst.prefab or name)` 保留工厂已设的基础箱实例名。[类型表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L6-L13) [构造与注册循环](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L59-L104) [实例名设置](../../../raw/current/scripts/entityscript.lua#L840-L844) [按请求名生成并保留实例名](../../../raw/current/scripts/mainfunctions.lua#L373-L407)

| 注册名 | 构造实参与声明 |
|---|---|
| `quagmire_crate` | `MakeCrate()`，未传类型。依赖表为 `ash`、`quagmire_crate_unwrap`。[基础依赖](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L52-L56) [注册调用](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L97-L100) |
| `quagmire_crate_pot_hanger` 锅具套装 | `pot_hanger`，声明基础箱、`quagmire_pot_hanger_item`、`quagmire_pot_small`。[类型实参](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L8) [套装表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L17-L21) |
| `quagmire_crate_oven` 烤箱套装 | `oven`，声明基础箱、`quagmire_oven_item`、`quagmire_casseroledish_small`。[类型实参](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L9) [套装表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L22-L26) |
| `quagmire_crate_grill_small` 烤架套装 | `grill_small`，声明基础箱、`quagmire_grill_small_item`。[类型实参](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L10) [套装表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L27-L30) |
| `quagmire_crate_grill` 大型烤架套装 | `grill`，声明基础箱、`quagmire_grill_item`。[类型实参](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L11) [套装表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L31-L35) |

### 旧街、街灯与铁栅栏

旧街宿主用 `MakeStrcuture`（源码拼法）拼接 `quagmire_rubble_`。有动画的宿主播放维多利亚旧建物的对应动画、使用半径 1 的障碍物理，主模拟挂 `inspectable`；动画参数为空时设置 `NOCLICK`。下表的“碎石”是调用时的 `add_decor` 开关。[宿主构造](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L63-L98) [拼接工厂](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L102-L107)

| 注册名 | 动画、碎石开关与注册证据 |
|---|---|
| `quagmire_old_rubble` | `decorfn` 构造非联网碎石装饰，带 `DECOR`、`NOCLICK`，`persists = false`。[装饰构造](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L8-L23) [字面注册](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L110) |
| `quagmire_rubble_carriage` 破烂的马车 | `carriage`，未开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L111) |
| `quagmire_rubble_empty` | 无动画，开碎石。给一圈碎石提供宿主。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L112) |
| `quagmire_rubble_clock` 砸烂的时钟 | `grandfather_clock`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L113) |
| `quagmire_rubble_cathedral` 残破的大教堂 | `cathedral`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L114) |
| `quagmire_rubble_pubdoor` 残破的门 | `pub_door`，开碎石。相邻的 `door` 调用为注释。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L115-L116) |
| `quagmire_rubble_roof` 残破的屋顶 | `roof`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L117) |
| `quagmire_rubble_clocktower` 残破的钟楼 | `clocktower`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L118) |
| `quagmire_rubble_house` 残破的房子 | `house`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L119) |
| `quagmire_rubble_chimney` 残破的烟囱 | `chimney`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L120) |
| `quagmire_rubble_chimney2` 残破的烟囱 | `chimney2`，开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L121) |
| `quagmire_rubble_bike` 损毁的自行车 | `penny_farthing`，未开碎石。[实参](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L122) |

| 注册名 | 工厂与差异 |
|---|---|
| `quagmire_lamp_post` 街灯 | `LightFn` 使用同名 bank／build，点亮半径 3.5，衰减 .58、强度 .75，颜色三个通道均为 235／255。[构造](../../../raw/current/scripts/prefabs/quagmire_lamp_post.lua#L1-L31) [配参](../../../raw/current/scripts/prefabs/quagmire_lamp_post.lua#L35) |
| `quagmire_lamp_short` 小街灯 | 同工厂，半径 2，衰减 .58、强度 .75，颜色三个通道均为 200／255。[配参](../../../raw/current/scripts/prefabs/quagmire_lamp_post.lua#L36) |
| `quagmire_parkspike` 铁栅栏 | `tallfn` → `fn("idle")`，使用 `quagmire_park_fence` 的 bank／build。障碍半径 .2，寻路初始化及移除函数位于主客端分界前，主模拟挂 `inspectable`。[公共构造](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L18-L44) [高栅栏工厂](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L47-L49) [注册](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L55) |
| `quagmire_parkspike_short` 铁栅栏 | `shortfn` → `fn("idle_short")`，沿用上述半径、寻路和检查接线。[低栅栏工厂与注册](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L52-L56) |

## 关联机制导航

### 炊具木箱与拆包

- **配方。** 锅具、烤箱和烤架套装列在玛姆茜页签，大型烤架套装列在皮普顿页签。价格和制作者标签查 [[reference/prefabs/quagmire-traders-and-goats#商店页签与配方|商人商品表]]。套装实物的安装入口见 [[reference/prefabs/quagmire-cooking-stations#安装与木箱|烤箱和烤架安装]] 与 [[reference/prefabs/quagmire-cooking-vessels#挂锅装置与取得渠道|挂锅装置]]。[玛姆茜配方](../../../raw/current/scripts/prefabs/quagmire.lua#L192-L198) [皮普顿配方](../../../raw/current/scripts/prefabs/quagmire.lua#L242-L248)
- **名称与拆包。** `displaynamefn` 读 `net_tinybyte` 类型的 `_kitid`，按 `KIT_NAMES` 拼出套装名称键，设值时机需追主端回调。通用场景／物品栏拆包入口检查 `unwrappable` 标签及各自条件，执行 `ACTIONS.UNWRAP` 还需目标有已允许拆开的 `unwrappable` 组件才调用 `Unwrap(act.doer)`。该木箱工厂把 `KIT_ITEMS` 等传给事件模块，公共脚本确认的是配置和动作入口。基础箱的 `quagmire_crate_unwrap` 依赖对应现有 [[reference/prefabs/bundle_unwrap#注册与构造|开包特效]]，其实际触发时点待核验。[名称回调](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L37-L39) [网络槽与主端传参](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L77-L89) [场景候选](../../../raw/current/scripts/componentactions.lua#L928-L931) [物品栏候选](../../../raw/current/scripts/componentactions.lua#L3024-L3027) [拆包执行](../../../raw/current/scripts/actions.lua#L4382-L4390) [特效条目](../../../raw/current/scripts/fx.lua#L1289-L1292)

### 布景放置、生成与清理

| 入口 | 接线及边界 |
|---|---|
| 厨房布局 | 旧街宿主和两种街灯有静态记录，暴食世界也声明这些结构和栅栏为依赖。世界布局写入存档及实例化见 [[reference/prefabs/quagmire-world#地点厨房布局与实体生成|世界与厨房布局]]。小街灯、街灯和废墟宿主可分别追对象表。[世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L64-L83) [小街灯](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L442-L455) [街灯和街区记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L4534-L4809) |
| `PopulateDecor` 与 `SpawnDecor` | 工厂在 `ismastersim` 分界前检查 `not TheNet:IsDedicated()` 和 `add_decor`，两项同时成立时安排 0 延时任务。客户端和非专用主机各自执行，专用服务器跳过。任务以宿主世界坐标的绝对值重设伪随机种子，沿正方形周边采样，各点以随机数小于 .8 为生成条件。命中后运行 `SpawnPrefab("quagmire_old_rubble")`、引擎 `entity:SetParent`，再设随机偏移、尺寸、色调和变体动画。这里能确认引擎父挂，未见 Lua `AddChild` 或显式移除回调，父体移除时的客户端表现待实测。[任务与端分界](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L82-L92) [随机过程与父挂](../../../raw/current/scripts/prefabs/quagmire_oldstructures.lua#L26-L61) |
| `Light`、`inspectable` | 两种街灯默认启用光源，使用 bloom 和 `idle`，共享半径 .5 的障碍物理。主模拟挂检查组件。[光源与检查](../../../raw/current/scripts/prefabs/quagmire_lamp_post.lua#L5-L29) |
| `quagmire_parkspike_row` | 厨房对象表的矩形布局标记经静态布局解析为以 64 像素为一单位的宽高，再由区域回调用间距 .18 沿较长维度展开（宽高相等时按横向），个数向上取整。纵向从高栅栏开始，横向从低栅栏开始，随后交替。对象布局以展开结果替换原标记。[示例矩形记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L1889-L1897) [尺寸换算](../../../raw/current/scripts/map/static_layout.lua#L84-L91) [区域生成](../../../raw/current/scripts/map/layouts.lua#L1001-L1025) [区域调用](../../../raw/current/scripts/map/object_layout.lua#L187-L205) [记录替换](../../../raw/current/scripts/map/object_layout.lua#L230-L242) |
| `Pathfinder` | 高低栅栏都有 0 延时的 `InitializePathFinding`，第一次执行用当时的位置存入 `_pfpos` 并 `AddWall`。脚本移除路径会取消未运行任务并调用 `OnRemoveEntity`，栅栏回调用记录的位置 `RemoveWall` 并清空字段。该回调直接读 `_pfpos`，移除早于登记的边界待运行确认。[登记和移除](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L6-L16) [任务安装](../../../raw/current/scripts/prefabs/quagmire_parkspike.lua#L31-L42) [取消任务](../../../raw/current/scripts/entityscript.lua#L1749-L1754) [移除回调](../../../raw/current/scripts/entityscript.lua#L1800-L1804) |

## 待核验问题

当前快照缺 `quagmire_event_server` 中的木箱回调。具体阶段是否发箱、打开后物品生成和落点、空箱回落与灰烬的触发、读档如何恢复 `_kitid` 均待核验。[木箱依赖分支](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L41-L57) [木箱主端回调](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L77-L91) [事件模块路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

`displaynamefn` 查表时要求 `_kitid:value()` 对应 `KIT_NAMES` 的 1–4。若读到 0，`KIT_NAMES[0]` 为 `nil`，拼接名称键时会报错。公开工厂只建立网络槽和回调，需查事件端如何设值及客户端何时可能读到无效索引。[类型表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L6-L13) [名称回调](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L37-L39) [公开接线](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L77-L89)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 21 个注册、名称键、木箱配方与动作门禁、旧街碎石生成、照明与栅栏布局及寻路接线。局部源码审阅（2026-11-29，同版）覆盖套装所属商人和木箱显示名回调的无效索引边界。
- 木箱主端产出、套装编号的初值及读写时点、碎石父体移除后表现和栅栏提前移除未覆盖。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
