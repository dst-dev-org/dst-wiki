---
title: "鲜果可丽饼（freshfruitcrepes）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "鲜果可丽饼的基础配方登记在便携烹饪锅，点名黄油和蜂蜜并要求至少 1.5 点果值，优先级 30。原味基础生命 +60、饥饿 +150、理智 +15，满鲜度基础保质 10 天，可在便携香料站调味。"
aliases: [freshfruitcrepes, freshfruitcrepes_spice_garlic, freshfruitcrepes_spice_sugar, freshfruitcrepes_spice_chili, freshfruitcrepes_spice_salt, 鲜果可丽饼, 黄油水果料理, 蜂蜜果值, 高饥饿水果料理]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/eater.lua, components/edible.lua, components/stewer.lua, containers.lua, cooking.lua, languages/chinese_s.po, prefablist.lua, prefabs/portablecookpot.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 鲜果可丽饼（freshfruitcrepes）

## 快速判断

- 鲜果可丽饼只在便携烹饪锅 `portablecookpot` 登记基础配方。判定为果值 ≥1.5，并且有 `butter` 和 `honey` 两个配料名。乳制品值和甜味值分别来自食材标签，不能替代这两个点名条件。[锅具登记](../../../raw/current/scripts/cooking.lua#L189-L208)、[配方条件](../../../raw/current/scripts/preparedfoods_warly.lua#L180-L193)、[黄油](../../../raw/current/scripts/cooking.lua#L133)、[甜味食材](../../../raw/current/scripts/cooking.lua#L97-L98)
- 优先级 30，成品食物类型为 `FOODTYPE.VEGGIE`，原味基础生命 +60、饥饿 +150、理智 +15。满鲜度基础保质 10 天，`cooktime = 2` 是时间系数。[成品数据](../../../raw/current/scripts/preparedfoods_warly.lua#L180-L193)、[生命和理智](../../../raw/current/scripts/tuning.lua#L2038-L2047)、[保质期](../../../raw/current/scripts/tuning.lua#L2053-L2059)、[饥饿值](../../../raw/current/scripts/tuning.lua#L2068-L2075)、[计时公式](../../../raw/current/scripts/components/stewer.lua#L167-L172)
- 便携锅原版打开容器检查 `masterchef`。成品按食物类型和食者偏好判定。便携香料站食物格可收基础可丽饼，再与对应香料一起匹配。已经调味的成品不能回填该格叠加香料。[锅具标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[开容器门禁](../../../raw/current/scripts/actions.lua#L1024-L1029)、[动作调用](../../../raw/current/scripts/actions.lua#L1094-L1107)、[食者判定](../../../raw/current/scripts/components/eater.lua#L288-L317)、[食物槽过滤](../../../raw/current/scripts/containers.lua#L425-L432)、[调味匹配](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `freshfruitcrepes` | `freshfruitcrepes_spice_garlic`、`freshfruitcrepes_spice_sugar`、`freshfruitcrepes_spice_chili`、`freshfruitcrepes_spice_salt` | [鲜果可丽饼](../../../raw/current/scripts/languages/chinese_s.po#L345745-L345747) |

便携菜表把本菜键写入 `data.name`，香料派生接收同一张便携菜表，按基础名与四个香料键拼接。共用工厂分别注册五件成品。原味和调味都带 `preparedfood` 与 `masterfood` 标签，主模拟以各自数据配置 `edible`、物品栏、堆叠和保质。香料派生保留基础保质期，名称以基础译名填入四种香料模板。[便携菜赋名](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L235)、[派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[公共标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L88)、[组件挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[注册返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[名称格式化](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 黄油、蜂蜜与果值

- 便携锅四槽按每格实际名称统计件数，标签另行累加。一份火龙果（1 果值）、一份浆果（0.5 果值）、一份黄油、一份蜂蜜刚好达到 1.5 果值。火龙果派同时通过，但优先级 1 低于可丽饼的 30。黄油带 `fat=1` 与 `dairy=1`，可丽饼直接查 `names.butter`。[四槽](../../../raw/current/scripts/containers.lua#L348-L375)、[原料](../../../raw/current/scripts/cooking.lua#L85-L101)、[黄油值](../../../raw/current/scripts/cooking.lua#L133)、[计数与累加](../../../raw/current/scripts/cooking.lua#L217-L230)、[可丽饼](../../../raw/current/scripts/preparedfoods_warly.lua#L180-L193)、[火龙果派](../../../raw/current/scripts/preparedfoods.lua#L128-L141)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 将黄油替换为乳白物 `milkywhites` 会缺 `butter`。将蜂蜜换成甜味值 3 的蜂王浆会缺 `honey`。两份普通浆果与黄油、蜂蜜同锅仍只有 1 果值。可丽饼配方没有额外的怪物值排除，榴莲的 1 果值仍计入阈值。[乳白物译名](../../../raw/current/scripts/languages/chinese_s.po#L348225-L348227)、[乳制品登记](../../../raw/current/scripts/cooking.lua#L145-L148)、[榴莲、浆果和甜味值](../../../raw/current/scripts/cooking.lua#L92-L98)、[点名与阈值](../../../raw/current/scripts/preparedfoods_warly.lua#L180-L193)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 黄油、蜂蜜与蜂王浆 | 配方点名以及甜味标签的适用范围 | [[reference/prefabs/butter#烹饪用途|黄油用途]]、[[reference/prefabs/honey#用途与消耗|蜂蜜和蜂王浆]] |
| 便携烹饪锅、便携香料站 | 原味成品和四种调味的接入 | [[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/prefabs/portable-spicer|便携香料站]] |
| 富含水果的通用锅料理 | 点名原料与累计果值的对照 | [[reference/prefabs/crockpot-dragonpie-and-pumpkin-cookie|火龙果派]]、[[reference/prefabs/crockpot-jam-and-fruit-medley#配方与基础收益|果酱与水果圣代]] |
| 锅料理共用链 | 正保质期与出锅鲜度，调味对生命、回调与腹温的影响 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]；[盐味与正生命值](../../../raw/current/scripts/components/edible.lua#L121-L142) |

## 验证记录

- Steam build 26474873。源码审阅覆盖基础和四种调味注册、简中名、锅具登记、合格与不合格投料、派的候选优先级和基础成品数值。
- 未穷举四槽组合、食者修正及客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
