---
title: 裸鼹蝠行为树（molebatbrain）
created: 2026-11-22
updated: "2026-12-20"
type: mechanism
summary: 查裸鼹蝠的追击与冷却撤离、找丘清丘、打盹和地面食物门禁。
aliases: [molebatbrain, 裸鼹蝠行为树, 裸鼹蝠吃什么, 裸鼹蝠怎么找丘]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/molebat.lua, brains/molebatbrain.lua, behaviours/chaseandattack.lua, behaviours/runaway.lua, behaviours/faceentity.lua, behaviours/wander.lua, components/eater.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 裸鼹蝠行为树（molebatbrain）

## 快速判断

- [[reference/prefabs/molebat|裸鼹蝠]]主模拟挂 `molebatbrain`，根节点周期 0.25 秒。惊慌、电栏、地震和战斗优先，之后才找丘、回家、吃食或游荡。执行帧看[[reference/stategraphs/SGmolebat|状态图]]。[装配](../../../../raw/current/scripts/prefabs/molebat.lua#L282-L302) [根顺序](../../../../raw/current/scripts/brains/molebatbrain.lua#L136-L190)

## 关键流程

| 优先级或候选 | 门禁及结果 |
|---|---|
| 避险与战斗 | 普通惊慌、电围栏避险与地震 `Panic` 优先。已有敌人且可召时发 `summon`。有敌且攻击在冷却中时，可从当时战斗目标撤离，开始时目标须有效且严格在 5 内，距离严格大于 8 时结束。没有战斗目标或攻击不在冷却中时允许 `ChaseAndAttack`，参数为 10 秒、20 距离。[优先级](../../../../raw/current/scripts/brains/molebatbrain.lua#L121-L165) [追击参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) [追击终止](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115) [撤离发起](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L124) [撤离结束](../../../../raw/current/scripts/behaviours/runaway.lua#L152-L182) |
| 清丘、建丘及打盹 | 待清标志为真时先派 `BREAK`，若没有丘则直接取消标志。不忙、想睡且无丘时，先在 19 内找符合标签的现有丘。有就只追踪该实体，无则在距自身随机整数 4 至 7 的偏移搜索，找不到偏移便以自身位置派 `MAKEMOLEHILL`。想睡、不忙且已追踪丘时直接派 `TRAVEL`。[清理](../../../../raw/current/scripts/brains/molebatbrain.lua#L12-L21) [建丘](../../../../raw/current/scripts/brains/molebatbrain.lua#L23-L50) [睡眠动作](../../../../raw/current/scripts/brains/molebatbrain.lua#L52-L63) [优先级](../../../../raw/current/scripts/brains/molebatbrain.lua#L166-L178) |
| 回家与吃食 | 已知 `home` 且自身距它严格超过 30 才尝试回去，有战斗目标时不提交 `WALKTO`。进食需不忙，候选半径 25，物件存在至少 8 秒、位于可通行点、能被 `eater` 食用并通过标签门禁。额外的 `<30` 检查以裸鼹蝠当前位置为准，即使它另有已知家。[返家与候选](../../../../raw/current/scripts/brains/molebatbrain.lua#L65-L108) [近处可见实体函数](../../../../raw/current/scripts/simutil.lua#L31-L42) [食性门禁](../../../../raw/current/scripts/components/eater.lua#L288-L302) |
| 面向和游荡 | 后备面向节点选严格 6 内最近可见的存活玩家，选出后再排除 `notarget`，保持要求仍在严格 8 内且无该标签。最后以已知 `home` 为游荡中心，距离参数 40；无坐标时以当前位置选方向。[面向门禁](../../../../raw/current/scripts/brains/molebatbrain.lua#L110-L119) [最近玩家](../../../../raw/current/scripts/simutil.lua#L64-L90) [游荡参数](../../../../raw/current/scripts/brains/molebatbrain.lua#L178-L188) [退回当前位置](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129) |

## 验证记录

- 源码审阅：Steam build 26474873 的优先顺序、目标和距离、派发动作及可吃候选。
- 未覆盖：地图障碍对实际寻路的影响和冰冻、延时等异常的完整交互。游戏运行未执行。
- 2026-12-20，Steam build 27519578（R2-CARRY）：ChaseAndAttack(self.inst, MAX_CHASE_TIME, MAX_CHASE_DIST) 不传 walk；chaseandattack.lua 的 FunctionOrValue 对 nil 等价，10 秒/20 距离等参数不变。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
