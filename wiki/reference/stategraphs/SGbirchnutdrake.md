---
title: "桦栗果精状态图（SGbirchnutdrake）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查桦栗果精的出土保护、近身与跳击的攻击帧，以及隐藏期间对钻地请求的处理。"
aliases: ["SGbirchnutdrake", "桦栗果精状态图", "桦栗果精出土帧", "桦栗果精跳击", "桦栗果精钻地"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/birchnutdrake.lua", "stategraphs/SGbirchnutdrake.lua", "stategraphs/commonstates.lua", "components/combat.lua", "entityscript.lua", "stategraph.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 桦栗果精状态图（SGbirchnutdrake）

## 快速判断

[[reference/prefabs/birchnutdrake|桦栗果精]]主模拟挂 `SGbirchnutdrake`，图内名 `birchnutdrake`，起点为 `spawn`。出入土与攻击由这张图结算，守生成点与退场请求见[[reference/mechanisms/ai/birchnutdrakebrain|桦栗果精行为树]]。 [挂载](../../../raw/current/scripts/prefabs/birchnutdrake.lua#L138-L142) · [图定义](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L264)

## 出土与攻击

| 阶段 | 门禁与时序 |
|---|---|
| 出土 | `spawn` 隐藏、不可攻击、不可电击并带忙碌标志，播完转 `enter`。出土动画第 2 帧撤 `invisible`，第 12 帧撤 `noattack`，第 27 帧撤 `noelectrocute`。`hidden` 和 `busy` 留到切态，动画结束进 `idle`。 [出生状态](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L68-L88) · [出土状态](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L107-L136) |
| 选攻击 | `doattack` 只在存活且不忙时选招。`TryAttack` 传目标，`ForceAttack` 后备可发无目标事件。图补空事件表但不补 `target`，没有目标字段时直接调用 `data.target:IsValid()` 会报错。已传的目标有效且距果精至少 2 才进跳击，更近或引用已失效则进近战。两种攻击缓存事件目标，第 12 帧按保存引用尝试命中，失效引用会被命中门禁挡下。 [两种请求](../../../raw/current/scripts/components/combat.lua#L829-L851) · [事件表](../../../raw/current/scripts/stategraph.lua#L463-L470) · [分派](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L26-L37) · [严格距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [近战缓存](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444) · [近战帧](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L232-L241) · [命中门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1070) |
| 跳击 | 入态停步并关闭地面速度倍率。第 3 帧设向前的速度覆盖，第 12 帧尝试命中，第 25 帧清速度覆盖并停步。动画播完回空闲，正常离开或中途离态都会再清覆盖、停步并恢复地面倍率。 [跳击入态、帧与离态](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L189-L229) |

## 退场与死亡

- `exit` 和 `gotosleep` 共用退场入口。隐藏时普通请求被跳过，带 `force` 的请求仍可接收。非忙且未死可直切退场，遇到忙碌或死亡分支且尚无 `exit` 标签时记入图内内存，等下次进入空闲读取。`idleanim` 先走 `exit_pre` 播一次空闲动画。 [事件和入空闲](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L8-L23) · [空闲消费](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L45-L58) · [退场前摇](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L138-L154)
- `exit` 入态停步、提质量并熄火，第 20 帧卸碰撞，第 43 帧加不可见，播完直接移除。死亡走通用状态，入态掉落，第 1 帧还有果精的卸碰撞和死亡声事件。 [钻地退场](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L156-L187) · [通用死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) · [死亡帧](../../../raw/current/scripts/stategraphs/SGbirchnutdrake.lua#L242-L249)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
