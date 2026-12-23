---
title: "冰淇淋与西瓜冰棍（icecream、watermelonicle）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "冰淇淋要冻结值、乳制品值和甜味剂值，排除肉、菜、蛋与不可食值。西瓜冰棍要生西瓜、树枝和冻结值，排除肉、菜与蛋值。三种锅具均登记这两道基础菜，两菜的进食降温窗口分别为 15 秒与 10 秒。"
aliases: [icecream, icecream_spice_garlic, icecream_spice_sugar, icecream_spice_chili, icecream_spice_salt, watermelonicle, watermelonicle_spice_garlic, watermelonicle_spice_sugar, watermelonicle_spice_chili, watermelonicle_spice_salt, 冰淇淋, 西瓜冰棍, 冷食降温]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/eater.lua, components/perishable.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 冰淇淋与西瓜冰棍（icecream、watermelonicle）

## 快速判断

- 按食材值选冰淇淋，按指定西瓜与树枝选西瓜冰棍。两者都查冻结值，冰淇淋排除不可食值，因此西瓜冰棍所需的树枝会让冰淇淋退出候选。[食谱条件](../../../raw/current/scripts/preparedfoods.lua#L379-L409)、[树枝与冰的食材值](../../../raw/current/scripts/cooking.lua#L133-L141)
- 普通烹饪锅、便携烹饪锅和档案馆烹饪锅均登记两道基础菜。成品可分别供香料站生成四种调味版，辣味版也沿用各自的降温参数。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[调味测试与温度分支](../../../raw/current/scripts/spicedfoods.lua#L25-L58)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 冰淇淋 `icecream`、`icecream_spice_garlic`、`icecream_spice_sugar`、`icecream_spice_chili`、`icecream_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L379-L393)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L346830-L346832) |
| 西瓜冰棍 `watermelonicle`、`watermelonicle_spice_garlic`、`watermelonicle_spice_sugar`、`watermelonicle_spice_chili`、`watermelonicle_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L395-L409)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L354615-L354617) |

基础表的键与调味表派生键作为 `data.name` 交给同一 Prefab 工厂。食用组件在主模拟初始化，调味版用基础菜名填入原版 `SPICE_*_FOOD` 显示模板。共用接线见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]] 和 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[主模拟装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L124)、[显示模板](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维按生命／饥饿／理智排列。保质为基础配置，出锅和容器倍率见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。烹饪系数乘基础锅时和锅具计时倍率。[基础常量](../../../raw/current/scripts/tuning.lua#L2031-L2072)、[日长](../../../raw/current/scripts/tuning.lua#L19-L24)、[饥饿与保质基准](../../../raw/current/scripts/tuning.lua#L41-L47)、[计时路径](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 料理 | `test` 与优先级 | 食性、基础三维、保质、烹饪系数 |
|---|---|---|
| 冰淇淋 | `tags.frozen`、`tags.dairy`、`tags.sweetener` 都须存在。排除 `meat`、`veggie`、`inedible`、`egg`。优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L379-L393) | `GOODIES`，0／25／50，3 日，0.5 |
| 西瓜冰棍 | `names.watermelon`、`names.twigs` 和 `tags.frozen` 都须存在。排除 `meat`、`veggie`、`egg`。优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L395-L409) | `VEGGIE`，3／12.5／20，3 日，0.5 |

- 冰提供冻结值 1，黄油、带电的羊奶 `goatmilk` 和乳白物 `milkywhites` 都可供乳制品值，蜂蜜可供甜味剂值。一份冰、一份黄油、一份蜂蜜、一份熟香蕉会同时通过冰淇淋与冰香蕉冻唇蜜的测试。冰淇淋优先级 10 高于唇蜜的 2，唇蜜被淘汰。更换配料后须重新比较当前锅具的全部候选。[食材表](../../../raw/current/scripts/cooking.lua#L86-L98)、[冰和乳制品](../../../raw/current/scripts/cooking.lua#L133-L148)、[冰淇淋食谱](../../../raw/current/scripts/preparedfoods.lua#L379-L393)、[唇蜜食谱](../../../raw/current/scripts/preparedfoods.lua#L555-L570)、[候选筛选](../../../raw/current/scripts/cooking.lua#L217-L265)
- 西瓜冰棍认生西瓜的名称键，烤西瓜虽同样提供水果值 1，仍过不了该名条件。一份生西瓜、两份冰、一份树枝能通过西瓜冰棍的测试。换掉一份冰、加一份生或熟香蕉时，香蕉冻也通过测试，且优先级 20 高于西瓜冰棍的 10。[生熟食材值登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[两种水果](../../../raw/current/scripts/cooking.lua#L86-L87)、[树枝、冰和西瓜](../../../raw/current/scripts/cooking.lua#L134-L141)、[西瓜冰棍](../../../raw/current/scripts/preparedfoods.lua#L395-L409)、[香蕉冻](../../../raw/current/scripts/preparedfoods.lua#L537-L553)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)

## 进食降温

- 冰淇淋配置 `temperature = −40`、`temperatureduration = 15` 秒，西瓜冰棍也是 −40，窗口为 10 秒。成功进食且食用者有 `temperature` 组件时，`edible` 写入腹内温度贡献与到期任务。自然温度更新在当前体温高于 12 时把这项负值加到换热差，体温的实际变化经过速率计算。再次成功写入会覆盖原有贡献并重设到期任务。[[reference/components/temperature#关键接口|温度组件接口]]。[食谱字段](../../../raw/current/scripts/preparedfoods.lua#L379-L409)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[食用结算](../../../raw/current/scripts/components/eater.lua#L270-L276)、[食用组件](../../../raw/current/scripts/components/edible.lua#L183-L208)、[设置与清理](../../../raw/current/scripts/components/temperature.lua#L85-L101)、[阈值](../../../raw/current/scripts/components/temperature.lua#L417-L423)、[速率与体温更新](../../../raw/current/scripts/components/temperature.lua#L487-L514)
- 调味沿用基础温度与时长，辣椒派生只会改无温度值或正温的食物数据。原版调味倍率表也没有温度或时长加成。冷食成品的降温字段进入 `edible`，成品工厂未因此加上冰所带的实体 `frozen` 标签，冰箱的冻结保鲜仍按实体标签判断。[辣味分支](../../../raw/current/scripts/spicedfoods.lua#L25-L58)、[调味倍率](../../../raw/current/scripts/tuning.lua#L4634-L4639)、[标签与食用设置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[食用字段](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[冰箱保鲜](../../../raw/current/scripts/components/perishable.lua#L109-L116)

## 关联机制导航

| 类型／对象 | 本页接入 | 入口 |
|---|---|---|
| 冰与乳制品食材 | 锅表按食材累加冻结值、乳制品值，黄油还计入脂肪值 | [[reference/prefabs/ice#关联机制导航|冰食材值]]、[[reference/prefabs/butter#烹饪用途|黄油]]、[[reference/prefabs/goatmilk|带电的羊奶]]、[[reference/prefabs/milkywhites#用途与边界|乳白物]] |
| 西瓜与香蕉冷食 | 西瓜可分别生食或进锅，香蕉和冰还会引入冷食竞争 | [[reference/prefabs/farm-crops-fruit#西瓜生食降温|生西瓜]]、[[reference/prefabs/crockpot-banana-frozen-desserts#配料门槛与基础收益|香蕉冷食]] |

## 验证记录

- 2026-11-20 源码审阅，Steam build 26474873。核对注册与简中名称路径、食材汇总和配方竞争、三维与保质、温度结算及调味继承。
- 未运行游戏。未覆盖整表配方组合、模组食谱和各角色进食后的实测温度。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
