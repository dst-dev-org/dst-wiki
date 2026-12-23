---
title: "桦栗果精行为树（birchnutdrakebrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查桦栗果精何时记录生成点、优先回点或追击，以及怎样请求强制钻地退场。"
aliases: ["birchnutdrakebrain", "桦栗果精行为树", "桦栗果精生成点", "桦栗果精追击"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/birchnutdrakebrain.lua", "prefabs/birchnutdrake.lua", "stategraphs/SGbirchnutdrake.lua", "behaviours/leash.lua", "behaviours/chaseandattack.lua", "components/knownlocations.lua", "entityscript.lua", "mainfunctions.lua", "brain.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 桦栗果精行为树（birchnutdrakebrain）

## 快速判断

[[reference/prefabs/birchnutdrake|桦栗果精]]用 `birchnutdrakebrain`，根每 0.25 秒重评。普通惊慌和电围栏惊慌在前，之后按回生成点、追击、请求钻地的顺序选择。 [挂载](../../../../raw/current/scripts/prefabs/birchnutdrake.lua#L138-L142) · [实际树](../../../../raw/current/scripts/brains/birchnutdrakebrain.lua#L11-L30)

## 生成点、追击与离场

- `spawnpoint` 由 Brain 完成初始化时用果精当时的坐标写入。工厂阶段若还在等待首次睡眠状态，Brain 并未启动。离屏唤醒可重建 Brain 并重新记当时位置，原记录允许覆盖。这是果精自己的回点坐标。 [记点回调](../../../../raw/current/scripts/brains/birchnutdrakebrain.lua#L28-L30) · [Brain 启动](../../../../raw/current/scripts/brain.lua#L205-L218) · [构造门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) · [唤醒重建](../../../../raw/current/scripts/entityscript.lua#L1161-L1172) · [唤醒入口](../../../../raw/current/scripts/mainfunctions.lua#L730-L745) · [覆盖规则](../../../../raw/current/scripts/components/knownlocations.lua#L61-L69)
- 有回点记录时，`Leash` 初次评估距该点至少 20 才接管，走回 5 或更近时结束。追击用战斗组件当前目标，参数为 12 秒和距目标 21。该节点的追击耗时比较严格超过 12 秒，普通命中或落空事件会清计时起点。未进入回点和追击等更高优先节点时，末尾发 `exit`，带 `force` 和 `idleanim`，连隐藏状态也能接收这条请求。出土忙碌时可先缓存，实际状态切换见[[reference/stategraphs/SGbirchnutdrake#退场与死亡|退场与死亡]]。 [节点及退出请求](../../../../raw/current/scripts/brains/birchnutdrakebrain.lua#L11-L25) · [回点判据](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) · [距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L50) · [追击目标](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L53) · [计时清除](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) · [追击结束](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114) · [隐藏退出门禁](../../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L8-L16)

## 验证记录

- 2026-12-20，Steam build 27519578（R2-CARRY）：brain 的 ChaseAndAttack(self.inst, 12, 21) 不传第六参 walk；chaseandattack.lua 本版只把第 6 参改为可函数求值，nil 时 FunctionOrValue 与原 not self.walk 等价。entityscript.lua 新增 GetAngleToInst、mainfunctions.lua 的 SpawnPrefab 池化等变更不在记点/回点路径。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
