---
title: "寄居蟹隐士的岛心、水芽球与钓位标记"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "隐士岛三种非联网定位实体的布局、消费和迁居。岛心供隐士行为与岛屿朝向计算使用，水芽球标记供补种使用，钓位用于选鱼和装饰评分。"
aliases: [hermitcrab_marker, hermitcrab_lure_marker, hermitcrab_marker_fishing, 隐士岛标记, 珍珠岛心, 食人花生成点, 水芽球生成点, 隐士钓鱼点]
tags: [prefab, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, brains/hermitcrabbrain.lua, components/hermitcrab_relocation_manager.lua, components/oceanfishingrod.lua, components/pearldecorationscore.lua, components/wagpunk_arena_manager.lua, components/worldstate.lua, gamelogic.lua, languages/chinese_s.po, mainfunctions.lua, map/layouts.lua, map/ocean_retrofit_island.lua, map/rooms/forest/terrain_ocean.lua, map/static_layouts/hermitcrab_01.lua, prefablist.lua, prefabs/hermitcrab.lua, prefabs/hermitcrab_relocation_kit.lua, stategraphs/SGhermitcrab.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 寄居蟹隐士的岛心、水芽球与钓位标记

## 快速判断

- 隐士岛静态布局布置 1 个岛心、1 个水芽球标记和 16 个钓位。三种实体均只有定位用的 `Transform` 和检索标签。迁居移动原实体，套装在带 `forest` 标签的世界另外创建水芽球点和钓位预览。[岛屿布局](../../../raw/current/scripts/map/layouts.lua#L1117-L1121)、[共同构造](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2126-L2173)、[迁居匹配](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L286-L331)、[预览工厂](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L326-L353)
- 用岛心查隐士的岛内行为和齿轮场布局朝向。补种水芽球和选钓位分别用自己的标记，隐士从已取得的岛心向外找它们。[取得岛心](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2084-L2091)、[补种](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1681-L1701)、[选钓位](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L370-L399)、[布局定向](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L356-L383)

## 注册与构造

`hermitcrab.lua` 由加载表直接载入。三个工厂都添加 `NOBLOCK`、`NOCLICK` 和各自的同名标签，无联网、动画或地图图标组件，并向世界推送 `ms_register_pearl_entity`。三个标记无独立简中名称，表中按用途描述。宿主通常显示「寄居蟹隐士」，达到高好感加上 `highfriendlevel` 标签后显示「珍珠」。水芽球标记所生成的 `lureplant` 显示「食人花」。[加载](../../../raw/current/scripts/prefablist.lua#L555)、[构造与注册](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2126-L2178)、[名称回调](../../../raw/current/scripts/prefabs/hermitcrab.lua#L74-L77)、[标记高好感](../../../raw/current/scripts/prefabs/hermitcrab.lua#L770-L775)、[隐士译名](../../../raw/current/scripts/languages/chinese_s.po#L346530-L346532)、[珍珠译名](../../../raw/current/scripts/languages/chinese_s.po#L346595-L346597)、[食人花译名](../../../raw/current/scripts/languages/chinese_s.po#L347705-L347707)

| 注册名 | 布局位置与注册 | 消费者 |
|---|---|---|
| `hermitcrab_marker` | 岛心 1 个；`markerfn` 另推送 `ms_register_hermitcrab_marker`。[布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L341-L350)、[工厂](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2126-L2140)、[注册](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2176) | 隐士在初始化的 0 秒任务里半径查找，将它保存为 `CHEVO_marker`。齿轮场管理器在缺少已有角度时用岛心到隐士蜜蜂箱的方向算初始朝向，以蜂箱所在格中心为坐标基准。[隐士查找](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2084-L2091)、[场地计算](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L356-L383) |
| `hermitcrab_lure_marker` | 水芽球位置 1 个，由 `luremarkerfn` 构造。[布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L917-L922)、[工厂](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2159-L2173)、[注册](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2177) | 世界状态 `isspring` 在进出春季时都会变更。回调检查清理任务未完成、有岛心且半径内无 `lureplant`，再在查到的首个标记处生成食人花并入 `spawn` 状态。[状态分发](../../../raw/current/scripts/components/worldstate.lua#L24-L35)、[监听](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2053)、[生成条件](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1681-L1701) |
| `hermitcrab_marker_fishing` | 沿岸钓位 16 个，由 `markerfishingfn` 构造。[布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L616-L791)、[工厂](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2143-L2157)、[注册](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2178) | 隐士未持伞且居住区合适时，按各钓位半径 8 内同时带 `oceanfish`、`oceanfishable` 且无 `INLIMBO` 标签的鱼计数。最高且非零的钓位成为抛竿候选瞄点，平手保留遍历中先遇到的点。装饰评分独立检查海洋判定，非海洋的每个钓位扣 4 分。[择鱼](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L370-L399)、[取钓位](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L367-L374)、[评分](../../../raw/current/scripts/components/pearldecorationscore.lua#L572-L575)、[分值](../../../raw/current/scripts/tuning.lua#L9264) |

## 关联机制导航

| 对象 | 接入与边界 | 入口 |
|---|---|---|
| 地表生成／旧档补岛 | 地表海区配置布置 `HermitcrabIsland`，旧档海洋补齐逻辑也尝试放同一布局。实体存档记录按 prefab 键实例化。布局中的实体位置与迁居套装预览各用自己的数据。 | [布点](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L73-L78)、[布局注册](../../../raw/current/scripts/map/layouts.lua#L1117-L1121)、[补岛](../../../raw/current/scripts/map/ocean_retrofit_island.lua#L272-L278)、[世界实例化](../../../raw/current/scripts/gamelogic.lua#L613-L620)、[记录生成](../../../raw/current/scripts/mainfunctions.lua#L464-L474) |
| 迁居及移除 | 三种标记进入管理器的实体集合，按 prefab 匹配目标位置。移除标记会从集合注销；移除岛心还会清理隐士的引用及已登记的齿轮场引用。 | [迁居匹配](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L286-L331)、[监听注册](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L476-L477)、[集合清理](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L460-L466)、[隐士引用](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2086-L2091)、[齿轮场登记与清理](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1701-L1716)、[[reference/prefabs/hermitcrab-relocation-kit]] |
| 迁居套装预览 | 仅带 `forest` 标签的世界读取预览配置并给水芽球位置和钓位创建 `reticuleaoe` 视觉实体。岛心不配置该视觉。 | [视觉配置](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L64-L69)、[预览对象](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L296-L314)、[世界门禁与创建](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L326-L353) |
| 抛竿结算 | 行为树在未警戒、未钓鱼、未繁忙且无行走目的地的分支尝试钓鱼，将选中钓位的位置传给 `BufferedAction`。抛竿状态在第 13 帧执行动作，动作需有效鱼竿组件。鱼竿按距离上限、随机距离精度和角度偏差重算投射目标后发射。 | [候选门禁](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L733-L742)、[状态入口](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L205)、[动作帧](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L3342-L3359)、[动作执行](../../../raw/current/scripts/actions.lua#L1399-L1406)、[重算](../../../raw/current/scripts/components/oceanfishingrod.lua#L153-L176)、[发射](../../../raw/current/scripts/components/oceanfishingrod.lua#L77-L92) |

## 常见陷阱与限制

- 额外布置岛心时要顾及齿轮场的单一登记约束。已应用朝向变换时跳过新登记；此前已有岛心时会报错并置失败标志。[单一登记约束](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1704-L1715)

## 验证记录

- 源码审阅（Steam build 26797476）覆盖三个注册、静态布局、旧档补岛入口、隐士取点、迁居集合与预览。
- 未覆盖全部存档补图条件、客户端预览的实显效果及蓝图全部部署冲突。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
