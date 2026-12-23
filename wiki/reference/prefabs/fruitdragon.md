---
title: 沙拉蝾螈（fruitdragon）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查野生沙拉蝾螈找热源、睡醒成熟或退熟、同类争夺与喷火，以及火龙果和叶肉掉落。
aliases: [fruitdragon, 沙拉蝾螈, 火龙果龙, 沙拉蝾螈成熟, 沙拉蝾螈热源, 沙拉蝾螈喷火]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: [prefabs/fruitdragon.lua, prefabs/wormwood_fruitdragon.lua, prefabs/veggies.lua, map/rooms/forest/terrain_moonisland.lua, components/heater.lua, components/health.lua, components/entitytracker.lua, components/combat.lua, entityscript.lua, stategraphs/SGfruitdragon.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 沙拉蝾螈（fruitdragon）

## 快速判断

- `fruitdragon` 是月岛浴场的野生沙拉蝾螈，也可由[[reference/prefabs/farm-crops-fruit#火龙果的万圣月变异|生火龙果的月亮精华液变异]]产生，后者直接强制成熟。[世界生成例](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L116-L126)、[作物设定](../../../raw/current/scripts/prefabs/veggies.lua#L76-L83)、[强制成熟](../../../raw/current/scripts/prefabs/fruitdragon.lua#L183-L193)
- 普通形态伤害 30、掉 1 叶肉；成熟形态伤害 50、掉 1 火龙果并能喷火。睡眠热源与转形由本体状态维护，火焰和同类争斗时序见[[reference/stategraphs/SGfruitdragon|状态图]]。[两掉落表](../../../raw/current/scripts/prefabs/fruitdragon.lua#L16-L24)、[两种转形](../../../raw/current/scripts/prefabs/fruitdragon.lua#L178-L210)、[伤害与攻击](../../../raw/current/scripts/tuning.lua#L3950-L3957)
- `wormwood_fruitdragon` 是独立的沃姆伍德月化伙伴，有 follower、生命期限与自己的图和树；结束生命走释放火龙果的回收函数。野生个体的找热源与成熟由下文及[[reference/mechanisms/ai/fruitdragonbrain|行为树]]说明。[伙伴注册与组件](../../../raw/current/scripts/prefabs/wormwood_fruitdragon.lua#L169-L195)、[伙伴结束生命](../../../raw/current/scripts/prefabs/wormwood_fruitdragon.lua#L37-L61)

## 注册与构造

`fruitdragon` 简中名为沙拉蝾螈。联网构造带四向外观和默认关闭的灯，标为 `scarytoprey`、`fruitdragon`、`lunar_aligned` 与 `plantcreature`。pristine 后主模拟挂生命、战斗、睡眠、计时及家源追踪、`SGfruitdragon`、`fruitdragonbrain`。初始生形，生命 900，普通攻击周期 2 秒，`health.fire_damage_scale=0`。[前后端分界](../../../raw/current/scripts/prefabs/fruitdragon.lua#L375-L411)、[战斗与睡眠](../../../raw/current/scripts/prefabs/fruitdragon.lua#L413-L459)、[驱动与注册](../../../raw/current/scripts/prefabs/fruitdragon.lua#L461-L493)、[常量](../../../raw/current/scripts/tuning.lua#L3919-L3923)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L345790-L345792)

## 找热源、睡眠与变形

1. **找家。** 实体在场时通常每 3 秒找热源。恐慌计时在、睡眠组件已睡或有战斗目标时跳过。旧家严格小于 15、位于有效地面、能提供正值放热时可保留。新扫描通常半径 8，若实体处于引擎休眠则用 15，取首个比基准更热、带 `HASHEATER` 且无 `monster` 的候选。新候选谓词只查热值、放热和比较，不沿用保留旧家的地面门禁。[查家](../../../raw/current/scripts/prefabs/fruitdragon.lua#L26-L69)、[周期](../../../raw/current/scripts/prefabs/fruitdragon.lua#L470-L476)、[距离](../../../raw/current/scripts/tuning.lua#L3925-L3927)、[热值读取](../../../raw/current/scripts/components/heater.lua#L34-L56)
2. **入睡。** 无战斗、忙碌或恐慌时，夜间或清醒时限耗尽可入睡。有家还要距家严格小于 4、放热至少 5；成熟者在热不足 90 时标待退熟。无家允许按同一时机睡，成熟者也标待退熟。清醒基准为 20 至不足 30 秒，成熟乘 4、无家乘 2。睡着后每秒尝试恢复 5 生命。[清醒期计算](../../../raw/current/scripts/prefabs/fruitdragon.lua#L158-L176)、[睡眠条件及回血](../../../raw/current/scripts/prefabs/fruitdragon.lua#L212-L270)、[距离和热量](../../../raw/current/scripts/tuning.lua#L3933-L3948)
3. **正常醒来。** 有战斗目标时唤醒测试可以直接返回。通常在非夜间且睡眠时间用尽才清“睡眠被打断”标志并唤醒。睡眠基准为 15 至不足 25 秒，成熟乘 4/3，并在仍有家的情况下乘 2/3。正常醒来时，未成熟且距家严格小于 4、热量至少 90 才标待成熟，醒来同时停回血。退熟在 `do_unripen` 入态执行，成熟在 `do_ripen` 离态执行。[时长](../../../raw/current/scripts/prefabs/fruitdragon.lua#L163-L176)、[醒来测试和回调](../../../raw/current/scripts/prefabs/fruitdragon.lua#L249-L288)、[转形图](../../../raw/current/scripts/stategraphs/SGfruitdragon.lua#L76-L124)、[配置](../../../raw/current/scripts/tuning.lua#L3938-L3948)
4. **离屏和存读。** 实体休眠停查家及回血并记时间。回到活动范围且离屏严格超过 1 秒，若无家先尝试找，随后以距家严格小于 15 和热量至少 90 判定直接成熟或退熟。存活且受伤时另估算离屏小睡次数回血。恢复活动后重排查家；仍在睡时恢复周期回血。实体保存 `_is_ripe`，加载真值会强制成熟，`home` 的引用由追踪组件另作存读。[离屏处理](../../../raw/current/scripts/prefabs/fruitdragon.lua#L290-L342)、[热源门禁](../../../raw/current/scripts/prefabs/fruitdragon.lua#L212-L219)、[引用存读](../../../raw/current/scripts/components/entitytracker.lua#L39-L64)

## 同类争夺与还击

无恐慌且未睡时每秒可搜同类。已有仍应保留的目标先沿用。有家时才从自身或家周半径 6 找无目标且没恐慌的同类。保留同类要求目标无 `panicing` 计时、没有战斗目标或正对同类，且自己距其严格小于 6。非同类跳过这一自定义门禁。受击尝试改目标，若攻击者就是家或持有家的实体则忘掉家。 [索敌、保留与受击](../../../raw/current/scripts/prefabs/fruitdragon.lua#L71-L116)、[装配](../../../raw/current/scripts/prefabs/fruitdragon.lua#L427-L439)、[距离](../../../raw/current/scripts/tuning.lua#L3929)

以同类成为新目标时，未成熟方设挑战计数 2，成熟方设 0。攻击事件可唤醒睡着的同类并向其建议目标。`onattackother` 先重验能否保留目标，通过才检查计数不大于 0 并按 50% 概率发出输挑战事件。输者同步忘家、开 6 秒恐慌计时并掉目标，赢方掉目标后立即重选，若又实际选中新同类，`newcombattarget` 会先重设计数。外层 `onattackother` 最后将届时的计数减 1。 [计数](../../../raw/current/scripts/prefabs/fruitdragon.lua#L71-L84)、[唤醒、输赢与回击](../../../raw/current/scripts/prefabs/fruitdragon.lua#L118-L155)、[监听](../../../raw/current/scripts/prefabs/fruitdragon.lua#L437-L439) [输事件接线](../../../raw/current/scripts/prefabs/fruitdragon.lua#L474-L476)、[重选](../../../raw/current/scripts/components/combat.lua#L248-L271)、[新目标通知](../../../raw/current/scripts/components/combat.lua#L384-L393)、[同步派发](../../../raw/current/scripts/entityscript.lua#L1312-L1327)、[攻击事件](../../../raw/current/scripts/components/combat.lua#L1147-L1166)、[参数](../../../raw/current/scripts/tuning.lua#L3929-L3931)

## 验证记录

- 源码审阅：Steam build 26474873 的野生注册、来源、热源与形态、睡眠存读及同类争夺。
- 未覆盖：所有地图模板、伙伴的技能与强化全链、跨平台热源及离屏回血的实机时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
