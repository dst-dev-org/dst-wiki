---
title: "蓝带鱼排与辣龙椒沙拉（frogfishbowl、dragonchilisalad）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "蓝带鱼排要生熟蛙腿合计至少两份、至少 1 点鱼值且无不可食值，进食可强制干燥。辣龙椒沙拉点名生熟火龙果与辣椒，排除肉、不可食和蛋值，配置 300 秒腹内升温。两道基础菜只登记在便携烹饪锅。"
aliases: [frogfishbowl, frogfishbowl_spice_garlic, frogfishbowl_spice_sugar, frogfishbowl_spice_chili, frogfishbowl_spice_salt, dragonchilisalad, dragonchilisalad_spice_garlic, dragonchilisalad_spice_sugar, dragonchilisalad_spice_chili, dragonchilisalad_spice_salt, 蓝带鱼排, 辣龙椒沙拉, 蛙腿鱼料, 吃食物保持干燥, 火龙果辣椒入锅, 耐冷却的热食]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/debuffable.lua, components/eater.lua, components/edible.lua, components/moisture.lua, components/moistureimmunity.lua, components/stewer.lua, components/temperature.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/foodbuffs.lua, prefabs/portablecookpot.lua, prefabs/portablespicer.lua, prefabs/preparedfoods.lua, prefabs/warly.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蓝带鱼排与辣龙椒沙拉（frogfishbowl、dragonchilisalad）

## 快速判断

