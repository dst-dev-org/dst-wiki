---
title: "瓦格斯塔夫竞技场无人机装配点（wagdrone_spot_marker）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查地表竞技场首次施工的主模拟落点，瓦格斯塔夫如何把最近落点替换为螨地爬或黄莺，以及完工检查如何读取在册落点。"
aliases: ["wagdrone_spot_marker", "瓦格斯塔夫竞技场无人机装配点", "瓦格斯塔夫无人机机位", "竞技场无人机落点"]
tags: [prefab, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagdrone_spot_marker.lua", "prefabs/forest.lua", "components/wagpunk_arena_manager.lua", "prefabs/wagstaff_npc.lua", "brains/wagstaff_npcbrain.lua", "prefabs/gestalt_cage.lua", "prefabs/wagboss_robot_constructionsite.lua", "mainfunctions.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 瓦格斯塔夫竞技场无人机装配点（wagdrone_spot_marker）

## 快速判断

- `wagdrone_spot_marker` 是由地表世界的竞技场管理器登记的主模拟固定落点。瓦格斯塔夫持一、二级装载笼时，用最近的在册落点装配对应无人机。 [世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L717-L719) [落点选择](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L548-L571) [实验结算](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L121-L144)
- 永久击败前的施工分支在没有在册无人机时尝试生成这套落点。玩家用装载笼自行部署时，查询的是 `gestalt_cage_filled_placerindicator` 的标签。 [施工](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1128-L1146) [玩家放置](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L346-L364)

## 注册与构造

| 注册名 | 工厂与端分界 | 位置／所有关系 |
|---|---|---|
| `wagdrone_spot_marker` | `fn` 创建 `Transform`，加 `CLASSIFIED`。工厂没有 `Network`，客户端误生成时零延迟自删。 | 字面注册。管理器将合格实例写入 `arenaentities` 和 `arenaprefabcounts`，生成与登记函数不设父接或玩家 target。 [构造及注册](../../../raw/current/scripts/prefabs/wagdrone_spot_marker.lua#L1-L18) [登记与生成](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L502-L537) |

此内部注册在简中 `STRINGS.NAMES` 精确键未命中。页面标题为用途描述，产物 `wagdrone_rolling` 与 `wagdrone_flying` 分别用「螨地爬」和「黄莺」。 [黄莺](../../../raw/current/scripts/languages/chinese_s.po#L354230-L354232) [螨地爬](../../../raw/current/scripts/languages/chinese_s.po#L354240-L354242)

## 施工生成、替换和清理

1. 地表 `forest` 在 `master_postinit` 挂 `wagpunk_arena_manager`。进入 `CONSTRUCT` 检查时，已施工完成会转 `LEVER`，已有永久击败记录走战争瓦器人的施工预览。其余情况下若 `wagdrones` 表为空则尝试生成落点。只要该 Prefab 已有登记，`TryToSpawnArenaEntities` 就跳过这一次同类生成。布局给六个相对坐标，经场地旋转后以记录下的隐士蜂箱地皮中心为基准平移，调用 `validspotfn_clearthisarea` 清出位置后设坐标与朝向。 [主模拟宿主](../../../raw/current/scripts/prefabs/forest.lua#L642) [装配](../../../raw/current/scripts/prefabs/forest.lua#L717-L719) [六个相对坐标](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L145-L152) [旋转布局](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L335-L343) [布点基准](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L379-L382) [施工条件](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1128-L1146) [动态生成](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L514-L537) [清场回调](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L465-L468)
2. `wagstaff_npc_wagpunk_arena` 在主模拟接 `wagstaff_npcbrain`。NPC 取第一件物品，若为装载笼则向管理器查询目标。`gestalt_cage_filled1`／`gestalt_cage_filled2` 从在册落点选与 NPC 距离平方最小的实例，靠近到交互距离后才开始实验。三级装载笼查询尚未入槽的首领机体。收件条件与三级实验见 [[reference/prefabs/runtime-wagstaff-npcs#竞技场交易改写与装笼|竞技场交易、改写与装笼]]。 [竞技场注册](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1766) [Brain 接线](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1439-L1447) [目标查询](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L548-L571) [靠近和实验](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L195-L215)
3. 实验结束时再检查笼和落点仍有效、笼仍由 NPC 持有。一级和二级装载笼分别调用 `ReplacePrefab`，在原世界坐标生成螨地爬或黄莺并移除落点，再登记成品。成功后消耗笼，向世界发 `ms_wagpunk_constructrobot` 触发施工完成检查。仍有落点或玩家部署指示器时，检查会保持未完成。 [实验与替换](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L121-L144) [替换实现](../../../raw/current/scripts/mainfunctions.lua#L439-L448) [消耗与通知](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L156-L167) [事件接线](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1855-L1857) [完工门禁](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L810-L835)
4. 落点自身的 `onremove` 通知触发管理器注销实体及递减按 Prefab 的计数。`LEVER` 布置分支还会显式移除残留落点。落点沿用 `EntityScript` 的 `persists = true` 初值，管理器存档记录仍持久的在册实体 GUID，加载后用 `newents` 中找回的实例重新登记。 [注销](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L492-L508) [清理](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1153-L1160) [持久化初值](../../../raw/current/scripts/entityscript.lua#L215-L224) [在册存档](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1549-L1560) [加载后登记](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1670-L1677)

## 关联机制导航

| 对象 | 本 Prefab 的接入 | 入口及证据 |
|---|---|---|
| `wagpunk_arena_manager` | 地表主模拟管理布点、近点选择、落点数及完工门禁。未填装的 `wagdrone_spot_marker` 和 `gestalt_cage_filled_placerindicator` 都计入 `NeedsMoreWagdrones()`。 | [[reference/components/wagpunk_arena_manager#关键流程]]。 [主模拟断言](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L169-L174) [剩余落点判断](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L983-L985) |
| `gestalt_cage_filled_placerindicator` 与装载笼 | 部署指示器与装配点共用布局坐标。重复施工的首领建成事件在仍无在册无人机时生成部署指示器，玩家使用一级／二级装载笼时查该指示器。 | [[reference/prefabs/gestalt-cage]]。 [布局复用](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L160) [建成通知](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L13-L18) [事件读端](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1862-L1867) [玩家验证与施工](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L346-L364) |
| `wagdrone_rolling`、`wagdrone_flying` 与 `wagboss_robot` | 地表施工按对应装载笼替换装配点或为首领机体入槽。无人机成品和首领机体分别登记。 | [[reference/prefabs/wagdrone]]、[[reference/prefabs/wagboss_robot]]。 [无人机登记](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L125-L144) [首领机体接线](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1142-L1145) |

## 验证记录

- 源码审阅覆盖注册、六个布局点、竞技场生成门禁、NPC 选择与替换、玩家部署分界、清理及管理器存档登记。内部注册的简中精确键未命中。
- 待核范围包括清场函数涉及的对象、施工点外其他竞技场阶段、已登记无人机的战斗状态。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
