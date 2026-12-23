---
title: "鳗鱼料理与酸橘汁腌鱼（unagi、ceviche）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "鳗鱼料理按鳗鱼与苔藓或海带的名称配对，酸橘汁腌鱼查至少 2 点鱼类值及冻结项并排除不可食与蛋。酸橘汁腌鱼的辣味仍保留基础腹内降温。"
aliases: [unagi, unagi_spice_garlic, unagi_spice_sugar, unagi_spice_chili, unagi_spice_salt, ceviche, ceviche_spice_garlic, ceviche_spice_sugar, ceviche_spice_chili, ceviche_spice_salt, 鳗鱼料理, 酸橘汁腌鱼]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/stewer.lua, components/temperature.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/oceanfishdef.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 鳗鱼料理与酸橘汁腌鱼（unagi、ceviche）

## 快速判断

- 鳗鱼料理读两组确切食材名，命中一组鳗鱼和一组苔藓或海带键即可成为优先级 20 的候选。酸橘汁腌鱼同为优先级 20，须鱼类值至少 2、存在冻结项，且不可食与蛋值项均缺省。[鳗鱼料理](../../../raw/current/scripts/preparedfoods.lua#L339-L349)、[酸橘汁腌鱼](../../../raw/current/scripts/preparedfoods.lua#L587-L599)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 冰鲷鱼物品态同时提供 1 点鱼类值和 1 点冻结值，可用于酸橘汁腌鱼的冻结门槛。它提供的鱼类值仍须与其他槽位相加过门槛。酸橘汁腌鱼保留腹内降温配置，包括辣味版。[冰鲷鱼登记](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L960-L969)、[食材值集合](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L164-L166)、[酸橘汁腌鱼配置](../../../raw/current/scripts/preparedfoods.lua#L587-L599)、[辣味改温条件](../../../raw/current/scripts/spicedfoods.lua#L47-L58)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 鳗鱼料理 `unagi`、`unagi_spice_garlic`、`unagi_spice_sugar`、`unagi_spice_chili`、`unagi_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L339-L349)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L353950-L353952) |
| 酸橘汁腌鱼 `ceviche`、`ceviche_spice_garlic`、`ceviche_spice_sugar`、`ceviche_spice_chili`、`ceviche_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L587-L599)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L343515-L343517) |

两道菜合计 10 个注册。基础表与调味派生表分别交给同一成品工厂，`data.name` 为实际注册名。调味版显示回调把基础名传入原版 `SPICE_*_FOOD` 模板，例如「辣酸橘汁腌鱼」。分别见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]] 和 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味键](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[模板调用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L87)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维按生命／饥饿／理智排列，两菜均为 `FOODTYPE.MEAT`，基础保质均为 10 个游戏日。烹饪系数由锅具用于计算等待时间，出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[配置数值](../../../raw/current/scripts/preparedfoods.lua#L339-L349)、[配置数值](../../../raw/current/scripts/preparedfoods.lua#L587-L599)、[数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)、[等待时间](../../../raw/current/scripts/components/stewer.lua#L167-L168)

| 料理 | `test` 与优先级 | 基础三维／保质／烹饪系数 |
|---|---|---|
| 鳗鱼料理 | `cutlichen`、`kelp`、`kelp_cooked`、`kelp_dried` 中任一键，与 `eel`、`eel_cooked`、`pondeel` 中任一键同时存在。优先级 20。[食谱](../../../raw/current/scripts/preparedfoods.lua#L339-L349) | 20／37.5／5，10 日，0.5 |
| 酸橘汁腌鱼 | `tags.fish >= 2`，存在 `tags.frozen`，且 `tags.inedible`、`tags.egg` 均缺省。优先级 20。[食谱](../../../raw/current/scripts/preparedfoods.lua#L587-L599) | 20／25／5，10 日，0.5 |

- 鳗鱼料理认生鳗、熟鳗或活鳗鱼。三者通过独立的名称键参与判定，其他食材的鱼类值无法替代这组键。苔藓和海带三态也逐个列名。烹饪食材表负责判断能否入锅与提供数值，此菜再用名称决定候选。[鳗鱼类登记](../../../raw/current/scripts/cooking.lua#L111-L117)、[苔藓登记](../../../raw/current/scripts/cooking.lua#L100-L101)、[海带三态](../../../raw/current/scripts/cooking.lua#L46-L72)、[海带食材值](../../../raw/current/scripts/cooking.lua#L125-L125)、[入锅与累计](../../../raw/current/scripts/cooking.lua#L177-L186)、[食谱](../../../raw/current/scripts/preparedfoods.lua#L339-L349)
- 酸橘汁腌鱼的冻结条件读取累计项。原版冰 `ice` 给 1 点 `frozen`，海鱼登记循环把冰鲷鱼的鱼类、肉和冻结值接入它的 `_inv` 食材键。所以冰鲷鱼可供冻结项，仍须满足总鱼类值与两道排除门。[海鱼物品态登记](../../../raw/current/scripts/cooking.lua#L118-L123)、[冰料](../../../raw/current/scripts/cooking.lua#L137-L137)、[冰鲷鱼取值](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L960-L969)、[取值定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L164-L166)、[冰鲷鱼简中](../../../raw/current/scripts/languages/chinese_s.po#L349245-L349247)、[食谱](../../../raw/current/scripts/preparedfoods.lua#L587-L589)
- 两道菜的条件可能重叠。只要名称两组齐备且鱼类、冻结与排除条件也成立，两菜的 `test` 都会命中。两者优先级相同，仍由锅具的最高优先级集合与抽取规则决定。[两道门槛](../../../raw/current/scripts/preparedfoods.lua#L339-L349)、[鱼类与冻结门槛](../../../raw/current/scripts/preparedfoods.lua#L587-L599)、[筛选与抽取](../../../raw/current/scripts/cooking.lua#L238-L286)

## 腹内降温与辣味

- 酸橘汁腌鱼的基础配置为温度差 −40、10 秒。原版四种调味表没有额外温度乘数，辣味的改温分支只处理缺省温度或正温，故四款调味版均保留这组负温配置。基础负温的 `chill` 从 0 起，食物侧的冷却累加、叠堆与读档恢复都以正温为门槛。[配方温度](../../../raw/current/scripts/preparedfoods.lua#L587-L599)、[负温与时长](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[调味倍率](../../../raw/current/scripts/tuning.lua#L4635-L4639)、[调味派生](../../../raw/current/scripts/spicedfoods.lua#L25-L58)、[冷却初值](../../../raw/current/scripts/components/edible.lua#L32-L38)、[冷却边界](../../../raw/current/scripts/components/edible.lua#L238-L257)
- 正常食用时，食用者具有 `temperature` 组件且 `edible` 的温度条件通过才设置腹内温差。常规体温更新在当前体温大于 12 时才把负温差加至温度变化计算项。腹内效果有定时结束，与食物本身的腐坏链分开。[进食门禁](../../../raw/current/scripts/components/edible.lua#L183-L208)、[温差与任务](../../../raw/current/scripts/components/temperature.lua#L94-L100)、[负温应用](../../../raw/current/scripts/components/temperature.lua#L417-L423)、[阈值](../../../raw/current/scripts/tuning.lua#L2338-L2341)
- 鳗鱼料理的基础条目省略温度，辣味进入缺省分支，设升温差 40、15 秒及 `nochill`。与酸橘汁腌鱼比较时，应先检查基础条目的温度字段。[鳗鱼料理](../../../raw/current/scripts/preparedfoods.lua#L339-L349)、[辣味默认值](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与香料站 | 基础菜登记于三个炖锅，调味变体按基础菜与香料的精确名称另行出品 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|出品分表]]、[[reference/prefabs/portable-spicer]]；[分表登记](../../../raw/current/scripts/cooking.lua#L189-L208)、[派生判定](../../../raw/current/scripts/spicedfoods.lua#L25-L41) |
| 鳗鱼与配菜 | 地表或洞穴食材按表中确切键入锅，原料页负责来源及形态转换 | [[reference/prefabs/pond-fish]]、[[reference/prefabs/freshwater-fish]]、[[reference/prefabs/lichen-foliage]]、[[reference/prefabs/kelp]]；[实际判定](../../../raw/current/scripts/preparedfoods.lua#L339-L341) |
| 冻结项与成品温度 | 冰及冰鲷鱼物品态提供冻结项，成品腹内温度效果经食用者组件结算 | [[reference/prefabs/ice]]、[[reference/prefabs/ocean-fish]]、[[reference/components/temperature]]、[[reference/prefabs/crockpot-gazpacho-and-potato-souffle#配料门槛与基础收益|芦笋冷汤的冰鲷鱼投料例]]；[冰料登记](../../../raw/current/scripts/cooking.lua#L137-L137)、[冰鲷鱼登记](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L960-L969)、[食用温度链](../../../raw/current/scripts/components/edible.lua#L183-L208) |
| 成品组件与浮水 | 两道原味均传 `med` 浮水，鳗鱼料理缩放 0.67，酸橘汁腌鱼偏移 0.05、缩放向量为 0.65／0.6／0.65，调味版另用共同参数 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件与浮水接线]]；[鳗鱼配置](../../../raw/current/scripts/preparedfoods.lua#L347-L349)、[腌鱼配置](../../../raw/current/scripts/preparedfoods.lua#L596-L599)、[调味浮水](../../../raw/current/scripts/spicedfoods.lua#L39-L45)、[工厂应用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。覆盖 10 个成品注册与简中显示、名称与食材值的门槛、基础收益和调味温度、食物负温到腹内温度变化的应用条件。
- 未覆盖：整表四槽配方组合、游戏内逐帧实际温度与贴图、角色或模组新增温度门禁。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
