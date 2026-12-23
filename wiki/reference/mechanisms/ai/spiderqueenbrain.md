---
title: "蜘蛛女王行为树（spiderqueenbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "蜘蛛女王优先处理恐慌，再依次尝试活体结巢、产仔、追击及游荡。结巢查年龄和周边间距，产仔另查忙碌状态与生产预算。"
aliases: ["spiderqueenbrain", "蜘蛛女王行为树", "蜘蛛女王 AI", "蜘蛛女王结巢条件", "蜘蛛女王产仔门禁"]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:27519578"
sources: ["brains/spiderqueenbrain.lua", "brains/braincommon.lua", "prefabs/spiderqueen.lua", "stategraphs/SGspiderqueen.lua", "components/incrementalproducer.lua", "behaviourtree.lua", "brain.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "behaviours/panic.lua", "behaviours/avoidelectricfence.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 蜘蛛女王行为树（spiderqueenbrain）

## 快速判断

- 活体 [[reference/prefabs/spiderqueen#注册与构造|蜘蛛女王]] 先加载 `brains/spiderqueenbrain`，主模拟先装 SG 再调用 `SetBrain`。实体在可启动条件下构造 Brain，内部启动调用 `OnStart` 建树，之后由 Brain 更新访问行为树。[模块加载](../../../../raw/current/scripts/prefabs/spiderqueen.lua#L20) [端界](../../../../raw/current/scripts/prefabs/spiderqueen.lua#L147-L151) [安装](../../../../raw/current/scripts/prefabs/spiderqueen.lua#L223-L224) [实例化与休眠边界](../../../../raw/current/scripts/entityscript.lua#L1129-L1172) [启动与更新](../../../../raw/current/scripts/brain.lua#L206-L236) [建树](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L51-L73)
- 结巢分支排在产仔和追击之前。两者的动作节点只把宿主转入相应状态，出生实体和替换宿主由 [[reference/stategraphs/SGspiderqueen#破巢产仔与结巢|状态图]] 执行。巢破裂生成女王以及尸体变异是独立的 Prefab 生命周期链。[优先级](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L51-L67) [动作节点](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)

## 关键流程

根节点传入 2 秒作为重评周期。重评时从上往下访问，首个返回 `SUCCESS` 或 `RUNNING` 的分支通常占优。未到下一轮时可继续访问当前的 `RUNNING` 分支。它不是每 2 秒产生一次动作的固定计时器。[根节点](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L51-L69) [重评与继续](../../../../raw/current/scripts/behaviourtree.lua#L533-L557) [访问](../../../../raw/current/scripts/behaviourtree.lua#L582-L636) [访问及复位](../../../../raw/current/scripts/behaviourtree.lua#L20-L27)

| 优先级 | 判定、执行与结果 |
| --- | --- |
| 通用恐慌 → 电围栏恐慌 | 火焰伤害、月亮灼伤标记或作祟恐慌可触发先行的 `Panic`，交给移动组件改变跑向。随后才检查电围栏恐慌标记，节点收到新电场事件会设躲避方向，进入运行时清战斗目标再按该方向移动。[节点顺序](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L51-L55) [通用门禁](../../../../raw/current/scripts/brains/braincommon.lua#L87-L107) [恐慌移动](../../../../raw/current/scripts/behaviours/panic.lua#L7-L22) [电场方向登记](../../../../raw/current/scripts/behaviours/avoidelectricfence.lua#L5-L20) [电场躲避](../../../../raw/current/scripts/behaviours/avoidelectricfence.lua#L59-L71) |
| 结巢 | `CanPlantNest()` 要求实体存活时间严格大于 1.5 个完整游戏日（720 秒）。先扫描半径 4 的 `blocker`，若严格 3 距离内有其他有效且可见的阻挡者即失败。再查 20 距离内有无带 `spiderden` 的实体或其他 `spiderqueen`。门禁通过便进 `makenest`，此条件本身没有 `busy` 或有无战斗目标的额外判定。[结巢门禁](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L18-L45) [附近实体查询](../../../../raw/current/scripts/simutil.lua#L233-L237) [时间定义](../../../../raw/current/scripts/entityscript.lua#L435-L437) [游戏日定义](../../../../raw/current/scripts/tuning.lua#L19-L29) [门槛](../../../../raw/current/scripts/tuning.lua#L2018-L2020) [动作](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L57-L61) |
| 产仔 | 要求实体存活时间大于 5 秒，当前 SG 无 `busy`，且 `incrementalproducer:CanProduce()` 返回真。该调用可重填预算，选中后进入 `poop_pre`。宿主的动态容量和增量均使用 20 距离内有 `player` 且无 `playerghost` 的数量，当前已有随从数由 `leader.numfollowers` 提供。[选择](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L12-L16) [动作](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L60-L61) [宿主计数和接线](../../../../raw/current/scripts/prefabs/spiderqueen.lua#L73-L75) [动态预算](../../../../raw/current/scripts/prefabs/spiderqueen.lua#L99-L112) [范围](../../../../raw/current/scripts/tuning.lua#L2017-L2020) [重填](../../../../raw/current/scripts/components/incrementalproducer.lua#L20-L36) |
| 追击 → 游荡 | `ChaseAndAttack` 读取既有 `combat.target`，没有传额外找目标回调。追击节点会移动并调 `combat:TryAttack()`，距离判定达到 40 或有效的追击计时超过 60 秒时放弃。第七参数参与无效地面目标的接近点计算。目标死亡时结束，缺失或失效时清理并失败。没有更高优先级分支接手时，`Wander` 负责在停留与移动之间切换。[实参](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L65-L67) [选靶与移动](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L101) [退出条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L119) [游荡](../../../../raw/current/scripts/behaviours/wander.lua#L43-L70) |

## 常见陷阱与限制

- `GetTimeAlive()` 按该实体生成后的经过时间计算，战斗、停留等也计入。结巢用带标签的附近实体作间距门禁。普通蜘蛛巢破巢时的密度阈值使用另一条规则，详见 [[reference/prefabs/spiderqueen#普通蜘蛛巢怎样生成女王|普通蜘蛛巢生成女王]]。[时间定义](../../../../raw/current/scripts/entityscript.lua#L435-L437) [结巢](../../../../raw/current/scripts/brains/spiderqueenbrain.lua#L18-L45)
- 产仔门禁通过后，SG 在生产帧再查预算，动画结束又查一次来决定是否续轮。组件的 10 秒是重填新预算的间隔，已有预算可以连续消费。近处玩家数变化或产物生成失败时，应分别追预算和实际产物，参见 [[reference/components/incrementalproducer#关键接口|组件规则]]。[常量](../../../../raw/current/scripts/tuning.lua#L2017) [装填与扣减](../../../../raw/current/scripts/components/incrementalproducer.lua#L20-L49) [动画循环](../../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L196-L215)
- `onattackother` 和 `onmissother` 都会清除追击计时，后续未能尝试攻击时重新设置。主动扫描与受击指定目标均属于活体的 `combat` 接线，详见 [[reference/prefabs/spiderqueen#受击与随从|受击与随从]]。[事件与清表](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) [重新开始计时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114) [宿主目标回调](../../../../raw/current/scripts/prefabs/spiderqueen.lua#L36-L71)

## 验证记录

- 源码审阅于 2026-11-22，Steam build 26474873。核对安装、树的优先级和重评、结巢及产仔门禁、追击退出，以及动作接入。
- 未穷举寻路地形、同时到达的事件和多人边界。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
