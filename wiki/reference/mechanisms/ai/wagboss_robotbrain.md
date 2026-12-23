---
title: "战争瓦器人行为树（wagboss_robotbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查友好配置的失控计时，以及敌对配置下的优先回中、远距试攻、追击和游荡。实际选招与命中由状态图执行。"
aliases: ["wagboss_robotbrain", "战争瓦器人 AI", "战争瓦器人怎么失控", "战争瓦器人远距试攻", "战争瓦器人追击", "战争瓦器人复位"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/wagboss_robotbrain.lua", "prefabs/wagboss_robot.lua", "stategraphs/SGwagboss_robot.lua", "entityscript.lua", "brain.lua", "behaviourtree.lua", "behaviours/leash.lua", "behaviours/wander.lua", "behaviours/chaseandattack.lua", "components/combat.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 战争瓦器人行为树（wagboss_robotbrain）

## 快速判断

- [[reference/prefabs/wagboss_robot|战争瓦器人]]在主模拟按友好或敌对配置设置同一 Brain 类，启动时依据 `hostile` 构建对应分支。停机把 Brain 设为 `nil`。赋新 Brain 时先停止旧实例，休眠等情况下延至恢复时再构建。[导入](../../../../raw/current/scripts/prefabs/wagboss_robot.lua#L34) [配置](../../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1212-L1254) [安装与休眠](../../../../raw/current/scripts/entityscript.lua#L1129-L1172) [启动](../../../../raw/current/scripts/brain.lua#L205-L218) [树入口](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L18-L32)
- 查开机后何时失控看[友好分支](#友好分支)。查先复位、试攻还是追击看[敌对分支](#敌对分支)。`combat.target` 的选取与保留来自宿主战斗回调，[[reference/stategraphs/SGwagboss_robot|状态图]]接收请求后负责选择技能、判定与清理。[目标回调](../../../../raw/current/scripts/prefabs/wagboss_robot.lua#L345-L425) [选招](../../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L413-L477)
- 两棵树共用 `GetHome`，机体当前在竞技场内才返回场心，检查场地范围时不要求屏障升起。离场后 `Leash` 找不到家点会失败，`Wander` 仍可尝试当前点附近的移动。[取家点](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L9-L16) [Leash 无家点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) [Wander 取路径](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 关键流程

### 友好分支

- 友好树的根优先节点省略周期参数，使用默认的 1 秒重选周期。两次重选之间，已经选中且仍在运行的分支可继续接受访问。[友好树](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L65-L93) [默认周期](../../../../raw/current/scripts/behaviourtree.lua#L533-L539) [运行中访问](../../../../raw/current/scripts/behaviourtree.lua#L626-L629)
- 失控序列与 `Wander` 并行访问。序列先等 SG 无 `busy`，随后开始比较两条并行等待：世界跟踪器已记永久击败或机体当前不在升屏障的竞技场内，或者从进入此等待开始经过 14 秒。任一成功就发 `losecontrol`。14 秒从等待节点首次访问起算，与拉杆触发的时刻可不同。[友好树](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L65-L93) [计时节点](../../../../raw/current/scripts/behaviourtree.lua#L283-L299) [序列推进](../../../../raw/current/scripts/behaviourtree.lua#L319-L347) [任一成功](../../../../raw/current/scripts/behaviourtree.lua#L661-L695)
- 游荡的家点距离参数为 6，步行／等待参数为 3／2.5 秒。若第一道忙碌门通过后、发请求时 SG 又变忙，状态图会把失控请求留到 `idle`。失控段转敌对时重设 Brain，原友好序列随之停止。[游荡参数](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L85-L90) [转移与延后](../../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L489-L495) [空闲接收](../../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L714-L724) [重设时点](../../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L922-L941) [停止树](../../../../raw/current/scripts/brain.lua#L245-L259)

### 敌对分支

敌对树的根优先节点和两处内层优先节点都传 0.5 秒作为重评周期。期间已选且仍在运行的分支可以继续访问，周期用于整轮重新选择。[建树](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L18-L63) [调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L629)

| 优先顺序 | 条件、动作与退让 |
|---|---|
| 1. `shouldreset` | `Leash(GetHome, 0.2, 0.2)` 先尝试回中。重评时若到场心距离小于 0.2 单位，或取不到家点，`Leash` 失败，后续动作重取家点，存在就瞬移到中心，再发 `deactivate`。无家点也会发关机请求。该分支在跳跃门之前。[复位分支](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L22-L42) [接近条件](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) [优先节点重评](../../../../raw/current/scripts/behaviourtree.lua#L596-L629) |
| 2. 并行试攻与追击 | 非 `jumping` 才进入。靠前的条件节点在有目标且攻击冷却结束时，临时设 `ignorehitrange = true` 调 `TryAttack()`，随即设回 `false`；返回 `false` 让本节点保持 RUNNING。之后的 `ChaseAndAttack(inst)` 使用当前战斗目标移动／试攻。追击返回失败或经 `FailIfSuccessDecorator` 将成功转为失败时，并行分支失败，允许优先节点往下选择。[并行分支](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L38-L54) [等待节点状态](../../../../raw/current/scripts/behaviourtree.lua#L242-L253) [追击目标与试攻](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L63) [移动接入](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L102) [装饰器](../../../../raw/current/scripts/behaviourtree.lua#L410-L423) [并行失败](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) |
| 3. 回中与游荡 | 同样限非跳跃。先尝试 `Leash(GetHome, 6, 2)`，家点存在时进入／退出门槛各自判定。再降到 `Wander(GetHome, 4)`，步行／等待参数为 3／2.5 秒。[顺序及参数](../../../../raw/current/scripts/brains/wagboss_robotbrain.lua#L38-L63) [两道距离门槛](../../../../raw/current/scripts/behaviours/leash.lua#L35-L60) |

## 常见陷阱与限制

- **远距试攻是一次请求。** 距离开关放宽 `combat:CanAttack` 的距离门，攻击目标、冷却和状态限制仍由战斗组件判断；已在 `attack` 状态可直接返回成功，未必会再发 `doattack`。若发出事件，图内会用技能资格、冷却和本次目标进行选招，范围伤害另在相应执行帧判定。[战斗组件](../../../../raw/current/scripts/components/combat.lua#L776-L795) [事件入口](../../../../raw/current/scripts/components/combat.lua#L829-L840) [图内选招](../../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L413-L456)
- **复位信号来自宿主。** 清醒且已启动的场内机体收到 `doreset` 会置 `shouldreset`，由上述敌对分支处理；满足休眠条件时，宿主能直接执行离屏复位，场地回合如何结束由[[reference/stategraphs/SGwagboss_robot#启动失控与复位|关机状态链]]决定。[睡眠与复位](../../../../raw/current/scripts/prefabs/wagboss_robot.lua#L488-L549)

## 验证记录

- 2026-11-22 源码审阅（Steam build 26474873）。核对宿主安装／启停、行为节点的优先级、返回状态和实际 SG 事件。
- 未测场地绕障、行为唤醒的逐 tick 时序、其他模组改写 BT 的顺序。未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：ChaseAndAttack(self.inst) 不传 walk；chaseandattack.lua 仅第 6 参可函数求值，nil 时旧义保留；引文 84-102 所含改行不影响“使用当前战斗目标移动／试攻”。combat 的改动不在引用 776-840。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
