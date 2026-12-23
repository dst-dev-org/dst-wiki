---
title: "芦笋汤与蔬菜鸡尾酒（asparagussoup、vegstinger）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "两菜都要求蔬菜值大于 2。芦笋汤要求生或熟芦笋；蔬菜鸡尾酒可用生熟芦笋或番茄，另查冻结值并排除蛋，调味版也适用薇诺娜的饥饿倍率。"
aliases: [asparagussoup, asparagussoup_spice_garlic, asparagussoup_spice_sugar, asparagussoup_spice_chili, asparagussoup_spice_salt, vegstinger, vegstinger_spice_garlic, vegstinger_spice_sugar, vegstinger_spice_chili, vegstinger_spice_salt, 芦笋汤, 蔬菜鸡尾酒]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/edible.lua, components/eater.lua, components/foodaffinity.lua, components/hunger.lua, components/stewer.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefabs/player_common.lua, prefabs/preparedfoods.lua, prefabs/winona.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 芦笋汤与蔬菜鸡尾酒（asparagussoup、vegstinger）

## 快速判断

- 两款蔬菜料理均要求蔬菜值严格大于 2，且没有肉值或不可食值。芦笋汤要有芦笋；蔬菜鸡尾酒可用芦笋或番茄，另需冻结值且排除蛋。两菜同中时，蔬菜鸡尾酒的优先级 15 高于芦笋汤的 10。[芦笋汤](../../../raw/current/scripts/preparedfoods.lua#L507-L519)、[蔬菜鸡尾酒](../../../raw/current/scripts/preparedfoods.lua#L522-L535)、[候选排序](../../../raw/current/scripts/cooking.lua#L238-L262)
- 蔬菜鸡尾酒及其四款调味版均保留 `fooddrink`，薇诺娜吃这五种成品时均可匹配 `vegstinger` 的饥饿倍率 1.6。[饮品标签](../../../raw/current/scripts/preparedfoods.lua#L522-L534)、[派生表](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[角色登记](../../../raw/current/scripts/prefabs/winona.lua#L189-L196)、[偏好匹配](../../../raw/current/scripts/components/foodaffinity.lua#L56-L79)、[倍率](../../../raw/current/scripts/tuning.lua#L2077-L2080)

## 注册与构造

| 基础菜与注册族 | 基础数据与简中名 |
|---|---|
| 芦笋汤 `asparagussoup`、`asparagussoup_spice_garlic`、`asparagussoup_spice_sugar`、`asparagussoup_spice_chili`、`asparagussoup_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L507-L519)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L341630-L341632) |
| 蔬菜鸡尾酒 `vegstinger`、`vegstinger_spice_garlic`、`vegstinger_spice_sugar`、`vegstinger_spice_chili`、`vegstinger_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L522-L535)、[原版简中](../../../raw/current/scripts/languages/chinese_s.po#L354135-L354137) |

两道菜合计 10 个注册。基础表与调味派生表把各自的 `data.name` 交给同一成品工厂。调味版的基本显示名由 `displaynamefn` 优先将基础简中名传入 `SPICE_*_FOOD` 模板，例如「甜蔬菜鸡尾酒」。详见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味键](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[回调安装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L87)、[取名次序](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

三维依次为生命／饥饿／理智，两菜均为 `FOODTYPE.VEGGIE`。原版基础保质期均为 15 个游戏日，烹饪系数均为 0.5。实际等待还乘锅具的时间基值与倍率，出锅鲜度见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[芦笋汤数据](../../../raw/current/scripts/preparedfoods.lua#L510-L518)、[蔬菜鸡尾酒数据](../../../raw/current/scripts/preparedfoods.lua#L525-L533)、[数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)、[等待时间](../../../raw/current/scripts/components/stewer.lua#L167-L168)

| 料理 | `test` 与优先级 | 基础三维 |
|---|---|---|
| 芦笋汤 | 有 `asparagus` 或 `asparagus_cooked`，`tags.veggie > 2`，且 `tags.meat`、`tags.inedible` 均缺省。优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L507-L519) | 20／18.75／5 |
| 蔬菜鸡尾酒 | 有 `asparagus`、`asparagus_cooked`、`tomato`、`tomato_cooked` 中任一键，`tags.veggie > 2`，有 `tags.frozen`，且 `tags.meat`、`tags.inedible`、`tags.egg` 均缺省。优先级 15。[食谱](../../../raw/current/scripts/preparedfoods.lua#L522-L535) | 3／25／33 |

- 芦笋和番茄的生熟态各提供 1 点 `veggie`，蘑菇的生熟态各提供 0.5 点。两道菜都先查指定食材键，再比较全锅的蔬菜总值，恰好 2 点不够。冰 `ice` 提供 1 点 `frozen`。蛋会使蔬菜鸡尾酒的 `test` 失败，芦笋汤的 `test` 没有排蛋项。[食材登记](../../../raw/current/scripts/cooking.lua#L100-L104)、[熟制登记](../../../raw/current/scripts/cooking.lua#L46-L65)、[蛋值](../../../raw/current/scripts/cooking.lua#L128-L130)、[冰值](../../../raw/current/scripts/cooking.lua#L137-L137)、[计名与累计](../../../raw/current/scripts/cooking.lua#L217-L230)、[两道菜条件](../../../raw/current/scripts/preparedfoods.lua#L507-L525)
- 芦笋、番茄、土豆、冰同煮时，两道菜的 `test` 都命中，蔬菜鸡尾酒的优先级 15 会挤掉芦笋汤的 10。把土豆换成洋葱后，同锅还会命中优先级 20 的 [[reference/prefabs/crockpot-salsa-and-pepper-poppers#配料门槛与基础收益|生鲜萨尔萨酱]]，比这两款更优先。判定最终出品时需比较该锅的全部候选，同级按权重抽取。[蔬菜值](../../../raw/current/scripts/cooking.lua#L100-L101)、[冰值](../../../raw/current/scripts/cooking.lua#L137-L137)、[芦笋汤与蔬菜鸡尾酒](../../../raw/current/scripts/preparedfoods.lua#L507-L525)、[生鲜萨尔萨酱](../../../raw/current/scripts/preparedfoods.lua#L602-L605)、[筛选和抽取](../../../raw/current/scripts/cooking.lua#L238-L284)

## 饮品标签与薇诺娜偏好

- 工厂把蔬菜鸡尾酒的 `fooddrink` 标签挂在 `SetPristine` 之前，调味派生沿用此配置。普通 `EAT` 动作文本读取 `fooddrink` 并选择 `DRINK` 变体，腐坏处理的 `PROCESS` 分支优先。原版蔬菜鸡尾酒与芦笋汤均省略腹内温度字段；辣味衍生为升温差 40、15 秒并带 `nochill`。[料理配置](../../../raw/current/scripts/preparedfoods.lua#L507-L535)、[派生继承](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[标签挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[端分界](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L108)、[动作文本](../../../raw/current/scripts/actions.lua#L787-L797)、[基础温度缺省](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)
- 薇诺娜的角色初始化在 `foodaffinity` 登记 `vegstinger`。`GetFoodBasePrefab` 从实际调味表回查 `basename`，因此四款调味版仍匹配这条偏好。新鲜食物、无额外修正时，`edible:GetHunger` 的基础 25 乘 1.6 为 40，结算仍会受腐坏、食用者倍率和饥饿上限影响。[组件添加](../../../raw/current/scripts/prefabs/player_common.lua#L2795-L2798)、[角色登记](../../../raw/current/scripts/prefabs/winona.lua#L189-L196)、[角色倍率](../../../raw/current/scripts/tuning.lua#L2077-L2080)、[基础名回查及匹配](../../../raw/current/scripts/components/foodaffinity.lua#L56-L79)、[饥饿计算](../../../raw/current/scripts/components/edible.lua#L96-L118)、[倍率与结算](../../../raw/current/scripts/components/eater.lua#L223-L224)、[提交饥饿变化](../../../raw/current/scripts/components/eater.lua#L244-L253)、[饥饿上限](../../../raw/current/scripts/components/hunger.lua#L104-L107)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 基础菜进入三种炖锅的配方表，调味菜由香料站使用同名基础菜与香料出品 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|分表出品]]、[[reference/components/stewer]]；[分表注册](../../../raw/current/scripts/cooking.lua#L189-L208)、[调味判定](../../../raw/current/scripts/spicedfoods.lua#L25-L41) |
| 芦笋、番茄和冰 | 两种作物提供指定生熟键和蔬菜值，冰提供冻结值 | [[reference/prefabs/farm-crops-spice]]、[[reference/prefabs/farm-crops-fruit]]、[[reference/prefabs/ice]]、[[reference/prefabs/crockpot-gazpacho-and-potato-souffle#配料门槛与基础收益|便携锅的芦笋冷汤]]；[蔬菜登记](../../../raw/current/scripts/cooking.lua#L100-L101)、[冰登记](../../../raw/current/scripts/cooking.lua#L137-L137) |
| 食物偏好与成品接线 | `foodaffinity` 在食用者侧，`edible` 在主模拟成品侧；两道原味均向浮水 helper 传省略的尺寸，调味版覆盖为通用参数 | [[reference/components/foodaffinity#结算与生命周期]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航|共用成品接线]]；[偏好消费](../../../raw/current/scripts/components/edible.lua#L111-L118)、[芦笋汤浮水](../../../raw/current/scripts/preparedfoods.lua#L517-L519)、[鸡尾酒浮水](../../../raw/current/scripts/preparedfoods.lua#L532-L534)、[调味覆盖](../../../raw/current/scripts/spicedfoods.lua#L39-L45)、[工厂应用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。覆盖 10 个成品注册与简中名称、原料键和值、候选优先级、食用和保质配置、饮品文本与薇诺娜偏好的消费链。
- 未覆盖：全部四槽组合、其他角色或模组的进食门禁、游戏内界面与动画外观。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
