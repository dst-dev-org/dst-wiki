---
title: "蝴蝶松饼与太妃糖（butterflymuffin、taffy）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "核对蝴蝶松饼的两种蝶翅与菜值门槛、太妃糖的甜味值门槛及其基础扣血。两道菜均排除肉值，登记三种锅具，各有四种调味变体。"
aliases: [butterflymuffin, butterflymuffin_spice_garlic, butterflymuffin_spice_sugar, butterflymuffin_spice_chili, butterflymuffin_spice_salt, taffy, taffy_spice_garlic, taffy_spice_sugar, taffy_spice_chili, taffy_spice_salt, 蝴蝶松饼, 太妃糖, 月蛾翅膀入锅, 蜂王浆做太妃糖]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/eater.lua, components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua, preparedfoods_warly.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蝴蝶松饼与太妃糖（butterflymuffin、taffy）

## 快速判断

- 蝴蝶松饼接受蝴蝶翅膀或月蛾翅膀，另需至少 0.5 菜值。两种翅膀各提供 2 装饰值，需要别的材料供菜值。[松饼测试](../../../raw/current/scripts/preparedfoods.lua#L3-L16)、[蝶翅登记](../../../raw/current/scripts/cooking.lua#L131-L132)
- 太妃糖需至少 3 甜味值，候选测试与甜味来源的实物名无关。基础生命值为 −3，基础理智值为 +15。两道点心都排除肉值，符合测试后仍须比较优先级。[太妃糖测试与配置](../../../raw/current/scripts/preparedfoods.lua#L33-L46)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)、[生命和理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中键 |
|---|---|---|
| 蝴蝶松饼 `butterflymuffin` | `butterflymuffin_spice_garlic`、`butterflymuffin_spice_sugar`、`butterflymuffin_spice_chili`、`butterflymuffin_spice_salt` | [BUTTERFLYMUFFIN](../../../raw/current/scripts/languages/chinese_s.po#L342765-L342767) |
| 太妃糖 `taffy` | `taffy_spice_garlic`、`taffy_spice_sugar`、`taffy_spice_chili`、`taffy_spice_salt` | [TAFFY](../../../raw/current/scripts/languages/chinese_s.po#L353030-L353032) |

两道基础菜随 `preparedfoods` 登记到普通烹饪锅 `cookpot`、便携烹饪锅 `portablecookpot` 和档案馆烹饪锅 `archive_cookpot`。调味由 `portablespicer` 按基础成品和香料精确键求值。基础数据用表键赋名，调味表拼接后缀，再一起进入 `Prefab(data.name, …)` 注册。显示名按调味模板套用基础名，如「咸的太妃糖」。共用组装见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]。[登记锅具](../../../raw/current/scripts/cooking.lua#L189-L208)、[基础名赋值](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载表](../../../raw/current/scripts/prefablist.lua#L960)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[名称解析](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

| 成品 | 配方测试 | 食性／优先级 | 生命／饥饿／理智 | 基础保质／`cooktime` |
|---|---|---|---|---|
| 蝴蝶松饼 | 有 `butterflywings` 或 `moonbutterflywings`，`veggie ≥ 0.5`，无 `meat` | `FOODTYPE.VEGGIE`／1 | +20／+37.5／+5 | 15 游戏日／2 |
| 太妃糖 | `sweetener ≥ 3`，无 `meat` | `FOODTYPE.GOODIES`／10 | −3／+25／+15 | 15 游戏日／2 |

三维是 `edible` 的基础配置。保质按满鲜度计，出锅初始新鲜度沿 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|共用流程]]。烹饪时间使用菜品系数和锅具倍率。[松饼数据](../../../raw/current/scripts/preparedfoods.lua#L3-L16)、[太妃糖数据](../../../raw/current/scripts/preparedfoods.lua#L33-L46)、[生命及理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质与饥饿常量](../../../raw/current/scripts/tuning.lua#L2053-L2074)、[工厂赋值](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[锅具计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

- **蝴蝶松饼的菜值来源。** 生熟蘑菇各给 0.5 菜值，胡萝卜给 1 菜值，浆果给 0.5 果值。松饼食谱卡列蝴蝶翅膀 1、胡萝卜 2、浆果 1。若以月蛾翅膀 1、南瓜 1、蜂蜜 2 投锅，松饼和南瓜饼干都通过测试。南瓜饼干优先级 10，会淘汰优先级 1 的松饼。[食材生熟标签](../../../raw/current/scripts/cooking.lua#L46-L64)、[浆果、甜味和菜值](../../../raw/current/scripts/cooking.lua#L92-L104)、[两种蝶翅](../../../raw/current/scripts/cooking.lua#L131-L132)、[松饼测试与卡片](../../../raw/current/scripts/preparedfoods.lua#L3-L16)、[南瓜饼干测试](../../../raw/current/scripts/preparedfoods.lua#L48-L61)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- **太妃糖的甜味来源和同优先级竞争。** 蜂蜜、蜜脾每件提供 1 甜味值，[[reference/prefabs/crockpot-banana-juice-and-sweet-tea#配方与基础收益|蜂王浆每件提供 3]]。食谱卡用蜂蜜 3、浆果 1。若锅内有南瓜并同时满足太妃糖的甜味门槛和无肉条件，两条测试都通过且优先级同为 10。最高优先级为 10 时，两道都保留在最终候选，参与权重抽取。两者在基础表使用缺省权重 1。[甜味来源](../../../raw/current/scripts/cooking.lua#L97-L98)、[名称和标签汇总](../../../raw/current/scripts/cooking.lua#L217-L230)、[两方测试](../../../raw/current/scripts/preparedfoods.lua#L33-L61)、[基础权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[筛选和抽取](../../../raw/current/scripts/cooking.lua#L238-L283)

- **便携锅的高优先级竞争。** 一份伏特羊角、一份蜂王浆和两份蜂蜜也符合太妃糖的条件。该组合在便携锅还命中 [[reference/prefabs/crockpot-volt-goat-jelly#配方与基础收益|伏特羊肉冻]]，优先级 30 淘汰太妃糖的 10。[甜味值](../../../raw/current/scripts/cooking.lua#L97-L98)、[羊肉冻测试](../../../raw/current/scripts/preparedfoods_warly.lua#L29-L34)、[太妃糖测试](../../../raw/current/scripts/preparedfoods.lua#L33-L37)、[便携锅登记](../../../raw/current/scripts/cooking.lua#L200-L203)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)

## 太妃糖的生命结算与调味

- **食用门禁与扣血。** 食者通过食性偏好检查，具备生命组件且 `DoFoodEffects(food)` 成立时，`eater` 才会对太妃糖计算负的生命变化。普通情况下一件取到基础 −3，再受食者倍率等后续结算影响。基础负生命值走 `ignore_spoilage`，`CanProcessSpoiledItem` 成立时则在强化处理分支把负值取到 0。[食性及生命分支](../../../raw/current/scripts/components/eater.lua#L198-L213)、[食物效果门禁](../../../raw/current/scripts/components/eater.lua#L166-L170)、[应用生命变化](../../../raw/current/scripts/components/eater.lua#L244-L255)、[生命取值](../../../raw/current/scripts/components/edible.lua#L121-L142)
- **盐味会乘到负值。** 食材数据保留 −3，`GetHealth` 取食物生命值时将盐的 0.25 加到倍率上。负值未被取到 0 时，盐味太妃糖在此步骤得到 −3.75，食者的后续修正仍可改变实际结果。辣味太妃糖和辣味蝴蝶松饼均从默认分支得到 +40 腹温差、15 秒的温度配置并启用 `nochill`。其余调味效果与失效条件详见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[盐倍率](../../../raw/current/scripts/tuning.lua#L4634-L4639)、[食用生命取值](../../../raw/current/scripts/components/edible.lua#L121-L142)、[辣味配置](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温结算条件](../../../raw/current/scripts/components/edible.lua#L188-L208)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 蝴蝶翅膀与月蛾翅膀 | 两者均满足松饼的名称条件，来源和原料用途归翅膀页 | [[reference/prefabs/butterfly-wings#烹饪与配方|蝶翅烹饪与配方]] |
| 蜂蜜、蜜脾和蜂王浆 | 提供太妃糖的 `sweetener`，按配料件数累加 | [[reference/prefabs/honey#用途与消耗|蜂蜜和蜂王浆]]、[[reference/prefabs/honeycomb|蜜脾]]、[烹饪标签](../../../raw/current/scripts/cooking.lua#L97-L98) |
| 锅具、主模拟成品组件 | 锅按自身配方表求值，成品工厂装配库存、堆叠、腐败与食用等共用组件 | [[reference/components/stewer]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件]]、[选菜调用](../../../raw/current/scripts/components/stewer.lua#L147-L147)、[组件装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L157) |
| 太妃糖的 `honeyed` | 太妃糖及其调味版挂该标签，可进入普通熊獾的库存搜索分支 | [基础标签](../../../raw/current/scripts/preparedfoods.lua#L33-L46)、[调味浅拷贝](../../../raw/current/scripts/spicedfoods.lua#L25-L28)、[工厂挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[[reference/prefabs/crockpot-honey-meats#蜜汁标签与腹内温度|普通熊獾的条件]] |

## 验证记录

- 源码审阅 2026-11-20，Steam build 26474873。核对两道基础菜和八个调味注册、简中显示、锅具登记、菜值和甜味值、候选竞争、食性和生命取值，以及盐味太妃糖的负值计算。
- 未覆盖所有四槽组合、各角色食物修正、调味和进食动画实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
