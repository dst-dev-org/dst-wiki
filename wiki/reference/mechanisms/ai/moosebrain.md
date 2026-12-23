---
title: "麋鹿鹅行为树（moosebrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查麋鹿鹅何时优先离场、回到落点或追击，产卵条件何时检查，以及转向和游荡如何取目标。"
aliases: ["moosebrain", "麋鹿鹅行为树", "麋鹿鹅离季行为", "麋鹿鹅追击", "麋鹿鹅产卵条件"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/moosebrain.lua, prefabs/moose.lua, stategraphs/SGmoose.lua, components/moosespawner.lua, components/entitytracker.lua, components/timer.lua, entityscript.lua, brain.lua, behaviourtree.lua, behaviours/doaction.lua, behaviours/leash.lua, behaviours/chaseandattack.lua, behaviours/faceentity.lua, behaviours/wander.lua, components/combat.lua, components/locomotor.lua, simutil.lua, stategraph.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅行为树（moosebrain）

## 快速判断

- [[reference/prefabs/moose|成年麋鹿鹅]] 加载 `brains/moosebrain`，主模拟装完组件与 `SGmoose` 后调用 `SetBrain`。`SetBrain` 会考虑休眠、进入 limbo 等条件；Brain 真正启动时才调用 `OnStart` 构造行为树，然后记录 `spawnpoint`。[加载](../../../../raw/current/scripts/prefabs/moose.lua#L22)、[主模拟分界](../../../../raw/current/scripts/prefabs/moose.lua#L180-L190)、[安装](../../../../raw/current/scripts/prefabs/moose.lua#L282-L289)、[安装与启用](../../../../raw/current/scripts/entityscript.lua#L1129-L1172)、[启动顺序](../../../../raw/current/scripts/brain.lua#L206-L225)、[建树和记录](../../../../raw/current/scripts/brains/moosebrain.lua#L40-L65)
- 该树以 1 秒参数重评分支优先级，依次是离场、落点回拉、追击、产卵、面向、游荡。有效攻击、生成蛋与飞离移除由动作消费者处理，见 [[reference/stategraphs/SGmoose#产卵天气与飞行|SGmoose]]。[根节点](../../../../raw/current/scripts/brains/moosebrain.lua#L40-L58)、[重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L629)、[动作消费](../../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L23)

## 离场、回拉与追击

| 优先级／节点 | 条件和数据 | 继续、失败与执行 |
|---|---|---|
| 1. `WhileNode` → `DoAction(GoHome)` | 外层检查 `shouldGoAway`。`DoAction` 就绪时再检查标记和 `combat.target == nil`，通过才返回无目标 `GOHOME` 缓冲动作。 | 有战斗目标时该候选失败，交后续分支。成功发起的动作会经 locomotor 进入 `flyaway`，若实体已休眠，Prefab 的休眠回调另行决定直接移除。[候选及顺序](../../../../raw/current/scripts/brains/moosebrain.lua#L8-L13)、[While 与 DoAction](../../../../raw/current/scripts/brains/moosebrain.lua#L40-L49)、[条件组合](../../../../raw/current/scripts/behaviourtree.lua#L768-L777)、[节点提交](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L43)、[飞离映射](../../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L11)、[休眠离场](../../../../raw/current/scripts/prefabs/moose.lua#L85-L96) |
| 2. `Leash` | 建树时把当时的 `landpoint` 值传给节点。坐标存在且距离达到 25 时起步，运行后走向该点，距离不超过 3 时完成。 | 建树时没有 `landpoint` 则节点没有原点，直接失败。`glide` 退出才写落点；建树后写入不会补给该节点，后续重启建树才再次取值。[构造](../../../../raw/current/scripts/brains/moosebrain.lua#L40-L58)、[回拉门槛](../../../../raw/current/scripts/behaviours/leash.lua#L1-L29)、[距离检查](../../../../raw/current/scripts/behaviours/leash.lua#L35-L61)、[滑翔写入](../../../../raw/current/scripts/stategraphs/SGmoose.lua#L302-L313) |
| 3. `ChaseAndAttack` | 使用当前 `combat.target`。就绪时验证目标；没有目标则失败。注册时只传宿主，所以无此节点独有的补选回调、时限、放弃距离或次数上限。 | 运行时无目标／目标无效则失败并停步；目标死亡则完成并清目标。其他时候按位置追敌、尝试 `TryAttack`。Prefab 的索敌和保留门禁见 [[reference/prefabs/moose#关联机制导航|成年体战斗配置]]。[调用](../../../../raw/current/scripts/brains/moosebrain.lua#L47-L51)、[节点参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L19)、[启动与目标变化](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64)、[追击与可选限额](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L120)、[攻击事件](../../../../raw/current/scripts/components/combat.lua#L829-L843) |

每次完整重评按顺序试，先取得 `RUNNING` 或 `SUCCESS` 的本树分支占用本轮选择，较低优先节点重置。两次完整重评之间，当前 `RUNNING` 的分支仍可继续更新。`DoAction` 在 `READY` 取候选，有动作就交 locomotor 并进入 `RUNNING`，行动回调或动作失效再推动状态变化。节点拿到动作时，产卵或飞离的状态时间线尚未结算。[根节点](../../../../raw/current/scripts/behaviourtree.lua#L533-L539)、[选择与继续](../../../../raw/current/scripts/behaviourtree.lua#L582-L638)、[DoAction 的状态](../../../../raw/current/scripts/behaviours/doaction.lua#L11-L56)、[无位置动作交实体](../../../../raw/current/scripts/components/locomotor.lua#L1066-L1083)、[实体转交状态图](../../../../raw/current/scripts/entityscript.lua#L1657-L1684)、[状态图按动作选状态](../../../../raw/current/scripts/stategraph.lua#L430-L439)

## 产卵、面向与游荡

| 优先级／节点 | 条件和数据 | 继续、失败与执行 |
|---|---|---|
| 4. `DoAction(LayEgg)` | `WantsToLayEgg` 为真且 `entitytracker` 查不到 `egg`。软生成的计时到期只翻产卵意愿，回调本身不创建蛋。 | 候选进入 `layegg2` 后由状态图在第 50 帧创建并登记蛋；产卵状态仍保留意愿标记，追踪项在蛋实体被移除时清空。孵化只让原蛋实体变为空巢，详见 [[reference/prefabs/moose-egg#孵化锤击与空巢|卵巢]]。[计时启动](../../../../raw/current/scripts/components/moosespawner.lua#L51-L62)、[计时器提交到期事件](../../../../raw/current/scripts/components/timer.lua#L31-L44)、[置意愿](../../../../raw/current/scripts/prefabs/moose.lua#L124-L131)、[候选门禁](../../../../raw/current/scripts/brains/moosebrain.lua#L29-L34)、[产卵执行](../../../../raw/current/scripts/stategraphs/SGmoose.lua#L382-L420)、[追踪清理](../../../../raw/current/scripts/components/entitytracker.lua#L20-L37) |
| 5. `FaceEntity` | 非 `busy` 时获取 15 范围内最近的活玩家，然后检查这个候选是否无 `notarget`。继续时要求候选有效、距离在 20 以内、成年体自身无 `notarget` 且非 `busy`。 | 获取目标时停步，有 `canrotate` 状态标签才真正面向。获取时先取最近再筛标签，最近的被排除时这次未继续找次近者。[取候选与保留](../../../../raw/current/scripts/brains/moosebrain.lua#L15-L27)、[最近玩家查询](../../../../raw/current/scripts/simutil.lua#L64-L89)、[实际转向](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55) |
| 6. `Wander` | `landpoint` 以函数传入，访问时读取当下值，最大距离参数为 15。初始化记录的 `spawnpoint` 没进入这条取点路径。 | 游荡交替等候、选新方向与移动。只有实际读到落点才有据此计算的回拉距离。[原版参数](../../../../raw/current/scripts/brains/moosebrain.lua#L53-L63)、[走停流程](../../../../raw/current/scripts/behaviours/wander.lua#L43-L70)、[动态取点](../../../../raw/current/scripts/behaviours/wander.lua#L86-L103) |

## 验证记录

- 2026-11-22 按 Steam build 26474873 静态核对实际安装、启动与重评、六条决策分支、位置读取时机和实际动作分派。未覆盖引擎休眠唤醒调度的实际帧序或模组注入行为。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
