---
title: "潮湿黏糊（wetgoop）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "潮湿黏糊是普通、便携和远古档案馆烹饪锅里始终通过测试的 −10 优先级配方。四种调味变体各按香料名以 −10 入候选，便携香料站的原版槽位拒收基础潮湿黏糊。"
aliases: [wetgoop, wetgoop_spice_garlic, wetgoop_spice_sugar, wetgoop_spice_chili, wetgoop_spice_salt, 潮湿黏糊, 锅料理兜底, 炖锅失败产物, 香料站兜底]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/cookpot.lua, prefabs/preparedfoods.lua, prefabs/tallbirdegg.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 潮湿黏糊（wetgoop）

## 快速判断

- 潮湿黏糊在三种原版烹饪锅的配方表内测试恒真，优先级 −10。只要同锅有更高优先级的匹配，就由后者胜出。[食谱](../../../raw/current/scripts/preparedfoods.lua#L352-L363)、[三锅登记](../../../raw/current/scripts/cooking.lua#L189-L198)、[筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- 四种调味版确实注册。便携香料站的正常投料拒绝基础 `wetgoop`。结算表中的调味潮湿黏糊只匹配香料名，优先级同为 −10，带该香料的正规配方以 100 优先。[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[香料站槽位过滤](../../../raw/current/scripts/containers.lua#L425-L432)
- 成品属于 `FOODTYPE.GENERIC`，三维基础值都是 0，基础保质 6 天，沿用[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]及[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|鲜度与保质]]。高脚鸟蛋孵化失败的过冷死亡分支也会掉落基础成品。[食谱](../../../raw/current/scripts/preparedfoods.lua#L352-L363)、[保质常量](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[工厂食性](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[冷掉落与挂接](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L14-L22)、[过冷死亡分支](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L127-L142)

## 注册与构造

| 基础成品 | 调味成品注册 |
|---|---|
| `wetgoop`（潮湿黏糊） | `wetgoop_spice_garlic`、`wetgoop_spice_sugar`、`wetgoop_spice_chili`、`wetgoop_spice_salt` |

基础型来自 `preparedfoods`，按表键赋名。调味生成器遍历四种香料，以 `foodname .. "_" .. spicename` 为注册名。基础型进普通、便携与远古档案馆锅的配方表，调味型进便携香料站的配方表。共用成品工厂以 `Prefab(data.name, ...)` 导出。外观与 `preparedfood`、调味版的 `spicedfood` 在客户端分界前设置，食用、库存等组件在主模拟设置。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[锅与站点登记](../../../raw/current/scripts/cooking.lua#L189-L208)、[加载](../../../raw/current/scripts/prefablist.lua#L960)、[工厂导出](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[调味标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L48-L57)、[共用标签与分端](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L107)、[主模拟装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L157)

简中基础名取 [WETGOOP](../../../raw/current/scripts/languages/chinese_s.po#L354800-L354802)。调味版用 `SPICE_*_FOOD` 模板套用基础名。菜的 `wet_prefix` 是潮湿状态另用的「更潮湿的」词条，在实体满足潮湿前缀条件时用于构造名称。[名称模板](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[成品名称与潮湿字段](../../../raw/current/scripts/prefabs/preparedfoods.lua#L81-L88)、[名称读取](../../../raw/current/scripts/entityscript.lua#L687-L691)、[简中调味模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)、[潮湿词条](../../../raw/current/scripts/languages/chinese_s.po#L449915-L449917)、[词条读取条件](../../../raw/current/scripts/entityscript.lua#L711-L715)

## 锅具候选与产出

基础潮湿黏糊的 `test` 恒真，先和其它通过测试的菜一起进入候选，再按最高优先级筛选，保留同级者供加权选择。`CalculateRecipe` 无候选时直接结束；潮湿黏糊的获得来自已登记条目胜出。原版投料先经过 `IsCookingIngredient`，并拒绝烧毁的锅；`test` 恒真无法放行未登记的物品。[条目](../../../raw/current/scripts/preparedfoods.lua#L352-L363)、[求值](../../../raw/current/scripts/cooking.lua#L238-L288)、[食材名单门槛](../../../raw/current/scripts/cooking.lua#L185-L187)、[三种锅具的过滤](../../../raw/current/scripts/containers.lua#L373-L390)

- 例如四份树枝使潮湿黏糊通过，也使只需不可食值且排除肉、鱼、怪物、蛋、油脂、乳制品及魔法值的 [[reference/prefabs/crockpot-beefalo-feed-and-treat#配方与基础收益|蒸树枝]]（`beefalofeed`）通过。后者优先级 −5，潮湿黏糊被剔除。其他含不可食值的投料例子见 [[reference/prefabs/boneshard#用途与配方|骨头碎片]]。[树枝食材值](../../../raw/current/scripts/cooking.lua#L133-L137)、[物品名与标签累计](../../../raw/current/scripts/cooking.lua#L217-L230)、[两道菜的优先级](../../../raw/current/scripts/preparedfoods.lua#L352-L363)、[牛饲料测试](../../../raw/current/scripts/preparedfoods.lua#L1035-L1050)、[较低优先级剔除](../../../raw/current/scripts/cooking.lua#L249-L262)
- 基础款 `cooktime = 0.25`，正常收获一份，`perishtime = TUNING.PERISH_FAST`，基础保质 6 天。主模拟工厂为基础型和四种调味型挂载 `edible`、`perishable` 等；基础值 0／0／0 分别是生命、饥饿与理智。[基础数据](../../../raw/current/scripts/preparedfoods.lua#L352-L363)、[保质值](../../../raw/current/scripts/tuning.lua#L2053-L2061)、[计时公式](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[收获与鲜度](../../../raw/current/scripts/components/stewer.lua#L282-L305)、[工厂逻辑](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L146)

## 调味表与投料门禁

- 调味生成器对 `wetgoop` 改用 `names[spicename]`，只要求出现对应香料注册名，`priority = -10`。其余来自基础菜的普通调味条目同时查基础菜与香料名，优先级 100。对任一原版可匹配的基础熟食与香料组合，二者都通过时，正常菜的调味条目挤出同味的潮湿黏糊。单就配方求值，只有 `spice_garlic` 而无匹配菜名时仍可选中 `wetgoop_spice_garlic`。[普通与例外测试](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[香料站配方表](../../../raw/current/scripts/cooking.lua#L205-L208)、[筛选与结算](../../../raw/current/scripts/cooking.lua#L238-L288)
- 容器是另一道门。便携香料站的槽 1 收 `preparedfood` 且未调味的菜，槽 2 收 `spice`，显式拒绝 `item.prefab == "wetgoop"`。上述香料名求值反例属于配方层，正常装料走两槽都满的按钮门槛。[槽位过滤](../../../raw/current/scripts/containers.lua#L396-L432)、[按钮门槛](../../../raw/current/scripts/containers.lua#L434-L444)
- 调味变体沿用三维与保质，`cooktime = 0.12`，清除出锅堆叠数量。盐味使即时生命基础值 0 乘 1.25，仍为 0。辣味版单独配置 +40 腹温差、15 秒和 `nochill`，腹温另在满足食用的温度组件与冷却条件时结算。蒜香、甜味与辣味使用各自香料回调，见[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|共用调味机制]]。[基础数据](../../../raw/current/scripts/preparedfoods.lua#L352-L363)、[调味复制与温度](../../../raw/current/scripts/spicedfoods.lua#L25-L58)、[回调](../../../raw/current/scripts/spicedfoods.lua#L5-L23)、[回调接线](../../../raw/current/scripts/spicedfoods.lua#L65-L75)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[盐味常量](../../../raw/current/scripts/tuning.lua#L4635-L4639)、[生命计算](../../../raw/current/scripts/components/edible.lua#L121-L142)、[腹温](../../../raw/current/scripts/components/edible.lua#L188-L208)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 锅具、成品组件 | `stewer` 用本锅 prefab 名取表，成品工厂在主模拟配置食用、库存及腐败 | [[reference/components/stewer]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件]]、[选菜调用](../../../raw/current/scripts/components/stewer.lua#L146-L150)、[成品构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L157) |
| 便携香料站和香料 | 配方表登记四种调味潮湿黏糊，槽位过滤拒绝基础潮湿黏糊 | [[reference/prefabs/portable-spicer#与共用工厂的差异|便携香料站]]、[[reference/prefabs/spices|调味料]]、[槽位过滤](../../../raw/current/scripts/containers.lua#L425-L432) |
| 高脚鸟蛋 | 孵化失败进入 `dead` 时，过冷路径延迟 30 帧掉出 `wetgoop` | [[reference/prefabs/tallbird-egg#孵化与碎裂|高脚鸟蛋过冷分支]]、[冷掉落表](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L14-L22)、[掉落表接线](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L88-L98)、[死亡分支](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L127-L142) |

## 常见陷阱与限制

- 普通锅把处理中成品改成 `wetgoop` 的旧 `OnHaunt` 代码整段被注释，构造里只启用 `hauntable` 与 `HAUNT_TINY` 配置，旧回调的安装也处于注释中。[停用的旧回调](../../../raw/current/scripts/prefabs/cookpot.lua#L212-L240)、[实际作祟接线](../../../raw/current/scripts/prefabs/cookpot.lua#L335-L337)

## 验证记录

- 源码审阅 2026-11-20，Steam build 26474873。核对基础和四种调味注册、名称、三锅候选与香料站例外、保质与基础数值，核对高脚鸟蛋过冷掉落和旧作祟分支。
- 未枚举所有组合、模组插入的配方或所有食者修正，未查客户端实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
