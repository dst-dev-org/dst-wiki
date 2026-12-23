---
title: "奶油土豆泥与花式回旋块茎（mashedpotatoes、potatotornado）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "奶油土豆泥要求至少两份生熟土豆及大蒜，排除肉值与不可食值。花式回旋块茎要求生熟土豆之一与树枝，排除肉值，不可食值最多 2、怪物值最多 1。三种锅具均登记这两道基础菜。"
aliases: [mashedpotatoes, mashedpotatoes_spice_garlic, mashedpotatoes_spice_sugar, mashedpotatoes_spice_chili, mashedpotatoes_spice_salt, potatotornado, potatotornado_spice_garlic, potatotornado_spice_sugar, potatotornado_spice_chili, potatotornado_spice_salt, 奶油土豆泥, 花式回旋块茎, 土豆料理配料]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/stewer.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 奶油土豆泥与花式回旋块茎（mashedpotatoes、potatotornado）

## 快速判断

- 奶油土豆泥数生熟土豆的合计份数，至少两份，并要求生熟大蒜之一，同时排除肉与不可食项。花式回旋块茎要求至少一份生或熟土豆及树枝，排除肉值，不可食值最多 2、怪物值最多 1。[土豆泥](../../../raw/current/scripts/preparedfoods.lua#L493-L505)、[回旋块茎](../../../raw/current/scripts/preparedfoods.lua#L480-L491)
- 普通烹饪锅、档案馆烹饪锅和便携烹饪锅都登记了这两道菜。便携锅还会检查 [[reference/prefabs/crockpot-gazpacho-and-potato-souffle#配料门槛与基础收益|蓬松土豆蛋奶酥]]（`potatosouffle`），蛋和两份土豆让它与奶油土豆泥的候选条件可以重叠。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L203)、[原版土豆泥](../../../raw/current/scripts/preparedfoods.lua#L493-L505)、[便携锅追加配方](../../../raw/current/scripts/preparedfoods_warly.lua#L148-L161)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 奶油土豆泥 `mashedpotatoes`、`mashedpotatoes_spice_garlic`、`mashedpotatoes_spice_sugar`、`mashedpotatoes_spice_chili`、`mashedpotatoes_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L493-L505)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L347855-L347857) |
| 花式回旋块茎 `potatotornado`、`potatotornado_spice_garlic`、`potatotornado_spice_sugar`、`potatotornado_spice_chili`、`potatotornado_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L480-L491)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L350030-L350032) |

两道菜合计 10 个注册。基础表与调味派生表分别交给同一工厂，`data.name` 为实际 Prefab 名，食用组件在主模拟装配。调味版的显示回调把基础菜名代入原版 `SPICE_*_FOOD` 模板，例如「蒜香奶油土豆泥」。共用构造和调味接线见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础数据键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[调用派生](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[主模拟装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L124)、[名称回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

两菜都是 `FOODTYPE.VEGGIE`，三维按生命／饥饿／理智排列。保质为基础配置，出锅细节见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。原版槽位过滤检查食材表，开锅时按占用槽收集食材名，每槽计一次，再按名称和累计值筛选配方。[槽位过滤](../../../raw/current/scripts/containers.lua#L373-L390)、[取料及选配方](../../../raw/current/scripts/components/stewer.lua#L130-L148)、[食材汇总](../../../raw/current/scripts/cooking.lua#L217-L231)、[三维与保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2072)、[日长](../../../raw/current/scripts/tuning.lua#L19-L23)、[基准倍率](../../../raw/current/scripts/tuning.lua#L41-L47)、[烹饪计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 料理 | `test` 与优先级 | 基础三维／保质／烹饪系数 |
|---|---|---|
| 奶油土豆泥 | `potato` 和 `potato_cooked` 合计至少 2 份，生熟可以混用；另有 `garlic` 或 `garlic_cooked`。`tags.meat`、`tags.inedible` 须缺省。优先级 20。[食谱](../../../raw/current/scripts/preparedfoods.lua#L493-L505) | 20／37.5／33，15 日，1 |
| 花式回旋块茎 | 有 `potato` 或 `potato_cooked`，且有 `twigs`。`tags.meat` 须缺省，`tags.monster` 缺省或 `<= 1`，`tags.inedible` 须存在且 `<= 2`。优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L480-L491) | 3／37.5／15，10 日，0.75 |

- 土豆、烤土豆、大蒜、烤大蒜各提供 1 点蔬菜值，它们在两道配方中的强制条件仍由名称判断。树枝另提供 1 点不可食值，所以原版土豆泥与回旋块茎的 `test` 不会对同一组配料同时为真。闪电羊角等其他不可食项会继续计入回旋块茎的上限，仍需专门放树枝。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[蔬菜食材](../../../raw/current/scripts/cooking.lua#L100-L101)、[树枝与羊角](../../../raw/current/scripts/cooking.lua#L133-L137)、[两道配方](../../../raw/current/scripts/preparedfoods.lua#L480-L505)
- 一份土豆、一份树枝、一份榴莲和一份冰可通过花式回旋块茎的 `test`。榴莲提供 1 点怪物值且无肉值，冰只给冻结值。若将冰再换成一份榴莲，怪物值到 2，候选失效。烤制的榴莲也保留怪物值。[食材登记规则](../../../raw/current/scripts/cooking.lua#L46-L65)、[榴莲](../../../raw/current/scripts/cooking.lua#L95-L95)、[土豆](../../../raw/current/scripts/cooking.lua#L100-L101)、[树枝与冰](../../../raw/current/scripts/cooking.lua#L134-L137)、[回旋块茎测试](../../../raw/current/scripts/preparedfoods.lua#L480-L483)
- 一份土豆、一份烤土豆、一份大蒜和一份鸟蛋可同时通过奶油土豆泥与蓬松土豆蛋奶酥的配料测试。普通锅和档案馆锅只在其通用表检查这两个键中的奶油土豆泥。便携锅两者皆查，`potatosouffle` 的优先级 30 高于奶油土豆泥的 20。原料和其余食谱改变时仍需看当锅候选集合。[鸟蛋](../../../raw/current/scripts/cooking.lua#L128-L130)、[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L203)、[奶油土豆泥](../../../raw/current/scripts/preparedfoods.lua#L493-L496)、[专锅配方](../../../raw/current/scripts/preparedfoods_warly.lua#L148-L161)、[优先级与抽取](../../../raw/current/scripts/cooking.lua#L238-L286)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 土豆、大蒜和榴莲 | 土豆与大蒜的生熟名分别进入名称门槛。榴莲的怪物值参与花式回旋块茎的上限 | [[reference/prefabs/farm-crops-staple#注册与构造|土豆两态]]、[[reference/prefabs/farm-crops-spice#注册与构造|大蒜两态]]、[[reference/prefabs/farm-crops-fruit#榴莲的怪物食性|榴莲食材值]]；[食材定义](../../../raw/current/scripts/cooking.lua#L92-L104)、[实际判定](../../../raw/current/scripts/preparedfoods.lua#L480-L505) |
| 便携烹饪锅与香料站 | 便携锅在通用候选表外多查沃利食谱。香料站用已有成品和香料拼配 | [[reference/prefabs/portable-cookpot]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|香料站配方]]；[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[调味测试](../../../raw/current/scripts/spicedfoods.lua#L25-L45) |
| 成品组件与浮水 | 原味土豆泥设浮水偏移 0.1、缩放 0.7／0.6／0.7，原味回旋块茎偏移 0.05；调味后统一改用调味浮水。两菜基础缺省温度，辣味使用 +40、15 秒和 `nochill` 的派生条件 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件与浮水接线]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|辣味温度接线]]；[原味配置](../../../raw/current/scripts/preparedfoods.lua#L480-L505)、[调味覆盖](../../../raw/current/scripts/spicedfoods.lua#L39-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342) |

## 验证记录

- 源码审阅为 2026-11-19、Steam build 26474873。核对注册与简中名、两菜的门槛与基础收益、锅具分流、便携锅优先级反例和调味派生。
- 未覆盖整表四槽配方组合、模组新增食谱、玩家个体结算和动画实显。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
