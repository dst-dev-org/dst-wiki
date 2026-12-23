---
title: 薇诺娜的投石机行为树
created: 2026-12-12
updated: 2026-12-20
type: mechanism
size_class: simple
summary: 区分投石机通电、主动模式装脑、战斗组件索敌与状态图实际发射的条件。
aliases: [winonacatapultbrain, 薇诺娜炮台不攻击, 投石机近距离不发射]
tags: [mechanism, ai, event]
dst_build: "steam-buildid:27519578"
sources: [brains/winonacatapultbrain.lua, prefabs/winona_catapult.lua, behaviours/standandattack.lua, components/combat.lua, components/timer.lua, stategraphs/SGwinona_catapult.lua, stategraph.lua, entityscript.lua, brain.lua, behaviourtree.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 薇诺娜的投石机行为树

## 快速判断

- **安装时机**。[[reference/prefabs/winona-catapult|薇诺娜的投石机]]主模拟构造安装 SG，旁边的 `SetBrain` 已注释。电池续电建立 `_powertask` 后，有 `_autoactivetask` 才在该分支请求主动模式。装脑入口在 `SetActiveMode`。[加载](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L29) · [主模拟](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L1073-L1076) · [构造](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L1150-L1161) · [续电](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L855-L872)
- **排查顺序**。先查主动模式和电力，再看 `combat.target` 及距离，最后查 SG 是否接受 `doattack`。自动攻击 Brain 只有一个 `StandAndAttack` 节点，不自行遍历周围实体。[根](../../../../raw/current/scripts/brains/winonacatapultbrain.lua#L7-L13) · [攻击事件](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L18-L28)

## 关键流程

### winonacatapultbrain

1. `SetActiveMode` 要求主动且有电力任务，再满足正在载入或不存在 `active_time` 计时器，才设定 1 秒周期的重选目标函数并装脑。关闭或缺电力任务时撤脑，解绑事件、移除重选函数并清目标。实体休眠另有门禁，战斗组件取消重选任务，唤醒后按仍保留的周期恢复。[切换](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L752-L795) · [休眠与唤醒](../../../../raw/current/scripts/components/combat.lua#L273-L302) · [脑实例](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L218)
2. `RetargetFn` 遇到距离合适的当前目标就返回。需另选时，在满足可见、可攻击、距离及交战关系等筛选的候选中优先返回不过近者，缺少这类候选时仍可能返回过近者。保留目标还检查主动模式、可选性和带缓冲的远距门槛。[选取与保留](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L106-L153) · [保留函数接线](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L1096-L1101)
3. 根重评周期参数 0.1 秒。节点没传自选目标回调和超时。`READY` 校验后无目标就 `FAILED`，有则转 `RUNNING`。运行中丢失或失效会失败，仍有效但已死则成功，都清目标。其余情况尝试攻击并请求休眠 0.125 秒，单次请求失败不会直接结束节点。[调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L630) · [校验](../../../../raw/current/scripts/components/combat.lua#L486-L493) · [节点](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L76)
4. `TryAttack` 在已有 `attack` 标签时直接返回真。否则通过 `CanAttack` 才发事件。SG 另要求开机、自己存活、不忙或处于受击状态、目标有效且不过近。过近按最小索敌范围减目标物理半径、下限 0 判定。因此即使选中了目标，仍可能进不了攻击态。[战斗门禁](../../../../raw/current/scripts/components/combat.lua#L780-L795) · [请求](../../../../raw/current/scripts/components/combat.lua#L829-L842) · [SG 检查](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L18-L28) · [近距计算](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L84-L86)
5. 进入 `attack` 时先缓存有效实体目标和位置，检查邻接电源，对符合消耗条件的节点调用 `ConsumeBatteryAmount`，随后播放 `atk` 并调宿主 `OnStartAttack`，重设已有 `active_time` 的剩余时间。状态更新时仍会刷新有效目标的位置并让投石机朝向该点，目标失效则清引用、保留位置。[进态](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L317-L349) · [消耗、动画与追踪](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L390-L438) · [宿主回调](../../../../raw/current/scripts/prefabs/winona_catapult.lua#L996-L1008) · [计时器门禁](../../../../raw/current/scripts/components/timer.lua#L104-L112)
6. 执行到第 21 帧回调时才调 `combat:StartAttack()` 重启冷却并创建投射物。目标仍有效就再读位置，有缓存点时按射程修正，随后调用 `Launch`。若在此回调前切换状态，旧时间线不再发射，但进态的宿主回调已执行。若已发射却在第 24 帧清除引用前退出，`onexit` 还会移除仍记在 `statemem.rock` 的投射物。[创建](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L451) · [战斗调用](../../../../raw/current/scripts/components/combat.lua#L763-L767) · [冷却起点](../../../../raw/current/scripts/components/combat.lua#L138-L139) · [发射与清引用](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L481-L519) · [退出清理](../../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L549-L554) · [换态重设时间线](../../../../raw/current/scripts/stategraph.lua#L579-L591)

## 验证记录

- 已核对主动模式启停、重选、站定攻击、进态回调、冷却与发射及退出清理。
- 未覆盖手动齐射队列、电源消耗量与投射物落点伤害。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
