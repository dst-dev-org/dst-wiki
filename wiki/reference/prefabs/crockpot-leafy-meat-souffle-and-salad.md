---
title: "果冻沙拉与牛肉绿叶菜（leafymeatsouffle、meatysalad）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "果冻沙拉要求生熟叶肉合计至少两件与至少 2 点甜味值。牛肉绿叶菜要求生熟叶肉之一与至少 3 点菜值。两道基础菜登记到三种锅具，成品按肉食类型处理。"
aliases: [leafymeatsouffle, leafymeatsouffle_spice_garlic, leafymeatsouffle_spice_sugar, leafymeatsouffle_spice_chili, leafymeatsouffle_spice_salt, meatysalad, meatysalad_spice_garlic, meatysalad_spice_sugar, meatysalad_spice_chili, meatysalad_spice_salt, 果冻沙拉, 牛肉绿叶菜, 叶肉甜味料理, 叶肉菜值料理]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 果冻沙拉与牛肉绿叶菜（leafymeatsouffle、meatysalad）

## 快速判断

- 果冻沙拉需要生熟叶肉合计至少两件与至少 2 点甜味值。两份蜂蜜达到门槛，一份蜂王浆的 3 点甜味值也能补足。[果冻沙拉测试](../../../raw/current/scripts/preparedfoods.lua#L816-L831)、[甜味登记](../../../raw/current/scripts/cooking.lua#L97-L98)
- 牛肉绿叶菜指定生或熟叶肉，菜值至少 3。食谱卡用一份叶肉、两份番茄和一份胡萝卜；配方读取实际叶肉键及菜值合计。[牛肉绿叶菜测试与食谱卡](../../../raw/current/scripts/preparedfoods.lua#L833-L849)、[菜值登记](../../../raw/current/scripts/cooking.lua#L100-L104)
- 两道基础菜均在普通、便携、档案馆烹饪锅登记，成品的食物类型均为肉类。牛肉绿叶菜基础生命与饥饿收益较高，果冻沙拉的基础收益集中于理智。[分锅登记](../../../raw/current/scripts/cooking.lua#L189-L198)、[成品配置](../../../raw/current/scripts/preparedfoods.lua#L816-L849)、[生命与理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[饥饿常量](../../../raw/current/scripts/tuning.lua#L2068-L2074)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `leafymeatsouffle` | `leafymeatsouffle_spice_garlic`、`leafymeatsouffle_spice_sugar`、`leafymeatsouffle_spice_chili`、`leafymeatsouffle_spice_salt` | [果冻沙拉](../../../raw/current/scripts/languages/chinese_s.po#L347450-L347452) |
| `meatysalad` | `meatysalad_spice_garlic`、`meatysalad_spice_sugar`、`meatysalad_spice_chili`、`meatysalad_spice_salt` | [牛肉绿叶菜](../../../raw/current/scripts/languages/chinese_s.po#L348070-L348072) |

锅料理表以键写入基础成品名，调味表为两道菜分别生成四个带调味后缀的成品。共用工厂注册这些名字，并在主模拟侧按配方读取食性、基础收益与保质。调味成品显示时以基础名填入对应模板，例如 `meatysalad_spice_salt` 的基本显示名为「咸的牛肉绿叶菜」。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[香料站分表](../../../raw/current/scripts/cooking.lua#L205-L208)、[工厂与注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[名称回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[显示入口](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

| 成品 | 候选条件 | 优先级 | 三维（生命／饥饿／理智） | 基础保质 |
|---|---|---|---|---|
| 果冻沙拉 | `plantmeat` 与 `plantmeat_cooked` 合计至少 2 件，`sweetener ≥ 2` | 50 | 0／+37.5／+50 | 6 天 |
| 牛肉绿叶菜 | 有 `plantmeat` 或 `plantmeat_cooked`，`veggie ≥ 3` | 25 | +40／+75／+5 | 6 天 |

两道菜均设 `foodtype = FOODTYPE.MEAT`，`cooktime = 2`。实际计时由基础烹调时长、菜品系数与锅具倍率相乘。成品食性与能否给沃特食用的判据见[[reference/prefabs/crockpot-leafy-meat-loaf-and-burger#食用与调味边界|叶肉菜的食用条件]]。[配方表](../../../raw/current/scripts/preparedfoods.lua#L816-L849)、[生命和理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质和热量常量](../../../raw/current/scripts/tuning.lua#L2053-L2073)、[食用组件装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

- **果冻沙拉与叶肉糕。** 一份生叶肉、一份熟叶肉和两份蜂蜜，合计两份叶肉、2 点甜味值，两道菜都通过测试。优先级 50 的果冻沙拉先淘汰优先级 25 的叶肉糕。甜味门槛按值累计，使用两份叶肉、一份蜂王浆与一根树枝时仍可通过果冻沙拉的自身测试。[甜味表](../../../raw/current/scripts/cooking.lua#L97-L98)、[树枝标签](../../../raw/current/scripts/cooking.lua#L134)、[叶肉值](../../../raw/current/scripts/cooking.lua#L157)、[菜品测试](../../../raw/current/scripts/preparedfoods.lua#L782-L831)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **牛肉绿叶菜与素食堡。** 食谱卡的一份叶肉、两份番茄和一份胡萝卜让牛肉绿叶菜过测试。在这套投料里以洋葱替换一份番茄仍有 3 点菜值，并会同时通过素食堡测试，最终优先级比较保留素食堡（26）并淘汰牛肉绿叶菜（25）。若用苔藓替换胡萝卜而保留食谱卡两份番茄，苔藓同样提供 1 点菜值，可满足牛肉绿叶菜的自身测试。[菜值](../../../raw/current/scripts/cooking.lua#L100-L104)、[素食堡门槛](../../../raw/current/scripts/preparedfoods.lua#L798-L814)、[绿叶菜测试与食谱卡](../../../raw/current/scripts/preparedfoods.lua#L833-L849)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)

## 食用与调味边界

两道基础菜未配置腹温，辣味变体采用 +40、15 秒与 `nochill` 的配方配置，实际按食用者温度组件的条件写入。盐味变体在新鲜且基础乘数为 1 的 `Edible:GetHealth` 取值步骤增加 0.25，牛肉绿叶菜从 +40 到 +50，果冻沙拉的基础生命值为 0，因此这项乘算结果仍为 0。[基础配方](../../../raw/current/scripts/preparedfoods.lua#L816-L849)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度与时长](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温写入](../../../raw/current/scripts/components/edible.lua#L188-L208)、[生命取值](../../../raw/current/scripts/components/edible.lua#L121-L142)、[盐味乘数](../../../raw/current/scripts/tuning.lua#L4634-L4639)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 叶肉、甜味剂、苔藓 | 两道菜点名叶肉，分别累计甜味值或菜值 | [[reference/prefabs/plantmeat|叶肉与熟叶肉]]、[[reference/prefabs/honey#用途与消耗|蜂蜜与蜂王浆]]、[[reference/prefabs/lichen-foliage#干燥燃料与烹饪用途|苔藓的菜值]] |
| 锅料理共用逻辑 | 配方分表、食材新鲜度和香料站变体 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅（2026-11-20，Steam build 26474873）覆盖基础与调味注册、简中命名、叶肉件数与甜味值、叶肉菜候选竞争、基础三维与保质以及调味取值。
- 未穷举四槽组合和食用者修正，未检查游戏内显示或逐帧温度曲线。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
