---
title: "复活的骨架与远古织影者状态图（SGstalker）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查四种骨架共用状态图的复活、攻击帧、召唤和心控执行、NPC 腐化，以及普通、衰亡和中庭击杀的死亡分流。"
aliases: [SGstalker, 远古织影者状态图, 复活的骨架状态图, 骨架攻击帧, 织影者吞食帧, 织影者死亡掉落帧]
tags: [state-machine, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGstalker.lua, prefabs/stalker.lua, prefabs/fossil_mound.lua, components/combat.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 复活的骨架与远古织影者状态图（SGstalker）

## 快速判断

- 职责与适用。`MakeStalker` 的四个注册都在主模拟加载 `SGstalker`，由宿主字段决定复活动画、战斗技能、地表濒死表现和 NPC 行为。[[reference/prefabs/stalker#注册与构造|四形态对照]] · [安装](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1512) · [图注册](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1848)
- 优先使用。选择技能先看[[reference/mechanisms/ai/stalkerbrain|共用行为树]]，查实际发生在第几帧时看[攻击召唤与心控](#攻击召唤与心控)。以下帧数均从对应状态进入起算。
- 重要副作用。入场无敌、忙碌事件门、命中帧、反应式受击动作为不同环节。中庭的战利品和玫瑰由专属死亡序列或主模拟离屏回调处理。[入场](../../../raw/current/scripts/stategraphs/SGstalker.lua#L285-L304) · [事件门](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L186) · [中庭结算帧](../../../raw/current/scripts/stategraphs/SGstalker.lua#L755-L768) · [离屏回调](../../../raw/current/scripts/prefabs/stalker.lua#L1046-L1059)
- 修改边界。战斗事件预期由拥有所需 helper 的形态送入。部分事件只检查 `busy` 与死亡，移植时需一并核对宿主装配。[入场事件](../../../raw/current/scripts/stategraphs/SGstalker.lua#L130-L165) · [中庭专属方法](../../../raw/current/scripts/prefabs/stalker.lua#L1636-L1651)

## 关键流程

### 复活与回门

- 献心换体后显式进 `resurrect`。入态停移动并无敌，地表暂停催生，NPC 根据世界记录判定首次唤起。第 67 帧让地表恢复催生，或让 NPC 写首次记录并发台词／发普通唤起台词。动画完成时中庭形态进 `taunt`，其他进 `idle`。退出解除无敌，地表确保恢复催生，NPC 清镜头焦点。[换体](../../../raw/current/scripts/prefabs/fossil_mound.lua#L71-L81) · [入态](../../../raw/current/scripts/stategraphs/SGstalker.lua#L285-L304) · [第 67 帧与退出](../../../raw/current/scripts/stategraphs/SGstalker.lua#L362-L409)
- 中庭空闲时若 `returntogate` 且无战斗目标，`idle` 会进入 `idle_gate`。开场朝门、进入循环。循环结束重判回门条件，失败后转 `idle_gate_pst`，第 12 帧解除 `busy`，退出恢复四向。活体受击先查非忙或可打断，并须通过命中恢复间隔。前摇与循环带 `usinggate`，再要求有盾或已有战斗目标才进 `hit`。后摇仍可打断，已无 `usinggate`，通过共同门禁即可进 `hit`。[判断](../../../raw/current/scripts/stategraphs/SGstalker.lua#L109-L111) · [入口](../../../raw/current/scripts/stategraphs/SGstalker.lua#L243-L267) · [受击门禁](../../../raw/current/scripts/stategraphs/SGstalker.lua#L166-L186) · [回门图](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1494-L1582)

### 攻击召唤与心控

| 事件与状态 | 生效时点与边界 |
|---|---|
| `doattack` → `attack` | 入态停步、`StartAttack()`、记录当前目标。第 32 帧把所存目标交给 `DoAttack`，该组件在参数为 `nil` 时回读当前目标，并重新判可命中性，主击落空仍可能走范围伤害。第 63 帧解除 `busy`，正常播完回 `idle`。[图](../../../raw/current/scripts/stategraphs/SGstalker.lua#L828-L858) · [目标与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `fossilsnare` → `snare` | 事件要求非空 `data.targets`。入态保存候选并启动缠绕短冷却，第 25.5 帧做以自身为中心、半径 3.5 的范围攻击，然后把候选交给地刺生成。第 39 帧解除 `busy`。[事件](../../../raw/current/scripts/stategraphs/SGstalker.lua#L135-L140) · [状态](../../../raw/current/scripts/stategraphs/SGstalker.lua#L863-L898) |
| `fossilspikes` → `spikes` | 中庭分支的螺旋地刺。第 6 帧请求生成，第 30 帧触发威吓，第 51 帧另做半径 3.5 的范围攻击，第 61 帧解除 `busy`。[状态](../../../raw/current/scripts/stategraphs/SGstalker.lua#L902-L941) |
| `shadowchannelers` → `summon_channelers_pre`，或 `fossilminions` → `summon_minions_pre` | 入前摇尝试短冷却，受击可减小动画循环计数，正常播完前摇仍调用对应 `SpawnChannelers()` 或 `SpawnMinions()`。实际出兵和调值由 Prefab 定时逻辑处理，循环计数负责动画收尾。[[reference/prefabs/stalker#战斗阶段与随从|随从与宿主结算]] · [引导者前摇及循环](../../../raw/current/scripts/stategraphs/SGstalker.lua#L945-L1008) · [活体前摇及循环](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1033-L1094) |
| `fossilfeast` → `eat_pre` → `eat_idle`／`eat_loop` | `feasting` 状态使编织暗影可检测宿主正在吞食。前摇初始化承受计数 3，无盾受击递减。`eat_idle` 先查受伤且近处有可吃目标，满足即进 `eat_loop`。否则在已开始等待后，根据满血、等待超过 6 轮、承受计数用尽或更远处也无目标收尾。每轮 `eat_loop` 第 9 帧重扫并结算吞食。[[reference/prefabs/stalker-minions#召唤靠近和吞食|吞食数量及回血]] · [前摇及等待](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1123-L1194) · [吞食循环](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1198-L1236) |
| `mindcontrol` → `mindcontrol_pre` → `mindcontrol_loop` | 前摇尝试短冷却，动画正常结束进循环。入态和 `onupdate` 都调用宿主 `MindControl()` 现查可作用玩家，零命中会把剩余循环计数清零，动画播完再进入收尾。不续循环时关闭心控循环音。[状态](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1265-L1354) · [作用时门禁](../../../raw/current/scripts/prefabs/stalker.lua#L919-L972) |

盾期间的 `attacked` 可另选骨盾 FX，先登记父挂并按变体选择镜像。硬直要求非忙或可打断，且通过命中恢复间隔。效果入口见[[reference/prefabs/stalker_shield1|骨盾]]。[盾受击事件](../../../raw/current/scripts/stategraphs/SGstalker.lua#L166-L186)

### 死亡与结算时点

- 通用 `death` 事件跳过带 `delaydeath` 的状态。常规洞穴、NPC 和中庭衰亡走 `death`，地表走移动收尾 `death2`，两者都是第 55 帧在 `persists` 成立时结算。地表若正抽搐，动画队列结束按是否死亡转 `death2`。从散架回到 `idle` 时先检查地表是否已死。[全局分流](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L129) · [空闲补判](../../../raw/current/scripts/stategraphs/SGstalker.lua#L243-L258) · [常规掉落](../../../raw/current/scripts/stategraphs/SGstalker.lua#L562-L600) · [地表掉落](../../../raw/current/scripts/stategraphs/SGstalker.lua#L605-L656) · [抽搐收尾](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1396-L1415) · [散架回空闲](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1460-L1490)
- 中庭分流先撤引导者，非衰亡进 `death3` 并开镜头焦点，首段动画正常结束进入 `death3_pst`。后段第 304 帧用 `persists` 一次性结算种玫瑰及掉落，镜头超时设为大门过载延时减 15 帧，15 秒执行 `ErodeAway`。中庭离屏死亡也可由 Prefab 处理种花与掉落，奖励分支和大门事件由 [[reference/prefabs/stalker#死亡结算与大门|本体结算]] 对照。[分流和撤兵](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L129) · [镜头与掉落](../../../raw/current/scripts/stategraphs/SGstalker.lua#L667-L779) · [过载延时调值](../../../raw/current/scripts/tuning.lua#L3429) · [离屏兜底](../../../raw/current/scripts/prefabs/stalker.lua#L1046-L1069)

### NPC 对话与腐化

- `ontalk` 仅 NPC 在非忙、非谈话且未要求 `noanim` 时切谈话站姿。该站姿的循环消费 `npc_talker` 队列，检视的选择和完成记录见 [[reference/mechanisms/ai/stalkerbrain#npc-跟随检视与腐化|NPC 行为分支]]。[谈话事件](../../../raw/current/scripts/stategraphs/SGstalker.lua#L217-L237) · [台词消费](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1618-L1666)
- `perform_corrupt` 由 NPC 在没有 `busy`、`talking` 标签且事件带目标时接收。前摇检查目标有效，再视情况通过 `RedirectStalkerCorruption` 换目标，然后把 `stalker_corruption_stun` 立即送给目标。循环入态时，若已有待播台词，就将 `firstrevive` 设为真并继续等队列。若队列空且为首次仪式，则写 `performed_corrupt_once` 并安排首次台词。只有 `firstrevive` 为假且当时目标有效，第 19 帧才发送 `startcorruption`。由目标状态的 `stalkercorrupting`／`stalkercorruptingstun` 决定成功等待或重试，无对应状态则转收尾。正常转场保持六向，退出后收镜头并恢复四向。[腐化事件门](../../../raw/current/scripts/stategraphs/SGstalker.lua#L230-L237) · [前摇](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1701-L1732) · [循环及收尾](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1736-L1843)

## 验证记录

- 2026-11-22 源码审阅，Steam buildid 26474873。核验加载名、四形态入场、关键战斗状态、动作时点、死亡状态和 NPC 事件边界。
- 未穷举视听帧、各腐化目标的目标侧状态图或客户端表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
