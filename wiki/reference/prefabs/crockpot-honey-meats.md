---
title: "蜜汁卤肉与蜜汁火腿（honeynuggets、honeyham）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "蜜汁卤肉和蜜汁火腿都要求实际蜂蜜与肉类值，按 1.5 肉类值分流。两道菜都有 honeyed 标签，蜜汁火腿另有腹内升温配置。"
aliases: [honeynuggets, honeynuggets_spice_garlic, honeynuggets_spice_sugar, honeynuggets_spice_chili, honeynuggets_spice_salt, honeyham, honeyham_spice_garlic, honeyham_spice_sugar, honeyham_spice_chili, honeyham_spice_salt, 蜜汁卤肉, 蜜汁火腿]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, cooking.lua, languages/chinese_s.po, prefabs/bearger.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蜜汁卤肉与蜜汁火腿（honeynuggets、honeyham）

## 快速判断

- 蜜汁卤肉和蜜汁火腿是锅料理成品，基础食性均为 `MEAT`。锅内要有实际蜂蜜 `honey` 与肉类值，并排除不可食值。肉类值等于 1.5 时算蜜汁卤肉候选，严格大于 1.5 才算蜜汁火腿候选；二者优先级均为 2，仍要和其他符合条件的配方比较。[菜谱定义](../../../raw/current/scripts/preparedfoods.lua#L95-L125)、[候选结算](../../../raw/current/scripts/cooking.lua#L238-L265)
- 两道菜的配置保质期均为 15 个游戏日。蜜汁卤肉的基础饥饿值为 37.5，蜜汁火腿为 75；蜜汁火腿还自带腹内升温配置。四种调味版本分别保持本菜的基础三维和保质字段，实际食用按角色和新鲜度结算。[菜谱定义](../../../raw/current/scripts/preparedfoods.lua#L95-L125)、[保质和饥饿常量](../../../raw/current/scripts/tuning.lua#L2056-L2073)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L25-L58)

## 注册与构造

| 基础名与实际注册族 | 原版数据与名称 |
|---|---|
| 蜜汁卤肉 `honeynuggets`、`honeynuggets_spice_garlic`、`honeynuggets_spice_sugar`、`honeynuggets_spice_chili`、`honeynuggets_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L95-L109)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L346710-L346712) |
| 蜜汁火腿 `honeyham`、`honeyham_spice_garlic`、`honeyham_spice_sugar`、`honeyham_spice_chili`、`honeyham_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L111-L126)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L346705-L346707) |

