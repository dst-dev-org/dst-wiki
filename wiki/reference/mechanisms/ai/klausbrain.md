---
title: "克劳斯行为树（klausbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查克劳斯尚未狂暴且在册随从少于两只时的狂暴请求、脱链后的扑咬请求，以及追击让位后的返袋和脱战恢复。"
aliases: [klausbrain, 克劳斯行为树, 克劳斯 AI, 克劳斯失鹿狂暴, 克劳斯返袋, 克劳斯脱战回血]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:27519578"
sources: [brains/klausbrain.lua, prefabs/klaus.lua, prefabs/klaus_sack.lua, stategraphs/SGklaus.lua, brain.lua, entityscript.lua, behaviourtree.lua, behaviours/chaseandattack.lua, behaviours/wander.lua, components/knownlocations.lua, components/commander.lua, components/health.lua, components/combat.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 克劳斯行为树（klausbrain）

## 快速判断

- [[reference/prefabs/klaus|克劳斯活体]]在主模拟装 `brains/klausbrain`。`EntityScript:SetBrain` 在具备启动条件时实例化并启动，Brain 的 `OnStart` 构造 BT，`OnInitializationComplete` 补归位点。动作事件的门禁、延迟与结果进入[[reference/stategraphs/SGklaus|克劳斯状态图]]。 [宿主加载](../../../../raw/current/scripts/prefabs/klaus.lua#L32) · [主模拟安装](../../../../raw/current/scripts/prefabs/klaus.lua#L527-L533) · [安装点](../../../../raw/current/scripts/prefabs/klaus.lua#L608-L609) · [启动与停用](../../../../raw/current/scripts/entityscript.lua#L1129-L1169) · [Brain 初始化](../../../../raw/current/scripts/brain.lua#L205-L218)
- 尚未狂暴且在册随从少于两只时，最先请求狂暴。接下来依次考虑脱链扑咬、追敌、游荡与脱战计时。半血求援由 Prefab 的血量回调请求。 [决策树](../../../../raw/current/scripts/brains/klausbrain.lua#L14-L42) · [半血回调](../../../../raw/current/scripts/prefabs/klaus.lua#L237-L241) · [血量触发装配](../../../../raw/current/scripts/prefabs/klaus.lua#L567-L572)

## 关键流程

根节点 `PriorityNode` 的周期参数是 0.5 秒，每次完整重评选首个 `SUCCESS` 或 `RUNNING` 分支，周期之间可续跑当前仍 `RUNNING` 的分支。两个请求分支用 `WhileNode` 包住条件和 `ActionNode`，条件通过时动作发出事件就返回成功，状态图仍可排队，或在接收时按自身门禁处理。 [树配置](../../../../raw/current/scripts/brains/klausbrain.lua#L25-L42) · [优先节点](../../../../raw/current/scripts/behaviourtree.lua#L533-L562) · [重评与续跑](../../../../raw/current/scripts/behaviourtree.lua#L582-L638) · [条件包装](../../../../raw/current/scripts/behaviourtree.lua#L771-L777) · [动作结果](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)

| 优先级条件 | 该分支执行 | 结果与边界 |
|---|---|---|
| 尚未狂暴且在册随从少于两只 | 发 `enrage`，优先于扑咬或追击。 | `GetNumSoldiers()` 无参时读取在册总数。原版召出的两名随从是宝石鹿。实际转场与放大由[[reference/stategraphs/SGklaus#求援与狂暴过渡|状态图过渡]]处理。 [门禁及派发](../../../../raw/current/scripts/brains/klausbrain.lua#L14-L29) · [无参计数](../../../../raw/current/scripts/components/commander.lua#L22-L33) · [原版造鹿](../../../../raw/current/scripts/prefabs/klaus.lua#L293-L319) · [事件处理](../../../../raw/current/scripts/stategraphs/SGklaus.lua#L166-L174) |
| 脱链、有 `combat.target` 且无 `chomp_cd` | 发 `chomp`，`HasTarget()` 只查目标字段是否为 `nil`。 | SG 可能先记待扑咬，决定执行时再调用 `FindChompTarget` 选玩家或回退当前战斗目标，进入扑咬状态才启动冷却。 [Brain 门禁](../../../../raw/current/scripts/brains/klausbrain.lua#L19-L31) · [目标字段](../../../../raw/current/scripts/components/combat.lua#L776-L778) · [忙碌处理](../../../../raw/current/scripts/stategraphs/SGklaus.lua#L159-L165) · [动态选敌](../../../../raw/current/scripts/prefabs/klaus.lua#L145-L161) · [入态冷却](../../../../raw/current/scripts/stategraphs/SGklaus.lua#L607-L619) |
| `ChaseAndAttack(inst)` | 初次访问先 `ValidateTarget`，有目标进 `RUNNING` 并尝试追击和 `TryAttack`。距离引导、命中及鹿号令由移动、战斗和状态图继续处理。 | 目标缺失或失效时失败，目标已死时成功，运行中两者均清目标并停移。本宿主未给通用节点独立的追击时长、距离或攻击次数上限。 [宿主调用](../../../../raw/current/scripts/brains/klausbrain.lua#L32) · [追击入口与状态](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) · [追击与退出](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L119) · [攻击请求](../../../../raw/current/scripts/components/combat.lua#L829-L843) |
| 前面的节点都让出时 | 并行运行 `Wander` 和 10 秒等待序列。等待从序列进入时起算，完成就执行 `SetEngaged(false)`。 | 优先级重评选择前面的分支时会重置此分支，下一次进入重新起算。原版 `Wander` 超过归位点距离参数 5 会将该点作为返回目标。 [并行配置](../../../../raw/current/scripts/brains/klausbrain.lua#L4) · [等待与游荡](../../../../raw/current/scripts/brains/klausbrain.lua#L33-L40) · [等待和序列](../../../../raw/current/scripts/behaviourtree.lua#L273-L336) · [重置后续分支](../../../../raw/current/scripts/behaviourtree.lua#L596-L619) · [返航门槛与移动](../../../../raw/current/scripts/behaviours/wander.lua#L86-L119) |

## 归位点与回血

- `OnInitializationComplete` 以自身位置补 `spawnpoint`，已有值时保留。赃物袋在生成活体并让它召鹿后覆盖该点为袋位置。归位时 `GetHomePos` 实时读取该键，留敌也用这个点。 [取点](../../../../raw/current/scripts/brains/klausbrain.lua#L10-L12) · [初始化](../../../../raw/current/scripts/brains/klausbrain.lua#L45-L49) · [禁止覆盖语义](../../../../raw/current/scripts/components/knownlocations.lua#L61-L72) · [袋覆盖](../../../../raw/current/scripts/prefabs/klaus_sack.lua#L115-L123) · [留敌](../../../../raw/current/scripts/prefabs/klaus.lua#L118-L121)
- 构造末尾已调用 `SetEngaged(false)`，因此初始就启用每秒 25 点的回复并等待取得新目标。已经交战时，退到并行分支并等满 10 秒才会尝试切回。重新取得目标会停止回血、开 6 秒号令冷却并卸下这条监听。 [初始设置](../../../../raw/current/scripts/prefabs/klaus.lua#L626-L629) · [交战切换](../../../../raw/current/scripts/prefabs/klaus.lua#L243-L265) · [回血任务](../../../../raw/current/scripts/components/health.lua#L329-L346) · [回血常量](../../../../raw/current/scripts/tuning.lua#L710) · [号令冷却](../../../../raw/current/scripts/tuning.lua#L724)

## 验证记录

- 2026-11-22，Steam build `26474873`。核对主模拟安装、优先级、请求门禁、追击、返袋及脱战恢复。
- 未覆盖战斗失效的所有底层原因与多人环境下的实际重评时刻。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
