---
title: "海鲜牛排（surfnturf）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "海鲜牛排查肉类值至少 2.5、鱼类值至少 1.5，且无冷冻值项，优先级 30；薇克巴顿的饥饿偏好还匹配调味变体。"
aliases: [surfnturf, surfnturf_spice_garlic, surfnturf_spice_sugar, surfnturf_spice_chili, surfnturf_spice_salt, 海鲜牛排]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/foodaffinity.lua, cooking.lua, languages/chinese_s.po, prefabs/oceanfishdef.lua, prefabs/preparedfoods.lua, prefabs/wickerbottom.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 海鲜牛排（surfnturf）

## 快速判断

- 配方同时要求肉类值至少 2.5、鱼类值至少 1.5，并排除冷冻值项。原版配方优先级 30；同分时仍走所在锅的候选与权重流程。[配方](../../../raw/current/scripts/preparedfoods.lua#L662-L674)、[分组](../../../raw/current/scripts/cooking.lua#L238-L283)
- 成品基础生命／饥饿／理智为 60／37.5／33，保质 10 个游戏日。薇克巴顿的食物偏好还能按基础键匹配四个调味版。[基础数据](../../../raw/current/scripts/preparedfoods.lua#L665-L674)、[数值](../../../raw/current/scripts/tuning.lua#L2031-L2073)、[偏好](../../../raw/current/scripts/prefabs/wickerbottom.lua#L81-L81)、[变体匹配](../../../raw/current/scripts/components/foodaffinity.lua#L56-L79)

## 注册与构造

| 基础名与实际注册族 | 原版数据与名称 |
|---|---|
| 海鲜牛排 `surfnturf`、`surfnturf_spice_garlic`、`surfnturf_spice_sugar`、`surfnturf_spice_chili`、`surfnturf_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L662-L675)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L352980-L352982) |

基础表把键交给 `name`，调味表派生四款名称，再由成品工厂用 `Prefab(data.name, …)` 注册。调味版把「海鲜牛排」填进 `SPICE_*_FOOD` 的本地化模板，如「辣海鲜牛排」。基础成品的 `foodtype` 为 `MEAT`，烹饪时间系数为 1，浮水配置为 `med`、偏移 0.05 和缩放三元组 0.65／0.6／0.65。[键赋值](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[实际注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)、[基础配置](../../../raw/current/scripts/preparedfoods.lua#L662-L675)

## 配料门槛与竞争

- 肉类值和鱼类值各自累加，生鱼肉 `fishmeat` 同时贡献各 1，怪物肉增加肉类值和怪物值。牛排的配方测试未排除怪物值，因此两份怪物肉和两份生鱼肉能让牛排、怪物千层饼同时通过。相对于优先级 10 的 [[reference/prefabs/crockpot-rabbit-and-monster-meats#怪物千层饼的竞争与食者结算|怪物千层饼]]，优先级 30 的牛排在同锅里领先。便携锅还登记同样读怪物值的[[reference/prefabs/crockpot-monster-tartare#怪物值与同锅竞争|怪物鞑靼]] `monstertartare`，它也有优先级 30；若无更高候选，牛排与鞑靼可处于同一最高优先级组。[标签累加](../../../raw/current/scripts/cooking.lua#L217-L230)、[怪物肉](../../../raw/current/scripts/cooking.lua#L106-L107)、[生鱼肉](../../../raw/current/scripts/cooking.lua#L117-L117)、[千层饼](../../../raw/current/scripts/preparedfoods.lua#L308-L320)、[牛排](../../../raw/current/scripts/preparedfoods.lua#L662-L675)、[鞑靼](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L175)、[便携锅专属登记](../../../raw/current/scripts/cooking.lua#L200-L203)、[同分筛选与权重](../../../raw/current/scripts/cooking.lua#L238-L283)
- 冷冻值看累计表里的 `tags.frozen`。配料即使没有冰，也可能让这个项存在。物品态冰鲷鱼 `oceanfish_medium_8_inv` 登记了肉类值 1、鱼类值 1、冷冻值 1；它会满足两类食材值的一部分，同时令牛排的冷冻门槛失败。[冰](../../../raw/current/scripts/cooking.lua#L137-L137)、[海鱼物品态登记](../../../raw/current/scripts/cooking.lua#L118-L123)、[冰鱼食材表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L165-L166)、[该鱼注册键](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L928-L932)、[食材值接入](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L968-L969)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L349245-L349247)、[牛排测试](../../../raw/current/scripts/preparedfoods.lua#L662-L665)

## 食用端与角色偏好

- 薇克巴顿登记 `surfnturf` 的饥饿偏好为 1.4。匹配、且食物仍新鲜时，`edible:GetHunger` 中间结果由 37.5 变为 52.5，继续进入食用端。带调味后缀的成品可从调味表回到基础键，获得同项偏好。[角色接线](../../../raw/current/scripts/prefabs/wickerbottom.lua#L81-L81)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354820-L354822)、[倍率](../../../raw/current/scripts/tuning.lua#L2077-L2082)、[基础键与最大偏好](../../../raw/current/scripts/components/foodaffinity.lua#L56-L97)、[饥饿计算](../../../raw/current/scripts/components/edible.lua#L96-L118)
- 基础牛排无腹温字段，辣味走调味生成的缺省分支，配置温度差 40、15 秒、`nochill`；实际调用还看食者的 `temperature` 等门槛。新鲜盐味牛排的 `edible:GetHealth` 按 60 × 1.25 得到 75，再交食用者结算。鲜度例外与组件边界见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|共有调味规则]]。[基础配方](../../../raw/current/scripts/preparedfoods.lua#L662-L675)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温门槛](../../../raw/current/scripts/components/edible.lua#L201-L208)、[盐倍率](../../../raw/current/scripts/tuning.lua#L4635-L4639)、[生命计算](../../../raw/current/scripts/components/edible.lua#L121-L142)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 普通锅、便携锅和档案馆锅从基础表取本菜，香料站走调味表 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|出品机制]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅内与出锅鲜度]]；[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208) |
| 关联 Prefab | 鱼肉同时供肉、鱼两值，海鱼物品态用实际登记值 | [[reference/prefabs/fishmeat|鱼肉]]、[[reference/prefabs/ocean-fish#物品态|海鱼物品态]]、[[reference/prefabs/monstermeat#消费端|怪物肉]]；[食材](../../../raw/current/scripts/cooking.lua#L106-L123)；同锅竞争见 [[reference/prefabs/crockpot-lobster-dishes#陆态原料候选与收益|龙虾料理]] |
| 成品组件 | 主模拟设置 `edible`、库存、鲜度和堆叠，调味版沿用共同工厂 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品接线]]；[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147) |

## 验证记录

- 源码审阅（2026-11-19，Steam build 26474873）覆盖五个注册、配方与所列竞争、成品基础值和简中显示、薇克巴顿偏好及调味结算。
- 未覆盖其他全部配料组合、食者的全部状态、模组及多端实显。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
