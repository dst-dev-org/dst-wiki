---
title: "秃鹫行为树（buzzardbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查普通秃鹫的护食与飞离，水晶冠秃鹫如何分配战斗目标、占有尸体和寻找下一具尸体。"
aliases: ["buzzardbrain", "秃鹫行为树", "秃鹫护食", "水晶冠秃鹫抢尸体", "秃鹫为什么飞走"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/buzzardbrain.lua", "prefabs/buzzard.lua", "components/combat.lua", "behaviours/standandattack.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 秃鹫行为树（buzzardbrain）

## 快速判断

两种[[reference/prefabs/buzzard|秃鹫]]都挂 `buzzardbrain`，用 `lunar_aligned` 区分分支。飞行或持续喷火期间挡住常态树。地面分支优先处理普通型避火、变异型无尸飞离及既有飞离标志，其后才站定攻击、处理附近威胁、尝试啃尸或吃地面食物，最后游荡。执行时序见[[reference/stategraphs/SGbuzzard|状态图]]。 [普通挂载](../../../../raw/current/scripts/prefabs/buzzard.lua#L148-L156) · [变异挂载](../../../../raw/current/scripts/prefabs/buzzard.lua#L507-L509) · [根优先级](../../../../raw/current/scripts/brains/buzzardbrain.lua#L329-L389)

## 护食、索敌和飞离

- 普通秃鹫从半径 15 附近找带杂食类型标签且位于可用地面的食物，跳过装饰、特效、limbo 等标签。检测威胁半径 7.5，近处 1.5 有食物且威胁可达时尝试设目标，缺食或威胁不在可用地面时设飞离标志。受火焰伤害但自身未燃烧且状态图不忙时也可先飞离。 [食物和避火](../../../../raw/current/scripts/brains/buzzardbrain.lua#L69-L105) · [威胁半径与标签](../../../../raw/current/scripts/brains/buzzardbrain.lua#L34-L67) · [护食切换](../../../../raw/current/scripts/brains/buzzardbrain.lua#L278-L314)
- 水晶冠秃鹫的普通食物搜索不出候选，威胁半径改为 3，排除月亮阵营与无战斗组件对象。发现威胁时以可占用的尸体驱动护食，尝试 `SuggestTarget`，建议未受理让出分支。该接口返回真表示已尝试设目标，实际仍受 `SetTarget` 门禁。站定攻击优先于这次威胁搜索，可在已有目标时先尝试攻击。 [威胁与食物](../../../../raw/current/scripts/brains/buzzardbrain.lua#L36-L83) · [护尸与建议目标](../../../../raw/current/scripts/brains/buzzardbrain.lua#L278-L314) · [建议接口](../../../../raw/current/scripts/components/combat.lua#L232-L238) · [设目标](../../../../raw/current/scripts/components/combat.lua#L471-L480) · [站定攻击](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L76)
- 变异型在状态图可用、未燃烧且无占有尸体时，从启动或上次失去尸体起超过 20 秒才可置飞离标志。已置标志时，通用飞离分支也会构造 `GOHOME`。 [飞离判据](../../../../raw/current/scripts/brains/buzzardbrain.lua#L95-L115) · [计时起点](../../../../raw/current/scripts/brains/buzzardbrain.lua#L167-L180) · [首轮计时和优先级](../../../../raw/current/scripts/brains/buzzardbrain.lua#L329-L353)

## 尸体占有和啃尸候选

- 水晶冠秃鹫找半径 15 内的 `creaturecorpse`，跳过 `NOCLICK`、已变异进行、已有月灵来附身或名额已满且自身未占有的尸体。战斗特效体型 `tiny/small/med/large` 分别给 1/2/5/10 个名额。已持有这具尸体的秃鹫仍过名额检查。占有后收到点燃事件时取 `data.doer`，缺失才取 `data.source`，经 `CanTarget` 后调用 `SuggestTarget`。收到啃咬事件时查攻击者能否成为目标。变异型只排除带 `gestaltmutant` 的啃咬者，普通型没有该排除，随后直接尝试 `SetTarget`。释放时注销监听并重置无尸计时。 [占有、监听与释放](../../../../raw/current/scripts/brains/buzzardbrain.lua#L123-L180) · [容量与已有占有者](../../../../raw/current/scripts/brains/buzzardbrain.lua#L182-L203) · [找尸体](../../../../raw/current/scripts/brains/buzzardbrain.lua#L224-L249)
- 根走到啃尸分支时，还要状态图不忙。无战斗目标时可继续，有目标则需最后受击已超过 10 秒。选尸后先尝试靠近，并在尸体仍合格且战斗冷却结束时发出 `corpse_eat`。实际进态、啃咬距离与尸体变异状态由状态图复查。 [根与啃尸](../../../../raw/current/scripts/brains/buzzardbrain.lua#L355-L385) · [受击时距](../../../../raw/current/scripts/tuning.lua#L9093)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
