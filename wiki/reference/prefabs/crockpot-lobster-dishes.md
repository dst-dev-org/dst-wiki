---
title: "龙虾汤与龙虾正餐（lobsterbisque、lobsterdinner）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "两道料理都点名普通龙虾陆态。龙虾汤要求出现冷冻值项，正餐需实际黄油、肉类值和鱼类值至少各 1 且无冷冻值项。"
aliases: [lobsterbisque, lobsterbisque_spice_garlic, lobsterbisque_spice_sugar, lobsterbisque_spice_chili, lobsterbisque_spice_salt, lobsterdinner, lobsterdinner_spice_garlic, lobsterdinner_spice_sugar, lobsterdinner_spice_chili, lobsterdinner_spice_salt, 龙虾汤, 龙虾正餐]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/foodaffinity.lua, containers.lua, cooking.lua, languages/chinese_s.po, prefabs/oceanfishdef.lua, prefabs/preparedfoods.lua, prefabs/waxwell.lua, prefabs/wobster.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 龙虾汤与龙虾正餐（lobsterbisque、lobsterdinner）

## 快速判断

- 两菜都检查普通龙虾陆态的确切名字 `wobster_sheller_land`。龙虾汤还要冷冻值项，优先级 30；龙虾正餐还要实际黄油，肉类值与鱼类值至少各 1，并且没有冷冻值项，优先级 25。[龙虾汤](../../../raw/current/scripts/preparedfoods.lua#L677-L689)、[龙虾正餐](../../../raw/current/scripts/preparedfoods.lua#L692-L707)
- 普通陆态龙虾本身就贡献肉类值 1 与鱼类值 1，正餐通过时可由它满足这两个定量门槛。是否成为最终成品仍由同锅候选决定。[普通陆态登记](../../../raw/current/scripts/cooking.lua#L153-L153)、[正餐条件](../../../raw/current/scripts/preparedfoods.lua#L692-L698)、[优先级](../../../raw/current/scripts/cooking.lua#L238-L265)

## 注册与构造

| 基础名与实际注册族 | 原版数据与名称 |
|---|---|
| 龙虾汤 `lobsterbisque`、`lobsterbisque_spice_garlic`、`lobsterbisque_spice_sugar`、`lobsterbisque_spice_chili`、`lobsterbisque_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L677-L689)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L347545-L347547) |
| 龙虾正餐 `lobsterdinner`、`lobsterdinner_spice_garlic`、`lobsterdinner_spice_sugar`、`lobsterdinner_spice_chili`、`lobsterdinner_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L692-L707)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L347550-L347552) |

