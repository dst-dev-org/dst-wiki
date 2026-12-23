---
title: "怪物鞑靼（monstertartare）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "怪物鞑靼只在便携烹饪锅登记基础配方。需要至少 2 点怪物值且无不可食值项，优先级 30，高于同判定的怪物千层饼，可与酿夜帽同分。成品的怪物肉标签使强健胃跳过负生命和负理智。"
aliases: [monstertartare, monstertartare_spice_garlic, monstertartare_spice_sugar, monstertartare_spice_chili, monstertartare_spice_salt, 怪物鞑靼, 怪物值烹饪, 强健胃, 酿夜帽同锅竞争]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/eater.lua, components/edible.lua, components/stewer.lua, containers.lua, cooking.lua, languages/chinese_s.po, prefablist.lua, prefabs/portablecookpot.lua, prefabs/preparedfoods.lua, prefabs/webber.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 怪物鞑靼（monstertartare）

## 快速判断

- 怪物鞑靼的基础配方登记在便携烹饪锅 `portablecookpot`。配方读取累计怪物值 ≥2 及不可食值项缺失，优先级 30。怪物千层饼的测试相同，优先级为 10。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[鞑靼测试](../../../raw/current/scripts/preparedfoods_warly.lua#L163-L177)、[千层饼测试](../../../raw/current/scripts/preparedfoods.lua#L308-L321)
- 原味成品是 `FOODTYPE.MEAT`，次要食物类型为 `FOODTYPE.MONSTER`，满鲜度基础保质 10 天，基础生命 −20、饥饿 +62.5、理智 −20。强健胃读取的是成品的 `monstermeat` 标签，会跳过这两项负收益。[配方数值](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L175)、[基础常量](../../../raw/current/scripts/tuning.lua#L2033-L2075)、[强健胃门禁](../../../raw/current/scripts/components/eater.lua#L166-L169)、[结算分支](../../../raw/current/scripts/components/eater.lua#L203-L241)
- 便携锅建筑的 `mastercookware` 标签使原版开容器动作要求 `masterchef`。成品进食由食物类型及食者的 `eater` 条件判定。基础鞑靼可放进便携香料站的成品槽，四种调味分别生成对应的成品注册。[设备标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[开容器门禁](../../../raw/current/scripts/actions.lua#L1024-L1029)、[开容器调用](../../../raw/current/scripts/actions.lua#L1094-L1107)、[食性判定](../../../raw/current/scripts/components/eater.lua#L288-L317)、[香料站槽位](../../../raw/current/scripts/containers.lua#L425-L432)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `monstertartare` | `monstertartare_spice_garlic`、`monstertartare_spice_sugar`、`monstertartare_spice_chili`、`monstertartare_spice_salt` | [怪物鞑靼](../../../raw/current/scripts/languages/chinese_s.po#L348390-L348392) |

便携菜表用表键设置 `data.name`，各菜的缺省候选权重为 1。基础和调味表均由 `preparedfoods` 共用工厂返回 `Prefab(data.name, ...)`。工厂在客户端可见的构造阶段加 `preparedfood` 及配方声明的 `masterfood`、`monstermeat`，再在主模拟挂载 `edible`、`inventoryitem`、`stackable` 和 `perishable`。调味站按基础名与香料名匹配，正保质期和怪物肉标签随浅拷贝保留，实显名称使用基础简中名与香料模板。[键名与权重](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L235)、[标签与端分界](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L108)、[主模拟挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L147)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[便携菜调味入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[显示函数](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 怪物值与同锅竞争

- 怪物肉及其登记的熟、干形态每件贡献 1 点怪物值，榴莲和烤榴莲每件也贡献 1 点。两类食材可混用，鞑靼的测试没有点名怪物肉，也没有肉值下限。树枝与骨头碎片各贡献 1 点不可食值，任一加入都会挡掉鞑靼与千层饼。入锅过滤先依据食材表，配方再单独查标签。[生熟干值派生](../../../raw/current/scripts/cooking.lua#L46-L67)、[榴莲与怪物肉](../../../raw/current/scripts/cooking.lua#L92-L109)、[不可食值](../../../raw/current/scripts/cooking.lua#L133-L151)、[食材过滤](../../../raw/current/scripts/containers.lua#L373-L390)、[按份累加](../../../raw/current/scripts/cooking.lua#L217-L230)、[鞑靼判定](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L167)
- 两份生月亮蘑菇与两份生怪物肉同锅时，怪物值达到 2，酿夜帽也通过它的名称测试。便携锅的鞑靼和酿夜帽均优先级 30，权重各为 1，抽取池淘汰优先级 10 的千层饼。普通烹饪锅和档案馆烹饪锅登记了酿夜帽与千层饼，由酿夜帽胜出。把其中一份生怪物肉换成树枝，酿夜帽仍过测，鞑靼与千层饼少了 1 点怪物值并多出不可食值项。[原料值](../../../raw/current/scripts/cooking.lua#L100-L108)、[树枝](../../../raw/current/scripts/cooking.lua#L134)、[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L203)、[酿夜帽](../../../raw/current/scripts/preparedfoods.lua#L1071-L1077)、[千层饼](../../../raw/current/scripts/preparedfoods.lua#L308-L317)、[鞑靼](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L175)、[通用菜权重](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[便携菜权重](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L230)、[取最高优先级与加权](../../../raw/current/scripts/cooking.lua#L238-L284)
- 配方的 `cooktime = 0.5` 是系数。便携锅再乘设备倍率 0.8 及基础时间，收获时按锅内进度将新鲜度写回成品。[配方与系数](../../../raw/current/scripts/preparedfoods_warly.lua#L164-L175)、[设备倍率](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L290)、[倍率常量](../../../raw/current/scripts/tuning.lua#L4632)、[计时公式](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[收获新鲜度](../../../raw/current/scripts/components/stewer.lua#L282-L305)

## 食者结算与调味

韦伯的主模拟初始化为 `eater` 开启强健胃。这里的 `monstermeat` 标签进入 `DoFoodEffects`，使负生命与负理智分支跳过，饥饿仍走自身结算。盐味给健康倍率增加 0.25，因此能吃且按常规负收益结算时，−20 基础生命值会乘成 −25，再经过食者吸收和自定义修正。强健胃分支在读取料理的生命收益之前就跳过，不会被盐味恢复。蒜、糖、辣调味沿共用香料回调，辣味还给无原始温度配置的鞑靼加腹内升温，食者需有 `temperature` 才会接收温度。[韦伯](../../../raw/current/scripts/prefabs/webber.lua#L121-L124)、[强健胃门禁](../../../raw/current/scripts/components/eater.lua#L166-L169)、[收益读取和应用](../../../raw/current/scripts/components/eater.lua#L203-L256)、[盐的倍率](../../../raw/current/scripts/tuning.lua#L4634-L4639)、[生命计算](../../../raw/current/scripts/components/edible.lua#L121-L142)、[香料回调与温度配置](../../../raw/current/scripts/spicedfoods.lua#L5-L23)、[辣味处理](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[回调接线](../../../raw/current/scripts/spicedfoods.lua#L60-L75)、[食用时的温度门禁](../../../raw/current/scripts/components/edible.lua#L183-L208)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 便携烹饪锅、便携香料站 | 基础配方入口与调味入口 | [[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/prefabs/portable-spicer|便携香料站]] |
| 怪物肉、怪物千层饼、酿夜帽 | 怪物值的来源、同判定低优先级成品与同分候选 | [[reference/prefabs/monstermeat#消费端|怪物肉消费端]]、[[reference/prefabs/crockpot-rabbit-and-monster-meats#怪物千层饼的竞争与食者结算|千层饼竞争]]、[[reference/prefabs/crockpot-mushroom-cake-and-bait#配料门槛与基础收益|酿夜帽判定]] |
| 发光浆果慕斯 | 榴莲同时提供果值和怪物值的同分投料例 | [[reference/prefabs/crockpot-nightmare-pie-and-glowberry-mousse#配方与基础收益|慕斯与鞑靼并列]] |
| 海鲜牛排 | 怪物肉与鱼肉的同锅投料例 | [[reference/prefabs/crockpot-surf-and-turf#配料门槛与竞争|海鲜牛排的候选比较]] |
| 锅料理共用链 | 工厂组件、鲜度和出锅／调味处理 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- Steam build 26474873。源码审阅覆盖基础和四种调味注册、简中名、锅具登记、两组投料候选、成品食性与强健胃及盐味条件。
- 未穷举四槽组合、全部食者修正与客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
