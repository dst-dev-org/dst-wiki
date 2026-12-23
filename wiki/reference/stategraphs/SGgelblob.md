---
title: "恶液状态图（SGgelblob）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查恶液出场第 36 帧解除保护、吞吐与缩体的触发侧、电击后摇第 4 帧降血，以及死亡清理的执行时点。"
aliases: [SGgelblob, 恶液状态图, 恶液落地帧, 恶液电击后摇, 恶液吐出]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGgelblob.lua, stategraphs/commonstates.lua, prefabs/gelblob.lua, components/gelblobspawner.lua, components/health.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 恶液状态图（SGgelblob）

## 快速判断

- `SGgelblob` 由[[reference/prefabs/gelblob|恶液本体]]安装，默认 `idle`，公共入口为 `attacked`、`electrocute`、`death`，本体另直接派发 `jiggle` 或切状态。主体和背层共用带体型后缀的动画，由两套 AnimState 同时播放。接触、消化、缩体结算与掉落由本体处理。 [事件和双层动画](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L3-L27) · [初态](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L364) · [装配](../../../raw/current/scripts/prefabs/gelblob.lua#L592-L611)

## 出场和受击

| 状态与入口 | 时点和执行 |
|---|---|
| `spawndelay` | 洞穴生成器创建后传随机延时，直接不传时默认 1 秒。入态隐藏本体、关影子和负理智光环，带 `spawning`、`busy`、`noattack`、`temp_invincible`、`invisible`、`noelectrocute`。时间到记正常过渡并转 `spawn`；离态显形及开影，未走正常过渡则直接恢复通常的负理智光环。 [调用](../../../raw/current/scripts/components/gelblobspawner.lua#L181-L187) · [延时态](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L49-L72) |
| `spawn` | 入态播出场、缩影、换较小的负理智光环。第 32 帧恢复通常光环，第 36 帧撤 `noattack`、`temp_invincible`、`spawning`、`noelectrocute`，影子恢复全尺寸。此帧有接触任务才立即扫并重启其计时，状态仍带 `busy`。播完进空闲，提前离态也恢复影子尺寸及光环。 [出场](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L74-L121) · [落地扫描](../../../raw/current/scripts/prefabs/gelblob.lua#L187-L191) · [生命无敌门](../../../raw/current/scripts/components/health.lua#L486-L490) |
| `hit` 与 `jiggle` | 普通受击先试电击，失败再看受击恢复及忙标签。抖动只在存活且不忙或允许打断时受理。两态入态皆带 `hit`、`busy`，第 6 帧才加 `caninterrupt`，播完回空闲。 [受击共用门](../../../raw/current/scripts/stategraphs/commonstates.lua#L280-L321) · [抖动门](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L5-L14) · [两态](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L124-L174) |

## 吞吐与变体型

- `spit` 只负责动画和音效，播完回空闲。悬浮周期达到吐出分支时，宿主在进入 `spit` 后另排 38 帧的任务，最后一次消化、偷装和吐出都由该任务调用。仅离开动画状态不清该任务，宿主释放分支会清掉。 [吐出态](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L176-L193) · [宿主排程](../../../raw/current/scripts/prefabs/gelblob.lua#L266-L286) · [清任务](../../../raw/current/scripts/prefabs/gelblob.lua#L223-L234)
- `shrink_med`、`shrink_small` 由减血跨界调用，`grow_med`、`grow_big` 由小块回吸跨界调用。四态在入态时切对应体型、播过渡并带 `hit` 与 `busy`，第 8 帧才允许打断，播完回空闲。释人、偷装备、抛块与回血时点以本体回调为准。 [缩长入口](../../../raw/current/scripts/prefabs/gelblob.lua#L371-L435) · [缩体](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L195-L247) · [成长](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L249-L301)

## 电击和退场

- 电击受击入口和独立电击事件各走公共门，包括装备绝缘、状态允许及对应恢复检查。电击循环超时转 `electrocute_pst`，前后两态带 `electrocute`，所以期间的悬浮周期更新只发准备吐出事件。后摇第 4 帧，若当前生命仍高于最大生命的九分之一，就暂撤单击上限、请求扣到该值，再恢复原上限。该负生命变化可经本体降级直接切缩体并抛块。 [电击入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L280-L291) · [独立事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L327-L348) · [循环超时](../../../raw/current/scripts/stategraphs/commonstates.lua#L1509-L1554) · [后摇态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1570-L1595) · [第 4 帧](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L336-L361) · [宿主周期](../../../raw/current/scripts/prefabs/gelblob.lua#L273-L285) · [缩体处理](../../../raw/current/scripts/prefabs/gelblob.lua#L371-L414)
- 主体死亡事件处理释人、掉装备和掉落。休眠死亡时宿主当场移除。留在场上的主体进入 `death`，动画按小体型播，第 10 帧关闭影子，播完移除。调度的 `DoDespawn` 也尝试进入死亡流程，预先清概率掉落表并标记退场，实际扣血仍可被出场无敌暂挡。 [主体死亡与回收](../../../raw/current/scripts/prefabs/gelblob.lua#L310-L335) · [共用死亡入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L372-L385) · [死亡态](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L303-L333) · [Kill](../../../raw/current/scripts/components/health.lua#L529-L536) · [无敌检查](../../../raw/current/scripts/components/health.lua#L614-L631)

## 验证记录

- 2026-11-22，Steam buildid 26474873。审阅整张图、装配点及相关宿主和通用事件，帧号取脚本时间线。动画资源、客户端表现和实机触发留待运行验证。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/special-encounters-index|拟态与特殊遭遇状态图]]。
