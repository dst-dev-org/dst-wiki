---
title: "伏特羊肉冻（voltgoatjelly）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "伏特羊肉冻只登记在便携烹饪锅，点名伏特羊角、要求至少 2 点甜味且无肉标签。食用后申请限时带电攻击，普通命中沿战斗组件按目标湿度和电免疫计算倍率。WX-78 食用还会请求增加 1 点电量。"
aliases: [voltgoatjelly, voltgoatjelly_spice_garlic, voltgoatjelly_spice_sugar, voltgoatjelly_spice_chili, voltgoatjelly_spice_salt, 伏特羊肉冻, 伏特羊角入锅, 食用后攻击带电, WX-78 料理充能]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [componentutil.lua, components/combat.lua, components/debuffable.lua, components/eater.lua, components/edible.lua, components/electricattacks.lua, components/projectile.lua, components/stewer.lua, components/upgrademoduleowner.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/foodbuffs.lua, prefabs/portablecookpot.lua, prefabs/preparedfoods.lua, prefabs/wx78.lua, prefabs/wx78_common.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 伏特羊肉冻（voltgoatjelly）

## 快速判断

- 便携烹饪锅中的伏特羊肉冻精确点名 `lightninggoathorn`，要求甜味值 ≥2 且无肉标签。角本身带不可食值，配方允许这一标签。成品是 `GOODIES` 食物。[配方与食性](../../../raw/current/scripts/preparedfoods_warly.lua#L29-L49)、[伏特羊角标签](../../../raw/current/scripts/cooking.lua#L133-L135)、[便携锅表](../../../raw/current/scripts/cooking.lua#L189-L208)
- 成功食用会请求 `buff_electricattack`，添加带电攻击来源。命中结算看实际攻击刺激类型、目标电免疫及湿度，重复进食刷新同键计时。[食用回调](../../../raw/current/scripts/preparedfoods_warly.lua#L43-L47)、[带电来源](../../../raw/current/scripts/prefabs/foodbuffs.lua#L61-L104)、[攻击与倍率](../../../raw/current/scripts/components/combat.lua#L1120-L1145)、[命中调整](../../../raw/current/scripts/components/combat.lua#L1195-L1213)
- WX-78 的独立进食回调读取 `edible.chargevalue`，基础和调味伏特羊肉冻都给它同一电量请求。带电攻击效果与WX-78电量各有消费入口。[电量字段](../../../raw/current/scripts/preparedfoods_warly.lua#L35-L40)、[调味数据复制](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[WX-78 接线](../../../raw/current/scripts/prefabs/wx78.lua#L753-L757)、[电量消费者](../../../raw/current/scripts/prefabs/wx78_common.lua#L979-L992)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
| --- | --- | --- |
| `voltgoatjelly` | `voltgoatjelly_spice_garlic`、`voltgoatjelly_spice_sugar`、`voltgoatjelly_spice_chili`、`voltgoatjelly_spice_salt` | [伏特羊肉冻](../../../raw/current/scripts/languages/chinese_s.po#L354175-L354177) |

沃利配方表将键写入 `data.name`，调味生成器拼接基础名与四个小写调味键。香料站用原味成品与对应调味料匹配，优先级 100，烹饪系数 0.12。两张数据表均传给共用工厂，网络初始化后在主模拟把回调、电量及保质数据装到成品上。简中调味名按模板组合，例如「辣伏特羊肉冻」。另见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]。[基础赋名](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L233)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[专属菜表入口](../../../raw/current/scripts/spicedfoods.lua#L80-L83)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[预载清单](../../../raw/current/scripts/prefablist.lua#L960)、[效果与保质装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146)、[显示函数](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

| 四格候选条件 | 优先级 | 食性 | 生命／饥饿／理智 | 基础保质期 | 烹饪系数 |
| --- | ---: | --- | --- | --- | ---: |
| 点名 `lightninggoathorn`，`sweetener ≥ 2`，无 `meat` | 30 | `GOODIES` | +3／+37.5／+10 | 10 天 | 2 |

原味登记、角色开盖门槛与成品食性见 [[reference/prefabs/crockpot-nightmare-pie-and-glowberry-mousse#配方与基础收益|便携锅料理入口]]。表中是基础值，便携锅内耗时约 32 秒（基础时长 ×2×0.8）。成品新鲜度规则见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[配方数据](../../../raw/current/scripts/preparedfoods_warly.lua#L29-L49)、[日长与保质倍率](../../../raw/current/scripts/tuning.lua#L19-L47)、[三维与保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[基础时长](../../../raw/current/scripts/tuning.lua#L2106)、[便携锅倍率](../../../raw/current/scripts/tuning.lua#L4632)、[倍率接线](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L286)、[计时与新鲜度](../../../raw/current/scripts/components/stewer.lua#L146-L172)

- [[reference/prefabs/lightninggoathorn|伏特羊角]] 一份、蜂蜜两份、冰一份满足候选条件。蜂蜜、蜂巢各提供 1 点甜味，[[reference/prefabs/honey|蜂王浆]] 提供 3 点，均可凑足条件。羊奶提供乳制品值，但不能代替点名的角。把冰换成一份小肉会因出现肉值而失配。[甜味登记](../../../raw/current/scripts/cooking.lua#L97-L98)、[小肉](../../../raw/current/scripts/cooking.lua#L106-L109)、[角、冰与羊奶](../../../raw/current/scripts/cooking.lua#L133-L145)、[配方判断](../../../raw/current/scripts/preparedfoods_warly.lua#L29-L33)
- 伏特羊角、蜂王浆、两份蜂蜜使甜味值为 5。便携锅中同时通过羊肉冻优先级 30、[[reference/prefabs/crockpot-butterfly-muffin-and-taffy|太妃糖]] 优先级 10；羊角的不可食值使彩虹糖豆的测试失败。最高优先级池选羊肉冻。普通和档案馆烹饪锅的食材可以同样入槽，但该配方未登记，候选改由各自锅表决定。[材料槽](../../../raw/current/scripts/containers.lua#L373-L390)、[分锅登记](../../../raw/current/scripts/cooking.lua#L185-L208)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L217-L262)、[太妃糖](../../../raw/current/scripts/preparedfoods.lua#L33-L46)、[彩虹糖豆](../../../raw/current/scripts/preparedfoods.lua#L457-L477)、[羊肉冻](../../../raw/current/scripts/preparedfoods_warly.lua#L29-L49)

## 进食后的带电攻击与充能

- 成功进食后，食物回调给食者请求 `buff_electricattack`。食者需允许 Debuff 且未死亡或变鬼。同键已存在时延长原实例，计时器重置为默认白昼段常量 `day_time = 300` 秒。Buff 附加时加入 `electricattacks` 来源，计时到期或目标死亡触发停止并移除该来源，组件在最后一个来源移除后卸载。[食用调用顺序](../../../raw/current/scripts/components/eater.lua#L270-L276)、[回调接线](../../../raw/current/scripts/components/edible.lua#L183-L186)、[申请门禁](../../../raw/current/scripts/entityscript.lua#L2134-L2136)、[Debuff 申请](../../../raw/current/scripts/entityscript.lua#L2148-L2161)、[同键刷新](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[附加与移除](../../../raw/current/scripts/prefabs/foodbuffs.lua#L61-L104)、[计时与死亡](../../../raw/current/scripts/prefabs/foodbuffs.lua#L134-L179)、[计时器与注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L200-L223)、[组件卸载](../../../raw/current/scripts/components/electricattacks.lua#L1-L19)、[默认白昼时间](../../../raw/current/scripts/tuning.lua#L19-L29)、[效果时长](../../../raw/current/scripts/tuning.lua#L4641-L4646)
- `Combat:DoAttack` 在刺激类型为空时先查武器覆盖与武器电刺激，仍为空且攻击者有 `electricattacks` 时补 `electric`。命中带战斗组件的非电免疫目标时，电刺激或本来带电的武器可取「电倍率 + 湿度倍率 × 目标湿度系数」作为伤害计算输入。武器没有专用倍率时用 `1.5 + 1 × GetWetMultiplier()`。无湿度系数时为 1.5，湿度系数为 1 时为 2.5，免疫标签或绝缘装备会跳过电倍率分支。见 [[reference/components/electricattacks#刺激类型湿度与伤害顺序|电刺激与伤害]]。[攻击刺激与命中入口](../../../raw/current/scripts/components/combat.lua#L1120-L1154)、[倍率分支](../../../raw/current/scripts/components/combat.lua#L1195-L1213)、[默认倍率](../../../raw/current/scripts/tuning.lua#L659-L660)、[电免疫](../../../raw/current/scripts/componentutil.lua#L22-L24)、[目标湿度系数](../../../raw/current/scripts/entityscript.lua#L769-L789)
- 电火花监听 `onattackother` 并另行跳过纯发射阶段和已有电刺激的武器。普通投射物的命中会把其 `stimuli` 传回 `DoAttack`，仍受该攻击路径的优先级与免疫规则约束。[表现分支](../../../raw/current/scripts/prefabs/foodbuffs.lua#L66-L89)、[发射时序](../../../raw/current/scripts/components/combat.lua#L1166-L1189)、[投射物命中](../../../raw/current/scripts/components/projectile.lua#L243-L262)
- WX-78 通过 `SetOnEatFn(WX78Common.OnEat)` 接入充能，食用时读取成品的 `chargevalue`（`WX78_CHARGE_SMALL=1`），把 +1 传给升级模块组件，由组件按最大电量钳制。该食者回调早于成品回调，电量增加与带电攻击可在同一口食物消费中各自请求。[装配](../../../raw/current/scripts/prefabs/wx78.lua#L753-L757)、[读取电量](../../../raw/current/scripts/prefabs/wx78_common.lua#L979-L992)、[常量](../../../raw/current/scripts/tuning.lua#L9446)、[限制与更新](../../../raw/current/scripts/components/upgrademoduleowner.lua#L335-L346)、[两回调顺序](../../../raw/current/scripts/components/eater.lua#L270-L276)

## 调味与关联机制

蒜、甜、辣调味的组合回调先请求调味效果，再请求原味电击效果，盐味版仍保留原回调与食用充能值。辣味的攻伤倍率来源与 `electricattacks` 分开，战斗组件按实际命中结算使用它们。辣味腹内升温需要食者有 `temperature`，盐味的额外生命收益受保质分支影响。通用规则见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[调味入口](../../../raw/current/scripts/spicedfoods.lua#L5-L23)、[数据与回调](../../../raw/current/scripts/spicedfoods.lua#L25-L75)、[辣味攻击来源](../../../raw/current/scripts/prefabs/foodbuffs.lua#L17-L26)、[生命读取](../../../raw/current/scripts/components/edible.lua#L121-L142)、[腹温结算](../../../raw/current/scripts/components/edible.lua#L183-L208)、[盐味配置](../../../raw/current/scripts/tuning.lua#L4635-L4639)

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
| --- | --- | --- | --- |
| 组件：`edible`、`inventoryitem`、`stackable`、`perishable` | 接食性、电量、回调及限期腐坏 | 原味及调味，主模拟 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]，[组装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146) |
| 组件：`stewer` | 按锅具选择配方，调味输入为成品和对应调味料 | 便携锅产基础菜，便携香料站产四变体 | [[reference/components/stewer]]，[取料](../../../raw/current/scripts/components/stewer.lua#L130-L147)、[香料站槽位](../../../raw/current/scripts/containers.lua#L425-L444) |
| 关联 Prefab：`buff_electricattack` | 进食时向食者申请；附加电击来源与表现监听 | 原味及调味，需通过附加门禁 | [[reference/components/debuffable]]、[[reference/components/electricattacks]]，[来源与监听](../../../raw/current/scripts/prefabs/foodbuffs.lua#L61-L104)、[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L213-L225) |
| 组件：`upgrademoduleowner` | WX-78 食用时消费成品提供的电量值 | 仅有该进食回调的宿主，最大电量钳制 | [WX-78 进食回调](../../../raw/current/scripts/prefabs/wx78_common.lua#L979-L992)、[上限](../../../raw/current/scripts/components/upgrademoduleowner.lua#L335-L346) |

## 验证记录

- 源码审阅：核对原版配方条件、候选竞争、分锅登记、五个注册、简中名、电击施加和伤害输入、WX-78 充能及调味。
- 未覆盖：所有四格组合、武器或投射物特例、联机表现、存读档和客户端实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
