---
title: "曼德拉草汤（mandrakesoup）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "曼德拉草汤在三种烹饪锅里检查生曼德拉草名称，优先级为 10，满鲜度基础保质 6 天。煮汤和喝原味汤均不触发生件或熟件的范围催眠回调。便携香料站能制作四种调味变体。"
aliases: [mandrakesoup, mandrakesoup_spice_garlic, mandrakesoup_spice_sugar, mandrakesoup_spice_chili, mandrakesoup_spice_salt, 曼德拉草汤, 生曼德拉草入锅, 曼德拉草汤会催眠吗, 高饥饿汤]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/cookable.lua, components/cooker.lua, components/edible.lua, components/stewer.lua, containers.lua, cooking.lua, languages/chinese_s.po, prefablist.lua, prefabs/mandrake_inactive.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 曼德拉草汤（mandrakesoup）

## 快速判断

- 普通烹饪锅、便携烹饪锅、档案馆烹饪锅都登记 `mandrakesoup`。测试只查生曼德拉草 `mandrake`，过测后按优先级 10 与同锅配方比较。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L198)、[煮汤条件](../../../raw/current/scripts/preparedfoods.lua#L159-L171)、[候选比较](../../../raw/current/scripts/cooking.lua#L238-L262)
- 原版锅具按食材表拒收 `cookedmandrake`。生曼德拉草直接烤制、吃生件和吃熟件走各自的曼德拉草催眠回调。锅里投料和收汤由 `stewer` 处理，原味汤的食谱没有 `oneatenfn`。[食材别名与查表](../../../raw/current/scripts/cooking.lua#L177-L187)、[锅具过滤](../../../raw/current/scripts/containers.lua#L373-L390)、[范围催眠](../../../raw/current/scripts/prefabs/mandrake_inactive.lua#L47-L67)、[锅内耗料](../../../raw/current/scripts/components/stewer.lua#L130-L176)、[原味数据](../../../raw/current/scripts/preparedfoods.lua#L159-L171)
- 汤是蔬菜食物 `FOODTYPE.VEGGIE`，基础值为生命 +100、饥饿 +150、理智 +5，满鲜度基础保质 6 天。`cooktime = 3` 是锅具时间系数。[配方数据](../../../raw/current/scripts/preparedfoods.lua#L159-L171)、[生命与理智](../../../raw/current/scripts/tuning.lua#L2038-L2044)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2059)、[饥饿](../../../raw/current/scripts/tuning.lua#L2068-L2075)、[烹饪计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `mandrakesoup` | `mandrakesoup_spice_garlic`、`mandrakesoup_spice_sugar`、`mandrakesoup_spice_chili`、`mandrakesoup_spice_salt` | [曼德拉草汤](../../../raw/current/scripts/languages/chinese_s.po#L347759-L347762) |

基础菜的表键写入 `data.name`，便携香料站的四种配方由基础菜和各香料键拼名派生。两表都经共用工厂返回 `Prefab(data.name, ...)`。基础汤使用默认的 `cook_pot_food` 外观，主模拟以该菜数据配置 `edible`，并按正保质期挂 `perishable`。调味名按基础菜名称套香料模板，保质期沿用汤的 `perishtime`，共用的锅内鲜度及收获写回见下方入口。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[派生与命名](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[默认外观](../../../raw/current/scripts/prefabs/preparedfoods.lua#L39-L67)、[主模拟挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[调味显示](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[显示接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 锅内候选与催眠边界

- 锅具共用四个食材槽，每槽提交一次实际 Prefab 名。`cooking.lua` 给 `mandrake` 登记 1 菜值和 1 魔法值，食材派生得到的是 `mandrake_cooked` 键。真实熟件 `cookedmandrake` 既无独立食材登记也无别名，过不了原版入锅过滤。曼德拉草汤的测试读取 `names.mandrake`，单靠菜值和魔法值无法满足。[四槽与过滤](../../../raw/current/scripts/containers.lua#L348-L390)、[槽位收集](../../../raw/current/scripts/components/stewer.lua#L130-L148)、[熟名派生](../../../raw/current/scripts/cooking.lua#L46-L64)、[食材值](../../../raw/current/scripts/cooking.lua#L127)、[别名表和查询](../../../raw/current/scripts/cooking.lua#L177-L187)、[熟件注册](../../../raw/current/scripts/prefabs/mandrake_inactive.lua#L149-L150)、[煮汤测试](../../../raw/current/scripts/preparedfoods.lua#L159-L163)
- 加入生曼德拉草即可通过汤的名称判断。其他槽仍可把更高优先级配方送入候选。例如生曼德拉草、龙虾 `wobster_sheller_land`、冰和树枝，同一锅也满足龙虾汤的龙虾及冰值条件，龙虾汤优先级 30 会淘汰曼德拉草汤。若想保留投过的曼德拉草，要在开始烹饪前取出，`stewer` 选出成品并启动计时后会销毁投料。[冰和树枝](../../../raw/current/scripts/cooking.lua#L134-L137)、[龙虾入锅键](../../../raw/current/scripts/cooking.lua#L153)、[曼德拉草汤](../../../raw/current/scripts/preparedfoods.lua#L159-L171)、[龙虾汤](../../../raw/current/scripts/preparedfoods.lua#L677-L689)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)、[耗料时机](../../../raw/current/scripts/components/stewer.lua#L142-L176)
- 火上烤生曼德拉草走 `cooker:CookItem`，由 `cookable` 调用生件挂上的 `oncooked`，再生成熟件。锅走 `stewer` 的成品计算、耗料和收获生成，流程不会调用投料的 `cookable:Cook`。生件或熟件被吃时各自使用 `oneaten_raw` 或 `oneaten_cooked`。喝基础汤时工厂交给 `edible` 的 `data.oneatenfn` 为空。调味版可获得对应香料的额外效果，汤的配方中没有原料的范围催眠接线。[烹饪动作分支](../../../raw/current/scripts/actions.lua#L2014-L2052)、[直接烤制](../../../raw/current/scripts/components/cooker.lua#L25-L27)、[烤制回调](../../../raw/current/scripts/components/cookable.lua#L18-L28)、[生件的挂载](../../../raw/current/scripts/prefabs/mandrake_inactive.lua#L105-L111)、[生熟食用回调](../../../raw/current/scripts/prefabs/mandrake_inactive.lua#L119-L144)、[锅内选菜与耗料](../../../raw/current/scripts/components/stewer.lua#L130-L176)、[收获生成](../../../raw/current/scripts/components/stewer.lua#L276-L285)、[汤的完整配方](../../../raw/current/scripts/preparedfoods.lua#L159-L171)、[工厂接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L124)、[食用回调判断](../../../raw/current/scripts/components/edible.lua#L183-L186)、[调味回调组合](../../../raw/current/scripts/spicedfoods.lua#L60-L75)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 曼德拉草、熟曼德拉草 | 生件是配方食材，两件食用及生件烧烤各有范围催眠 | [[reference/prefabs/mandrake#吃下与烹饪的催眠|曼德拉草催眠]] |
| 龙虾汤 | 生曼德拉草与龙虾、冰同投时的高优先级候选 | [[reference/prefabs/crockpot-lobster-dishes#陆态原料候选与收益|龙虾汤候选]] |
| 锅料理共用逻辑 | 成品组件、锅内新鲜度、出锅保质与调味 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅覆盖基础及四个调味注册、简中名、锅具登记与食材过滤、候选竞争、基础数值、保质以及烧烤和煮汤的回调分界，Steam build 26474873。
- 未穷举同锅的全部投料、角色食性修正和客户端显示。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
