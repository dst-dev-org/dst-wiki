---
title: "水球（waterballoon）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "水球可用蚊子血囊装水或制作。整叠可装备，投出一颗后按实际落点灭火、降温和加湿。给洒水壶补水时消耗一颗，最多补 1 次用量，满壶仍消耗。"
aliases: ["waterballoon", "水球", "水气球", "爆虫水球", "waterballoon_insect", "水球怎么做", "水球灭火", "水球浇地", "水球给洒水壶装水"]
tags: [prefab, item, equipment, recipe, actions, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waterprojectiles.lua", "prefabs/mosquitosack.lua", "prefabs/wateringcan.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "recipes.lua", "actions.lua", "componentactions.lua", "components/combat.lua", "components/complexprojectile.lua", "components/equippable.lua", "components/farming_manager.lua", "components/fillable.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/stackable.lua", "components/watersource.lua", "components/wateryprotection.lua", "componentutil.lua", "brains/boatrace_primematebrain.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 水球（waterballoon）

## 快速判断

- 职责与适用。水球是可堆叠、漂浮、装备的耗材，可抛出作落点范围保护，也可当水源补洒水壶。[构造](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L256-L309) [洒水壶补水](../../../raw/current/scripts/prefabs/wateringcan.lua#L26-L36)
- 优先使用。获取看[制作与用水](#制作与用水)，投掷参数和加湿门禁看[发射与落点](#发射与落点)。消防泵与口水鱼的[[reference/prefabs/water-projectiles#水弹落点|水弹]]共用基础工厂，各自设定落点半径和排除条件。[共同工厂](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L107-L168) [水球落点回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L101-L105) [水弹回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L369)
- 重要副作用。水球 `weapon` 配置为 0 基础伤害。抛出后改飞行外观和物理、禁点选与存档，执行落点保护后删除。给洒水壶补水时先消耗 1 颗，满壶也会消耗。[发射回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L215-L231) [用水与武器配置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L248-L305) [先用水源](../../../raw/current/scripts/components/fillable.lua#L28-L35) [壶用量封顶](../../../raw/current/scripts/prefabs/wateringcan.lua#L26-L36)
- 修改边界。瞄准和漂浮在客户端也组装，弹体接线与结果由主模拟执行。[[reference/prefabs/waterballoon_splash|水球溅落]]是另一个注册，保护、湿度和清理在本体落点回调。[端分界](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L256-L288) [落点回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L101-L105)

## 注册与构造

| 注册 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `waterballoon` | `waterballoon_fn` 调 `common_fn` 选库存物理与 `weapon` 标签，双方加 `reticule`、漂浮和 `watersource` 标签；主模拟加弹道配置与库存用法组件 | 库存态和飞行态由同一注册承载。默认 HANDS 槽，`equipstack = true`；默认堆叠上限 20。基础游戏名是「水球」。[注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L401-L405) [工厂](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L256-L309) [装备槽](../../../raw/current/scripts/components/equippable.lua#L26-L31) [堆叠默认值](../../../raw/current/scripts/components/stackable.lua#L24-L29) [调谐](../../../raw/current/scripts/tuning.lua#L81-L85) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354590-L354592) |

皮肤 `waterballoon_insect`（爆虫水球）走水球皮肤初始化和装备时的皮肤持握符号分支。皮肤记录的 `base_prefab` 指向本体；本体仍按同一弹道、保护与水源入口结算。[皮肤登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15440-L15448) [皮肤初始化](../../../raw/current/scripts/prefabskin.lua#L759-L760) [装备与卸下](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L194-L213) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L412405-L412407)

## 制作与用水

| 用途 | 条件与结果 | 证据 |
|---|---|---|
| 制作水球 | `TECH.SCIENCE_ONE`，2 个蚊子血囊和 1 个冰产 4 颗 | [配方](../../../raw/current/scripts/recipes.lua#L512) |
| 让蚊子血囊装水 | [[reference/prefabs/mosquitosack#装水变水球|蚊子血囊]]的 `filledprefab` 为 `waterballoon`。有效水源触发后按单件替换。`FILL` 拒绝用水球给产物同为水球的血囊装水 | [血囊挂接](../../../raw/current/scripts/prefabs/mosquitosack.lua#L42-L43) [同产物门禁](../../../raw/current/scripts/actions.lua#L2127-L2149) [装水转换](../../../raw/current/scripts/components/fillable.lua#L28-L64) |
| 水球给洒水壶补水 | 满壶仍可成为 `FILL` 候选。执行时 `fillable` 先调水源的 `Use` 消耗 1 颗，再按 `override_fill_uses = 1` 补给，封顶于 `finiteuses.total`。满壶用量增加 0，回调仍返回 `true` | [壶作主动项](../../../raw/current/scripts/componentactions.lua#L1266-L1269) [水球作主动项](../../../raw/current/scripts/componentactions.lua#L1935-L1938) [动作结算](../../../raw/current/scripts/actions.lua#L2127-L2165) [水源消费](../../../raw/current/scripts/components/fillable.lua#L28-L35) [水源回调调用](../../../raw/current/scripts/components/watersource.lua#L33-L37) [拆件回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L248-L254) [水源设置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L298-L307) [洒水壶回调](../../../raw/current/scripts/prefabs/wateringcan.lua#L26-L36) [回调挂接](../../../raw/current/scripts/prefabs/wateringcan.lua#L139-L148) |
| 制作一堆气球 | 带 `balloonomancer` 的建造者用 4 颗做[[reference/prefabs/balloons-empty#获得|一堆气球]] | [配方](../../../raw/current/scripts/recipes.lua#L372) |

## 发射与落点

1. 物品右键投掷由 `complexprojectile` 生成 `TOSS` 候选，地面阻挡、操船状态和装备限制可影响候选。执行时调用 `DropItem(..., false)`，普通叠堆拆 1 颗。投向实体时取当时的位置并设目标高度偏移 1.5，向地面则取动作点。普通攻击走 `combat` 的自体复杂投射物分支，从装备堆取 1 颗并取目标位置。[投掷候选](../../../raw/current/scripts/componentactions.lua#L2079-L2086) [实体候选](../../../raw/current/scripts/componentactions.lua#L2281-L2298) [投掷结算](../../../raw/current/scripts/actions.lua#L3954-L4000) [攻击分支](../../../raw/current/scripts/components/combat.lua#L1166-L1183) [卸出](../../../raw/current/scripts/components/inventory.lua#L721-L752) [脱离拥有者](../../../raw/current/scripts/components/inventoryitem.lua#L475-L483) [拆堆](../../../raw/current/scripts/components/inventory.lua#L1390-L1403)
2. 弹体工厂设水平速度 15、重力 -35、出射偏移 `(0.25, 1, 0)`。`complexprojectile:Launch` 初始化弹道，再执行 `onthrown` 改碰撞、旋转动画、`NOCLICK` 和保存标志。组件在下降且世界 y ≤ 0.05 时走默认 `Hit()`；保护读取当下的弹体位置，初始选点和实际落点可不同。[弹道设置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L276-L290) [飞行态](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L215-L231) [发射与命中](../../../raw/current/scripts/components/complexprojectile.lua#L134-L209) [读取实际落点](../../../raw/current/scripts/components/wateryprotection.lua#L58-L61)
3. `OnHitWater` 先起水花，再以默认半径 4 扩散保护，随后移除本体。水球在组件默认排除 `FX`、`DECOR`、`INLIMBO`、`burnt` 的基础上另排除 `shadow_fire`，玩家可被纳入。可燃且正在焚烧或阴燃时请求灭火；同时带 `burnable` 与 `witherable` 的对象可获 30 秒防枯萎。降温 5、加湿 20 是传给组件的请求值，实际加湿受防水和对象组件约束。世界有农田管理器时还将湿度送给实际落点所在、受追踪的农田格。[落点结算](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L101-L105) [保护设置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L282-L290) [调谐](../../../raw/current/scripts/tuning.lua#L2954-L2957) [扩散与筛选](../../../raw/current/scripts/components/wateryprotection.lua#L1-L61) [温湿度消费](../../../raw/current/scripts/componentutil.lua#L2399-L2424) [土壤消费](../../../raw/current/scripts/components/farming_manager.lua#L461-L470)
4. [[reference/prefabs/boatrace-participants|赛舟大副]]也会使用 `TOSS`。灭火决策找同时带 `wateryprotection` 和 `complexprojectile` 的库存物，缺货时尝试补 3 颗水球，再从队船范围内的燃烧或阴燃对象选靶。找到目标后先开 5 秒投掷冷却，再提交动作。[库存、选靶与动作](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L107-L154)

## 关联机制导航

| 对象 | 本页关系与入口 |
|---|---|
| `complexprojectile`、`locomotor`、`wateryprotection` | 同厂主模拟基础挂载。弹道和命中分工见[[reference/components/complexprojectile|复杂投射物]]与[[reference/components/wateryprotection|水保护]]。[共同挂载](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L155-L167) |
| `weapon`、`inspectable`、`inventoryitem`、`stackable`、`equippable`、`watersource` | 主模拟物品用途。武器设置攻击距离 8 与命中距离 10；叠组同手装备，水源配置单颗。[物品挂接](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L288-L307) |
| `reticule`、`floater`、`hauntable` | 瞄准与漂浮双端组装，瞄准点沿玩家前方试探可通行且未阻塞位置；主模拟作祟使用通用物理抛飞 helper。[瞄准点](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L233-L246) [挂接](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L256-L273) [漂浮 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583) [作祟挂接](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L303-L307) [作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096) |

## 验证记录

- 源码审阅。2026-11-28，Steam build `26797476`。核对本体注册、简中名称与皮肤、制作与装水、投掷和攻击入口、赛舟大副使用、保护与土壤湿度消费。未展开皮肤动画资源、远端摇杆瞄准交互、引擎唤醒与实际弹道偏差。
- 游戏运行。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/weapons-combat-index|装备·武器与战斗]]。
