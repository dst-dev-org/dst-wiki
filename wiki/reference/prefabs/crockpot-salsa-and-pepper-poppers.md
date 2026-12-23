---
title: "生鲜萨尔萨酱与爆炒填馅辣椒（salsa、pepperpopper）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "生鲜萨尔萨酱认生熟番茄和洋葱并排除肉、不可食值及蛋；爆炒填馅辣椒认生熟辣椒和至多 1.5 点肉值，原味的腹内热效应随食物冷却衰减。"
aliases: [salsa, salsa_spice_garlic, salsa_spice_sugar, salsa_spice_chili, salsa_spice_salt, pepperpopper, pepperpopper_spice_garlic, pepperpopper_spice_sugar, pepperpopper_spice_chili, pepperpopper_spice_salt, 生鲜萨尔萨酱, 爆炒填馅辣椒]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/eater.lua, components/perishable.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 生鲜萨尔萨酱与爆炒填馅辣椒（salsa、pepperpopper）

## 快速判断

- 生鲜萨尔萨酱认番茄和洋葱的生熟键，且排除肉、不可食值和蛋。爆炒填馅辣椒认生熟辣椒，要求肉值存在且不超过 1.5，排除不可食值。两者优先级均为 20。[萨尔萨酱食谱](../../../raw/current/scripts/preparedfoods.lua#L602-L613)、[填馅辣椒食谱](../../../raw/current/scripts/preparedfoods.lua#L616-L629)
- 萨尔萨酱是蔬菜类食物，基础理智 +33。填馅辣椒是肉类食物，基础理智 −5，并配置腹内升温差 40、持续 15 秒。填馅辣椒的辣味版保留这组温度参数并设置 `nochill`。[食用配置](../../../raw/current/scripts/preparedfoods.lua#L602-L629)、[理智常量](../../../raw/current/scripts/tuning.lua#L2043-L2047)、[升温常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 生鲜萨尔萨酱 `salsa`、`salsa_spice_garlic`、`salsa_spice_sugar`、`salsa_spice_chili`、`salsa_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L602-L613)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L351705-L351707) |
| 爆炒填馅辣椒 `pepperpopper`、`pepperpopper_spice_garlic`、`pepperpopper_spice_sugar`、`pepperpopper_spice_chili`、`pepperpopper_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L616-L629)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L349565-L349567) |

两道菜合计 10 个注册。基础表与调味派生表把各自的 `data.name` 交给同一成品工厂。调味版用 `displaynamefn` 将基础简中名代入 `SPICE_*_FOOD` 模板，例如「辣爆炒填馅辣椒」。详见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味键](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L87)、[取名次序](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维依次为生命／饥饿／理智。两菜的基础保质期均为 15 个游戏日，烹饪系数乘锅具的时间基值与倍率。出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[料理配置](../../../raw/current/scripts/preparedfoods.lua#L602-L629)、[数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)、[等待时间](../../../raw/current/scripts/components/stewer.lua#L167-L168)

| 料理 | `test` 与优先级 | 食性、基础三维与烹饪系数 |
|---|---|---|
| 生鲜萨尔萨酱 | 同时命中 `tomato`／`tomato_cooked` 和 `onion`／`onion_cooked` 两组键，且 `tags.meat`、`tags.inedible`、`tags.egg` 均缺省。优先级 20。[配方](../../../raw/current/scripts/preparedfoods.lua#L602-L613) | `FOODTYPE.VEGGIE`，3／25／33，0.5 |
| 爆炒填馅辣椒 | 有 `pepper` 或 `pepper_cooked`，`tags.meat` 存在且 `<= 1.5`，`tags.inedible` 缺省。优先级 20。[配方](../../../raw/current/scripts/preparedfoods.lua#L616-L629) | `FOODTYPE.MEAT`，30／25／−5，2 |

- 番茄、洋葱与辣椒的前述生熟态都提供 1 点蔬菜值。萨尔萨酱按两组名称键判断，可同时进入 [[reference/prefabs/crockpot-asparagus-soup-and-veg-stinger#配料门槛与基础收益|蔬菜鸡尾酒]] 的候选比较。便携锅中萨尔萨酱与 [[reference/prefabs/crockpot-frogfish-bowl-and-dragonchili-salad#配料门槛与基础收益|辣龙椒沙拉]] 的比较见对应投料例。填馅辣椒计算的是总肉值，例如 `meat` 加 `smallmeat` 合计 1.5；`cookedsmallmeat` 经烹饪表归一后也提供 0.5 点。填馅辣椒的 `test` 没有蛋值、怪物值或鱼类值的单独排除项，带这些值的食材仍须符合整锅条件，也可能命中其他配方。[蔬菜登记](../../../raw/current/scripts/cooking.lua#L100-L101)、[肉料登记](../../../raw/current/scripts/cooking.lua#L106-L117)、[熟制登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[键名归一](../../../raw/current/scripts/cooking.lua#L177-L186)、[计名与累计](../../../raw/current/scripts/cooking.lua#L217-L230)、[门槛](../../../raw/current/scripts/preparedfoods.lua#L602-L629)
- 肉值恰为 1.5、蔬菜值至少为 1.5、有生或熟辣椒且无不可食值时，填馅辣椒与 [[reference/prefabs/crockpot-flower-salad-and-hot-chili#配方与基础收益|辣椒炖肉]]（`hotchili`）都能进入候选。填馅辣椒的 20 高于辣椒炖肉的 10；总肉值超过 1.5 后，填馅辣椒已失去候选资格。最终出品取决于该炖锅全部命中的食谱。[填馅辣椒](../../../raw/current/scripts/preparedfoods.lua#L616-L629)、[辣椒炖肉](../../../raw/current/scripts/preparedfoods.lua#L425-L439)、[候选筛选与抽取](../../../raw/current/scripts/cooking.lua#L238-L284)、[辣椒炖肉简中](../../../raw/current/scripts/languages/chinese_s.po#L346735-L346737)

## 填馅辣椒的腹内升温

- 工厂在主模拟给原味填馅辣椒的 `edible` 写入温度差 40、持续 15 秒。蒜香、甜、咸三种派生继承正温配置；辣味派生走已有正温分支，保留温差并取原时长和 15 秒的较大值，在本菜仍为 15 秒，同时写入 `nochill`。原味萨尔萨酱省略温度，辣味则从缺省分支获得升温差 40、持续 15 秒和 `nochill`。[料理配置](../../../raw/current/scripts/preparedfoods.lua#L602-L629)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L123)、[调味继承](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[辣味温度分支](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)
- 正温成品可由 `perishable` 更新调用 `edible:AddChill`，持有者带 `nocool` 标签时跳过此冷却路径。辣味的 `nochill` 会使 `AddChill` 跳过正温冷却，并跳过叠堆和读档时的 `chill` 更新。食用时要求有效温度差、有效时长、`chill < 1` 与食用者有 `temperature` 组件，温差乘 `1 - chill`，时长仍按配置结算。当前体温低于 62 时，普通体温更新才把腹内正温差计入温度变化项。[冷却调用](../../../raw/current/scripts/components/perishable.lua#L198-L206)、[冷却与叠堆／读档门槛](../../../raw/current/scripts/components/edible.lua#L238-L257)、[食用者回调](../../../raw/current/scripts/components/eater.lua#L275-L276)、[食用温度门槛](../../../raw/current/scripts/components/edible.lua#L183-L208)、[调味倍率](../../../raw/current/scripts/tuning.lua#L4635-L4639)、[腹内计时](../../../raw/current/scripts/components/temperature.lua#L94-L100)、[正温应用](../../../raw/current/scripts/components/temperature.lua#L417-L423)、[门槛常量](../../../raw/current/scripts/tuning.lua#L2336-L2339)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 基础菜进入三种炖锅配方表，调味版由香料站用同名基础菜与香料出品 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|分表出品]]、[[reference/components/stewer]]；[分表注册](../../../raw/current/scripts/cooking.lua#L189-L208)、[派生判定](../../../raw/current/scripts/spicedfoods.lua#L25-L41) |
| 作物与小肉 | 作物提供菜品所需的生熟键；小肉三态可贡献肉值 | [[reference/prefabs/farm-crops-fruit]]、[[reference/prefabs/farm-crops-spice]]、[[reference/prefabs/smallmeat]]；[蔬菜登记](../../../raw/current/scripts/cooking.lua#L100-L101)、[小肉登记](../../../raw/current/scripts/cooking.lua#L106-L109)、[熟干登记](../../../raw/current/scripts/cooking.lua#L46-L72) |
| 温度与浮水 | 正温经主模拟的食物和食用者组件结算；填馅辣椒原味使用工厂默认浮水调用，萨尔萨酱和调味版各有配置 | [[reference/components/temperature]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航|共用成品接线]]；[温度结算](../../../raw/current/scripts/components/edible.lua#L201-L208)、[萨尔萨酱浮水](../../../raw/current/scripts/preparedfoods.lua#L611-L613)、[填馅辣椒配置](../../../raw/current/scripts/preparedfoods.lua#L624-L629)、[调味覆盖](../../../raw/current/scripts/spicedfoods.lua#L39-L45)、[浮水接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。覆盖 10 个成品注册与简中名称、原料键和值、候选比较、基础食用配置及腹内温差与食物冷却门槛。
- 未覆盖：全部四槽组合、其他角色进食修正、实际温度曲线、动画与浮水资源外观。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
