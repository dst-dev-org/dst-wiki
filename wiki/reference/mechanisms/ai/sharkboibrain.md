---
title: "大霜鲨行为树（sharkboibrain）"
created: "2026-11-22"
updated: "2026-11-22"
type: mechanism
summary: "查大霜鲨的追击、冷却走位和无目标时的行为，以及投降后如何按交易意图、距离和库存面向玩家。选招和判伤由 SG 执行。"
aliases: ["sharkboibrain", "大霜鲨 AI", "大霜鲨追击", "大霜鲨仇恨", "大霜鲨交易面向", "大霜鲨断货"]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:26474873"
sources: ["brains/sharkboibrain.lua", "prefabs/sharkboi.lua", "brain.lua", "entityscript.lua", "behaviourtree.lua", "behaviours/chaseandattack.lua", "behaviours/leash.lua", "behaviours/faceentity.lua", "behaviours/wander.lua", "components/combat.lua", "components/grouptargeter.lua", "components/trader.lua", "components/sharkboimanager.lua", "stategraphs/SGsharkboi.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大霜鲨行为树（sharkboibrain）

## 快速判断

- `prefabs/sharkboi.lua` 加载 `brains/sharkboibrain` 并在主模拟 `SetBrain`。实体具备启动条件时才调用 Brain 的 `OnStart` 建树。投降前后沿用同一棵树，由当前状态、敌意和交易组件改变分支。[加载与安装](../../../../raw/current/scripts/prefabs/sharkboi.lua#L27)、[主模拟安装](../../../../raw/current/scripts/prefabs/sharkboi.lua#L778-L787)、[实体启动门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[Brain 启动](../../../../raw/current/scripts/brain.lua#L205-L218)、[大霜鲨建树](../../../../raw/current/scripts/brains/sharkboibrain.lua#L117-L200)
- 查如何入仇恨、水域内外如何保留目标以及冷却时如何逼近，见[选敌与追击](#选敌与追击)。冲锋、潜钻和近战三连由 [[reference/stategraphs/SGsharkboi#选招与近战三连|状态图]]决定。[重选与保持](../../../../raw/current/scripts/prefabs/sharkboi.lua#L149-L241)、[攻击尝试](../../../../raw/current/scripts/brains/sharkboibrain.lua#L125-L148)
- 投降后按库存、交互距离与玩家的给物意图决定对白和面向。收鱼资格、待发奖励和退场由 [[reference/prefabs/sharkboi#投降换鱼与结算|宿主交易链]]处理。[交易分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L156-L183)、[商人装配](../../../../raw/current/scripts/prefabs/sharkboi.lua#L290-L331)

## 关键流程

### 分支优先级与重评

根和内部优先级节点的配置周期为 0.5 秒。`PriorityNode` 重选时按顺序尝试，采用第一个返回 `SUCCESS` 或 `RUNNING` 的分支。期间可以继续访问正在运行的分支。最外层 `WhileNode` 每次被访问都检查 SG 标签，`jumping`、`defeated` 或 `sleeping` 任一存在就让树内这些决策让位。门禁读的是状态标签，实体休眠由宿主和 `EntityScript` 另行处理。[根与内部节点](../../../../raw/current/scripts/brains/sharkboibrain.lua#L117-L200)、[优先级调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L633)、[条件节点与组合](../../../../raw/current/scripts/behaviourtree.lua#L661-L689)、[While／If](../../../../raw/current/scripts/behaviourtree.lua#L768-L789)

| 顺序 | 候选条件 | 行为与证据 |
|---|---|---|
| 1 | `combat:InCooldown()` | `Leash` 以当前战斗目标的位置作中心，在范围边缘外运行至内圈，随后尝试面向当前战斗目标。无目标时让位。详见[选敌与追击](#选敌与追击)。[冷却分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L24-L35)、[节点接线](../../../../raw/current/scripts/brains/sharkboibrain.lua#L124-L130) |
| 2 | 战斗追击节点取得或保有战斗目标 | 独立的范围尝试与 `ChaseAndAttack` 并行，挂低优先级战斗对白。无可用战斗目标时，追击分支让位。[并行](../../../../raw/current/scripts/brains/sharkboibrain.lua#L131-L148)、[追击取目标](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L64) |
| 3 | `hostile` 条件通过 | 前两支让位后，取嘲讽对白并游荡。此处是 `IfNode`，其条件在一次子流程运行期间可保持此前的通过结果。[敌意分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L149-L155)、[If 实现](../../../../raw/current/scripts/behaviourtree.lua#L780-L789) |
| 4 | 已挂 `trader` 且库存 `<= 0` | 先面向 20 范围内试图交易者，之后游荡。此处亦为 `IfNode`。[断货分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L74-L84)、[节点接线](../../../../raw/current/scripts/brains/sharkboibrain.lua#L156-L161) |
| 5 | 已挂 `trader` 且库存 `> 0` | 优先响应较远交易意图并配对白，接着响应近身交易意图，随后尝试短时面向最近玩家、游荡，最后保底游荡。`WhileNode` 被访问时会复查库存条件。[友好分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L162-L183) |
| 6 | 上述分支让位 | 尝试面向最近活玩家并配初见对白，完成后为游荡与 10 秒等待的并行择先结束；无法进入或完成面向时另有游荡后备。[初见分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L184-L198)、[顺序节点](../../../../raw/current/scripts/behaviourtree.lua#L319-L335)、[并行择先](../../../../raw/current/scripts/behaviourtree.lua#L661-L695) |

### 选敌与追击

- 重选由宿主 `combat` 每 3 秒触发，`RetargetFn` 仅在 `hostile` 时更新玩家组。大霜鲨在管理器的竞技场内时，名单取同场的可见活人，排除玩家幽灵。场外走默认 24 范围玩家搜索。保留已有目标另要求敌意与 `CanTarget`，场内要求仍在竞技场，场外要求距离严格小于 24。自身受击时没有商人组件且没有留在近攻击距离内的玩家目标，会尝试把攻击者设为目标，生命在下限以上还能触发 `StartAggro`。开敌意时两个招式计时从通常时长的一半开始。[组名单和重选](../../../../raw/current/scripts/prefabs/sharkboi.lua#L149-L216)、[保留目标与开仇恨](../../../../raw/current/scripts/prefabs/sharkboi.lua#L218-L262)、[周期接线](../../../../raw/current/scripts/prefabs/sharkboi.lua#L760-L769)、[实际重选任务](../../../../raw/current/scripts/components/combat.lua#L250-L286)、[默认距离和计时](../../../../raw/current/scripts/tuning.lua#L6982-L6993)
- 已有玩家目标时，`grouptargeter:TryGetNewTarget()` 可以抽不到候选。通过抽签后，已有目标在攻击范围内则要求新候选也在 `8 + 目标碰撞半径` 内，否则要求新候选在 12 内。已有目标非玩家或没有目标时，从通过筛选的玩家中随机取人，此分支远距阈值为 15。重选候选还需通过战斗组件的有效性与仇恨条件。管理器首次开战的场地门禁和宿主重选各有监听入口。[重选距离](../../../../raw/current/scripts/prefabs/sharkboi.lua#L190-L216)、[抽签](../../../../raw/current/scripts/components/grouptargeter.lua#L117-L147)、[战斗组件接纳](../../../../raw/current/scripts/components/combat.lua#L250-L271)、[设目标](../../../../raw/current/scripts/components/combat.lua#L473-L482)、[竞技场开战监听](../../../../raw/current/scripts/components/sharkboimanager.lua#L516-L532)
- 冷却时 `Leash` 以默认 4.5 为外阈值、3 为回返阈值，到达回返内圈时返回 `SUCCESS`。包装节点将这次成功变成 `FAILED`，以便评估其后的 `FaceEntity`。后者核对对象仍是当前战斗目标，在 SG 有 `canrotate` 时才面向。[链路](../../../../raw/current/scripts/brains/sharkboibrain.lua#L24-L35)、[节点参数](../../../../raw/current/scripts/brains/sharkboibrain.lua#L125-L130)、[Leash 行为](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29)、[距离检查](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60)、[包装节点](../../../../raw/current/scripts/behaviourtree.lua#L415-L423)、[面向执行](../../../../raw/current/scripts/behaviours/faceentity.lua#L43-L55)、[默认近战范围](../../../../raw/current/scripts/tuning.lua#L6982-L6986)
- 并行的 `ConditionWaitNode` 在访问时重读目标，目标在 `8 + 目标碰撞半径` 内且普攻不冷却时临时开 `ignorehitrange` 调 `TryAttack(target)`，随后复位。回调固定返回假，节点本身继续 `RUNNING`。同级 `ChaseAndAttack` 还会追随已有目标并发常规攻击尝试。真正的选招与攻击帧见 [[reference/stategraphs/SGsharkboi#选招与近战三连|执行端]]。[并行攻击尝试](../../../../raw/current/scripts/brains/sharkboibrain.lua#L135-L148)、[节点返回规则](../../../../raw/current/scripts/behaviourtree.lua#L247-L253)、[常规追击执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L65-L102)、[攻击组件门禁](../../../../raw/current/scripts/components/combat.lua#L780-L795)、[事件提交](../../../../raw/current/scripts/components/combat.lua#L829-L843)、[全图攻击事件](../../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L139-L143)

### 交易意图与游荡

- 有库存时，先找半径 `4 <= 距离 < 20` 的玩家，允许尝试交易对白，再找距离 `< 4` 的玩家做单纯面向。断货时也会看距离 `< 20` 的交易者。找人按 `AllPlayers` 顺序找首个符合条件的可见活玩家，排除幽灵。`trader:IsTryingToTradeWithMe` 检查目标指向本体的给物缓冲动作或远程交互。此处反映玩家意图，实际收鱼仍按宿主的交易门禁。[距离与选人](../../../../raw/current/scripts/brains/sharkboibrain.lua#L7-L8)、[交易候选](../../../../raw/current/scripts/brains/sharkboibrain.lua#L50-L84)、[决策分支](../../../../raw/current/scripts/brains/sharkboibrain.lua#L156-L183)、[意图消费](../../../../raw/current/scripts/components/trader.lua#L51-L65)
- 取到交易候选会设置 `trading` 持续窗口 `0.5 + FRAMES`，尝试恢复 `canrotate`。面向期间重新核对意图，继续时刷新窗口，意图不成立时清标记。维持函数读取的是该对象的交易意图，初选的距离筛选发生在取目标时。换鱼请求走交易组件，`give` 状态才发礼。[候选与维持](../../../../raw/current/scripts/brains/sharkboibrain.lua#L15-L22)、[交易回调](../../../../raw/current/scripts/brains/sharkboibrain.lua#L50-L84)、[面向复查](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55)、[标记与计时](../../../../raw/current/scripts/prefabs/sharkboi.lua#L374-L407)、[执行帧](../../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L667-L683)
- `WanderAroundHole` 给 `Wander` 的步长参数为 5.5。有追踪冰钓洞时，以洞的半径加 2.5 作为避让半径，目标处在避让范围内便优先向远离洞的方向走。没有洞或站在同一坐标时，由 `Wander` 回退择向。管理器开战移洞会触发本体清除追踪引用。[择向与节点构造](../../../../raw/current/scripts/brains/sharkboibrain.lua#L86-L108)、[游荡实际读值](../../../../raw/current/scripts/behaviours/wander.lua#L122-L162)、[洞引用生命周期](../../../../raw/current/scripts/prefabs/sharkboi.lua#L622-L633)、[开战移洞](../../../../raw/current/scripts/components/sharkboimanager.lua#L199-L206)

## 验证记录

- 2026-11-22 源码审阅（Steam build 26474873）。核对宿主装配与启动，分支顺序与重评，战斗与交易的候选门禁、实际消费者和游荡回退。
- 未穷举所有节点睡眠调度或多人交互竞争。未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
