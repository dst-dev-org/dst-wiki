---
title: "什锦干果与华夫饼（trailmix、waffles）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "什锦干果点名桦栗果与浆果，要求种子值和果值各至少 1，并排除肉、菜、蛋及乳制品值。华夫饼点名黄油与浆果，并要求有蛋值。两道基础菜登记到三种锅具，调味变体由便携香料站制作。"
aliases: [trailmix, trailmix_spice_garlic, trailmix_spice_sugar, trailmix_spice_chili, trailmix_spice_salt, waffles, waffles_spice_garlic, waffles_spice_sugar, waffles_spice_chili, waffles_spice_salt, 什锦干果, 华夫饼, 桦栗果入锅, 黄油入锅]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 什锦干果与华夫饼（trailmix、waffles）

## 快速判断

- 什锦干果须有生或熟桦栗果、四种生熟浆果之一，种子值、果值分别至少 1，并排除肉值、菜值、蛋值及乳制品值。[什锦干果测试](../../../raw/current/scripts/preparedfoods.lua#L411-L423)
- 华夫饼须有黄油、四种生熟浆果之一和蛋值。挑选黄油与浆果时，以配方点名的 Prefab 键为准。只提供乳制品值或果值的替代投料无法通过相应的键检查。[华夫饼测试](../../../raw/current/scripts/preparedfoods.lua#L294-L306)
- 两道菜的优先级均为 10。华夫饼所需的黄油会带来乳制品值，蛋值也会使什锦干果测试失败。普通、便携和档案馆烹饪锅均登记这两道菜。[两菜数据](../../../raw/current/scripts/preparedfoods.lua#L294-L306)、[排除条件](../../../raw/current/scripts/preparedfoods.lua#L411-L423)、[黄油标签值](../../../raw/current/scripts/cooking.lua#L133)、[分锅登记](../../../raw/current/scripts/cooking.lua#L189-L198)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `trailmix` | `trailmix_spice_garlic`、`trailmix_spice_sugar`、`trailmix_spice_chili`、`trailmix_spice_salt` | [什锦干果](../../../raw/current/scripts/languages/chinese_s.po#L353310-L353312) |
| `waffles` | `waffles_spice_garlic`、`waffles_spice_sugar`、`waffles_spice_chili`、`waffles_spice_salt` | [华夫饼](../../../raw/current/scripts/languages/chinese_s.po#L354180-L354182) |

基础表将键写入 `data.name`，调味表由基础键和小写调味键拼接新名，并将配方登记到便携香料站。共用工厂返回 `Prefab(data.name, ...)`，主模拟侧按数据装配库存、食用和腐败组件。调味成品的基本显示名由基础名填入对应简中模板，例如 `waffles_spice_salt` 显示「咸的华夫饼」。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四调味键与派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[香料站分表](../../../raw/current/scripts/cooking.lua#L205-L208)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[取名回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

浆果键是 `berries`、`berries_cooked`、`berries_juicy`、`berries_juicy_cooked`，每份都提供 0.5 果值。食材登记按生熟键读取及累计标签值。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L64)、[浆果果值](../../../raw/current/scripts/cooking.lua#L92-L93)、[标签累计](../../../raw/current/scripts/cooking.lua#L217-L231)

| 成品 | 候选条件 | 优先级 | 三维（生命／饥饿／理智） | 基础保质 |
|---|---|---|---|---|
| 什锦干果 | 有 `acorn` 或 `acorn_cooked`，且有上述任一浆果键，`seed ≥ 1`、`fruit ≥ 1`，无 `meat`、`veggie`、`egg`、`dairy` | 10 | +30／+12.5／+5 | 15 天 |
| 华夫饼 | 有 `butter` 和上述任一浆果键，且有 `egg` | 10 | +60／+37.5／+5 | 6 天 |

两菜均为 `FOODTYPE.VEGGIE`，`cooktime = 0.5`，计时另乘锅具倍率。基础版本均未设腹温，辣味变体由共用规则填入 +40、15 秒与 `nochill`，温度结算按食用者的组件和温度分支生效。[华夫饼数据](../../../raw/current/scripts/preparedfoods.lua#L294-L306)、[什锦干果数据](../../../raw/current/scripts/preparedfoods.lua#L411-L423)、[三维常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[饥饿常量](../../../raw/current/scripts/tuning.lua#L2068-L2074)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[辣味改写](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[腹温常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[食用结算](../../../raw/current/scripts/components/edible.lua#L188-L208)

- **桦栗果点名与果值凑量。** 生或熟桦栗果各给 1 种子值，一份即够这道菜的种子阈值。单份浆果只有 0.5 果值，须有额外投料补足。食谱卡的两份烤桦栗果加两份浆果会同时命中什锦干果和[[reference/prefabs/crockpot-jam-and-fruit-medley#配方与基础收益|果酱]]，优先级 10 的什锦干果会压过优先级 0 的果酱。[种子值](../../../raw/current/scripts/cooking.lua#L143-L144)、[浆果值](../../../raw/current/scripts/cooking.lua#L92-L93)、[测试与食谱卡](../../../raw/current/scripts/preparedfoods.lua#L411-L423)、[果酱测试和优先级](../../../raw/current/scripts/preparedfoods.lua#L252-L263)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **华夫饼使用蛋值。** 鸟蛋生熟都给 1 蛋值，高脚鸟蛋生熟都给 4。黄油、浆果、高脚鸟蛋和树枝会同时命中华夫饼与要求蛋值至少 3 的 [[reference/prefabs/crockpot-egg-dishes#配方与基础收益|普通煎蛋]]（`justeggs`），华夫饼的优先级 10 高于普通煎蛋的 0。树枝的不可食值允许通过华夫饼自身测试。[生熟值展开](../../../raw/current/scripts/cooking.lua#L46-L64)、[蛋值、黄油与树枝](../../../raw/current/scripts/cooking.lua#L128-L134)、[华夫饼测试](../../../raw/current/scripts/preparedfoods.lua#L294-L306)、[蛋食测试](../../../raw/current/scripts/preparedfoods.lua#L991-L1004)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 桦栗果、浆果 | 什锦干果读取两类实际注册键，华夫饼复用相同浆果键 | [[reference/prefabs/acorn|桦栗果]]、[[reference/prefabs/wild-berries|生熟浆果]] |
| 黄油、鸟蛋与高脚鸟蛋 | 华夫饼指定黄油，按蛋值接受不同蛋食材 | [[reference/prefabs/butter#烹饪用途|黄油入锅]]、[[reference/prefabs/bird-egg|鸟蛋]]、[[reference/prefabs/tallbird-egg|高脚鸟蛋]] |
| 锅料理共用逻辑 | 三种锅的候选筛选、鲜度与变体构造 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅（2026-11-20，Steam build 26474873）覆盖基础与调味注册、简中命名、精确投料与标签值、候选竞争、基础收益与保质、辣味腹温。
- 四槽投料组合、全部食者修正和客户端显示实况未逐一核验。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
