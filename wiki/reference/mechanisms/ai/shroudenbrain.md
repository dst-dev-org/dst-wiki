---
title: "暗影憎恶行为树（shroudenbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查暗影憎恶何时追击、提出远攻、面向被吞入者并延长冷却，以及何时游荡回出生点。"
aliases: ["shroudenbrain", "暗影憎恶 AI", "暗影憎恶远攻距离", "暗影憎恶追击", "暗影憎恶吞入目标", "暗影憎恶返出生点"]
tags: [mechanism, ai, creature, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["brains/shroudenbrain.lua", "prefabs/shrouden.lua", "stategraphs/SGshrouden.lua", "brain.lua", "entityscript.lua", "mainfunctions.lua", "behaviourtree.lua", "behaviours/chaseandattack.lua", "behaviours/faceentity.lua", "behaviours/wander.lua", "components/combat.lua", "components/knownlocations.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 暗影憎恶行为树（shroudenbrain）

## 快速判断

- [[reference/prefabs/shrouden|暗影憎恶]] 的主模拟工厂先设 `SGshrouden`，再以 `SetBrain(brain)` 安装加载自 `brains/shroudenbrain.lua` 的类。Brain 提交追击、普攻和远攻意图，门户、潜行和光束的选择由 [[reference/stategraphs/SGshrouden#入场和攻击请求|状态图]] 执行。[模块加载](../../../../raw/current/scripts/prefabs/shrouden.lua#L66-L67)、[端分界](../../../../raw/current/scripts/prefabs/shrouden.lua#L1369-L1380)、[实际安装](../../../../raw/current/scripts/prefabs/shrouden.lua#L1442-L1446)、[请求接收](../../../../raw/current/scripts/stategraphs/SGshrouden.lua#L110-L120)
- 根优先节点的重评周期为 0.25 秒。已选中并运行的节点也可在两次重评间被访问。实际更新取决于 Brain 管理器及节点休眠；距离满足时可能提交通知，能否执行仍取决于状态图。[根节点](../../../../raw/current/scripts/brains/shroudenbrain.lua#L52-L91)、[优先重评与继续访问](../../../../raw/current/scripts/behaviourtree.lua#L582-L638)、[调度与休眠](../../../../raw/current/scripts/brain.lua#L134-L156)

## 关键流程

### 实例启动和出生点

`SetBrain` 保存工厂并停止旧实例，等待睡眠状态、已睡或在 limbo 时延后创建。启动会执行 `OnStart` 建树并在未暂停时登记管理器，再执行 `OnInitializationComplete` 将当前位置写入 `knownlocations` 的 `spawnpoint`，`dont_overwrite=true` 保留已有点。进入休眠停止并丢弃 Brain 实例；宿主唤醒且不在 limbo 时重新创建，已记下的出生点继续有效。[安装与重建](../../../../raw/current/scripts/entityscript.lua#L1129-L1172)、[休眠与唤醒](../../../../raw/current/scripts/mainfunctions.lua#L696-L743)、[启动顺序](../../../../raw/current/scripts/brain.lua#L206-L225)、[写点](../../../../raw/current/scripts/brains/shroudenbrain.lua#L93-L95)、[保留原点](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73)

### 追击和远攻请求

第一支为 `ParallelNodeAny`，先访问 `ChaseAndAttack(self.inst)`，同一轮再检查远攻条件。追击验证当前目标，未传找新目标回调或追击时限；无可用目标时节点会失败。对存活目标按距离移动或止步，调用 `combat:TryAttack()`。战斗组件在满足冷却、状态和攻击范围条件时发 `doattack`。并行节点在孩子失败时立即返回，因此追击失败的这一轮不会继续访问远攻分支。[树中顺序](../../../../raw/current/scripts/brains/shroudenbrain.lua#L52-L80)、[追击节点](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L63)、[移动与攻击](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L118)、[普通攻击请求](../../../../raw/current/scripts/components/combat.lua#L780-L795)、[事件与返回](../../../../raw/current/scripts/components/combat.lua#L829-L843)、[并行节点访问语义](../../../../raw/current/scripts/behaviourtree.lua#L661-L695)

远攻的 `ConditionWaitNode` 只在战斗冷却已过且仍有 `combat.target` 时测水平距离。距离至少为 `11 + 目标物理半径` 后，场内要求目标点也在场内，未额外设上界；场外要求距离严格小于 `20 + 目标物理半径`，该回调未再对目标点做场地判断。符合时发 `dofarattack`，回调最后仍返回 `false`，等待节点保持 `RUNNING`。状态图的全局接收器再要求存活且非忙碌，选招另看目标有效性和阶段，未解锁时可以没有动作。[远攻回调](../../../../raw/current/scripts/brains/shroudenbrain.lua#L56-L79)、[水平距离](../../../../raw/current/scripts/entityscript.lua#L1443-L1450)、[默认攻击距离](../../../../raw/current/scripts/tuning.lua#L9753-L9760)、[等待节点返回](../../../../raw/current/scripts/behaviourtree.lua#L242-L253)、[状态图选招](../../../../raw/current/scripts/stategraphs/SGshrouden.lua#L11-L85)、[状态图接收](../../../../raw/current/scripts/stategraphs/SGshrouden.lua#L110-L120)

### 面向吞入者和游荡

当上支让出优先级，第二支先访问 `FaceEntity`，优先从 `lasttargetGUID` 找仍有 `devoured` 状态的对象，落空再从小组找最近的被吞入者。在 Boss 存活且无战斗目标时继续盯被吞入者；名单至多一人时，把剩余冷却维持在现有值与最小攻击周期的 `0.667` 倍两者较高者。节点只在状态有 `canrotate` 时实际转向。吞入状态结束后，若目标尚活且场内目标留场，或在场外且距离严格小于 30，调用 `combat:SetTarget` 重新尝试仇恨；战斗组件仍有自己的目标门禁。[候选与保留](../../../../raw/current/scripts/brains/shroudenbrain.lua#L9-L50)、[冷却计算](../../../../raw/current/scripts/components/combat.lua#L126-L144)、[仇恨门禁](../../../../raw/current/scripts/components/combat.lua#L471-L480)、[面向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55)、[场外阈值](../../../../raw/current/scripts/tuning.lua#L9765-L9769)

面向节点未失败时，并行的 `ActionNode` 会发 `targetdevoured` 并置为成功；并行组保持运行期间会跳过已成功的动作。因此事件发生于该分支的一次有效进入，分支重置后才可再次发出。门户循环或收尾可以用它调整后续挑衅。前两支都让出时，`Wander` 用出生点和距离 8 决定返家方向；越出 8 时在选路阶段走向出生点，阈值内仍可尝试普通游荡路径。[并行面向与游荡接入](../../../../raw/current/scripts/brains/shroudenbrain.lua#L81-L88)、[动作结果](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)、[并行状态保留](../../../../raw/current/scripts/behaviourtree.lua#L649-L689)、[门户事件接收](../../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1560-L1567)、[门户收尾接收](../../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1620-L1635)、[游荡距离阈值](../../../../raw/current/scripts/behaviours/wander.lua#L86-L103)、[返家](../../../../raw/current/scripts/behaviours/wander.lua#L110-L121)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核验实际安装与休眠重建、优先和并行访问规则、远攻距离、吞入面向与冷却、游荡返回及事件消费者。
- 未覆盖：游戏中的具体唤醒时刻、网络延迟和路径选择表现。
- 游戏运行：未运行。本文用于查阅原版节点，没有可执行的接入示例。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
