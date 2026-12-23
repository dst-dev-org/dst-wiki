---
title: "火龙果派与南瓜饼干（dragonpie、pumpkincookie）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "核对火龙果派与南瓜饼干的生熟原料键、候选竞争、基础收益、腹温与蜜汁标签，以及各自四种调味变体。"
aliases: [dragonpie, dragonpie_spice_garlic, dragonpie_spice_sugar, dragonpie_spice_chili, dragonpie_spice_salt, pumpkincookie, pumpkincookie_spice_garlic, pumpkincookie_spice_sugar, pumpkincookie_spice_chili, pumpkincookie_spice_salt, 火龙果派, 南瓜饼干, 火龙果入锅, 南瓜甜味值]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [brains/beargerbrain.lua, components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 火龙果派与南瓜饼干（dragonpie、pumpkincookie）

## 快速判断

- 火龙果派读取生或熟火龙果的精确键，要求无肉值；它的基础版本带腹温效果。其他水果可供果值，仍须投放火龙果才能通过本菜的测试。[候选条件与温度](../../../raw/current/scripts/preparedfoods.lua#L128-L141)、[果值登记](../../../raw/current/scripts/cooking.lua#L85-L95)
- 南瓜饼干读取生或熟南瓜键，要求总甜味值至少 2。蜂蜜与蜂巢各给 1 甜味值，蜂王浆给 3；本菜的测试允许含肉值的投料，其他配方仍会参加竞争。[南瓜饼干条件](../../../raw/current/scripts/preparedfoods.lua#L48-L60)、[甜味值与菜值](../../../raw/current/scripts/cooking.lua#L97-L101)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 成品工厂、初始新鲜度与调味共用[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `dragonpie`（火龙果派） | `dragonpie_spice_garlic`、`dragonpie_spice_sugar`、`dragonpie_spice_chili`、`dragonpie_spice_salt` |
| `pumpkincookie`（南瓜饼干） | `pumpkincookie_spice_garlic`、`pumpkincookie_spice_sugar`、`pumpkincookie_spice_chili`、`pumpkincookie_spice_salt` |

两道基础菜进入普通、便携和远古档案馆的锅表，四种调味数据从各自基础键派生，进入便携香料站的配方表。共用工厂按 `Prefab(data.name, ...)` 注册，主模拟配置库存、食用与腐败组件。[基础键赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[派生名](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[生成入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[分表](../../../raw/current/scripts/cooking.lua#L189-L207)、[注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载](../../../raw/current/scripts/prefablist.lua#L960)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146)

基础简中名取 [DRAGONPIE](../../../raw/current/scripts/languages/chinese_s.po#L344995-L344997)、[PUMPKINCOOKIE](../../../raw/current/scripts/languages/chinese_s.po#L350110-L350112)。调味基本显示名由 `displaynamefn` 把基础名代入 `SPICE_*_FOOD`，例如 `dragonpie_spice_chili` 显示「辣火龙果派」。[名称优先级](../../../raw/current/scripts/entityscript.lua#L687-L691)、[显示模板消费](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

三维依序为生命／饥饿／理智，表示 `edible` 的基础值。保质按默认日长计，`cooktime` 是基础烹调时间的倍率，锅具倍率也参与计时。

| 成品 | 候选条件 | 优先级 | 三维／基础保质 | `cooktime` |
|---|---|---|---|---|
| 火龙果派 | 有 `dragonfruit` 或 `dragonfruit_cooked`，无 `meat` | 1 | +40／+75／+5，15 天 | 2 |
| 南瓜饼干 | 有 `pumpkin` 或 `pumpkin_cooked`，`sweetener ≥2` | 10 | 0／+37.5／+15，10 天 | 2 |

两菜均为 `FOODTYPE.VEGGIE`。火龙果派的腹温配置为 +40、10 秒，辣味型保留 +40，将时长延长至 15 秒并加 `nochill`。南瓜饼干基础数据未设置腹温，辣味型另填 +40、15 秒并加 `nochill`。带温度组件的食者吃下时，由 `edible` 按食物冷却状态与调味倍率结算腹温。[派数据](../../../raw/current/scripts/preparedfoods.lua#L128-L141)、[饼干数据](../../../raw/current/scripts/preparedfoods.lua#L48-L60)、[生命和理智常量](../../../raw/current/scripts/tuning.lua#L2035-L2045)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2060)、[热量](../../../raw/current/scripts/tuning.lua#L2068-L2074)、[烹调计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[辣味改写](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[腹温结算](../../../raw/current/scripts/components/edible.lua#L188-L208)

- **火龙果派的填料与锅别。** 火龙果派的测试允许 `inedible`。例如生火龙果加三块营养砖仍通过本菜测试。食谱卡列火龙果 2、土豆 1、辣椒 1，这组食材放入便携烹饪锅也会通过优先级 30 的 [[reference/prefabs/crockpot-frogfish-bowl-and-dragonchili-salad#配料门槛与基础收益|辣龙椒沙拉]]测试，火龙果派会在筛最高优先级时被滤掉。辣龙椒沙拉只追加到便携锅表。[火龙果派测试与卡片](../../../raw/current/scripts/preparedfoods.lua#L128-L141)、[原料值](../../../raw/current/scripts/cooking.lua#L85-L104)、[砖的入锅标签](../../../raw/current/scripts/cooking.lua#L173-L173)、[辣龙椒沙拉](../../../raw/current/scripts/preparedfoods_warly.lua#L111-L114)、[锅别](../../../raw/current/scripts/cooking.lua#L189-L203)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- **南瓜饼干的同分竞争。** 食谱卡列南瓜 1、蜂蜜 2、浆果 1。若换成南瓜 1、蜂蜜 3，甜味值达到 3 且无肉值，优先级同为 10 的太妃糖也通过测试。同处最高优先级的菜进入加权选择。[卡片与饼干测试](../../../raw/current/scripts/preparedfoods.lua#L48-L60)、[太妃糖测试](../../../raw/current/scripts/preparedfoods.lua#L33-L44)、[蜂蜜值](../../../raw/current/scripts/cooking.lua#L97-L97)、[候选筛选与加权](../../../raw/current/scripts/cooking.lua#L238-L283)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 生熟火龙果、生熟南瓜 | 四个原料键各对应自己的生熟态，汇总时火龙果给果值、南瓜给菜值 | [[reference/prefabs/farm-crops-fruit#生熟两态数值|火龙果]]、[[reference/prefabs/farm-crops-staple#生熟两态数值|南瓜]]、[入锅登记与展开](../../../raw/current/scripts/cooking.lua#L46-L64)、[果值与菜值](../../../raw/current/scripts/cooking.lua#L85-L101) |
| 蜜汁料理 | 南瓜饼干的基础与四种调味成品都带 `honeyed`，熊獾挑选可食的地上食物时优先拾取带该标签的目标 | [[reference/prefabs/crockpot-honey-meats#蜜汁标签与腹内温度|蜜汁标签]]、[饼干标签](../../../raw/current/scripts/preparedfoods.lua#L48-L59)、[调味复制](../../../raw/current/scripts/spicedfoods.lua#L25-L29)、[工厂挂标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[熊獾挑选](../../../raw/current/scripts/brains/beargerbrain.lua#L46-L64) |
| `stewer`、`edible`、`perishable` | 锅按自己的表算结果，成品在主模拟挂载食用与腐败组件 | [[reference/components/stewer|stewer]]、[[reference/components/edible|edible]]、[[reference/components/perishable|perishable]]、[选菜调用](../../../raw/current/scripts/components/stewer.lua#L147-L147)、[成品构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146) |
| 营养砖 | 入锅登记为 `inedible=1`；火龙果派可接受这种填料 | [[reference/prefabs/wx78-foodbrick#来源与去向|营养砖入锅]]、[标签](../../../raw/current/scripts/cooking.lua#L173-L173)、[测试](../../../raw/current/scripts/preparedfoods.lua#L128-L131) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两基础键与八调味注册、简中命名、候选竞争、基础三维与保质、腹温和熊獾的蜜汁判定。
- 未枚举整表四槽组合、全部食者修正、熊獾各容器分支或客户端显示。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
