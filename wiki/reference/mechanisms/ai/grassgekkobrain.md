---
title: 草壁虎行为树
created: 2026-11-22
updated: 2026-11-22
type: mechanism
summary: 查草壁虎优先逃开谁、看到玩家何时跑，以及安全后怎样使用群体中心游荡。
aliases: [grassgekkobrain, 草壁虎行为树, 草壁虎怎么逃跑, 草壁虎为什么乱跑, 草壁虎聚群]
tags: [mechanism, ai]
dst_build: "steam-buildid:26474873"
sources: [prefabs/grassgekko.lua, brains/grassgekkobrain.lua, behaviours/runaway.lua, behaviours/wander.lua, behaviourtree.lua, simutil.lua, components/herd.lua, components/herdmember.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 草壁虎行为树

## 快速判断

- [[reference/prefabs/grassgekko|草壁虎]]在主模拟挂 `grassgekkobrain`。惊慌和电围栏惊慌优先，之后先躲 `scarytoprey`，再躲 `player`。掉草还需[[reference/stategraphs/SGgrassgekko|状态图]]执行受惊帧。[宿主](../../../../raw/current/scripts/prefabs/grassgekko.lua#L154-L169)、[根顺序](../../../../raw/current/scripts/brains/grassgekkobrain.lua#L33-L45)

## 关键流程

- 根优先节点周期 0.25 秒。两个撤离节点都在半径 7 内找可见候选，用 `RunAway` 的字符串参数形式，按指定标签查找且排除 `NOCLICK`。距离该威胁严格超过 12 时停止并返回成功；当前威胁失效也会停车。首个 `scarytoprey` 节点的附加谓词恒真，第二个才按 `player` 扫描。[参数](../../../../raw/current/scripts/brains/grassgekkobrain.lua#L16-L23)、[根](../../../../raw/current/scripts/brains/grassgekkobrain.lua#L33-L45)、[优先重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L638)、[标签解释](../../../../raw/current/scripts/behaviours/runaway.lua#L4-L27)、[可见性](../../../../raw/current/scripts/simutil.lua#L31-L42)、[开始和结束](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L182)
- 玩家节点把名为 `NO_TAGS` 的表传给第七个参数 `fix_overhang`。该表开启地边修正，搜索排除表仍是字符串形式自带的 `NOCLICK`。撤离先用离开威胁的方向搜索可走偏移；找不到时会减少避障约束，只有该节点启用且判为不在地上才再试地边修正。最终无偏移会尝试原逃离角度。[调用](../../../../raw/current/scripts/brains/grassgekkobrain.lua#L33-L45)、[参数位置](../../../../raw/current/scripts/behaviours/runaway.lua#L4-L27)、[选角](../../../../raw/current/scripts/behaviours/runaway.lua#L44-L85)
- 两个逃离分支都让位后，`Wander` 读取 `knownlocations.herd`。有群坐标且距群严格超过 8 时才选回群方向。加入或更新群会写坐标，脱群会清掉。延时建群前或脱群后若无群坐标，节点以当前位置选游荡方向。根没有启用文件中声明的领袖跟随和牵引距离。[距离及函数](../../../../raw/current/scripts/brains/grassgekkobrain.lua#L7-L27)、[根](../../../../raw/current/scripts/brains/grassgekkobrain.lua#L33-L45)、[群坐标写入和清除](../../../../raw/current/scripts/components/herd.lua#L101-L138)、[群移动更新](../../../../raw/current/scripts/components/herd.lua#L230-L240)、[成员创建及离队](../../../../raw/current/scripts/components/herdmember.lua#L51-L70)、[游荡选点](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- 源码审阅：Steam build 26474873 的优先根、撤离标签与参数、地边修正和围群游荡。
- 未覆盖：障碍、船缘实机寻路和通用惊慌的全部来源。
- 游戏运行：未运行。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
