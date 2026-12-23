---
title: "天体英雄第三阶段行为树（alterguardian_phase3brain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "优先向可攻击目标试攻，再检查回出生点、近身避让、面向与原地等待。回位及闪避候选会写入状态图的受击判定记忆。"
aliases: ["alterguardian_phase3brain", "天体英雄三阶段 AI", "天体英雄三阶段回位", "天体英雄三阶段闪避", "天体英雄三阶段受击硬直"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/alterguardian_phase3brain.lua", "prefabs/alterguardian_phase3.lua", "stategraphs/SGalterguardian_phase3.lua", "behaviours/doaction.lua", "behaviours/runaway.lua", "behaviours/standandattack.lua", "behaviours/faceentity.lua", "behaviourtree.lua", "brain.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄第三阶段行为树（alterguardian_phase3brain）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#注册与构造|普通第三阶段]]主模拟安装本 Brain，启动树时记录出生点。行为层会改 `sg.mem.isdodging`，[[reference/stategraphs/SGalterguardian_phase3|三阶段状态图]]只在其未置位、仍在攻击冷却且空闲时允许自己的受击恢复跳过回调返回真。[宿主导入](../../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L70) [主模拟装配](../../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L397-L415) [启动回调](../../../../raw/current/scripts/brain.lua#L205-L218) [树与记位](../../../../raw/current/scripts/brains/alterguardian_phase3brain.lua#L59-L75) [SG 读记忆](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L9-L23)

## 关键流程

树的优先重评周期为 0.25 秒。优先节点在重评间隙可继续访问当前子节点，`WhileNode` 被访问时复查条件。[建树](../../../../raw/current/scripts/brains/alterguardian_phase3brain.lua#L59-L71) [重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L635) [条件包装](../../../../raw/current/scripts/behaviourtree.lua#L768-L777)

| 顺序 | 候选与动作 | 让位及副作用 |
|---|---|---|
| 尝试攻击 | `ShouldAttack` 先清 `isdodging`，然后要求已有目标、战斗可以攻击且不处在冷却，选 `StandAndAttack`。 | 节点使用当时的战斗目标并提交 `TryAttack`。招式条件和落点处理由状态图执行。[条件](../../../../raw/current/scripts/brains/alterguardian_phase3brain.lua#L33-L38) [攻击节点](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L79) [SG 选招](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L25-L47) |
| 回出生点 | 有 `spawnpoint` 且距离平方至少 144 时，先写 `isdodging = true` 再返回 `WALKTO`，由 `DoAction` 推给 `locomotor`。 | 距离未达门槛或未记录位置会清标记并无动作。`WALKTO` 已提交时，节点状态由后续动作成功／失败更新。[动作回调](../../../../raw/current/scripts/brains/alterguardian_phase3brain.lua#L9-L19) [节点提交](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L58) [调值](../../../../raw/current/scripts/tuning.lua#L6203-L6207) |
| 避让 | 没有 `runaway_blocker` 就先置 `isdodging`、再尝试 `RunAway`。附近 3 范围用 `_combat` 与 `character`／`monster`／`shadowminion` 筛对象，排除 `INLIMBO` 和 `playerghost`。 | 候选搜索不到对象时节点仍可失败，远离超过 5 可结束。状态图的攻击后回闲置会重启避让计时器，默认 1 秒，计时器存在时外层条件清标记。[条件与参数](../../../../raw/current/scripts/brains/alterguardian_phase3brain.lua#L40-L68) [实际搜寻、移动和结束](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L183) [计时器重启](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L294-L299) [调值](../../../../raw/current/scripts/tuning.lua#L6203-L6207) |
| 朝向、原地站立 | 先清 `isdodging`，优先用当前战斗目标，无目标才筛 14 内的最近玩家。排除 `notarget` 后交给 `FaceEntity`，维持距离 17。 | 当前目标失效或距离门禁不通过后可让位给 `StandStill`，状态带 `canrotate` 时才实际转向。[选取和维持](../../../../raw/current/scripts/brains/alterguardian_phase3brain.lua#L21-L31) [朝向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54) [默认攻击距离](../../../../raw/current/scripts/tuning.lua#L6208-L6212) |

## 验证记录

- Steam build 26474873 静态核对三阶段独立安装、优先级、回位及闪避门禁和记忆写入顺序。未游戏运行，未测受击恢复的连续命中帧。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
