---
title: "骨头汤与海鲜杂烩（bonesoup、moqueca）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "骨头汤点名恰好两块骨头碎片和生熟洋葱之一，还要求不可食值存在且小于 3。海鲜杂烩点名生熟洋葱和生熟番茄，接受鱼值项并排除不可食值。两道基础菜登记在便携烹饪锅，各有四种调味注册。"
aliases: [bonesoup, bonesoup_spice_garlic, bonesoup_spice_sugar, bonesoup_spice_chili, bonesoup_spice_salt, moqueca, moqueca_spice_garlic, moqueca_spice_sugar, moqueca_spice_chili, moqueca_spice_salt, 骨头汤, 海鲜杂烩, 骨头碎片料理, 洋葱番茄鱼料理, 高饥饿汤]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/eater.lua, components/edible.lua, components/stewer.lua, containers.lua, cooking.lua, languages/chinese_s.po, prefablist.lua, prefabs/portablecookpot.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 骨头汤与海鲜杂烩（bonesoup、moqueca）

## 快速判断

- 骨头汤 `bonesoup` 需要恰好两块骨头碎片、生或熟洋葱，以及小于 3 的不可食值。原版每块骨头碎片加 1 点不可食值，第四槽再放树枝就超限。[食材值](../../../raw/current/scripts/cooking.lua#L133-L151)、[骨头汤测试](../../../raw/current/scripts/preparedfoods_warly.lua#L195-L208)
- 海鲜杂烩 `moqueca` 同时查鱼值项、生或熟洋葱、生或熟番茄，并排除不可食值。测试未设最低 1 点鱼值的条件，贡献 0.5 鱼值的小鱼块已能满足鱼值项。[鱼值](../../../raw/current/scripts/cooking.lua#L111-L117)、[海鲜杂烩测试](../../../raw/current/scripts/preparedfoods_warly.lua#L210-L223)
- 两道基础菜只登记在便携烹饪锅，优先级均为 30。便携锅的原版开容器动作检查 `masterchef`，吃成品则按食者和肉类食物类型判定。原味成品可在便携香料站与香料配对生成调味版。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[配方优先级](../../../raw/current/scripts/preparedfoods_warly.lua#L195-L223)、[设备标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[开容器门禁](../../../raw/current/scripts/actions.lua#L1024-L1029)、[动作调用](../../../raw/current/scripts/actions.lua#L1094-L1107)、[食性判定](../../../raw/current/scripts/components/eater.lua#L288-L317)、[香料站槽位](../../../raw/current/scripts/containers.lua#L425-L432)、[调味配对](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `bonesoup` | `bonesoup_spice_garlic`、`bonesoup_spice_sugar`、`bonesoup_spice_chili`、`bonesoup_spice_salt` | [骨头汤](../../../raw/current/scripts/languages/chinese_s.po#L342570-L342572) |
| `moqueca` | `moqueca_spice_garlic`、`moqueca_spice_sugar`、`moqueca_spice_chili`、`moqueca_spice_salt` | [海鲜杂烩](../../../raw/current/scripts/languages/chinese_s.po#L348705-L348707) |

便携菜表为基础菜赋名，香料生成器用其 `data` 派生调味配方及名称，工厂据 `data.name` 分别返回两件基础 Prefab 与八件调味 Prefab。成品用 `preparedfood` 和配方声明的 `masterfood` 标签，调味版保留两种标签并加 `spicedfood`。主模拟挂载可食、物品栏、堆叠与保质组件，正保质期到期替换为 `spoiled_food`。调味显示以基础译名填入香料模板。[赋名](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L235)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[便携菜入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L48-L79)、[主模拟和组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[显示函数](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与候选

| 原味成品 | 食物类型 | 生命／饥饿／理智基础值 | 满鲜度基础保质 | 烹饪系数 |
|---|---|---|---|---|
| 骨头汤 | `FOODTYPE.MEAT` | +32／+150／+5 | 10 天 | 2 |
| 海鲜杂烩 | `FOODTYPE.MEAT` | +60／+112.5／+33 | 8 天 | 2 |

[配方与数值](../../../raw/current/scripts/preparedfoods_warly.lua#L195-L223)、[生命和理智](../../../raw/current/scripts/tuning.lua#L2033-L2047)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2059)、[饥饿](../../../raw/current/scripts/tuning.lua#L2068-L2075)。两菜的原味配方没有专用进食回调，工厂使用各自的配方数据赋三维。便携锅时间为基础时间乘菜品系数及设备倍率 0.8，满鲜度基础保质仍要经过锅内鲜度与收获写回规则。[食用配置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L124)、[设备倍率](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L290)、[倍率常量](../../../raw/current/scripts/tuning.lua#L4632)、[计时及出锅](../../../raw/current/scripts/components/stewer.lua#L146-L172)、[鲜度写回](../../../raw/current/scripts/components/stewer.lua#L282-L305)

- **骨头汤看碎片数与总不可食值。** 烹饪锅依据食材表判断未烧毁锅具能否收料。两块骨头碎片、一份洋葱、一份胡萝卜，碎片数和不可食值均为 2，可匹配骨头汤。相同投料也能匹配优先级 −5 的蒸树枝，在便携锅里由骨头汤优先。将胡萝卜换成树枝，骨头碎片数量仍为 2，不可食值成为 3，骨头汤失配。树枝能入锅，失败发生在配方求值阶段。[锅滤](../../../raw/current/scripts/containers.lua#L373-L390)、[胡萝卜和洋葱](../../../raw/current/scripts/cooking.lua#L100-L101)、[树枝](../../../raw/current/scripts/cooking.lua#L134)、[骨头碎片](../../../raw/current/scripts/cooking.lua#L151)、[按份计数和累加](../../../raw/current/scripts/cooking.lua#L217-L230)、[骨头汤测试](../../../raw/current/scripts/preparedfoods_warly.lua#L195-L198)、[蒸树枝](../../../raw/current/scripts/preparedfoods.lua#L1035-L1050)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **海鲜杂烩看鱼值项与蔬菜名称。** 洋葱和番茄的熟名分别为 `onion_cooked`、`tomato_cooked`。小鱼块、洋葱、番茄、冰可通过，换成只有肉值的鸟腿就缺鱼值。把冰换成树枝，鱼值和名称仍合格，却因不可食值败给自己的排除条件。若用陆态龙虾、冰、洋葱、番茄，便携锅内海鲜杂烩与龙虾汤均以优先级 30、权重 1 进入最高候选池，按权重抽取。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L64)、[菜值](../../../raw/current/scripts/cooking.lua#L100-L101)、[鸟腿](../../../raw/current/scripts/cooking.lua#L108)、[小鱼块](../../../raw/current/scripts/cooking.lua#L116)、[树枝和冰](../../../raw/current/scripts/cooking.lua#L134-L137)、[陆态龙虾](../../../raw/current/scripts/cooking.lua#L153)、[海鲜杂烩](../../../raw/current/scripts/preparedfoods_warly.lua#L210-L223)、[龙虾汤](../../../raw/current/scripts/preparedfoods.lua#L677-L689)、[普通菜权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[便携菜权重](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L233)、[最高候选池和加权](../../../raw/current/scripts/cooking.lua#L238-L284)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 骨头碎片、鱼肉 | 提供不可食值或鱼值的配料 | [[reference/prefabs/boneshard#用途与配方|骨头碎片入锅]]、[[reference/prefabs/fishmeat#获得与消费|鱼肉链]] |
| 蒸树枝、龙虾汤 | 前者与骨头汤竞争，后者可与海鲜杂烩同分 | [[reference/prefabs/crockpot-beefalo-feed-and-treat#配方与基础收益|蒸树枝判定]]、[[reference/prefabs/crockpot-lobster-dishes#陆态原料候选与收益|龙虾汤候选]] |
| 便携烹饪锅、便携香料站 | 基础成品与四种调味的接入 | [[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/prefabs/portable-spicer|便携香料站]] |
| 锅料理共用链 | 工厂、锅内保质、出锅鲜度和调味效果 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]；[盐味与正生命](../../../raw/current/scripts/components/edible.lua#L121-L142) |

## 验证记录

- Steam build 26474873。源码审阅覆盖两件基础和八件调味注册、简中名、四格入锅与成品筛选、同优先级例、三维、烹饪系数和基础保质。
- 未穷举四槽组合、食者修正和客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
