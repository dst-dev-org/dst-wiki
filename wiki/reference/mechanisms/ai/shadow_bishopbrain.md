---
title: "暗影棋子行为树（shadow_bishopbrain、shadow_knightbrain、shadow_rookbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查暗影主教与战车的追击距离回差、骑士冷却时的撤离，以及三型游荡和休眠退场。"
aliases: [shadow_bishopbrain, shadow_knightbrain, shadow_rookbrain, 暗影棋子行为树, 暗影棋子仇恨, 暗影骑士后撤, 暗影棋子退场]
tags: [mechanism, ai, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [brains/shadow_bishopbrain.lua, brains/shadow_knightbrain.lua, brains/shadow_rookbrain.lua, prefabs/shadowchesspieces.lua, entityscript.lua, brain.lua, mainfunctions.lua, behaviourtree.lua, behaviours/chaseandattack.lua, behaviours/faceentity.lua, behaviours/runaway.lua, behaviours/wander.lua, components/combat.lua, stategraphs/SGshadow_chesspieces.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影棋子行为树（shadow_bishopbrain、shadow_knightbrain、shadow_rookbrain）

## 快速判断

- [[reference/prefabs/shadowchesspieces|三型暗影棋子]]在主模拟各装一个 Brain。主教和战车在有目标的冷却期按距离判断是否尝试追击，可在面向对象时等待嘲讽。骑士在冷却时可对现有敌人运行 `RunAway`。 [安装分界](../../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L379-L385) · [挂载点](../../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L433-L434) · [主教](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L26-L49) · [骑士](../../../../raw/current/scripts/brains/shadow_knightbrain.lua#L29-L40) · [战车](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L26-L49)
- 追击节点调用 `combat:TryAttack()`。已有 `attack` 状态标签时该函数直接返回 `true`，其余情况通过 `CanAttack` 才派发 `doattack`。公共图再处理起手门禁，随后由[[reference/stategraphs/SGshadow_bishop#三型攻击|各型状态图]]处理目标更新、命中和收招。 [追击节点](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L100) · [返回与派发](../../../../raw/current/scripts/components/combat.lua#L829-L842) · [图消费](../../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L109-L121)
- 三型最低优先级都是游荡并等退场。持续被选中的分支才累积本轮等待。实体进入休眠后，由 Prefab 的单独任务判断是否回收。 [游荡退场](#游荡退场与休眠回收)

## 关键流程

### 安装与选敌

| 加载模块 | 实际宿主 | 树的构造入口 |
|---|---|---|
| `brains/shadow_bishopbrain` | `shadow_bishop` | `Shadow_BishopBrain:OnStart` 建追击、面向兼嘲讽、游荡退场。 [实现](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L35-L60) |
| `brains/shadow_knightbrain` | `shadow_knight` | `Shadow_KnightBrain:OnStart` 建追击、后撤、面向、游荡退场。 [实现](../../../../raw/current/scripts/brains/shadow_knightbrain.lua#L33-L50) |
| `brains/shadow_rookbrain` | `shadow_rook` | `Shadow_RookBrain:OnStart` 建追击、面向兼嘲讽、游荡退场。 [实现](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L35-L60) |

共享工厂从 `brains[name]` 调用 `SetBrain`。引擎在实体非待入睡、未休眠且未进 Limbo 时实例化，未被停用才调用 `OnStart` 并装入 Brain 管理器。三树的 `PriorityNode` 周期参数均为 0.25 秒，完整重评由上至下选首个 `RUNNING` 或 `SUCCESS` 分支并重置后续分支。重评间隔内可以续跑当前正在运行的分支。`WhileNode` 的条件在访问时重查，失败令其并行分支失败。 [加载表](../../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L31-L36) · [安装与启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1141) · [OnStart 与调度](../../../../raw/current/scripts/brain.lua#L205-L234) · [根节点重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L633) · [并行规则](../../../../raw/current/scripts/behaviourtree.lua#L661-L688) · [WhileNode](../../../../raw/current/scripts/behaviourtree.lua#L771-L777)

主动索敌由 Prefab 的 `combat:SetRetargetFunction(3, retargetfn)` 提供。已有目标时，若它是 15 单位内的玩家，或 15 单位内没有活玩家，本轮保留原目标。无目标时直接搜索 20 单位范围，已有目标且未命中保留条件时也走同一搜索。找到最近且通过 `CanTarget` 的活玩家后请求强制设为目标。`ChaseAndAttack(inst, nil, 40)` 进入时复核现有目标，三型都没有给该节点传找新目标回调。40 是放弃追击的距离参数，节点会检查距离平方达到 `40²`。 [选敌与接线](../../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L78-L100) · [间隔](../../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L394-L396) · [距离配置](../../../../raw/current/scripts/tuning.lua#L1578-L1619) · [换敌分支](../../../../raw/current/scripts/components/combat.lua#L248-L268) · [节点参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) · [开始及失去目标](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64) · [放弃与停步](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L117)

### 各型优先级

主教和战车的 `_shouldchase` 保留上次 `ShouldChase` 的条件判值，初始为 `false`。无目标时这次判值也为真，随后 `ChaseAndAttack` 仍会验证目标，没有可用对象便进入 `FAILED`。 [主教初值与条件](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L8-L32) · [战车初值与条件](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L8-L32) · [追击执行门](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L52)

| 棋型 | 追击条件 | 追击让出后的决策 |
|---|---|---|
| 主教 | 无目标、冷却已结束，或当前目标不在距离阈值内时，尝试进入追击节点。冷却中以 `combat.attackrange` 为基准，`_shouldchase` 上次判真则加 0，判假则加 3。 | 并行 `FaceEntity` 与循环 `WaitNode(3)`。等待结束且仍 `idle` 才进入 `taunt`，面向失败会使这一并行分支失效。 [主教树](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L26-L58) |
| 骑士 | 无目标或冷却结束时优先尝试追击。 | 有战斗目标则先试 `RunAway`，节点看到有效目标在 5 单位内才开始，原追逐者拉开超过 7 时成功并停步。目标失效或找不到撤离角度也会停止。再下一层仅面向附近玩家。 [骑士树](../../../../raw/current/scripts/brains/shadow_knightbrain.lua#L7-L10) · [分支](../../../../raw/current/scripts/brains/shadow_knightbrain.lua#L29-L48) · [起跑条件](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L124) · [维持与停止](../../../../raw/current/scripts/behaviours/runaway.lua#L149-L182) |
| 战车 | 与主教使用同样的追击入口。冷却中以 `combat.attackrange` 为基准，`_shouldchase` 上次判真则减 2，判假则加 2。 | 同样面向并循环等 3 秒，执行嘲讽时检查 `idle`。 [战车树](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L26-L58) |

主教、战车的面向节点优先取当前战斗目标，没有目标才试找 8 单位内最近活玩家。骑士的面向节点直接找该范围的玩家。三型都在进入时排除 `notarget`，继续时要求对象有效、有生命组件且活着、无 `playerghost` 或 `notarget`，并仍在 15 单位内。节点接手时停步，状态具备 `canrotate` 才转身。 [主教回调](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L13-L24) · [骑士回调](../../../../raw/current/scripts/brains/shadow_knightbrain.lua#L16-L27) · [战车回调](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L13-L24) · [实际执行](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)

### 游荡退场与休眠回收

游荡分支将 `Wander` 与等待序列并行运行。序列首次进入后按默认 30 秒计时，结束时发 `despawn`。重评转入更优先分支会重置等待，回到游荡重新起算。仍活着时，SG 接此事件切 `despawn`，关持久化并走演出清理。 [三型分支](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L51-L58) · [骑士](../../../../raw/current/scripts/brains/shadow_knightbrain.lua#L41-L48) · [战车](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L51-L58) · [游荡运行](../../../../raw/current/scripts/behaviours/wander.lua#L43-L68) · [等待与序列](../../../../raw/current/scripts/behaviourtree.lua#L273-L335) · [重置](../../../../raw/current/scripts/behaviourtree.lua#L596-L619) · [时间](../../../../raw/current/scripts/tuning.lua#L1582) · [退场门](../../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L148-L156) [演出清理](../../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L381-L405)

实体休眠时引擎调用 Prefab 回调，随后停用 Brain 并休眠 SG。Prefab 独立计时达默认 30 秒后，复查仍休眠且存活才直接移除。唤醒时取消此计时，随后在合适条件下建立新的 Brain 并唤醒 SG。 [睡醒调度](../../../../raw/current/scripts/mainfunctions.lua#L696-L742) · [Brain 停用与重建](../../../../raw/current/scripts/entityscript.lua#L1145-L1169) · [Prefab 睡醒回调](../../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L318-L336)

## 常见陷阱与限制

- 主教和战车的追击回差用 `combat.attackrange` 字段，实际起手门禁的 `CalcAttackRangeSq` 另计目标物理半径。`TryAttack()` 遇已有 `attack` 状态标签会直接返回 `true`，跳过 `CanAttack` 与 `doattack` 派发。其余情况才检查攻击冷却、目标和状态等起手条件，符合才派发。 [主教条件](../../../../raw/current/scripts/brains/shadow_bishopbrain.lua#L26-L32) · [战车条件](../../../../raw/current/scripts/brains/shadow_rookbrain.lua#L26-L32) · [返回与派发](../../../../raw/current/scripts/components/combat.lua#L829-L842) · [实际起手门](../../../../raw/current/scripts/components/combat.lua#L780-L795) · [范围计算](../../../../raw/current/scripts/components/combat.lua#L1014-L1024)

## 验证记录

- 源码审阅：2026-11-22，`steam-buildid:26474873`。核验三型 Brain 的安装、优先级、目标和攻击请求，及游荡等待、休眠停树与回收的消费点。
- 未覆盖：地图地形对后撤路径与追击耗时的实测影响、运行时重评延迟的采样。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
