---
title: "天体后裔行为树（alterguardian_phase4_lunarriftbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "非腾空、非死亡时并行试远程攻击与追击，失败后游荡。试攻临时放开战斗距离检查，实际出招和命中继续由状态图处理。"
aliases: ["alterguardian_phase4_lunarriftbrain", "天体后裔 AI", "天体后裔远程试攻", "天体后裔追击", "天体后裔怎么拉仇恨"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/alterguardian_phase4_lunarriftbrain.lua", "prefabs/alterguardian_phase4_lunarrift.lua", "stategraphs/SGalterguardian_phase4_lunarrift.lua", "components/combat.lua", "behaviours/chaseandattack.lua", "behaviourtree.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体后裔行为树（alterguardian_phase4_lunarriftbrain）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#注册与构造|天体后裔]]的主模拟装入本 Brain。已有目标由宿主 `combat` 回调更新，Brain 负责在适当状态提交试攻或追击。[[reference/stategraphs/SGalterguardian_phase4_lunarrift|后裔状态图]]负责按血量档位、冷却和连段计数选招。[导入](../../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L77) [安装](../../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L1085-L1086) [仇恨回调](../../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L561-L695) [状态选招](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L5-L49)

## 关键流程

| 顺序 | 候选与动作 | 让位及副作用 |
|---|---|---|
| 外层 `WhileNode` | 当前 SG 带 `jumping` 或 `dead` 时暂停内层。根节点与内层优先节点的配置周期均为 0.5 秒。 | 外层在再次访问时复查 SG 状态标签。[建树](../../../../raw/current/scripts/brains/alterguardian_phase4_lunarriftbrain.lua#L16-L39) [节点语义](../../../../raw/current/scripts/behaviourtree.lua#L582-L635) [条件包装](../../../../raw/current/scripts/behaviourtree.lua#L768-L777) |
| 并行试攻／追击 | 第一子节点检测有目标且无攻击冷却，短暂置 `ignorehitrange` 调用 `TryAttack`，随后立即清掉该开关。回调固定返回假，让 `ConditionWaitNode` 保持 `RUNNING`。第二子节点 `ChaseAndAttack` 仍处理走位、追击与试攻。 | `TryAttack` 仍检查目标、冷却和状态门禁，已在攻击态时可直接返回真。追击成功由装饰节点改成 `FAILED`，追击失败也会令并行节点让位。[并行构造](../../../../raw/current/scripts/brains/alterguardian_phase4_lunarriftbrain.lua#L23-L35) [TryAttack 与距离判定](../../../../raw/current/scripts/components/combat.lua#L780-L795) [事件请求](../../../../raw/current/scripts/components/combat.lua#L829-L843) [等待节点](../../../../raw/current/scripts/behaviourtree.lua#L242-L259) [装饰节点](../../../../raw/current/scripts/behaviourtree.lua#L411-L424) [并行失败](../../../../raw/current/scripts/behaviourtree.lua#L661-L690) [追击实现](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L118) |
| 后备 `Wander` | 并行分支让位后调用 `Wander`。本体在竞技场内时传入场地中心与半径 4，场外 `GetHome` 返回空。 | 这里检查本体是否在竞技场，战斗目标扫描则由 Prefab 另查是否升起屏障。[取游荡中心](../../../../raw/current/scripts/brains/alterguardian_phase4_lunarriftbrain.lua#L7-L14) [后备](../../../../raw/current/scripts/brains/alterguardian_phase4_lunarriftbrain.lua#L23-L39) [目标扫描门禁](../../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L561-L593) |

## 验证记录

- Steam build 26474873 静态核对宿主安装和并行试攻、追击、游荡门禁。后裔实际冲刺范围、帧与命中细节见状态图，未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：ChaseAndAttack(self.inst) 不传 walk；chaseandattack.lua L88 的 FunctionOrValue(nil) 与旧 not self.walk 等价，引文 36-118 仍成立；combat.lua 的改动（构造/ShareTarget/BattleCry/移除）不在引用的 780-843。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
