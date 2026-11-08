---
title: "舞台幕布与旁白状态图"
created: 2026-12-12
updated: 2026-12-12
type: stategraph
summary: "查舞台开合、旁白语气、说话打断与插曲收尾。"
aliases: [SGcharlie_stage_post, 舞台旁白, 幕布开合]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:26797476"
sources: [stategraphs/SGcharlie_stage_post.lua, prefabs/charlie_stage.lua, components/stageactingprop.lua, components/talker.lua, play_commonfn.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 舞台幕布与旁白状态图

## 快速判断

- 职责与适用：[[reference/prefabs/charlie-stage-post|舞台]] 的 `charlie_stage_post` 主模拟实例挂图，初态 `idle_open`。远端接入镜头和音乐后返回。[注册](../../../raw/current/scripts/prefabs/charlie_stage.lua#L675-L678) · [分端](../../../raw/current/scripts/prefabs/charlie_stage.lua#L595-L621) · [初态](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L186)
- 优先使用：幕布查 `stageactingprop` 启停回调，旁白查 `ontalk` 和剧本行的 `sgparam`。[启停](../../../raw/current/scripts/prefabs/charlie_stage.lua#L186-L195) · [台词](../../../raw/current/scripts/components/stageactingprop.lua#L346-L360)
- 重要副作用：全图 `ontalk` 只检查 `talking` 标签，仍可能打断带 `busy` 的开幕或插曲。[监听](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L5-L8) · [插曲](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L125-L138)
- 修改边界：`closed`、`open`、`on`、`talking` 都是状态标签。结束演出时，组件见 `on` 才要求切到 `narrator_off`。[结束演出](../../../raw/current/scripts/components/stageactingprop.lua#L240-L247)

## 关键流程

### 幕布与旁白开关

启用回调看到 `closed` 才切 `open`，播 `curtain_open` 后 `animover` 入 `idle_open`。禁用回调在不带 `closed` 时切 `close`，`animover` 才进带 `closed` 的 `idle_closed`。两个待机态随 `animover` 重入，闭幕待机每次有 1% 机会改播 `idle_closed2`。[闭幕待机与开幕](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L15-L59) · [闭幕](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L168-L180)

剧本动作 `stageon` 切 `narrator_on`，动画结束到 `idle_open_on`，两态都带 `on`。`stageoff` 切 `narrator_off`，入态已无 `on`，动画结束回 `idle_open`。[动作](../../../raw/current/scripts/play_commonfn.lua#L121-L130) · [打开旁白](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L65-L93) · [关闭旁白](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L150-L162)

### 说话与插曲如何退出

- 当说话者是舞台本身且 `talker` 发出 `ontalk`，未在 `talking` 时进 `narrate`。入态循环播动画，按 `data.sgparam` 选 `upbeat`、`mysterious` 或默认中性声。超时取 `1.5 + math.random() × 0.5` 秒，与事件的 `duration` 无关。收到 `donetalking` 或超时都回 `idle_open_on`。[发话](../../../raw/current/scripts/components/talker.lua#L214-L218) · [结束](../../../raw/current/scripts/components/talker.lua#L241-L245) · [旁白](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L99-L119)
- `stinger` 动作传入 `line.sound`。参数为 nil 时直接回 `idle_open_on`。有声时播放一次动画再排两次，发声后等 `animqueueover` 返回。图内未设逐帧事件或离态停声回调。[插曲](../../../raw/current/scripts/stategraphs/SGcharlie_stage_post.lua#L125-L144)

## 验证记录

- Steam build 26797476 核对幕布启停、演出动作、说话事件与插曲队列。
- 未覆盖各剧本的台词表和声音实际时长。
- 未运行游戏。

返回 [[index/reference/stategraphs/structures-and-environment-index|设施、环境与仪表状态图]]。
