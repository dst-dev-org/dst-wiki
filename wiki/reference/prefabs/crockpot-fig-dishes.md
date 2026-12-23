---
title: "无花果料理（koalefig_trunk、figatoni、figkabab）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "无花果酿象鼻查象鼻三种注册之一，无花果意面须蔬菜值至少 2 且无肉值，无花果烤串须树枝、肉值至少 1 且怪物值最多 1。三菜都接受生或熟无花果，均登记到三种锅具。"
aliases: [koalefig_trunk, koalefig_trunk_spice_garlic, koalefig_trunk_spice_sugar, koalefig_trunk_spice_chili, koalefig_trunk_spice_salt, figatoni, figatoni_spice_garlic, figatoni_spice_sugar, figatoni_spice_chili, figatoni_spice_salt, figkabab, figkabab_spice_garlic, figkabab_spice_sugar, figkabab_spice_chili, figkabab_spice_salt, 无花果酿象鼻, 无花果意面, 无花果烤串, 无花果料理]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/eater.lua, components/perishable.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 无花果料理（koalefig_trunk、figatoni、figkabab）

## 快速判断

- 三菜都查 `fig` 或 `fig_cooked`。酿象鼻另查生夏象鼻、生冬象鼻或象鼻排。意面另查至少 2 点蔬菜值并排除肉值。烤串另查实物树枝、至少 1 点肉值，且怪物值最多 1。[三道配方](../../../raw/current/scripts/preparedfoods.lua#L905-L950)
- 普通烹饪锅、便携烹饪锅和档案馆烹饪锅均登记三道基础菜。意面与烤串配置相同优先级 30，但意面要求无肉值，烤串需要肉值，两者不会同时通过配方测试。酿象鼻与烤串可同时通过测试，此时优先级 40 的酿象鼻会淘汰优先级 30 的烤串。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[三道配方](../../../raw/current/scripts/preparedfoods.lua#L905-L950)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 无花果酿象鼻 `koalefig_trunk`、`koalefig_trunk_spice_garlic`、`koalefig_trunk_spice_sugar`、`koalefig_trunk_spice_chili`、`koalefig_trunk_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods.lua#L905-L918)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L347205-L347207) |
| 无花果意面 `figatoni`、`figatoni_spice_garlic`、`figatoni_spice_sugar`、`figatoni_spice_chili`、`figatoni_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods.lua#L920-L933)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L345505-L345507) |
| 无花果烤串 `figkabab`、`figkabab_spice_garlic`、`figkabab_spice_sugar`、`figkabab_spice_chili`、`figkabab_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods.lua#L935-L951)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L345510-L345512) |

上述基础键填入 `data.name`。调味器先复制成品数据，再拼出四种注册名并以基础成品和相应香料为调味材料。工厂使用同一个注册入口，三菜共用 `cook_pot_food8` 图形构建，并按菜名选择成品符号。食用参数在主模拟写入，调味名由基础菜名代入香料译文模板。其余构造与变化见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]] 和 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[调味入口](../../../raw/current/scripts/spicedfoods.lua#L80-L83)、[加载入口](../../../raw/current/scripts/prefablist.lua#L960)、[注册工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[图形符号](../../../raw/current/scripts/prefabs/preparedfoods.lua#L66-L67)、[主模拟配置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L124)、[调味模板](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[安装显示函数](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[读取显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维按生命／饥饿／理智排列。烹饪系数乘基础锅时和锅具倍率。保质天数按基础配置列出，原料鲜度与容器的实际影响见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[基础三维和保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[热量与保质基准](../../../raw/current/scripts/tuning.lua#L41-L47)、[锅具计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 料理 | 配方测试与优先级 | 主食性、基础三维、保质、烹饪系数 |
|---|---|---|
| 无花果酿象鼻 | `fig`／`fig_cooked` 任一，加 `trunk_summer`／`trunk_winter`／`trunk_cooked` 任一。此测试没有标签额外限制。优先级 40。[配方](../../../raw/current/scripts/preparedfoods.lua#L905-L918) | `MEAT`，60／150／15，15 日，2 |
| 无花果意面 | `fig`／`fig_cooked` 任一、`veggie ≥ 2`、无 `meat`。此测试允许有蛋或不可食值。优先级 30。[配方](../../../raw/current/scripts/preparedfoods.lua#L920-L933) | `VEGGIE`，30／56.25／15，6 日，2 |
| 无花果烤串 | `fig`／`fig_cooked` 任一、有 `twigs`、`meat ≥ 1`，`monster` 缺省或 ≤ 1。此测试没有额外的不可食值上限。优先级 30。[配方](../../../raw/current/scripts/preparedfoods.lua#L935-L951) | `MEAT`，20／37.5／10，15 日，1 |

- 无花果生熟都提供果值 0.5，三条测试依然要求实际无花果键。两份胡萝卜提供的蔬菜值合计为 2；配一份熟无花果与一根树枝可通过意面测试，树枝让蔬菜杂烩退出候选。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[无花果和胡萝卜](../../../raw/current/scripts/cooking.lua#L94-L101)、[树枝](../../../raw/current/scripts/cooking.lua#L134)、[意面](../../../raw/current/scripts/preparedfoods.lua#L920-L923)、[杂烩](../../../raw/current/scripts/preparedfoods.lua#L240-L244)
- 一份无花果、一份象鼻排、一根树枝与一份冰同时通过酿象鼻和烤串测试。象鼻排计肉值 1，烤串随后被酿象鼻的较高优先级淘汰。直接对照烤串自身条件时，用一份怪物肉和一份小肉填满剩余两槽可通过测试，改为两份怪物肉则因怪物值为 2 而失败。普通锅的烤串食谱卡列一份生无花果、一根树枝和两份小肉，两份小肉合计恰为 1 点肉值。[象鼻登记](../../../raw/current/scripts/cooking.lua#L163)、[肉类登记](../../../raw/current/scripts/cooking.lua#L106-L109)、[树枝与冰](../../../raw/current/scripts/cooking.lua#L134-L135)、[酿象鼻](../../../raw/current/scripts/preparedfoods.lua#L905-L908)、[烤串与食谱卡](../../../raw/current/scripts/preparedfoods.lua#L935-L951)、[食谱卡登记](../../../raw/current/scripts/cooking.lua#L189-L198)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 一份无花果、两份土豆和一枚鸟蛋会通过意面测试。在便携锅中也会通过[[reference/prefabs/crockpot-gazpacho-and-potato-souffle#配料门槛与基础收益|蓬松土豆蛋奶酥]]（`potatosouffle`）测试。两菜各为优先级 30、默认权重 1，若都处于最高优先级组便按权重抽取。便携锅额外加载的配方会改变同样四件食材的候选集合。[土豆值](../../../raw/current/scripts/cooking.lua#L100-L101)、[蛋值](../../../raw/current/scripts/cooking.lua#L128-L130)、[便携锅配方](../../../raw/current/scripts/cooking.lua#L189-L203)、[意面](../../../raw/current/scripts/preparedfoods.lua#L920-L923)、[蛋奶酥](../../../raw/current/scripts/preparedfoods_warly.lua#L148-L158)、[意面默认权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[蛋奶酥默认权重](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L233)、[蛋奶酥简中](../../../raw/current/scripts/languages/chinese_s.po#L350025-L350027)、[最高优先级与抽取](../../../raw/current/scripts/cooking.lua#L238-L286)

## 无花果烤串的食用升温

- 基础烤串配置正温贡献 40、腹内时长 15 秒。保质更新可增加食物的 `chill`，进食结算按 `1 - chill` 缩减腹内温差，`chill` 达到 1 后不写入。成功食用且食者有 `temperature` 组件时才执行写入。自然换热时当前体温低于 62 才加上这项正贡献。[烤串温度字段](../../../raw/current/scripts/preparedfoods.lua#L945-L946)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[保质更新](../../../raw/current/scripts/components/perishable.lua#L198-L206)、[冷却比例](../../../raw/current/scripts/components/edible.lua#L238-L242)、[进食接线](../../../raw/current/scripts/components/eater.lua#L270-L276)、[腹内写入](../../../raw/current/scripts/components/edible.lua#L183-L208)、[体温门槛](../../../raw/current/scripts/components/temperature.lua#L417-L423)
- 辣味烤串以原有 15 秒与常量 15 秒取较大值，保持 15 秒并设 `nochill`。辣味酿象鼻和辣味意面则补入正温贡献 40、15 秒与 `nochill`。这使三道辣味菜的腹内正温贡献不随食物冷却而减弱。食用写入和自然换热门槛仍适用。[辣味分支](../../../raw/current/scripts/spicedfoods.lua#L25-L56)、[初始冷却比例](../../../raw/current/scripts/components/edible.lua#L32-L38)、[冷却、合并和读档门槛](../../../raw/current/scripts/components/edible.lua#L238-L257)、[温度组件](../../../raw/current/scripts/components/temperature.lua#L417-L423)

## 关联机制导航

| 类型／对象 | 本页接入 | 入口 |
|---|---|---|
| 无花果与象鼻 | 三菜认生熟无花果。酿象鼻另查夏、冬或熟象鼻 | [[reference/prefabs/tropical-gathered-fruits#关联机制导航|无花果]]、[[reference/prefabs/trunk#数值与获得|象鼻与象鼻排]] |
| 肉串 | 带树枝的含肉组合可同时通过普通肉串与无花果烤串的测试，需比较各自门槛和优先级 | [[reference/prefabs/crockpot-skewers-and-poultry#配料门槛与基础收益|普通肉串]]、[肉串](../../../raw/current/scripts/preparedfoods.lua#L143-L153)、[无花果烤串](../../../raw/current/scripts/preparedfoods.lua#L935-L947) |
| 烹饪与腹内温度 | 采集四槽 Prefab、计算并安排成品时序，以及进食后自然换热 | [[reference/components/stewer#关键接口|烹饪执行]]、[[reference/components/temperature#关键接口|温度组件]]、[输入与计时](../../../raw/current/scripts/components/stewer.lua#L142-L172)、[换热](../../../raw/current/scripts/components/temperature.lua#L417-L423) |

## 验证记录

- 源码审阅：2026-11-20，Steam buildid 26474873。核对基础和调味注册、正式简中与显示路径、锅具登记、配料值和候选例子、三维／保质／时间系数及食用升温的适用条件。
- 游戏未运行。未穷举四槽组合、各角色的食用修正、逐帧温程、模组食谱或资源实显。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
