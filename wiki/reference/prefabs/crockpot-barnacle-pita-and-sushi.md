---
title: "藤壶皮塔饼与藤壶握寿司（barnaclepita、barnaclesushi）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "核对藤壶皮塔饼和藤壶握寿司的原料键、菜值与蛋值条件、候选优先级、基础收益及各自四款调味成品。"
aliases: [barnaclepita, barnaclepita_spice_garlic, barnaclepita_spice_sugar, barnaclepita_spice_chili, barnaclepita_spice_salt, barnaclesushi, barnaclesushi_spice_garlic, barnaclesushi_spice_sugar, barnaclesushi_spice_chili, barnaclesushi_spice_salt, 藤壶皮塔饼, 藤壶握寿司, 藤壶海带料理]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [preparedfoods.lua, cooking.lua, spicedfoods.lua, prefabs/preparedfoods.lua, tuning.lua, components/edible.lua, components/stewer.lua, containers.lua, prefablist.lua, prefabs/cookingrecipecard.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 藤壶皮塔饼与藤壶握寿司（barnaclepita、barnaclesushi）

## 快速判断

- 两道菜都查 `barnacle` 或 `barnacle_cooked`。皮塔饼再查总菜值至少 0.5，握寿司查生或熟海带的精确键和总蛋值至少 1。生熟藤壶提供的鱼值与肉值相同，两种配方仍须在投料名中命中藤壶键。[皮塔饼条件](../../../raw/current/scripts/preparedfoods.lua#L710-L722)、[握寿司条件](../../../raw/current/scripts/preparedfoods.lua#L727-L740)、[藤壶食材值](../../../raw/current/scripts/cooking.lua#L155-L155)
- 生、熟、干海带各提供 0.5 菜值。生、熟两种满足握寿司的海带名条件，干海带可以作为皮塔饼的菜值来源。皮塔饼与握寿司的优先级分别为 25、30，当前锅表里同时通过时握寿司会挤出皮塔饼。[海带登记](../../../raw/current/scripts/cooking.lua#L125-L125)、[生熟干展开](../../../raw/current/scripts/cooking.lua#L46-L72)、[握寿司条件与优先级](../../../raw/current/scripts/preparedfoods.lua#L727-L736)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 成品工厂、初始新鲜度与调味细节见[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `barnaclepita`（藤壶皮塔饼） | `barnaclepita_spice_garlic`、`barnaclepita_spice_sugar`、`barnaclepita_spice_chili`、`barnaclepita_spice_salt` |
| `barnaclesushi`（藤壶握寿司） | `barnaclesushi_spice_garlic`、`barnaclesushi_spice_sugar`、`barnaclesushi_spice_chili`、`barnaclesushi_spice_salt` |

基础表将键填入 `data.name`，调味表由基础键生成四种后缀，工厂按 `Prefab(data.name, ...)` 注册这十个成品。基础菜进入普通、便携和远古档案馆三类锅的配方表，调味菜由便携香料站配方表接入。基础和调味形态均带 `preparedfood`，调味形态另带 `spicedfood`，香料站的一号槽要求前者且排除后者。[基础键补齐](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味表](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成输入](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[实际注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载登记](../../../raw/current/scripts/prefablist.lua#L960)、[配方分表](../../../raw/current/scripts/cooking.lua#L189-L207)、[成品标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L49-L73)、[香料槽过滤](../../../raw/current/scripts/containers.lua#L425-L431)

基础简中名取 [BARNACLEPITA](../../../raw/current/scripts/languages/chinese_s.po#L341785-L341787)、[BARNACLESUSHI](../../../raw/current/scripts/languages/chinese_s.po#L341795-L341797)。调味变体的 `displaynamefn` 用 `SPICE_*_FOOD` 模板插入基础名，如 `barnaclesushi_spice_garlic` 的基本显示名为「蒜香藤壶握寿司」。[模板消费](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[显示回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[蒜香模板](../../../raw/current/scripts/languages/chinese_s.po#L352600-L352602)、[甜味模板](../../../raw/current/scripts/languages/chinese_s.po#L352620-L352622)、[辣味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352592)、[咸味模板](../../../raw/current/scripts/languages/chinese_s.po#L352610-L352612)

## 配方与基础收益

三维按生命／饥饿／理智列出，为主模拟写入 `edible` 的基础值。保质以默认日长为单位，`cooktime` 是基础锅时间的倍率，实际耗时还乘锅具的倍率。

| 成品 | 候选条件 | 优先级 | 三维／基础保质 | `cooktime` |
|---|---|---|---|---|
| 藤壶皮塔饼 | 生或熟藤壶，菜值 ≥0.5 | 25 | +20／+37.5／+5，15 天 | 2 |
| 藤壶握寿司 | 生或熟藤壶，生或熟海带，蛋值 ≥1 | 30 | +40／+37.5／+15，10 天 | 0.5 |

基础型均为 `FOODTYPE.MEAT`，数据中未设温度和温度时长，成品工厂将这两字段填 0。各自辣味型从未设温度的分支获得 +40 腹温偏移、15 秒基础时长及 `nochill`。吃下后由食者的温度组件接收腹温效果。[饼数据](../../../raw/current/scripts/preparedfoods.lua#L710-L724)、[寿司数据](../../../raw/current/scripts/preparedfoods.lua#L727-L743)、[生命与理智常量](../../../raw/current/scripts/tuning.lua#L2035-L2047)、[保质常量](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[热量常量](../../../raw/current/scripts/tuning.lua#L2068-L2074)、[构造和端分界](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L123)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[辣味改写](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[食用生效条件](../../../raw/current/scripts/components/edible.lua#L188-L208)

- **食谱卡与候选竞争。** 握寿司的卡片列生藤壶 1、海带 2、鸟蛋 1。鸟蛋提供 1 蛋值，两份海带合计 1 菜值，所以这套投料同时通过握寿司和皮塔饼的判断，握寿司优先级更高。握寿司判定读的是海带键是否存在和蛋值阈值，卡上两份海带是该卡的示例配料。[卡片配料与测试](../../../raw/current/scripts/preparedfoods.lua#L727-L743)、[海带与鸟蛋登记](../../../raw/current/scripts/cooking.lua#L125-L130)、[配料汇总](../../../raw/current/scripts/cooking.lua#L217-L230)、[卡片读取](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L20-L31)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **用干海带替换。** 当投料里的海带都换成干海带时，菜值仍可进入皮塔饼的判断，而握寿司读取的两个海带键都缺失。判断其他候选时仍按当前锅具的配方表和优先级求解。[海带食材展开](../../../raw/current/scripts/cooking.lua#L46-L72)、[海带菜值](../../../raw/current/scripts/cooking.lua#L125-L125)、[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L710-L734)、[实际求解](../../../raw/current/scripts/cooking.lua#L238-L283)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 生、熟藤壶 | 两道菜的原料名条件，入锅各计 0.25 鱼值和 0.25 肉值 | [[reference/prefabs/barnacle#获得路径|藤壶入锅与获得]]、[食材值](../../../raw/current/scripts/cooking.lua#L155-L155) |
| 海带三态 | 三态都供菜值，握寿司另读生熟名 | [[reference/prefabs/kelp#关联机制导航|海带作为锅料理原料]] |
| 其余两道藤壶料理 | 菜值总量和鱼值门槛不同，候选可能重叠 | [[reference/prefabs/crockpot-barnacle-pasta-and-stuffed-fish#配方与基础收益|藤壶中细面与酿鱼头]] |
| 叶肉糕 | 藤壶皮塔饼的同优先级投料示例 | [[reference/prefabs/crockpot-leafy-meat-loaf-and-burger#配方与基础收益|叶肉和藤壶的候选竞争]] |
| `stewer`、`edible`、`perishable` | 主模拟按锅具解析候选和结算新鲜度，成品工厂设置可食类型与腐败 | [[reference/components/stewer|stewer]]、[[reference/components/edible|edible]]、[[reference/components/perishable|perishable]]、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146) |
| 食谱卡、便携香料站 | 食谱卡展示握寿司的配料样例，香料站消费基础料理和指定调料 | [[reference/prefabs/cookbook-and-recipe-cards|烹饪指南与食谱卡]]、[[reference/prefabs/portable-spicer|便携香料站]] |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两基础键与八调味注册、简中显示路径、原料门槛和候选覆盖、基础三维与保质、辣味温度与食谱卡。
- 未枚举整表四槽组合、全部食者修正、模组或客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
