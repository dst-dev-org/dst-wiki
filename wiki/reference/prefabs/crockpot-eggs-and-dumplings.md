---
title: "波兰水饺与培根煎蛋（perogies、baconeggs）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "按蛋、肉、菜的标签值辨认波兰水饺和培根煎蛋的候选条件，查基础回复、保质、调味变体与威尔逊的煎蛋偏好。"
aliases: [perogies, perogies_spice_garlic, perogies_spice_sugar, perogies_spice_chili, perogies_spice_salt, baconeggs, baconeggs_spice_garlic, baconeggs_spice_sugar, baconeggs_spice_chili, baconeggs_spice_salt, 波兰水饺, 培根煎蛋, 威尔逊煎蛋偏好]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/eater.lua, components/foodaffinity.lua, cooking.lua, languages/chinese_s.po, prefablist.lua, prefabs/preparedfoods.lua, prefabs/wilson.lua, preparedfoods.lua, recipes.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 波兰水饺与培根煎蛋（perogies、baconeggs）

## 快速判断

- 波兰水饺和培根煎蛋都是 `MEAT` 库存食物。水饺候选需要有蛋、有肉、菜值至少 0.5 且没有不可食值，优先级 5；煎蛋要求蛋值和肉值各大于 1 且无菜标签，优先级 10。[煎蛋定义](../../../raw/current/scripts/preparedfoods.lua#L172-L184)、[水饺定义](../../../raw/current/scripts/preparedfoods.lua#L211-L223)
- 水饺基础回血 40，煎蛋基础饥饿收益 75。两者的保质配置均为 20 个游戏日。调味保留本菜的基础三维与最大保质时间，实际回复仍由鲜度、调味及食用者的结算链修正。[数据](../../../raw/current/scripts/preparedfoods.lua#L172-L184)、[数据](../../../raw/current/scripts/preparedfoods.lua#L211-L223)、[常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[覆盖字段](../../../raw/current/scripts/spicedfoods.lua#L25-L75)、[食用结算](../../../raw/current/scripts/components/eater.lua#L203-L246)
- 改原版锅内判定时从 `preparedfoods` 的两条数据开始，按 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂与候选决策]] 核对锅具表和竞争配方。调味、浮水、三维消费等共用接线复用该页。[食谱分表](../../../raw/current/scripts/cooking.lua#L189-L208)

## 注册与构造

| 基础名与实际注册族 | 数据与名称证据 |
|---|---|
| 波兰水饺 `perogies`、`perogies_spice_garlic`、`perogies_spice_sugar`、`perogies_spice_chili`、`perogies_spice_salt` | [基础配方](../../../raw/current/scripts/preparedfoods.lua#L211-L223)、[`STRINGS.NAMES.PEROGIES`](../../../raw/current/scripts/languages/chinese_s.po#L349605-L349607) |
| 培根煎蛋 `baconeggs`、`baconeggs_spice_garlic`、`baconeggs_spice_sugar`、`baconeggs_spice_chili`、`baconeggs_spice_salt` | [基础配方](../../../raw/current/scripts/preparedfoods.lua#L172-L184)、[`STRINGS.NAMES.BACONEGGS`](../../../raw/current/scripts/languages/chinese_s.po#L341715-L341717) |

本页归属 10 个注册。基础表键写入 `name`，调味变体再拼接小写调味键，均经 `MakePreparedFood` 返回。调味展示名用四个 `SPICE_*_FOOD` 模板填入对应基础名，名称格式和食用效果详见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础表收尾](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[变体生成](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[名称路径](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 候选条件与食用收益

三维顺序为血量／饥饿／理智。满鲜度保质配置用 `PERISH_PRESERVED`（20 个 480 秒游戏日），取出时的剩余保质取决于 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|食材鲜度和锅内等候]]。[三维与保质](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[日长](../../../raw/current/scripts/tuning.lua#L19-L23)、[保质比例](../../../raw/current/scripts/tuning.lua#L41-L47)

| 料理 | 原版 `test` 与优先级 | 基础三维／烹饪时间系数 |
|---|---|---|
| 波兰水饺 | 存在 `tags.egg` 和 `tags.meat`，`tags.veggie >= 0.5`，没有 `tags.inedible`；优先级 5。[定义](../../../raw/current/scripts/preparedfoods.lua#L211-L223) | 40／37.5／5；1 |
| 培根煎蛋 | `tags.egg > 1`、`tags.meat > 1`，没有 `tags.veggie`；优先级 10。[定义](../../../raw/current/scripts/preparedfoods.lua#L172-L184) | 20／75／5；2 |

海带的菜值 0.5 正好达到水饺门槛，仍须有肉有蛋，且进入全配方比较。煎蛋的两个「大于 1」是标签值门槛，高脚鸟蛋的蛋值为 4，因此一枚即可满足蛋值。其余食材照常核对肉、菜和竞争食谱。[食材标签](../../../raw/current/scripts/cooking.lua#L125-L134)、[候选决策](../../../raw/current/scripts/cooking.lua#L217-L265)

威尔逊给 `baconeggs` 登记饥饿偏好 1.2。`foodaffinity` 同时查变体精确名和调味前的基础键，在多个匹配中取最大值，因此原版四个调味煎蛋也能匹配这条基础键偏好。新鲜、未受其他倍率与饱腹上限约束时，基础 75 乘 1.2 得 90，等价于比无此偏好多 15 点饥饿恢复。[威尔逊登记](../../../raw/current/scripts/prefabs/wilson.lua#L150-L150)、[倍率](../../../raw/current/scripts/tuning.lua#L2082)、[基础键及匹配](../../../raw/current/scripts/components/foodaffinity.lua#L56-L98)、[饥饿消费者](../../../raw/current/scripts/components/edible.lua#L96-L119)、[应用结算](../../../raw/current/scripts/components/eater.lua#L223-L252)

辣味两道用基础温度缺省分支，填腹内温度输入 40、15 秒；食用者仍须符合温度分支门禁。仍处于新鲜阶段且没有其他结算倍率时，盐味水饺和煎蛋的健康量分别按 40 × 1.25 和 20 × 1.25 算得 50、25。[基础条目](../../../raw/current/scripts/preparedfoods.lua#L172-L184)、[基础条目](../../../raw/current/scripts/preparedfoods.lua#L211-L223)、[辣味配置](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[温度门禁](../../../raw/current/scripts/components/edible.lua#L183-L208)、[盐配置](../../../raw/current/scripts/tuning.lua#L4634-L4639)、[健康分支](../../../raw/current/scripts/components/edible.lua#L121-L143)

## 关联机制导航

| 类型／对象 | 本页物品的接入与条件 | 入口 |
|---|---|---|
| 共用工厂、构造及组件 | 两端构造与主模拟的食用、库存、浮水、腐败等接线沿用锅料理工厂。基础浮水两者都是 `med`，缩放分别为 0.65、0.6；调味版改用共用参数 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航]]；[基本组装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L39-L157)、[水饺参数](../../../raw/current/scripts/preparedfoods.lua#L220-L222)、[煎蛋参数](../../../raw/current/scripts/preparedfoods.lua#L181-L183)、[调味参数](../../../raw/current/scripts/spicedfoods.lua#L37-L45) |
| 组件：`foodaffinity` | 食用者持有偏好，成品的 `edible` 查询它。威尔逊的基础名规则同样匹配四款变体 | [[reference/components/foodaffinity#结算与生命周期|食物偏好]]；[基础名查询](../../../raw/current/scripts/components/foodaffinity.lua#L56-L80)、[取倍率](../../../raw/current/scripts/components/edible.lua#L111-L119) |
| 关联配方：恐怖之眼小宠物 | `critter_eyeofterror_builder` 配方列基础 `baconeggs` 一份及乳白物一份，需寄养所科技 | [[reference/prefabs/milkywhites]]；[配方](../../../raw/current/scripts/recipes.lua#L827-L827) |
| 设施：便携烹饪锅与便携香料站 | 便携锅将基础料理作为锅食谱；成品另可进香料槽位流程 | [[reference/prefabs/portable-cookpot]]、[[reference/prefabs/portable-spicer]]；[锅具食谱注册](../../../raw/current/scripts/cooking.lua#L189-L208) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对两菜及调味变体的注册、简中名、配方条件、三维与保质、威尔逊饥饿偏好及寄养所配方引用。
- 未覆盖：全部四槽组合对应的最终菜品、其他角色的完整食性与增益、动画及客户端实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
