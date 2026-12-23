---
title: "寄生暗影行为树（shadow_leechbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查寄生暗影优先避火炬、在哪个距离跳附宿主，及附着和脱离怎样停脑与恢复。"
aliases: ["shadow_leechbrain", "寄生暗影行为树", "寄生暗影追宿主", "寄生暗影怕女王火炬"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadow_leech.lua", "brains/shadow_leechbrain.lua", "brains/braincommon.lua", "stategraphs/SGshadow_leech.lua", "prefabs/daywalker.lua", "entityscript.lua", "behaviours/runaway.lua", "behaviours/leash.lua", "behaviours/faceentity.lua", "behaviours/wander.lua", "stategraphs/commonstates.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 寄生暗影行为树（shadow_leechbrain）

## 快速判断

[[reference/prefabs/shadow_leech|寄生暗影]]装配 `shadow_leechbrain`，根和内层优先节点参数 0.5。图上无 `jumping` 才进选择，先避开女王火炬，再决定是否跳向登记的梦魇疯猪、牵引、面对或游荡。实际附着由[[reference/stategraphs/SGshadow_leech|状态图]]与宿主接口接管。 [装配](../../../../raw/current/scripts/prefabs/shadow_leech.lua#L121-L127) · [优先顺序](../../../../raw/current/scripts/brains/shadow_leechbrain.lua#L30-L53)

## 避让、请求跳跃与回退

- [[reference/prefabs/queen-torch|女王火炬]]节点按当前位置找有效发光实体，严格近于 10 才启动逃跑，成功退至严格大于 15 停；已跟踪火光失效或找不到跑动角时可失败。 [共用节点](../../../../raw/current/scripts/brains/braincommon.lua#L663-L674) · [近距启动](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L124) · [退开和结束](../../../../raw/current/scripts/behaviours/runaway.lua#L152-L182)
- 跳跃目标来自 `entitytracker` 的 `daywalker`，水平距离严格小于 6 才发 `jump`，同次向宿主发 `incoming_jump`。行为树只查外层没有 `jumping`，自身 `jump` 事件仍会被忙碌拦下；宿主的来跳登记不以自身接收成功为前提。宿主按寄生暗影 GUID 保留 0.7 秒，重复来跳更新，成功附着会提前清。 [取目标及事件](../../../../raw/current/scripts/brains/shadow_leechbrain.lua#L6-L48) · [距离定义](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [图的忙碌门](../../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L3-L10) · [宿主到期](../../../../raw/current/scripts/prefabs/daywalker.lua#L368-L373) [附着清理](../../../../raw/current/scripts/prefabs/daywalker.lua#L281-L286)
- 跳跃节点未接管时，牵引看宿主坐标，外／内距离参数为 0／0，给跑动请求；没有位置即失败。面对分支取同一个追踪实体，仍有效且状态可转向时才面向；其后是普通游荡。图的移动分派只启用跑步，游荡使用默认移动请求时也走该图的跑步一侧。已附着时卸载行为树，任何实际离开附着的转态会重设原脑，实体若休眠则等通用唤醒处理。 [树与面对条件](../../../../raw/current/scripts/brains/shadow_leechbrain.lua#L12-L48) · [牵引](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) · [面对](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54) · [游荡移动](../../../../raw/current/scripts/behaviours/wander.lua#L182-L188) · [图的跑步门](../../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L3-L10) [只跑分派](../../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L405) · [卸脑与恢复](../../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L314-L337) · [重设脑](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)

## 验证记录

Steam 26474873 静态核对已装配优先级、主人引用、距离和事件。未实测寻路、实体休眠交错和多个寄生暗影来跳的间隔。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]]。
