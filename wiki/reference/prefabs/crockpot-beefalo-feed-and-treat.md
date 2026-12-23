---
title: "蒸树枝与皮弗娄牛零食（beefalofeed、beefalotreat）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "蒸树枝要求有不可食标签，皮弗娄牛零食还需要种子值和生或干必忘我。两道菜均排除怪兽、肉、鱼、蛋、脂肪、乳制品和魔法标签。喂牛时蒸树枝偏补饥，零食偏回血，服从度分支看进食后的饱食度。"
aliases: [beefalofeed, beefalofeed_spice_garlic, beefalofeed_spice_sugar, beefalofeed_spice_chili, beefalofeed_spice_salt, beefalotreat, beefalotreat_spice_garlic, beefalotreat_spice_sugar, beefalotreat_spice_chili, beefalotreat_spice_salt, 蒸树枝, 皮弗娄牛零食, 牛饲料, 喂牛恢复, 牛吃到全饱]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/debuffable.lua, components/domesticatable.lua, components/eater.lua, components/edible.lua, components/hunger.lua, components/stewer.lua, components/trader.lua, constants.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/beefalo.lua, prefabs/cookiecutter.lua, prefabs/foodbuffs.lua, prefabs/player_common.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, preparednonfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蒸树枝与皮弗娄牛零食（beefalofeed、beefalotreat）

## 快速判断

