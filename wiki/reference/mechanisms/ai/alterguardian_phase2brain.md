---
title: "天体英雄第二阶段行为树（alterguardian_phase2brain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "旋转期间停评主树。其余时间先追当前战斗目标，再尝试面向近玩家，最后绕出生点游荡。"
aliases: ["alterguardian_phase2brain", "天体英雄二阶段 AI", "天体英雄二阶段追击", "天体英雄旋转期间追击"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/alterguardian_phase2brain.lua", "prefabs/alterguardian_phase2.lua", "stategraphs/SGalterguardian_phase2.lua", "behaviours/chaseandattack.lua", "behaviours/faceentity.lua", "behaviourtree.lua", "brain.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄第二阶段行为树（alterguardian_phase2brain）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#注册与构造|普通第二阶段]]的主模拟安装本 Brain，启动后记录 `spawnpoint`。本树决定是否继续追击和面对玩家。距离、地面类型与冷却对下一招的影响，由[[reference/stategraphs/SGalterguardian_phase2|二阶段状态图]]接到 `doattack` 后计算。[加载](../../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L33) [安装](../../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L356-L371) [树与出生点](../../../../raw/current/scripts/brains/alterguardian_phase2brain.lua#L19-L47) [启动回调](../../../../raw/current/scripts/brain.lua#L205-L218) [选招](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L16-L36)

## 关键流程

| 顺序 | 判定与动作 | 让位／重评 |
|---|---|---|
| 外层 `WhileNode` | SG 带 `spin` 时不访问下面三个节点。 | 内外优先节点都配置 0.25 秒重评周期。旋转标签消失后主树重新获得决策机会。[建树](../../../../raw/current/scripts/brains/alterguardian_phase2brain.lua#L23-L41) [重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L635) [条件包装](../../../../raw/current/scripts/behaviourtree.lua#L768-L777) |
| `ChaseAndAttack` | 使用当前战斗目标，按目标位置移动或停步，向战斗组件试攻。参数为最长追击 60 秒，放弃距离 40。 | 距离大于等于 40，或已起算的追击时间严格超过 60 秒时 `GiveUp`。命中或失手事件可重置起算标记，下一次试攻失败时才重新开始计时。[参数](../../../../raw/current/scripts/brains/alterguardian_phase2brain.lua#L23-L29) [追击节点与事件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L6-L52) [移动、尝试与放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L55-L118) |
| `FaceEntity` | 在旋转范围 18 内找最近的玩家候选，`notarget` 对象不能作为候选。 | 目标有效、仍无 `notarget` 且通过 21 距离检查时留在朝向分支。状态带 `canrotate` 才真正转向。[面向回调](../../../../raw/current/scripts/brains/alterguardian_phase2brain.lua#L8-L17) [朝向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54) [旋转范围](../../../../raw/current/scripts/tuning.lua#L6190-L6192) |
| `Wander` | 用 `spawnpoint` 作中心，传入目标距离的两倍，即默认 60。 | 前序节点让位后才会进入。[建树与出生点](../../../../raw/current/scripts/brains/alterguardian_phase2brain.lua#L19-L45) [目标距离](../../../../raw/current/scripts/tuning.lua#L6200-L6201) |

## 验证记录

- Steam build 26474873 静态核对第二阶段独立装配、旋转门、追击重置与面向让位条件。未运行游戏，未测水上追击路径。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