基础键赋给 `name`，四种调味派生登记各自名称。成品调用 `Prefab(data.name, …)` 注册，调味版显示用 `SPICE_*_FOOD` 模板代入基础菜名，如「甜龙虾汤」和「咸的龙虾正餐」。[基础键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[注册工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 陆态原料、候选与收益

| 料理 | 本菜 `test` 与优先级 | 基础生命／饥饿／理智 | 基础保质／烹饪系数 |
|---|---|---|---|
| 龙虾汤 | `names.wobster_sheller_land` 与 `tags.frozen` 存在。优先级 30。[配方](../../../raw/current/scripts/preparedfoods.lua#L677-L689) | 60／25／10 | 10 日／0.5 |
| 龙虾正餐 | `names.wobster_sheller_land` 与 `names.butter` 存在、`tags.meat >= 1`、`tags.fish >= 1`、无 `tags.frozen`。优先级 25。[配方](../../../raw/current/scripts/preparedfoods.lua#L692-L707) | 60／37.5／50 | 15 日／1 |

基础数值取自 [TUNING](../../../raw/current/scripts/tuning.lua#L2031-L2073)。保质与出锅鲜度的关系见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|共用保质规则]]。

- **食材按当前 Prefab 键。** 进普通锅、便携锅与档案馆锅的槽位均经过 `IsCookingIngredient(item.prefab)`。`wobster_sheller_land` 登记肉、鱼各 1，水体 `wobster_sheller`、月光种、`wobster_sheller_dead` 和 `wobster_sheller_dead_cooked` 均未登记进原版炖锅食材表，也不能替代这两道菜的 `names.wobster_sheller_land`。普通活虾可用单件烤制链变成 `wobster_sheller_dead_cooked`，烤过的产物已换键。[槽位与锅具](../../../raw/current/scripts/containers.lua#L373-L390)、[登记与别名](../../../raw/current/scripts/cooking.lua#L153-L186)、[普通与月光陆态](../../../raw/current/scripts/prefabs/wobster.lua#L422-L441)、[注册](../../../raw/current/scripts/prefabs/wobster.lua#L542-L547)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L677-L698)
- **冷冻值与黄油分别检查。** 冰各计 1 点冷冻值，物品态冰鲷鱼 `oceanfish_medium_8_inv` 也带 1 点冷冻值。配料有普通陆态龙虾时，两项均可满足汤的冷冻检查；同锅的正餐会被关。黄油虽登记乳制品值与油脂值，正餐直接读 `names.butter`，其他乳制品不能替代该名字门槛。[冰和黄油](../../../raw/current/scripts/cooking.lua#L133-L137)、[海鱼入锅登记](../../../raw/current/scripts/cooking.lua#L118-L123)、[冰鱼食材表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L165-L166)、[冰鲷鱼条目](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L928-L932)、[取值](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L968-L969)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L349245-L349247)、[两菜判定](../../../raw/current/scripts/preparedfoods.lua#L677-L698)
- **无冷冻时继续比同锅优先级。** 一份普通陆态龙虾、一份黄油、两份 `fishmeat` 合计肉与鱼各 3，可同时通过正餐与 [[reference/prefabs/crockpot-surf-and-turf|海鲜牛排]] 的条件。优先级 30 的牛排高于正餐的 25；比较结论只说明正餐在这类候选集合中会被淘汰。[鱼肉与黄油](../../../raw/current/scripts/cooking.lua#L117-L137)、[龙虾值](../../../raw/current/scripts/cooking.lua#L153-L153)、[牛排与正餐](../../../raw/current/scripts/preparedfoods.lua#L662-L698)、[优先级](../../../raw/current/scripts/cooking.lua#L238-L265)

## 食用端与关联入口

- 麦斯威尔给 `lobsterdinner` 登记饥饿偏好倍率 1.4，四个调味版可回到相同基础键。食物仍新鲜时，该偏好使 `edible:GetHunger` 从基础 37.5 得到 52.5，再经过食用端。龙虾汤是不同的基础键。[角色接线](../../../raw/current/scripts/prefabs/waxwell.lua#L308-L308)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354710-L354712)、[偏好常量](../../../raw/current/scripts/tuning.lua#L2077-L2082)、[基础键匹配](../../../raw/current/scripts/components/foodaffinity.lua#L56-L97)、[饥饿计算](../../../raw/current/scripts/components/edible.lua#L96-L118)
- 两道基础配置均为 `MEAT`、无腹温字段，因此辣味版进入缺省加热分支，食者实际获得升温仍由 `edible` 的条件决定。两道基础浮水参数均为 `med`、偏移 0.05 和缩放三元组 0.65／0.6／0.65。调味位的参数和食用差异见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[汤字段](../../../raw/current/scripts/preparedfoods.lua#L677-L689)、[正餐字段](../../../raw/current/scripts/preparedfoods.lua#L692-L707)、[派生](../../../raw/current/scripts/spicedfoods.lua#L39-L58)、[腹温门槛](../../../raw/current/scripts/components/edible.lua#L201-L208)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 普通锅、便携锅与档案馆锅用基础表，香料站用调味表 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|工厂与锅具]]；[登记](../../../raw/current/scripts/cooking.lua#L189-L208) |
| 关联 Prefab | 龙虾陆态供两菜计名，正餐还需黄油 | [[reference/prefabs/wobster#数值与熟制|龙虾各态与熟制]]、[[reference/prefabs/butter#烹饪用途|黄油烹饪用途]]；[配方](../../../raw/current/scripts/preparedfoods.lua#L677-L698) |
| 曼德拉草汤 | 与龙虾汤同锅竞争的例子 | [[reference/prefabs/crockpot-mandrake-soup#锅内候选与催眠边界|曼德拉草汤的候选比较]] |
| 海鲜杂烩 | 便携锅与龙虾汤的同分投料例 | [[reference/prefabs/crockpot-bone-soup-and-moqueca#配料门槛与候选|海鲜杂烩的候选比较]] |
| `edible` 与库存 | 主模拟按各菜字段装配食性、鲜度、堆叠和库存 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|共同装配]]；[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147) |

## 验证记录

- 源码审阅（2026-11-19，Steam build 26474873）覆盖十个注册及简中显示、龙虾入锅形态和黄油／冷冻门槛、所列竞争与麦斯威尔食物偏好。
- 未覆盖其余四槽组合、捕获与单件烤制的实机流程、资产实显和模组。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