- 蓝带鱼排点名至少两份蛙腿，生熟可混用，还要鱼值至少 1，且无不可食值。辣龙椒沙拉点名火龙果与辣椒，两种原料各自可用生或熟，排除肉、不可食与蛋值。两道菜的优先级都是 30，基础菜均只登记在便携烹饪锅。[两道配方](../../../raw/current/scripts/preparedfoods_warly.lua#L91-L127)、[锅具分表](../../../raw/current/scripts/cooking.lua#L189-L215)
- 蓝带鱼排进食后请求干燥增益，实际是否强制干燥取决于食者。辣龙椒沙拉原味就有 +40 的腹内温度贡献、300 秒时长及 `nochill`。辣味鱼排新增 15 秒正温贡献并保留干燥回调，辣味沙拉沿用原有 300 秒。[干燥回调](../../../raw/current/scripts/preparedfoods_warly.lua#L103-L107)、[附加门禁](../../../raw/current/scripts/prefabs/foodbuffs.lua#L46-L58)、[沙拉温度字段](../../../raw/current/scripts/preparedfoods_warly.lua#L119-L121)、[辣味分支](../../../raw/current/scripts/spicedfoods.lua#L47-L75)、[时长常量](../../../raw/current/scripts/tuning.lua#L4641-L4646)、[白昼基准](../../../raw/current/scripts/tuning.lua#L19-L29)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 蓝带鱼排 `frogfishbowl`、`frogfishbowl_spice_garlic`、`frogfishbowl_spice_sugar`、`frogfishbowl_spice_chili`、`frogfishbowl_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods_warly.lua#L91-L109)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L345760-L345762) |
| 辣龙椒沙拉 `dragonchilisalad`、`dragonchilisalad_spice_garlic`、`dragonchilisalad_spice_sugar`、`dragonchilisalad_spice_chili`、`dragonchilisalad_spice_salt` | [配方](../../../raw/current/scripts/preparedfoods_warly.lua#L111-L127)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344945-L344947) |

沃利配方表以键名填 `data.name`。共用工厂分别把基础数据和调味派生的 `data.name` 交给 `Prefab`。两菜带 `masterfood`，工厂在端分界前设置 `preparedfood`，调味版另标 `spicedfood`，主模拟接入食性、温度和进食回调。显示函数把基础名代入四种香料模板。见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]] 和 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。[基础赋名](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L235)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L83)、[加载表](../../../raw/current/scripts/prefablist.lua#L960)、[注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[标签与显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L48-L88)、[服务端配置](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L124)、[模板调用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[显示名入口](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

基础食谱属于 `portablecookpot`。香料站 `portablespicer` 读的是另一张表，第一槽收未调味料理，第二槽收对应香料；调味测试读取基础菜和香料的精确键。设施的常规打开动作对 `mastercookware` 要求 `masterchef`，沃利自带此标签。收获后的料理按食者的饮食门槛结算，成品的 `masterfood` 标签未参与 `Eater:PrefersToEat` 的判定。[锅具与香料站分表](../../../raw/current/scripts/cooking.lua#L189-L208)、[香料站槽位](../../../raw/current/scripts/containers.lua#L425-L444)、[香料配对](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[锅标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[香料站标签](../../../raw/current/scripts/prefabs/portablespicer.lua#L249-L254)、[打开条件](../../../raw/current/scripts/actions.lua#L1024-L1027)、[翻找入口](../../../raw/current/scripts/actions.lua#L1094-L1102)、[沃利标签](../../../raw/current/scripts/prefabs/warly.lua#L17-L20)、[饮食判定](../../../raw/current/scripts/components/eater.lua#L288-L322)

## 配料门槛与基础收益

三维按生命／饥饿／理智排列，表中天数是满鲜度的基础配置。烹饪秒数为基础锅时、食谱系数、便携锅倍率 0.8 的乘积。出锅鲜度的计算见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]。[三维和保质常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[日长](../../../raw/current/scripts/tuning.lua#L19-L29)、[热量与保质基准](../../../raw/current/scripts/tuning.lua#L41-L47)、[基础锅时](../../../raw/current/scripts/tuning.lua#L2106)、[倍率](../../../raw/current/scripts/tuning.lua#L4629-L4632)、[锅具接线](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L290)、[计时](../../../raw/current/scripts/components/stewer.lua#L142-L172)

| 料理 | 配方测试 | 主食性、基础三维、保质、烹饪系数 |
|---|---|---|
| 蓝带鱼排 | `froglegs` 与 `froglegs_cooked` 合计至少两份，`fish ≥ 1`，`inedible` 须缺省。优先级 30。[配方](../../../raw/current/scripts/preparedfoods_warly.lua#L91-L109) | `MEAT`，20／37.5／−10，8 日，2（约 32 秒） |
| 辣龙椒沙拉 | `dragonfruit` 或 `dragonfruit_cooked`，加 `pepper` 或 `pepper_cooked`，`meat`、`inedible`、`egg` 均须缺省。优先级 30。[配方](../../../raw/current/scripts/preparedfoods_warly.lua#L111-L127) | `VEGGIE`，−3／25／10，15 日，0.75（约 12 秒） |

- 生熟蛙腿各一份、生鱼肉一份、胡萝卜一份，同时通过蓝带鱼排与蛙腿三明治的测试。鱼肉提供 1 点鱼值，胡萝卜提供 1 点蔬菜值；便携锅中 30 级鱼排淘汰 1 级三明治。鱼肉换成单份小鱼块后鱼值只有 0.5，鱼排退出候选。[食材值](../../../raw/current/scripts/cooking.lua#L100-L117)、[三明治](../../../raw/current/scripts/preparedfoods.lua#L18-L27)、[鱼排](../../../raw/current/scripts/preparedfoods_warly.lua#L91-L100)、[最高优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 火龙果、辣椒、番茄、洋葱各一份，会通过沙拉、火龙果派与生鲜萨尔萨酱测试。沙拉在便携锅以 30 淘汰派的 1 与酱的 20；把洋葱换作鸟蛋即淘汰沙拉，派仍可通过测试。三种条件分别读取果蔬名称和配方自己的排除标签。[生熟登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[果蔬值](../../../raw/current/scripts/cooking.lua#L85-L104)、[蛋值](../../../raw/current/scripts/cooking.lua#L128-L130)、[火龙果派](../../../raw/current/scripts/preparedfoods.lua#L128-L142)、[生鲜萨尔萨酱](../../../raw/current/scripts/preparedfoods.lua#L602-L614)、[沙拉](../../../raw/current/scripts/preparedfoods_warly.lua#L111-L127)、[筛选](../../../raw/current/scripts/cooking.lua#L238-L265)

## 干燥与腹内升温

- 鱼排在成功食用后由 `edible:OnEaten` 请求 `buff_moistureimmunity`。食者须启用增益并且未死亡、未变鬼魂。附着回调跳过带 `wet` 标签的常湿实体；其余食者添加免湿来源，有 `moisture` 组件的目标在首个强制干燥来源生效时湿度归零并停止湿度更新。重复进食刷新同键计时至 300 秒。到期或死亡撤掉该来源，最后一个强制干燥来源移除后恢复湿度更新。[进食调用](../../../raw/current/scripts/components/eater.lua#L248-L276)、[食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186)、[增益接入](../../../raw/current/scripts/entityscript.lua#L2148-L2161)、[重复增益](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[附着与撤销](../../../raw/current/scripts/prefabs/foodbuffs.lua#L46-L58)、[计时与死亡](../../../raw/current/scripts/prefabs/foodbuffs.lua#L134-L176)、[增益时长配置](../../../raw/current/scripts/prefabs/foodbuffs.lua#L200-L222)、[免湿来源](../../../raw/current/scripts/components/moistureimmunity.lua#L21-L55)、[强制干燥和恢复](../../../raw/current/scripts/components/moisture.lua#L48-L97)
- 沙拉原味的 +40、300 秒及 `nochill` 由食谱提供。辣味以原时长与 15 秒取较大值，仍为 300 秒，保留 `nochill`。辣味鱼排原先缺少温度字段，派生新增 +40、15 秒及 `nochill`，先执行辣味增益回调，随后请求原有干燥。食物回调之后，有 `temperature` 组件的食者才会写入对应腹内量。每次写入覆盖之前的腹内贡献和到期任务。正温贡献只在当前体温低于 62 时参与自然换热。`nochill` 使这些正温配置不经食物的冷却量衰减。[沙拉配置](../../../raw/current/scripts/preparedfoods_warly.lua#L119-L121)、[辣味回调与派生](../../../raw/current/scripts/spicedfoods.lua#L13-L15)、[派生与回调顺序](../../../raw/current/scripts/spicedfoods.lua#L47-L75)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[写入条件](../../../raw/current/scripts/components/edible.lua#L183-L208)、[食物冷却](../../../raw/current/scripts/components/edible.lua#L238-L257)、[覆盖与清除](../../../raw/current/scripts/components/temperature.lua#L85-L101)、[自然换热](../../../raw/current/scripts/components/temperature.lua#L417-L423)

## 关联机制导航

| 对象 | 本页接入 | 入口 |
|---|---|---|
| 投料与同锅竞争 | 蛙腿的名称和鱼料的标签各有用途。火龙果与辣椒还有通用锅料理 | [[reference/prefabs/froglegs#消费端|蛙腿]]、[[reference/prefabs/fishmeat#获得与消费|鱼肉]]、[[reference/prefabs/crockpot-frog-dishes|蛙腿三明治]]、[[reference/prefabs/crockpot-dragonpie-and-pumpkin-cookie|火龙果派]]、[[reference/prefabs/crockpot-salsa-and-pepper-poppers|生鲜萨尔萨酱与爆炒填馅辣椒]] |
| 锅具与成品 | `stewer` 用锅具名及占用槽的 Prefab 键计算配方；主模拟成品配置 `edible`、`inventoryitem`、`stackable`、`perishable`，保质耗尽后转为变质食物 | [[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/prefabs/portable-spicer|便携香料站]]、[[reference/components/stewer#关键接口|成品时序]]、[取料](../../../raw/current/scripts/components/stewer.lua#L130-L148)、[成品组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L147) |
| 食用效果 | 免湿由鱼排附着的增益登记来源，沙拉的正温由食者温度组件在自然换热时读取 | [[reference/components/moisture#关键接口|湿度组件]]、[[reference/components/temperature#关键接口|温度组件]] |

## 验证记录

- 源码审阅为 2026-11-20、Steam build 26474873。核对两菜的注册、简中名、锅具登记、点名与标签、候选实例、基础数值、干燥消费链和调味温度派生。
- 未运行游戏。未穷举四槽配方、食者特性、异常动作入口、湿度与温度逐帧变化和客户端实显。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
