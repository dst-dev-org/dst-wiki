---
title: "桦栗果精（birchnutdrake）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查发怒桦栗树的三路召唤、桦栗果精的索敌和退场，以及击杀时的桦栗果与树枝掉落。"
aliases: ["birchnutdrake", "桦栗果精", "毒桦树召唤", "桦栗果精掉落", "桦栗果精钻地"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/birchnutdrake.lua", "prefabs/deciduoustrees.lua", "components/deciduoustreeupdater.lua", "components/combat.lua", "components/lootdropper.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 桦栗果精（birchnutdrake）

## 快速判断

- 发怒桦栗树通过周期、目标靠近和点燃三条路径召唤桦栗果精。两种成批召唤会传树的当前或上一目标，周期召唤会自行找目标。 [周期与靠近](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L211-L282) · [点燃一批](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L296-L324)
- 果精躲避威胁、守生成点并可自行钻地离场。击杀走死亡掉落，钻地走直接移除。[[reference/stategraphs/SGbirchnutdrake|桦栗果精状态图]]对照出土、攻击和退场帧，[[reference/mechanisms/ai/birchnutdrakebrain|桦栗果精行为树]]说明追击与回点。 [挂载](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L138-L142)

## 注册与掉落

`birchnutdrake` 的简中名为“桦栗果精”。主模拟装生命 50、走速 3.5、攻击 5、基础攻击距离 2.5、命中距离 3、攻击间隔 2 秒。原始死亡掉落表抽一件，权重为 0.4 的[[reference/prefabs/acorn|桦栗果]]或权重为 0.6 的树枝。实体可燃、可冻结，死亡回调在半秒后检查是否仍燃烧并熄灭。 [注册](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L161) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L342185-L342187) · [掉落与属性](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L112-L136) · [权重抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L112) · [燃烧与冻结](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L144-L151) · [死亡熄火](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L71-L79)

## 从桦栗树发怒到召唤

普通大树有叶、伐木者年龄至少 3 天时，砍倒可按季节与伐木者条件掷幸运判定。成功会在附近 30 内为最多 3–4 个合格候选排 1–4 秒后的变树任务。任务到点再检查目标树的动画组与叶况。开始变树后第 26 帧装树端战斗和更新组件，组件再等 19 帧开始更新。作祟也有强制进入发怒的分支。 [砍倒与排程](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L528-L575) · [变树装配](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L789-L851) · [更新启动](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L16-L37) · [作祟分支](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L1275-L1279) · [日期常量](../../../raw/current/scripts/tuning.lua#L2911-L2917)

| 触发 | 生成与接敌 |
|---|---|
| 周期 | 更新启动后先等约 1 秒，按幸运判定选每轮 1 或 2 只，逐次更新生成。每轮结束后重排 12±3 秒，靠近触发的成批召唤也会改写该倒计时。周期果精带 28 单位的索敌覆盖范围，生成后通过零延时任务寻找可攻击目标和建议仇恨。 [更新与数量](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L211-L235) · [初次索敌](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L146-L163) · [常量](../../../raw/current/scripts/tuning.lua#L2919-L2930) |
| 近目标 | 树在当次和上次扫描都有目标且距离上次根刺攻击超过 2.3 秒时，先发根刺。当次目标距树严格小于 3.5 且本次更新组件启动以来未触发过这一批时，再排每 6 帧生成一只，共 3–5 只。两次扫描的对象可以不同。 [目标与根刺](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L238-L281) · [批次执行](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L165-L189) · [常量](../../../raw/current/scripts/tuning.lua#L2919-L2926) |
| 点燃 | 点燃回调调用更新组件。组件处于发怒时重排一批 3–5 只，每 6 帧一只，独立于近目标批次。两种成批路径都先尝试落在树周围的可行点，找不到则用记录的树位置，携带创建时树的当前或上一目标，否则在零延时回调中找严格小于 30 的最近可见活玩家作为建议目标。 [点燃入口](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L899-L906) · [两种批次](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L165-L189) · [点燃批次](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L296-L324) · [最近玩家](../../../raw/current/scripts/simutil.lua#L64-L90) |

树恢复普通态、砍倒或烧毁而卸掉更新组件时，组件停止巡检并取消近目标和点燃两批待生成任务。组件离屏休眠满 1 秒也走同一停机清理；若在停机前醒来，则只取消该停机任务。树本体另有唤醒检查，超过发怒时长时恢复普通树，曾燃、仍燃、已烧毁或成桩则直接卸掉更新和战斗组件。更新组件仍在时，自己的唤醒回调可以重启巡检。已生成的果精由自身状态图与行为树清理。 [停止与休眠](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L39-L87) · [砍倒](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L577-L598) · [烧毁](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L689-L723) · [恢复普通树](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L874-L895) · [唤醒到期](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L956-L971)

更新循环发现发怒超时时，先清组件自己的发怒标志并取消待变树任务。树本体仍标发怒、未燃烧、未烧毁、未成桩，且没有待停任务时，才另排 0–2 秒后的树端 `StopMonster`。在清理发生前，两批已经排下的召唤任务仍按各自的计数执行。树端停机若仍判发怒，会卸更新组件，取消未完成的两批。 [更新超时](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L192-L209) · [待停回调](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L141-L144) · [停机卸组件](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L874-L895) · [批次取消](../../../raw/current/scripts/components/deciduoustreeupdater.lua#L39-L67)

## 自身索敌

- 自行重选周期为 1 秒。非隐藏时在普通半径 10.5 或召唤端赋的覆盖范围内找可攻击的战斗实体，排除墙、果精和 `INLIMBO`。保留已有目标时，果精的回调先排除退场状态。非隐藏时再查对象活着、通过 `CanTarget` 且距果精严格小于 20。仅隐藏且未退场时可跳过回调内部的细查，外层仍要求对象有效、未进 `INLIMBO`、有战斗组件且通过 `CanBeAttacked`。 [重选与保留](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L15-L40) · [外层留敌检查](../../../raw/current/scripts/components/combat.lua#L309-L343) · [周期](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L122-L130) · [基础半径](../../../raw/current/scripts/tuning.lua#L2919)
- 受击尝试直接设攻击者，再以 15 为基础半径向至多 10 个通过建议门禁的活果精分享。创建 5 秒后才装失去目标的事件监听，回调在存活时长严格超过 5 秒时请求退场。该监听与行为树的强制退场分支分别生效。 [受击与失敌](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L42-L55) · [监听安排](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L126-L130) · [分享门禁](../../../raw/current/scripts/components/combat.lua#L188-L238)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
