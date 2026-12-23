---
title: "芦笋冷汤与蓬松土豆蛋奶酥（gazpacho、potatosouffle）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "芦笋冷汤要求生熟芦笋合计至少两份及至少 2 点冻结值，辣味版仍保留原有降温。蓬松土豆蛋奶酥要求生熟土豆合计至少两份与蛋值，排除肉和不可食值，可与无花果意面竞争。两道基础菜只登记在便携烹饪锅。"
aliases: [gazpacho, gazpacho_spice_garlic, gazpacho_spice_sugar, gazpacho_spice_chili, gazpacho_spice_salt, potatosouffle, potatosouffle_spice_garlic, potatosouffle_spice_sugar, potatosouffle_spice_chili, potatosouffle_spice_salt, 芦笋冷汤, 蓬松土豆蛋奶酥, 冻结值料理, 冰鲷鱼入锅, 土豆加蛋, 腹内降温]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/eater.lua, components/edible.lua, components/stewer.lua, components/temperature.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/oceanfishdef.lua, prefabs/portablecookpot.lua, prefabs/portablespicer.lua, prefabs/preparedfoods.lua, prefabs/warly.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 芦笋冷汤与蓬松土豆蛋奶酥（gazpacho、potatosouffle）

## 快速判断

- 冷汤需要至少两份生或熟芦笋与至少 2 点冻结值，冰及物品态冰鲷鱼各提供 1 点。蛋奶酥需要至少两份生或熟土豆与蛋值，排除肉和不可食值；食谱没有奶制品要求。两道基础菜只登记在便携烹饪锅，优先级均为 30。[两道配方](../../../raw/current/scripts/preparedfoods_warly.lua#L129-L161)、[冰的标签](../../../raw/current/scripts/cooking.lua#L137-L137)、[冰鲷鱼的标签配置](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L163-L166)、[冰鲷鱼条目](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L960-L969)、[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L215)
- 冷汤原味和辣味的腹内温度贡献均为 −40、300 秒。蛋奶酥原味没有腹内温度字段，辣味派生配置 +40、15 秒及 `nochill`。[基础冷汤与蛋奶酥](../../../raw/current/scripts/preparedfoods_warly.lua#L129-L161)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[时长](../../../raw/current/scripts/tuning.lua#L4646)、[白昼基准](../../../raw/current/scripts/tuning.lua#L19-L29)、[辣味分支](../../../raw/current/scripts/spicedfoods.lua#L47-L58)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 芦笋冷汤 `gazpacho`、`gazpacho_spice_garlic`、`gazpacho_spice_sugar`、`gazpacho_spice_chili`、`gazpacho_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods_warly.lua#L129-L144)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L345885-L345887) |
| 蓬松土豆蛋奶酥 `potatosouffle`、`potatosouffle_spice_garlic`、`potatosouffle_spice_sugar`、`potatosouffle_spice_chili`、`potatosouffle_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods_warly.lua#L148-L161)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L350025-L350027) |

共用工厂用基础键与香料派生键注册两族共 10 件，主模拟安装食用和保质组件，两菜都含 `masterfood`，冷汤另有 `fooddrink`。这些标签随浅复制保留，调味版另外带 `spicedfood`；显示名取基础简中名与香料模板。见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]] 和 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。[基础赋名](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L235)、[调味配置](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L83)、[加载表](../../../raw/current/scripts/prefablist.lua#L960)、[注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[公用标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L48-L88)、[主模拟](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[模板调用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[显示名入口](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

便携锅同时检查普通配方及沃利表。香料站另查基础成品与对应香料的拼配，第一槽要求未调味的锅料理。两件设施常规打开的角色门槛由 `mastercookware` 与 `masterchef` 决定，沃利自带 `masterchef`。成品的食用门槛仍走食者偏好的食性和食物标签。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L215)、[香料站槽位](../../../raw/current/scripts/containers.lua#L425-L444)、[香料配对](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[锅标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[香料站标签](../../../raw/current/scripts/prefabs/portablespicer.lua#L249-L254)、[打开条件](../../../raw/current/scripts/actions.lua#L1024-L1027)、[翻找入口](../../../raw/current/scripts/actions.lua#L1094-L1102)、[沃利标签](../../../raw/current/scripts/prefabs/warly.lua#L17-L20)、[饮食判定](../../../raw/current/scripts/components/eater.lua#L288-L322)

## 配料门槛与基础收益

两道成品食性均为 `VEGGIE`，三维按生命／饥饿／理智排列。时长按便携锅倍率 0.8 计算，保质是满鲜度基础值，实际出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]。[三维和保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[日长](../../../raw/current/scripts/tuning.lua#L19-L29)、[热量与保质基准](../../../raw/current/scripts/tuning.lua#L41-L47)、[基础锅时](../../../raw/current/scripts/tuning.lua#L2106)、[倍率](../../../raw/current/scripts/tuning.lua#L4629-L4632)、[锅具接线](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L290)、[计时](../../../raw/current/scripts/components/stewer.lua#L142-L172)

| 料理 | 配方测试 | 基础三维、保质、烹饪系数 |
|---|---|---|
| 芦笋冷汤 | `asparagus` 与 `asparagus_cooked` 合计至少两份，`frozen ≥ 2`。无额外标签排除，优先级 30。[配方](../../../raw/current/scripts/preparedfoods_warly.lua#L129-L144) | 3／25／10，15 日，0.5（约 8 秒） |
| 蓬松土豆蛋奶酥 | `potato` 与 `potato_cooked` 合计至少两份，`egg` 存在，`meat`、`inedible` 须缺省，优先级 30。[配方](../../../raw/current/scripts/preparedfoods_warly.lua#L148-L161) | 20／37.5／15，10 日，2（约 32 秒） |

- 两份芦笋加两块冰可做冷汤。换成两条物品态冰鲷鱼 `oceanfish_medium_8_inv`，冻结值仍为 2，冷汤仍成立。此时鱼值也到 2，酸橘汁腌鱼能通过测试，在便携锅被 30 级冷汤淘汰。冷汤容许这些原料带有肉值，成品仍按自己的 `VEGGIE` 类型结算。另一种通用料理芦笋汤要求蔬菜值大于 2，芦笋两份加两块冰的蔬菜值只有 2。[蔬菜与冰的标签](../../../raw/current/scripts/cooking.lua#L100-L101)、[冰](../../../raw/current/scripts/cooking.lua#L137-L137)、[海鱼入锅键](../../../raw/current/scripts/cooking.lua#L118-L123)、[标签数值](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L163-L166)、[冰鲷鱼条目键](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L928-L931)、[冰鲷鱼配置](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L960-L969)、[芦笋汤](../../../raw/current/scripts/preparedfoods.lua#L507-L520)、[腌鱼](../../../raw/current/scripts/preparedfoods.lua#L587-L600)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 一份土豆、一份烤土豆、一份大蒜加一枚鸟蛋，可同时通过土豆泥与蛋奶酥测试。便携锅里 30 级蛋奶酥淘汰 20 级奶油土豆泥。如果将大蒜换成树枝，蛋奶酥因不可食值退出，土豆泥还缺大蒜。这组投料可通过 10 级花式回旋块茎测试。[土豆、大蒜](../../../raw/current/scripts/cooking.lua#L100-L101)、[鸟蛋与树枝](../../../raw/current/scripts/cooking.lua#L128-L137)、[配方判定](../../../raw/current/scripts/preparedfoods.lua#L480-L505)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 两份土豆、一枚鸟蛋和一份无花果亦能通过蛋奶酥，且满足无花果意面所需的无花果名、2 点蔬菜值和无肉值。便携锅中两个候选同为 30、默认权重各 1；留在同一最高优先级组时按权重抽取。普通、档案馆锅的登记里有意面，无蛋奶酥。[无花果与土豆](../../../raw/current/scripts/cooking.lua#L92-L101)、[锅具登记](../../../raw/current/scripts/cooking.lua#L189-L203)、[意面](../../../raw/current/scripts/preparedfoods.lua#L920-L933)、[默认权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[专用表默认权重](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L233)、[最高组与抽取](../../../raw/current/scripts/cooking.lua#L238-L288)

## 腹内温度与调味差异

- 冷汤配置 −40 的腹内贡献、300 秒。辣味派生只给缺温度字段的菜补 +40，并给已有正温的菜延长时长下限、设置 `nochill`；冷汤的负值不走这两个分支，辣味版本仍执行攻击增益回调及原有负温结算。负温食物的 `chill` 从 0 起，正温食物的冷却逻辑不会衰减它。[初始比例](../../../raw/current/scripts/components/edible.lua#L32-L38)、[辣味配方](../../../raw/current/scripts/spicedfoods.lua#L13-L21)、[正负值差异](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[保留或接入进食回调](../../../raw/current/scripts/spicedfoods.lua#L65-L75)、[冷却门槛](../../../raw/current/scripts/components/edible.lua#L238-L257)
- 蛋奶酥原味没有温度字段；辣味派生补 +40、15 秒及 `nochill`。成功食用后先走食物回调，再在温度值、时长非零且食者有 `temperature` 时写入腹内数值。写入会覆盖上一项腹内贡献并重设计时，两个食物的冷热不会叠加。自然换热只有在当前体温低于 62 时累加正贡献，高于 12 时累加负贡献。这些是换热门槛，食物没有在入口瞬间直接把当前体温加减 40。[成品温度映射](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L124)、[食用](../../../raw/current/scripts/components/eater.lua#L270-L276)、[写入条件](../../../raw/current/scripts/components/edible.lua#L183-L208)、[计时覆盖](../../../raw/current/scripts/components/temperature.lua#L85-L101)、[自然换热](../../../raw/current/scripts/components/temperature.lua#L417-L423)、[阈值与时长常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)

## 关联机制导航

| 对象 | 本页接入 | 入口 |
|---|---|---|
| 芦笋与冻结值 | 点名芦笋与累计冻结值是两个条件，冷汤可与酸橘汁腌鱼竞争 | [[reference/prefabs/farm-crops-spice#关联机制导航|芦笋]]、[[reference/prefabs/ice|冰]]、[[reference/prefabs/ocean-fish|冰鲷鱼]]、[[reference/prefabs/crockpot-asparagus-soup-and-veg-stinger|芦笋汤]]、[[reference/prefabs/crockpot-eel-and-ceviche|酸橘汁腌鱼]] |
| 土豆与蛋 | 土豆生熟合计，蛋值与其他候选共用 | [[reference/prefabs/farm-crops-staple#注册与构造|土豆]]、[[reference/prefabs/crockpot-potato-dishes|奶油土豆泥与花式回旋块茎]]、[[reference/prefabs/crockpot-fig-dishes|无花果意面]] |
| 锅具与温度 | `stewer` 按锅具名筛选并生成成品；食物只向具有 `temperature` 的食者写入腹内配置 | [[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/prefabs/portable-spicer|便携香料站]]、[[reference/components/stewer#关键接口|烹饪执行]]、[[reference/components/temperature#关键接口|自然换热]]、[选菜与计时](../../../raw/current/scripts/components/stewer.lua#L142-L172)、[成品组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L147) |

## 验证记录

- 源码审阅为 2026-11-20、Steam build 26474873。核对两菜的注册、简中名、投料键与累计值、定向候选反例、基础数值、调味温度变化与实际消费条件。
- 未运行游戏。未穷举四槽配方、食者特性、异常动作入口、逐帧体温和客户端实显。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
