---
title: "鳄梨酱与早餐锅（guacamole、veggieomlet）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "核对鳄梨酱的鼹鼠和生料键、小钢羊用途，以及早餐锅的蛋值、菜值和排除条件、候选优先级与各自四种调味变体。"
aliases: [guacamole, guacamole_spice_garlic, guacamole_spice_sugar, guacamole_spice_chili, guacamole_spice_salt, veggieomlet, veggieomlet_spice_garlic, veggieomlet_spice_sugar, veggieomlet_spice_chili, veggieomlet_spice_salt, 鳄梨酱, 早餐锅, 小钢羊偏爱食物, 鼹鼠入锅, 蔬菜煎蛋]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/builder.lua, components/crittertraits.lua, components/eater.lua, components/edible.lua, components/stewer.lua, constants.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/critterlab.lua, prefabs/critters.lua, prefabs/preparedfoods.lua, preparedfoods.lua, recipes.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 鳄梨酱与早餐锅（guacamole、veggieomlet）

## 快速判断

- 鳄梨酱查鼹鼠 `mole`，并要求成熟石果或生仙人掌肉的精确键，整锅无果值。熟石果和熟仙人掌肉各有 1 菜值，仍需投放一种符合名称条件的生料。[鳄梨酱测试](../../../raw/current/scripts/preparedfoods.lua#L442-L454)、[食材值](../../../raw/current/scripts/cooking.lua#L137-L142)、[生熟展开](../../../raw/current/scripts/cooking.lua#L46-L64)
- 早餐锅查总蛋值至少 1、总菜值至少 1，排除肉值与乳制品值。成品的食用类型为 `FOODTYPE.MEAT`，食材的肉值条件与成品食性作用于不同环节。[早餐锅测试与食性](../../../raw/current/scripts/preparedfoods.lua#L1006-L1018)、[汇总](../../../raw/current/scripts/cooking.lua#L217-L230)、[主模拟食用字段](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L123)
- 成品工厂、初始新鲜度与调味共用[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `guacamole`（鳄梨酱） | `guacamole_spice_garlic`、`guacamole_spice_sugar`、`guacamole_spice_chili`、`guacamole_spice_salt` |
| `veggieomlet`（早餐锅） | `veggieomlet_spice_garlic`、`veggieomlet_spice_sugar`、`veggieomlet_spice_chili`、`veggieomlet_spice_salt` |

两道基础菜进入普通、便携和远古档案馆的锅表，四种调味数据从各自基础键派生，由便携香料站产出。共用工厂按 `Prefab(data.name, ...)` 注册，主模拟配置库存、食用与腐败组件。[基础键赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[派生名](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[分表](../../../raw/current/scripts/cooking.lua#L189-L207)、[注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146)

基础简中名取 [GUACAMOLE](../../../raw/current/scripts/languages/chinese_s.po#L346230-L346232)、[VEGGIEOMLET](../../../raw/current/scripts/languages/chinese_s.po#L354130-L354132)。调味基本显示名由 `displaynamefn` 把基础名代入 `SPICE_*_FOOD`，例如 `veggieomlet_spice_garlic` 显示「蒜香早餐锅」。[名称优先级](../../../raw/current/scripts/entityscript.lua#L687-L691)、[模板消费](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

三维依序为生命／饥饿／理智，表示 `edible` 的基础值。保质按默认日长计，`cooktime` 是基础烹调时间的倍率，锅具倍率也参与计时。

| 成品 | 候选条件 | 优先级 | 三维／基础保质 | `cooktime` |
|---|---|---|---|---|
| 鳄梨酱 | 有 `mole`，且有 `rock_avocado_fruit_ripe` 或 `cactus_meat`，无 `fruit` | 10 | +20／+37.5／0，10 天 | 0.5 |
| 早餐锅 | `egg ≥1`、`veggie ≥1`，无 `meat` 与 `dairy` | 1 | +20／+37.5／+5，20 天 | 1 |

两菜均为 `FOODTYPE.MEAT`。基础数据的腹温字段留空，工厂填 0；各自辣味型配置为 +40、15 秒，并加 `nochill`。腹温由带温度组件的食者在食用时接收。[鳄梨酱数据](../../../raw/current/scripts/preparedfoods.lua#L442-L454)、[早餐锅数据](../../../raw/current/scripts/preparedfoods.lua#L1006-L1018)、[生命和理智常量](../../../raw/current/scripts/tuning.lua#L2035-L2043)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2060)、[热量](../../../raw/current/scripts/tuning.lua#L2068-L2074)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[工厂默认值](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[辣味配置](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温结算](../../../raw/current/scripts/components/edible.lua#L188-L208)

- **鳄梨酱的投料形态。** 鼹鼠登记为 0.5 肉值，生熟两态石果、仙人掌肉的烹饪标签都给 1 菜值；测试仍读上述两个生料键。食谱卡列鼹鼠 1、成熟石果 2、玉米 1。其他带果值的原料会使这道菜的测试失败。[食材值与生熟展开](../../../raw/current/scripts/cooking.lua#L46-L64)、[鼹鼠与生料登记](../../../raw/current/scripts/cooking.lua#L137-L142)、[玉米菜值](../../../raw/current/scripts/cooking.lua#L100-L101)、[条件与卡片](../../../raw/current/scripts/preparedfoods.lua#L442-L454)
- **早餐锅的填料与竞争。** 生熟鸟蛋各给 1 蛋值，生熟高脚鸟蛋各给 4。加入黄油会带入乳制品值，早餐锅测试失败。若使用生高脚鸟蛋、菜值达标且无肉值和乳制品值，早餐锅会通过测试，同时 [[reference/prefabs/crockpot-egg-dishes#配方与基础收益|苏格兰高鸟蛋]] 的生蛋名条件也通过，后者以优先级 10 挤出早餐锅。熟高脚鸟蛋仍提供蛋值，但不满足那道菜的生蛋名条件。[蛋值和黄油](../../../raw/current/scripts/cooking.lua#L128-L133)、[生熟展开](../../../raw/current/scripts/cooking.lua#L46-L64)、[两道菜条件与优先级](../../../raw/current/scripts/preparedfoods.lua#L1006-L1030)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 鼹鼠、成熟石果和仙人掌肉 | 捕获的 `mole` 与指定生料用于鳄梨酱，原料页另记获得与加工 | [[reference/prefabs/mole#关键流程|鼹鼠捕捉]]、[[reference/prefabs/rock-avocado-fruit#数值与获得|成熟石果]]、[[reference/prefabs/tropical-gathered-fruits#仙人掌肉的生熟正负|仙人掌肉]]、[测试](../../../raw/current/scripts/preparedfoods.lua#L442-L454) |
| 鸟蛋、生熟高脚鸟蛋和黄油 | 两类蛋供蛋值，黄油的乳制品值触发早餐锅排除条件 | [[reference/prefabs/bird-egg#数值与获得|鸟蛋]]、[[reference/prefabs/tallbird-egg#数值与获得|高脚鸟蛋]]、[[reference/prefabs/butter#关联机制导航|黄油]]、[食材值](../../../raw/current/scripts/cooking.lua#L128-L133)、[条件](../../../raw/current/scripts/preparedfoods.lua#L1006-L1009) |
| 岩石巢穴、小钢羊 | 巢穴提供 `ORPHANAGE_ONE` 所需科技；制作 `critter_lamb_builder` 需基础鳄梨酱和钢丝绵各 1，制作时还会检查宠物栏的状态 | [[reference/prefabs/steelwool#用途与配方|钢丝绵配方]]、[巢穴组件](../../../raw/current/scripts/prefabs/critterlab.lua#L63-L66)、[科技树](../../../raw/current/scripts/tuning.lua#L1326-L1328)、[门槛常量](../../../raw/current/scripts/constants.lua#L1271-L1271)、[消耗配方](../../../raw/current/scripts/recipes.lua#L819-L825)、[制作门禁](../../../raw/current/scripts/components/builder.lua#L659-L669) |
| 小钢羊的偏爱食物 | 小钢羊完成进食后，`crittertraits` 按实际 `food.prefab` 比较 `favoritefood`。基础鳄梨酱的食物质量乘数为 5；调味鳄梨酱用不同 prefab 键，走 `preparedfood` 的 4 倍分支。新鲜度与小钢羊本身状态另乘 | [偏爱配置](../../../raw/current/scripts/prefabs/critters.lua#L370-L371)、[主模拟保存与挂载](../../../raw/current/scripts/prefabs/critters.lua#L204-L210)、[挂载性格组件](../../../raw/current/scripts/prefabs/critters.lua#L262-L266)、[进食事件](../../../raw/current/scripts/components/eater.lua#L270-L273)、[事件接线](../../../raw/current/scripts/components/crittertraits.lua#L119-L123)、[乘数与计数](../../../raw/current/scripts/components/crittertraits.lua#L48-L62)、[成品标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79) |
| `stewer`、`edible`、`perishable` | 锅按自身配方表算结果，成品在主模拟挂载食用与腐败组件 | [[reference/components/stewer|stewer]]、[[reference/components/edible|edible]]、[[reference/components/perishable|perishable]]、[选菜调用](../../../raw/current/scripts/components/stewer.lua#L147-L147)、[成品构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两基础键与八调味注册、简中命名、候选竞争、基础三维和保质、辣味型配置及小钢羊的配方和偏爱食物分支。
- 未枚举整表四槽组合、全部食者修正、小钢羊性格的后续变化或客户端显示。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
