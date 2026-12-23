---
title: "龙蝇行为树（dragonflybrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查龙蝇越界退场、选岩浆池吐虫、卡住时尝试攻击、追击和拉回落点的优先级。"
aliases: ["dragonflybrain", "龙蝇行为树", "龙蝇 AI", "龙蝇选池", "龙蝇越界", "龙蝇追击"]
tags: [mechanism, ai, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["brains/dragonflybrain.lua", "brain.lua", "behaviourtree.lua", "behaviours/doaction.lua", "behaviours/leash.lua", "behaviours/chaseandattack.lua", "prefabs/dragonfly.lua", "prefabs/dragonfly_spawner.lua", "prefabs/lava_pond.lua", "stategraphs/SGdragonfly.lua", "components/combat.lua", "components/knownlocations.lua", "components/rampingspawner.lua", "components/stuckdetection.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙蝇行为树（dragonflybrain）

## 快速判断

- [[reference/prefabs/dragonfly#注册与构造|龙蝇活体]]主模拟的工厂实际安装 `brains/dragonflybrain` 返回的类。`SetBrain` 在实体可启脑且未被停止时启动它，启脑后创建行为树并补记落点。根优先节点参数为 0.25 秒，按退场、待吐虫、追击、拉回落点的顺序决策。[加载与安装](../../../../raw/current/scripts/prefabs/dragonfly.lua#L1) [工厂安装](../../../../raw/current/scripts/prefabs/dragonfly.lua#L490-L521) [实体启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) [Brain 初始化](../../../../raw/current/scripts/brain.lua#L205-L218) [分支与返回](../../../../raw/current/scripts/brains/dragonflybrain.lua#L62-L100)
- 吐虫分支读 `rampingspawner` 的剩余配额，初次评估若离选点严格小于 5，`Leash` 当即让出，可以直接请求 `spawnlavae`。找不到岩浆池时取自身当时的位置，也可原地请求。是否进入吐虫态、何时落子由 [[reference/stategraphs/SGdragonfly#普攻与吐虫|状态图]] 决定，出虫动作回调把已选位置清掉。[择点](../../../../raw/current/scripts/brains/dragonflybrain.lua#L43-L60) [节点提交](../../../../raw/current/scripts/brains/dragonflybrain.lua#L71-L86) [就地让出](../../../../raw/current/scripts/behaviours/leash.lua#L10-L20) [严格小于](../../../../raw/current/scripts/behaviours/leash.lua#L39-L50) [状态门](../../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L59-L66) [动画回调](../../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L675-L687)
- 位置基准读 `knownlocations.spawnpoint`。Brain 初始化用当时位置补缺值，场地生成器的回调可覆写为生成落点的地面坐标。[补缺值](../../../../raw/current/scripts/brains/dragonflybrain.lua#L96-L98) [覆写语义](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) [落点赋值](../../../../raw/current/scripts/prefabs/dragonfly_spawner.lua#L25-L32)

## 关键流程

### 退场优先级

1. `ShouldResetFight` 在 `reset` 为空或假时，以水平平方距离判断是否离落点达到 60，或用当前位置和参数 4 查地图四周是否环水。命中时先置 `reset` 再调用宿主 `Reset()`，后者清随从目标和移动、标记随从撤离。两条件均未命中则清 `self.resetting`。每次判断还把 `reset` 同步到状态图的 `mem.flyover`。因读档等入口已置 `reset` 的实体沿同一退场分支处理。[脑的触发和副作用](../../../../raw/current/scripts/brains/dragonflybrain.lua#L14-L28) [距离值](../../../../raw/current/scripts/tuning.lua#L2627) [宿主撤虫](../../../../raw/current/scripts/prefabs/dragonfly.lua#L221-L229) [宿主 `Reset`](../../../../raw/current/scripts/prefabs/dragonfly.lua#L261-L267) [读档触发](../../../../raw/current/scripts/prefabs/dragonfly.lua#L401-L408)
2. `ShouldRetryReset` 第一次置 `self.resetting=true` 并返回假，因此由 `DoAction` 提交无目标 `GOHOME`。后续评估时，已有该缓冲动作，可继续推进原节点。缓冲为空或变成其他动作时，位置在前的无操作 `ActionNode` 会报成功并重置后面的 `DoAction` 节点，使它可再从 `READY` 提交。`DoAction` 经过 locomotor 提交后进入 `RUNNING`，可由动作结果回调结束，也可因动作无效失败。宿主实际离场由 `flyaway` 的第 6 秒回调负责。[退场子树](../../../../raw/current/scripts/brains/dragonflybrain.lua#L30-L41) [优先级与动作节点](../../../../raw/current/scripts/brains/dragonflybrain.lua#L62-L75) [动作成功](../../../../raw/current/scripts/behaviourtree.lua#L264-L270) [节点重置](../../../../raw/current/scripts/behaviourtree.lua#L589-L635) [提交和结果](../../../../raw/current/scripts/behaviours/doaction.lua#L11-L56) [动作映射](../../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L91-L94) [实际飞离](../../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L419-L453)

### 选岩浆池、尝试吐虫与追击

| 优先分支 | 条件、继续执行与失败边界 |
|---|---|
| 准备吐虫 | 待生成数不大于 0 时清 `_spawnpos`。数为正且尚未选点，则在 `spawnpoint` 附近搜索参数 60 范围的 `lava` 标签实体，有候选随机取一个的位置，空集回退到龙蝇当前位置。点有效时令 `sg.mem.flyover` 为真。此点供移动，吐出的岩浆虫实际落在龙蝇朝向前方。[选点条件](../../../../raw/current/scripts/brains/dragonflybrain.lua#L43-L55) [岩浆池标签](../../../../raw/current/scripts/prefabs/lava_pond.lua#L145-L198) [搜索半径](../../../../raw/current/scripts/tuning.lua#L2627) [实际落点](../../../../raw/current/scripts/prefabs/dragonfly.lua#L336-L343) |
| 有配额时的并行分支 | `Leash` 的最大／返回参数均为 5。初评严格小于 5 时它报 `FAILED`，给下一节点发 `spawnlavae` 的机会；已启动移动时继续到距离不大于 5，报 `SUCCESS`。吐虫态到第 59 帧且 Brain 仍在，才清已选点并调用 `SpawnEntity()`。并行的循环节点中，忙碌且非 `hit` 时重置卡住计时，否则卡住且攻击未冷却便尝试 `TryAttack()`，仍接受战斗组件和状态图的攻击门禁。[并行树](../../../../raw/current/scripts/brains/dragonflybrain.lua#L71-L86) [距离与节点状态](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) [边界比较](../../../../raw/current/scripts/behaviours/leash.lua#L39-L60) [卡住参数](../../../../raw/current/scripts/prefabs/dragonfly.lua#L578) [卡住检测](../../../../raw/current/scripts/components/stuckdetection.lua#L16-L42) [吐虫帧](../../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L675-L687) [脑回调](../../../../raw/current/scripts/brains/dragonflybrain.lua#L57-L60) [战斗门](../../../../raw/current/scripts/components/combat.lua#L780-L795) [攻击尝试](../../../../raw/current/scripts/components/combat.lua#L829-L843) |
| 追击 | 前两项未得到运行或成功的节点时进入 `ChaseAndAttack(inst)`。它没有额外传入找敌回调，从战斗组件验证并读取现目标。入场无目标报失败，运行中目标无效报失败、已死报成功，二者都清目标和停止。追击会移动到目标、调整朝向并尝试攻击。场地重选机制仍由本体每 3 秒的战斗回调驱动。[根分支](../../../../raw/current/scripts/brains/dragonflybrain.lua#L87-L94) [目标门](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64) [追击与尝试](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L101) [本体重选接线](../../../../raw/current/scripts/prefabs/dragonfly.lua#L524-L532) |
| 回落点 | `ChaseAndAttack` 让出后最后试 `Leash(HomePoint, 20, 10)`，初评在严格小于 20 时让出，已运行时返回到 10 内或线上才报成功。根树使用这四个分支，游荡节点仍在注释里。[基准位置](../../../../raw/current/scripts/brains/dragonflybrain.lua#L10-L12) [末尾分支](../../../../raw/current/scripts/brains/dragonflybrain.lua#L87-L94) [Leash 状态](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) [边界比较](../../../../raw/current/scripts/behaviours/leash.lua#L39-L60) |

## 常见陷阱与限制

- 优先节点在重评时选择首个返回 `RUNNING` 或 `SUCCESS` 的当前分支，重评间隔内可继续访问已选的运行中节点。条件节点在 `WhileNode` 内由并行节点访问，条件转假时退出该分支。因此 0.25 是对应优先节点的重评参数，出虫仍按动作帧执行。[优先重评](../../../../raw/current/scripts/behaviourtree.lua#L533-L557) [节点选择](../../../../raw/current/scripts/behaviourtree.lua#L582-L635) [并行条件访问](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) [`WhileNode` 定义](../../../../raw/current/scripts/behaviourtree.lua#L771-L777)
- `Stop()` 停波间计时并撤移速乘数，仍保留剩余配额。脑依据配额选点，当前吐虫动画在第 59 帧对 Brain 仍在时可继续提交。原版需要收尾时用宿主的 `Stop()`／`Reset()` 配对，已入状态的动作另按状态图控制。[脑的配额门](../../../../raw/current/scripts/brains/dragonflybrain.lua#L43-L60) [状态提交帧](../../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L675-L687) [组件停止及清理](../../../../raw/current/scripts/components/rampingspawner.lua#L128-L149) [宿主收尾](../../../../raw/current/scripts/prefabs/dragonfly.lua#L345-L352)

## 验证记录

- 2026-11-22，Steam build `26474873`。源码审阅核对活体装配、根节点优先级、退场和选池条件、移动节点状态和吐虫落帧接线。
- 未覆盖围墙、寻路阻塞和水陆边缘的实测路径，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