基础表将键写入 `name`，调味表把 `spice_*` 后缀拼到基础键。两表都送入 `MakePreparedFood`，以 `Prefab(data.name, …)` 返回。本页登记 10 个注册。调味显示由 `STRINGS.NAMES.SPICE_*_FOOD` 格式化基础菜名，例如「蒜香蜜汁卤肉」和「咸的蜜汁火腿」。共用初始化和显示入口见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础表收尾](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四款派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[格式化](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

表中三维依次为生命／饥饿／理智，均为成品基础配置。保质时间按 `PERISH_SLOW` 的 15 个游戏日计算，时间系数由 `stewer` 乘入锅具烹饪时间。出锅新鲜度与满鲜度保质是两项，见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[基础数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)

| 料理 | 食谱 `test` 与优先级 | 基础三维／保质／烹饪时间系数 |
|---|---|---|
| 蜜汁卤肉 | `names.honey` 存在，有 `tags.meat` 且 `tags.meat <= 1.5`，没有 `tags.inedible`；优先级 2。[食谱](../../../raw/current/scripts/preparedfoods.lua#L95-L108) | 20／37.5／5；15 日；2 |
| 蜜汁火腿 | `names.honey` 存在，有 `tags.meat` 且 `tags.meat > 1.5`，没有 `tags.inedible`；优先级 2。[食谱](../../../raw/current/scripts/preparedfoods.lua#L111-L125) | 30／75／5；15 日；2 |

- **蜂蜜看配料名。** 蜂蜜 `honey` 与蜜脾 `honeycomb` 都提供 1 点 `sweetener`，这两条 `test` 读取的是 `names.honey`。仅用蜜脾代替时这一项不成立。[甜味值登记](../../../raw/current/scripts/cooking.lua#L97-L97)、[蜜脾简中名称](../../../raw/current/scripts/languages/chinese_s.po#L346700-L346702)、[名称计数](../../../raw/current/scripts/cooking.lua#L217-L230)、[两条判定](../../../raw/current/scripts/preparedfoods.lua#L95-L114)
- **候选还要比较优先级。** [[reference/prefabs/crockpot-dragonpie-and-pumpkin-cookie#配方与基础收益|南瓜饼干]] `pumpkincookie` 需要南瓜或烤南瓜，并要求甜味值至少 2，自身优先级为 10。若同锅同时符合南瓜饼干和蜜汁菜两边的 `test`，蜜汁菜会在取最高优先级候选时被滤掉。[南瓜饼干判定](../../../raw/current/scripts/preparedfoods.lua#L48-L59)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L350110-L350112)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)

## 蜜汁标签与腹内温度

- 两菜及其调味版都挂 `honeyed`。普通熊獾未睡时先在 7.5 范围内找战斗目标正指向自己的可攻击实体。首轮无结果，且`last_eat_time` 非空、当前时间距该时间戳严格超过 30 秒时，才在 37.5 范围内搜索带 `_combat`、`_inventory` 的携带者。该分支排除 `prey`、`smallcreature`、`INLIMBO`，对库存物检查 `honeyed`，对携带者执行 `CanTarget` 并返回通过筛选的携带者。取食和实际攻击还由后续行为决定。[基础标签](../../../raw/current/scripts/preparedfoods.lua#L105-L125)、[派生](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[搜索半径](../../../raw/current/scripts/prefabs/bearger.lua#L101-L101)、[普通熊獾选择条件](../../../raw/current/scripts/prefabs/bearger.lua#L107-L142)、[普通熊獾接线](../../../raw/current/scripts/prefabs/bearger.lua#L576-L578)、[间隔常量](../../../raw/current/scripts/tuning.lua#L2667)
- 蜜汁火腿基础温度配置为 `HOT_FOOD_BONUS_TEMP = 40`、`FOOD_TEMP_AVERAGE = 10` 秒；辣味沿用 40，延长到 15 秒并启用 `nochill`。蜜汁卤肉的基础数据未设温度，辣味从缺省分支获得 40 和 15 秒，同样启用 `nochill`。符合进食者温度组件及食物热态条件时，`edible` 把按 `chill` 折算的温度差交给腹内温度接口。[两菜温度字段](../../../raw/current/scripts/preparedfoods.lua#L95-L125)、[辣味处理](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[食用端](../../../raw/current/scripts/components/edible.lua#L201-L208)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 基础菜进入 `cookpot`、`portablecookpot`、`archive_cookpot` 的候选表；四款变体进入 `portablespicer` 配方表 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅具分表与出品]]、[[reference/components/stewer]]；[登记](../../../raw/current/scripts/cooking.lua#L189-L208) |
| 关联 Prefab | 蜂蜜作为判定中的精确配料名；蜜脾只在相同甜味值层面可对照 | [[reference/prefabs/honey|蜂蜜]]、[[reference/prefabs/honeycomb|蜜脾]]；[标签](../../../raw/current/scripts/cooking.lua#L97-L97)、[判定](../../../raw/current/scripts/preparedfoods.lua#L95-L114) |
| 组件与 helper | 主模拟装配 `edible`、库存、堆叠、腐烂及其他成品组件；调味使用餐盘，浮水共用变体参数。两道基础菜分别传 `med` 与 `small` 的浮水配置 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件与辅助挂载]]；[基础浮水字段](../../../raw/current/scripts/preparedfoods.lua#L105-L125)、[调味替换](../../../raw/current/scripts/spicedfoods.lua#L39-L45)、[消费参数](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94)、[组件装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L157) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对十个注册和简中显示、蜜汁菜分流、配料计数、优先级比较、配置三维与保质、`honeyed` 的普通熊獾目标分支及两菜辣味温度差异。
- 未覆盖：所有四槽组合和模组配方、其他 `honeyed` 消费及熊獾完整 AI、角色特有进食倍率及实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
