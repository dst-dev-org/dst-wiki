---
title: 暗影傀儡状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查暗影傀儡工作何时提交、怎样续做，比较普通斩击、突袭、受击位移与退场清理。
aliases: [SGshadowwaxwell, shadowmaxwell, 暗影傀儡工作帧, 暗影角斗士突袭, 暗影傀儡受击位移]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowwaxwell.lua, prefabs/waxwell.lua, play_commonfn.lua, stategraphs/SGshadowwaxwell.lua, components/combat.lua, components/health.lua, entityscript.lua, bufferedaction.lua, actions.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影傀儡状态图

## 快速判断

- [[reference/prefabs/shadowwaxwell|暗影傀儡实体]]的主模拟加载名为 `SGshadowwaxwell`，图定义名为 `shadowmaxwell`，初态 `spawn`。实体的工作、跟随或追击候选由 [[reference/mechanisms/ai/shadowwaxwellbrain|行为树]] 选择，旧配方的临时载体不装图。[宿主接线](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L533-L569)、[旧载体构造](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L596-L622)、[图返回](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1479)
- 工作动作进入图后才在各帧提交。砍树、采矿和挖掘使用共同的工作动作判据，续做前还要重验目标、可工作条件及缓冲冲突。[动作路由](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L163-L236)、[结算消费者](../../../raw/current/scripts/actions.lua#L1694-L1738)
- 受击消散、现行守卫突袭和死亡都可能触发战斗目标转移。消散位移与最终移除是不同状态；舞台退场与玩家主动遣散可直接进 `quickdespawn`。[消散状态](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1127-L1179)、[突袭转移](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1275-L1299)、[死亡接线](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L559-L562)、[舞台与玩家遣散](../../../raw/current/scripts/play_commonfn.lua#L210-L218)、[玩家回调](../../../raw/current/scripts/prefabs/waxwell.lua#L70-L84)

## 工作与物品动作

| 动作 | 分派、尝试执行和退出 |
|---|---|
| 换工具 | 仆人的动作路由按 `FixupWorkerCarry` 改显示符号，变化时进入相应 `item_out_*` 并转入 `item_out`，在第 9 帧超时进工作起手态。旧工种有各自固定工具符号。该外观变更不会把实际工具设进缓冲动作。[工具符号](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L3-L25)、[路由](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L187-L216)、[换工具时序](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1433-L1466)、[实际工作参数](../../../raw/current/scripts/actions.lua#L1694-L1738) |
| 砍树、采矿、挖掘 | 三个工作态分别在入态后第 2、7、15 帧尝试执行。采矿要有入态记录的动作，先播采矿 FX 并设反震状态，再执行。到第 14、14、35 帧分别清相应 `pre*` 标签后试续做。若原动作仍有效，目标可工作且允许该动作，没有另一目标或另一动作类型的缓冲冲突，才清缓冲并重提原动作。[砍](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L698-L725)、[矿](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L750-L778)、[挖](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L926-L951)、[续做门禁](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L163-L182) |
| 拾取／陷阱、交给／丢下 | `PICKUP` 和 `CHECKTRAP` 到 `take` 第 6 帧，`GIVE`、`GIVEALLTOPLAYER` 和 `DROP` 到 `give` 第 14 帧，届时按缓冲有效性尝试提交。拿到动作或入态都不能作为已交物的依据。[分派](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L217-L221)、[取物](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L583-L603)、[交物](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L609-L629)、[缓冲执行](../../../raw/current/scripts/entityscript.lua#L1687-L1720)、[有效性](../../../raw/current/scripts/bufferedaction.lua#L22-L47) |
| 采集 | `PICK` 按目标的 pickable 或 searchable 配置分流。短动作第 6 帧尝试提交，长动作在超时时提交，未给时间的默认值为 1 秒。两种退出只清仍等于进场记录的缓冲动作；若已经换成另一个动作，不清新的。[分派](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L222-L236)、[长动作](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L987-L1033)、[短动作](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1037-L1067) |

## 普通攻击、突袭与消散

1. **启动。** `doattack` 要求活体且非忙，`combat.attackrange == 5` 才分流到 `lunge_pre`。共同 `idle` 和 `ready_pre` 在有 timer 且无 `shadowstrike_cd` 时设范围 5。路由键是当前攻击范围，条件不直接检查 `isprotector`；正常有这套追击和冷却的守卫由自身 Brain 驱动。定制实体强制把范围改成 5 时需核对所需资源与状态副作用。[路由](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L250-L258)、[设范围](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L340-L369)、[守卫特有资源](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L453-L461)
2. **普通斩击。** 入场存有效事件目标，事件没给目标则尝试存当时的 combat 目标。第 8 帧按 leader 装备计算伤害并以 `statemem.target` 调用 `DoAttack`。缓存为非空但后来失效时结算仍传这个值，由 combat 拦截；缓存为空时 combat 改读当前目标。此前提前退出且仍有 `abouttoattack` 时取消冷却。第 12 帧清忙标签，第 13 帧清攻击标签。[攻击](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L492-L550)、[读取目标与命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154)、[取消冷却](../../../raw/current/scripts/components/combat.lua#L763-L770)
3. **守卫突袭。** `lunge_pre` 停 Brain，通过 combat 的 `StartAttack` 重启攻击间隔计时，并追踪目标位置，提前退出会取消攻击、恢复 Brain 和 bank。起手正常播完才转 loop，此时关闭角色与巨型碰撞、转移仇恨，有 timer 时才启动或重置 `shadowstrike_cd`。更新以有效入态对象和 1 单位接近门槛触发一次带伤害修饰的攻击尝试。保存的目标失效时清缓存，动画已结束即可进入后摇；超时也会进入后摇。当前 combat 目标不会替换 loop 使用的对象。离开 loop 清突袭伤害修饰并还原攻击范围 2。正常转入 `appear` 时，后摇离态先恢复 Brain、bank 和巨型碰撞，角色碰撞等到 `appear` 第 11 帧或提前离态才恢复。若 loop 或后摇被打断，离态立即恢复两类碰撞、Brain 和 bank。[起手与中断](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1220-L1268)、[攻击起点](../../../raw/current/scripts/components/combat.lua#L763-L770)、[突袭与收尾](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1272-L1362)、[后摇及复原](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1367-L1428)、[复现的角色碰撞](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1192-L1216)
4. **领袖消费。** 普通攻击和突袭起手按领袖近距及最近 6 秒攻防的得分，在 1.8–2.8 秒之间设置攻击间隔，并按已用时间重算已有突袭冷却；同一目标近期攻防的某些分支无距离条件。命中尝试前另按 16 单位范围（相对傀儡或目标，目标检测计物理半径）汇总领袖装备的 `shadowlevel`，计算基础 20 加每级 4 的伤害。两个检查分别取当时能读到的领袖与目标。[距离和评分](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L73-L142)、[装备计算](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L144-L161)、[面板参数](../../../raw/current/scripts/tuning.lua#L2814-L2831)、[攻击处调用](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L510-L524)
5. **受击位移与最终拆除。** 活体非无敌的 `attacked` 进入 `disappear`，清缓冲、关闭角色碰撞，存攻击者位置；动画完时在大致相反方向试移位，找不到偏移则用原点。再进入 `appear`，第 11 帧还原角色碰撞、清临时无敌与 `phasing`，第 13 帧清忙。临时无敌是健康组件读取的状态标签。死亡态和 `quickdespawn` 各走消散特效及移除。舞台直接 `dance` 时也会清缓冲，消费暂存舞步后清引用。[受击入口](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L245-L248)、[位移与复现](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1127-L1216)、[无敌检查](../../../raw/current/scripts/components/health.lua#L486-L490)、[死亡](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L555-L578)、[快速退场](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L328-L336)、[跳舞](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L958-L983)

## 验证记录

- 源码审阅：Steam build 26474873 的状态图挂载、工作／拿取／给物动作、攻击与突袭、受击清理链。
- 未覆盖：全部音声动画、模组手动触发边缘状态、运行中的船和巨型碰撞表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
