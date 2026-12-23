---
title: "蘑菇蛋糕与酿夜帽（shroomcake、shroombait）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "蘑菇蛋糕点名四种生蘑菇，进食后请求困倦抗性与短时免疫。酿夜帽要求至少两份生月亮蘑菇和生怪物肉，按食者组件请求睡眠或昏睡。两道基础菜均登记到三种烹饪锅，调味版保留各自的进食回调。"
aliases: [shroomcake, shroomcake_spice_garlic, shroomcake_spice_sugar, shroomcake_spice_chili, shroomcake_spice_salt, shroombait, shroombait_spice_garlic, shroombait_spice_sugar, shroombait_spice_chili, shroombait_spice_salt, 蘑菇蛋糕, 酿夜帽, 月亮蘑菇入锅, 怪物肉催眠料理, 困倦抗性, 蠕虫咀嚼酿夜帽]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/debuffable.lua, components/eater.lua, components/edible.lua, components/grogginess.lua, components/sleeper.lua, components/stewer.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/foodbuffs.lua, prefabs/preparedfoods.lua, prefabs/worm_boss.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, stategraphs/SGworm_boss_head.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇蛋糕与酿夜帽（shroomcake、shroombait）

## 快速判断

- 蘑菇蛋糕 `shroomcake` 检查红、绿、蓝、月亮四种生蘑菇的名称。吃下后，对有 `grogginess` 且未死亡、非鬼魂的食用者调用 `ResetGrogginess`，再请求困倦抗性和短时免疫。[配方与回调](../../../raw/current/scripts/preparedfoods.lua#L851-L878)
- 酿夜帽 `shroombait` 要至少两份生月亮蘑菇与生怪物肉。吃下后根据食者组件请求睡眠或昏睡，巨大洞穴蠕虫的头部状态图另有咀嚼基础酿夜帽后的眩晕分支。[配方与回调](../../../raw/current/scripts/preparedfoods.lua#L1071-L1095)、[咀嚼分支](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L230-L259)
- 两道基础菜在普通烹饪锅、便携烹饪锅、档案馆烹饪锅的优先级都是 30。沃利菜谱只额外加入便携锅。调味菜由便携香料站制作，继续使用基础菜的进食效果。[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[回调组合](../../../raw/current/scripts/spicedfoods.lua#L60-L75)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `shroomcake` | `shroomcake_spice_garlic`、`shroomcake_spice_sugar`、`shroomcake_spice_chili`、`shroomcake_spice_salt` | [蘑菇蛋糕](../../../raw/current/scripts/languages/chinese_s.po#L352144-L352147) |
| `shroombait` | `shroombait_spice_garlic`、`shroombait_spice_sugar`、`shroombait_spice_chili`、`shroombait_spice_salt` | [酿夜帽](../../../raw/current/scripts/languages/chinese_s.po#L352139-L352142) |

基础表用键名赋 `data.name`，调味表为每道基础菜拼接四个小写香料键。两表都由 `prefabs/preparedfoods.lua` 的 `Prefab(data.name, ...)` 生成，蘑菇蛋糕使用 `cook_pot_food6`，酿夜帽使用 `cook_pot_food11`。主模拟挂 `edible` 并把 `data.oneatenfn` 接到进食回调，两菜都挂 `perishable`。调味版显示名使用基础菜名与对应香料模板。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四味表和派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[工厂返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[表现与接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L25-L37)、[主模拟组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147)、[调味名绑定](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

| 成品 | 进入候选的条件 | 优先级 | 食物类型 | 三维（生命／饥饿／理智） | 满鲜度基础保质 | `cooktime` |
|---|---|---|---|---|---|---|
| 蘑菇蛋糕 | `red_cap`、`green_cap`、`blue_cap`、`moon_cap` 各至少一份 | 30 | `GOODIES` | 0／+25／+10 | 15 天 | 1 |
| 酿夜帽 | `moon_cap ≥ 2`，且有 `monstermeat` | 30 | `MEAT` | −20／+18.75／−15 | 15 天 | 1 |

三种锅都用同一个四槽布局，每个槽位贡献一次名称。四种蘑菇的生品和 `*_cooked` 都可入锅，各给 0.5 菜值，但熟蘑菇保留各自熟名。熟怪物肉 `cookedmonstermeat` 归一为 `monstermeat_cooked`，怪物肉干也是独立名称，只有 `monstermeat` 满足酿夜帽的肉类名称测试。表内三维为食谱基础值，实际收益受鲜度和食者结算影响。[四槽与过滤](../../../raw/current/scripts/containers.lua#L348-L390)、[读取槽位](../../../raw/current/scripts/components/stewer.lua#L130-L148)、[派生熟名](../../../raw/current/scripts/cooking.lua#L46-L65)、[蘑菇和怪物肉](../../../raw/current/scripts/cooking.lua#L103-L107)、[别名](../../../raw/current/scripts/cooking.lua#L177-L187)、[计数](../../../raw/current/scripts/cooking.lua#L217-L231)、[蘑菇蛋糕数据](../../../raw/current/scripts/preparedfoods.lua#L851-L864)、[酿夜帽数据](../../../raw/current/scripts/preparedfoods.lua#L1071-L1084)、[三维与保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[收益结算](../../../raw/current/scripts/components/eater.lua#L209-L255)

- 四种生蘑菇占满四槽。把任意一种换成熟品，仍累计 2 菜值，但蘑菇蛋糕会失去候选资格。例如这样替换后仍能通过蔬菜杂烩的菜值测试。[蘑菇蛋糕](../../../raw/current/scripts/preparedfoods.lua#L851-L856)、[蔬菜杂烩](../../../raw/current/scripts/preparedfoods.lua#L240-L250)、[候选比较](../../../raw/current/scripts/cooking.lua#L238-L262)
- 酿夜帽自身的测试未限制第四槽的标签。两份生月亮蘑菇、一个生怪物肉和一根树枝可过酿夜帽测试，同时通过优先级 5 的肉串测试。第四槽改为第二块生怪物肉时，怪物值达到 2，普通与档案馆锅里酿夜帽的优先级压过怪物千层饼的 10，便携锅里酿夜帽与[[reference/prefabs/crockpot-monster-tartare#怪物值与同锅竞争|怪物鞑靼]]同为 30，进入同一最高优先级候选池按权重抽取。[怪物肉和树枝标签](../../../raw/current/scripts/cooking.lua#L103-L107)、[不可食值](../../../raw/current/scripts/cooking.lua#L134)、[肉串](../../../raw/current/scripts/preparedfoods.lua#L143-L150)、[怪物千层饼](../../../raw/current/scripts/preparedfoods.lua#L308-L321)、[酿夜帽](../../../raw/current/scripts/preparedfoods.lua#L1071-L1077)、[怪物鞑靼](../../../raw/current/scripts/preparedfoods_warly.lua#L163-L177)、[锅具和抽取](../../../raw/current/scripts/cooking.lua#L189-L203)、[优先级与权重](../../../raw/current/scripts/cooking.lua#L238-L284)

## 进食与咀嚼效果

- **蘑菇蛋糕的两条计时。** 食物回调先尝试清掉已有困倦，再用 `shroomsleepresist` 与 `shroomsleepimmunity` 两个键分别请求 Debuff。附加须通过 Debuff 启用及未死亡、非鬼魂门禁。目标有 `grogginess` 时，抗性来源加 10，配置持续一游戏日（480 秒），免疫来源让 `AddGrogginess` 提前返回，配置持续一个时间段（30 秒）。同键续吃重置对应计时，到期撤下各自的来源。`ResetGrogginess` 也受已有免疫的减量门禁，状态图的苏醒条件见 [[reference/components/grogginess#状态与清理|困倦状态与清理]]。[食用回调](../../../raw/current/scripts/preparedfoods.lua#L866-L877)、[Debuff 门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[同键扩展](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[附加和撤下来源](../../../raw/current/scripts/prefabs/foodbuffs.lua#L106-L128)、[计时与续时](../../../raw/current/scripts/prefabs/foodbuffs.lua#L134-L179)、[Buff 注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L224-L225)、[抗性与时长](../../../raw/current/scripts/tuning.lua#L5625-L5630)、[时间段换算](../../../raw/current/scripts/tuning.lua#L19-L20)、[抗性加算](../../../raw/current/scripts/components/grogginess.lua#L110-L116)、[免疫门禁](../../../raw/current/scripts/components/grogginess.lua#L170-L194)、[清除困倦](../../../raw/current/scripts/components/grogginess.lua#L218-L235)
- **酿夜帽对食用者结算。** `edible` 回调有 `sleeper` 时先调用 `AddSleepiness(10, 20)`，其次有 `grogginess` 时调用 `AddGrogginess(10, 20)`，两组件都没有时发出 `knockedout`。20 秒来自 `PANFLUTE_SLEEPTIME`，是组件输入。实际状态还受抗性、免疫、组件及状态图门禁影响。[回调](../../../raw/current/scripts/preparedfoods.lua#L1085-L1095)、[20 秒常量](../../../raw/current/scripts/tuning.lua#L1931)、[生物睡意](../../../raw/current/scripts/components/sleeper.lua#L248-L257)、[进入睡眠门禁](../../../raw/current/scripts/components/sleeper.lua#L279-L283)、[困倦门禁](../../../raw/current/scripts/components/grogginess.lua#L170-L194)、[进食顺序](../../../raw/current/scripts/components/eater.lua#L248-L276)、[调用食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186)
- **巨大洞穴蠕虫读取基础注册名。** `SGworm_boss_head` 在咀嚼时扫描本体库存。头部无 `shadowthrall` 标签且命中 `shroombait` 时，从叠堆移除一份并设置眩晕，随后进入 `stun_pre`。这条精确名称判断对四种调味酿夜帽均不成立。[巨大洞穴蠕虫译名](../../../raw/current/scripts/languages/chinese_s.po#L355304-L355307)、[头部接线](../../../raw/current/scripts/prefabs/worm_boss.lua#L857)、[标签检查](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L16-L18)、[消耗与眩晕](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L224-L259)
- **调味保留基础进食回调。** 蒜、糖、辣三种包装先执行各自调味回调，再执行原进食回调。盐保留原进食回调并按常规食物健康量计算处理。此处分别核对回调顺序和效果门禁，见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味效果与盐倍率]]。[香料表](../../../raw/current/scripts/spicedfoods.lua#L17-L23)、[回调组合](../../../raw/current/scripts/spicedfoods.lua#L60-L75)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 生熟蘑菇、怪物肉 | 配方读取点名的生品键，烤制或晾干改变名称 | [[reference/prefabs/mushrooms#生熟数值与鲜度|生熟蘑菇]]、[[reference/prefabs/monstermeat#消费端|怪物肉作锅具食材]] |
| 怪物千层饼 | 添加第二份生怪物肉后与酿夜帽同锅比较 | [[reference/prefabs/crockpot-rabbit-and-monster-meats#怪物千层饼的竞争与食者结算|怪物千层饼的竞争]] |
| `grogginess`、`sleeper` | 蛋糕的来源型抗性与免疫，酿夜帽的睡意与困倦阈值 | [[reference/components/grogginess#关键接口|困倦接口]]、[[reference/components/sleeper#关键接口|生物睡眠接口]] |
| 锅料理共用逻辑 | 三锅、调味站及锅内出品的新鲜度结算 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]] |

## 验证记录

- 源码审阅覆盖两道菜的基础及调味注册、简中显示名、三锅候选、基础值、食用回调与其组件门禁，以及咀嚼状态中的酿夜帽精确键判断，Steam build 26474873。
- 未穷举所有四槽组合、食者修正、状态图最终睡眠时长或蠕虫的完整战斗循环。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
