---
title: "发条主教落点电击、旧弹体与命中音效"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "发条主教和损坏的发条主教在瞄准落点生成 bishop_charge2_fx，由它逐次扫描并结算电击。旧弹体 bishop_charge 与旧命中音效 bishop_charge_hit 仍注册。"
aliases: [bishop_charge, bishop_charge2_fx, bishop_charge_hit, 发条主教落点电击, 主教电击伤害, 发条主教旧弹体, 主教命中音效]
tags: [prefab, fx, network, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/bishop_charge.lua, prefabs/bishop.lua, prefablist.lua, stategraphs/SGbishop.lua, prefabs/clockwork_common.lua, components/combat.lua, components/projectile.lua, components/updatelooper.lua, componentutil.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 发条主教落点电击、旧弹体与命中音效

## 快速判断

- 调整现行发条主教攻击的落点、命中范围或伤害时，从 `SGbishop` 的 `attack_shoot` 与 `bishop_charge2_fx` 的 `SetupCaster`、`OnUpdate` 入手。该实体同时承载命中表现和主模拟的电击结算。[射击接线](../../../raw/current/scripts/stategraphs/SGbishop.lua#L384-L406) [判伤](../../../raw/current/scripts/prefabs/bishop_charge.lua#L161-L202)
- 现行射击有三个入口：预警瞄准圈 `bishop_targeting_fx`、主教自己的电弧段 `StartShotFx`、落点 `bishop_charge2_fx`。调整落点特效时，前两者仍按各自链路执行。[瞄准圈](../../../raw/current/scripts/stategraphs/SGbishop.lua#L344-L361) [射击](../../../raw/current/scripts/stategraphs/SGbishop.lua#L399-L406) [电弧更新](../../../raw/current/scripts/prefabs/bishop.lua#L133-L180)
- 旧 `bishop_charge` 及 `bishop_charge_hit` 仍在同一文件返回。兼容旧接线时保留飞行组件、命中和落空回调，以及命中音效实体各自的回收时机。[旧链](../../../raw/current/scripts/prefabs/bishop_charge.lua#L19-L29) [回调](../../../raw/current/scripts/prefabs/bishop_charge.lua#L58-L66) [注册](../../../raw/current/scripts/prefabs/bishop_charge.lua#L289-L292)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bishop_charge` | `fn` 建网络四面向弹体，沿用 `bishop_attack` 动画与去碰撞体的物品物理。主模拟挂 `projectile`，速度 30、非追踪、命中距离参数 2，不存档。 | 源码标为弃用。加载清单中的同名项用于加载整组工厂。本版 Lua 精确名反查只命中加载项、注册和自动补全注释，未找到现役投掷入口。[构造](../../../raw/current/scripts/prefabs/bishop_charge.lua#L32-L68) [加载项](../../../raw/current/scripts/prefablist.lua#L141) [注册](../../../raw/current/scripts/prefabs/bishop_charge.lua#L289-L292) |
| `bishop_charge_hit` | `hit_fn` 建带 FX 标签的网络代理。非专服端延后一帧建位置取自代理的本地声音实体，播 `shotexplo` 后立即移除自身。主模拟在 0.5 秒后移除代理。 | 实际生成点位于旧弹体 `OnHit`，生成在弹体当前位置，随后删旧弹体。[生成](../../../raw/current/scripts/prefabs/bishop_charge.lua#L19-L22) [代理与本地声源](../../../raw/current/scripts/prefabs/bishop_charge.lua#L71-L109) [注册](../../../raw/current/scripts/prefabs/bishop_charge.lua#L289-L292) |
| `bishop_charge2_fx` | `fx2fn` 建网络实体、动画、声源、灯光与 `updatelooper`。主动画播放 `wx78_taser_blast_fx` 的 `crackle_hit`。主模拟另挂 `combat`、装扫描和定时清理，暴露 `SetupCaster`。 | 普通和损坏形态共用 `SGbishop`。`attack_shoot` 第 1 帧有落点时即在那里生成，设置施法者并启动主教电弧，无须先有飞行实体命中。[两形态](../../../raw/current/scripts/prefabs/bishop.lua#L442-L445) [状态图装配](../../../raw/current/scripts/prefabs/bishop.lua#L273-L288) [实际生成](../../../raw/current/scripts/stategraphs/SGbishop.lua#L399-L406) [工厂及注册](../../../raw/current/scripts/prefabs/bishop_charge.lua#L227-L292) |

本页三名为内部注册，简中 `.po` 精确搜索三个 `STRINGS.NAMES` 键均未命中。标题中的译名指宿主。落点实体默认用 `bishop` 覆盖归因名称，`SetupCaster` 改用传入者的 `prefab`。[主教与损坏形态译名](../../../raw/current/scripts/languages/chinese_s.po#L342220-L342227) [默认覆盖](../../../raw/current/scripts/prefabs/bishop_charge.lua#L243-L252) [施法者覆盖](../../../raw/current/scripts/prefabs/bishop_charge.lua#L215-L224) [死亡归因取名称](../../../raw/current/scripts/components/combat.lua#L675)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 状态图 `SGbishop` | 瞄准先跟踪有效目标，跟踪提前结束会保留上次落点。进状态时无有效目标则以朝向前方 6 为初始点。超时把落点交给射击状态。睡眠转 `idle`，退出时移除仍持有的预警圈。 | 两种发条主教。落点独立于发射时目标是否仍在圈内。 | [[reference/prefabs/bishop_targeting_fx|预警瞄准圈]] [瞄准和退出](../../../raw/current/scripts/stategraphs/SGbishop.lua#L286-L379) |
| 组件 `combat` 与候选过滤 | 每次扫描优先用有效施法者的 `combat`。施法者未设置、已失效或缺少 `combat` 时，用落点自己的 `combat`（基础 40）。`FindAOETargetsAtXZ` 先在半径 5 查可见的 `_combat` 候选，排除 `INLIMBO`／`notarget`／`noattack` 和攻击者自身，再验 `CanTarget` 与敌友。盟友若已是来源当前目标，或候选的战斗目标是来源，仍可入选。 | 主模拟。实击需平面距离严格小于 2 加候选物理半径。每个落点实体按目标去重。命中区域为空时仍走表现和定时清理。 | [[reference/components/combat]] [盟友判定](../../../raw/current/scripts/prefabs/clockwork_common.lua#L64-L90) [候选筛选](../../../raw/current/scripts/prefabs/clockwork_common.lua#L129-L144) [范围和去重](../../../raw/current/scripts/prefabs/bishop_charge.lua#L157-L198) [平面距离](../../../raw/current/scripts/entityscript.lua#L1443-L1450) [基础伤害](../../../raw/current/scripts/prefabs/bishop_charge.lua#L268-L280) [数值](../../../raw/current/scripts/tuning.lua#L602-L603) |
| 电属性与攻击者 | 普通候选走来源 `combat:DoAttack` 的电属性结算。带免疫标签或已绝缘的候选先将来源 `defaultdamage` 临时乘 0.5，攻击后复原。通用电击倍率仅对未免疫候选生效。每次尝试随后向候选立即派发显式的 `electrocute`，`attacker` 为该次 `combat.inst`、`numforks = 0`，然后登记去重。 | 主模拟。正常归因给主教，回退时攻击者实体是落点。死亡提示的名称覆盖见上。电击事件与最终扣血量分别判断。 | [免疫条件](../../../raw/current/scripts/componentutil.lua#L22-L24) [修改和复原](../../../raw/current/scripts/prefabs/bishop_charge.lua#L173-L202) [电伤判定与归因](../../../raw/current/scripts/components/combat.lua#L1195-L1218) |
| 组件 `updatelooper`、本地地面层、定时回收 | `SetupCaster` 可立即扫描一次，主模拟随后继续逐帧扫描，18 帧后停止判伤并关闭灯光，主实体按当前动画时长加 2 帧移除。非专服主模拟创建本地 `crackle_projection` 地面层。远端通过宿主 `PostUpdate` 创建地面层，再由该层自己的 `PostUpdate` 对齐父动画当前帧并卸掉本层组件。每个地面层以自己的 `animover` 移除。 | 专服不建本地地面层。远端宿主的 `ShowBase_Client` 未在调用后注销。组件回调表会持续迭代到宿主移除，勿按一次性生成建模。 | [[reference/components/updatelooper]] [地面层](../../../raw/current/scripts/prefabs/bishop_charge.lua#L117-L155) [停扫与初始化](../../../raw/current/scripts/prefabs/bishop_charge.lua#L205-L224) [端分界与定时](../../../raw/current/scripts/prefabs/bishop_charge.lua#L254-L284) [后更新循环](../../../raw/current/scripts/components/updatelooper.lua#L157-L170) [宿主移除处理](../../../raw/current/scripts/components/updatelooper.lua#L20-L22) |
| 组件 `projectile` 与旧链清理 | 旧弹体落空直接移除。投掷时挂 `animover` 监听，动画事件后再延 0.3 秒删弹体。命中回调只生成旧声效代理并删弹体。若实际投掷链有战斗攻击者，组件可先用其 `combat` 结算再调旧回调。 | 旧链主模拟。此快照未见原版施放者，不能从旧 `OnHit` 单独推出兼容接线的实际伤害。 | [[reference/components/projectile]] [旧回调](../../../raw/current/scripts/prefabs/bishop_charge.lua#L19-L29) [工厂设置](../../../raw/current/scripts/prefabs/bishop_charge.lua#L58-L66) [组件结算顺序](../../../raw/current/scripts/components/projectile.lua#L236-L265) |

## 常见陷阱与限制

- 需要独立生成并使用落点自身的攻击来源时，省略 `SetupCaster` 调用。该方法先读取 `caster.prefab`，传 `nil` 会在即时扫描之前报错。工厂已装逐帧扫描，未设置施法者时由扫描逻辑选择落点自己的 `combat`。[设置入口](../../../raw/current/scripts/prefabs/bishop_charge.lua#L215-L224) [扫描装配](../../../raw/current/scripts/prefabs/bishop_charge.lua#L268-L284) [选择攻击来源](../../../raw/current/scripts/prefabs/bishop_charge.lua#L173-L177)
- 调整电击表观时，灯光、地面层、主角电弧和命中窗口有各自的清理。`DisableHits` 封闭伤害窗口，主实体仍按自己的动画计时移除。主教的射出电弧则由主教自身的更新关闭。替换落点 Prefab 时要保留 `SetupCaster` 或同步调整射击状态的调用。[落点清理](../../../raw/current/scripts/prefabs/bishop_charge.lua#L205-L224) [主实体定时](../../../raw/current/scripts/prefabs/bishop_charge.lua#L268-L284) [宿主电弧](../../../raw/current/scripts/prefabs/bishop.lua#L147-L180) [接线](../../../raw/current/scripts/stategraphs/SGbishop.lua#L399-L406)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。核验三注册与旧链、两形态瞄准及射击接线、电击候选及归因、主模拟与本地表现的清理，按三个注册名反查 Lua 树并精确查简中名称键。
- 未覆盖：二进制动画与声音资源内容，远端后加入、不同帧率的视觉层叠及伤害边缘实测。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
