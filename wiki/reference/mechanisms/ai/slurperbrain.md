---
title: "啜食者行为树（slurperbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查啜食者惊慌、追击和围家游荡的优先级，以及家点、留敌与睡眠的不同距离。"
aliases: ["slurperbrain", "啜食者行为树", "啜食者追击距离", "啜食者怎么睡"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurper.lua", "brains/slurperbrain.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua", "stategraphs/SGslurper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 啜食者行为树（slurperbrain）

## 快速判断

[[reference/prefabs/slurper|啜食者]]主模拟安装 `slurperbrain`。根重评参数 0.25 秒，依次试普通惊慌、电围栏避险、追击现有目标、游荡。树不负责选宿主头部，滚击与跳扑的门禁由[[reference/stategraphs/SGslurper|状态图]]执行。 [安装](../../../../raw/current/scripts/prefabs/slurper.lua#L326-L346) · [行为树](../../../../raw/current/scripts/brains/slurperbrain.lua#L11-L20) · [目标装备复查](../../../../raw/current/scripts/stategraphs/SGslurper.lua#L117-L132)

## 追击、游荡与睡眠

- `ChaseAndAttack` 的 60 秒是计时上限参数，100 是自身到战斗目标的放弃距离，达该距离即走放弃。命中或落空会清计时起点，之后未能发动攻击时再开启计时。实体另有距家点的 30 门禁，两条距离量的参照对象各异。 [节点](../../../../raw/current/scripts/brains/slurperbrain.lua#L11-L20) · [参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L18) · [清计时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L30-L34) · [重开与放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L65-L114) · [距家点](../../../../raw/current/scripts/prefabs/slurper.lua#L99-L122)
- 游荡读 `knownlocations.home`。有家点且距它严格超过 20 时走回去，无点时从当前位置择向。创建后的零延时初始化以及卸下回调都可用本体当时位置覆盖 `home`。 [家点读写](../../../../raw/current/scripts/prefabs/slurper.lua#L195-L205) · [初始化](../../../../raw/current/scripts/prefabs/slurper.lua#L237-L248) · [任务安排](../../../../raw/current/scripts/prefabs/slurper.lua#L344-L352) · [游荡行为](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)
- 睡眠由组件另判。暂禁入睡、已有目标、正在烧、冻结或已被持有都触发清醒条件。其余情况下，家点存在且距它严格小于 5 才能睡，距它至少 5 才通过按距离的苏醒测试。没有家点时，两项距离测试都无法成立。 [睡醒回调](../../../../raw/current/scripts/prefabs/slurper.lua#L213-L235) · [睡眠挂载](../../../../raw/current/scripts/prefabs/slurper.lua#L326-L334)

## 验证记录

- 2026-12-20，Steam build 27519578（R2-CARRY）：brain 的 ChaseAndAttack(self.inst, 60, 100) 不传 walk；chaseandattack.lua L88 改为 FunctionOrValue(self.walk, self.inst)，nil 时与原 not self.walk 等价，追距 100、计时 60 与放弃/回巢判定未变（引文 65-114 含该改行）。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
