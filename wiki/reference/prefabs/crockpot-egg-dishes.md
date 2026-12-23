---
title: "普通煎蛋与苏格兰高鸟蛋（justeggs、talleggs）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "普通煎蛋累计蛋值，门槛为 3。苏格兰高鸟蛋点名生高脚鸟蛋，并要求至少 1 菜值，优先级高于普通煎蛋。两道基础菜登记到普通、便携与档案馆烹饪锅，调味变体由便携香料站制作。"
aliases: [justeggs, justeggs_spice_garlic, justeggs_spice_sugar, justeggs_spice_chili, justeggs_spice_salt, talleggs, talleggs_spice_garlic, talleggs_spice_sugar, talleggs_spice_chili, talleggs_spice_salt, 普通煎蛋, 苏格兰高鸟蛋, 高脚鸟蛋入锅, 蛋值]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 普通煎蛋与苏格兰高鸟蛋（justeggs、talleggs）

## 快速判断

- 普通煎蛋 `justeggs` 的候选门槛为蛋值至少 3。生熟高脚鸟蛋每件 4 蛋值，单件便达到该门槛。配方的优先级是 0，其余投料可能使更高优先级的菜通过测试。[普通煎蛋测试](../../../raw/current/scripts/preparedfoods.lua#L991-L1004)、[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L64)、[蛋值](../../../raw/current/scripts/cooking.lua#L128-L130)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 苏格兰高鸟蛋 `talleggs` 须有生高脚鸟蛋 `tallbirdegg` 和至少 1 菜值。煎高脚鸟蛋 `tallbirdegg_cooked` 保留 4 蛋值，但无法满足生蛋名称检查。[苏格兰高鸟蛋测试](../../../raw/current/scripts/preparedfoods.lua#L1021-L1033)、[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L64)、[高脚鸟蛋值](../../../raw/current/scripts/cooking.lua#L129)
- 普通、便携与档案馆烹饪锅均登记两道基础菜。两道都是肉类成品 `FOODTYPE.MEAT`，从食谱数据配置到 `edible.foodtype`。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[普通煎蛋数据](../../../raw/current/scripts/preparedfoods.lua#L991-L1004)、[苏格兰高鸟蛋数据](../../../raw/current/scripts/preparedfoods.lua#L1021-L1033)、[成品食物类型](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `justeggs` | `justeggs_spice_garlic`、`justeggs_spice_sugar`、`justeggs_spice_chili`、`justeggs_spice_salt` | [普通煎蛋](../../../raw/current/scripts/languages/chinese_s.po#L346944-L346947) |
| `talleggs` | `talleggs_spice_garlic`、`talleggs_spice_sugar`、`talleggs_spice_chili`、`talleggs_spice_salt` | [苏格兰高鸟蛋](../../../raw/current/scripts/languages/chinese_s.po#L353059-L353062) |

基础表将键写为 `data.name`，派生表将基础键与四个小写调味键拼接，分别经共用工厂返回 `Prefab(data.name, ...)`。网络实例完成通用设置后，主模拟添加 `edible`、`inventoryitem`、`stackable` 和有保质期的 `perishable`。两道菜的基础数据均用 `cook_pot_food11`，调味成品按基础键取简中名并套调味显示模板。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四调味及派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂与加载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟初始化](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[成品数据](../../../raw/current/scripts/preparedfoods.lua#L991-L1004)与[苏格兰高鸟蛋配置](../../../raw/current/scripts/preparedfoods.lua#L1021-L1033)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)与[接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[取基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

| 成品 | 候选条件 | 优先级 | 三维（生命／饥饿／理智） | 基础保质 | `cooktime` |
|---|---|---|---|---|---|
| 普通煎蛋 | `egg ≥ 3` | 0 | +3／+50／+5 | 10 天 | 0.5 |
| 苏格兰高鸟蛋 | 有 `tallbirdegg` 且 `veggie ≥ 1` | 10 | +60／+150／+5 | 15 天 | 2 |

`cooktime` 参与锅具计时计算。生熟鸟蛋各给 1 蛋值，生熟高脚鸟蛋各给 4；表内条件按食材注册键与 `tags` 累加结果结算。两道基础菜均未配置腹温，辣味变体补 +40 的腹内温差、15 秒和 `nochill`，具体结算沿用共用规则。[普通煎蛋配置](../../../raw/current/scripts/preparedfoods.lua#L991-L1004)、[苏格兰高鸟蛋配置](../../../raw/current/scripts/preparedfoods.lua#L1021-L1033)、[蛋值与熟品](../../../raw/current/scripts/cooking.lua#L46-L64)及[食材登记](../../../raw/current/scripts/cooking.lua#L128-L130)、[计数与标签累计](../../../raw/current/scripts/cooking.lua#L217-L231)、[生命与理智](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[饥饿](../../../raw/current/scripts/tuning.lua#L2068-L2075)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[辣味分支](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[腹温常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[进食腹温](../../../raw/current/scripts/components/edible.lua#L188-L208)

- **生熟替换会改变候选。** 生高脚鸟蛋、胡萝卜和两块冰同时满足两种蛋食与早餐锅的测试。三道菜中，苏格兰高鸟蛋优先级 10，高于早餐锅的 1 与普通煎蛋的 0。换煎高脚鸟蛋后，普通煎蛋和早餐锅仍满足测试，苏格兰高鸟蛋因名称条件失败而退出。[胡萝卜、蛋和冰的标签](../../../raw/current/scripts/cooking.lua#L100-L101)、[高脚鸟蛋](../../../raw/current/scripts/cooking.lua#L128-L130)、[冰块](../../../raw/current/scripts/cooking.lua#L137)、[三道条件](../../../raw/current/scripts/preparedfoods.lua#L991-L1033)、[筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **蛋值达标仍可能选到华夫饼。** 黄油、浆果、高脚鸟蛋和树枝同时通过普通煎蛋与华夫饼的测试，华夫饼的优先级 10 会先淘汰普通煎蛋。普通煎蛋的测试不排除树枝带来的不可食值，整锅结果仍由同锅全部命中的配方决定。[蛋、黄油和树枝](../../../raw/current/scripts/cooking.lua#L128-L134)、[华夫饼测试](../../../raw/current/scripts/preparedfoods.lua#L294-L306)、[普通煎蛋测试](../../../raw/current/scripts/preparedfoods.lua#L991-L1004)、[筛选和抽取](../../../raw/current/scripts/cooking.lua#L238-L284)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 鸟蛋、高脚鸟蛋 | 普通煎蛋累计蛋值，苏格兰高鸟蛋点名完整生蛋 | [[reference/prefabs/bird-egg|鸟蛋]]、[[reference/prefabs/tallbird-egg#获得路径|高脚鸟蛋]] |
| 早餐锅、华夫饼 | 同样消费蛋值，成品取决于各自条件及优先级 | [[reference/prefabs/crockpot-guacamole-and-veggie-omlet|早餐锅]]、[[reference/prefabs/crockpot-trail-mix-and-waffles|华夫饼]] |
| 锅料理共用逻辑 | 成品共同挂载、保质、调味与分锅登记 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅覆盖两道基础菜和调味注册、简中名、配方和生熟蛋值、候选反例、基础收益、保质与辣味腹温，Steam build 26474873。
- 未穷举四槽配方、角色食性修正或客户端显示。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
