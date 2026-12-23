---
title: "蛙腿三明治与无花果蛙腿三明治（frogglebunwich、frognewton）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "核对两种蛙腿料理的配方候选、同优先级竞争、基础收益及无花果版的升温，并定位各自四款调味成品。"
aliases: [frogglebunwich, frogglebunwich_spice_garlic, frogglebunwich_spice_sugar, frogglebunwich_spice_chili, frogglebunwich_spice_salt, frognewton, frognewton_spice_garlic, frognewton_spice_sugar, frognewton_spice_chili, frognewton_spice_salt, 蛙腿三明治, 无花果蛙腿三明治, 生熟蛙腿配方, 蛙腿料理优先级]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [preparedfoods.lua, preparedfoods_warly.lua, cooking.lua, spicedfoods.lua, prefabs/preparedfoods.lua, tuning.lua, components/edible.lua, components/perishable.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 蛙腿三明治与无花果蛙腿三明治（frogglebunwich、frognewton）

## 快速判断

- 两道菜都接受生蛙腿或熟蛙腿。蛙腿三明治还查蔬菜值至少 0.5，无花果蛙腿三明治查生或熟无花果的精确键。两道菜可同时通过 `test`，优先级都是 1，实际出菜仍由当前锅具的候选表决定。[普通版](../../../raw/current/scripts/preparedfoods.lua#L18-L27)、[无花果版](../../../raw/current/scripts/preparedfoods.lua#L953-L965)、[候选排序](../../../raw/current/scripts/cooking.lua#L238-L262)
- 两道基础成品都是 `FOODTYPE.MEAT`，生命和理智基础值相同；蛙腿三明治饥饿值较高，无花果蛙腿三明治另设正温度效果。食用温度要经过成品冷却比例与食者温度组件。[配方字段](../../../raw/current/scripts/preparedfoods.lua#L22-L27)、[无花果字段](../../../raw/current/scripts/preparedfoods.lua#L958-L965)、[食用结算](../../../raw/current/scripts/components/edible.lua#L201-L207)
- 成品工厂、初始新鲜度和各调料共用改动见[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `frogglebunwich`（蛙腿三明治） | `frogglebunwich_spice_garlic`、`frogglebunwich_spice_sugar`、`frogglebunwich_spice_chili`、`frogglebunwich_spice_salt` |
| `frognewton`（无花果蛙腿三明治） | `frognewton_spice_garlic`、`frognewton_spice_sugar`、`frognewton_spice_chili`、`frognewton_spice_salt` |

两道基础配方键填入 `data.name`，调味工厂为每个键生成四种 `<base>_spice_*` 数据，成品工厂按 `Prefab(data.name, ...)` 注册并返回上表十个对象。基础配方进普通锅、便携锅和远古档案馆锅的配方表，调味配方进便携香料站表。[基础数据键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[变体键](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成输入](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[实际注册返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[各锅注册](../../../raw/current/scripts/cooking.lua#L189-L207)

基础中文名分别取 [FROGGLEBUNWICH](../../../raw/current/scripts/languages/chinese_s.po#L345765-L345767)、[FROGNEWTON](../../../raw/current/scripts/languages/chinese_s.po#L345780-L345782)。调味显示把基础名填入 [蒜香](../../../raw/current/scripts/languages/chinese_s.po#L352600-L352602)、[甜](../../../raw/current/scripts/languages/chinese_s.po#L352620-L352622)、[辣](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352592)、[咸的](../../../raw/current/scripts/languages/chinese_s.po#L352610-L352612) 的 `{food}` 模板。例如 `frognewton_spice_garlic` 显示「蒜香无花果蛙腿三明治」。显示名由实例的 [DisplayNameFn](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37) 计算，名称覆写在 [构造阶段](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L87) 接线。

## 配方与基础收益

三维按生命／饥饿／理智列出。保质是未折算继承新鲜度的基础天数，烹调是数据字段 `cooktime` 倍率。

| 菜 | 候选条件 | 优先级 | 三维 | 保质／烹调 | 温度字段 |
|---|---|---|---|---|---|
| 蛙腿三明治 | `froglegs` 或 `froglegs_cooked`，并且 `tags.veggie >= 0.5` | 1 | +20／+37.5／+5 | 15 天／2 | 基础版默认 0 |
| 无花果蛙腿三明治 | `fig` 或 `fig_cooked`，再配 `froglegs` 或 `froglegs_cooked` | 1 | +20／+25／+5 | 15 天／1 | 基础版 +40，15 秒 |

数值来自 [两道配方](../../../raw/current/scripts/preparedfoods.lua#L18-L30)、[无花果版配方](../../../raw/current/scripts/preparedfoods.lua#L953-L967)、[生命与理智](../../../raw/current/scripts/tuning.lua#L2035-L2047)、[保质与热量](../../../raw/current/scripts/tuning.lua#L2053-L2074)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342) 及 [成品写值](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)。

- **重叠候选。** 蛙腿、无花果、一个红蘑菇再加冰，投料名与标签可同时通过这两项 `test`。蘑菇提供 0.5 蔬菜值，无花果登记的是水果值。两道菜的默认权重都是 1；仅当同时留在最高优先级集合时才一起参与抽取。便携锅还载入其他配方，生熟蛙腿合计至少两份、鱼值 ≥1 且无不可食标签时，优先级 30 的 [[reference/prefabs/crockpot-frogfish-bowl-and-dragonchili-salad#配料门槛与基础收益|蓝带鱼排]]（`frogfishbowl`） 会压过优先级 1 的蛙腿料理。[果蔬与蛙腿](../../../raw/current/scripts/cooking.lua#L92-L109)、[冰](../../../raw/current/scripts/cooking.lua#L137-L137)、[两道测试](../../../raw/current/scripts/preparedfoods.lua#L18-L27)、[无花果版测试](../../../raw/current/scripts/preparedfoods.lua#L953-L956)、[权重默认值](../../../raw/current/scripts/preparedfoods.lua#L1099-L1104)、[实际筛选与抽取](../../../raw/current/scripts/cooking.lua#L238-L283)、[便携锅竞争](../../../raw/current/scripts/preparedfoods_warly.lua#L91-L102)
- **基础温食与辣味。** 无花果版的 +40 是腹内温度偏移配置。带温度组件的食者吃下时，未完全冷却的成品按 `1 - chill` 折算偏移，基础持续时间是 15 秒。辣味普通版由未设温度的分支补 +40／15 秒；辣味无花果版保留 +40／15 秒。两个辣味成品都设 `nochill=true`，后续食品冷却不会消耗这个偏移。[调味分支](../../../raw/current/scripts/spicedfoods.lua#L47-L56)、[食用调用](../../../raw/current/scripts/components/edible.lua#L188-L208)、[冷却守卫](../../../raw/current/scripts/components/edible.lua#L238-L247)、[鲜度组件驱动食品冷却](../../../raw/current/scripts/components/perishable.lua#L198-L204)

## 关联机制导航

| 类型／对象 | 在本页的作用 | 入口 |
|---|---|---|
| 原料 `froglegs`、`froglegs_cooked` | 两道菜按明确的原料名接受生、熟蛙腿 | [[reference/prefabs/froglegs#消费端|蛙腿的锅料理入口]] |
| 原料 `fig`、`fig_cooked` | 无花果版按原料名检查生、熟无花果 | [[reference/prefabs/tropical-gathered-fruits|无花果的生熟形态]] |
| `stewer`、`edible`、`perishable` | 主模拟经锅具选成品，再按锅具的新鲜度规则与收获前的等待时间结算出锅鲜度。成品配置食用收益、温度及腐败 | [[reference/components/stewer|stewer]]、[[reference/components/edible|edible]]、[[reference/components/perishable|perishable]]；[成品端边界](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L123)、[保质配置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L139-L146) |
| `portablespicer` | 便携香料站用基础成品与指定调料键匹配变体 | [[reference/prefabs/portable-spicer|便携香料站]]、[配方](../../../raw/current/scripts/spicedfoods.lua#L26-L41) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两个基础键、八个调味注册、简中显示路径、锅具候选表、重叠条件、基础收益与温度／冷却接线。
- 未穷尽其他候选组合、角色的专属结算、模组配方与冷却模拟。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
