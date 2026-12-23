---
title: "远古守护者状态图（SGminotaur）"
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: "查远古守护者普攻第 16 帧、冲刺挥击第 1 帧、跳砸第 14 帧的攻击提交，以及落地眩晕和休眠留尸早切。"
aliases: ["SGminotaur", "远古守护者状态图", "远古守护者攻击帧", "远古守护者跳砸帧", "远古守护者眩晕", "远古守护者死亡帧"]
tags: [state-machine]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGminotaur.lua", "stategraphs/commonstates.lua", "stategraph.lua", "prefabs/minotaur.lua", "brains/minotaurbrain.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "components/combat.lua", "components/timer.lua", "components/groundpounder.lua", "components/health.lua", "entityscript.lua", "componentutil.lua", "tuning.lua", "mathutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古守护者状态图（SGminotaur）

## 快速判断

- [[reference/prefabs/minotaur|远古守护者]] 的主模拟工厂装载 `SGminotaur`。图名为 `minotaur`，初始 `init` 进 `idle`，尸体工厂复用该图并从 `init` 进 `corpse_idle`。[本体接线](../../../raw/current/scripts/prefabs/minotaur.lua#L533-L543) · [图注册](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L762-L767) · [初态分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920) · [尸体表项](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1249-L1259) · [尸体接线](../../../raw/current/scripts/prefabs/corpses.lua#L679-L685) · [安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)
- 普通近击、冲刺挥击与冲刺收步在各自 timeline 调 `DoAttack()`。跳砸第 14 帧提交地震圈并弹物，动作结束后另有地面对象搜索决定硬直。[[reference/stategraphs/SGminotaur#近击冲刺与跳砸|近击、冲刺与跳砸]]
- 选招由 [[reference/mechanisms/ai/minotaurbrain|行为树]] 负责，其中跳砸请求走即时事件。死亡态一进入即处理掉表及排箱。额外启用留尸时，休眠可提前进入尸体态。[[reference/stategraphs/SGminotaur#死亡切换|死亡切换]]

## 关键流程

### 近击、冲刺与跳砸

下列帧数从各状态进入起算。普通的 `doattack` 由 Combat 等入口提交。状态图用事件名索引 handler，本图另列同名 handler，包含普通／冲刺的选择。[战斗请求](../../../raw/current/scripts/components/combat.lua#L829-L850) · [事件表索引](../../../raw/current/scripts/stategraph.lua#L296-L305) · [公共 handler](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [本图 handler](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L67-L75) · [分支](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L107-L111)

| 入口／条件 | 执行与时点 | 后续／边界 |
|---|---|---|
| 存活且不忙，`doattack` 时无 `running` | 进 `attack` 调 `StartAttack`，第 16 帧用 `DoAttack()` 尝试命中 | `StartAttack` 刷攻击冷却。命中帧重新使用当时的 `combat.target` 并查可命中性及距离，失败发 `onmissother`。[状态](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L291-L316) · [开招](../../../raw/current/scripts/components/combat.lua#L763-L768) · [命中判定](../../../raw/current/scripts/components/combat.lua#L1032-L1035) · [目标有效与命中距离](../../../raw/current/scripts/components/combat.lua#L1059-L1098) · [取目标与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| 移动请求选择跑步 | `run_start` 蓄力 1.5 秒，设 `chargecount=0`。转入 `run` 后发 `attackstart`，首次无 `rammed` 时开 3 秒计时并逐更新累加跑动时间 | `run` 中的 `doattack` 可转 `runningattack`，入态重启攻击冷却，第 1 帧尝试命中。停跑转 `run_stop` 则在第 5 帧直接尝试命中，无该状态内的 `StartAttack`。[跑停选择](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L405) · [蓄力与跑动](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L162-L216) · [收步挥击](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L218-L240) · [冲刺挥击](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L266-L289) |
| Brain 选中跳砸并发即时 `doleapattack` | SG 收到事件后，只要本体有 `health` 组件且尚未死亡，就进入 `leap_attack_pre`。生命至多 60%、目标有效性和距离、挡柱等选招条件由 Brain 在发事件前判断。起手 1 秒后读取当时的战斗目标位置；无目标则取起点沿朝向前方 6。起手满 1.5 秒把记下的位置交给 `leap_attack` | 进跳砸主状态设置或重置 10 秒跳砸计时，沿记录位置向前再延伸 2，用预计路程和动画长度设运动速度；跳动期间碰撞遮罩只含 `WORLD`。[选招门禁](../../../raw/current/scripts/brains/minotaurbrain.lua#L97-L142) · [即时请求](../../../raw/current/scripts/brains/minotaurbrain.lua#L144-L150) · [SG handler](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L119-L124) · [起手与主状态](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L449-L517) · [冷却常量](../../../raw/current/scripts/tuning.lua#L625) |
| `leap_attack` 第 14 帧 | 以当时本体位置调用 `GroundPound()`，另由 `BounceStuff` 搜索 6 范围内可弹起的掉落物 | 两个伤害圈默认按 0、0.2 秒排程，使用同一命中表。每圈对有效、有活着的 `health` 且 `CanTarget` 的对象尝试 `DoAttack`，暂时忽略普通命中距离；普通平台推力圈为 0。两圈虽设置了破坏圈数，宿主未开 `destroyer` 或 `workefficiency`，两圈的工作物破坏分支因此不执行。[时间线](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L519-L529) · [弹物](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L26-L51) · [本体配置](../../../raw/current/scripts/prefabs/minotaur.lua#L548-L563) · [组件默认](../../../raw/current/scripts/components/groundpounder.lua#L4-L23) · [每圈执行](../../../raw/current/scripts/components/groundpounder.lua#L170-L234) · [恢复普通距离判断](../../../raw/current/scripts/components/groundpounder.lua#L294) · [排程](../../../raw/current/scripts/components/groundpounder.lua#L307-L358) |
| `leap_attack` 动画结束 | `jumpland` 另搜周围 4 范围，排除 `FX`、`NOCLICK`、`DECOR`、`INLIMBO`、`notarget`；逐个优先击毁可砸碎的有血量对象、拆可工作的非捕虫网目标，再把其余活着的有血量对象算为落地命中 | 有落地命中时转收招再嘲讽；无命中则设 `chargecount=0.6`，发 `collision_stun` 并当场切入落地眩晕。该判定不读震圈命中表。退出跳动时恢复速度倍率并切到临时障碍物理，随后按周边角色间距扩回碰撞体。[落地搜索](../../../raw/current/scripts/prefabs/minotaur.lua#L219-L252) · [退出与分支](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L531-L567) · [障碍物理恢复](../../../raw/current/scripts/prefabs/minotaur.lua#L385-L446) |

### 撞击眩晕与恢复

- 碰撞回调在速度平方至少 42 时才排程，排除 `player`；相撞对象带 `charge_barrier` 时发 `collision_stun`。`chargecount<0.3` 带 `light_stun` 走 `hit`，普通撞障走 `stun`。物理碰撞可拆工作物或击毁可砸碎对象，近战的生物伤害走攻击提交链。[碰撞入口](../../../raw/current/scripts/prefabs/minotaur.lua#L219-L291) · [事件跳转](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L77-L85)
- `stun` 按 `max(1.5, Remap(chargecount, 0, 1, 0, 6))` 秒启动 `endstun`，暂停 Brain。落地失败的 `0.6` 给出 3.6 秒计算值。动画结束转循环硬直，受击可切到 `stun_hit` 或触电延伸；普通硬直动画在 `endstun` 到期后尝试转恢复态，硬直受击态等动画结束回循环时再检查计时。意外退出若仍有计时且未标正常中断，清计时并解除该 Brain 停止理由。[公式定义](../../../raw/current/scripts/mathutil.lua#L19-L21) · [硬直入态](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L569-L605) · [循环、受击与恢复](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L608-L671) · [触电衔接](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L723-L760) · [结束事件与受击](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L91-L130) · [退出清理](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L54-L65) · [计时结束接线](../../../raw/current/scripts/prefabs/minotaur.lua#L479-L486) · [计时调度](../../../raw/current/scripts/components/timer.lua#L24-L53)

### 死亡切换

`death` 入场即调用 `DropDeathLoot` 并创建奖励箱生成器，第 2 秒启动侵蚀。[[reference/prefabs/minotaur#死亡掉落留尸与奖励箱|留尸门禁]] 放行时，动画完成可以转 `corpse`，Health 也可在实体休眠时直接转 `corpse` 并立即要求替换。切换早于 `death` 消费时会跳过入场结算；已入过 `death` 时，替换成功的尸体取得保存的清单。通用替换在强制事件或 `corpse` 第 1 帧再次检查当前资格，失败走侵蚀。掉表、钥匙和装箱详情归 [[reference/prefabs/minotaur#死亡掉落留尸与奖励箱|主体结算]]。[死亡态](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L341-L381) · [动画转态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898) · [Health 早切](../../../raw/current/scripts/components/health.lua#L561-L608) · [SG 事件入队](../../../raw/current/scripts/entityscript.lua#L1312-L1348) · [死亡路由](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) · [替换](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2585) · [替换门禁与移交](../../../raw/current/scripts/componentutil.lua#L1546-L1603)

## 常见陷阱与限制

- 图内 `dostomp` 可请求独立的 `stomp`，该状态第 58 帧发起震圈并弹物。默认 Brain 的跳砸入口发送 `doleapattack`，其主状态第 14 帧提交。[独立踩踏](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L113-L124) · [踩踏时间线](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L383-L415) · [跳砸时间线](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L519-L529) · [默认行为树](../../../raw/current/scripts/brains/minotaurbrain.lua#L144-L174)

## 验证记录

- 2026-11-22，Steam buildid 26474873，核对本体／尸体装图、攻防事件、主要攻击帧、震圈结算、眩晕恢复和死亡切换。
- 未覆盖动画资源时长、运行时物理轨迹和模组派发的额外事件。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
