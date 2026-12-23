---
title: "克劳斯状态图（SGklaus）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查双爪与扑咬的命中尝试、宝石鹿号令、求援循环，以及带链复活、死亡第 27 帧掉钥（须脱链且仍可存档）与休眠留尸。"
aliases: [SGklaus, 克劳斯状态图, 克劳斯攻击帧, 克劳斯扑咬, 克劳斯宝石鹿号令, 克劳斯死亡帧]
tags: [state-machine, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGklaus.lua, stategraphs/SGdeer.lua, stategraphs/commonstates.lua, prefabs/klaus.lua, prefabs/deer.lua, prefabs/corpses_defs.lua, prefabs/corpses.lua, components/commander.lua, components/combat.lua, components/health.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 克劳斯状态图（SGklaus）

## 快速判断

- 主模拟[[reference/prefabs/klaus|克劳斯]]装 `SGklaus`，图内名为 `klaus`，公共 `init` 对活体进 `idle`，同图的 `klauscorpse` 进 `corpse_idle`。活体的高层请求来自[[reference/mechanisms/ai/klausbrain|行为树]]与 Prefab 组件。 [活体挂载](../../../raw/current/scripts/prefabs/klaus.lua#L608-L609) · [尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1121-L1126) · [尸体挂载](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) · [图入口](../../../raw/current/scripts/stategraphs/SGklaus.lua#L1123-L1126) · [初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- 查实际攻击落点看[双爪与扑咬](#双爪与扑咬)。入态缓存目标与命中帧上的战斗组件复查是两步。查冰火圈何时落地看[[reference/stategraphs/SGdeer#冰火施法|宝石鹿状态图]]。 [尝试命中](../../../raw/current/scripts/stategraphs/SGklaus.lua#L529-L559) · [命中距离与失败](../../../raw/current/scripts/components/combat.lua#L1059-L1098) · [落空回调](../../../raw/current/scripts/components/combat.lua#L1147-L1153)

## 双爪与扑咬

下列帧数均从该状态进入时起算，源码单位为 `FRAMES`。全局 `doattack` 在存活且非 `busy` 时进入攻击选择。有在册鹿且 `command_cd` 未生效时，先试选施法鹿，否则进双爪。`hit` 内收到 `doattack` 会先记入状态内存，于第 14 帧或动画结束再按待处理过渡、笑、扑咬和攻击的顺序处理。 [攻击选择](../../../raw/current/scripts/stategraphs/SGklaus.lua#L54-L93) · [全局门禁](../../../raw/current/scripts/stategraphs/SGklaus.lua#L145-L164) · [受击状态](../../../raw/current/scripts/stategraphs/SGklaus.lua#L228-L275)

| 状态 | 取目标与执行 | 命中后续及证据 |
|---|---|---|
| `attack` | 入态启动普通攻击冷却并保存 `combat.target`，第 16、27 帧各向同一保存目标调用 `DoAttack`。第 4 帧加入 `nosleep`、`nofreeze`。 | 第 40 帧的公共回调优先处理待睡，否则解除忙碌与两项保护。 [双爪](../../../raw/current/scripts/stategraphs/SGklaus.lua#L529-L565) · [公共待睡回调](../../../raw/current/scripts/stategraphs/commonstates.lua#L1692-L1699) |
| `attack_chomp` | `chomp` 事件在存活且非忙碌时找目标，其他情况先记 `wantstochomp`。若选出的对象与当前目标不同，`TryChomp` 先尝试 `SetTarget`。即使战斗组件拒绝换目标，状态仍保存选出的对象和入态速度，并启动 `chomp_cd`。第 26 帧仅在该对象仍有效时重算速度与朝向，否则沿用入态速度，速度为正才跳。 | 第 35 帧只查保存对象非 `nil`，临时用 `chomp_hit_range` 作攻击和命中范围，调用 `DoAttack` 复判后恢复常规范围。第 36 帧或提前离态时清跳跃、停移动并恢复地面速度倍率。 [选敌与换目标请求](../../../raw/current/scripts/stategraphs/SGklaus.lua#L95-L117) · [换目标门禁](../../../raw/current/scripts/components/combat.lua#L471-L480) · [扑咬事件](../../../raw/current/scripts/stategraphs/SGklaus.lua#L159-L165) · [入态及跳跃](../../../raw/current/scripts/stategraphs/SGklaus.lua#L607-L643) · [命中和清理](../../../raw/current/scripts/stategraphs/SGklaus.lua#L648-L686) · [单参数范围语义](../../../raw/current/scripts/components/combat.lua#L146-L149) |
| `quickattack` | 扑咬第 49 帧的公共回调在未进待睡且**当前** `combat.target` 有效并在近战范围内时进入。双爪动画从动画第 15 帧起播，重新保存当前战斗目标。 | 从快速双爪入态数第 1、12 帧各 `DoAttack` 一次。 [衔接](../../../raw/current/scripts/stategraphs/SGklaus.lua#L662-L678) · [快速双爪](../../../raw/current/scripts/stategraphs/SGklaus.lua#L570-L603) |

`DoAttack` 对显式目标复查有效性、可攻击性和命中距离。未传目标时会回退到调用时的 `combat.target`。扑咬选敌依次尝试范围内较远玩家、较近玩家和现有战斗目标。第 49 帧连招独立检查此时的战斗目标及近战距离，第 35 帧落空也可衔接。 [命中门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1098) · [空值回退](../../../raw/current/scripts/components/combat.lua#L1120-L1129) · [选敌](../../../raw/current/scripts/prefabs/klaus.lua#L145-L161) · [连招门禁](../../../raw/current/scripts/stategraphs/SGklaus.lua#L662-L673)

## 宝石鹿号令

1. `PickCommandDeer` 遍历在册鹿。避咒、承受火伤、作祟惊慌、死亡、睡着、被冻结或燃烧会拦在候选阶段。还要求 `FindCastTargets()` 返回候选。初选时把上一只发令鹿作为低优先备选。 [候选门禁](../../../raw/current/scripts/stategraphs/SGklaus.lua#L54-L93) · [鹿的群体候选](../../../raw/current/scripts/prefabs/deer.lua#L212-L233)
2. `command_pre` 动画结束后再选一次，此时优先复用初选鹿。选到才发 `deercast`，随后进入 `command_loop`。有宝石且活着的鹿收到事件时，无 `busy` 就立即重找目标，包括普通走路时。有 `busy` 才置 `wantstocast`，下次进入 `idle` 再按标志找目标。立即和延迟两条号令分支都可在鹿自身的 `deercast_cd` 期间执行。鹿自行收到 `doattack` 时尝试施法才另查该冷却，实际 `DoCast` 会重设该计时。 [前摇后发令](../../../raw/current/scripts/stategraphs/SGklaus.lua#L691-L717) · [鹿的两种事件](../../../raw/current/scripts/stategraphs/SGdeer.lua#L43-L68) · [普通走路标签](../../../raw/current/scripts/stategraphs/commonstates.lua#L708-L709) · [空闲复取](../../../raw/current/scripts/stategraphs/SGdeer.lua#L93-L105) · [施法重设冷却](../../../raw/current/scripts/prefabs/deer.lua#L279-L283)
3. `command_loop` 每次按当前动画长度等一轮。到点只检查仍有效、在册且有状态图的鹿。鹿在 `casting`，或尚有 `wantstocast` 且处于 `attack`／`hit` 时续等。还有效在册但待施标志不符合续等条件时清标志，随后进入 `command_pst`。离开循环且未续等就重开 6 秒 `command_cd`。 [等待、清理与冷却](../../../raw/current/scripts/stategraphs/SGklaus.lua#L722-L765) · [默认冷却](../../../raw/current/scripts/tuning.lua#L724)

## 求援与狂暴过渡

- `transition` 是 Prefab 的半血请求。尚未狂暴且在册随从少于两只时，[[reference/mechanisms/ai/klausbrain#关键流程|Brain]] 发 `enrage` 请求。存活且非忙时可立即进入过渡，否则符合各自状态门禁时留下 `wantstotransition`，待 `idle` 或 `hit` 再处理。已排狂暴时优先处理狂暴。 [事件与排队](../../../raw/current/scripts/stategraphs/SGklaus.lua#L166-L205) · [受击后的读取顺序](../../../raw/current/scripts/stategraphs/SGklaus.lua#L246-L274)
- `transition` 入态时为 `callforhelp` 调用一次 `SummonHelpers(true)`。若过渡未被打断且没有排队狂暴接管，返回假会清过渡类型，`transition_loop` 只运行一轮。返回真表示已派求援事件，首轮携带 `callforhelp`，超时进入第二轮时不传过渡类型，第二轮到点转 `transition_pst`。两轮均不重复发求援。任一轮入态时若有待处理的狂暴，会改接 `transition_enrage`。狂暴在该状态第 5 帧尝试应用，`onexit` 也会调用，Prefab 以 `enraged` 防止重复缩放。 [求援入态](../../../raw/current/scripts/stategraphs/SGklaus.lua#L887-L915) · [一次或两次循环](../../../raw/current/scripts/stategraphs/SGklaus.lua#L921-L949) · [求援返回值](../../../raw/current/scripts/prefabs/klaus.lua#L220-L235) · [狂暴执行](../../../raw/current/scripts/stategraphs/SGklaus.lua#L989-L1022) · [幂等门禁](../../../raw/current/scripts/prefabs/klaus.lua#L379-L394)

## 死亡、复活与掉键

| 死亡分支 | 实际过程 | 结果与证据 |
|---|---|---|
| 带链 | 常规死亡状态第 3 秒进入 `resurrect`，生成复活光效。动画完成转 `resurrect_pst`，尾段动画结束时恢复最大生命的 50%。 | 常规路径在离开 `resurrect_pst` 时脱链。`resurrect` 未进入尾段就被退出，或尾段提前退出，也各有复血补偿。 [起点](../../../raw/current/scripts/stategraphs/SGklaus.lua#L323-L328) · [演出与退出兜底](../../../raw/current/scripts/stategraphs/SGklaus.lua#L359-L442) · [默认复血比例](../../../raw/current/scripts/tuning.lua#L711) |
| 已脱链 | 入死亡态加 `NOCLICK`。若第 27 帧执行时 `persists` 仍为真，先清持久化和在册鹿的目标，再发掉键事件、抛钥匙并进普通战利品结算。 | 动画结束后进入 `corpse`。若仍在死亡态等到第 5 秒，则调用 `ErodeAway`。留尸替换与开袋的分别结果见[[reference/prefabs/klaus#死亡与结算|克劳斯结算]]。 [死亡入态](../../../raw/current/scripts/stategraphs/SGklaus.lua#L282-L290) · [第 27 帧及之后](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L344) |

`health` 在死亡时判定留尸后，实体已休眠或随后休眠可直进 `corpse` 并立即尝试替换。若发生在第 27 帧前，便跳过该帧的掉钥与 `DropDeathLoot`。带链时若在第 3 秒前直切，也会跳过常规复活。 [留尸判定与休眠处理](../../../raw/current/scripts/components/health.lua#L584-L610) · [休眠直切](../../../raw/current/scripts/components/health.lua#L561-L564) · [死亡时间轴](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L328)

## 验证记录

- 2026-11-22，Steam build `26474873`。核对实际加载名、攻击与目标、号令与鹿端接收、阶段过渡、复活和掉键。
- 未覆盖全部移动、嘲讽、异常状态与尸体过渡的引擎帧序。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
