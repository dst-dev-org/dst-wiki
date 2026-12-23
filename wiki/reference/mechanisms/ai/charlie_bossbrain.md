---
title: "藏影女王行为树（charlie_bossbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查藏影女王何时追打已有目标、无目标时如何围绕出生锚游荡，以及出生锚如何影响复位和死亡交接。"
aliases: ["charlie_bossbrain", "藏影女王行为树", "藏影女王追敌", "藏影女王游荡", "藏影女王出生锚"]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: ["brains/charlie_bossbrain.lua", "brain.lua", "behaviourtree.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua", "components/knownlocations.lua", "components/combat.lua", "entityscript.lua", "prefabs/charlie_boss.lua", "prefabs/charlie_boss_trial.lua", "stategraphs/SGcharlie_boss.lua", "stategraphs/commonstates.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 藏影女王行为树（charlie_bossbrain）

## 快速判断

- [[reference/prefabs/charlie_boss|藏影女王]]在主模拟用 `SetBrain` 安装 `brains/charlie_bossbrain.lua` 返回的 `CharlieBossBrain`。行为树优先使用已有战斗目标，找不到可追打的目标时走围绕出生锚的游荡。完整招式由[[reference/stategraphs/SGcharlie_boss|藏影女王状态图]]执行。[导入](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L42-L43) [主模拟分界](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L937-L956) [安装](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L994-L1000) [树和锚](../../../../raw/current/scripts/brains/charlie_bossbrain.lua#L4-L25)
- `SetBrain` 记录工厂，睡眠待定、已休眠或在 limbo 时暂不实例化行为树。启动时先构造树并加入可用的调度，再记录出生锚。恐怖猎手的避光和跳扑门禁见[[reference/mechanisms/ai/stage-performers-brains#恐怖猎手避火炬和寻路|恐怖猎手避火炬和寻路]]。[设置和启用门](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) [启动顺序](../../../../raw/current/scripts/brain.lua#L205-L225) [出生锚回调](../../../../raw/current/scripts/brains/charlie_bossbrain.lua#L21-L25)

## 关键流程

| 节点或时点 | 条件、动作与结束 | 证据 |
|---|---|---|
| `PriorityNode(…, 0.25)` | 优先列表先测 `ChaseAndAttack(self.inst)`，其次 `Wander(self.inst, GetHome, 8)`。周期参数为 0.25 秒，完整重评时选择首个成功或运行中的分支，间隔内仍可访问已选的运行节点。 | [树定义](../../../../raw/current/scripts/brains/charlie_bossbrain.lua#L12-L19) [优先重评](../../../../raw/current/scripts/behaviourtree.lua#L533-L539) [访问顺序](../../../../raw/current/scripts/behaviourtree.lua#L582-L636) |
| `ChaseAndAttack(self.inst)` | READY 时校验 combat 目标，有目标才喊战并进入 RUNNING。树未传自行选敌函数、追击时长、脱离距离或次数上限。RUNNING 时目标不存在或无效使节点失败，目标已死使节点成功，两者均清目标并停止移动。有效目标会按距离推进或停止移动，适时调用 `TryAttack`。节点在 `longattack` 状态跳过这组移动／攻击处理。 | [构造和开始](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L53) [运行分支](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L55-L118) |
| 从追打到状态图 | `TryAttack` 若已在带 `attack` 标签的状态先返回成功。新一击在 combat 通过范围、冷却等条件后发 `doattack`。图随后检查自身是否活着、是否忙及是否要用咆哮替代本次攻击。即使追打节点给 locomotor 发追赶意图，图只用通用走路状态。 | [战斗门和事件](../../../../raw/current/scripts/components/combat.lua#L780-L795) [TryAttack](../../../../raw/current/scripts/components/combat.lua#L829-L843) [图入口](../../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L8-L29) [图事件](../../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L39-L74) [移动映射](../../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407) |
| `Wander(self.inst, GetHome, 8)` | 没有更高优先级分支占用时，节点先停下并进入等待，再选游荡方向。每次读取 `knownlocations.spawnpoint`。超过 8 单位后，下次选择方向时直接回锚。普通找路的默认偏移探测距离仍为 12。 | [锚回调和参数](../../../../raw/current/scripts/brains/charlie_bossbrain.lua#L8-L19) [默认值与运行](../../../../raw/current/scripts/behaviours/wander.lua#L8-L69) [回锚和找路](../../../../raw/current/scripts/behaviours/wander.lua#L86-L159) |

## 常见陷阱与限制

- `spawnpoint` 取 Brain 首次实际初始化时的位置，`RememberLocation(..., true)` 保留先前记录，`knownlocations` 也有自身的序列化和加载入口。复位和死亡交接共用此锚。布置生成坐标应核对 Brain 启动时机。原版试炼先给新首领设置坐标，再命令进 `spawn`，图与复位另保留缺锚时的竞技场中心分支。[初始化记录](../../../../raw/current/scripts/brains/charlie_bossbrain.lua#L21-L25) [已记录锚及持久化](../../../../raw/current/scripts/components/knownlocations.lua#L29-L72) [摆放和进场](../../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L108-L112) [明确入态](../../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L175-L180) [复位](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L458-L474) [交接落点](../../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1189-L1209)
- Prefab 的定期重选负责提交新候选。受击、远程格挡和复合投射物偏转可用 `TryAggro` 尝试设置目标，起身循环还会尝试直接设置近身玩家为目标。`KeepTargetFn` 只判断现有目标能否保留，女王在场内时要求目标也在场内，在场外时按失仇距离检查。游荡节点的 8 单位只用于回锚。[重选与接线](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L119-L170) [重选配置](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L960-L968) [留敌与受击](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L174-L204) [格挡尝试](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L254-L258) [复合投射物](../../../../raw/current/scripts/prefabs/charlie_boss.lua#L309-L317) [进场尝试](../../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L279-L287) [现有目标消费](../../../../raw/current/scripts/components/combat.lua#L309-L343) [游荡距离](../../../../raw/current/scripts/behaviours/wander.lua#L86-L119)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核对实际装配、启动与锚点、节点的选择和结束条件、combat 与图的行为接线。
- 未覆盖：引擎寻路结果、模组重启调度及联机运行。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
