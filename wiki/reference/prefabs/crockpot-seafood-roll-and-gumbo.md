---
title: "加州卷与海鲜浓汤（californiaroll、seafoodgumbo）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "加州卷按三种海带叶名称合计恰好两份并查鱼类值至少 1；海鲜浓汤只查鱼类值严格大于 2。两菜基础保质 10 日，成品食性为 MEAT。"
aliases: [californiaroll, californiaroll_spice_garlic, californiaroll_spice_sugar, californiaroll_spice_chili, californiaroll_spice_salt, seafoodgumbo, seafoodgumbo_spice_garlic, seafoodgumbo_spice_sugar, seafoodgumbo_spice_chili, seafoodgumbo_spice_salt, 加州卷, 海鲜浓汤]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, cooking.lua, languages/chinese_s.po, prefabs/oceanfishdef.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 加州卷与海鲜浓汤（californiaroll、seafoodgumbo）

## 快速判断

- 加州卷合计生、熟、干海带叶，要求恰好 2 份，另需至少 1 点鱼类值，优先级 20。海鲜浓汤只在鱼类值严格大于 2 时进入候选，优先级 10。先核配料门槛，再比同锅候选。[加州卷](../../../raw/current/scripts/preparedfoods.lua#L632-L645)、[海鲜浓汤](../../../raw/current/scripts/preparedfoods.lua#L648-L659)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 两菜成品均为 `FOODTYPE.MEAT`，基础饥饿 37.5、保质 10 个游戏日。海鲜浓汤基础生命和理智比加州卷各多 20 和 10；加州卷的烹饪时间系数为 0.5，浓汤为 1。[加州卷字段](../../../raw/current/scripts/preparedfoods.lua#L635-L645)、[海鲜浓汤字段](../../../raw/current/scripts/preparedfoods.lua#L651-L659)、[数值](../../../raw/current/scripts/tuning.lua#L2031-L2073)、[计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

## 注册与构造

| 基础名与实际注册族 | 原版数据与名称 |
|---|---|
| 加州卷 `californiaroll`、`californiaroll_spice_garlic`、`californiaroll_spice_sugar`、`californiaroll_spice_chili`、`californiaroll_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L632-L645)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L342810-L342812) |
| 海鲜浓汤 `seafoodgumbo`、`seafoodgumbo_spice_garlic`、`seafoodgumbo_spice_sugar`、`seafoodgumbo_spice_chili`、`seafoodgumbo_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L648-L659)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L351855-L351857) |

基础表把键赋给 `name`，调味表派生四种后缀，再由 `Prefab(data.name, …)` 注册。调味版用 `SPICE_*_FOOD` 模板代入基础菜名，如「蒜香加州卷」和「咸的海鲜浓汤」。[基础键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[注册工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料判定与基础收益

| 料理 | 本菜 `test` 与优先级 | 基础生命／饥饿／理智 | 基础保质 |
|---|---|---|---|
| 加州卷 | `names.kelp`、`names.kelp_cooked`、`names.kelp_dried` 合计等于 2，且 `tags.fish >= 1`。优先级 20。[配方](../../../raw/current/scripts/preparedfoods.lua#L632-L645) | 20／37.5／10 | 10 日 |
| 海鲜浓汤 | `tags.fish > 2`。优先级 10。[配方](../../../raw/current/scripts/preparedfoods.lua#L648-L659) | 40／37.5／20 | 10 日 |

基础数值取自 [TUNING](../../../raw/current/scripts/tuning.lua#L2031-L2073)，食用收益见共用的 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度链]]。

- **海带按名字、鱼按累计值。** 生、熟、干海带叶各计 0.5 蔬菜值，只有上述三种名称才计入加州卷的海带份数。加州卷的原版食谱卡配置为两份生海带叶、两份小鱼块，每份小鱼块贡献 0.5 点鱼类值。[食材派生](../../../raw/current/scripts/cooking.lua#L46-L69)、[海带与小鱼块](../../../raw/current/scripts/cooking.lua#L116-L125)、[名称及标签累计](../../../raw/current/scripts/cooking.lua#L217-L230)、[加州卷食谱卡](../../../raw/current/scripts/preparedfoods.lua#L632-L645)
- **海鲜浓汤的门槛在 2 的上方。** 两份生鱼肉 `fishmeat` 合计仅 2 鱼类值。三份可过浓汤门槛，同时已提供鱼类值 3、肉类值 3；若无冷冻值项，优先级 30 的 [[reference/prefabs/crockpot-surf-and-turf|海鲜牛排]] 也会命中并优先于浓汤。若其余配料之一为冰，冰给冷冻值，牛排门槛关闭，浓汤仍可进候选。再比其余同锅菜，确定最终成品。[鱼肉](../../../raw/current/scripts/cooking.lua#L117-L117)、[冰](../../../raw/current/scripts/cooking.lua#L137-L137)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L648-L675)、[优先级](../../../raw/current/scripts/cooking.lua#L238-L265)
- **鱼类值归进锅键。** 有 `cooker_ingredient_value` 的海鱼由数据表登记为相应 `_inv`，例如冰鲷鱼物品态 `oceanfish_medium_8_inv` 同时贡献鱼类值、肉类值和冷冻值各 1。加州卷和浓汤的测试均未筛冷冻值。[物品态登记](../../../raw/current/scripts/cooking.lua#L118-L123)、[冰鱼食材表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L165-L166)、[冰鲷鱼条目](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L928-L932)、[食材值接线](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L968-L969)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L349245-L349247)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L632-L650)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 两道基础菜从 `preparedfoods` 登记到普通锅、便携锅、档案馆锅，调味版由香料站生成 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅具与成品工厂]]；[登记](../../../raw/current/scripts/cooking.lua#L189-L208) |
| 关联 Prefab | [[reference/prefabs/kelp|三种海带叶]] 供加州卷计名，鱼肉和已登记海鱼物品态提供鱼类值 | [[reference/prefabs/fishmeat|鱼肉]]、[[reference/prefabs/ocean-fish#物品态|海鱼物品态]]；[食材表](../../../raw/current/scripts/cooking.lua#L116-L125) |
| `edible`／浮水 | 基础两菜都传 `med`、偏移 0.05 和缩放三元组 0.65／0.6／0.65；调味版使用共用派生参数。两菜基础无腹温字段，辣味进入派生的缺省温度分支，实际升温经食用端门槛 | [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味与食用条件]]；[加州卷](../../../raw/current/scripts/preparedfoods.lua#L632-L645)、[浓汤](../../../raw/current/scripts/preparedfoods.lua#L648-L659)、[派生](../../../raw/current/scripts/spicedfoods.lua#L39-L58)、[工厂配置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[食用门槛](../../../raw/current/scripts/components/edible.lua#L201-L208) |

## 验证记录

- 源码审阅（2026-11-19，Steam build 26474873）覆盖十个注册及简中显示、原料标签与两菜所列候选关系、成品基础属性和调味接线。
- 未覆盖全部配料组合、其余食者差异、模组及浮水、名称与图标实显。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
