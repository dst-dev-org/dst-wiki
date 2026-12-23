---
title: "咩咩雕像（cotl_tabernacle_level1、cotl_tabernacle_level2、cotl_tabernacle_level3）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "羔羊教团联动的三级设施。红眼冠上贡蚁狮可换初级蓝图，前两级分次交施工材料升阶。三阶都可添燃料、烤食物，夜间点燃时可供沃尔特讲故事；三级进入最高火力分段后在熄灭时产木炭。"
aliases: ["cotl_tabernacle_level1", "cotl_tabernacle_level2", "cotl_tabernacle_level3", "cotl_tabernacle_level1_placer", "低微咩咩雕像", "有所改进咩咩雕像", "完美无瑕咩咩雕像", "咩咩雕像", "羔羊教团雕像", "咩咩雕像升级", "咩咩雕像木炭"]
tags: [prefab, building, recipe, aura]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cotl_tabernacle.lua", "prefabutil.lua", "prefabs/antlion.lua", "prefabs/blueprint.lua", "prefabs/campfirefire.lua", "prefabs/walter.lua", "prefabs/staff_common.lua", "components/burnable.lua", "components/fueled.lua", "components/constructionsite.lua", "components/constructionbuilder.lua", "components/cooker.lua", "components/cookable.lua", "components/lootdropper.lua", "components/hauntable.lua", "components/sanityaura.lua", "components/sanity.lua", "components/temperature.lua", "components/storytellingprop.lua", "components/storyteller.lua", "components/recipescanner.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "entityscript.lua", "mainfunctions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 咩咩雕像（cotl_tabernacle_level1、cotl_tabernacle_level2、cotl_tabernacle_level3）

## 快速判断

