---
title: "会话资源壳与地图渲染实体"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位 global、frontend、hud 的资源加载入口，以及世界创建、界面读取和移除本地 minimap 渲染实体的时序。"
aliases: ["global", "frontend", "hud", "minimap", "前端资源加载", "HUD 资源加载", "本地地图渲染"]
tags: [prefab, ui, lifecycle, engine]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/global.lua", "prefabs/frontend.lua", "prefabs/hud.lua", "prefabs/minimap.lua", "prefabs/world.lua", "prefabs/quagmire.lua", "constants.lua", "main.lua", "mainfunctions.lua", "prefabs/fx.lua", "gamelogic.lua", "frontend.lua", "prefabs/player_common.lua", "screens/playerhud.lua", "screens/redux/mainscreen.lua", "widgets/moonstormover.lua", "widgets/mapwidget.lua", "screens/mapscreen.lua", "modutil.lua", "mods.lua", "worldtiledefs.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 会话资源壳与地图渲染实体

## 快速判断

- 职责与适用：`global`、`frontend`、`hud` 是控制资源装载的内部注册。`minimap` 有独立本地实体，由 `MakeWorld` 建立并存放在 `TheWorld.minimap`。这些内部对象可按职责或注册名检索。[全局注册](../../../raw/current/scripts/prefabs/global.lua#L659) [前端注册](../../../raw/current/scripts/prefabs/frontend.lua#L376-L381) [HUD 注册](../../../raw/current/scripts/prefabs/hud.lua#L218-L223) [世界接入](../../../raw/current/scripts/prefabs/world.lua#L538-L549)
- 优先入口：查全局资源看 `GlobalInit`，查菜单资源切换看 `LoadAssets`，查游戏内 HUD 实例看 `ActivateHUD` 与 `PlayerHud:SetMainCharacter`。地图图集的模组登记由 `AddMinimapAtlas` 接收，在 `minimap` 构造时读入。[全局初始化](../../../raw/current/scripts/mainfunctions.lua#L1478-L1482) [前端资源装载](../../../raw/current/scripts/gamelogic.lua#L239-L247) [HUD 创建](../../../raw/current/scripts/prefabs/player_common.lua#L740-L751) [图集登记](../../../raw/current/scripts/modutil.lua#L511-L515) [构造时读取](../../../raw/current/scripts/prefabs/minimap.lua#L42-L51)
- 生命周期：世界移除回调显式删除 `minimap`。Lua 在世界公共构造段生成该实体，安排在专用服分支与主模拟早返之前。快照可证 Lua 的创建位置，专用进程是否实际绘制由引擎实现决定。[清理](../../../raw/current/scripts/prefabs/world.lua#L357-L361) [创建与分界](../../../raw/current/scripts/prefabs/world.lua#L538-L570)

## 注册与构造

| 注册名 | 工厂与初始化 | 创建端与所有权 |
|---|---|---|
| `global` | 空函数，无实体返回；注册持有全局 `assets` | `main.lua` 在 `RUN_GLOBAL_INIT` 下调用 `GlobalInit`，由 `TheSim:LoadPrefabs` 载入资源。`TheGlobalInstance` 则由 `main.lua` 直接 `CreateEntity` 并设置为非持久化，其上挂 `MapLayerManager`。[注册](../../../raw/current/scripts/prefabs/global.lua#L659) [初始化与全局实体](../../../raw/current/scripts/main.lua#L448-L461) [图层管理器](../../../raw/current/scripts/main.lua#L479-L480) [加载](../../../raw/current/scripts/mainfunctions.lua#L1478-L1482) |
| `frontend` | 工厂只返回空 `CreateEntity()`；资源表按平台与功能扩充，并声明农作物、杂草等 Prefab 依赖 | 原版 `LoadAssets` 的前端分支使用 `FRONTEND_PREFABS` 装载，切换世界资源的相应分支卸载。`Start` 调用 `FrontEnd()` 建立界面管理对象 `TheFrontEnd`，其构造会自行创建本地 `GameInterface`。[工厂与依赖](../../../raw/current/scripts/prefabs/frontend.lua#L362-L381) [前端列表](../../../raw/current/scripts/constants.lua#L417) [加载](../../../raw/current/scripts/gamelogic.lua#L243-L247) [卸载](../../../raw/current/scripts/gamelogic.lua#L290-L293) [管理对象](../../../raw/current/scripts/mainfunctions.lua#L1440-L1448) [界面宿主](../../../raw/current/scripts/frontend.lua#L213-L219) |
| `hud` | 工厂只返回空 `CreateEntity()`；依赖表含 `minimap`、`gridplacer` | 基础世界和暴食世界的资源依赖含 `hud`。实际玩家界面由 `PlayerHud()` 创建并推入 `TheFrontEnd`，随后 `SetMainCharacter` 将它写到 `maincharacter.HUD`。退出时弹出相应画面并清空 `inst.HUD`。[工厂与依赖](../../../raw/current/scripts/prefabs/hud.lua#L212-L223) [世界依赖](../../../raw/current/scripts/prefabs/world.lua#L209) [暴食世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L14-L15) [HUD 建立与撤销](../../../raw/current/scripts/prefabs/player_common.lua#L740-L759) [绑定玩家](../../../raw/current/scripts/screens/playerhud.lua#L928-L936) |
| `minimap` | 工厂加 `UITransform`、`MiniMap` 及 `minimap` 标签，禁休眠，安装着色器、图集和地图图层 | Lua 在世界工厂直接 `SpawnPrefab("minimap")`，实体无 `AddNetwork`。世界持有 Lua 引用并在移除时主动清理，地图 UI 读取同一引用。[工厂](../../../raw/current/scripts/prefabs/minimap.lua#L33-L65) [持有](../../../raw/current/scripts/prefabs/world.lua#L538-L549) [清理](../../../raw/current/scripts/prefabs/world.lua#L357-L361) [UI 读取](../../../raw/current/scripts/widgets/mapwidget.lua#L32-L44) |

## 关联机制导航

| 对象 | 写入／读取与生效条件 | 证据 |
|---|---|---|
| `assets`、`deps` | Lua 注册向 `TheSim:RegisterPrefab` 交资产与依赖；常规前端资源流程遍历 `PREFABFILES` 加载定义后才提交前端资产列表。`LoadAssets` 的 `LOAD_UPFRONT_MODE` 分支会提前返回，实际资产驻留、引用计数和卸载细节在引擎侧。 | [注册与下发](../../../raw/current/scripts/mainfunctions.lua#L129-L142) [提前返回](../../../raw/current/scripts/gamelogic.lua#L159-L165) [前端加载流程](../../../raw/current/scripts/gamelogic.lua#L230-L247) |
| 前端与 HUD 资源消费者 | `frontend` 声明 `frontscreen` 图集，主菜单读取其标题贴图。`hud` 声明 `moonstorm_over` 动画资源，`PlayerHud` 创建的月亮风暴覆层使用同名 bank 与 build。`global` 的 `images/global.xml` 也被 HUD 用于暂停背景。 | [前端图集](../../../raw/current/scripts/prefabs/frontend.lua#L38-L39) [标题贴图](../../../raw/current/scripts/screens/redux/mainscreen.lua#L71-L76) [HUD 资源](../../../raw/current/scripts/prefabs/hud.lua#L19-L25) [覆层接入](../../../raw/current/scripts/screens/playerhud.lua#L187) [动画消费者](../../../raw/current/scripts/widgets/moonstormover.lua#L171-L172) [共用资源](../../../raw/current/scripts/prefabs/global.lua#L230-L231) [暂停背景](../../../raw/current/scripts/screens/playerhud.lua#L225) |
| `MapLayerManager`、`GroundTiles` | `main.lua` 在全局实体上安装图层管理器。`minimap` 把 `GroundTiles.minimapassets` 加入 Prefab 资源表，构造时用 `GroundTiles.minimap` 的 tile ID 与材质参数创建渲染层，再传给 `MiniMap:AddRenderLayer`。 | [管理器](../../../raw/current/scripts/main.lua#L479-L480) [地块数据字段](../../../raw/current/scripts/worldtiledefs.lua#L210-L216) [资源汇入](../../../raw/current/scripts/prefabs/minimap.lua#L29-L30) [渲染层组装](../../../raw/current/scripts/prefabs/minimap.lua#L53-L62) |
| [[reference/api/assets/register-icon-atlases#关键接口|AddMinimapAtlas]]、`ModManager:GetPostInitData` | 模组环境将图集路径追加到 `postinitdata.MinimapAtlases`；本地渲染实体先装三份原版图集，再逐项解析并装入已启用模组的登记路径。 | [写入](../../../raw/current/scripts/modutil.lua#L511-L515) [收集](../../../raw/current/scripts/mods.lua#L840-L858) [读取与装入](../../../raw/current/scripts/prefabs/minimap.lua#L44-L51) |
| `MapWidget`、地图画面 | `MapWidget` 读取 `TheWorld.minimap.MiniMap`，让渲染器处理坐标换算、缩放并向图像控件提供纹理句柄。地图画面打开与关闭时按可见性切换。 | [取得渲染器及坐标变换](../../../raw/current/scripts/widgets/mapwidget.lua#L34-L53) [缩放与纹理](../../../raw/current/scripts/widgets/mapwidget.lua#L59-L82) [打开](../../../raw/current/scripts/screens/mapscreen.lua#L119-L120) [关闭](../../../raw/current/scripts/screens/mapscreen.lua#L148-L149) |

## 常见陷阱与限制

- 查资源壳时区分 `LoadPrefabs` 与实体构造。`SpawnPrefab` 先调用 `TrySpawnServerPooledFx`。命中特效定义时先尝试复用代理，池空时只传名字给 `TheSim`。这一步未取得实例，才走原有的全参数引擎调用。Lua 的 `SpawnPrefabFromSim` 只有在工厂返回实体时才写 Prefab 名、运行实例回调并返回 GUID。`global` 的空工厂因此无实例供 Prefab 实例回调使用。[特效复用](../../../raw/current/scripts/prefabs/fx.lua#L239-L262) [引擎调用](../../../raw/current/scripts/mainfunctions.lua#L429-L437) [回调与空结果分支](../../../raw/current/scripts/mainfunctions.lua#L387-L421) [全局工厂](../../../raw/current/scripts/prefabs/global.lua#L659)
- `hud` 的 `minimap` 依赖用于资源声明，实际地图实体由 `MakeWorld` 创建。`MapWidget` 初始化和地图画面打开、关闭时直接索引 `TheWorld.minimap.MiniMap`，缺世界或地图实体会报 Lua 索引错误。缺 `MiniMap` 时，后续的方法调用也会报错。世界移除时先删除地图实体，再清空 `TheWorld`。模组缓存的地图引用应随所属世界清理，在新世界重新取得。[依赖](../../../raw/current/scripts/prefabs/hud.lua#L212-L216) [创建](../../../raw/current/scripts/prefabs/world.lua#L538-L544) [清理](../../../raw/current/scripts/prefabs/world.lua#L357-L361) [控件读取与使用](../../../raw/current/scripts/widgets/mapwidget.lua#L34-L44) [打开](../../../raw/current/scripts/screens/mapscreen.lua#L116-L122) [关闭](../../../raw/current/scripts/screens/mapscreen.lua#L147-L151)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。SpawnPrefab 先尝试特效池，未取得实例才走全参数引擎调用，global 空工厂仍不产生实例。仅静态核对，未实机测试。
- 源码审阅：2026-11-29，Steam build `26797476`。核对四个工厂、资源调用、世界持有与清理、HUD 实例安装、图集与地图画面读取。
- 未覆盖：引擎资产驻留、绘制和调用内部实现；角色公共控制、预测与技能树链留待 PC 先导。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