- 两道基础菜都登记在普通烹饪锅、便携烹饪锅和档案馆烹饪锅。皮弗娄牛零食把种子值、必忘我名称判定叠加在蒸树枝的候选条件上，优先级 −4 高于蒸树枝的 −5。[基础配方](../../../raw/current/scripts/preparedfoods.lua#L1035-L1069)、[分锅登记](../../../raw/current/scripts/cooking.lua#L189-L198)、[保留最高优先级](../../../raw/current/scripts/cooking.lua#L238-L262)
- 喂 [[reference/prefabs/beefalo|皮弗娄牛]] 时，蒸树枝主要补饥，皮弗娄牛零食主要回血。皮弗娄牛从食物读取生命与饥饿收益，给予生命四倍吸收，饥饿一倍吸收。喂后刚好达到全饱也走过饱分支。[基础数值](../../../raw/current/scripts/preparedfoods.lua#L1041-L1064)、[食性及吸收配置](../../../raw/current/scripts/prefabs/beefalo.lua#L1151-L1154)、[结算顺序](../../../raw/current/scripts/components/eater.lua#L248-L275)、[全饱分支](../../../raw/current/scripts/prefabs/beefalo.lua#L746-L759)
- 两道成品都是 `ROUGHAGE`，蒸树枝另带 `WOOD` 食性。默认玩家的杂食组不含这两种食性，调味也保留基础食性。[成品定义](../../../raw/current/scripts/preparedfoods.lua#L1035-L1069)、[默认饮食](../../../raw/current/scripts/components/eater.lua#L18-L25)、[杂食组](../../../raw/current/scripts/constants.lua#L2048-L2062)、[调味数据复制](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
|---|---|---|
| `beefalofeed` | `beefalofeed_spice_garlic`、`beefalofeed_spice_sugar`、`beefalofeed_spice_chili`、`beefalofeed_spice_salt` | [蒸树枝](../../../raw/current/scripts/languages/chinese_s.po#L342005-L342007) |
| `beefalotreat` | `beefalotreat_spice_garlic`、`beefalotreat_spice_sugar`、`beefalotreat_spice_chili`、`beefalotreat_spice_salt` | [皮弗娄牛零食](../../../raw/current/scripts/languages/chinese_s.po#L342015-L342017) |

基础表以键写入 `data.name`，调味表为每道菜浅复制四份并拼接名称。`prefabs/preparedfoods.lua` 逐项调用同一工厂，以 `Prefab(data.name, ...)` 注册。两种基础成品均用 `cook_pot_food11`，调味形态以餐盘和调味符号呈现，主体符号沿用基础成品。调味基本显示名套用简中模板，例如 `beefalotreat_spice_garlic` 显示「蒜香皮弗娄牛零食」。构造和主模拟边界见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]。[基础赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[配方派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生表来源](../../../raw/current/scripts/spicedfoods.lua#L80-L83)、[注册返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[外观与显示名](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L88)、[基本名入口](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

两道菜均要求累计后存在 `tags.inedible`，均排除 `monster`、`meat`、`fish`、`egg`、`fat`、`dairy`、`magic`。[[reference/prefabs/butter|黄油]] 同时引入 `fat` 与 `dairy`，带电的羊奶单独引入 `dairy` 也会让两道测试失败。每格原料的名称计数与标签累计分开，`inedible` 可由树枝或骨头碎片提供。桦栗果与烤桦栗果都提供 `seed=1`，普通的 `seeds` 在本版食材表中只有注释行。必忘我与干必忘我分别以 `forgetmelots`、`forgetmelots_dried` 命中零食的名称条件。[两道 `test`](../../../raw/current/scripts/preparedfoods.lua#L1035-L1069)、[原料值](../../../raw/current/scripts/cooking.lua#L133-L151)、[必忘我登记](../../../raw/current/scripts/cooking.lua#L159-L171)、[锅具投料门禁](../../../raw/current/scripts/containers.lua#L348-L375)、[名称与标签累计](../../../raw/current/scripts/cooking.lua#L217-L231)

| 成品 | 在共同条件上附加的门槛 | 优先级 | 食物类型 | 基础生命／饥饿／理智 | 基础保质 | `cooktime` |
|---|---|---:|---|---|---|---:|
| 蒸树枝 | 无 | −5 | `ROUGHAGE`，另有 `WOOD` | +15／+100／0 | 20 游戏日 | 0.5 |
| 皮弗娄牛零食 | 存在 `tags.seed`，且有必忘我或干必忘我 | −4 | `ROUGHAGE` | +75／+25／0 | 20 游戏日 | 2 |

食用者的吸收配置、鲜度及剩余容量影响实得数值。两菜均配置 `PERISH_PRESERVED`，20 游戏日是成品保质上限，出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。`cooktime` 是乘在 `BASE_COOK_TIME` 和锅具倍率上的系数。[菜品表](../../../raw/current/scripts/preparedfoods.lua#L1035-L1069)、[基础吸收](../../../raw/current/scripts/components/eater.lua#L198-L256)、[基础生命值](../../../raw/current/scripts/tuning.lua#L2031-L2040)、[保质与热量](../../../raw/current/scripts/tuning.lua#L2053-L2075)、[食物腐败构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L139-L147)、[锅具计时](../../../raw/current/scripts/components/stewer.lua#L150-L172)

- 三根树枝加一颗桦栗果是蒸树枝的食谱卡投料，标签为 `inedible=3`、`seed=1`。两根树枝、一颗桦栗果和一份必忘我或干必忘我同时通过两道菜的测试，零食以 −4 压过蒸树枝的 −5。基础 `wetgoop` 无条件参与，优先级 −10，低于这两道。其他高优先级配方仍可竞争，例如两根树枝加一份玉米和一份蜂蜜也满足蒸树枝，但粉末蛋糕优先级为 10。[原料登记](../../../raw/current/scripts/cooking.lua#L133-L171)、[配方与食谱卡](../../../raw/current/scripts/preparedfoods.lua#L1035-L1069)、[粉末蛋糕与兜底](../../../raw/current/scripts/preparedfoods.lua#L323-L362)、[粉末蛋糕简中名](../../../raw/current/scripts/languages/chinese_s.po#L350060-L350062)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L262)
- [[reference/prefabs/crockpot-banana-juice-and-sweet-tea#配方与基础收益|舒缓茶]]也读必忘我和干必忘我的名称键。茶查甜味与冰冻标签，并排除 `inedible`。零食要求存在 `inedible`，这两道的食材重叠发生在名称条件。[舒缓茶条件](../../../raw/current/scripts/preparedfoods.lua#L880-L892)、[零食条件](../../../raw/current/scripts/preparedfoods.lua#L1053-L1064)

## 喂食与驯化

- 成品工厂把主、副食性写进 `edible`，生成对应 `edible_*` 标签。皮弗娄牛的可食及偏好列表都包含 `ROUGHAGE`；玩家默认 `OMNI` 在 `CanEat` 和 `PrefersToEat` 中均不会匹配这两道成品。饼干切割机的 `WOOD` 食性测试能匹配蒸树枝，皮弗娄牛零食只有 `ROUGHAGE`。[成品食性装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[食性标签](../../../raw/current/scripts/components/edible.lua#L9-L17)、[默认食谱](../../../raw/current/scripts/components/eater.lua#L18-L25)、[食用测试](../../../raw/current/scripts/components/eater.lua#L288-L322)、[玩家装配](../../../raw/current/scripts/prefabs/player_common.lua#L2795-L2798)、[杂食组](../../../raw/current/scripts/constants.lua#L2048-L2062)、[皮弗娄牛食谱](../../../raw/current/scripts/prefabs/beefalo.lua#L1151-L1154)、[饼干切割机名字](../../../raw/current/scripts/languages/chinese_s.po#L344400-L344402)、[饼干切割机食谱](../../../raw/current/scripts/prefabs/cookiecutter.lua#L194-L198)
- 玩家喂牛走 `ACTIONS.FEED` 的 `trader` 路线，每次尝试交一份。存活时仍受交易组件的睡眠、忙碌等门禁和牛自身的可食判定、无战斗目标条件约束。接收回调才调用 `Eater:Eat(item, giver)`。[动作](../../../raw/current/scripts/actions.lua#L3769-L3789)、[交易门禁](../../../raw/current/scripts/components/trader.lua#L104-L126)、[拆出并交付一份](../../../raw/current/scripts/components/trader.lua#L129-L155)、[牛的接收与食用](../../../raw/current/scripts/prefabs/beefalo.lua#L493-L513)、[回调挂载](../../../raw/current/scripts/prefabs/beefalo.lua#L1203-L1207)
- 新鲜且未调味时，蒸树枝向牛提交 +60 生命与 +100 饥饿，零食提交 +300 生命与 +25 饥饿，均为对应组件容量裁剪前。`Eater:Eat` 先写饥饿，随后牛的 `OnEat` 用 `GetPercent() >= 1` 判定。喂后未满走服从增量 +0.10 并尝试完成已经达到门槛的驯化；喂后已满走服从 −0.30、驯化 −0.01、肥胖倾向 +0.02，服从、驯化实值受组件上下限约束。驯化周期任务运行时，饥饿未暂停且尚有饱食度，或牛正在被骑乘，都会触发周期性的驯化增量。[食物数值](../../../raw/current/scripts/preparedfoods.lua#L1041-L1064)、[吸收倍率](../../../raw/current/scripts/prefabs/beefalo.lua#L1151-L1154)、[吸收及回调顺序](../../../raw/current/scripts/components/eater.lua#L198-L275)、[饥饿钳位](../../../raw/current/scripts/components/hunger.lua#L94-L114)、[喂后分支](../../../raw/current/scripts/prefabs/beefalo.lua#L746-L759)、[增减常量](../../../raw/current/scripts/tuning.lua#L925-L943)、[服从与驯化约束](../../../raw/current/scripts/components/domesticatable.lua#L101-L134)、[驯化门槛与完成](../../../raw/current/scripts/components/domesticatable.lua#L71-L91)、[尝试完成](../../../raw/current/scripts/components/domesticatable.lua#L180-L184)、[周期触发](../../../raw/current/scripts/prefabs/beefalo.lua#L724-L728)、[周期更新](../../../raw/current/scripts/components/domesticatable.lua#L136-L156)

## 调味后的食用差异

便携香料站接收第一格的未调味料理和第二格的香料。候选查基础成品键与香料键，四种变体的优先级均为 100。调味继承食性、基础保质和三维。盐味在新鲜路径的 `GetHealth` 把生命系数从 1 提到 1.25，再走牛的四倍吸收；容量裁剪前，盐味蒸树枝的生命增量为 +75，盐味零食为 +375。饥饿取值没有盐味倍率，牛仍按进食后饱食度选择同一服从分支。[入站门禁](../../../raw/current/scripts/containers.lua#L425-L432)、[香料站登记](../../../raw/current/scripts/cooking.lua#L205-L208)、[派生](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[盐味配置](../../../raw/current/scripts/tuning.lua#L4634-L4639)、[饥饿及生命取值](../../../raw/current/scripts/components/edible.lua#L96-L142)、[牛的吸收](../../../raw/current/scripts/prefabs/beefalo.lua#L1151-L1154)、[牛的进食分支](../../../raw/current/scripts/prefabs/beefalo.lua#L746-L759)

蒜香、甜、辣三种在牛的进食回调之后，对实际食用者请求相应的 Debuff。接收端启用且存活时，蒜香修改食用者 `health` 的减伤倍率，辣味修改食用者 `combat` 的伤害倍率，甜味给食用者安装或复用 `workmultiplier`，只改砍伐、开采和锤击的倍率。辣味还写入共用腹温配置，实际加温要求食用者有 `temperature`。共用调味细节与鲜度条件见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[回调定义](../../../raw/current/scripts/spicedfoods.lua#L5-L22)、[辣味与回调的派生](../../../raw/current/scripts/spicedfoods.lua#L47-L74)、[调用顺序](../../../raw/current/scripts/components/eater.lua#L270-L276)、[食物回调与腹温门禁](../../../raw/current/scripts/components/edible.lua#L183-L208)、[接收门禁](../../../raw/current/scripts/entityscript.lua#L2134-L2162)、[附着到食用者](../../../raw/current/scripts/components/debuffable.lua#L72-L108)、[倍率组件](../../../raw/current/scripts/prefabs/foodbuffs.lua#L5-L43)、[牛的组件](../../../raw/current/scripts/prefabs/beefalo.lua#L1156-L1167)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 皮弗娄牛、`eater`、`domesticatable` | 主模拟食性、吸收和喂食后的服从与驯化；产物负责提供食物数据 | [[reference/prefabs/beefalo#驯化骑乘牛铃与鞍入口|皮弗娄牛驯化入口]]、[[reference/components/eater]]、[[reference/components/domesticatable]]；[装配](../../../raw/current/scripts/prefabs/beefalo.lua#L1151-L1154)、[消费](../../../raw/current/scripts/prefabs/beefalo.lua#L746-L759) |
| 树枝、骨头碎片、桦栗果、必忘我 | 原料分别承担不可食值、种子值和名字门槛 | [[reference/prefabs/basic-gathered-materials|树枝]]、[[reference/prefabs/boneshard#用途与配方|骨头碎片]]、[[reference/prefabs/acorn|桦栗果]]、[[reference/prefabs/weeds|必忘我]]、[[reference/prefabs/dried-plants|干必忘我]]；[原料登记](../../../raw/current/scripts/cooking.lua#L133-L171) |
| 便携香料站、`stewer` | 香料站将两种基础成品加工为调味产物 | [[reference/prefabs/portable-spicer|便携香料站]]、[[reference/components/stewer]]；[容器门禁](../../../raw/current/scripts/containers.lua#L425-L432)、[选择配方](../../../raw/current/scripts/components/stewer.lua#L142-L148) |
| 工厂组件与资源 | `floater` 在端分界前装配；`edible`、`inspectable`、`inventoryitem`、`stackable`、`perishable`、`burnable`、`propagator`、`hauntable`、`bait`、`tradable` 沿用共用工厂。两种基础品和调味品的堆叠上限均为 40，腐坏产物是 `spoiled_food`。 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|共用组件和资源]]；[浮水](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94)、[主模拟构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L157)、[堆叠常量](../../../raw/current/scripts/tuning.lua#L81-L85) |

## 验证记录

- 源码审阅（2026-11-20，Steam build 26474873）覆盖基础和调味注册、简中基本显示名、原料标签与三锅配方、指定四格投料的候选竞争、牛的喂食和效用结算、食性及调味进食回调。
- 未穷举四格配料与全部食用者，未量测作业倍率在具体生物行为中的效果、未检查游戏内显示。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
