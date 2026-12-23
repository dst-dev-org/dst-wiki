---
title: "藤壶中细面与酿鱼头（barnaclinguine、barnaclestuffedfishhead）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "核对藤壶中细面累加生熟藤壶并查菜值的条件，酿鱼头以总鱼值判候选的门槛，以及基础收益和各自四款调味成品。"
aliases: [barnaclinguine, barnaclinguine_spice_garlic, barnaclinguine_spice_sugar, barnaclinguine_spice_chili, barnaclinguine_spice_salt, barnaclestuffedfishhead, barnaclestuffedfishhead_spice_garlic, barnaclestuffedfishhead_spice_sugar, barnaclestuffedfishhead_spice_chili, barnaclestuffedfishhead_spice_salt, 藤壶中细面, 酿鱼头, 藤壶鱼值门槛]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [preparedfoods.lua, cooking.lua, spicedfoods.lua, prefabs/preparedfoods.lua, tuning.lua, components/edible.lua, components/stewer.lua, containers.lua, prefablist.lua, prefabs/cookingrecipecard.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 藤壶中细面与酿鱼头（barnaclinguine、barnaclestuffedfishhead）

## 快速判断

- 藤壶中细面把生、熟藤壶的份数相加，合计至少 2，再查总菜值至少 2。因此一生一熟可达到藤壶数量门。酿鱼头查生或熟藤壶，并要求总鱼值至少 1.25。藤壶自身计入总鱼值，每份贡献 0.25。[中细面条件](../../../raw/current/scripts/preparedfoods.lua#L746-L752)、[酿鱼头条件](../../../raw/current/scripts/preparedfoods.lua#L763-L769)、[藤壶食材值](../../../raw/current/scripts/cooking.lua#L155-L155)、[汇总规则](../../../raw/current/scripts/cooking.lua#L217-L230)
- 两道菜的基础饥饿收益都是 75，酿鱼头基础保质较短。配方优先级分别为 30、26，填满四格后仍要经过当前锅表的候选筛选。[中细面数据](../../../raw/current/scripts/preparedfoods.lua#L746-L760)、[酿鱼头数据](../../../raw/current/scripts/preparedfoods.lua#L763-L778)、[常量](../../../raw/current/scripts/tuning.lua#L2053-L2074)、[满锅判定](../../../raw/current/scripts/components/stewer.lua#L122-L124)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 成品工厂、新鲜度与调味细节见[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `barnaclinguine`（藤壶中细面） | `barnaclinguine_spice_garlic`、`barnaclinguine_spice_sugar`、`barnaclinguine_spice_chili`、`barnaclinguine_spice_salt` |
| `barnaclestuffedfishhead`（酿鱼头） | `barnaclestuffedfishhead_spice_garlic`、`barnaclestuffedfishhead_spice_sugar`、`barnaclestuffedfishhead_spice_chili`、`barnaclestuffedfishhead_spice_salt` |

基础表的键填为 `data.name`，调味表分别派生四种后缀，成品工厂按 `Prefab(data.name, ...)` 返回这些注册。普通、便携和远古档案馆锅载入两道基础菜。香料站通过基础成品与调味料两个物品名匹配调味配方。[基础表收尾](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味表](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成输入](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[实际注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载登记](../../../raw/current/scripts/prefablist.lua#L960)、[配方分表](../../../raw/current/scripts/cooking.lua#L189-L207)、[香料槽过滤](../../../raw/current/scripts/containers.lua#L425-L431)

基础简中分别取 [BARNACLINGUINE](../../../raw/current/scripts/languages/chinese_s.po#L341805-L341807)、[BARNACLESTUFFEDFISHHEAD](../../../raw/current/scripts/languages/chinese_s.po#L341790-L341792)。调味的 `displaynamefn` 把基础菜名插入对应模板，例如 `barnaclestuffedfishhead_spice_salt` 的基本显示名为「咸的酿鱼头」。[模板消费](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[蒜香模板](../../../raw/current/scripts/languages/chinese_s.po#L352600-L352602)、[甜味模板](../../../raw/current/scripts/languages/chinese_s.po#L352620-L352622)、[辣味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352592)、[咸味模板](../../../raw/current/scripts/languages/chinese_s.po#L352610-L352612)

## 配方与基础收益

三维依次为生命／饥饿／理智，保质列未折算原料新鲜度的基础期，`cooktime` 列数据倍率。

| 成品 | 候选条件 | 优先级 | 三维／基础保质 | `cooktime` |
|---|---|---|---|---|
| 藤壶中细面 | 生熟藤壶合计 ≥2，菜值 ≥2 | 30 | +30／+75／+20，6 天 | 2 |
| 酿鱼头 | 生或熟藤壶，鱼值 ≥1.25 | 26 | +20／+75／0，3 天 | 2 |

藤壶中细面的 `sanity` 字段使用值为 20 的 `HEALING_MED`。酿鱼头的 75 饥饿来自 `CALORIES_LARGE * 2`。两菜基础形态均为肉食类型，温度和持续时间沿工厂缺省值 0。辣味形态各从缺省分支获得 +40 腹温偏移、15 秒基础时长及 `nochill`，实际食用受温度组件门限制。[中细面数据](../../../raw/current/scripts/preparedfoods.lua#L746-L760)、[酿鱼头数据](../../../raw/current/scripts/preparedfoods.lua#L763-L778)、[生命常量](../../../raw/current/scripts/tuning.lua#L2035-L2037)、[保质与热量](../../../raw/current/scripts/tuning.lua#L2053-L2074)、[主模拟食用字段](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L123)、[辣味改写](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温结算](../../../raw/current/scripts/components/edible.lua#L188-L208)

- **酿鱼头食谱卡的鱼值。** 卡上列生藤壶 1、小鱼块 2 和土豆 1。藤壶与两份小鱼块分别贡献 0.25 与合计 1 鱼值，恰到 1.25。土豆贡献 1 菜值，使投料也通过藤壶皮塔饼的门槛，两菜相较酿鱼头优先（26 对 25）。鱼头配方读取总鱼值和藤壶键，土豆、小鱼块是卡片列出的配料组合。[酿鱼头测试及卡片](../../../raw/current/scripts/preparedfoods.lua#L763-L778)、[食谱卡展示](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L20-L31)、[土豆菜值](../../../raw/current/scripts/cooking.lua#L100-L101)、[小鱼块食材值](../../../raw/current/scripts/cooking.lua#L116-L116)、[藤壶食材值](../../../raw/current/scripts/cooking.lua#L155-L155)、[皮塔饼判定与优先级](../../../raw/current/scripts/preparedfoods.lua#L710-L716)
- **同锅竞争。** 一份生藤壶、一份熟藤壶、两份胡萝卜的投料按两个藤壶键合计 2，菜值合计 2，能同时通过中细面和皮塔饼。另一组投料是一份藤壶、一份鱼肉 `fishmeat`、一份生海带和一枚鸟蛋，鱼值 1.25、菜值 0.5、蛋值 1，能同时通过酿鱼头、握寿司及皮塔饼。第二组中握寿司以 30 压过 26 与 25。这里分别比较指定候选，锅具仍按全表选最高优先级集合，再按权重抽取。[胡萝卜菜值](../../../raw/current/scripts/cooking.lua#L100-L101)、[鱼肉食材值](../../../raw/current/scripts/cooking.lua#L117-L117)、[海带与鸟蛋](../../../raw/current/scripts/cooking.lua#L125-L130)、[四菜测试](../../../raw/current/scripts/preparedfoods.lua#L710-L769)、[同级候选处理](../../../raw/current/scripts/cooking.lua#L238-L283)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 生、熟藤壶 | 中细面按两键分别计数后相加，酿鱼头用名称门与汇总鱼值 | [[reference/prefabs/barnacle#获得路径|藤壶入锅与获得]]、[食材值](../../../raw/current/scripts/cooking.lua#L155-L155) |
| 生鱼肉、小鱼块 | 生鱼肉 `fishmeat` 供 1 鱼值，小鱼块 `fishmeat_small` 供 0.5，皆可补酿鱼头鱼值 | [[reference/prefabs/fishmeat#获得与消费|鱼肉与入锅形态]]、[鱼肉登记](../../../raw/current/scripts/cooking.lua#L116-L117)、[生鱼肉译名](../../../raw/current/scripts/languages/chinese_s.po#L345590-L345592)、[小鱼块译名](../../../raw/current/scripts/languages/chinese_s.po#L345605-L345607) |
| 藤壶皮塔饼、藤壶握寿司 | 共享藤壶名条件，另查各自的菜值、海带名和蛋值 | [[reference/prefabs/crockpot-barnacle-pita-and-sushi#配方与基础收益|藤壶皮塔饼与藤壶握寿司]] |
| `stewer`、`edible`、`perishable` | 主模拟计算锅内结果与收获鲜度，成品工厂接食用和保质 | [[reference/components/stewer|stewer]]、[[reference/components/edible|edible]]、[[reference/components/perishable|perishable]]、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146) |
| 食谱卡、便携香料站 | 食谱卡展示酿鱼头的配料样例，香料站以基础菜与调料匹配变体 | [[reference/prefabs/cookbook-and-recipe-cards|烹饪指南与食谱卡]]、[[reference/prefabs/portable-spicer|便携香料站]] |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两基础键与八调味注册、简中显示、原料计数与鱼值门、指定候选的优先级、基础收益与消耗接线。
- 未枚举整表四槽组合、全部食者修正、模组或客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
