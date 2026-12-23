---
title: "洞穴巨虫尾部状态图（SGworm_boss_tail）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查洞穴巨虫尾部在区段消化后何时吐出、退态如何补吐、普通与枯萎占位产物，以及移动撤尾和尾部受击动作。"
aliases: ["SGworm_boss_tail", "洞穴巨虫尾部状态图", "洞穴巨虫尾部吐出帧", "枯萎洞穴巨虫吐绝望螨", "洞穴巨虫尾部退场"]
tags: [state-machine, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGworm_boss_tail.lua", "prefabs/worm_boss.lua", "prefabs/worm_boss_util.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴巨虫尾部状态图（SGworm_boss_tail）

## 快速判断

- 普通 `worm_boss_tail`、枯萎 `worm_boss_shadow_tail` 在主模拟安装同一张 `SGworm_boss_tail`。图内名 `worm_boss_tail`，默认 `idle`。`SpawnTail` 接上主体 `worm` 和区段结束土堆 `dirt`，将正常新尾引向 `idle_pre`，instant 重建直接进入 `idle`。[工厂挂载](../../../raw/current/scripts/prefabs/worm_boss.lua#L898-L916)、[出尾接线](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L504-L526)、[图定义](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L150)
- 尾部 `spit` 在入状态后第 14 帧调用 `SpitAll`，离开状态时若仍有 `worm.devoured` 记录再调用一次。吐出目标与生成物由主体数据决定，布置尾部动作时须保留区段接线。[状态](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L65-L89)、[主体吐出](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L203-L279)
- 尾部还能响应土堆派发的 `attacked` 与普通土堆同步来的 `sync_electrocute`。尾图的 `death` 也用于存活移动时收起旧尾，整只巨虫的生命和主体掉落由控制器处理。[受击派发](../../../raw/current/scripts/prefabs/worm_boss.lua#L1235-L1265)、[移动撤尾](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1491-L1508)、[主体掉落](../../../raw/current/scripts/prefabs/worm_boss.lua#L306-L342)

## 关键流程

### 吐出与清场

| 入口／条件 | 尾部状态和结果 |
|---|---|
| `SpawnTail`／区段末端就绪 | 正常生成播 `tail_idle_pre`，状态标记为 `idle`、`canrotate`、`busy`。动画完进可接动作的 `idle`。重建直接进 `idle`。[尾部接线](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L504-L526)、[待机状态](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L35-L63) |
| 区段消化到尾部 | 区段消化流程在有 `inst.tail` 时发 `spit`，全局处理直接切状态。进状态播放 `tail_spit`，第 14 帧调用 `SpitAll(inst.worm)`；动画结束回待机。若被其它状态切走且主体还留有 `devoured`，`onexit` 调用同一结算，不能只搬第 14 帧。[区段派发](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1141-L1177)、[全局事件](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L12-L20)、[吐出与退态](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L65-L89) |
| 尾吐的目标与产物 | `SpitAll` 读主体 `devoured`，对仍在本虫吞噬状态的玩家或 `devourable` 发 `spitout`。非头吐且尾仍存在时，每个空占位由普通型排出 3 份 `poop`，枯萎型排出 2 只 `fused_shadeling_bomb`，狂暴枯萎排出 3 只。如果当前战斗目标有效，绝望螨收到 `setexplosiontarget`；清 `devoured` 后再处理主体物品栏。生成物自身的时钟与引信见 [[reference/prefabs/ruins-shadelings|绝望螨]]。[活体吐出](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L203-L223)、[产物和清记录](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L225-L279) |
| 移动撤尾／死亡区段 | 主体更新在活体旧尾区段开始移动时发 `death`、清主体尾引用并从区段表移除；死亡序列也会发 `death`。尾图已有 `dead` 时不会重入，初次进入播 `tail_idle_pst`，让结束土堆播 `dirt_move`。动画结束把该土堆改到 `dirt_pst_slow` 并设 `notarget`，清 `worm.tail` 后移除尾部，土堆稍后按自己的动画回调自删。[移动与死亡派发](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1491-L1515)、[死亡区段通知](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1347-L1351)、[尾图死亡门](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L16-L20)、[尾部与土堆退场](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L129-L146)、[土堆自删](../../../raw/current/scripts/prefabs/worm_boss.lua#L1195-L1204) |

### 受击与电击窗口

- 尾所在区段的土堆受击回调可通知尾 `attacked`，尾只有在非 `busy` 时进 `hit`，`tail_hit` 播完回待机。普通土堆的电击同步亦可进入非忙状态，或覆盖已有 `hit` 且尚非 `electrocute` 的状态。电击持续时间交给 `CalcEntityElectrocuteDuration`，到时播 `tail_shock_pst`，动画队列完成再回待机。[土堆分发](../../../raw/current/scripts/prefabs/worm_boss.lua#L1207-L1266)、[状态门](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L22-L32)、[受击与电击动作](../../../raw/current/scripts/stategraphs/SGworm_boss_tail.lua#L91-L127)

## 验证记录

- 源码审阅：Steam buildid 26474873，核对两型挂载、区段发出尾吐与撤尾事件、吐出帧与退态、产物及受击电击分支。
- 未覆盖：同帧重复吐出事件与清尾引用的竞态、实际动画和音效资源、绝望螨生成后的行为。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
