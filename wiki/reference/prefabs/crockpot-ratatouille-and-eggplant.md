---
title: "蔬菜杂烩与酿茄子（ratatouille、stuffedeggplant）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "蔬菜杂烩的候选条件要求至少 0.5 点蔬菜值，排除肉与不可食项。酿茄子要求生熟茄子之一与超过 1 点蔬菜值，还用于领养芽葱。"
aliases: [ratatouille, ratatouille_spice_garlic, ratatouille_spice_sugar, ratatouille_spice_chili, ratatouille_spice_salt, stuffedeggplant, stuffedeggplant_spice_garlic, stuffedeggplant_spice_sugar, stuffedeggplant_spice_chili, stuffedeggplant_spice_salt, 蔬菜杂烩, 酿茄子, 酿茄子配料, 芽葱领养食材]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/builder.lua, components/crittertraits.lua, components/eater.lua, components/edible.lua, components/perishable.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, networking.lua, prefabs/critters.lua, prefabs/preparedfoods.lua, preparedfoods.lua, recipe.lua, recipes.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蔬菜杂烩与酿茄子（ratatouille、stuffedeggplant）

## 快速判断

- 蔬菜杂烩用累计蔬菜值作门槛，优先级 0。酿茄子的候选条件为有 `eggplant` 或 `eggplant_cooked`，且累计蔬菜值严格大于 1，优先级为 1。两菜同时命中时，优先级 1 的酿茄子压过杂烩，仍要与锅内其他配方比较。[蔬菜杂烩](../../../raw/current/scripts/preparedfoods.lua#L240-L251)、[酿茄子](../../../raw/current/scripts/preparedfoods.lua#L63-L77)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 原味酿茄子带短时腹内升温，也按确切注册名进入芽葱的领养材料和宠物进食偏好判定。调味后会改用独立的 Prefab 名。[升温配置](../../../raw/current/scripts/preparedfoods.lua#L63-L75)、[领养配方](../../../raw/current/scripts/recipes.lua#L828-L828)、[宠物偏好](../../../raw/current/scripts/prefabs/critters.lua#L386-L387)、[调味名](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 蔬菜杂烩 `ratatouille`、`ratatouille_spice_garlic`、`ratatouille_spice_sugar`、`ratatouille_spice_chili`、`ratatouille_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L240-L251)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L351280-L351282) |
| 酿茄子 `stuffedeggplant`、`stuffedeggplant_spice_garlic`、`stuffedeggplant_spice_sugar`、`stuffedeggplant_spice_chili`、`stuffedeggplant_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L63-L77)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L352900-L352902) |

两道菜合计 10 个注册。基础表与调味派生表分别交给同一工厂，`data.name` 为实际 Prefab 名，食用组件在主模拟装配。调味版的显示回调把基础菜名代入原版 `SPICE_*_FOOD` 模板，例如「辣酿茄子」。共用构造与调味规则见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础数据键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[调用派生](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[主模拟装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L124)、[名称回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

两菜都是 `FOODTYPE.VEGGIE`，三维按生命／饥饿／理智排列。保质为基础配置，实际出锅比例见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。三种锅具均登记两道基础菜，烹饪系数由 `stewer` 用于计算等待时间。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L203)、[三维与保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2072)、[日长](../../../raw/current/scripts/tuning.lua#L19-L23)、[基准倍率](../../../raw/current/scripts/tuning.lua#L41-L47)、[等待时间](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 料理 | `test` 与优先级 | 基础三维／保质／烹饪系数 |
|---|---|---|
| 蔬菜杂烩 | `tags.veggie >= 0.5`，且 `tags.meat`、`tags.inedible` 均缺省。优先级 0。[食谱](../../../raw/current/scripts/preparedfoods.lua#L240-L251) | 3／25／5，15 日，1 |
| 酿茄子 | `eggplant` 或 `eggplant_cooked` 至少一份，且 `tags.veggie > 1`。本条 `test` 对肉值、不可食值无额外限制。优先级 1。[食谱](../../../raw/current/scripts/preparedfoods.lua#L63-L77) | 3／37.5／5，15 日，2 |

- 生熟茄子各给 1 点蔬菜值，单份只达到 1。若再配一份 `green_cap`，蔬菜值达到 1.5，两道菜在其余两槽都只补 `ice` 时均通过自身 `test`。锅具对原料名和累计值分开计数，仍从当锅最高优先级组选择。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[茄子与蘑菇](../../../raw/current/scripts/cooking.lua#L100-L104)、[冰](../../../raw/current/scripts/cooking.lua#L137-L137)、[计数与候选](../../../raw/current/scripts/cooking.lua#L217-L265)
- 茄子、土豆、洋葱、大蒜各一份是酿茄子的 `card_def` 示例。配料条件由 `test` 决定，其他作物可以补足蔬菜值，名称门槛仍须由生熟茄子之一满足。[酿茄子定义](../../../raw/current/scripts/preparedfoods.lua#L63-L77)、[菜谱卡登记](../../../raw/current/scripts/cooking.lua#L189-L198)

## 腹内升温与调味

- 酿茄子的基础腹内升温输入为 +40，持续 5 秒。蒜香、甜、咸三款沿用该配置，辣味保留 +40、延长到 15 秒并设 `nochill`。蔬菜杂烩基础省略温度字段，辣味以缺省分支设 +40、15 秒、`nochill`。四种原版调味的倍率表只有盐的健康项，因此不额外调整这里的温度配置。[两菜温度](../../../raw/current/scripts/preparedfoods.lua#L63-L75)、[杂烩配置](../../../raw/current/scripts/preparedfoods.lua#L240-L251)、[调味温度](../../../raw/current/scripts/spicedfoods.lua#L25-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[倍率表](../../../raw/current/scripts/tuning.lua#L4635-L4639)
- 原味酿茄子和沿用其温度的三款可以随时间丢失食物侧热量。食物冷却累加以正温且无 `nochill` 为门槛。食用者有 `temperature`，食物的温差和时长非零、`chill < 1` 时才能设置腹内温差，传入的正温差按 `1 - chill` 缩减。常规体温更新在当前体温低于 62 时将正温差加到温度变化计算项。[食物冷却入口](../../../raw/current/scripts/components/perishable.lua#L198-L206)、[冷却门槛](../../../raw/current/scripts/components/edible.lua#L238-L241)、[进食门槛](../../../raw/current/scripts/components/edible.lua#L183-L208)、[体温结算](../../../raw/current/scripts/components/temperature.lua#L417-L423)、[体温阈值](../../../raw/current/scripts/tuning.lua#L2336-L2342)

## 酿茄子与芽葱

- 芽葱 `critter_bulbin` 的领养配方 `critter_bulbin_builder` 登记 1 个 `onion` 和 1 份原味 `stuffedeggplant`，使用 `TECH.ORPHANAGE_ONE` 和皮肤解锁。菜单检查库存中的确切材料类型，调味版的不同 Prefab 名无法满足该材料项。通过配方已知或可原型制作的科技分支后，菜单校验请求的皮肤，实际建造拒绝缺少有效皮肤、宠物栏不可用或已有 `critter` 宠物的情况。[芽葱简中](../../../raw/current/scripts/languages/chinese_s.po#L344575-L344577)、[配方](../../../raw/current/scripts/recipes.lua#L828-L828)、[解锁分类](../../../raw/current/scripts/recipe.lua#L124-L131)、[库存检查](../../../raw/current/scripts/components/builder.lua#L918-L933)、[已知配方分支](../../../raw/current/scripts/components/builder.lua#L1041-L1055)、[原型制作分支](../../../raw/current/scripts/components/builder.lua#L1079-L1086)、[皮肤有效性](../../../raw/current/scripts/networking.lua#L173-L182)、[宠物栏门禁](../../../raw/current/scripts/components/builder.lua#L664-L669)、[缺皮肤拒绝](../../../raw/current/scripts/components/builder.lua#L680-L682)
- 芽葱把 `favoritefood` 设为 `stuffedeggplant`。宠物成功进食并触发 `oneat` 后，`crittertraits` 按 Prefab 名精确匹配偏好，原味酿茄子给 `wellfed` 食物品质因子 5，仍带 `preparedfood` 的调味版走普通锅料理因子 4，两者再乘食物鲜度和宠物状态的倍率。见 [[reference/components/crittertraits|宠物性格计分]]。[芽葱配置](../../../raw/current/scripts/prefabs/critters.lua#L386-L387)、[偏好接线](../../../raw/current/scripts/prefabs/critters.lua#L204-L208)、[性格组件](../../../raw/current/scripts/prefabs/critters.lua#L262-L263)、[进食事件](../../../raw/current/scripts/components/eater.lua#L270-L276)、[监听](../../../raw/current/scripts/components/crittertraits.lua#L116-L125)、[品质与鲜度倍率](../../../raw/current/scripts/components/crittertraits.lua#L48-L62)、[成品标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 茄子与烤茄子 | 生熟两形态均计入酿茄子的名称门槛 | [[reference/prefabs/farm-crops-fruit#注册与构造|蔬果作物]]；[食材登记](../../../raw/current/scripts/cooking.lua#L100-L104)、[实际判定](../../../raw/current/scripts/preparedfoods.lua#L63-L65) |
| 炖锅与调味站 | 炖锅计算基础 `test` 并筛选优先级，香料站按已有基础菜和香料拼配 | [[reference/components/stewer]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|香料站配方]]；[不同锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[筛选](../../../raw/current/scripts/cooking.lua#L238-L265) |
| 成品组件与浮水 | 两菜工厂共用库存与食用组件。原味杂烩传入 `med` 浮水及缩放 0.68，原味酿茄子传入 `small` 及 0.8，调味后使用统一浮水参数 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件与浮水接线]]；[杂烩浮水](../../../raw/current/scripts/preparedfoods.lua#L248-L250)、[酿茄子浮水](../../../raw/current/scripts/preparedfoods.lua#L73-L76)、[调味浮水](../../../raw/current/scripts/spicedfoods.lua#L37-L45)、[工厂接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94) |

## 验证记录

- 源码审阅为 2026-11-19、Steam build 26474873。核对注册与简中名、锅具分流、候选门槛与基础收益、调味和腹内升温、芽葱领养材料与偏好消费。
- 未覆盖整表四槽配方组合、各种保鲜环境的实际温度曲线、皮肤菜单和进食动画实显。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
