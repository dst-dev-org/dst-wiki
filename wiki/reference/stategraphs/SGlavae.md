---
title: "岩浆虫状态图（SGlavae）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查岩浆虫跳击与回池、宠物吃食和拾取的动作提交帧，以及冻碎如何决定死亡结算。"
aliases: ["SGlavae", "岩浆虫状态图", "岩浆虫跳击帧", "岩浆虫冻碎", "宠物岩浆虫吃食帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavae.lua", "prefabs/lavae_pet.lua", "stategraphs/SGlavae.lua", "stategraphs/commonstates.lua", "components/freezable.lua", "components/combat.lua", "components/health.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 岩浆虫状态图（SGlavae）

## 快速判断

[[reference/prefabs/lavae|龙蝇岩浆虫和宠物岩浆虫]]均装配 `SGlavae`，内部图名 `lavae`，从 `idle` 开始。两类宿主通过各自的[[reference/mechanisms/ai/lavaebrain|行为树]]请求行动。图内处理回家、进食、亲昵及拾取四个缓冲映射，通用攻击事件单独接入。 [两种接入](../../../raw/current/scripts/prefabs/lavae.lua#L138-L146) · [宠物接入](../../../raw/current/scripts/prefabs/lavae_pet.lua#L124-L142) · [事件与动作](../../../raw/current/scripts/stategraphs/SGlavae.lua#L19-L35) · [图定义](../../../raw/current/scripts/stategraphs/SGlavae.lua#L521-L529)

## 行动和提交时点

| 入口 | 实际结算 |
|---|---|
| `doattack` | 通用事件允许活体非忙，也接受带 `hit` 且非电击的忙碌态。入场停止移动、关闭地面速度倍率并开启攻击。第 16 帧给前向电机覆盖 20，第 21 帧无参 `DoAttack()` 读**当时的战斗目标**并尝试命中，第 23 帧正常清覆盖、落地。离态还原地面倍率并停止移动，动画队列播完转挑衅。 [事件门](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [攻击态](../../../raw/current/scripts/stategraphs/SGlavae.lua#L102-L143) · [取目标和命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `GOHOME` | 停步并播放挑衅，动画结束才提交。若目标当时还有 `spawner`、`childspawner` 或 `hideout`，动作交给相应组件；三者都没有时给目标发 `onwenthome` 并移除岩浆虫。 [返回态](../../../raw/current/scripts/stategraphs/SGlavae.lua#L146-L171) · [提交分流](../../../raw/current/scripts/actions.lua#L2957-L2976) |
| `EAT`／`PICKUP`／`NUZZLE` | 进食动作第 40 帧提交，20／35 帧只是音效。拾取第 20 帧提交。亲昵在动画结束提交后转空闲，通用亲昵动作有目标便报成功。 [进食和拾取](../../../raw/current/scripts/stategraphs/SGlavae.lua#L470-L517) · [亲昵](../../../raw/current/scripts/stategraphs/SGlavae.lua#L356-L377) · [亲昵动作](../../../raw/current/scripts/actions.lua#L4077-L4082) |

- 宿主在 `walk` 排每 3 帧一次的拖尾尝试，离态取消。尝试以 40% 概率生成[[reference/prefabs/lavae_move_fx|拖尾壳]]并记下刚试过的时刻。积雪严格高于 0.15 或世界湿度严格高于 15 时另播滋滋声。等待超时每次抽 2 至 4 秒；只有带饥饿组件才会按饥饿分段和概率挑乞食、跳跃或转圈。 [拖尾调度](../../../raw/current/scripts/stategraphs/SGlavae.lua#L37-L69) · [走路和退场](../../../raw/current/scripts/stategraphs/SGlavae.lua#L231-L257) · [空闲](../../../raw/current/scripts/stategraphs/SGlavae.lua#L73-L99)

## 受击、冻住与死亡

- 普通受击回调只切 `hit`，不从受击事件取新敌人。需活着且非忙，`frozen` 是可在忙碌中进受击态的例外。冻住的组件流程先停脑并清敌，图进入 `frozen` 则给生命副本写死亡并派 `inevitabledeath`。服务端此时仍可有生命；收到 `onthaw` 进 `thaw`，`unfreeze` 在这两个状态内才调用 `Kill()`。若受击使图先离开这两态，之后的 `unfreeze` 就缺少这两个本态回调。 [受击及死亡分派](../../../raw/current/scripts/stategraphs/SGlavae.lua#L3-L17) · [通用冻结入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L50-L59) · [冻结组件](../../../raw/current/scripts/components/freezable.lua#L248-L311) · [两态监听](../../../raw/current/scripts/stategraphs/SGlavae.lua#L293-L337)
- 死亡事件在冻结／解冻态进入 `thaw_break`，其余进 `death`。两态在入场即选宿主对应表并掉落。常规死亡入场撤碰撞；掉物和生命组件的移除安排各自处理。 [事件分派](../../../raw/current/scripts/stategraphs/SGlavae.lua#L11-L17) · [常规死亡](../../../raw/current/scripts/stategraphs/SGlavae.lua#L276-L291) · [冻碎](../../../raw/current/scripts/stategraphs/SGlavae.lua#L339-L354) · [生命组件退场](../../../raw/current/scripts/components/health.lua#L584-L608)

## 验证记录

- Steam build 26474873 静态核对两个宿主共用的攻击、动作提交和冻结事件。未运行游戏核验冻结时不同来源受击的可达性。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/boss-minions-index|首领随从状态图]]。
