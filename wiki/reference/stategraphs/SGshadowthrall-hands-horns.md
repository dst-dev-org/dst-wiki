---
title: "墨荒双手与犄角状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查双手冲跑的扫击帧、犄角拍击和跳扑、吞入与吐出，以及暗影憎恶召唤版和死亡帧。"
aliases: [SGshadowthrall_hands, SGshadowthrall_horns, 墨荒状态图, 躁动冲跑, 刮擦拍击吞食, 双手攻击帧, 犄角吐出帧]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGshadowthrall_hands.lua, stategraphs/SGshadowthrall_horns.lua, prefabs/shadowthrall_hands.lua, prefabs/shadowthrall_horns.lua, components/combat.lua, stategraph.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 墨荒双手与犄角状态图

## 快速判断

- [[reference/prefabs/shadowthrall-hands-horns|墨荒双手与犄角]]分别加载 `SGshadowthrall_hands`、`SGshadowthrall_horns`，图内名 `shadowthrall_hands`、`shadowthrall_horns`，初态均为 `idle`。常规 `doattack` 处理检查非忙、事件目标有效且被追踪的另外两位同伴未带 `attack` 标签。犄角以距事件目标严格小于 4 为拍击门，其余用跳扑；双手只有未在跑步标签时才从攻击请求起跑。图负责这些执行门，脑另外管理轮攻。[装配](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L336-L340) [犄角装配](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L322-L326) [双手分发](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L3-L29) [双手图定义](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L662) [犄角分发](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L11-L42) [犄角图定义](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L1042)

## 双手的冲跑和三次扫击

- `run_start` 把起手范围设 0，动画完成才进跑环；首轮进入 `run` 更新攻击时间并开始冷却，续跑则重置自身冷却。每轮第 11／12 帧在前方偏移 1.5、基准半径 1.2，第 13 帧换为偏移 0.5、半径 1.8。三次共用一张去重表，下一轮新开。候选过标签、有效性、物理半径和 `CanTarget` 时先写去重，再请求 `DoAttack`；当时战斗目标命中候选门即记 `targethit`，不以实际扣血为条件。动画末先处理停止或转走，再因 `targethit` 且还有一名同伴而停；其它情况最多四轮。真正结束跑环才还起手范围与被临时清掉的障碍碰撞。[筛选与记账](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L55-L97) [起跑](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L341-L385) [首次与续轮](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L387-L417) [扫击帧和退态](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L419-L494)

## 犄角的拍击、吞食和吐出

| 动作 | 执行点及边界 |
|---|---|
| `slap` | 进态对准事件目标当时的位置，并吸附到最近 45°。第 14、20、32、36、42 帧分别扫当前朝向的前方带，每次独立，可反复尝试同一对象。筛选取前向投影严格大于 0 且小于 `5.75 + 目标物理半径`，垂直偏移绝对值严格小于 `2.5 + 目标物理半径`，先经粗搜与 `CanTarget`。第 14 帧才开始自身与队伍冷却逻辑，第 42 帧重置。[前向筛选](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L92-L126) [拍击帧](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L989-L1038) [距离常数](../../../raw/current/scripts/tuning.lua#L7732-L7735) |
| `jump` | 入态缓存目标位置，第 6 帧停止更新追瞄。第 9 帧按最后坐标算距离（基准上限 9，未知用 7.5），加自身体积做 0.5 间隔通行探点，再换算速度。第 10 帧暂关障碍碰撞、写攻击时间并开始冷却。第 29／30 帧在各自当时位置找能砸的工作实体，同时以基准半径 2.8 扫战斗对象，两个攻击帧共用去重表。第 30 帧恢复碰撞并开始减速，且只有尚未记下吞入对象时才再尝试吞。[前摇到落地](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L552-L644) [工作对象](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L128-L162) [半径](../../../raw/current/scripts/tuning.lua#L7732-L7735) |
| 吞入 | 扫击先记账、尝试伤害。候选另须有 SG、带 `player` 或 `devourable` 且距打击中心严格小于 2.4，才同步派 `devoured`；目标立即带吞入标签且其攻击者仍是犄角才成为吞下对象。一个对象确认后停止尝试吞其他人，其余对象仍可能受攻击和击退。帧 29 已吞者优先保留；扑击结束见有效吞入对象转 `spit`，否则走落地收尾。[攻击与接收](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L45-L90) [结束分派](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L646-L673) |
| `spit` | 第 22、28、38、44、58 帧尝试咀嚼，只有对象仍有效、仍带 `devoured` 且记的攻击者是自己，才按 `CalcDamage` 和 `GetAttacked` 结算。第 58 帧还排清缓存和尝试派 `spitout` 的回调；源码未另定同帧两项的顺序。吐出时先过同一吞入门，再派事件，派完犄角仍活才尝试把该对象设为战斗目标。咀嚼若已使对象失效或脱离吞入态，吐出不会重设该对象。提前离开跳扑或吐出也会尝试吐人，并以届时自身的战斗目标尝试同步给同伴。[咀嚼和吐出门](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L168-L202) [队伍目标](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L263-L277) [跳扑中断](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L646-L673) [咀嚼与离态](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L874-L954) [时间排序](../../../raw/current/scripts/stategraph.lua#L209-L211) [构造时间线](../../../raw/current/scripts/stategraph.lua#L253-L262) |

## 出场、死亡与召唤版差异

- 裂缝个体的 `spawndelay` 隐藏并暂关物理，正常转 `spawn`；出场开始记录 `lastattack`。双手第 46 帧撤无敌、不可攻击、出现标签，第 47 帧还人物碰撞；犄角分别第 47／48 帧，且这两帧会共享去重扫击及砸地。死亡第 53／44 帧各在高度 3 调掉落，关可点击及持久化；死亡动画完才真正移除。[双手出场](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L170-L250) [犄角出场](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L292-L382) [双手死亡](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L253-L293) [犄角死亡](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L385-L425)
- 暗影憎恶召出的**双手**直接用 `shrouden_run`，仍在第 11／12／13 帧扫击；该状态每次进态按是否在竞技场设 10／3 秒超时，超时只记停步，动画结束才收尾。主人的死亡或前方无有效地块／跨竞技场边界也能使其收尾。撞上 `charliearena_spike` 且撞点在朝向差严格小于 75° 时记碰撞，通常在随后一轮结束才停；收尾消失动画完成移除。[召唤专用状态](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L522-L624) [碰撞监听](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L127-L139)
- 召出的**犄角**直接用 `shrouden_jump`。第 0 帧取有效目标的水平位差，只有目标带物理组件才加上 11 帧的速度预测。所得位差为零时用 3.5；位差非零且朝向差严格小于 90° 时，最多转 45°，把前向投影夹在 3.5–9。其它情况抽 6 到不足 8；最后加自身物理半径，再做通行探点。第 11／12 帧扫地、尝试吞入，并通知主人清附近正在生成的刺。动画队列完无有效吞入对象即删除；仍有对象则先截播普通跳跃段，再进 `spit`，第 65 帧转专用消散收尾。受召个体的队伍冷却助手直接跳过。[预测与落点帧](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L676-L786) [落点后分派](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L789-L818) [吐出与收尾](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L917-L986) [跳过队伍助手](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L212-L221)

## 验证记录

- Steam build 26474873 核图事件、范围、出手、吞吐清理与主模拟掉落帧。未实机验证玩家受困状态的表现、同步撞刺、动画速度变化或地形绕行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
