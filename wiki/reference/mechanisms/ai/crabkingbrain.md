---
title: "帝王蟹行为树（crabkingbrain）"
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: "查帝王蟹按修复、施法、召钳的次序更新请求，以及伤害累计、九成血量、附近船只和冰船如何影响施法候选。待机状态图另按转场优先级消费。"
aliases: [crabkingbrain, 帝王蟹行为树, 蟹王 AI, 帝王蟹开冰场条件, 蟹王冰船阻止施法, 帝王蟹累积伤害, 帝王蟹召钳条件]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [brains/crabkingbrain.lua, prefabs/crabking.lua, stategraphs/SGcrabking.lua, behaviours/doaction.lua, behaviourtree.lua, brain.lua, entityscript.lua, components/combat.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 帝王蟹行为树（crabkingbrain）

## 快速判断

- 职责与适用。[[reference/prefabs/crabking|帝王蟹本体]]在主模拟安装 `crabkingbrain`。判断回调写本体请求字段后返回 `nil`，实际转场由[[reference/stategraphs/SGcrabking#待机调度与召钳|本体待机状态]]读取。[加载与安装](../../../../raw/current/scripts/prefabs/crabking.lua#L1-L2) [主模拟分界](../../../../raw/current/scripts/prefabs/crabking.lua#L1624-L1626) [安装](../../../../raw/current/scripts/prefabs/crabking.lua#L1690-L1697) [实际节点](../../../../raw/current/scripts/brains/crabkingbrain.lua#L91-L109) [转场读取](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L102-L112)
- 优先使用。查[请求和门禁](#请求和门禁)区分什么条件会写入请求、何时真正开始动作。炮塔、巨钳与蟹兵后续行为见[[reference/mechanisms/ai/crabking-combat-parts-brains|战斗部件的任务与行为树]]。
- 重要副作用。最后一个在册钳移除时，宿主可延迟 5 秒给累伤追加 1500；施法还要过生命、冰场和附近对象的门禁。[宿主追加累伤](../../../../raw/current/scripts/prefabs/crabking.lua#L1188-L1219) [施法门](../../../../raw/current/scripts/brains/crabkingbrain.lua#L38-L64) [阈值](../../../../raw/current/scripts/tuning.lua#L5404-L5406)
- 修改边界。根树装配了修复、施法和召钳三个请求节点。炮塔布置来自 Prefab 与状态图，战斗目标重选来自本体的 `combat` 周期回调。[树装配](../../../../raw/current/scripts/brains/crabkingbrain.lua#L91-L105) [唤醒时布塔](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L141-L148) [退冰后布塔](../../../../raw/current/scripts/prefabs/crabking.lua#L377-L394) [目标回调接线](../../../../raw/current/scripts/prefabs/crabking.lua#L1703-L1711)

## 关键流程

### 启动与调度

- `SetBrain` 保存构造器，处于待定休眠、离场或已休眠时推迟建立实例。启用且没有停止原因时由 `_Start_Internal` 调 `OnStart` 构树并加入更新器。初始化回调给 `knownlocations` 写 `spawnpoint`，本树三个节点都从本体当前位置或当前字段取值。[实例启停](../../../../raw/current/scripts/entityscript.lua#L1129-L1172) [Brain 启动](../../../../raw/current/scripts/brain.lua#L206-L235) [初始化与根树](../../../../raw/current/scripts/brains/crabkingbrain.lua#L87-L111)
- 外层与内层都是周期参数 1 秒的 `PriorityNode`，带初始随机散布。外层 `IfNode` 排除 `inert`、`casting`、`fixing`、`spawning`，该条件未笼统排除 `busy`。内层每次重评依序访问修复、施法、召钳。三个回调写字段后都返回 `nil`，使相应 `DoAction` 从 `READY` 进 `FAILED`，同一次重评仍可继续后面的节点，整组可同时留下多个请求。这条路径不会构造或推送缓冲动作。[树的判定与顺序](../../../../raw/current/scripts/brains/crabkingbrain.lua#L91-L105) [各回调](../../../../raw/current/scripts/brains/crabkingbrain.lua#L10-L24) [施法回调](../../../../raw/current/scripts/brains/crabkingbrain.lua#L38-L64) [动作节点状态](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L42) [优先重评](../../../../raw/current/scripts/behaviourtree.lua#L533-L539) [遍历及失败](../../../../raw/current/scripts/behaviourtree.lua#L582-L635) [条件序列](../../../../raw/current/scripts/behaviourtree.lua#L779-L789)

### 请求和门禁

| 节点顺序 | 何时写请求 | 取值与撤销 |
|---|---|---|
| 1. 修复 `ShouldHeal` | 血量比例 <1，实体有 `icewall`，且没有 `taunt` 计时 | 写 `wantstoheal`，其余情况在本次重评清除。状态图消费时再查是否仍有冰场标签。[判断](../../../../raw/current/scripts/brains/crabkingbrain.lua#L17-L24) [消费](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L102-L112) |
| 2. 施法 `ShouldFreeze` | 没有 `icewall`，已有 `damagetotal` 且 ≤−1500，血量比例 ≤0.90，再做附近对象检查 | 半径 25 的 `boat` 候选中只要有 `prefab == "boat_ice"`，本次提前退出。否则有船，或半径 20 内有 `character`，或半径 20 内有带 `animal`、`monster`、`smallcreature` 中任一标签且战斗目标为本体的对象，都足以写 `wantstofreeze`。检查使用实体标签和战斗目标字段，函数没有另加可见性、活着或平台乘员条件。[判断完整分支](../../../../raw/current/scripts/brains/crabkingbrain.lua#L35-L64) [阈值](../../../../raw/current/scripts/tuning.lua#L5404-L5406) |
| 3. 召钳 `ShouldHaveClaws` | 没有 `icewall`、`arms` 表、`taunt` 计时及 `casting` 状态标签 | 设 `wantstosummonclaws`。空的在册表仍会挡新请求。转入 `spawnclaws` 时清请求，第 65 帧才调本体安排槽位。[判断](../../../../raw/current/scripts/brains/crabkingbrain.lua#L10-L15) [进态与执行帧](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L599-L623) |

- 待机的转场优先级为 `taunt` 计时 → 召钳 → 有冰场的修复 → 施法。召钳和施法回调条件失败时均无写回清零，预先置位后，SG 消费不会重新检查船只或钳槽。正常施法收尾清 `wantstofreeze`、`wantstoheal`；施法从当前状态被打断时按实际跳转判断是否到过收尾。[位标记判定](../../../../raw/current/scripts/brains/crabkingbrain.lua#L10-L24) [施法早退](../../../../raw/current/scripts/brains/crabkingbrain.lua#L38-L64) [待机消费](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L102-L112) [待机刷新](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L165-L207) [收尾清标记](../../../../raw/current/scripts/prefabs/crabking.lua#L927-L953)
- 目标重选另走约每秒的 `combat` 任务。Prefab 从 16 内带 `_combat` 与 `hostile` 的可见实体取候选，排除 `wall`、`INLIMBO`、`crabking_ally`。候选须可被针对，并已锁定本体或在“本体物理半径加 8”范围内。留敌回调只查 `CanTarget`，重选任务走通用组件的重选与建议目标流程。冻结候选扫描有自己的一套标签与距离。[标签](../../../../raw/current/scripts/prefabs/crabking.lua#L137-L144) [重选回调](../../../../raw/current/scripts/prefabs/crabking.lua#L304-L322) [安装](../../../../raw/current/scripts/prefabs/crabking.lua#L1703-L1711) [组件重选](../../../../raw/current/scripts/components/combat.lua#L248-L285) [可见性筛选](../../../../raw/current/scripts/simutil.lua#L31-L42)

## 常见陷阱与限制

- `ShouldCannon` 与 `ShouldTaunt` 虽有局部函数体，原版 `OnStart` 未装配这两个节点。另有激活或退冰时写入的 `freeze_cooldown`，本树的施法条件不读取该计时。调整计时和修改请求条件是两个不同入口。[未接入定义](../../../../raw/current/scripts/brains/crabkingbrain.lua#L26-L33) [炮击候选函数](../../../../raw/current/scripts/brains/crabkingbrain.lua#L66-L85) [实际树](../../../../raw/current/scripts/brains/crabkingbrain.lua#L91-L105) [施法门禁](../../../../raw/current/scripts/brains/crabkingbrain.lua#L38-L64) [计时写入](../../../../raw/current/scripts/stategraphs/SGcrabking.lua#L141-L148) [退冰写入](../../../../raw/current/scripts/prefabs/crabking.lua#L377-L394)

## 验证记录

- 源码审阅。核对主模拟装配、Brain 启停、节点重评和返回值、三个请求与待机消费、战斗重选边界。
- 未覆盖引擎查找的半径边界实测和同帧调度竞争，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
