---
title: "波浪·琼斯手部状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查操作手与联网表现之间的事件、短动作第 18 帧与起锚入态、受困与回臂。"
aliases: ["SGwaveyjoneshand", "SGwaveyjoneshand_art", "波浪·琼斯手部状态图", "影手第18帧", "影手起锚和受困"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/waveyjones.lua, stategraphs/SGwaveyjoneshand.lua, stategraphs/SGwaveyjoneshand_art.lua, stategraph.lua, entityscript.lua, bufferedaction.lua, components/anchor.lua, components/timer.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 波浪·琼斯手部状态图

## 快速判断

[[reference/prefabs/waveyjones|波浪·琼斯]]的 `waveyjones_hand` 负责移动和提交，联网表现 `waveyjones_hand_art` 接收状态事件并回送动作帧。两图实装于不同实体，各自初态为 `idle`，生成臂和手后的初始化另让它们进 `in`。 [操作手接线](../../../raw/current/scripts/prefabs/waveyjones.lua#L239-L283) · [手部表现接线](../../../raw/current/scripts/prefabs/waveyjones.lua#L316-L363) · [初始化](../../../raw/current/scripts/prefabs/waveyjones.lua#L366-L376) · [表现实装初始化](../../../raw/current/scripts/prefabs/waveyjones.lua#L222-L237) · [两图定义](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L232) · [表现图](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L237)

## 事件、位移和动作

- 操作手的 `locomote` 先同步表现位置，非忙碌、有前进意图且还未移动时进 `premoving`。手向表现送入态事件，表现播爬行并把 `animover` 回给手，两层据此接续移动。表现用 Lua `parent` 反引操作手。 [移动入口](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L18-L35) · [操作手的移动状态](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L67-L96) · [表现移动状态](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L60-L97) · [互引与同步](../../../raw/current/scripts/prefabs/waveyjones.lua#L193-L237)
- 升帆、放锚、揭贴片、转向和熄灭映射 `short_action`。表现图进入 `short_action` 后，第 18 帧才给手发 `performbufferedaction`。手接收后调用实体当时的缓冲，随后清预留并尝试给琼斯送笑声，清理和笑声不看缓冲执行结果。实际动作仍有各自门禁。表现队列播完后先回表现空闲，再给手排 `animqueueover` 并直接调用 `resetposition`。 [动作映射](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L3-L13) · [操作手提交](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L98-L118) · [表现时间线](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L99-L126) · [当前缓冲](../../../raw/current/scripts/entityscript.lua#L1687-L1720) · [缓冲验证](../../../raw/current/scripts/bufferedaction.lua#L22-L46) · [排队](../../../raw/current/scripts/entityscript.lua#L1330-L1344) · [记录状态](../../../raw/current/scripts/stategraph.lua#L392-L399) · [局部事件门](../../../raw/current/scripts/stategraph.lua#L264-L272) · [回臂](../../../raw/current/scripts/prefabs/waveyjones.lua#L177-L192)
- 起锚单走 `loop_action_anchor`。入态发给表现，停止移动，有有效动作目标时先送 `startlongaction`，接着立即提交 `RAISE_ANCHOR`。提交失败回空闲，成功给琼斯送笑声并等待 `stopraisinganchor`。负责逐步起锚的是船锚组件。船锚移除拉锚者时回复该事件，手入后摇，表现播完先给手排 `animover`，再调用 `resetposition`。此操作手离开起锚态时清预留，离态没有调用 `RemoveAnchorRaiser`。 [起锚入态、收尾和离态](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L121-L172) · [起锚动作](../../../raw/current/scripts/actions.lua#L4893-L4895) · [锚端登记与退出](../../../raw/current/scripts/components/anchor.lua#L181-L214) · [锚端完成推进](../../../raw/current/scripts/components/anchor.lua#L217-L259) · [表现收招](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L128-L156)

## 受困、回臂与移除

- `trapped` 是全局事件，可打断当前状态。入态停下、清缓冲，排 `trappedtimer` 1 秒。先收到 `released` 会进 `trapped_pst`，表现收尾只排 `animover`，由手的该态回执切 `idle`。先处理该定时到期则进 `scared_relocate`，表现播完给手排 `animover` 后调用 `resetposition`。离开受困态停止其定时器。受困状态标签也暂停[[reference/mechanisms/ai/waveyjoneshandbrain|手部行为树]]中的操作和站定节点。 [全局事件](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L28-L30) · [受困分流](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L174-L229) · [两种动画回执](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L197-L232)
- 短动作、起锚后摇、受困超时的表现收尾都先排图事件，记录手的旧状态名。只要仍有臂引用，随后调用的 `resetposition` 就让手直接进 `in`，旧状态的局部回执会因状态名不符而跳过。它把手和表现对齐臂的坐标与朝向，尝试排 2 秒 `reactiondelay` 并暂锁表现朝向。同名定时器已存在时不会刷新。若无臂引用，`resetposition` 立即返回，手仍在原态时可处理已排的局部回执。家族收到 `onscared` 时，操作手和臂直接移除，表现进入自己的 `scared`，播完或提前离态都可删。操作手的 `onremove` 另清它当前记录的目标。 [复位](../../../raw/current/scripts/prefabs/waveyjones.lua#L177-L192) · [定时已有](../../../raw/current/scripts/components/timer.lua#L36-L49) · [退场派发](../../../raw/current/scripts/prefabs/waveyjones.lua#L39-L63) · [操作手清理](../../../raw/current/scripts/prefabs/waveyjones.lua#L269-L280) · [臂监听](../../../raw/current/scripts/prefabs/waveyjones.lua#L394-L399) · [表现退场](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L158-L178)

## 验证记录

- Steam build 26474873 静态核对两个图的接线、缓冲提交、起锚与受困事件。未运行游戏，未采样跺手、帧事件和船锚回调同时到达的实机顺序。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
