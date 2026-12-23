---
title: "棋形大理石雕像（sculpture_*body）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "采去棋形大理石雕像的外层，再装配同形可疑的大理石。修好后可在满月夜或新月夜摇晃，受采掘时变成对应发条或暗影棋子。"
aliases: ["sculpture_bishopbody", "sculpture_knightbody", "sculpture_rookbody", "sculpture_bishop", "sculpture_knight", "sculpture_rook", "sculpture_bishophead", "sculpture_knighthead", "sculpture_rooknose", "可疑的大理石", "大理石雕像", "棋形大理石雕像", "主教大理石雕像", "骑士大理石雕像", "战车大理石雕像", "大理石雕像怎么修", "大理石雕像满月", "大理石雕像新月", "大理石雕像怎么唤醒"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sculptures.lua", "prefabs/sculpture_pieces.lua", "components/worldstate.lua", "components/repairable.lua", "components/workable.lua", "components/corruption.lua", "components/lootdropper.lua", "stategraphs/SGshadow_chesspieces.lua", "entityscript.lua", "map/tasksets/forest.lua", "map/static_layouts/sculptures_5.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 棋形大理石雕像（sculpture_*body）

## 快速判断

- 先用镐开外层，露出缺件的雕像。搬来同形的可疑的大理石向雕像使用修复。满月夜或新月夜，修好的雕像在清醒且满足条件时摇晃，此时开采会触发变形。[检查和修复](../../../raw/current/scripts/prefabs/sculptures.lua#L44-L104)、[开层](../../../raw/current/scripts/prefabs/sculptures.lua#L111-L128)、[采掘触发](../../../raw/current/scripts/prefabs/sculptures.lua#L7-L13)
- 满月夜摇晃分支通常生成发条棋子，新月夜及受暗影棋子咆哮事件强制触发时生成暗影棋子，并另出两件齿轮。[变形与产物](../../../raw/current/scripts/prefabs/sculptures.lua#L164-L198)、[咆哮接收](../../../raw/current/scripts/prefabs/sculptures.lua#L138-L142)

## 三种棋体与布景注册

| 棋体 | 布景注册 | 状态名与部件 |
|---|---|---|
| `sculpture_bishopbody` | `sculpture_bishop` | 大理石雕像，配主教头 `sculpture_bishophead`。[两构造入口](../../../raw/current/scripts/prefabs/sculptures.lua#L312-L313)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L351810-L351817) |
| `sculpture_knightbody` | `sculpture_knight` | 大理石雕像，配骑士头 `sculpture_knighthead`。[两构造入口](../../../raw/current/scripts/prefabs/sculptures.lua#L310-L311)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L351820-L351827) |
| `sculpture_rookbody` | `sculpture_rook` | 大理石雕像，配战车鼻 `sculpture_rooknose`。[两构造入口](../../../raw/current/scripts/prefabs/sculptures.lua#L308-L309)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L351830-L351837) |

森林生成任务及 `sculptures_5` 等静态布景使用无 `body` 后缀的注册。此构造入口仍创建同一棋体，并立即把实体 prefab 名设为带 `body` 的名字，供显示和之后保存使用。带第二件参数的入口在加载后另尝试把匹配部件投到非 `not_mainland` 区域的可栽植点。直接构造 `body` 入口没有这段布置回调。部件另由 `sculpture_pieces.lua` 创建，是占身体槽可搬的重物。另见 [[reference/prefabs/sculptingtable|陶轮]]及其制作的[[reference/prefabs/chesspiece-sculptures#注册与构造|装饰棋子成品]]。[任务名单](../../../raw/current/scripts/map/tasksets/forest.lua#L42-L44)、[布景例](../../../raw/current/scripts/map/static_layouts/sculptures_5.lua#L69-L91)、[名字设定](../../../raw/current/scripts/prefabs/sculptures.lua#L232-L248)、[名与存档](../../../raw/current/scripts/entityscript.lua#L248-L252)、[设名实现](../../../raw/current/scripts/entityscript.lua#L840-L844)、[部件布点](../../../raw/current/scripts/prefabs/sculptures.lua#L201-L221)、[分流注册](../../../raw/current/scripts/prefabs/sculptures.lua#L283-L299)、[重物和修复材料](../../../raw/current/scripts/prefabs/sculpture_pieces.lua#L60-L75)

## 可疑的大理石部件

三个部件由独立的 `sculpture_pieces.lua` 工厂注册，共用实显「可疑的大理石」。`sculpture_bishophead`、`sculpture_knighthead`、`sculpture_rooknose` 分别配主教、骑士和战车棋体。拾起后占身体槽并降低移速，不能放进容器。交给对应的缺件棋体时才走下文的补件结算。[注册工厂](../../../raw/current/scripts/prefabs/sculpture_pieces.lua#L87-L93)、[重物和材料配置](../../../raw/current/scripts/prefabs/sculpture_pieces.lua#L60-L75)、[主教头](../../../raw/current/scripts/languages/chinese_s.po#L351815-L351817)、[骑士头](../../../raw/current/scripts/languages/chinese_s.po#L351825-L351827)、[战车鼻](../../../raw/current/scripts/languages/chinese_s.po#L351835-L351837)、[匹配条件](../../../raw/current/scripts/prefabs/sculptures.lua#L56-L98)

## 开采、补件和月夜唤醒

1. 初始覆层有 6 点采掘工作量。敲尽会播碎裂声，留下同一个露出缺件的棋体，首次结算固定一块大理石，并另掷基础 50% 的大理石机会。此时才挂 `SCULPTURE` 修复组件。匹配部件通过材料类型和形状前缀检查，消耗后把工作量补至 10，切换完好态并移除原采矿掉落表。[初始与保存](../../../raw/current/scripts/prefabs/sculptures.lua#L267-L279)、[工作量](../../../raw/current/scripts/tuning.lua#L2147-L2148)、[共表](../../../raw/current/scripts/prefabs/sculptures.lua#L1-L5)、[概率表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[开采终点](../../../raw/current/scripts/prefabs/sculptures.lua#L111-L128)、[接收与切态](../../../raw/current/scripts/prefabs/sculptures.lua#L56-L98)、[消耗回调](../../../raw/current/scripts/components/repairable.lua#L153-L182)
2. 修好且剩余工作量大于 6，世界处于满月夜或新月夜、实体清醒并未排变形任务时，棋体开始摇晃。敲一次处于摇晃任务的棋体便尝试唤醒。平常采到余量至多 6 会直接清零，重新露出缺件并在附近放出对应可搬部件。读档按存的工作量选完好、缺件等状态。[摇晃门禁](../../../raw/current/scripts/prefabs/sculptures.lua#L22-L54)、[月夜标记](../../../raw/current/scripts/components/worldstate.lua#L72-L93)、[受击分支](../../../raw/current/scripts/prefabs/sculptures.lua#L7-L20)、[采掘完成检查](../../../raw/current/scripts/components/workable.lua#L145-L166)、[放回部件和读档](../../../raw/current/scripts/prefabs/sculptures.lua#L111-L136)、[月夜监听](../../../raw/current/scripts/prefabs/sculptures.lua#L283-L292)
3. `shadowchessroar` 对已修好且余量大于 6 的棋体也可强制暗影变形，例如附近暗影棋子发事件，或由腐化杖对命中对象派发。每次成功变形都解锁对应棋子并掉一张草图，禁用原棋体的采掘并让它消散。新棋子原位出现，两件齿轮只走暗影分支。[事件门禁](../../../raw/current/scripts/prefabs/sculptures.lua#L138-L142)、[暗影棋子事件](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L74-L86)、[腐化杖分支](../../../raw/current/scripts/components/corruption.lua#L153-L158)、[变形](../../../raw/current/scripts/prefabs/sculptures.lua#L164-L198) 另见 [[reference/prefabs/sketches|雕塑草图]]。

## 验证记录

- 以 Steam build 26474873 核对三棋体和三布景入口、简中覆盖、采掘补件与月夜变形。
- 未覆盖陶轮制作棋子的战斗派生、各自然布景生成率或联机实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
