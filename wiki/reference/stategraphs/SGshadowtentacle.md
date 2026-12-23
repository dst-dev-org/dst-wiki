---
title: "暗影触手状态图（SGshadowtentacle）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查受设敌出土、起手门槛、攻击第 7／17 帧、仇恨返还及收招移除。"
aliases: ["SGshadowtentacle", "暗影触手状态图", "暗影触手攻击帧", "暗影触手仇恨返还"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadowtentacle.lua", "stategraphs/SGshadowtentacle.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/health.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影触手状态图（SGshadowtentacle）

## 快速判断

[[reference/prefabs/shadow-hands-and-tentacle|暗影触手]]实装 `SGshadowtentacle`，图名 `shadowtentacle`，初态 `idle`，无装配行为树。实体等待外部设敌，由图在出土后检查攻击条件。 [装配](../../../raw/current/scripts/prefabs/shadowtentacle.lua#L44-L73) · [事件](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L3-L11) · [图定义](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L121-L123)

## 出土、双击和仇恨

- 空闲带隐形标签，有新战斗目标才转 `taunt` 播破土。入态时长严格超过 0.75 秒并且 `TryAttack()` 成功，才转 `attack_pre`；战斗组件检查可用目标、冷却、忙碌和距离。若 `taunt` 收到动画完成且当时没有战斗目标，转收招。前摇入态 `StartAttack` 开冷却，动画结束转攻击。 [出土和前摇](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L29-L73) · [起手冷却](../../../raw/current/scripts/components/combat.lua#L763-L768) · [起手判定](../../../raw/current/scripts/components/combat.lua#L772-L795) [尝试](../../../raw/current/scripts/components/combat.lua#L829-L842)
- 第 7、17 帧各读取实时战斗目标，再无参 `DoAttack`。战斗模块在执行时检查命中，任一帧可能落空。每帧在调用后独立检查其调用前读取的对象，只有设过 `owner`、该对象仍以触手为目标且能锁定主人时，才对它尝试 `SetTarget(owner)`；逻辑未检查本次伤害是否成功。第 18 帧撤攻击标签。 [逐帧时间线](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L75-L96) · [仇恨转交](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L13-L25) · [无参目标与命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154)

## 留敌、收招与死亡

- 本体保敌回调恒真，战斗组件仍拦无效、离场或不可被其攻击的目标。攻击动画队列耗尽进 `attack_post`，该动画事件移除；生成时另排 9 秒直接移除。 `death` 事件播死亡并撤碰撞，图上没有掉落或死亡动画完毕移除处理，通用生命组件可排侵蚀。 [本体保敌](../../../raw/current/scripts/prefabs/shadowtentacle.lua#L8-L10) [构造时限](../../../raw/current/scripts/prefabs/shadowtentacle.lua#L48-L68) · [通用留敌](../../../raw/current/scripts/components/combat.lua#L315-L341) · [收招与死亡](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L90-L118) · [通用死亡](../../../raw/current/scripts/components/health.lua#L584-L603)
- 图安装通用冻结状态，事件表只有死亡和新战斗目标两个全局处理器。单有冻结状态定义并不会登记 `freeze` 全局事件。 [全局表](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L3-L11) [冻结状态装入](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L121-L123) · [共用冻结定义](../../../raw/current/scripts/stategraphs/commonstates.lua#L1343)

## 验证记录

Steam 26474873 静态回源，核图的实际装配、设敌起手、伤害尝试、仇恨和清理。未实测不同召唤落点的实际命中。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
