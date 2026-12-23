---
title: "复活的骨架与远古织影者行为树（stalkerbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查四种骨架的行为分支、中庭技能优先级与阶段门禁、洞穴缠绕、地表游荡和 NPC 跟随检视及腐化。"
aliases: [stalkerbrain, 远古织影者行为树, 复活的骨架行为树, 织影者技能优先级, 织影者心控条件, 织影者 NPC 跟随]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: [brains/stalkerbrain.lua, prefabs/stalker.lua, stategraphs/SGstalker.lua, behaviourtree.lua, brain.lua, entityscript.lua, behaviours/chaseandattack.lua, behaviours/chaseandattackandavoid.lua, componentutil.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 复活的骨架与远古织影者行为树（stalkerbrain）

## 快速判断

- 职责与适用。[[reference/prefabs/stalker|四种骨架]]在主模拟安装同一个 `brains/stalkerbrain.lua`。`OnStart` 按 `npcstalker`、`atriumstalker`、`canfight`、其余的顺序选 NPC、中庭、洞穴及地表行为。[模块引入](../../../../raw/current/scripts/prefabs/stalker.lua#L80) · [宿主装配](../../../../raw/current/scripts/prefabs/stalker.lua#L1457-L1512) · [四根分支](../../../../raw/current/scripts/brains/stalkerbrain.lua#L451-L624)
- 优先使用。查中庭技能排序、冷却副作用和吃兵门禁看[中庭战斗](#中庭战斗)。看动作前摇或技能何时结算，转到[[reference/stategraphs/SGstalker#攻击召唤与心控|SGstalker]]。
- 重要副作用。部分候选查找失败即开始短冷却，发出 `PushEvent` 后状态图还会检查是否忙碌或已死。NPC 设置跟随对象与记台词是独立的行为副作用。[技能谓词](../../../../raw/current/scripts/brains/stalkerbrain.lua#L61-L111) · [事件发送](../../../../raw/current/scripts/brains/stalkerbrain.lua#L528-L539) · [状态图门禁](../../../../raw/current/scripts/stategraphs/SGstalker.lua#L130-L165) · [跟随](../../../../raw/current/scripts/brains/stalkerbrain.lua#L252-L276)
- 修改边界。安装用 `SetBrain`，实体睡眠待定、处于 limbo 或已睡着时可延迟实例化。可启动的实例进入 `Brain:_Start_Internal()`，先跑 `OnStart` 构建树。[安装与启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) · [Brain 启动](../../../../raw/current/scripts/brain.lua#L205-L225)

## 关键流程

各根 `PriorityNode` 的配置重评周期为 0.5 秒。重评时从先到后找 `SUCCESS` 或 `RUNNING`，周期内继续访问仍 `RUNNING` 的已选子节点，结束可清除最近评估时间。这里的 `WhileNode` 组合条件与子节点，运行中重判。`IfNode` 先检查条件，再让其子任务继续到成功或失败。[优先节点](../../../../raw/current/scripts/behaviourtree.lua#L541-L559) · [重评与继续](../../../../raw/current/scripts/behaviourtree.lua#L582-L638) · [While 与 If](../../../../raw/current/scripts/behaviourtree.lua#L771-L789)

### 中庭战斗

根分支依次查失去战场、具备战斗目标时的技能选择、独立吞食、追打兼避开门、门边待机、游荡。`IsNearAtrium()` 失效先发失战处理。普通追打节点用 `combat:TryAttack()`，对应状态图再完成进态和命中。门边待机路径包含 10 秒交战重置、靠近门和朝门，之后若又等 10 秒且最近玩家击中时间 +10 秒仍早于当前时刻，可请求衰亡。[中庭根](../../../../raw/current/scripts/brains/stalkerbrain.lua#L528-L563) · [门边调值与朝向副作用](../../../../raw/current/scripts/brains/stalkerbrain.lua#L16-L25) · [回门位置](../../../../raw/current/scripts/brains/stalkerbrain.lua#L151-L176) · [追打及攻击请求](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L60-L123) · [失战](../../../../raw/current/scripts/prefabs/stalker.lua#L976-L1007)

战斗技能从上往下短路选择。防御阶段由**当前绝对生命严格小于 10000**决定，刚好 10000 走另一侧，回血也会改变下一次评估。`ShouldUseAbility` 在判定时清上一轮 `wantstospikes`、吞食缓存及回门标记。若上轮已选螺旋骨刺，本轮先跳过缠绕分支。[阶段](../../../../raw/current/scripts/brains/stalkerbrain.lua#L43-L58) · [阈值](../../../../raw/current/scripts/tuning.lua#L3402-L3404) · [顺序与清理](../../../../raw/current/scripts/brains/stalkerbrain.lua#L134-L149)

| 顺序与事件 | 判定与可能副作用 |
|---|---|
| 1. `mindcontrol` | 防御阶段且无冷却时检查可用玩家中完全疯狂者是否至少占向上取整的三分之一。集合来自当前门场地或宿主附近的有效、可见、可受 debuff 玩家。零候选使判式成为 `0 >= 0`，有战斗目标时仍可选到前摇。此处失败会启动短冷却。实际施加重扫目标，再按网络理智比例筛人。带 `dappereffects` 时阈值为 30%，否则为 40%，等于阈值也符合。[选技](../../../../raw/current/scripts/brains/stalkerbrain.lua#L104-L111) · [两类理智判法与执行](../../../../raw/current/scripts/prefabs/stalker.lua#L919-L972) · [理智阈值](../../../../raw/current/scripts/tuning.lua#L2359-L2360) |
| 2. `fossilsnare` | 无冷却才取候选，范围筛去带排除标签、已死、场地不符等对象。玩家优先，近暗影香炉光环的玩家被跳过。成功缓存 `targets`，空结果开短冷却。状态图交给生成函数后还要复查实体有效、距施法者以及中庭条件。[选择](../../../../raw/current/scripts/brains/stalkerbrain.lua#L61-L71) · [候选](../../../../raw/current/scripts/prefabs/stalker.lua#L515-L554) · [执行复查](../../../../raw/current/scripts/prefabs/stalker.lua#L608-L632) |
| 3. `shadowchannelers` | 防御阶段、`commander` 兵数为零且无引导者冷却。召唤与护盾是下游逻辑，见[[reference/prefabs/stalker#战斗阶段与随从|宿主的引导者接线]]。[候选](../../../../raw/current/scripts/brains/stalkerbrain.lua#L92-L96) |
| 4. `fossilfeast`（战斗中） | 若基本攻击没在冷却且目标够近，先让出吞食。无盾且最近被打到现在还未超过 3 秒时也让出这条分支。否则用受伤且 `FindMinions(1)` 命中的缓存判断。根树随后还有一个直接用 `ShouldFeast` 的分支，不复用上述两项战斗让位判定。[战斗与基础吞食](../../../../raw/current/scripts/brains/stalkerbrain.lua#L114-L132) · [调用顺序](../../../../raw/current/scripts/brains/stalkerbrain.lua#L528-L540) |
| 5. 刷新附近随从，再试 `fossilminions` | 前四项未选中才走到 `CheckMinions`。距上次检查严格超过 2 秒时，以门或自己为中心统计 8 单位内的 `stalkerminion` 标签。已缓存为无兵、处在防御阶段且无召唤冷却才选择此技能。[[reference/prefabs/stalker-minions|编织暗影]] · [统计与条件](../../../../raw/current/scripts/brains/stalkerbrain.lua#L51-L58) · [召唤门](../../../../raw/current/scripts/brains/stalkerbrain.lua#L98-L102) · [短路顺序](../../../../raw/current/scripts/brains/stalkerbrain.lua#L134-L149) |
| 6. `fossilspikes` | 非防御阶段、无冷却，且附近缓存无兵。有门时宿主需靠近门。以门或本体为中心找 8 单位内符合 `_combat`／`_health` 和排除标签的任意对象。命中设置 `wantstospikes`，已经走入此技能检查但未找到可用条件时启动短冷却。[候选与副作用](../../../../raw/current/scripts/brains/stalkerbrain.lua#L73-L90) |

技能动作发事件后清本轮名和数据。`PushEvent` 的状态图路径走排队，非忙活体才接上述战斗事件。缠绕另要求非空目标列表。可作用目标、场地以及技能效果请继续核对状态图的执行帧。[派发](../../../../raw/current/scripts/brains/stalkerbrain.lua#L528-L539) · [事件排队](../../../../raw/current/scripts/entityscript.lua#L1330-L1348) · [接收门禁](../../../../raw/current/scripts/stategraphs/SGstalker.lua#L130-L165)

### 洞穴缠绕与地表游荡

- **洞穴。** 有战斗目标时先用同一个 `ShouldSnare` 查缠绕，其次 `ChaseAndAttack`。后面的并行分支让 10 秒交战重置与寻 `shadowlure`／游荡同时推进。宿主按切入交战时的生命比例设置首发计时，75% 阈值的生命变化回调负责尝试恢复已暂停的计时。近暗影香炉也影响洞穴的玩家索敌与保留。[[reference/prefabs/stalker#战斗阶段与随从|洞穴阈值接线]] · [交战与生命变化回调](../../../../raw/current/scripts/prefabs/stalker.lua#L363-L397) · [树](../../../../raw/current/scripts/brains/stalkerbrain.lua#L564-L585) · [追打节点](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L114) · [索敌与保留](../../../../raw/current/scripts/prefabs/stalker.lua#L184-L214) · [保留目标](../../../../raw/current/scripts/prefabs/stalker.lua#L306-L312)
- **地表。** 第一分支在非夜晚发 `flinch`，余下分支依次提出 `skullache`、`fallapart`、寻找并朝向 `shadowlure`、游荡。两个表现事件各自更新下一次可取时间，间隔为 18／11 秒。日夜真正衰亡由 Prefab 的 `isnight` 监听另行安排。[周期与根](../../../../raw/current/scripts/brains/stalkerbrain.lua#L587-L621) · [世界时间接线](../../../../raw/current/scripts/prefabs/stalker.lua#L1280-L1304) · [监听](../../../../raw/current/scripts/prefabs/stalker.lua#L1614-L1624)

### NPC 跟随检视与腐化

- **跟随与区域谈话。** 处于非 `talking` 时，在 `ParallelNodeAny` 持续检查领袖的手持栏：既有领袖仍持 `shadowlure` 就保留，失去标签则解绑定，再从 20 单位内可用玩家里选持有者。区域变化更新时间，经过 10 秒再查兴趣区域台词。兴趣区域的已说记录写到 `stalkermanager`。主行为优先腐化，其次检视，再转向地上香炉、跟随领袖或游荡。谈话时有独立朝向分支。[领袖检查](../../../../raw/current/scripts/brains/stalkerbrain.lua#L252-L276) · [区域记录](../../../../raw/current/scripts/brains/stalkerbrain.lua#L328-L343) · [区域变更与并行分支](../../../../raw/current/scripts/brains/stalkerbrain.lua#L420-L527) · [记录归属](../../../../raw/current/scripts/prefabs/stalker.lua#L1719-L1727)
- **检视。** 16 单位扫描排除 `NOCLICK`，要求目标有 `stalkerinspectable`、该键未记录、目标附近有活玩家，且通过所在兴趣区的台词条件和可见／装备门。靠近后再查有效性、燃烧状态与兴趣条件，取目标键发台词。末句提出后，在下一次状态事件按当时目标键记账。[[reference/prefabs/ancient_husk#织影者如何检视|远古遗骸实例]] · [候选、复查与记账](../../../../raw/current/scripts/brains/stalkerbrain.lua#L348-L418) · [靠近与对话](../../../../raw/current/scripts/brains/stalkerbrain.lua#L497-L509)
- **腐化。** `cancorrupt` 开启时以自身为中心查 16 单位内可见的其他实体，排除 `NOCLICK`，要求至少一个 `_health`、`_combat`、`worm_boss_piece` 或 `inspectable` 标签。目标须有 `stalker_corruption_pre` 状态且 `sg.mem.canstalkercorrupt` 为真值，或它的 `CanStalkerCorrupt(corrupter)` 返回真值。靠近后对已选目标只复查 `IsValid()`，随后即时派发 `perform_corrupt`，交给[[reference/stategraphs/SGstalker#npc-对话与腐化|状态图]]检查进态条件。NPC Brain 停止时撤销 `changearea` 监听。[查找可见性](../../../../raw/current/scripts/simutil.lua#L31-L42) · [候选谓词](../../../../raw/current/scripts/componentutil.lua#L2473-L2477) · [标签与复查](../../../../raw/current/scripts/brains/stalkerbrain.lua#L428-L445) · [距离常量](../../../../raw/current/scripts/brains/stalkerbrain.lua#L348-L350) · [上树](../../../../raw/current/scripts/brains/stalkerbrain.lua#L483-L496) · [停止](../../../../raw/current/scripts/brains/stalkerbrain.lua#L627-L631)

## 验证记录

- 2026-11-22 源码审阅，Steam buildid 26474873。核验实际宿主与安装、四根优先级、技能谓词、状态图事件边界和 NPC 选目标链。
- 未覆盖全部对话情形、各腐化目标的消费、路径搜索或场景内调度实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
