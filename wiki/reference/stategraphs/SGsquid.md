---
title: "鱿鱼状态图（SGsquid）"
created: "2026-11-22"
updated: "2026-12-20"
type: "stategraph"
summary: "查鱿鱼三段近战、喷墨帧、吞鱼的掷骰与转竿，以及出场、打飞和灭灯。"
aliases: ["SGsquid", "鱿鱼状态图", "鱿鱼喷墨帧", "鱿鱼吞鱼帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/squid.lua, stategraphs/SGsquid.lua, components/combat.lua, components/oceanfishable.lua, components/oceanfishingrod.lua, actions.lua, stategraph.lua, entityscript.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 鱿鱼状态图（SGsquid）

## 快速判断

[[reference/prefabs/squid|鱿鱼]]主模拟装 `SGsquid`，图内名为 `squid`。`spawn` 事件转出场，入态禁点击并用 20 帧渐亮，自入态第 14 帧或提前离态恢复点击。死亡入态关闭眼光。 [挂载](../../../raw/current/scripts/prefabs/squid.lua#L180-L190) [出场事件](../../../raw/current/scripts/stategraphs/SGsquid.lua#L43-L45) [渐变](../../../raw/current/scripts/stategraphs/SGsquid.lua#L57-L97) [出场](../../../raw/current/scripts/stategraphs/SGsquid.lua#L217-L238) [死亡](../../../raw/current/scripts/stategraphs/SGsquid.lua#L703-L722) [返回](../../../raw/current/scripts/stategraphs/SGsquid.lua#L1135)

## 近战、喷墨与打飞

| 入口 | 时点与门禁 |
|---|---|
| `doattack` | 活体非忙或带 `hit` 且非电击时进近战，缓存事件目标并开始战斗计时。第 10、18、26 帧各尝试攻击缓存目标，只有缓存为空才由战斗组件改读当前目标。第 10 帧加前向速度，第 26 帧停车，离态还原地面倍率与电机覆盖。动画结尾以 20% 概率清敌并转挑衅。 [事件](../../../raw/current/scripts/stategraphs/SGsquid.lua#L33-L37) [近战](../../../raw/current/scripts/stategraphs/SGsquid.lua#L264-L316) [目标读取](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `TOSS`／`doink` | 非忙时 `TOSS` 处理函数直接切 `shoot`，但不返回目的态名。通用分派因此返回 `nil`，实体调用缓冲的 `Fail()` 后清字段。`shoot` 的目标在入态已缓存，清缓冲不取消该演出或第 15 帧的发墨尝试。另有活体非忙或受击非电击的 `doink` 事件入口。入态保存传入目标，空时取当时战斗目标，第 15 帧只查保存目标仍有效，再读取它届时的位置发墨并重开 10 至不足 13 秒 `ink_cooldown`。没发射便不会在这帧写计时。 [动作和事件](../../../raw/current/scripts/stategraphs/SGsquid.lua#L13-L41) [动作类型](../../../raw/current/scripts/actions.lua#L501) [通用分派](../../../raw/current/scripts/stategraph.lua#L430-L460) [失败与清缓冲](../../../raw/current/scripts/entityscript.lua#L1676-L1683) [发射](../../../raw/current/scripts/stategraphs/SGsquid.lua#L318-L354) |
| `fling` | 同类范围判定可直接令鱿鱼进此态。第一段暂停 Brain，以前向速度 10 移动并暂只保留地面碰撞，途中可切换水陆，0.35 秒后进入 `fling_pst`。后段第 8 帧重设常规碰撞，离态才恢复 Brain。第一段提前退出会清运动覆盖和临时碰撞，但其离态自身没有恢复 Brain。 [同类入口](../../../raw/current/scripts/prefabs/squid.lua#L230-L242) [两段](../../../raw/current/scripts/stategraphs/SGsquid.lua#L583-L700) |

## 进食、抢鱼与鱼竿

- `EAT` 按候选分三路：同时有 `oceanfish` 和 `oceanfishable` 标签走 `gobble`，否则有可钓组件走 `bitehook_pre`，其余走 `eat`。普通吃食第 14 帧执行缓冲。吞鱼入态尝试开 2 至不足 7 秒冷却，第 12 帧前扑，动画结束读当时缓冲的有效目标，按固定 30% 抽中才直接移除。若鱼已有钓竿则先接竿。鱼竿换到新目标时会走旧鱼的被吞回调，图再派指向钓者的受击事件并请求移除鱼。没抽中才标失败并向鱼派 `dobreach`。缺目标或目标失效没有失败标记，也可播放成功后段。 [三路](../../../raw/current/scripts/stategraphs/SGsquid.lua#L3-L12) [普通吃食](../../../raw/current/scripts/stategraphs/SGsquid.lua#L357-L376) [吞鱼](../../../raw/current/scripts/stategraphs/SGsquid.lua#L380-L438) [固定成功率](../../../raw/current/scripts/prefabs/squid.lua#L128-L130) [接竿](../../../raw/current/scripts/components/oceanfishable.lua#L67-L95) [鱼竿切换](../../../raw/current/scripts/components/oceanfishingrod.lua#L260-L277)
- 吞鱼成功演出逐个比较群成员和自身当时的 `foodtarget`。若先遍历到自身并清空该字段，后续同目标的成员可保留其引用。循环后再清自身。失败演出若缓存鱼有群则尝试改挑该鱼群的另一成员，找不到仍留原缓存。直接咬钩前摇入态就执行 `EAT`，普通动作如未走可食分支且两边都有可钓组件，会尝试接目标当前鱼竿。播完有竿走等待。该工厂没有配置挂竿时加 `partiallyhooked` 的回调，标签也可能从未存在；更新有竿但无该标签即回空闲。只有到 3 至不足 3.5 秒的等待时限仍带半钩标签才按超时分支跳离，等待中失去鱼竿也转跳离。未按标记正常离开等待会尝试脱钩，跳离演出结束也会清鱼竿并写最新吃食时间。 [成功及失败](../../../raw/current/scripts/stategraphs/SGsquid.lua#L441-L542) [EAT 兜底](../../../raw/current/scripts/actions.lua#L799-L810) [挂竿回调装配](../../../raw/current/scripts/prefabs/squid.lua#L266-L274) [挂竿通用消费](../../../raw/current/scripts/components/oceanfishable.lua#L67-L95) [钩态和清理](../../../raw/current/scripts/stategraphs/SGsquid.lua#L738-L849)

## 验证记录

- Steam build 26474873 静态核对攻击时点、墨汁生成、吞鱼和切钩门禁、出场和退场。未运行游戏，未回放抛物弹道或钓竿并发。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
