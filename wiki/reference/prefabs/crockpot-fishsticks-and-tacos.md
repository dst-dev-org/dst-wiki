---
title: "炸鱼排与鱼肉玉米卷（fishsticks、fishtacos）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "炸鱼排查鱼类值、树枝和不可食值上限，鱼肉玉米卷查鱼类值及玉米、爆米花或两种指定海鱼物品键。两款基础优先级都是 10，仍需比较同锅候选。"
aliases: [fishsticks, fishsticks_spice_garlic, fishsticks_spice_sugar, fishsticks_spice_chili, fishsticks_spice_salt, fishtacos, fishtacos_spice_garlic, fishtacos_spice_sugar, fishtacos_spice_chili, fishtacos_spice_salt, 炸鱼排, 鱼肉玉米卷]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [brains/catcoonbrain.lua, components/edible.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/catcoon.lua, prefabs/oceanfishdef.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 炸鱼排与鱼肉玉米卷（fishsticks、fishtacos）

## 快速判断

- 两菜都查炖锅累加的 `tags.fish`，基础优先级均为 10。炸鱼排另查具体树枝 `twigs` 和至多 1 点不可食值，鱼肉玉米卷另查玉米、爆米花、爆米花鱼物品态或玉米鳕鱼物品态。[炸鱼排](../../../raw/current/scripts/preparedfoods.lua#L79-L92)、[鱼肉玉米卷](../../../raw/current/scripts/preparedfoods.lua#L280-L292)、[计名与累计](../../../raw/current/scripts/cooking.lua#L217-L230)
- 两种特殊海鱼物品各贡献 1 点蔬菜值，可满足玉米卷的名称分支，鱼类值须由同锅其他食材提供。炸鱼排的基础生命值为 40、基础保质 10 日，玉米卷为 20、6 日。[爆米花鱼](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L404-L411)、[玉米鳕鱼](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L823-L831)、[食谱数据](../../../raw/current/scripts/preparedfoods.lua#L79-L92)、[食谱数据](../../../raw/current/scripts/preparedfoods.lua#L280-L292)、[数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 炸鱼排 `fishsticks`、`fishsticks_spice_garlic`、`fishsticks_spice_sugar`、`fishsticks_spice_chili`、`fishsticks_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L79-L92)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L345620-L345622) |
| 鱼肉玉米卷 `fishtacos`、`fishtacos_spice_garlic`、`fishtacos_spice_sugar`、`fishtacos_spice_chili`、`fishtacos_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L280-L292)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L345625-L345627) |

两道菜合计 10 个注册。基础表把菜品键写入 `data.name`，调味表按基础键拼接四种后缀，成品工厂以各自的 `data.name` 注册。调味版的基本显示名优先取 `displaynamefn` 的 `SPICE_*_FOOD` 模板结果，例如「蒜香炸鱼排」。基本显示名回退与工厂分表见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]、[[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]。[基础键赋值](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味拼接](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[模板回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L87)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维顺序为生命／饥饿／理智。基础保质按原版游戏日计，烹饪系数乘锅具的时间基值与倍率，出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)、[烹饪时间计算](../../../raw/current/scripts/components/stewer.lua#L167-L168)

| 料理 | `test` 与优先级 | 基础三维／保质／烹饪系数 |
|---|---|---|
| 炸鱼排 | 有 `tags.fish`、`names.twigs`，且 `tags.inedible` 存在并 `<= 1`。优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L79-L92) | 40／37.5／5，10 日，2 |
| 鱼肉玉米卷 | 有 `tags.fish`，并命中 `corn`、`corn_cooked`、`oceanfish_small_5_inv`、`oceanfish_medium_5_inv` 中任一键。优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L280-L292) | 20／37.5／5，6 日，0.5 |

- 原版一份树枝已占 1 点 `inedible`，第二份树枝或另一份带正不可食值的食材会超过上限。标准食材登记里，小鱼块和生鱼肉分别贡献 0.5、1 点鱼类值，熟制和干制的登记复用该值。两道菜均接受有鱼类值的组合。[树枝与羊角](../../../raw/current/scripts/cooking.lua#L133-L137)、[鱼肉登记](../../../raw/current/scripts/cooking.lua#L111-L117)、[熟干登记](../../../raw/current/scripts/cooking.lua#L46-L72)、[鱼类值判定](../../../raw/current/scripts/preparedfoods.lua#L79-L82)、[玉米卷判定](../../../raw/current/scripts/preparedfoods.lua#L280-L283)
- 玉米与爆米花分别保留 `corn` 和 `corn_cooked` 名称。两种第 5 号海鱼使用其各自的 `_inv` 原名通过分支，鱼态食材表只为指定物品键登记，归一表也未把它们改成玉米。爆米花鱼和玉米鳕鱼自身只给蔬菜值，换成普通鱼肉只会补鱼类值，玉米卷仍要满足四个指定名称之一。[玉米登记](../../../raw/current/scripts/cooking.lua#L100-L101)、[玉米卷判定](../../../raw/current/scripts/preparedfoods.lua#L280-L283)、[海鱼入锅登记](../../../raw/current/scripts/cooking.lua#L118-L123)、[归一表](../../../raw/current/scripts/cooking.lua#L177-L186)、[爆米花鱼](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L404-L411)、[玉米鳕鱼](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L823-L831)、[爆米花简中](../../../raw/current/scripts/languages/chinese_s.po#L344445-L344447)
- 同一锅可以同时命中炸鱼排和鱼肉玉米卷。炸鱼排与 [[reference/prefabs/crockpot-skewers-and-poultry#配料门槛与基础收益|肉串]] 同中时，炸鱼排的 10 高于肉串的 5。加蜂蜜且满足树枝和玉米名称分支时，[[reference/prefabs/crockpot-jellybeans-and-powdercake#配料门槛与基础收益|粉末蛋糕]]也可进入优先级 10 的候选。最高优先级仍要看该锅全部命中的食谱，同级按权重抽取。[肉串](../../../raw/current/scripts/preparedfoods.lua#L143-L157)、[粉末蛋糕](../../../raw/current/scripts/preparedfoods.lua#L323-L336)、[候选筛选与抽取](../../../raw/current/scripts/cooking.lua#L238-L286)

## 食性与调味差异

- 两菜均设 `FOODTYPE.MEAT`。炸鱼排额外挂 `catfood`，其调味版浅拷贝该标签；浣猫的地面玩耍搜索和收礼判定读取该标签，具体动作仍取决于各自门禁。[炸鱼排配置](../../../raw/current/scripts/preparedfoods.lua#L79-L92)、[玉米卷配置](../../../raw/current/scripts/preparedfoods.lua#L280-L292)、[调味拷贝](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[挂标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[地面搜索](../../../raw/current/scripts/brains/catcoonbrain.lua#L24-L45)、[收礼判定](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L278)
- 两道原味菜均省略腹内温度字段。辣味派生进入缺省分支，写入升温差 40、时长 15 秒并设 `nochill`。食用回调检查食用者的 `temperature` 组件及温度生效条件，通用调味与鲜度影响沿用共用章。[原味炸鱼排](../../../raw/current/scripts/preparedfoods.lua#L79-L92)、[原味玉米卷](../../../raw/current/scripts/preparedfoods.lua#L280-L292)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[食用温度门禁](../../../raw/current/scripts/components/edible.lua#L183-L208)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 基础菜进入三个炖锅配方表，调味菜由香料站使用各自的基础菜与香料 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|分表与出品]]、[[reference/components/stewer]]；[分表登记](../../../raw/current/scripts/cooking.lua#L189-L208) |
| 鱼肉与海鱼 | `fishmeat*` 提供鱼类值，爆米花鱼和玉米鳕鱼物品态提供玉米卷的名称条件 | [[reference/prefabs/fishmeat]]、[[reference/prefabs/ocean-fish]]；[食材登记](../../../raw/current/scripts/cooking.lua#L111-L123)、[特定名称判定](../../../raw/current/scripts/preparedfoods.lua#L280-L283) |
| 成品组件与浮水 | 基础两菜向工厂传 `small`，调味派生以通用浮水和餐盘配置覆盖；`edible`、腐坏和堆叠由主模拟装配 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|共用成品接线]]；[炸鱼排浮水](../../../raw/current/scripts/preparedfoods.lua#L89-L92)、[玉米卷浮水](../../../raw/current/scripts/preparedfoods.lua#L289-L292)、[调味浮水](../../../raw/current/scripts/spicedfoods.lua#L39-L45)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L107)、[主模拟装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L146) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。覆盖 10 个成品注册与简中显示、开发所需的食材键／值、两菜候选竞争、基础食用配置、调味温度及 `catfood` 入口。
- 未覆盖：全部四槽组合、模组替换配方、末端浣猫动作与角色食用差异、动画贴图与浮水实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
