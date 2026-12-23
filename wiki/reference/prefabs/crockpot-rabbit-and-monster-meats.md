---
title: "炖兔子与怪物千层饼（bunnystew、monsterlasagna）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "核对炖兔子的低肉值与冷冻值门槛、怪物千层饼的怪物值与便携锅竞争，以及两菜调味后的温度和食用负效应边界。"
aliases: [bunnystew, bunnystew_spice_garlic, bunnystew_spice_sugar, bunnystew_spice_chili, bunnystew_spice_salt, monsterlasagna, monsterlasagna_spice_garlic, monsterlasagna_spice_sugar, monsterlasagna_spice_chili, monsterlasagna_spice_salt, 炖兔子, 炖兔肉, 怪物千层饼, 怪物值配方, 低肉值炖菜]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [preparedfoods.lua, preparedfoods_warly.lua, cooking.lua, spicedfoods.lua, prefabs/preparedfoods.lua, prefabs/oceanfishdef.lua, prefabs/webber.lua, tuning.lua, components/edible.lua, components/eater.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 炖兔子与怪物千层饼（bunnystew、monsterlasagna）

## 快速判断

- 炖兔子的配方查肉值项存在且 <1、冷冻值 ≥2、不可食值项缺失。所用的肉由原料标签判定，小肉和蛙腿都可提供 0.5 肉值；无须找原料名为 `rabbit` 的对象。[配方](../../../raw/current/scripts/preparedfoods.lua#L970-L977)、[肉值登记](../../../raw/current/scripts/cooking.lua#L106-L109)
- 怪物千层饼查怪物值 ≥2 且不可食值项缺失，树枝会挡掉它。便携锅另收录同一判定且优先级更高的怪物鞑靼。千层饼的生命与理智基础值为负，韦伯的强健胃靠成品的 `monstermeat` 标签跳过负值。[千层饼](../../../raw/current/scripts/preparedfoods.lua#L308-L320)、[树枝](../../../raw/current/scripts/cooking.lua#L134-L134)、[鞑靼](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L175)、[强健胃接线](../../../raw/current/scripts/prefabs/webber.lua#L121-L126)、[负值门禁](../../../raw/current/scripts/components/eater.lua#L166-L169)
- 工厂、保质、调味工作台共用条件见[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `bunnystew`（炖兔子） | `bunnystew_spice_garlic`、`bunnystew_spice_sugar`、`bunnystew_spice_chili`、`bunnystew_spice_salt` |
| `monsterlasagna`（怪物千层饼） | `monsterlasagna_spice_garlic`、`monsterlasagna_spice_sugar`、`monsterlasagna_spice_chili`、`monsterlasagna_spice_salt` |

上表十个成品由基础菜键和四种调味数据展开后，以各自 `data.name` 注册。基础菜配方都入普通锅、便携锅及远古档案馆锅的配方表；便携锅的可达性还受更高优先级配方限制。四款调味配方注册于香料站，靠菜名与香料名匹配。[基础键赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成输入](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[实际注册返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[配方表分流](../../../raw/current/scripts/cooking.lua#L189-L207)

基础中文名取 [BUNNYSTEW](../../../raw/current/scripts/languages/chinese_s.po#L342735-L342737) 与 [MONSTERLASAGNA](../../../raw/current/scripts/languages/chinese_s.po#L348375-L348377)；调味名由 [DisplayNameFn](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37) 按基础名套入 [蒜香](../../../raw/current/scripts/languages/chinese_s.po#L352600-L352602)、[甜](../../../raw/current/scripts/languages/chinese_s.po#L352620-L352622)、[辣](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352592)、[咸的](../../../raw/current/scripts/languages/chinese_s.po#L352610-L352612) 模板，构造时 [接入显示名回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L87)。例如 `monsterlasagna_spice_salt` 显示「咸的怪物千层饼」。

## 配方与基础收益

三维按生命／饥饿／理智，保质为成品预设的满新鲜度天数，烹调为数据字段 `cooktime` 倍率。

| 菜 | 候选条件 | 优先级 | 食性 | 三维 | 保质／烹调 |
|---|---|---|---|---|---|
| 炖兔子 | 肉值项存在且 <1，冷冻值 ≥2，不存在 `inedible` 项 | 1 | `MEAT` | +20／+37.5／+5 | 10 天／0.5 |
| 怪物千层饼 | 怪物值 ≥2，不存在 `inedible` 项 | 10 | 主 `MEAT`，次 `MONSTER`；另带 `monstermeat` 标签 | −20／+37.5／−20 | 6 天／0.5 |

依据 [炖兔子](../../../raw/current/scripts/preparedfoods.lua#L970-L988)、[千层饼](../../../raw/current/scripts/preparedfoods.lua#L308-L320)、[生命与理智](../../../raw/current/scripts/tuning.lua#L2035-L2047)、[保质与热量](../../../raw/current/scripts/tuning.lua#L2053-L2074)，工厂的 [标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L75-L79) 与 [食性写值](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123) 各有独立入口。

### 炖兔子的冷冻条件与升温

- **配菜看冷冻值。** 冰各计 1 冷冻值，配方读取 `tags.frozen`。冰鲷鱼库存态也登记冷冻值 1，同时带肉值 1，放入就会使肉值达不到 <1 的门槛。树枝计 `inedible=1`，也会被挡掉。对比原料标签与出菜竞争时可用[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|候选与优先级]]。[树枝和冰](../../../raw/current/scripts/cooking.lua#L134-L137)、[海鱼库存态食材登记](../../../raw/current/scripts/cooking.lua#L118-L122)、[冰鲷鱼配置](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L928-L969)、[冰鲷鱼标签常量](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L166-L166)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L349245-L349247)
- **短温食。** 基础版设腹内温度偏移 +40、持续 5 秒，实际偏移受食物冷却与食者组件影响。辣味保留 +40，将时长至少抬到 15 秒并设 `nochill`；此配方取 15 秒。[配方温度](../../../raw/current/scripts/preparedfoods.lua#L979-L988)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[辣味分支](../../../raw/current/scripts/spicedfoods.lua#L47-L56)、[食用与冷却](../../../raw/current/scripts/components/edible.lua#L201-L207)、[冷却守卫](../../../raw/current/scripts/components/edible.lua#L238-L247)

### 怪物千层饼的竞争与食者结算

- **怪物值来自标签。** 怪物肉和榴莲各标记 1 怪物值，怪物值达标仍须过无不可食项门槛。普通锅中优先级高于 10 的其他配方也可获胜。便携锅遇到合格的千层饼候选时，[[reference/prefabs/crockpot-monster-tartare#怪物值与同锅竞争|怪物鞑靼]] `monstertartare` 的同一判定同时成立，优先级 30 把千层饼筛掉。[怪物值登记](../../../raw/current/scripts/cooking.lua#L92-L109)、[千层饼测试](../../../raw/current/scripts/preparedfoods.lua#L308-L317)、[便携锅额外配方](../../../raw/current/scripts/cooking.lua#L189-L203)、[鞑靼测试](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L175)、[鞑靼简中名](../../../raw/current/scripts/languages/chinese_s.po#L348390-L348392)、[筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **盐味不会把负生命值变成治疗。** 普通食者结算该负值、未触发特殊食用分支且无其他修正时，盐味让 `GetHealth` 将 −20 乘 1.25，得 −25。理智仍有 −20 的基础值。成品及调味浅拷贝保留 `monstermeat` 标签；韦伯设 `strongstomach` 后，`Eater:Eat` 在计算负生命、负理智数值前分别跳过两项，仍可算饥饿。辣味千层饼从基础版无温度字段进入加温分支，写 +40／15 秒与 `nochill`。[盐倍率](../../../raw/current/scripts/tuning.lua#L4635-L4637)、[负生命与倍率](../../../raw/current/scripts/components/edible.lua#L121-L142)、[调味继承](../../../raw/current/scripts/spicedfoods.lua#L25-L41)、[千层饼标签](../../../raw/current/scripts/preparedfoods.lua#L312-L319)、[韦伯接线](../../../raw/current/scripts/prefabs/webber.lua#L121-L126)、[强健胃判断](../../../raw/current/scripts/components/eater.lua#L166-L169)、[三维分支](../../../raw/current/scripts/components/eater.lua#L203-L241)、[辣味温度](../../../raw/current/scripts/spicedfoods.lua#L47-L56)

## 关联机制导航

| 类型／对象 | 在本页的作用 | 入口 |
|---|---|---|
| 小肉、冰 | 小肉提供 0.5 肉值，冰提供 1 冷冻值；二者参与炖兔子的候选判定 | [[reference/prefabs/smallmeat|小肉的三态]]、[[reference/prefabs/ice|冰]]、[食材登记](../../../raw/current/scripts/cooking.lua#L106-L109)、[冰登记](../../../raw/current/scripts/cooking.lua#L137-L137) |
| 怪物肉、榴莲 | 提供怪物值，供千层饼等配方测试 | [[reference/prefabs/monstermeat#消费端|怪物肉的料理用途]]、[[reference/prefabs/farm-crops-fruit#榴莲的怪物食性|榴莲的怪物值]] |
| 酿夜帽 | 同锅竞争 | [[reference/prefabs/crockpot-mushroom-cake-and-bait#配料门槛与基础收益|酿夜帽的配料门槛与竞争]] |
| `edible`、`perishable`、`eater` | 工厂在主模拟写入基础收益和食性，鲜度影响实际收益，食者判定角色例外 | [[reference/components/edible|edible]]、[[reference/components/perishable|perishable]]、[[reference/components/eater|eater]]、[构造边界](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L123)、[腐败设置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L142-L146) |
| `portablecookpot`、`portablespicer` | 便携锅另加沃利专属候选；香料站处理基础成品和香料键 | [[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/prefabs/portable-spicer|便携香料站]] |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两个基础键、八款调味变体、配方门槛与便携锅覆盖、简中命名链、生命负值和强健胃判断、温度数据和接线。
- 未穷尽其他竞争配方、角色和宠物的食用修正、资产实显或模组注入。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
