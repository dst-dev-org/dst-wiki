---
title: "果酱与水果圣代（jammypreserves、fruitmedley）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "果酱有果值即可进入候选，同时排除肉值、菜值和不可食值。水果圣代要求果值至少 3，排除肉值和菜值，允许不可食填料。两菜的优先级均为 0，水果圣代带短时腹温冷却。"
aliases: [jammypreserves, jammypreserves_spice_garlic, jammypreserves_spice_sugar, jammypreserves_spice_chili, jammypreserves_spice_salt, fruitmedley, fruitmedley_spice_garlic, fruitmedley_spice_sugar, fruitmedley_spice_chili, fruitmedley_spice_salt, 果酱, 水果圣代, 果盘, 水果锅料理]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 果酱与水果圣代（jammypreserves、fruitmedley）

## 快速判断

- 果酱与水果圣代都按累计果值筛选，且排除肉值和菜值。果酱只要求有果值，另排除不可食值。水果圣代要求果值至少 3，允许不可食填料。[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L252-L279)
- 两菜优先级均为 0、默认权重均为 1。同时命中且没有更高优先级候选时，两菜按相同权重参与抽选。果酱与什锦干果的竞争例见 [[reference/prefabs/crockpot-trail-mix-and-waffles#配方与基础收益|什锦干果的食谱卡]]。[数据](../../../raw/current/scripts/preparedfoods.lua#L252-L279)、[默认权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[筛选与抽选](../../../raw/current/scripts/cooking.lua#L238-L288)
- 三种锅具均登记这两道基础菜。基础水果圣代的腹温冷却参数为 −40、5 秒，辣味变体保留该配置。[分锅登记](../../../raw/current/scripts/cooking.lua#L189-L208)、[水果圣代配置](../../../raw/current/scripts/preparedfoods.lua#L265-L279)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[辣味改写](../../../raw/current/scripts/spicedfoods.lua#L25-L58)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `jammypreserves` | `jammypreserves_spice_garlic`、`jammypreserves_spice_sugar`、`jammypreserves_spice_chili`、`jammypreserves_spice_salt` | [果酱](../../../raw/current/scripts/languages/chinese_s.po#L346925-L346927) |
| `fruitmedley` | `fruitmedley_spice_garlic`、`fruitmedley_spice_sugar`、`fruitmedley_spice_chili`、`fruitmedley_spice_salt` | [水果圣代](../../../raw/current/scripts/languages/chinese_s.po#L345805-L345807) |

基础表将键写入 `data.name`，调味表由基础键和小写调味键拼接新名。两者由共用工厂调用 `Prefab(data.name, ...)` 注册。主模拟侧按数据装配库存、食用和腐败组件。调味成品使用基础名填入对应简中显示模板，例如 `fruitmedley_spice_chili` 的基本显示名为「辣水果圣代」。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四调味键与派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[取名回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

三维按生命／饥饿／理智排列。两菜均为 `FOODTYPE.VEGGIE`，`cooktime = 0.5`。烹调时间另乘锅具倍率，保质以默认游戏日计。[两菜数据](../../../raw/current/scripts/preparedfoods.lua#L252-L279)、[三维常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[饥饿常量](../../../raw/current/scripts/tuning.lua#L2068-L2074)、[计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 成品 | 候选条件 | 三维 | 基础保质 |
|---|---|---|---|
| 果酱 | 有 `fruit`，无 `meat`、`veggie`、`inedible` | +3／+37.5／+5 | 15 天 |
| 水果圣代 | `fruit ≥ 3`，无 `meat`、`veggie` | +20／+25／+5 | 6 天 |

- **果值按投料累计。** 普通浆果与多汁浆果生熟各给 0.5 果值，石榴、洞穴香蕉和火龙果生熟各给 1。四份浆果合计 2，只达到果酱的果值要求。三份石榴配一份浆果使两菜同时命中，三份石榴配一根树枝仍命中水果圣代，树枝的 `inedible = 1` 会挡掉果酱。[生熟值展开](../../../raw/current/scripts/cooking.lua#L46-L64)、[果值](../../../raw/current/scripts/cooking.lua#L85-L95)、[树枝](../../../raw/current/scripts/cooking.lua#L134)、[标签累计](../../../raw/current/scripts/cooking.lua#L217-L231)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L252-L279)
- **果值与怪物值各自累计。** 榴莲生熟各有 1 果值和 1 怪物值。两道水果菜的测试均允许怪物值。两份榴莲、一份石榴和一根树枝满足水果圣代的测试，树枝也排除了同样会读取怪物值的怪物千层饼候选，以及便携锅里的怪物鞑靼候选。[榴莲](../../../raw/current/scripts/cooking.lua#L95)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L252-L279)、[怪物千层饼](../../../raw/current/scripts/preparedfoods.lua#L308-L311)、[便携锅追加配方](../../../raw/current/scripts/cooking.lua#L200-L203)、[怪物鞑靼](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L167)

## 腹温与调味

- 水果圣代的 `temperature = -40`、`temperatureduration = 5`。食用者有 `temperature` 组件且食物满足 `edible` 的温度分支时，食用回调设置腹温参数。体温更新在当前体温高于冷食阈值 12 时才把该负值计入温度变化计算。[配置](../../../raw/current/scripts/preparedfoods.lua#L265-L279)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[消费条件](../../../raw/current/scripts/components/edible.lua#L188-L208)、[腹温计时](../../../raw/current/scripts/components/temperature.lua#L94-L101)、[体温更新](../../../raw/current/scripts/components/temperature.lua#L417-L423)
- 基础果酱未设置腹温，辣果酱获 +40、15 秒和 `nochill`。辣水果圣代沿用 −40、5 秒，因为辣味分支只补缺失的腹温，或延长已有的正腹温。[两菜配置](../../../raw/current/scripts/preparedfoods.lua#L252-L279)、[辣味改写](../../../raw/current/scripts/spicedfoods.lua#L25-L58)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 浆果、石榴、火龙果、榴莲与洞穴香蕉 | 生熟都供果值，相关页记录原料取得和直接食用 | [[reference/prefabs/wild-berries|生熟浆果]]、[[reference/prefabs/farm-crops-fruit#生熟两态数值|蔬果作物]]、[[reference/prefabs/tropical-gathered-fruits#生熟两态数值|洞穴香蕉]] |
| 锅料理共用逻辑 | 普通、便携、档案馆锅共享这两道基础菜，调味配方进入便携香料站配方表 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅（2026-11-20，Steam build 26474873）覆盖基础与调味注册、简中命名、果值和候选条件、基础收益、保质及腹温。
- 四槽投料组合、全部食者修正和客户端显示实况未逐一核验。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
