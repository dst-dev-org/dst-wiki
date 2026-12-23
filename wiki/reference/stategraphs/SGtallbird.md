---
title: 高脚鸟成长家族状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查小鸟怎样在出壳后认领袖、两次成长何时换实体、三种攻击的出手帧，以及高脚鸟回巢、建巢与补蛋的提交点。
aliases: [SGsmallbird, SGtallbird, 高脚鸟状态图, 小鸟成长动画, 高脚鸟攻击帧, 高脚鸟产蛋帧]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGsmallbird.lua, stategraphs/SGtallbird.lua, stategraphs/commonstates.lua, prefabs/smallbird.lua, prefabs/tallbird.lua, prefabs/tallbirdnest.lua, brains/tallbirdbrain.lua, components/combat.lua, components/sleeper.lua, components/pickable.lua, entityscript.lua, bufferedaction.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 高脚鸟成长家族状态图

## 快速判断

- 小鸟挂 `SGsmallbird`，小高脚鸟和成年高脚鸟挂 `SGtallbird`。图内名分别为 `smallbird` 和 `tallbird`，各从 `init` 进入正常活体空闲。共享图的啄击看青年标签与攻击模式，成年建巢还要实体实现 `MakeNewHome`。 [小鸟挂载](../../../raw/current/scripts/prefabs/smallbird.lua#L398-L405)、[青年挂载](../../../raw/current/scripts/prefabs/smallbird.lua#L462-L471)、[成鸟挂载和方法](../../../raw/current/scripts/prefabs/tallbird.lua#L195-L198)、[方法接线](../../../raw/current/scripts/prefabs/tallbird.lua#L240-L247)、[小鸟图返回](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L315-L322)、[成鸟图返回](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L407-L413)、[活体初态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- [[reference/prefabs/tallbird|成长家族]]在成长动画的 `animover` 换实体。仇恨、跟随、寻路和产蛋动作的候选见[[reference/mechanisms/ai/tallbirdbrain|行为树]]，巢休眠时还有[[reference/prefabs/tallbird-egg#高脚鸟巢|巢自身的补蛋入口]]。 [幼鸟替换](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L188-L208)、[青年替换](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L367-L385)、[巢休眠补蛋](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L34-L41)、[休眠监听](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L85-L89)

## 关键流程

### 出壳与两次成长

| 状态 | 生效及退场 |
|---|---|
| 小鸟 `hatch` → `idle` | `hatch` 播完回空闲。此时 `follower` 尚无领袖才设周期任务，首轮零延时、此后每秒重试；找到领袖或离开 `idle` 会撤任务。饥饿、受击或空闲超时切到其他状态时也结束本轮侦测。 [出壳](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L169-L186)、[侦测及离态](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L36-L89)、[受击](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L16-L24) |
| 小鸟 `growup` | 停物理并进入 busy，30 帧放大到 1.1、102 帧到 1.2 倍，`animover` 调 `SpawnTeen` 才交接位置与领袖。该态没有离态替换兜底，小鸟的自定义受击分支仍可能让它去 `hit`。 [成长动画与回调](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L188-L208)、[受击门禁](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L16-L24)、[替换结果](../../../raw/current/scripts/prefabs/smallbird.lua#L205-L223) |
| 小高脚鸟 `growup` | 共享图进入 busy 并带 `noelectrocute`，45 帧变成 1 倍，`animover` 才调 `SpawnAdult`，在旧位置生成正式成年注册并暂禁攻击。 [成长动画](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L367-L385)、[成鸟替换](../../../raw/current/scripts/prefabs/smallbird.lua#L225-L240) |

### 进攻、进食与死亡

| 动作 | 触发与执行 |
|---|---|
| 小鸟普通攻击 | `doattack` 要有生命组件、活着且非忙。入态停步并 `StartAttack`，第 12 帧尝试 `DoAttack()`，播完进空闲。 [分派](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L25-L30)、[攻击](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L235-L255) |
| 大图普通攻击与啄击 | 活体非忙，或处于未触电的 `hit`，才接 `doattack`。`teenbird` 与 `peck_attack` 同时具备时选啄击，第 13 帧尝试出手，随后若当前目标有说话组件则显示被啄台词；没有以命中作为出词条件。其他情况选 `attack`，第 12 帧尝试出手，第 14 帧撤 attack 与 busy 标签。 [分派](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L12-L26)、[普通攻击](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L253-L277)、[啄击](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L279-L307) |
| 觅食／死亡 | 缓冲 `EAT` 在小图第 7 帧、大图第 11 帧提交；玩家交易喂食的回调会直接让实体尝试吃。两图死亡入态都会停移动、卸碰撞并掉战利品；动画结束使用通用尸体处理，须满足 `is_corpsing` 才进尸体态。 [小图进食](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L272-L293)、[大图进食](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L346-L365)、[喂食回调](../../../raw/current/scripts/prefabs/smallbird.lua#L76-L93)、[小图死亡](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L150-L166)、[大图死亡](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L40-L56)、[尸体门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899) |

两图没有给普通攻击传入起手时保存的目标。`DoAttack()` 在执行帧读 combat 当时的目标并再过命中门禁，开始动画后仍可失手。小图受击有独立通路，大图走通用电击与受击门禁。 [小图攻击](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L235-L255)、[大图攻击](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L253-L307)、[当前目标与命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154)、[小图受击](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L16-L24)、[通用受击](../../../raw/current/scripts/stategraphs/commonstates.lua#L299-L321)

### 到巢、建巢与下蛋

1. **回巢。** 成年树将 `GOHOME` 排给巢。`gohome` 入态停止物理并调用 `sleeper:GoToSleep()`，没有提交通用 `ACTIONS.GOHOME.fn`，因此这里是到巢睡觉，仍是外出子代。 `WALKTO` 护巢另由通用移动动作完成。 [候选](../../../raw/current/scripts/brains/tallbirdbrain.lua#L14-L26)、[状态映射](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L3-L8)、[回巢态](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L329-L344)、[睡眠副作用](../../../raw/current/scripts/components/sleeper.lua#L279-L307)、[通用进巢](../../../raw/current/scripts/actions.lua#L2957-L2972)、[步行提交](../../../raw/current/scripts/entityscript.lua#L1657-L1667)
2. **建巢。** 非忙时收到 `makenewnest` 入 `makenest`。第 30 帧重查筑巢条件及归属，成功时生空巢并登记。动画结束仅成功且有 `sleeper` 时请求睡眠，其余回 `idle`。 [事件门禁](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L22-L26)、[建巢帧及收尾](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L195-L224)、[重查与副作用](../../../raw/current/scripts/prefabs/tallbird.lua#L124-L144)
3. **补蛋。** `LAYEGG` 路由 `lay`，第 25 帧是声音，第 65 帧才尝试提交。缓冲有效后，动作重查目标有 `pickable` 且 `canbepicked` 为假，调用 `Regen()`。巢会变为可采并清待产与贼记录，但 `Regen()` 没有返回成功值，缓冲层仍按失败处理。 [状态帧](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L172-L190)、[有效性与结果](../../../raw/current/scripts/bufferedaction.lua#L22-L47)、[动作结算](../../../raw/current/scripts/actions.lua#L2904-L2908)、[再生实现](../../../raw/current/scripts/components/pickable.lua#L382-L396)、[巢再生回调](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L70-L76)

## 验证记录

- 源码审阅：Steam build 26474873 的两张图装配、换实体、进食攻防与三种成鸟巢动作。
- 未覆盖：步态和声音资源全表、所有异常状态之间的相互打断、尸体系统生成与持久化。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
