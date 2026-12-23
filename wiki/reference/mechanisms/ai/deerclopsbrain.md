---
title: "独眼巨鹿行为树（deerclopsbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "独眼巨鹿和晶体独眼巨鹿共用一棵行为树。查补冰请求、身前攻击墙体、冷却追近、追击、拆基地及离场游荡的优先级和执行门禁。"
aliases: ["deerclopsbrain", "独眼巨鹿 AI", "巨鹿拆基地", "巨鹿砸墙", "巨鹿补冰条件", "巨鹿追击", "巨鹿离场"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/deerclopsbrain.lua", "prefabs/deerclops.lua", "entityscript.lua", "behaviourtree.lua", "behaviours/attackwall.lua", "behaviours/chaseandattack.lua", "behaviours/doaction.lua", "behaviours/leash.lua", "behaviours/faceentity.lua", "components/combat.lua", "components/workable.lua", "giantutils.lua", "ocean_util.lua", "stategraphs/SGdeerclops.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 独眼巨鹿行为树（deerclopsbrain）

## 快速判断

- 职责与适用：[[reference/prefabs/deerclops#注册与构造|独眼巨鹿和晶体独眼巨鹿]] 主模拟都安装同一 `deerclopsbrain`。`OnStart` 构造优先级树，`OnInitializationComplete` 记住 `spawnpoint`。[加载](../../../../raw/current/scripts/prefabs/deerclops.lua#L1)、[装配](../../../../raw/current/scripts/prefabs/deerclops.lua#L404-L423)、[安装](../../../../raw/current/scripts/prefabs/deerclops.lua#L458-L462)、[构树和位置](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L117-L160)
- 优先使用：查 [决策顺序](#决策顺序) 对照补冰、打墙和追击之间的选择；改冰晶缺失门或狂暴维持条件时，同时核对 [补冰请求与执行](#补冰请求与执行) 以及 [[reference/stategraphs/SGdeerclops#晶体生长失衡与狂暴|状态图的晶体阶段]]。[节点定义](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L95-L151)
- 重要副作用：普通巨鹿的世界袭击和仇恨变化会记录 `targetbase`，可工作建筑另受 `HAMMER` 动作门禁。晶体巨鹿用 `ignorebase` 略过基地记忆入口，树顶独立的 `AttackWall` 仍可提交附近墙体作为攻击对象。[记基地](../../../../raw/current/scripts/prefabs/deerclops.lua#L103-L114)、[变体标记](../../../../raw/current/scripts/prefabs/deerclops.lua#L668-L675)、[节点与候选](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L20-L35)、[墙体节点](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L125-L146)
- 修改边界：Brain 只决定候选、移动或提交事件／缓冲动作；目标仍可能在执行时失效，具体出招、命中和拆除见 [[reference/stategraphs/SGdeerclops#攻击请求和命中|攻击请求和命中]]。[追击请求](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L117)、[执行例](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L890-L910)

## 关键流程

### 决策顺序

根与冷却追近子树的 `PriorityNode` 都配置 0.5 秒。重选时依顺序采用第一个 `SUCCESS`／`RUNNING` 子节点，其他分支让位。间隔内可继续更新已选的运行节点，运行结束会使下次访问可重选。`WhileNode` 的条件在节点实际访问时复查。[树定义](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L121-L153)、[优先级访问](../../../../raw/current/scripts/behaviourtree.lua#L582-L635)、[条件组合](../../../../raw/current/scripts/behaviourtree.lua#L768-L777)、[条件复查](../../../../raw/current/scripts/behaviourtree.lua#L661-L688)

| 顺序与节点 | 作用与让位条件 | 依据 |
|---|---|---|
| 1. `IceGrow` | 满足 `ShouldGrowIce` 时发 `doicegrow`。`ActionNode` 在回调完成时直接标 `SUCCESS`，状态图可以稍后处理请求 | [节点](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L95-L128)、[动作节点](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)、[SG 接收](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L399-L407) |
| 2. `AttackWall` 并列启用战吼 | 选正前方夹角严格小于 30°、距宿主 `1.5 + 自身物理半径` 的搜索范围内且可攻击的 `wall`；找到时停步并尝试 `TryAttack`。墙体节点失败时并行组提前失败，这组的启用战吼动作也让位 | [节点顺序](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L129-L134)、[挑墙和尝试](../../../../raw/current/scripts/behaviours/attackwall.lua#L10-L40)、[并行执行](../../../../raw/current/scripts/behaviourtree.lua#L661-L688) |
| 3. 冷却中 `Leash`／`FaceEntity` | `Leash` 取当前目标坐标，以普通巨鹿距离 8 为外门，以 3 为结束距离。拉近返回成功会被包装成失败，以便同一优先组尝试 `FaceEntity`。后者盯住启动时的目标，并实时核对仍有效且仍为战斗目标，只在 `canrotate` 时转向 | [配线](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L82-L93)、[顺序](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L135-L141)、[距离常量](../../../../raw/current/scripts/tuning.lua#L1075-L1079)、[拉近节点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L60)、[包装节点](../../../../raw/current/scripts/behaviourtree.lua#L411-L423)、[转向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55) |
| 4. `ChaseAndAttack` | 开始时验证已有战斗目标，未传找目标回调。目标丢失或失效时失败，识别到目标已死时成功，两支均清目标并停步。追击距离门为 32（达到即放弃），活动追击计时须大于 20 秒才超时。`onattackother` 和 `onmissother` 都会清空起算点，之后首次尝试失败时重新计时；请求成功本身只保留当下追击状态 | [参数](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L9-L17)、[安装](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L135-L141)、[节点状态](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L63)、[追击和退出](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L117) |
| 5. 重新启用战吼，尝试拆基地 | `battlecryenabled=true` 的动作通过包装返回失败，随即让下一节点判定。`BaseDestroy` 先要求 `targetbase` 记忆存在，再从宿主附近 40 内找带 `structure`、去除 `wall`、有 `workable`、工作动作是 `HAMMER` 且在有效地面的实体，交 `DoAction` 提交缓冲锤击。实际锤拆到 `attack` 第 34 帧才判断 | [候选与动作](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L20-L35)、[树位置](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L142-L146)、[缓冲提交](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)、[状态映射](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L4-L8)、[实际拆除](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L893-L908) |
| 6. 想离开时找 `home` 并游荡，最后一般游荡 | 离场游荡以 `home` 为中心。没有时尝试按半径 100 轮流试点，要求可通行且连至宿主的路径清畅，30 秒后忘记 `home`。最后的游荡按 `targetbase` → `home` → `spawnpoint` 选中心。两个 `Wander` 的游荡半径参数均为 30，最终移除由宿主的休眠／季节回调处理 | [中心及刷新](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L50-L79)、[试远点](../../../../raw/current/scripts/giantutils.lua#L2-L26)、[节点配置](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L147-L157)、[离场条件](../../../../raw/current/scripts/prefabs/deerclops.lua#L82-L97)、[休眠和季节](../../../../raw/current/scripts/prefabs/deerclops.lua#L160-L177) |

- **仇恨来源。** 宿主每秒跑 `RetargetFn`，在半径 16 内找带 `_combat` 的有效对象，排除 `prey`、`smallcreature`、`INLIMBO`，并要求对方以自己为目标或在自身物理半径加 8 的近范围。`attacked` 监听可以另外直接登记攻击者。普通巨鹿有 `targetbase` 且新目标是玩家时，减一下建筑计数并忘记 `home`；`working` 有目标且目标 prefab 能在 `AllRecipes` 查到才加计数，达到 5 时清基地记忆。[重选](../../../../raw/current/scripts/prefabs/deerclops.lua#L82-L149)、[受击登记](../../../../raw/current/scripts/prefabs/deerclops.lua#L198-L203)、[新目标](../../../../raw/current/scripts/prefabs/deerclops.lua#L266-L276)、[安装](../../../../raw/current/scripts/prefabs/deerclops.lua#L438-L470)
- **岸边追击。** 追击节点只在到战斗目标的距离超过 `CalcAttackRangeSq()` 且目标未在有效地面时启用岸边偏距回调。回调用普通攻击距离减 0.25，从目标向本体方向试点是否为地面，通过返回 0，否则用投石机攻击和保留目标范围、最大可行走平台半径及 1 之和。该偏距改变寻路点和后续距离检查，实际尝试攻击仍读战斗目标。[岸边回调](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L14-L18)、[地面测试](../../../../raw/current/scripts/ocean_util.lua#L257-L262)、[偏移、行动、放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L65-L114)

### 补冰请求与执行

- `ShouldGrowIce` 先要求 `hasicelance` 且当前未失衡。无战斗目标时，须未燃烧、没有脱战待清圈任务，并且缺攻击冰晶或可补缺失的眼晶。有战斗目标时，先挡住缺两枚攻击冰晶、眼晶尚在且正在燃烧的组合，再允许两类请求：有光环能力、暂无身边圈且狂暴维持门已过，或未燃烧且两枚攻击冰晶都缺失。[候选条件](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L95-L115)、[脱战与狂暴门](../../../../raw/current/scripts/prefabs/deerclops.lua#L287-L299)、[阈值](../../../../raw/current/scripts/prefabs/deerclops.lua#L589-L610)
- SG 接收 `doicegrow` 后可能等待 `busy` 结束，实际 `TryIceGrow` 会重新看战斗目标、燃烧、冰晶和冰圈。有目标且未燃烧时，SG 除了补两枚，也允许补一枚攻击冰晶的已发请求；脱战任务和狂暴维持是 Brain 候选门的一部分，SG 生长态另按狂暴条件决定是否补眼晶。见 [[reference/stategraphs/SGdeerclops#晶体生长失衡与狂暴|冰晶状态和时点]]。[请求接收](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L399-L407)、[实际条件](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L251-L276)、[选补眼晶](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1204-L1232)

## 常见陷阱与限制

- **墙体攻击和拆基地使用各自的候选链。** 上层 `AttackWall` 消费墙体与 `combat`，下层 `BaseDestroy` 消费基地记忆与非墙结构。缓冲锤击可能触发失败回调，随后同一 SG 帧仍可 `Destroy` 原目标。若要判定实际施工，以 `workable` 的工作与完成事件为准。[墙体](../../../../raw/current/scripts/behaviours/attackwall.lua#L10-L40)、[建筑筛选](../../../../raw/current/scripts/brains/deerclopsbrain.lua#L20-L35)、[缓冲清理](../../../../raw/current/scripts/entityscript.lua#L1596-L1601)、[SG 拆除](../../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L893-L908)、[工作与完成事件](../../../../raw/current/scripts/components/workable.lua#L148-L166)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核验两形态的宿主装配、树节点顺序、补冰门禁、墙体候选与拆基地执行差异、仇恨与岸边追击、离场衔接。未展开 Wander 通用内部状态、地图路径实际可达性、同 tick 多事件队列可见次序；未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
