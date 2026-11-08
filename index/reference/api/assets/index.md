---
title: Prefab 与资源声明 API 索引
created: 2026-12-03
updated: 2026-12-03
type: index
tags: [overview]
---

# Prefab 与资源声明 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/assets/prefab-files|PrefabFiles 声明模组 Prefab 文件]] | 在 `modmain.lua` 声明待加载的 Prefab 文件，按各文件返回的注册名生成实体，并区分文件、Prefab 依赖和资源声明。 | PrefabFiles、声明模组 Prefab、注册自定义 Prefab、Prefab 文件名、Prefab 注册名、一个文件返回多个 Prefab、LoadPrefabFile / active |
| [[reference/api/assets/assets-declaration|Assets 声明模组资源]] | 在 `modmain.lua` 为实际使用资源的进程声明图集、贴图或动画，按资源加载阶段排查文件路径和界面图元。 | Assets、Asset、声明模组资源、modmain 资源加载、自定义图集与贴图、FrontEndAssets、PreloadAssets / active |
| [[reference/api/assets/register-icon-atlases|AddMinimapAtlas 与 RegisterInventoryItemAtlas 接入图标]] | 在运行时 `modmain.lua` 为实体地图标记和默认物品栏图标接入自定义图集，按显示端排查图标缺失或选错图集。 | AddMinimapAtlas、RegisterInventoryItemAtlas、自定义地图图标、小地图图标不显示、自定义物品栏图标、物品栏图标不显示、按图元名查图集 / active |

返回 [[index/reference/api/index|API]]。
