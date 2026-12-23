---
title: "洞穴蠕虫状态图（SGworm）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查洞穴蠕虫的土堆、诱饵、攻击和防打断时序，以及觅食和死亡各在哪一帧结算。"
aliases: ["SGworm", "洞穴蠕虫状态图", "洞穴蠕虫攻击帧", "洞穴蠕虫诱饵", "蠕虫诱饵时间", "蠕虫出土时机"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/worm.lua", "brains/wormbrain.lua", "stategraphs/SGworm.lua", "stategraphs/commonstates.lua", "stategraph.lua", "components/combat.lua", "components/combat_replica.lua", "standardcomponents.lua", "util.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴蠕虫状态图（SGworm）

## 快速判断

[[reference/prefabs/worm|洞穴蠕虫]]主模拟装 `SGworm`，内部名 `worm`，初态 `idle`。土堆和诱饵带 `invisible`，通过图同步为实体标签，通常挡住战斗选敌及命中。出土攻击态的 `nohit` 只挡该图的受击转态，不能按同等防御理解。 [实际安装](../../../raw/current/scripts/prefabs/worm.lua#L374-L375) · [返回表](../../../raw/current/scripts/stategraphs/SGworm.lua#L548-L552) · [标签同步](../../../raw/current/scripts/stategraph.lua#L501-L523) · [切态提交](../../../raw/current/scripts/stategraph.lua#L550-L565) · [索敌门](../../../raw/current/scripts/components/combat_replica.lua#L311-L324) · [受攻击门](../../../raw/current/scripts/components/combat_replica.lua#L412-L429) · [本图受击](../../../raw/current/scripts/stategraphs/SGworm.lua#L9-L17)

## 钻地与诱饵

- 静止土堆的 `idle` 和步行首、中、末段都带 `dirt`、`invisible`、`noelectrocute`。图收到 `locomote`，有移动意图且当前空闲就开始钻行，移动中失去意图则走停止动画。默认土堆不主动开灯；本体灯由同步的开关和帧数驱动，两端本地渐变，最大半径 1.5。 [移动入口](../../../raw/current/scripts/stategraphs/SGworm.lua#L53-L67) · [土堆](../../../raw/current/scripts/stategraphs/SGworm.lua#L85-L139) · [走动与收尾](../../../raw/current/scripts/stategraphs/SGworm.lua#L373-L458) · [渐变](../../../raw/current/scripts/prefabs/worm.lua#L66-L109) · [两端装配](../../../raw/current/scripts/prefabs/worm.lua#L296-L314)
- `dolure` 的图级监听直接进 `lure_enter`，常规行为树的回家成功回调才派该事件。前摇入态打开采摘、切库存类碰撞、清理智光环并开灯。前摇播完转 `lure`，该态才随机计 20 至不足 40 秒。到时接仍带 `lure` 的 `lure_exit`，入态关灯，离态恢复虫身物理、负理智光环及不可摘。若从前摇或挂果中断到其它态，源态在未做交接标记时恢复虫身；这两个离态回调本身没有关灯。 [图级监听](../../../raw/current/scripts/stategraphs/SGworm.lua#L72-L76) · [行为树派发](../../../raw/current/scripts/brains/wormbrain.lua#L18-L28) · [切换函数](../../../raw/current/scripts/stategraphs/SGworm.lua#L19-L29) · [碰撞函数](../../../raw/current/scripts/standardcomponents.lua#L542-L556) · [库存碰撞](../../../raw/current/scripts/standardcomponents.lua#L647-L655) · [连续与中断](../../../raw/current/scripts/stategraphs/SGworm.lua#L460-L545) · [超时参数](../../../raw/current/scripts/tuning.lua#L1171-L1173) · [取样](../../../raw/current/scripts/util.lua#L547-L549)

## 攻击、取食和死亡

| 入口 | 执行时点 |
|---|---|
| `doattack` | 存活且不忙才处理。当前有 `lure` 就进会关灯的 `attack_pre`，其动画结束后进攻击；其它态直接进入攻击。攻击入态开始冷却，第 25 帧无参 `DoAttack()` 尝试打当时的战斗目标。图没有缓存攻击事件提交的目标，目标已换或不满足命中门时，结算可变。攻击态全程 `nohit`，第 35 帧才加 `noelectrocute`。 [事件](../../../raw/current/scripts/stategraphs/SGworm.lua#L3-L7) · [前摇和出手](../../../raw/current/scripts/stategraphs/SGworm.lua#L260-L308) · [命中前检查](../../../raw/current/scripts/components/combat.lua#L1059-L1079) · [读取与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `attacked` | 本图先排死亡和 `invisible`。接着先尝试通用受击电击分支；未走该分支且没有 `busy` 或 `nohit` 才转 `hit`。因此出土攻击虽可受伤，自己不会因此转常规受击，电击仍要单独查门禁。 [事件](../../../raw/current/scripts/stategraphs/SGworm.lua#L9-L17) · [图级监听](../../../raw/current/scripts/stategraphs/SGworm.lua#L66-L76) · [受击态](../../../raw/current/scripts/stategraphs/SGworm.lua#L339-L370) |
| `PICKUP`／`PICK`／`HARVEST` 与 `EAT` | 取物三种动作共用忙碌的 `action`，第 10 帧加 `nohit`，第 15 帧才尝试动作，第 19 帧加 `noelectrocute`。吃食独立进 `eat`，该态没有忙碌标签，第 60 帧先加 `nohit` 再尝试动作，第 65 帧才加 `noelectrocute`。转态早于提交帧时不能依赖该帧执行。 [动作映射](../../../raw/current/scripts/stategraphs/SGworm.lua#L45-L51) · [取物](../../../raw/current/scripts/stategraphs/SGworm.lua#L142-L180) · [吃食](../../../raw/current/scripts/stategraphs/SGworm.lua#L184-L220) |
| `death` | 共用死亡事件接到本图死亡态。入态卸碰撞、停止运动并调用 `DropLoot()`，不等死亡动画播完。灭火辅助只在有 `burnable` 时有效，主要用于同图的可燃镀金变体。普通型不装 `burnable`。 [死亡接线](../../../raw/current/scripts/stategraphs/SGworm.lua#L66-L71) · [共用事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) · [掉落](../../../raw/current/scripts/stategraphs/SGworm.lua#L311-L337) · [灭火门禁](../../../raw/current/scripts/stategraphs/SGworm.lua#L31-L43) · [共用构造收尾与普通工厂](../../../raw/current/scripts/prefabs/worm.lua#L357-L399) · [变体可燃](../../../raw/current/scripts/prefabs/worm.lua#L487-L508) |

## 验证记录

- Steam build 26474873 静态核对已接入口、标签和提交帧，未运行游戏。异常状态完整组合和动画资源本身未核。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
