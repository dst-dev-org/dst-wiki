---
title: "棕榈松果树鳞片（palmcone_scale）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "高大的棕榈松果树和海盗藏宝点提供棕榈松果树鳞片，可用于大炮套装、码头套装和火源。"
aliases: ["palmcone_scale", "棕榈松果树鳞片", "Palmcone Scale", "棕榈鳞片", "大炮套装材料", "码头套装材料"]
tags: [prefab, item, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/palmcone_scale.lua", "prefabs/palmconetree.lua", "prefabs/pinecone.lua", "components/piratespawner.lua", "prefabs/pirate_stash.lua", "components/stackable.lua", "components/lootdropper.lua", "components/fueled.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 棕榈松果树鳞片（palmcone_scale）

## 快速判断

- 职责与适用：可拾取、漂浮和堆叠的航海建材，官方简中名为「棕榈松果树鳞片」。播种用同树出产的 `palmcone_seed`，见 [[reference/prefabs/tree-seeds]]。[构造](../../../raw/current/scripts/prefabs/palmcone_scale.lua#L13-L42)、[树芽注册](../../../raw/current/scripts/prefabs/pinecone.lua#L137)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L349510-L349512)
- 优先使用：查掉落先看棕榈松果树的高大阶段表与海盗藏宝点的初始化；大炮套装用 4 片，码头套装用 1 片。[树掉落](../../../raw/current/scripts/prefabs/palmconetree.lua#L63-L71)、[藏宝初始化](../../../raw/current/scripts/components/piratespawner.lua#L553-L566)、[配方](../../../raw/current/scripts/recipes.lua#L629-L636)
- 重要副作用：默认 20 一叠，燃料值 45，单独点燃的配置时长为 15 秒。火源按自己的燃料倍率结算，湿度等会改变实得燃料。[物品配置](../../../raw/current/scripts/prefabs/palmcone_scale.lua#L27-L40)、[堆叠默认](../../../raw/current/scripts/components/stackable.lua#L23-L34)、[堆叠常量](../../../raw/current/scripts/tuning.lua#L82)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1684-L1692)、[燃料结算](../../../raw/current/scripts/components/fueled.lua#L197-L212)
- 修改边界：构造只负责物品行为；掉落数量在产出方控制，用量在各配方中控制。[构造](../../../raw/current/scripts/prefabs/palmcone_scale.lua#L21-L42)、[高大阶段表](../../../raw/current/scripts/prefabs/palmconetree.lua#L63-L71)、[配方](../../../raw/current/scripts/recipes.lua#L629-L636)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `palmcone_scale` | `fn` 两端先组物品物理和 `med` 漂浮，主模拟分支挂 `inventoryitem`、`stackable`、`inspectable`、`tradable`、`fuel`，并接入小物件燃烧、蔓延及作祟弹起（不点燃） | `stackable` 采用组件默认上限；构造无 `deployable`。 [构造](../../../raw/current/scripts/prefabs/palmcone_scale.lua#L6-L42)、[注册](../../../raw/current/scripts/prefabs/palmcone_scale.lua#L45)、[堆叠组件](../../../raw/current/scripts/components/stackable.lua#L23-L34) |

## 关联机制导航

| 来源或用途 | 成立条件及数量 | 证据 |
|---|---|---|
| 棕榈松果树 | 高大阶段绑定 `palmconetree_tall` 表，砍倒调用 `DropLoot`；表内两条 1.0 鳞片项给两片。挖树桩给木头，烧毁态另换掉落表 | [高大掉落与配置](../../../raw/current/scripts/prefabs/palmconetree.lua#L63-L75)、[阶段绑定](../../../raw/current/scripts/prefabs/palmconetree.lua#L379-L387)、[砍倒](../../../raw/current/scripts/prefabs/palmconetree.lua#L233-L240)、[挖树桩](../../../raw/current/scripts/prefabs/palmconetree.lua#L165-L173)、[烧毁时换表](../../../raw/current/scripts/prefabs/palmconetree.lua#L104-L111)、[1.0 处理](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) |
| 海盗藏宝点 | 创建新的 `pirate_stash` 时生成 2–4 片并送进同一藏宝点；挖开才把其中物品排队抛出 | [创建](../../../raw/current/scripts/components/piratespawner.lua#L621-L629)、[生成数量](../../../raw/current/scripts/components/piratespawner.lua#L553-L566)、[送入藏宝点](../../../raw/current/scripts/components/piratespawner.lua#L30-L49)、[抛出](../../../raw/current/scripts/prefabs/pirate_stash.lua#L21-L45)、[挖开](../../../raw/current/scripts/prefabs/pirate_stash.lua#L50-L63)。见 [[reference/prefabs/pirate_stash]] |
| 大炮与码头套装 | 两条 `TECH.LOST` 制作配方分别消耗 4 片和 1 片，码头套装一次给 4 件；船炮、猴子桨另有含鳞片的拆解定义 | [制作配方](../../../raw/current/scripts/recipes.lua#L629-L636)、[船炮拆解定义](../../../raw/current/scripts/recipes.lua#L1670)、[猴子桨拆解定义](../../../raw/current/scripts/recipes.lua#L1692)。船炮见 [[reference/prefabs/boat-cannon]] |

## 验证记录

- 源码审阅：Steam buildid 26797476，核对注册、译名、堆叠与燃料配置、产出和配方。
- 未覆盖：绿杖拆解时的实得数量、不同火源的实得燃料、海盗偷取后其它入藏路径。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/base-and-mineral-materials-index|基础与矿物材料]]。
