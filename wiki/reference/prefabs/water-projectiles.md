---
title: "胆汁弹、墨水弹与灭火水弹（bilesplat、inksplat、waterstreak_projectile）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "同厂三个运行时弹体。奇形鸟的胆汁按落点范围请求伤害，鱿鱼的墨水按落点范围上墨，消防泵与醒着的口水鱼发射水弹，在落点灭火与加湿。"
aliases: ["bilesplat", "inksplat", "waterstreak_projectile", "胆汁弹", "墨水弹", "灭火水弹", "奇形鸟喷吐", "鱿鱼喷墨", "消防泵水弹", "口水鱼灭火"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waterprojectiles.lua", "prefabs/birds_mutant.lua", "prefabs/squid.lua", "prefabs/waterpump.lua", "prefabs/oceanfish.lua", "prefabs/oceanfishdef.lua", "stategraphs/SGbird_mutant.lua", "stategraphs/SGsquid.lua", "stategraphs/SGoceanfish.lua", "components/complexprojectile.lua", "components/combat.lua", "components/inkable.lua", "components/wateryprotection.lua", "components/farming_manager.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 胆汁弹、墨水弹与灭火水弹（bilesplat、inksplat、waterstreak_projectile）

## 快速判断

- 职责与适用。三个注册共用运行时网络弹体工厂，结算由各自的主模拟命中回调负责。查飞行参数看[实际发射入口](#实际发射入口)，查地面效果看[胆汁与墨水落点](#胆汁与墨水落点)和[水弹落点](#水弹落点)。[工厂](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L107-L168) [注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L401-L405)
- 优先使用。设施和生物可复用水弹工厂，各发射者分别设置出发位置、速度和重力。可装备、可当水源的同厂物品见[[reference/prefabs/waterballoon#发射与落点|水球]]。[消防泵发射](../../../raw/current/scripts/prefabs/waterpump.lua#L79-L107) [口水鱼发射](../../../raw/current/scripts/prefabs/oceanfish.lua#L215-L232) [水球工厂](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L256-L309)
- 重要副作用。墨水与胆汁先生成各自溅起、洼地表现，再在实际落点查找受影响对象。水弹先生成水花，再扩散保护，三个回调末尾均删除弹体。[胆汁与墨水回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L58-L93) [水弹回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L350)
- 修改边界。三个工厂都挂 `wateryprotection`，但只有水弹的原版落点回调调用扩散。墨水或胆汁的火灾保护字段在其落点回调中没有消费。[基础挂载](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L155-L167) [墨水、水弹及胆汁配置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L312-L398) [墨水与胆汁命中](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L58-L93)

## 注册与构造

`common_fn` 建 Transform、AnimState、SoundEmitter、Network 和弹体 Physics，设碰撞组 `CHARACTERS`、掩码 `GROUND`，允许弹体在睡眠时保留。主模拟挂 `locomotor`、`complexprojectile`、`wateryprotection`。下列变体均带 `NOCLICK`，主模拟均设 `persists = false`。[共同工厂](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L107-L168) [分别接线](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L312-L398)

| 注册 | 工厂与命中入口 | 动画资源与差异 |
|---|---|---|
| `bilesplat` | `bile_fn`，主模拟 `OnHitBile` | `bird_bileshoot` bank/build，工厂依次调用 `PlayAnimation` 播 `spin_pre` 和循环 `spin_loop`。 [构造](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L374-L398) [资源](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L46-L56) [注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L404) |
| `inksplat` | `ink_fn`，主模拟 `OnHitInk` | `squid_watershoot` bank/build，工厂同样两次调用 `PlayAnimation`。 [构造](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L312-L336) [资源](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L23-L33) [注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L403) |
| `waterstreak_projectile` | `waterstreak_fn`，主模拟 `OnHitWaterstreak` | `waterstreak` bank/build，播放 `pre` 后排入循环 `loop`，六向。 [构造](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L352-L371) [动画队列](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L136-L153) [资源](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L35-L43) [注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L405) |

## 实际发射入口

| 发射者 | 发生阶段与实际参数 | 证据 |
|---|---|---|
| [[reference/prefabs/mutant-birds#行为与战斗|奇形鸟]] | `SGbird_mutant` 的 `shoot` 第 14 帧，目标仍有效时重读其位置，再在鸟的位置生成 `bilesplat`。将工厂的水平速度 15、重力 -25 改为按水平距离平方线性算速度、重力 -35，保留向上 2.5 的出射偏移。调用 `Launch` 后写 `projectile.shooter = inst` | [状态时间线](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L143-L180) [宿主挂接](../../../raw/current/scripts/prefabs/birds_mutant.lua#L265-L285) [发射与记录发射者](../../../raw/current/scripts/prefabs/birds_mutant.lua#L30-L49) [工厂默认](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L384-L389) |
| [[reference/prefabs/squid#跳船仇恨与墨汁|鱿鱼]] | `SGsquid` 的 `shoot` 第 15 帧，目标仍有效时重读其位置，在鱿鱼的位置生成 `inksplat`；速度同样按水平距离平方线性计算，重力改为 -35，保留向上 2.5 的出射偏移 | [状态时间线](../../../raw/current/scripts/stategraphs/SGsquid.lua#L318-L348) [宿主挂接](../../../raw/current/scripts/prefabs/squid.lua#L276-L285) [实际发射](../../../raw/current/scripts/prefabs/squid.lua#L53-L70) [工厂默认](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L322-L327) |
| [[reference/prefabs/boat-waterpump-and-winch#消防泵|消防泵]] | 操作进入使用循环时，若泵仍在平台上，排定 7 帧后尝试发射；执行时要求泵的位置不属于可见地面。选范围内排首的火／阴燃候选，无候选取随机点，从泵位置的 x/z、世界 y=5 生成 `waterstreak_projectile` 并设速度、重力 -25 | [排程](../../../raw/current/scripts/prefabs/waterpump.lua#L176-L190) [选点与发射](../../../raw/current/scripts/prefabs/waterpump.lua#L78-L107) |
| [[reference/prefabs/ocean-fish#出水与投射|口水鱼]] | `firesuppressant` 世界态安装发射函数，醒时发现火就发 `putoutfire`。状态图要求当前无 `jumping`、`busy`，在船下会从 `shoot` 退回 idle。留在 `shoot` 到第 6 帧时，按保存的火点发射 `waterstreak_projectile`，设水平速度、偏移 `(1, 2.85, 0)`、重力 -16。休眠分支延时调用鱼自身的保护组件 | [鱼种定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L592-L601) [宿主挂接](../../../raw/current/scripts/prefabs/oceanfish.lua#L381-L398) [醒睡分支与发射](../../../raw/current/scripts/prefabs/oceanfish.lua#L203-L232) [状态入口](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L31-L35) [状态发射](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L319-L342) |

## 胆汁与墨水落点

`complexprojectile` 的默认更新在下降且世界 y ≤ 0.05 时调用 `Hit()`；`Hit` 先停更新、重置速度，再执行回调。两个回调用其世界位置起对应[[reference/prefabs/bile_splash|胆汁飞溅]]或[[reference/prefabs/ink_splash|墨水飞溅]]，并按 `inst:IsOnOcean()` 在同点选择[[reference/prefabs/ink_puddle_land|水面或地面洼地]]。[组件命中](../../../raw/current/scripts/components/complexprojectile.lua#L183-L211) [两种回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L58-L93)

- 胆汁以落点为中心查半径 2 内实体，对带 `combat`、无 `INLIMBO` 和 `playerghost` 标签的对象请求 `GetAttacked(inst.shooter or inst, 20)`。这是传给目标战斗组件的基础伤害，随后照常经过目标的抗性、装备与死亡状态等战斗分支。`OnHitBile` 取弹体上记录的 `shooter` 作为攻击者，原版奇形鸟在发射时把它设为鸟本体。`shooter` 为空时，胆汁回调以弹体自身作为攻击者。[范围、筛选与伤害来源](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L58-L74) [基础伤害](../../../raw/current/scripts/tuning.lua#L6247) [发射与记录发射者](../../../raw/current/scripts/prefabs/birds_mutant.lua#L30-L49) [伤害消费](../../../raw/current/scripts/components/combat.lua#L570-L676)
- 墨水查半径 1，向带 `inkable` 的对象调用 `Ink()`。上墨持续和表现由[[reference/components/inkable#原版从墨弹到屏幕与头部效果的分工|上墨组件]]与宿主接管。搜索以实际落点为中心，发射用的目标只提供瞄准点。[范围与消费](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L77-L93) [组件效果](../../../raw/current/scripts/components/inkable.lua#L7-L26)

## 水弹落点

- `OnHitWaterstreak` 在实际落点生成 `waterstreak_burst`；地图判该坐标不可通行时再生成 `ocean_splash_small2`。水花分支取 `IsPassableAtPoint`，胆汁和墨水的洼地分支取 `inst:IsOnOcean()`。[水弹回调](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L350) [洼地分支](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L58-L84)
- 水弹在实际落点调 `SpreadProtection(inst, TUNING.WATERSTREAK_AOE_DIST)`，调谐为半径 3。组件排除默认 `FX`、`DECOR`、`INLIMBO`、`burnt`，水弹额外排除 `player`、`shadow_fire`。可燃对象燃烧或阴燃才请求灭火。`addwetness` 20 用于适用的实体，并交给农田管理器处理落点所在的农田格。同厂[[reference/prefabs/waterballoon#发射与落点|水球]]用默认半径 4，玩家可进入候选。[水弹配置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L369) [水球配置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L276-L290) [范围调谐](../../../raw/current/scripts/tuning.lua#L5618) [湿度调谐](../../../raw/current/scripts/tuning.lua#L2954-L2957) [扩散与筛选](../../../raw/current/scripts/components/wateryprotection.lua#L1-L61) [农田格处理](../../../raw/current/scripts/components/farming_manager.lua#L461-L470)

## 关联机制导航

| 对象 | 本页关系与入口 |
|---|---|
| `complexprojectile`、`locomotor` | 主模拟共有挂载；宿主生成后发射，落点回调按变体接入。见[[reference/components/complexprojectile|抛物线组件]]。[共同挂载](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L155-L167) [落点入口](../../../raw/current/scripts/components/complexprojectile.lua#L183-L211) |
| `wateryprotection` | 共用工厂挂载，水弹命中调用；实体组件门禁和农田加湿在[[reference/components/wateryprotection#关键接口|水保护组件]]。[挂载](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L155-L167) [命中](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L350) |
| `ink_splash`、`bile_splash`、洼地族、`waterstreak_burst` 和 `ocean_splash_small2` | 都由各变体的主模拟命中回调在当下位置生成，实际效果由各回调负责；洼地与水花的生成条件见各落点章节。[墨水与胆汁](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L58-L93) [水弹](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L350) |

## 验证记录

- 源码审阅。2026-11-28，Steam build `26797476`。通过三个注册名定向反查 Lua 的直接生成入口、同厂构造、实际宿主的发射参数及回调，核对战斗、上墨和加湿消费。简中 `.po` 的精确 `NAMES.BILESPLAT`、`NAMES.INKSPLAT` 和 `NAMES.WATERSTREAK_PROJECTILE` 键无命中，标题用效果描述。未展开引擎海陆判定、飞行动画资源和物理接触的引擎实现。
- 游戏运行。未运行游戏，未测移动车船上的弹道偏差和休眠环境下的表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/fx-combat-index|FX · 攻击、弹道与落点]]。
