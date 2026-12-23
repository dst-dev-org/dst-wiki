---
title: "树精守卫行为树（leifbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
size_class: simple
summary: "查树精守卫如何优先尝试砍墙、追已有仇恨目标和无目标时徘徊，以及睡眠如何暂停决策。"
aliases: [leifbrain, 树精守卫行为树, 树精砍墙, 树精追击, 树精仇恨]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/leif.lua, brains/leifbrain.lua, brain.lua, behaviourtree.lua, entityscript.lua, behaviours/attackwall.lua, behaviours/chaseandattack.lua, behaviours/wander.lua, simutil.lua, components/combat.lua, components/combat_replica.lua, components/sleeper.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 树精守卫行为树（leifbrain）

## 快速判断

- 职责与适用：`leif`／`leif_sparse` 主模拟共用 `leifbrain`。工厂 `require` 取得类，`SetBrain` 绑定宿主后在允许启动时进入 `_Start_Internal()`。`OnStart()` 才装 `AttackWall → ChaseAndAttack → Wander` 优先树。[加载](../../../../raw/current/scripts/prefabs/leif.lua#L1)、[主模拟分界](../../../../raw/current/scripts/prefabs/leif.lua#L121-L125)、[装配](../../../../raw/current/scripts/prefabs/leif.lua#L195-L203)、[变体](../../../../raw/current/scripts/prefabs/leif.lua#L208-L217)、[启动门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1142)、[启动回调](../../../../raw/current/scripts/brain.lua#L206-L215)、[优先树](../../../../raw/current/scripts/brains/leifbrain.lua#L12-L21)
- 优先使用：查墙和追击条件看下表。查近战请求怎样变为一次真实攻击，见 [[reference/stategraphs/SGLeif#攻击命中与受击|SGLeif 的攻击链]]。目标怎样写入则见 [[reference/prefabs/leif#体型仇恨与安抚|树精守卫的仇恨与睡眠]]。
- 重要副作用：砍墙节点会先停移动再尝试攻击，没通过的尝试会让同轮优先检查继续到追击／徘徊。看到树精停步也可能是尚未真正挥击的请求阶段。[靠墙停步与结果](../../../../raw/current/scripts/behaviours/attackwall.lua#L23-L39)、[优先节点](../../../../raw/current/scripts/behaviourtree.lua#L596-L623)、[请求返回](../../../../raw/current/scripts/components/combat.lua#L829-L842)
- 修改边界：`ChaseAndAttack` 在该树仅传宿主，没有额外找目标函数与距离、时限或次数上限。睡眠组件仍可停 Brain、清现有目标并在唤醒时恢复决策。[节点参数](../../../../raw/current/scripts/brains/leifbrain.lua#L12-L21)、[通用节点参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10)、[睡眠](../../../../raw/current/scripts/components/sleeper.lua#L279-L306)、[唤醒](../../../../raw/current/scripts/components/sleeper.lua#L323-L334)

## 关键流程

| 入口／条件 | 决策与结果 | 边界和证据 |
|---|---|---|
| 根节点复评 | `PriorityNode` 传间隔 1 秒，默认带启动散布。在完整复评里按声明顺序访问，首个 `SUCCESS` 或 `RUNNING` 优先。节点返回 `FAILED` 便让后面的节点试。复评间的访问可继续运行已选的 `RUNNING` 子节点。 | 1 秒是根节点的复评参数，调度还看行为树的睡眠时间。节点可请求更短的间隔，运行的分支结束也可清上次复评时刻。[声明](../../../../raw/current/scripts/brains/leifbrain.lua#L12-L21)、[周期](../../../../raw/current/scripts/behaviourtree.lua#L533-L557)、[复评与继续](../../../../raw/current/scripts/behaviourtree.lua#L582-L634)、[取树内睡眠时长](../../../../raw/current/scripts/behaviourtree.lua#L97-L137)、[Brain 调度](../../../../raw/current/scripts/brain.lua#L134-L155) |
| `AttackWall` | `READY` 时以自己为中心找 `wall`，半径 `1.5 + 自身物理半径`，候选在正前方角差严格 `< 30°` 且过 `combat:CanTarget`。找到则短暂进入 `RUNNING` 并停移动，同次访问验证候选仍有效、未死，再直接 `TryAttack(墙)`。 | 无候选或失败尝试返回 `FAILED`；尝试返回真则标 `SUCCESS`，可能只是仍带 `attack` 或已发出攻击请求。节点显式传墙，未通过 `SetTarget` 换掉当前追击目标。[找墙与提交](../../../../raw/current/scripts/behaviours/attackwall.lua#L10-L40)、[可见性](../../../../raw/current/scripts/simutil.lua#L31-L38)、[可选目标](../../../../raw/current/scripts/components/combat_replica.lua#L311-L323)、[攻击请求](../../../../raw/current/scripts/components/combat.lua#L829-L842) |
| `ChaseAndAttack` | `READY` 时验证当前 `combat.target`。有目标才开启追击，否则 `FAILED`。运行中每次重新读取当前目标，用 `locomotor` 接近，合适时停止移动和转向，然后尝试 `TryAttack()`。失效或清空目标会收束为 `FAILED`，发现目标已死会收束为 `SUCCESS`，两支都停止移动。 | 现成目标可由受击或外部建议写入。通用节点的距离、时限和攻击次数判断需要相应参数；本树使用默认参数，此处没有该节点级追击上限。战斗组件仍会跟踪目标离场或移除。[验证与继续](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64)、[移动和尝试](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L101)、[放弃门禁](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L117)、[组件目标跟踪](../../../../raw/current/scripts/components/combat.lua#L350-L362) |
| `Wander` | 前两节点未接管时做默认等待与漫步。树精没有传给节点一个固定家点。节点会从当前位置寻找可走偏移，找不到时尝试朝向选中的方向移动。 | 默认等待为 `1 + random()*3` 秒，行走时段为 `2 + random()*3` 秒，尝试行走偏移的半径为 12；是每次漫步的选点半径。移动受 `locomotor` 的实际状态影响。[默认参数](../../../../raw/current/scripts/behaviours/wander.lua#L8-L34)、[等待与行走交替](../../../../raw/current/scripts/behaviours/wander.lua#L43-L67)、[家点条件](../../../../raw/current/scripts/behaviours/wander.lua#L86-L119)、[偏移选择](../../../../raw/current/scripts/behaviours/wander.lua#L121-L166)、[移动与等待](../../../../raw/current/scripts/behaviours/wander.lua#L182-L199) |

## 常见陷阱与限制

- **砍墙优先只描述候选与动作请求。** 墙在角度和距离门禁内时会被先尝试，即使没有 `combat.target`；尝试会受冷却、状态和可攻击性等检查制约。需要判断实际哪一击命中，应看 SG 时间轴和 `DoAttack` 的目标重新检查。[砍墙](../../../../raw/current/scripts/behaviours/attackwall.lua#L12-L39)、[尝试门禁](../../../../raw/current/scripts/components/combat.lua#L780-L795)、[结算复查](../../../../raw/current/scripts/components/combat.lua#L1120-L1129)、[落空分支](../../../../raw/current/scripts/components/combat.lua#L1147-L1154)、[[reference/stategraphs/SGLeif#攻击命中与受击|状态图攻击链]]

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验宿主启动、优先节点复评、砍墙与追击的目标及反馈、默认徘徊和睡眠停启。
- 未覆盖：实际路径选择、角度与视野在游戏内的表现及墙体与敌人在同帧变化的复现。
- 游戏运行：未运行。

另见 [[reference/prefabs/leif|树精守卫 Prefab]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
