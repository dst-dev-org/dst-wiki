---
title: "编织暗影行为树（stalker_minionbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查编织暗影何时向宿主走、靠近后停步，以及失主后如何开始游荡和自毁倒计时。"
aliases: [stalker_minionbrain, 编织暗影行为树, 织影者小兵跟随, 编织暗影失主]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/stalker_minions.lua, brains/stalker_minionbrain.lua, brains/braincommon.lua, behaviours/leash.lua, behaviours/standstill.lua, behaviourtree.lua, components/entitytracker.lua, components/health.lua, components/timer.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 编织暗影行为树（stalker_minionbrain）

## 快速判断

[[reference/prefabs/stalker-minions|编织暗影]]以 1 秒为根重评参数，依次处理惊慌、向宿主靠拢、有宿主则站定、暂时游荡和最后自毁。树内没有主动追敌攻击节点。另有实体寿命、离屏闹钟和宿主吞食，死亡演出由[[reference/stategraphs/SGstalker_minion|状态图]]接管。 [实装](../../../../raw/current/scripts/prefabs/stalker_minions.lua#L227-L244) · [根顺序](../../../../raw/current/scripts/brains/stalker_minionbrain.lua#L33-L48) · [根重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L619)

## 牵引与失主

- 共用惊慌入口可受火伤、月灼或作祟惊慌驱动，居于牵引之前。牵引直接取跟踪器所记宿主的当前位置。外圈和停步圈参数均为 1.05，即 0.75 和 0.3 相加。缺坐标时牵引失败，初次评估差距若严格小于外圈也失败；运行中仍严格大于停步圈就继续走，否则结束。后续有宿主引用的分支会停步。 [惊慌门](../../../../raw/current/scripts/brains/braincommon.lua#L87-L95) · [牵引参数与位置](../../../../raw/current/scripts/brains/stalker_minionbrain.lua#L6-L21) · [判距与停步](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) · [不等号](../../../../raw/current/scripts/behaviours/leash.lua#L39-L60) · [停步](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L29)
- 只有树评到 `DelayDeath` 才首次记时间。那时若已收到宿主死亡标志，就等 1 至不足 2 秒，否则等 3 至不足 6 秒。首访设截止时间后尝试游荡。以后仍沿用同一个截止时间，评估时间严格超过它才允许最后节点尝试 `health:Kill`。后续重新取得宿主引用或先走惊慌时，树可能不评这一段，代码也未清已有截止时间。 [截止时间与后备](../../../../raw/current/scripts/brains/stalker_minionbrain.lua#L23-L46) · [击杀入口](../../../../raw/current/scripts/components/health.lua#L529-L536)
- 宿主死亡监听或读档时发现跟踪到死宿主，会遗忘引用并写 `stalkerdead`。单纯移除被跟踪实体时，跟踪器只清记录；没有相应死亡事件就不会由该回调置同一标志。`stalkerdead` 和脑内截止时间未单独存档。只有读档仍能解析到已死宿主时，这条读档回调才设置死亡标志。另一路 `selfdestruct` 是实体的计时器，其剩余时间由组件存读。 [本体通知与恢复](../../../../raw/current/scripts/prefabs/stalker_minions.lua#L39-L64) · [死亡监听](../../../../raw/current/scripts/prefabs/stalker_minions.lua#L246-L254) · [移除与跟踪保存](../../../../raw/current/scripts/components/entitytracker.lua#L20-L52) · [实体计时接线](../../../../raw/current/scripts/prefabs/stalker_minions.lua#L225-L254) · [计时存读](../../../../raw/current/scripts/components/timer.lua#L122-L142)

## 验证记录

- Steam build 26474873 静态核对脑装配、节点先后、跟踪和失主时间。未运行游戏或测受惊、离屏、定时清理同刻触发。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/boss-minions-index|首领随从行为树]]。
