---
title: "彩虹糖豆与粉末蛋糕（jellybean、powcake）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "彩虹糖豆点名蜂王浆，排除不可食值与怪物值，一锅收三颗，无新鲜度，食用后定时回血。粉末蛋糕点名蜂蜜、树枝及玉米、爆米花或两种指定海鱼物品之一，基础保质期为 900 万秒。两道基础菜均登记到三种锅具。"
aliases: [jellybean, jellybean_spice_garlic, jellybean_spice_sugar, jellybean_spice_chili, jellybean_spice_salt, powcake, powcake_spice_garlic, powcake_spice_sugar, powcake_spice_chili, powcake_spice_salt, 彩虹糖豆, 粉末蛋糕, 蜂王浆料理, 持续回血, 无新鲜度, 长保质期]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/debuffable.lua, components/eater.lua, components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/healthregenbuff.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 彩虹糖豆与粉末蛋糕（jellybean、powcake）

## 快速判断

- 彩虹糖豆点名蜂王浆，排除不可食值与怪物值。基础菜每锅三颗，无新鲜度，成功食用后另挂持续回血效果。[食谱](../../../raw/current/scripts/preparedfoods.lua#L457-L477)、[产出份数](../../../raw/current/scripts/components/stewer.lua#L282-L305)、[回血周期](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L1-L17)
- 粉末蛋糕点名蜂蜜、树枝，还要玉米、爆米花或两种指定海鱼物品态之一。基础保质期为 9,000,000 秒，有正保质期的成品走锅内和取出后的鲜度链。[食谱](../../../raw/current/scripts/preparedfoods.lua#L323-L337)、[锅内](../../../raw/current/scripts/components/stewer.lua#L88-L96)、[成品腐败组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L139-L146)
- 两道基础菜都登记到普通、便携和远古档案馆烹饪锅。共用[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|成品工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|保质链]]和[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味链]]。[分锅登记](../../../raw/current/scripts/cooking.lua#L189-L208)

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `jellybean`（彩虹糖豆） | `jellybean_spice_garlic`、`jellybean_spice_sugar`、`jellybean_spice_chili`、`jellybean_spice_salt` |
| `powcake`（粉末蛋糕） | `powcake_spice_garlic`、`powcake_spice_sugar`、`powcake_spice_chili`、`powcake_spice_salt` |

基础数据以表键赋名，调味生成器按四种香料生成名称并把配方登记到便携香料站，最后共用工厂按 `Prefab(data.name, ...)` 注册。工厂在客户端边界前设置外观与 `preparedfood` 等标签，并在主模拟挂载 `edible`、库存和堆叠等组件。[数据赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[香料站登记](../../../raw/current/scripts/cooking.lua#L205-L208)、[加载](../../../raw/current/scripts/prefablist.lua#L960)、[工厂导出](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[分端](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L107)、[主模拟](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L157)

基础简中名取 [JELLYBEAN](../../../raw/current/scripts/languages/chinese_s.po#L346930-L346932) 与 [POWCAKE](../../../raw/current/scripts/languages/chinese_s.po#L350060-L350062)。调味的基础显示名由 `displaynamefn` 把对应基础名代入 `SPICE_*_FOOD`。[模板消费](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[回调设置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[名称读取](../../../raw/current/scripts/entityscript.lua#L687-L691)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维按生命／饥饿／理智列 `edible` 基础值，`cooktime` 是烹调时间倍率，实际计时还乘锅具倍率。[挂载食用字段](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[生命与理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2043)、[计时公式](../../../raw/current/scripts/components/stewer.lua#L167-L172)

| 成品 | 进入候选的条件 | 优先级 | 食物类型、三维与 `cooktime` |
|---|---|---|---|
| 彩虹糖豆 | 有 `royal_jelly`，且无 `inedible` 和 `monster` 标签值 | 12 | `FOODTYPE.GOODIES`，+2／0／+5，2.5。[食谱](../../../raw/current/scripts/preparedfoods.lua#L457-L477)、[初始生命值常量](../../../raw/current/scripts/tuning.lua#L194-L196) |
| 粉末蛋糕 | 有 `twigs`、`honey`，且有 `corn`、`corn_cooked`、`oceanfish_small_5_inv`、`oceanfish_medium_5_inv` 中任一键 | 10 | `FOODTYPE.VEGGIE`，−3／0／0，0.5。[食谱](../../../raw/current/scripts/preparedfoods.lua#L323-L337) |

- 蜂王浆自身给 3 点甜味值。放入一份蜂王浆与三份蜂蜜时，同时满足彩虹糖豆和太妃糖；彩虹糖豆的 12 高于太妃糖的 10。把蜂王浆换成蜂蜜，丢失彩虹糖豆的名称条件；保留蜂王浆但加入树枝，也会因树枝贡献不可食值而失配。[食材登记](../../../raw/current/scripts/cooking.lua#L97-L101)、[树枝登记](../../../raw/current/scripts/cooking.lua#L133-L137)、[太妃糖](../../../raw/current/scripts/preparedfoods.lua#L33-L46)、[彩虹糖豆](../../../raw/current/scripts/preparedfoods.lua#L457-L477)、[筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 粉末蛋糕食谱卡给出一份蜂蜜、一份玉米和两份树枝。候选条件只需出现 `twigs`，没有树枝件数下限 2 或总不可食值上限。换掉一份树枝为生鱼肉 `fishmeat`，与蜂蜜、玉米同锅时，还会同时命中炸鱼排和鱼肉玉米卷。三道菜优先级都是 10，选菜先筛整锅的最高优先级，再按权重抽取。[粉末蛋糕](../../../raw/current/scripts/preparedfoods.lua#L323-L337)、[鱼肉登记](../../../raw/current/scripts/cooking.lua#L111-L117)、[树枝不可食值](../../../raw/current/scripts/cooking.lua#L133-L137)、[炸鱼排](../../../raw/current/scripts/preparedfoods.lua#L79-L92)、[鱼肉玉米卷](../../../raw/current/scripts/preparedfoods.lua#L280-L292)、[加权](../../../raw/current/scripts/cooking.lua#L238-L286)

## 保质、产出与食用效果

- 彩虹糖豆的 `perishtime = nil`。成品不挂 `perishable`，锅不汇总原料新鲜度，也不启动成品留锅的腐败计时。基础食谱的 `stacksize = 3` 由收获接线设置，四种调味食谱清除这个字段，香料站一次收一份；调味浅拷贝仍保留无腐败计时的状态。[基础字段](../../../raw/current/scripts/preparedfoods.lua#L457-L477)、[工厂门槛](../../../raw/current/scripts/prefabs/preparedfoods.lua#L139-L146)、[锅内原料分支](../../../raw/current/scripts/components/stewer.lua#L146-L165)、[煮好计时](../../../raw/current/scripts/components/stewer.lua#L88-L96)、[收获](../../../raw/current/scripts/components/stewer.lua#L282-L305)、[调味浅拷贝与数量](../../../raw/current/scripts/spicedfoods.lua#L25-L45)
- 粉末蛋糕及其调味版有 `perishable`，基础保质 9,000,000 秒，按默认 480 秒一天折合 18,750 游戏天。实际鲜度受锅内初始比例、留锅时间、收获后的腐败机制影响。[日长](../../../raw/current/scripts/tuning.lua#L19-L20)、[基础字段](../../../raw/current/scripts/preparedfoods.lua#L323-L337)、[调味浅拷贝](../../../raw/current/scripts/spicedfoods.lua#L25-L28)、[鲜度分支](../../../raw/current/scripts/components/stewer.lua#L146-L165)、[收获鲜度](../../../raw/current/scripts/components/stewer.lua#L301-L305)、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|共用保质链]]
- 彩虹糖豆先按 `edible` 结算即时生命基础值 +2，成功进食再用 `oneatenfn` 请求 `healthregenbuff`。效果挂接后每 2 秒向仍有生命组件、活着且未变鬼魂的食者请求治疗 2 点，默认计时 120 秒。再次施加同名效果时重置 `regenover` 与周期任务。食者死亡、周期检查失败或计时到期均会停止效果。图鉴配置值 122 与当前可恢复的生命量、食用修正及计时结算分开理解。[进食与回调时序](../../../raw/current/scripts/components/eater.lua#L198-L219)、[即时结算](../../../raw/current/scripts/components/eater.lua#L244-L275)、[食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186)、[提交效果](../../../raw/current/scripts/preparedfoods.lua#L470-L476)、[接收门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2161)、[续期入口](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[回血与停用](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L1-L31)、[到期与移除接线](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L52-L60)、[默认常量](../../../raw/current/scripts/tuning.lua#L194-L196)
- 彩虹糖豆的蒜香、甜味和辣味版先申请对应香料效果，再走基础回血回调。咸味版保留回血回调，盐味的 25% 作用在 `edible:GetHealth` 的即时值，周期治疗仍由 `healthregenbuff` 取同一个 2。食者会结算负食效且无其他修正时，咸味粉末蛋糕的即时生命变化为 `−3 × 1.25 = −3.75`。[香料定义](../../../raw/current/scripts/spicedfoods.lua#L5-L23)、[回调包装](../../../raw/current/scripts/spicedfoods.lua#L60-L75)、[盐味常量](../../../raw/current/scripts/tuning.lua#L4635-L4639)、[即时计算与例外](../../../raw/current/scripts/components/edible.lua#L121-L142)、[周期治疗](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L1-L8)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 蜂王浆、蜂蜜 | 彩虹糖豆点名蜂王浆，粉末蛋糕点名蜂蜜。原料来源和甜味值在物品页维护 | [[reference/prefabs/honey#用途与消耗|蜂蜜与蜂王浆的用途]] |
| 树枝、玉米与爆米花、两种海鱼物品态 | 粉末蛋糕检查物品名。与炸鱼排及鱼肉玉米卷有同锅竞争 | [[reference/prefabs/basic-gathered-materials|树枝]]、[[reference/prefabs/farm-crops-staple#生熟两态数值|玉米与爆米花]]、[[reference/prefabs/crockpot-fishsticks-and-tacos#配料门槛与基础收益|鱼排、鱼卷与两种海鱼]] |
| `healthregenbuff` | 彩虹糖豆的 `oneatenfn` 实际申请的主模拟效果实体。`debuff` 管挂接、重复施加与移除，`timer` 到期停用 | [独立效果注册](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L33-L65)、[[reference/components/debuffable|debuffable]] |
| `stewer`、`edible`、`perishable` 等 | 锅按自身键求值，成品工厂在主模拟设置基础三维、食用回调并依保质期挂载腐败组件 | [[reference/components/stewer]]、[[reference/components/edible]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航|共用成品组件]]、[成品装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L157) |

## 验证记录

- 源码审阅 2026-11-20，Steam build 26474873。核对两个基础名与八个调味注册、三锅归属、名称条件与候选竞争、保质分支与产量、即时三维与持续回血。
- 未枚举所有料格组合、所有食者修正、满生命或到期时刻的可见治疗量和客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
