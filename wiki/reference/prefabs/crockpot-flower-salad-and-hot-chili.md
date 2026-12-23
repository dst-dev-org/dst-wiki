---
title: "花沙拉与辣椒炖肉（flowersalad、hotchili）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "花沙拉点名仙人掌花，要求菜值至少 2 并排除肉、不可食、蛋、甜味和果值。辣椒炖肉按肉值与菜值各至少 1.5 判定，未点名辣椒，基础菜自带腹内升温。两道基础菜登记到三种锅具。"
aliases: [flowersalad, flowersalad_spice_garlic, flowersalad_spice_sugar, flowersalad_spice_chili, flowersalad_spice_salt, hotchili, hotchili_spice_garlic, hotchili_spice_sugar, hotchili_spice_chili, hotchili_spice_salt, 花沙拉, 辣椒炖肉, 仙人掌花入锅, 辣菜升温]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/eater.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, recipes.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 花沙拉与辣椒炖肉（flowersalad、hotchili）

## 快速判断

- 花沙拉 `flowersalad` 须有仙人掌花 `cactus_flower` 和至少 2 菜值，且无肉值、不可食值、蛋值、甜味值和果值。普通花瓣和仙人掌肉都不能替代仙人掌花的名称条件。[花沙拉测试](../../../raw/current/scripts/preparedfoods.lua#L365-L377)、[仙人掌肉与花的登记](../../../raw/current/scripts/cooking.lua#L139-L142)
- 辣椒炖肉 `hotchili` 只要求肉值和菜值各至少 1.5。食谱卡列肉、番茄与辣椒，`test` 按累计标签筛选。原味就有腹内升温配置。[辣椒炖肉测试、食谱卡与温度](../../../raw/current/scripts/preparedfoods.lua#L425-L440)
- 两菜基础优先级都是 10，均登记到普通、便携与档案馆烹饪锅。花沙拉排除肉值，辣椒炖肉要求肉值，二者不会同时通过自身测试。[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L365-L377)及[辣椒炖肉配置](../../../raw/current/scripts/preparedfoods.lua#L425-L440)、[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `flowersalad` | `flowersalad_spice_garlic`、`flowersalad_spice_sugar`、`flowersalad_spice_chili`、`flowersalad_spice_salt` | [花沙拉](../../../raw/current/scripts/languages/chinese_s.po#L345664-L345667) |
| `hotchili` | `hotchili_spice_garlic`、`hotchili_spice_sugar`、`hotchili_spice_chili`、`hotchili_spice_salt` | [辣椒炖肉](../../../raw/current/scripts/languages/chinese_s.po#L346734-L346737) |

基础表收尾以键写入 `data.name`，调味表拼接基础键和小写调味键，并在便携香料站单独登记调味配方。两个表共用 `MakePreparedFood` 和 `Prefab(data.name, ...)`，主模拟从数据初始化 `edible` 的食物类型、基础收益与腹温字段，并挂库存、堆叠及腐败组件。调味显示从原菜简中名套相应模板。[赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)及[生成入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟初始化](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)与[接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[取基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

| 成品 | 候选条件 | 优先级 | 三维（生命／饥饿／理智） | 基础保质 |
|---|---|---|---|---|
| 花沙拉 | 有 `cactus_flower` 且 `veggie ≥ 2`，无 `meat`、`inedible`、`egg`、`sweetener`、`fruit` | 10 | +40／+12.5／+5 | 6 天 |
| 辣椒炖肉 | `meat ≥ 1.5` 且 `veggie ≥ 1.5` | 10 | +20／+37.5／0 | 10 天 |

花沙拉为 `FOODTYPE.VEGGIE`，辣椒炖肉为 `FOODTYPE.MEAT`。两道基础菜均设 `cooktime = 0.5`，计时再乘锅具倍率。[成品数据](../../../raw/current/scripts/preparedfoods.lua#L365-L377)及[辣椒炖肉配置](../../../raw/current/scripts/preparedfoods.lua#L425-L440)、[生命与理智](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[饥饿](../../../raw/current/scripts/tuning.lua#L2068-L2075)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

- **花名与菜值各自判定。** 仙人掌花给 0.5 菜值，生熟仙人掌肉各给 1。一朵仙人掌花、熟仙人掌肉、胡萝卜与冰会通过花沙拉的测试。把仙人掌花换成仙人掌肉，菜值仍够但失去名称条件。把冰换成树枝，花名和菜值仍合格，但不可食值令测试失败。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L64)、[胡萝卜](../../../raw/current/scripts/cooking.lua#L100-L101)、[树枝与冰](../../../raw/current/scripts/cooking.lua#L134-L137)、[仙人掌食材](../../../raw/current/scripts/cooking.lua#L139-L142)、[花沙拉测试](../../../raw/current/scripts/preparedfoods.lua#L365-L377)
- **辣椒炖肉与填馅辣椒竞争。** 肉、小肉、胡萝卜、玉米合计 1.5 肉值和 2 菜值，能通过辣椒炖肉的测试。把玉米换成辣椒，两道菜都通过；[[reference/prefabs/crockpot-salsa-and-pepper-poppers|填馅辣椒]]的优先级 20 高于辣椒炖肉的 10。若继续把小肉换为肉，2 肉值超过填馅辣椒允许的上限，辣椒炖肉仍符合测试。最终出品还取决于同锅所有候选。[菜值](../../../raw/current/scripts/cooking.lua#L100-L101)、[肉值](../../../raw/current/scripts/cooking.lua#L106-L109)、[辣椒炖肉测试](../../../raw/current/scripts/preparedfoods.lua#L425-L440)、[填馅辣椒测试](../../../raw/current/scripts/preparedfoods.lua#L616-L629)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)

## 腹内升温与宠物配方

- 原味辣椒炖肉配置 +40 腹内温差、15 秒。成功进食后，有 `temperature` 组件且食物 `chill < 1` 时写入贡献与持续时间，贡献按 `1 - chill` 衰减。自然换热时，正值只有在当前体温低于 62 才计入，实际温度按更新速率变化。[成品配置](../../../raw/current/scripts/preparedfoods.lua#L425-L440)、[腹温常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[进食回调](../../../raw/current/scripts/components/eater.lua#L270-L276)、[赋值与条件](../../../raw/current/scripts/components/edible.lua#L188-L208)、[到期](../../../raw/current/scripts/components/temperature.lua#L85-L101)、[换热门槛](../../../raw/current/scripts/components/temperature.lua#L417-L423)及[更新速率](../../../raw/current/scripts/components/temperature.lua#L487-L514)
- 辣味辣椒炖肉保留 +40、15 秒，并启用 `nochill`。花沙拉的基础配方未设腹温，辣味分支为派生菜补 +40、15 秒和 `nochill`。两种辣味菜都以 `nochill` 跳过 `Edible:AddChill` 的食物冷却比例累加。[热菜分支与补温分支](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[冷却比例](../../../raw/current/scripts/components/edible.lua#L238-L257)
- 孤儿院的宠物配方 `critter_dragonling_builder` 点名冷冻虫卵 `lavae_cocoon` 和原味 `hotchili`，各一件。[配方](../../../raw/current/scripts/recipes.lua#L824)、[冷冻虫卵简中](../../../raw/current/scripts/languages/chinese_s.po#L347394-L347397)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 仙人掌花、仙人掌 | 花沙拉检查花的键，仙人掌肉提供额外菜值 | [[reference/prefabs/petals|仙人掌花]]、[[reference/prefabs/cactus#夏季开花|仙人掌开花]] |
| 辣椒、冷冻虫卵 | 辣椒的菜值可参与炖肉测试，冷冻虫卵和辣椒炖肉同为宠物配方材料 | [[reference/prefabs/farm-crops-spice|辣椒]]、[[reference/prefabs/lavae-items#冷冻虫卵的定位|冷冻虫卵]] |
| `temperature` | 进食温差写入腹内槽，在自然换热分支按体温阈值使用 | [[reference/components/temperature#关键接口|温度组件]] |
| 锅料理共用逻辑 | 成品共同挂载、保质、调味与分锅登记 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅覆盖两道基础菜和调味注册、简中名、配方及候选竞争、基础收益、保质与腹内温度链，以及宠物配方的材料配置，Steam build 26474873。
- 未穷举四槽配方、角色食性修正、温度逐帧变化或宠物提交过程。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
