---
title: "暗影术基座（shadow_forge）"
created: 2026-11-19
updated: 2026-12-20
type: prefab
summary: "暗影术基座套装以远古科技 4 级制作，部署后的设施提供暗影锻造科技 2 级。普通锤毁按本体返料配方计算，返还噩梦燃料 3、绝望石 1、纯粹恐惧 1。"
aliases: ["shadow_forge", "shadow_forge_kit", "shadow_forge_kit_placer", "暗影术基座", "暗影术基座套装", "暗影锻造台"]
tags: [prefab, building, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadow_forge.lua", "prefabutil.lua", "recipes.lua", "constants.lua", "tuning.lua", "prefabs/altar_prototyper.lua", "components/builder.lua", "widgets/redux/craftingmenu_widget.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 暗影术基座（shadow_forge）

## 快速判断

- 职责与适用：`shadow_forge_kit` 是可部署物品，部署生成提供 `SHADOWFORGING = 2` 的建筑 `shadow_forge`。站点成品包括绝望石／虚空布相关一批配方以及 [[reference/prefabs/gelblob-storage|恶液储存箱套件]]。[本体接线](../../../raw/current/scripts/prefabs/shadow_forge.lua#L145-L152)、[技术树](../../../raw/current/scripts/tuning.lua#L1462-L1464)、[配方](../../../raw/current/scripts/recipes.lua#L866-L876)
- 优先使用：制作基座套装用远古科技。原版完整远古伪科学站提供 4 级，破损形态提供 2 级。部署包、制作表现与锤毁的共用流程见 [[reference/prefabs/lunar-forge#两座锻造设施的共用流程|辉煌铁匠铺的共用流程]]。[配方](../../../raw/current/scripts/recipes.lua#L811)、[完整站点](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L345-L348)、[破损站点](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L453-L456)、[级别](../../../raw/current/scripts/tuning.lua#L1290-L1296)
- 重要副作用：主模拟成功生成基座后移除套装。本体普通锤毁返噩梦燃料 3、绝望石 1、纯粹恐惧 1。[注册](../../../raw/current/scripts/prefabs/shadow_forge.lua#L177-L179)、[部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L73)、[返料](../../../raw/current/scripts/recipes.lua#L1673)、[[reference/prefabs/lunar-forge#锤击返料|计算入口]]
- 修改边界：活动技术树接在本体的 `prototyper.trees` 上，配方 `station_tag = "shadow_forge"` 对应制作界面的「暗影术」页签。[页签定义](../../../raw/current/scripts/recipes.lua#L28)、[页签名称](../../../raw/current/scripts/languages/chinese_s.po#L431210-L431212)、[界面过滤](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L190-L204)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `shadow_forge` | `Prefab` → 带网络、障碍物物理及地图标记的 `structure`，`prototyper` 与 `shadow_forge` 标签在早退前设置 → 主模拟接原型机与锤击行为 | 暗影术基座。bank/build 为 `shadow_forge`，原型机回调使用 `rifts2/shadow_forge` 声效组。[构造](../../../raw/current/scripts/prefabs/shadow_forge.lua#L105-L152)、[回调](../../../raw/current/scripts/prefabs/shadow_forge.lua#L42-L102) |
| `shadow_forge_kit` | `MakeDeployableKitItem` → `kit` 动画的物品栏套装，按默认包侧组件和部署模式接入 | 暗影术基座套装。只传前六参，包沉底，采用默认间距。见 [[reference/prefabs/lunar-forge#套装制作与部署|两锻造台的部署共性]]。[返回注册](../../../raw/current/scripts/prefabs/shadow_forge.lua#L177-L179)、[库存与部署](../../../raw/current/scripts/prefabutil.lua#L125-L148) |
| `shadow_forge_kit_placer` | `MakePlacer` → `idle` 动画与 `placer` 组件 | 非联网、非存档的放置预览注册。[注册](../../../raw/current/scripts/prefabs/shadow_forge.lua#L179)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L31) |

简中实体名取 `STRINGS.NAMES.SHADOW_FORGE`／`SHADOW_FORGE_KIT`。[译名键](../../../raw/current/scripts/languages/chinese_s.po#L352055-L352062)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 证据与入口 |
| --- | --- | --- |
| `prototyper`、`inspectable` | 主模拟装配 `SHADOW_FORGE` 技术树与启停／制作回调。制作收尾按原型机当时的开关重调开启或关闭回调，接近过渡动画与循环音各按共用规则处理。 | [[reference/components/prototyper#关键接口]]、[[reference/prefabs/lunar-forge#原型机与制作栏|原型机与制作栏]]。[本体接线](../../../raw/current/scripts/prefabs/shadow_forge.lua#L145-L152)、[回调及收尾](../../../raw/current/scripts/prefabs/shadow_forge.lua#L42-L95) |
| `lootdropper`、`workable` | 主模拟锤击工作量初始为 4，锤毁返料，随后生成石质 `collapse_small` 并移除。 | [[reference/components/workable]]、[[reference/components/lootdropper]]。[工作量](../../../raw/current/scripts/prefabs/shadow_forge.lua#L154-L162)、[锤毁](../../../raw/current/scripts/prefabs/shadow_forge.lua#L20-L29) |
| `hauntable`、`lunarhailbuildup` | 本体作祟值为 `HAUNT_TINY`。`MakeSnowCovered` 在主模拟给联网本体间接挂积雹组件。 | [[reference/components/lunarhailbuildup]]、[[reference/components/hauntable]]。[宿主接线](../../../raw/current/scripts/prefabs/shadow_forge.lua#L165-L169)、[积雪](../../../raw/current/scripts/standardcomponents.lua#L850-L863)、[挂载](../../../raw/current/scripts/standardcomponents.lua#L895-L898) |
| 套装 `inspectable`、`inventoryitem`、`deployable`、`hauntable` 与预览 `placer` | 库存组件及默认部署参数由包工厂设置，`inventoryitem` replica 接收间距／模式。另走 `MakeHauntableLaunch` 及本地 `MakePlacer`。 | [[reference/prefabs/lunar-forge#关联机制导航|组成及同步入口]]、[[reference/components/placer]]。[包工厂](../../../raw/current/scripts/prefabutil.lua#L125-L163)、[预览](../../../raw/current/scripts/prefabs/shadow_forge.lua#L177-L179) |

## 常见陷阱与限制

- 暗影术基座套装用噩梦燃料 5、绝望石 2、纯粹恐惧 1，科技 `TECH.ANCIENT_FOUR`。`nounlock` 表示常规制作不会永久学会配方。部署完成后向制作者提供的是 `TECH.SHADOWFORGING_TWO` 对应的另一套技术。[套装配方](../../../raw/current/scripts/recipes.lua#L811)、[学习逻辑](../../../raw/current/scripts/components/builder.lua#L463-L472)、[两类科技常量](../../../raw/current/scripts/constants.lua#L1332-L1335)、[本体技术树](../../../raw/current/scripts/tuning.lua#L1462-L1464)
- 「暗影术」页签与暗影科技分开匹配。暗影术配方 `shadow_forge` 标签用于页签筛选，角色配方可能仍有技能或数量配置，例见沃尔特的暗影弹药。[界面过滤](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L190-L204)、[弹药技能配置](../../../raw/current/scripts/recipes.lua#L230-L231)

## 验证记录

- 2026-11-19，Steam buildid 26474873。核验三个注册、简中名称、套装及成品技术、默认部署和返料、本体回调与组件接线。
- 未覆盖：游戏内视觉与声音、模组改配方或科技后的结果、成品的内部机制。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
