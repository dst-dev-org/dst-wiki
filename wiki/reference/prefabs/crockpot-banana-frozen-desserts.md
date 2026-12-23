---
title: "香蕉冻与冰香蕉冻唇蜜（bananapop、frozenbananadaiquiri）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "香蕉冻和冰香蕉冻唇蜜都接受生或熟香蕉，排除肉值和鱼值。香蕉冻要树枝与冻结值，冰香蕉冻唇蜜要求冻结值至少 1，树枝可让优先级更高的香蕉冻同时满足测试。三种锅具均登记这两道基础菜。"
aliases: [bananapop, bananapop_spice_garlic, bananapop_spice_sugar, bananapop_spice_chili, bananapop_spice_salt, frozenbananadaiquiri, frozenbananadaiquiri_spice_garlic, frozenbananadaiquiri_spice_sugar, frozenbananadaiquiri_spice_chili, frozenbananadaiquiri_spice_salt, 香蕉冻, 冰香蕉冻唇蜜]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 香蕉冻与冰香蕉冻唇蜜（bananapop、frozenbananadaiquiri）

## 快速判断

- 香蕉冻和冰香蕉冻唇蜜都认生香蕉或熟香蕉，排除肉和鱼的食材值。香蕉冻须有树枝及冻结值，唇蜜须有至少 1 点冻结值。两者都通过时香蕉冻的优先级更高。[两菜测试](../../../raw/current/scripts/preparedfoods.lua#L537-L570)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 两道基础菜均登记于普通烹饪锅、便携烹饪锅和档案馆烹饪锅。香蕉冻的基础保质为 3 日，进食后的降温窗口为 10 秒，唇蜜分别为 15 日、15 秒。香料站以成品和指定香料另做调味版，冷食温度参数保持原味配置。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[配方字段](../../../raw/current/scripts/preparedfoods.lua#L537-L570)、[保质常量](../../../raw/current/scripts/tuning.lua#L2055-L2060)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L25-L58)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 香蕉冻 `bananapop`、`bananapop_spice_garlic`、`bananapop_spice_sugar`、`bananapop_spice_chili`、`bananapop_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L537-L553)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L341765-L341767) |
| 冰香蕉冻唇蜜 `frozenbananadaiquiri`、`frozenbananadaiquiri_spice_garlic`、`frozenbananadaiquiri_spice_sugar`、`frozenbananadaiquiri_spice_chili`、`frozenbananadaiquiri_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L555-L570)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L345785-L345787) |

基础表的键和调味生成键都以 `data.name` 登记为 Prefab，主模拟装配食用与保质组件。调味版以基础菜名与 `SPICE_*_FOOD` 模板生成显示名。共用入口见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]] 和 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[注册循环](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[主模拟装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[显示模板](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

原版锅具按槽取得食材名，再汇总名称计数和食材值。三维按生命／饥饿／理智排列，保质为基础配置，烹饪系数乘基础锅时和锅具计时倍率。出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[取料](../../../raw/current/scripts/components/stewer.lua#L130-L148)、[食材汇总](../../../raw/current/scripts/cooking.lua#L217-L231)、[基础常量](../../../raw/current/scripts/tuning.lua#L2031-L2072)、[日长](../../../raw/current/scripts/tuning.lua#L19-L24)、[饥饿与保质基准](../../../raw/current/scripts/tuning.lua#L41-L47)、[计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 料理 | `test` 与优先级 | 食性、基础三维、保质、烹饪系数 |
|---|---|---|
| 香蕉冻 | 有 `cave_banana` 或 `cave_banana_cooked`，有 `tags.frozen` 和 `names.twigs`。排除 `tags.meat`、`tags.fish`。优先级 20。[食谱](../../../raw/current/scripts/preparedfoods.lua#L537-L553) | `VEGGIE`，20／12.5／33，3 日，0.5 |
| 冰香蕉冻唇蜜 | 有 `cave_banana` 或 `cave_banana_cooked`，`tags.frozen >= 1`。排除 `tags.meat`、`tags.fish`。优先级 2。[食谱](../../../raw/current/scripts/preparedfoods.lua#L555-L570) | `GOODIES`，30／18.75／15，15 日，1 |

- 香蕉冻的食谱卡给一份生香蕉、两份冰和一份树枝。两份冰使这组材料也通过唇蜜测试，香蕉冻以优先级 20 淘汰唇蜜的 2。香蕉冻的测试只检查冻结值是否存在，一份冰即提供 1 点。唇蜜的测试不排除不可食值，树枝改变的是香蕉冻的竞争资格。[香蕉和熟香蕉](../../../raw/current/scripts/cooking.lua#L46-L65)、[香蕉食材值](../../../raw/current/scripts/cooking.lua#L86-L87)、[树枝和冰](../../../raw/current/scripts/cooking.lua#L134-L137)、[食谱卡和两道测试](../../../raw/current/scripts/preparedfoods.lua#L537-L570)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 去掉树枝后，唇蜜仍可进候选。若放一份生香蕉、一份熟香蕉和两份冰，唇蜜与香蕉奶昔 `bananajuice` 均能通过测试，唇蜜的优先级 2 高于奶昔的 1。用乳制品和甜味剂补槽也会遇到 [[reference/prefabs/crockpot-ice-cream-and-watermelonicle#配料门槛与基础收益|冰淇淋的候选竞争]]。[三菜测试与优先级](../../../raw/current/scripts/preparedfoods.lua#L537-L585)、[香蕉奶昔简中](../../../raw/current/scripts/languages/chinese_s.po#L341760-L341762)、[候选筛选与抽取](../../../raw/current/scripts/cooking.lua#L238-L286)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 香蕉与冰 | 生熟香蕉各给 1 点水果值，配方另按两种名称判断；冰给 1 点冻结值 | [[reference/prefabs/tropical-gathered-fruits#关联机制导航|香蕉与熟香蕉]]、[[reference/prefabs/ice#关联机制导航|冰]]；[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[香蕉](../../../raw/current/scripts/cooking.lua#L86-L87)、[冰](../../../raw/current/scripts/cooking.lua#L137-L137) |
| 食用温度 | 两菜腹内贡献均为 −40，香蕉冻为 10 秒，唇蜜为 15 秒。主模拟的食用组件向食用者的温度组件传递参数。四种调味版沿用这些参数，辣椒的升温规则不作用于负温数据 | [[reference/prefabs/crockpot-ice-cream-and-watermelonicle#进食降温|进食降温阈值与覆盖规则]]；[原味字段](../../../raw/current/scripts/preparedfoods.lua#L537-L570)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[辣椒分支](../../../raw/current/scripts/spicedfoods.lua#L25-L58)、[食用温度](../../../raw/current/scripts/components/edible.lua#L183-L208)、[调味倍率](../../../raw/current/scripts/tuning.lua#L4634-L4639) |
| 唇蜜的 `fooddrink` 标签 | 工厂在 `SetPristine` 前加上数据标签，派生沿用。玩家的 EAT 动作进入常规 `quickeat` 时，标签让通常的动画分支选快饮动画，客户端预测也读取此标签 | [唇蜜数据](../../../raw/current/scripts/preparedfoods.lua#L555-L570)、[共享工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L108)、[服务端选进食状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1255-L1268)、[服务端动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6559-L6575)、[客户端预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L2978-L2990) |

## 验证记录

- 2026-11-20 源码审阅，Steam build 26474873。核对注册与简中名称、配料门槛和优先级反例、锅具登记、三维与保质、调味继承及饮用标签的状态图读取。
- 未运行游戏。未覆盖整表配方组合、模组食谱、特殊喂食与浮水进食状态。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
