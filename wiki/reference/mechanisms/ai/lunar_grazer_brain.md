---
title: "牧者行为树（lunar_grazer_brain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查牧者只对谁惊醒，何时等待目标睡倒、绕行追咬，以及丢失目标后的融化条件。"
aliases: [lunar_grazer_brain, 牧者行为树, 牧者索敌, 牧者怎么醒, 牧者绕行, 牧者追咬]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/lunar_grazer.lua, brains/lunar_grazer_brain.lua, stategraphs/SGlunar_grazer.lua, behaviours/leash.lua, behaviours/chaseandattack.lua, behaviourtree.lua, simutil.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 牧者行为树（lunar_grazer_brain）

## 快速判断

[[reference/prefabs/lunar_grazer|牧者]]的脑决定何时请求重聚、绕行、追咬或回出生点消散。定时找敌和保敌由本体战斗组件处理，吞咬及开关云由[[reference/stategraphs/SGlunar_grazer|牧者状态图]]结算。根节点和清醒分支的优先节点都用 0.5 秒参数。 [实装](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L514-L519) · [索敌装配](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L443-L449) · [树顺序](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L60-L121)

## 重选和保留目标

- 本体每 3 秒重选。图带 `invisible` 时返回空。碎块显示时已有目标就保留现有候选，空时取最近可见活玩家且水平距严格小于 8。碎块状态的留敌回调另外排除非玩家。 [重选](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L262-L279) · [最近玩家](../../../../raw/current/scripts/entityscript.lua#L1457-L1460) · [可见活体筛选](../../../../raw/current/scripts/simutil.lua#L64-L85) · [留敌门](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L310-L319) · [范围](../../../../raw/current/scripts/tuning.lua#L7662-L7664)
- 本体成形后，已有玩家目标且它已睡并严格近于 1.5 加它的体型半径，就跳过这轮重选。否则在 10 内按返回顺序找可见、未死、过阵营与标签门的玩家或睡眠组件候选。若原目标已睡，新候选也须判为睡眠。非玩家候选还需正在攻击这个 Prefab 的某只牧者，且原目标既非玩家也不在攻击启动距离内。返回候选时请求强换。 [睡眠与重选](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L253-L308) · [排除标签](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L178-L181) · [范围](../../../../raw/current/scripts/tuning.lua#L7659-L7664)
- 留敌要目标仍可索敌且本体非隐形。如果有出生点，目标须严格近于出生点 14，否则以本体为中心用同一阈值。受击会尝试改设施害者，但已在攻击启动距离内的玩家目标受保护，无须先睡着。 [留敌及受击](../../../../raw/current/scripts/prefabs/lunar_grazer.lua#L310-L330) · [范围](../../../../raw/current/scripts/tuning.lua#L7659-L7664)

## 行动优先级

- 带 `debris` 且有敌人、生命已满时，请求重聚。图带 `invisible` 时每次访问该节点也会发请求，但只有实际监听该事件的状态才会切形，隐形延时仍由自己的到期处理。发完请求的节点通过反转装饰器返回失败。 [请求](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L60-L75) · [节点返回](../../../../raw/current/scripts/behaviourtree.lua#L259-L267) · [反转装饰器](../../../../raw/current/scripts/behaviourtree.lua#L378-L392) · [隐形延时和碎块监听](../../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L120-L194)
- 成形且非隐形时，无攻击冷却且有敌人才试战斗。对无 `grogginess` 和 `sleeper` 的目标直接追击。对带其中之一的目标，只有睡倒才进追咬序列；`grogginess` 一侧还排下坐骑过渡。先并行绕行和两秒等待，任一成功且没有失败才试追击，绕行节点失败可提前结束本次序列。 [组件与睡眠门](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L13-L25) · [两种追击](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L73-L102) · [并行判定](../../../../raw/current/scripts/behaviourtree.lua#L661-L695) · [牵引失败门](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)
- 战斗分支没接管时，仍会尝试按目标方向绕行。距离 1.5 至 3.5 对应偏角从 90° 收到 0°，区间外用边界值；优先选和当前朝向相差严格小于 30° 的一侧，否则随机，取该方向前方 10 的点。牵引参数 0／0。无目标时以出生点为游荡中心参数、范围 4，同时等 6 秒。等待结束后，只在缺出生点或已回到距出生点严格小于 4 时才反复发普通消散请求，条件节点本身仍返回未完成。 [绕行落点](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L5-L7) · [偏角与方向](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L27-L49) · [撤退等待与游荡](../../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L103-L119) · [条件等待语义](../../../../raw/current/scripts/behaviourtree.lua#L242-L253)

## 验证记录

- Steam build 26474873 静态核对索敌、睡眠分流、重聚及游荡后消散，未运行游戏或测寻路和状态竞争。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/lunar-creatures-index|月灵与裂隙生物行为树]]。