- 职责与适用。三级可建造或升级的联动营火。第一级和第二级提交材料后替换为下一独立注册；完美无瑕咩咩雕像为第三级，无后续施工点。三阶段的工厂、基础配方与升级均无联动活动开关。[阶段表](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L26-L80)、[施工接线](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L268-L274)、[基础配方](../../../raw/current/scripts/recipes.lua#L1030)、[升级材料](../../../raw/current/scripts/recipes.lua#L1555-L1556)
- 优先使用。给可收贡的蚁狮[[reference/prefabs/cotl-trinket|红眼冠]]可领低微咩咩雕像蓝图。找升级用料看[蓝图与原位升阶](#蓝图与原位升阶)；找添燃料、烹烤和三级木炭看[火力与互动](#火力与互动)。[上贡特判](../../../raw/current/scripts/prefabs/antlion.lua#L134-L148)、[发放谢礼](../../../raw/current/scripts/prefabs/antlion.lua#L175-L198)
- 重要副作用。三阶段新实体均满燃料点亮。第三级每次从较低分段进入最高燃料分段时标记待掉木炭，之后燃料归零才结算 1 件，标记期间重复进入最高档仍只待掉 1 件。[燃料初始化](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L292-L301)、[分段回调](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L119-L150)
- 修改边界。联网实体的分阶段外观、图标及交互预置标签在共同构造段，施工、火力、烹烤、光环等机制在主模拟。第三级采集册实体收录同族，低级形态的采集册代理指向它。[构造](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L215-L303)、[采集册代理](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L40-L42)、[采集册代理](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L57-L78)

## 注册与构造

| 注册名／实显 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cotl_tabernacle_level1`／低微咩咩雕像 | `fn_lvl1` → 共用 `fn(data[1])`。公共 `campfire`、`structure`、`wildfireprotected`、`cooker` 与前两级的 `constructionsite` 标签；`SetPristine` 后才挂功能组件。 | 初次制作的本体。施工完成换二级，燃料 1 档、满载 120。 [注册与包装](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L323-L338)、[工厂分界](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L215-L256)、[阶段数据](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L26-L43)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L344505-L344507) |
| `cotl_tabernacle_level2`／有所改进咩咩雕像 | `fn_lvl2` → `fn(data[2])`，仍带施工点。 | 一级完工产出。施工完成换三级，燃料 2 档、满载 240。 [注册](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L327-L337)、[阶段数据](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L45-L60)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L344510-L344512) |
| `cotl_tabernacle_level3`／完美无瑕咩咩雕像 | `fn_lvl3` → `fn(data[3])`。最终形态，不挂施工点。 | 二级完工产出。燃料 3 档、满载 480，支持木炭待产。 [注册](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L331-L338)、[阶段数据](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L63-L78)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L344515-L344517) |
| `cotl_tabernacle_level1_placer` | `MakePlacer` 使用 `placer1` 动画的非联网预览。 | 仅基础配方引用，施工两次直接换实体。 [注册](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L338)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L32)、[配方](../../../raw/current/scripts/recipes.lua#L1030) |

燃料数值按默认一天 480 秒换算为干燥、默认速率下的满载基准燃烧时间。[日长](../../../raw/current/scripts/tuning.lua#L19-L20)、[三阶参数](../../../raw/current/scripts/tuning.lua#L6876-L6896)、[消耗](../../../raw/current/scripts/components/fueled.lua#L325-L337)

## 蓝图与原位升阶

1. 蚁狮收红眼冠后设固定的三张待领蓝图，雕像项为 `cotl_tabernacle_level1_blueprint`。学习后用 10 石头、2 木头建低微咩咩雕像，`TECH.LOST`，配方放置间距 2.5。蓝图由[[reference/prefabs/blueprints|蓝图工厂]]按配方名登记。[上贡与奖励](../../../raw/current/scripts/prefabs/antlion.lua#L134-L148)、[发放谢礼](../../../raw/current/scripts/prefabs/antlion.lua#L175-L198)、[配方](../../../raw/current/scripts/recipes.lua#L1030)、[动态注册](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)
2. 对低微咩咩雕像施工，累计提交 5 石砖、1 木头升二级；再对有所改进咩咩雕像施工，累计 10 金块、10 石砖、1 木头升三级。两级都有 `construction_container` 接线。能看见目标且施工点可用、无人占用时可开始；提交容器里的材料后，施工组件累计到各材料上限并保存进度。[升级表](../../../raw/current/scripts/recipes.lua#L1555-L1556)、[设施接线](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L268-L274)、[观察与申请](../../../raw/current/scripts/actions.lua#L4434-L4462)、[打开施工容器](../../../raw/current/scripts/components/constructionbuilder.lua#L28-L78)、[提交](../../../raw/current/scripts/components/constructionbuilder.lua#L127-L146)、[逐材料累计](../../../raw/current/scripts/components/constructionsite.lua#L87-L149)、[进度存读](../../../raw/current/scripts/components/constructionsite.lua#L222-L247)
3. 提交后雕像回调逐项查缺，全部到量才在同坐标创建下一阶段，并移除旧实体。新对象按自己的上限重新点火，不继承旧燃料或旧施工进度。施工材料使用当前阶段的方案，返料另取拆解配方。[完工回调](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L197-L211)、[原位替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)、[初始化](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L292-L301)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1568-L1573)

## 火力与互动

- **添燃料与熄灭。** 通用 `ADDFUEL` 将取出的一件同类燃料交给 `fueled`；三阶接受 `BURNABLE`，本体 `bonusmult=1`，潮湿燃料等仍走通用系数。非零分段在需要时点火并开始消耗。有雨且雕像无 `rainimmunity` 时，速率取 `1 + 2 × precipitationrate`，无雨或有免雨组件时取 1。灭火回调将燃料置零，归零时取消雕像的理智光环。[加料动作](../../../raw/current/scripts/actions.lua#L2189-L2211)、[燃料类型与值](../../../raw/current/scripts/components/fueled.lua#L89-L99)、[加料实现](../../../raw/current/scripts/components/fueled.lua#L197-L229)、[燃烧速率和分段](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L98-L150)、[启动消耗](../../../raw/current/scripts/components/burnable.lua#L369-L382)、[三阶段参数](../../../raw/current/scripts/tuning.lua#L6876-L6896)
- **木炭。** 前两级禁用。默认第三级 480 燃料、3 段，进入第 3 段的门槛为 320 燃料。新造三级已经触发此初始化分段，补到同一档上限并不另触发换档。燃料归零时若待产则掉 1 木炭并清标记。存档记待产标记；读档先清除新建的标记，再加载组件燃料与存档标记，避免把熄灭存档读成额外掉炭。[阶段开关](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L40-L78)、[分段公式](../../../raw/current/scripts/components/fueled.lua#L177-L179)、[分段变更](../../../raw/current/scripts/components/fueled.lua#L289-L319)、[结算与存读](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L119-L150)、[预载](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L180-L195)、[实体读档顺序](../../../raw/current/scripts/entityscript.lua#L1996-L2021)
- **烤食物。** `COOK` 走通用 `cooker`，要求目标剩余燃料、物品有 `cookable`，同时检查物品燃烧、投射状态。通过后烹饪组件生成该物品定义的产物，原料移除，动作将成品交给操作者库存处理。适用于三阶段。[挂载](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L283-L303)、[COOK 执行](../../../raw/current/scripts/actions.lua#L2014-L2037)、[烹饪组件](../../../raw/current/scripts/components/cooker.lua#L12-L48)、[产物生成](../../../raw/current/scripts/components/cookable.lua#L18-L37)
- **夜间围火讲故事。** 雕像的 `storytellingprop` 为有 `storyteller` 的角色提供右键行动。沃尔特的 `dostorytelling` 执行动作；实际开讲需要夜间且 `campfire` 的燃料未空，生成故事代理，代理另挂作用距离 4 的光环。离开夜晚或燃料分段归零时，代理触发中断；故事目标删除也会中断。雕像有火时的光环与故事光环分开结算。[组件接线](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L231-L236)、[组件挂载](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L290-L303)、[行动候选](../../../raw/current/scripts/componentactions.lua#L872-L878)、[状态执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9026-L9041)、[行动](../../../raw/current/scripts/actions.lua#L1587-L1592)、[开讲判定](../../../raw/current/scripts/prefabs/walter.lua#L515-L541)、[中断与代理](../../../raw/current/scripts/prefabs/walter.lua#L1234-L1271)、[故事光环](../../../raw/current/scripts/prefabs/walter.lua#L1300-L1331)、[目标删除处理](../../../raw/current/scripts/components/storyteller.lua#L82-L114)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`constructionsite` | 生成施工容器，记录材料并回调本体。二、三级 `SCANNABLE_RECIPENAME` 均指一级基础配方。 | 一级及二级能施工；扫描入口按自己的角色和目标检查。 | [[reference/components/constructionsite|constructionsite]]；[配置](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L57-L78)、[接线](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L238-L242)、[消费](../../../raw/current/scripts/components/recipescanner.lua#L19-L33) |
| 组件：`burnable`、`fueled`、`cooker` | 燃料分段驱动火效，烹饪检查燃料余量。 | 主模拟。灭火重置燃料并清理随身火效。 | [[reference/components/fueled|fueled]]；[挂载](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L277-L303)、[灭火](../../../raw/current/scripts/components/burnable.lua#L454-L493) |
| 组件：`sanityaura` | 按分段回调在有火时添加，初值一级 50、二级 80、三级 200 理智／游戏日。 | 初值为无衰减基准。普通观察者按距离平方衰减，距离上限 10，归零即移除。 | [[reference/components/sanityaura|sanityaura]]；[光环配置](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L40-L78)、[动态增删](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L119-L144)、[数值](../../../raw/current/scripts/tuning.lua#L2215-L2217)、[距离](../../../raw/current/scripts/tuning.lua#L2243-L2244)、[消费者](../../../raw/current/scripts/components/sanity.lua#L547-L573)、[距离衰减](../../../raw/current/scripts/components/sanityaura.lua#L25-L32) |
| 组件：`storytellingprop`、`hauntable`、`inspectable` | 故事见上节，有燃料时检查状态为 `LIT`。工厂把 `hauntable.cooldown` 设为 10 秒，组件在回调成功或回调失败且雕像仍有效时都启用该冷却。作祟回调有 10% 概率给仍有燃料的雕像补 45 燃料并写 `hauntvalue = HAUNT_SMALL`。该字段用于组件的瞬间复活判定，冷却另读 `cooldown`。 | 各级共享。熄灭状态不能靠该作祟回调点亮。 | [[reference/components/storytellingprop|storytellingprop]]；[故事标签](../../../raw/current/scripts/components/storytellingprop.lua#L1-L6)、[状态与作祟](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L152-L172)、[组件配置](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L303-L314)、[作祟阈值](../../../raw/current/scripts/tuning.lua#L3053-L3068)、[燃料量](../../../raw/current/scripts/tuning.lua#L1683-L1687)、[冷却消费](../../../raw/current/scripts/components/hauntable.lua#L88-L111) |
| 组件：`workable`、`lootdropper` | 四点锤拆，完成时按对应配方返料，再明确生成 1 灰烬和石质坍塌特效，最后移除。 | 一级从基础配方返 5 石头、1 木头。二级返 5 石头、3 石砖、2 木头；三级返 5 石头、5 金块、8 石砖、2 木头。未交齐的施工存料未接入本锤拆回调。 | [工作挂载](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L281-L287)、[拆除回调](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L83-L91)、[配方](../../../raw/current/scripts/recipes.lua#L1030)、[高阶拆解表](../../../raw/current/scripts/recipes.lua#L1568-L1573)、[返料算法](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[取配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156) |
| 关联 Prefab：`campfirefire` | 燃烧时生成跟随 `firefx` 符号的火苗，火效子实体才挂 `heater`，附近温度组件会读。 | 火力分段传给火效。原版火效供本族 1／2／3 档使用，热度基值为 70／85／100；实际体温还经距离等条件结算。 | [[reference/prefabs/fire|火焰特效]]；[本体挂载](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L277-L279)、[分段传递](../../../raw/current/scripts/components/burnable.lua#L176-L183)、[跟随](../../../raw/current/scripts/components/burnable.lua#L496-L539)、[火效热度](../../../raw/current/scripts/prefabs/campfirefire.lua#L15-L23)、[火效组件](../../../raw/current/scripts/prefabs/campfirefire.lua#L37-L75)、[热源消费](../../../raw/current/scripts/components/temperature.lua#L432-L454) |

## 常见陷阱与限制

- **部分施工的材料与已完成阶级的返料是两套结算。** 锤拆只取当前级别的配方，加独立灰烬；若施工点还存着未交齐的材料，雕像的锤拆回调没有取出这批存料。原版拆解法杖另有 `DropAllMaterials` 通路。[锤拆回调](../../../raw/current/scripts/prefabs/cotl_tabernacle.lua#L83-L91)、[施工点移除](../../../raw/current/scripts/components/constructionsite.lua#L33-L42)、[拆解法杖](../../../raw/current/scripts/prefabs/staff_common.lua#L712-L714)

## 验证记录

- 源码审阅。2026-11-21，Steam build 26474873。核三级和预览的注册、简中名、蓝图、两次施工提交、独立实体替换、火效和理智消费、燃料及存读、烤食物与夜间故事链。
- 未覆盖。逐角色烹饪动画、活动燃料特例逐种试验、材料界面和多人操作竞态、动画外部资源。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
