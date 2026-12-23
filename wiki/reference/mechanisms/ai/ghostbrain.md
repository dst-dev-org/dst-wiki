---
title: "幽灵与大惊吓行为树（ghostbrain、graveguard_ghostbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "对照普通幽灵和守墓幽灵的跟随目标、闲置超时、守墓退场排队与玩伴选择。"
aliases: ["ghostbrain", "graveguard_ghostbrain", "幽灵行为树", "大惊吓行为树", "守墓幽灵不消散"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/ghostbrain.lua", "brains/graveguard_ghostbrain.lua", "prefabs/ghost.lua", "tuning.lua", "behaviours/follow.lua", "components/decoratedgrave_ghostmanager.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 幽灵与大惊吓行为树（ghostbrain、graveguard_ghostbrain）

## 快速判断

[[reference/prefabs/ghost|普通幽灵与大惊吓]]各装独立行为树并共用[[reference/stategraphs/SGghost|幽灵状态图]]。两棵树都先尝试跟随，分别处理普通型的短时游荡和守墓型的退场排队、玩伴及墓碑周边活动。 [普通装配](../../../../raw/current/scripts/prefabs/ghost.lua#L83-L90) · [守墓装配](../../../../raw/current/scripts/prefabs/ghost.lua#L291-L299)

## 跟随候选

| 分支 | 选目标与后续 |
|---|---|
| 普通 `ghostbrain` | 当前跟随对象无效、不可见、进 limbo、无生命/已死或超过 30 时舍弃。重新搜索半径 10 内存活可见的 `character`，排除 `INLIMBO` 和 `noauradamage`。幽灵友好角色和阿比盖尔需要已经出现一方对另一方的战斗目标关系，其他候选按搜索顺序取得。 [取目标](../../../../raw/current/scripts/brains/ghostbrain.lua#L8-L53) · [距离](../../../../raw/current/scripts/tuning.lua#L779) |
| 守墓 `graveguard_ghostbrain` | 清理旧目标的条件相同，新搜索的标签范围扩为 `character`、`hostile`、`monster`、`smallcreature`。候选另过本体的 PvP、阵营和交战筛选。 [取目标](../../../../raw/current/scripts/brains/graveguard_ghostbrain.lua#L51-L88) · [实体门禁](../../../../raw/current/scripts/prefabs/ghost.lua#L125-L163) |

## 游荡、退场和玩伴

- 两型都先尝试 `Follow`。已有候选时，节点初次判断若同平台且距离在最小与最大阈值之间，也会失败并让后续分支接管。普通型的兜底并行游荡与等待 10 秒，再进入消散。守墓型先在跟随之后检查消散标记，跟随实际接管时可继续留场。再往下才是玩耍，以及在墓碑 `home` 周边半径 7 游荡和等待一个游戏日的兜底。 [普通根](../../../../raw/current/scripts/brains/ghostbrain.lua#L55-L71) · [守墓根](../../../../raw/current/scripts/brains/graveguard_ghostbrain.lua#L90-L127) · [跟随门禁](../../../../raw/current/scripts/behaviours/follow.lua#L82-L111)
- 守墓型在兜底之前选择玩伴。旧玩伴可继续使用。新搜索受 `played_recently` 限制，半径 6 内找 `ghost`，排除阿比盖尔和带 `busy` 的候选，新候选仍以 `home` 测距，需离它小于 8。正常生成后由管理器立即绑定墓碑坐标。自身距墓碑的条件因式尾 `or true` 恒放行。有候选时先等 6 秒，再尝试靠近和提交玩耍事件。收到邀约时由实体回调启动或刷新玩耍计时，独立于状态图是否接纳邀约。 [筛选与缓存](../../../../raw/current/scripts/brains/graveguard_ghostbrain.lua#L12-L48) · [玩耍分支](../../../../raw/current/scripts/brains/graveguard_ghostbrain.lua#L107-L116) · [实体计时](../../../../raw/current/scripts/prefabs/ghost.lua#L178-L185) · [生成后绑定](../../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L174-L180)

## 导航

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
