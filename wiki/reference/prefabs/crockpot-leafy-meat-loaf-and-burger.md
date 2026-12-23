---
title: "叶肉糕与素食堡（leafloaf、leafymeatburger）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "叶肉糕要求生熟叶肉合计至少两件。素食堡要求生熟叶肉之一、生熟洋葱之一和至少 2 点菜值。两道基础菜登记到三种锅具，成品按肉食类型处理。"
aliases: [leafloaf, leafloaf_spice_garlic, leafloaf_spice_sugar, leafloaf_spice_chili, leafloaf_spice_salt, leafymeatburger, leafymeatburger_spice_garlic, leafymeatburger_spice_sugar, leafymeatburger_spice_chili, leafymeatburger_spice_salt, 叶肉糕, 素食堡, 叶肉入锅, 洋葱入锅]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/eater.lua, components/edible.lua, components/stewer.lua, constants.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, prefabs/wurt.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 叶肉糕与素食堡（leafloaf、leafymeatburger）

## 快速判断

- 叶肉糕按 `plantmeat` 与 `plantmeat_cooked` 的合计件数判定，至少两件即可通过该菜的测试。[叶肉糕配方](../../../raw/current/scripts/preparedfoods.lua#L782-L796)
- 素食堡要求生熟叶肉之一、生熟洋葱之一，并要求至少 2 点菜值。洋葱已经贡献 1 点菜值，可用其他蔬菜补足。[素食堡配方](../../../raw/current/scripts/preparedfoods.lua#L798-L814)、[菜值登记](../../../raw/current/scripts/cooking.lua#L46-L64)、[菜值来源](../../../raw/current/scripts/cooking.lua#L100-L104)
- 两道基础菜登记在普通烹饪锅、便携烹饪锅和档案馆烹饪锅。素食堡与叶肉糕均通过测试时，26 优先级的素食堡会从高优先级候选中淘汰 25 优先级的叶肉糕。[配方优先级](../../../raw/current/scripts/preparedfoods.lua#L782-L814)、[分锅登记](../../../raw/current/scripts/cooking.lua#L189-L198)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `leafloaf` | `leafloaf_spice_garlic`、`leafloaf_spice_sugar`、`leafloaf_spice_chili`、`leafloaf_spice_salt` | [叶肉糕](../../../raw/current/scripts/languages/chinese_s.po#L347435-L347437) |
| `leafymeatburger` | `leafymeatburger_spice_garlic`、`leafymeatburger_spice_sugar`、`leafymeatburger_spice_chili`、`leafymeatburger_spice_salt` | [素食堡](../../../raw/current/scripts/languages/chinese_s.po#L347445-L347447) |

基础表以菜品键写入 `data.name`，便携香料站按基础成品与调味料的键配对，派生名由基础键与小写调味键拼接。共用工厂返回 `Prefab(data.name, ...)`，并在主模拟侧装配食用与腐败组件。调味成品把基础简中名填入调味模板，例如 `leafymeatburger_spice_garlic` 的基本显示名为「蒜香素食堡」。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[派生与入口](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[基础表派生](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[香料站分表](../../../raw/current/scripts/cooking.lua#L205-L208)、[工厂返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[名称回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[显示入口](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

锅具先累计每个食材键的件数及各标签值。生熟叶肉每件都给 1 点肉值。两道配方均直接读取叶肉键，门槛由具体配方决定。[生熟叶肉食材值](../../../raw/current/scripts/cooking.lua#L157)、[件数与标签累计](../../../raw/current/scripts/cooking.lua#L217-L231)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L782-L814)

| 成品 | 候选条件 | 优先级 | 三维（生命／饥饿／理智） | 基础保质 |
|---|---|---|---|---|
| 叶肉糕 | `plantmeat` 与 `plantmeat_cooked` 合计至少 2 件 | 25 | +8／+37.5／+5 | 20 天 |
| 素食堡 | 有 `plantmeat` 或 `plantmeat_cooked`，有 `onion` 或 `onion_cooked`，`veggie ≥ 2` | 26 | +30／+37.5／+33 | 6 天 |

两道菜均设 `foodtype = FOODTYPE.MEAT`，`cooktime = 2`。实际计时由基础烹调时长、菜品系数与锅具倍率相乘。[配方表](../../../raw/current/scripts/preparedfoods.lua#L782-L814)、[生命和理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质和热量常量](../../../raw/current/scripts/tuning.lua#L2053-L2073)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

- 一份生叶肉、一份熟叶肉、烤洋葱和胡萝卜，合计两份叶肉、2 点菜值。叶肉糕和素食堡均通过测试，筛最高优先级时保留素食堡并淘汰叶肉糕。四道叶肉菜中，果冻沙拉还查甜味值，牛肉绿叶菜还要至少 3 点菜值。[食材表](../../../raw/current/scripts/cooking.lua#L46-L64)、[菜值](../../../raw/current/scripts/cooking.lua#L100-L104)、[四菜定义](../../../raw/current/scripts/preparedfoods.lua#L782-L849)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 一份叶肉、一个洋葱和两根胡萝卜，合计 3 点菜值，素食堡与牛肉绿叶菜同时过测试，前者的优先级更高。两份叶肉加甜味剂的情况见[[reference/prefabs/crockpot-leafy-meat-souffle-and-salad#配方与基础收益|果冻沙拉与牛肉绿叶菜的配方竞争]]。[菜值](../../../raw/current/scripts/cooking.lua#L100-L104)、[四菜定义](../../../raw/current/scripts/preparedfoods.lua#L782-L849)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 两份叶肉、一份藤壶与一根胡萝卜会同时通过叶肉糕和[[reference/prefabs/crockpot-barnacle-pita-and-sushi#配方与基础收益|藤壶皮塔饼]]的测试。这两项都以优先级 25 留在该投料的最高层，默认权重各为 1，再进入加权抽取。[菜值](../../../raw/current/scripts/cooking.lua#L100-L104)、[藤壶入锅](../../../raw/current/scripts/cooking.lua#L155-L157)、[藤壶皮塔饼](../../../raw/current/scripts/preparedfoods.lua#L710-L725)、[叶肉糕](../../../raw/current/scripts/preparedfoods.lua#L782-L796)、[默认权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[候选与抽取](../../../raw/current/scripts/cooking.lua#L238-L283)

## 食用与调味边界

成品工厂写入这两道菜的肉类食物类型，食用组件据此添加食性标签。沃特的原版可食组 `FOODGROUP.VEGETARIAN` 不含 `MEAT`，包括「素食堡」在内的两道成品均不通过她的食性判定。四种调味继承基础食性。[成品配置](../../../raw/current/scripts/preparedfoods.lua#L782-L814)、[工厂食性](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[食性标签](../../../raw/current/scripts/components/edible.lua#L9-L17)、[食用判定](../../../raw/current/scripts/components/eater.lua#L288-L302)、[可食查询](../../../raw/current/scripts/components/eater.lua#L320-L322)、[沃特初始化](../../../raw/current/scripts/prefabs/wurt.lua#L664-L666)、[素食分组](../../../raw/current/scripts/constants.lua#L2097-L2107)、[派生复制](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

两道基础菜未配置腹温。辣味变体采用 +40、15 秒与 `nochill` 的配方配置，实际腹温按食用者温度组件的条件生效。盐味变体在新鲜且基础乘数为 1 的 `Edible:GetHealth` 取值步骤增加 0.25，叶肉糕为 +10、素食堡为 +37.5。食性门禁和食用者的实际结算仍各自适用。[基础配方](../../../raw/current/scripts/preparedfoods.lua#L782-L814)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度与时长](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温写入](../../../raw/current/scripts/components/edible.lua#L188-L208)、[生命取值](../../../raw/current/scripts/components/edible.lua#L121-L142)、[盐味乘数](../../../raw/current/scripts/tuning.lua#L4634-L4639)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 叶肉、洋葱 | 料理测试读取生熟原料的实际注册键 | [[reference/prefabs/plantmeat|叶肉与熟叶肉]]、[[reference/prefabs/farm-crops-spice#关联机制导航|洋葱入锅]] |
| 锅料理共用逻辑 | 配方分表、食材新鲜度和香料站变体 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅（2026-11-20，Steam build 26474873）覆盖基础与调味注册、简中命名、叶肉件数与菜值、叶肉菜候选竞争、沃特基础食性、基础三维与保质以及调味取值。
- 未穷举四槽组合和食用者修正，未检查游戏内显示或逐帧温度曲线。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
