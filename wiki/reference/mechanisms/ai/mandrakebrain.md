---
title: 曼德拉草行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查活体曼德拉草惊慌后何时靠近或退开、转向领袖和自由游荡。
aliases: [mandrakebrain, 曼德拉草行为树, 曼德拉草跟随距离, 活体曼德拉草 AI]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mandrake_active.lua, brains/mandrakebrain.lua, brains/braincommon.lua, behaviours/faceentity.lua, behaviours/follow.lua, behaviours/wander.lua, behaviourtree.lua, components/locomotor.lua, stategraphs/SGMandrake.lua, stategraphs/commonstates.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 曼德拉草行为树

## 快速判断

- [[reference/prefabs/mandrake#活体曼德拉草|活体曼德拉草]]的工厂先负责找人，`mandrakebrain` 再读 `follower:GetLeader()` 决定移动和转向。根节点每 0.25 秒重评，优先普通惊慌和电围栏避险，再跟随、面对领袖，最后游荡。[选人与任务](../../../../raw/current/scripts/prefabs/mandrake_active.lua#L106-L124) [挂载](../../../../raw/current/scripts/prefabs/mandrake_active.lua#L180-L191) [根与领袖](../../../../raw/current/scripts/brains/mandrakebrain.lua#L5-L31) [重评机制](../../../../raw/current/scripts/behaviourtree.lua#L582-L638)

## 关键流程

1. 普通惊慌检查正在受火伤、月火标志非零或 `hauntable.panic` 为真。原版活体只装了其中的健康组件，因此使用前两个条件。电围栏分支查 `panic_electric_field`。两个避险分支都排在跟随领袖之前。[惊慌门禁](../../../../raw/current/scripts/brains/braincommon.lua#L87-L107) [优先级](../../../../raw/current/scripts/brains/mandrakebrain.lua#L21-L31) [宿主装配](../../../../raw/current/scripts/prefabs/mandrake_active.lua#L164-L193)
2. 原版活体未启用跨平台跳跃，跟随门禁按两个实体的三维距离判断。严格小于 2 开始后退，严格大于 8 开始接近。后退到严格大于 3、接近到严格小于 3 时各自结束。只有启用 `allow_platform_hopping` 后，`Follow` 才比较当前平台，异平台会优先接近。跟随中若目标已死亡或失效会停步。通用跟随可请求跑动，活体的状态图只能接步行。[参数](../../../../raw/current/scripts/brains/mandrakebrain.lua#L5-L10) [宿主装配](../../../../raw/current/scripts/prefabs/mandrake_active.lua#L164-L193) [组件开关](../../../../raw/current/scripts/components/locomotor.lua#L1320-L1325) [三维距离与平台](../../../../raw/current/scripts/behaviours/follow.lua#L65-L80) [发起与目标变化](../../../../raw/current/scripts/behaviours/follow.lua#L90-L129) [结束距离与移动](../../../../raw/current/scripts/behaviours/follow.lua#L131-L177) [状态图装配](../../../../raw/current/scripts/stategraphs/SGMandrake.lua#L3-L9) [移动事件](../../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407)
3. 到了中间距离且跟随分支让位后，有领袖就尝试面对它。该节点开场停车，没有传入超时参数，只有原对象仍有效且仍是本领袖才持续；状态带 `canrotate` 时才转身。没有可用的领袖分支时用 `Wander(self.inst)`，没有指定游荡中心。[面对目标及根](../../../../raw/current/scripts/brains/mandrakebrain.lua#L9-L29) [转向门禁](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54) [游荡参数](../../../../raw/current/scripts/behaviours/wander.lua#L1-L24) [可转向空闲态](../../../../raw/current/scripts/stategraphs/SGMandrake.lua#L26-L33)

## 验证记录

- 源码审阅：Steam build 26474873 的选人和移动职责、惊慌优先级、跟随区间与面对领袖。
- 未覆盖：通用电围栏偏移寻路、具体地形或平台实机测试。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
