---
title: "猎犬行为树（houndbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "说明猎犬在恐慌、咬墙、啃尸、追击、回家、找食与跟随之间如何选择，以及动作如何交给 locomotor、战斗组件和 SGhound。"
aliases: ["houndbrain", "猎犬行为树", "猎犬什么时候啃尸体", "猎犬追击与跟随"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/houndbrain.lua", "brains/braincommon.lua", "brains/wargbrain.lua", "prefabs/hound.lua", "prefabs/warglet.lua", "prefabs/corpses.lua", "entityscript.lua", "brain.lua", "behaviourtree.lua", "behaviours/attackwall.lua", "behaviours/chaseandattack.lua", "behaviours/leash.lua", "behaviours/doaction.lua", "behaviours/standstill.lua", "behaviours/follow.lua", "behaviours/faceentity.lua", "components/combat.lua", "stategraphs/SGhound.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 猎犬行为树（houndbrain）

## 快速判断

- [[reference/prefabs/hound|猎犬、火焰猎犬、寒冰猎犬、恐怖猎犬与蔷薇狼]]在主模拟安装 `houndbrain`。搜索和维持战斗对象由宿主的 `combat` 回调负责，Brain 通常按已有目标选动作，[[reference/stategraphs/SGhound|SGhound]] 在对应状态执行。[宿主接线](../../../../raw/current/scripts/prefabs/hound.lua#L521-L561)、[追击节点](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L53)
- 排查为何放下战斗去啃尸时，先看下文优先级及最近受击时间。排查为何已有用餐或攻击动作却没结算时，检查状态入口与执行帧。[啃尸优先级](../../../../raw/current/scripts/brains/houndbrain.lua#L199-L232)、[动作时间线](../../../../raw/current/scripts/stategraphs/SGhound.lua#L225-L238)
- 恐怖猎犬在建树时按 `lunar_aligned` 跳过啃尸和找地面食物。共用 SG 的 [[reference/prefabs/warglet|青年座狼]] 安装 [[reference/mechanisms/ai/wargbrain|座狼行为树]]，而同厂的 `moonhound` 通过 `custombrain` 选 `moonbeastbrain`。[分支门禁](../../../../raw/current/scripts/brains/houndbrain.lua#L196-L247)、[恐怖猎犬](../../../../raw/current/scripts/prefabs/hound.lua#L812-L820)、[月亮变体](../../../../raw/current/scripts/prefabs/hound.lua#L735-L741)、[青年座狼](../../../../raw/current/scripts/prefabs/warglet.lua#L275-L309)、[Brain 引用](../../../../raw/current/scripts/prefabs/warglet.lua#L18)

## 关键接口

| 节点／配置 | 本树的用法与影响 |
|---|---|
| `ChaseAndAttack(inst, max_chase_time, give_up_dist, ...)` | 常规树和陶土树的具体用值见下文。`max_chase_time` 是追击时限（秒），`give_up_dist` 是可选放弃距离。找到目标并开始追击时设计时起点。`onattackother` 或 `onmissother` 清掉起点，之后首次 `TryAttack()` 返回假时重设。已计时且超过时限，或目标距离达到配置的放弃距离时，节点调用 `combat:GiveUp()` 丢弃目标、停止移动并返回 `FAILED`。[参数和事件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L33)、[计时起点](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L53)、[追击和放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L117)、[丢弃目标](../../../../raw/current/scripts/components/combat.lua#L519-L533) |
| `Leash(inst, positionfn, max_dist, inner_return_dist, running)` | 目标位置为空或尚未达到启动距离时，未运行的节点返回 `FAILED`。达到启动距离可进入 `RUNNING`，运行中到达返回阈值内转 `SUCCESS`，否则继续向回调位置移动。参数可为数值或回调结果。[距离及返回值](../../../../raw/current/scripts/behaviours/leash.lua#L1-L59) |
| `DoAction(inst, actionfn, name, run, timeout)` | 食物分支以 `run = true` 入队。拿不到动作时 `FAILED`，发给 `locomotor:PushAction` 后 `RUNNING`，之后依据该动作的成功／失败回调或动作失效更新节点结果。本用法未传超时。[节点执行](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L58)、[食物调用](../../../../raw/current/scripts/brains/houndbrain.lua#L234-L238) |

## 关键流程

### 常规树的优先级

`OnStart` 建树时先以 `clay` 区分两棵树，常规树把下表全部放在 `not jumping` 门内。由上向下，较前分支在选取时返回 `RUNNING` 或 `SUCCESS` 即取得当前优先权。[树根与子节点](../../../../raw/current/scripts/brains/houndbrain.lua#L150-L153)、[常规树](../../../../raw/current/scripts/brains/houndbrain.lua#L196-L250)、[选择器](../../../../raw/current/scripts/behaviourtree.lua#L582-L635)

| 顺序 | 条件与行为 |
|---|---|
| 恐慌、电栏避让 | 正受到火焰伤害、月火标志非零或作祟恐慌时触发普通恐慌。下一分支看 `panic_electric_field` 是否存在。[触发条件](../../../../raw/current/scripts/brains/braincommon.lua#L87-L106) |
| 无领袖时咬墙 | 在 `1.5 + 自身物理半径` 范围、面向夹角小于 30° 内找 `CanTarget` 的 `wall`，用 `TryAttack(墙)` 尝试。无候选或攻击尝试失败可让优先级下移。[门禁](../../../../raw/current/scripts/brains/houndbrain.lua#L199-L203)、[墙节点](../../../../raw/current/scripts/behaviours/attackwall.lua#L10-L40) |
| 啃尸 | 非月亮阵营常规树，且当前无战斗目标，或距最近受击已严格超过 `HOUND_FIND_CARCASS_DELAY`（默认 10 秒）。有目标但很久未受击也可能先啃尸。[门禁与节点](../../../../raw/current/scripts/brains/houndbrain.lua#L205-L227)、[受击时钟](../../../../raw/current/scripts/components/combat.lua#L575-L583)、[默认值](../../../../raw/current/scripts/tuning.lua#L1508) |
| 追击 | `pet_hound` 取 10 秒。有家的非宠物取 10 秒，目标距离达到 20 时也会放弃。无家的非宠物取 100 秒。节点使用 `combat` 持有的目标，这三支均未传新的目标查找回调。[三组配置](../../../../raw/current/scripts/brains/houndbrain.lua#L230-L232)、[启动与失败](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L63)、[放弃条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L117) |
| 返回家附近、找地面食物 | 无领袖且有家的 `Leash` 会在离家达到 40 单位时从 `READY` 进入 `RUNNING` 并先停下。若距离仍在 40 至 50 单位（含端点），下次访问就直接 `SUCCESS`。距离大于 50 时才会下达往家移动的指令。随后才轮到非月亮阵营的食物分支。[参数和目标](../../../../raw/current/scripts/brains/houndbrain.lua#L23-L24)、[位置回调](../../../../raw/current/scripts/brains/houndbrain.lua#L41-L64)、[顺序](../../../../raw/current/scripts/brains/houndbrain.lua#L234-L237)、[启动与返回](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)、[阈值比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60) |
| 跟随、朝向领袖 | `Follow` 用最小／目标／最大距离 2／4／6。距离合适时可落到 `FaceEntity`，其转向服从当前状态的 `canrotate`。[距离](../../../../raw/current/scripts/brains/houndbrain.lua#L19-L21)、[跟随](../../../../raw/current/scripts/brains/houndbrain.lua#L238-L239)、[距离判断](../../../../raw/current/scripts/behaviours/follow.lua#L82-L114)、[转向](../../../../raw/current/scripts/behaviours/faceentity.lua#L33-L54) |
| 夜间站定、游荡 | `StandStill` 启动时要求 `pet_hound`、非白天、无领袖、无目标且离家不足 10 单位。该调用只给启动判据，运行分支在节点被重置前持续命令停止。再往后是有家优先绕家游荡半径 8，否则以领袖或最近玩家位置为中心、半径 20。[判据与中心](../../../../raw/current/scripts/brains/houndbrain.lua#L66-L73)、[树尾](../../../../raw/current/scripts/brains/houndbrain.lua#L238-L245)、[站定节点](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L28) |

### 两条觅食路径如何执行

- **啃尸。** 搜索 30 单位内带 `creaturecorpse`、没有 `NOCLICK`／`fire` 且尚未进入变异状态的实体。选中后，子树会重新检查实体有效性、燃烧、尸体标签和当前变异状态。正在等待复生计时与正在播放变异状态是不同情况，`IsMutating()` 检查后者。[候选与重查](../../../../raw/current/scripts/brains/houndbrain.lua#L126-L146)、[时间与状态判定](../../../../raw/current/scripts/prefabs/corpses.lua#L379-L394)
- **接近与竞争。** `Leash` 以 `命中距离 + 尸体物理半径 − 0.5` 启动接近，到 `命中距离 + 尸体物理半径 − 1` 内完成。接近成功会被 `FailIfSuccessDecorator` 转成 `FAILED`，让子选择器尝试后续候选。尸体通过复查且攻击不在冷却时，`ActionNode` 向自身即时派发 `chomp` 并返回成功。接近与发起啃咬均让位时，独立的 `FaceEntity` 继续复查尸体，当前状态有 `canrotate` 才转向。该节点可在攻击冷却中运行。SG 按自己的门禁决定是否开始啃咬，并在接触帧复查缓存目标和距离。扣肉、扣空后腐朽与掉落见 [[reference/stategraphs/SGhound#吃地面食物啃尸与续咬]]。[啃尸子树](../../../../raw/current/scripts/brains/houndbrain.lua#L213-L227)、[装饰器与动作节点](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)、[成功转失败](../../../../raw/current/scripts/behaviourtree.lua#L411-L423)、[面向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)、[即时派发](../../../../raw/current/scripts/entityscript.lua#L1312-L1349)、[SG 接收](../../../../raw/current/scripts/stategraphs/SGhound.lua#L98-L106)、[命中帧](../../../../raw/current/scripts/stategraphs/SGhound.lua#L459-L473)
- **地面食物。** `EatFoodAction` 在 `busy` 时需有 `wantstoeat`，通过可食标签搜索、剔除 `INLIMBO`／`outofreach`，要求 `eater:CanEat` 且食物在可通行点。找到后返回 `BufferedAction(inst, target, ACTIONS.EAT)` 给 `DoAction`，再由 SG 的 EAT ActionHandler 选动画，执行时走 `PerformBufferedAction`。[候选与动作](../../../../raw/current/scripts/brains/houndbrain.lua#L16-L38)、[入队](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L42)、[状态选择](../../../../raw/current/scripts/stategraphs/SGhound.lua#L8-L13)、[执行帧](../../../../raw/current/scripts/stategraphs/SGhound.lua#L296-L308)

### 陶土猎犬的分支

`clay` 树先处理自身雕像复苏。活化后按无领袖咬墙、10 秒追击、领袖在 10 单位内且带 `statue` 的集合分支、按编队偏移归位、跟随／朝向领袖、无领袖分支、有家／玩家附近游荡依序竞争。集合分支并行循环等待 3 秒并推 `becomestatue`，同时靠近编队位置，允许转向时对齐领袖后站定。无领袖分支同样尝试在 3 秒后石化，并行在家或玩家附近游荡。SG 接收石化事件时仍要求活着且状态不忙。[阵形与条件](../../../../raw/current/scripts/brains/houndbrain.lua#L101-L122)、[陶土优先级](../../../../raw/current/scripts/brains/houndbrain.lua#L150-L194)、[石化状态门禁](../../../../raw/current/scripts/stategraphs/SGhound.lua#L116-L121)

雕像有领袖时，领袖仍是雕像就清除等待。领袖活化后首次安排少于 0.5 秒的随机等待，随后将领袖的战斗目标作为 `reanimate` 参数。无领袖时需要最近玩家的距离平方小于 25，安排 3 秒等待，条件消失会清除等待。两支都先在一次访问发现到期并写入 `true`，后续访问才派事件。[复苏调度](../../../../raw/current/scripts/brains/houndbrain.lua#L75-L99)

### 重评与停止

- 含 `.25` 的 `PriorityNode` 按秒控制重新从前往后选分支，两次重评间可继续访问当前 `RUNNING` 子节点。`WhileNode` 每次被访问重新检查条件，`IfNode` 内的条件通过后会跟着当前动作运行到成功、失败或父节点重置。因此啃尸先选定候选，再由内层回调复查，不在每次 `Leash` 更新时重选最近尸体。[选择器](../../../../raw/current/scripts/behaviourtree.lua#L533-L635)、[条件节点组合](../../../../raw/current/scripts/behaviourtree.lua#L661-L689)、[While 与 If](../../../../raw/current/scripts/behaviourtree.lua#L767-L788)、[啃尸节点](../../../../raw/current/scripts/brains/houndbrain.lua#L205-L227)
- `BT:Update` 访问并保存状态后调用 `Step`，非运行分支回到 `READY`。优先级换支使用 `Reset`，实际停止 Brain 时走 `Stop`，追击节点在这个阶段解除命中／落空监听。每秒访问次数由 Brain 调度与节点休眠共同决定，实体休眠也会影响更新。[BT 更新](../../../../raw/current/scripts/behaviourtree.lua#L17-L43)、[重置与停止](../../../../raw/current/scripts/behaviourtree.lua#L152-L190)、[Brain 调度](../../../../raw/current/scripts/brain.lua#L134-L155)、[Brain 停止](../../../../raw/current/scripts/brain.lua#L228-L259)、[追击清理](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L17-L28)

## 常见陷阱与限制

- `SetBrain` 保存 Brain 工厂，实体处于待定休眠、休眠或 `INLIMBO` 时可暂缓实例化。已创建实例也须在无停止原因时才执行 `_Start_Internal`，并在 `OnStart` 建树、登记到更新队列。[安装](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[启动](../../../../raw/current/scripts/brain.lua#L206-L226)
- `TryAttack` 返回真包括已经有 `attack` 标签和将新的 `doattack` 排入队列 两种情况。SG 消费新事件时仍可能因当前状态而拒绝入态，入态后到执行帧才做命中检查。[尝试](../../../../raw/current/scripts/components/combat.lua#L829-L843)、[排队](../../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[SG 入口](../../../../raw/current/scripts/stategraphs/SGhound.lua#L41-L47)、[命中判定](../../../../raw/current/scripts/components/combat.lua#L1147-L1154)

## 验证记录

- 2026-11-22，Steam build `26474873` 源码核对了宿主安装、普通与陶土树的分支、重评与停止、追击及两条进食动作入口。
- 未覆盖节点通用选参、寻路避障的地图差异，以及 `moonbeastbrain`／`wargbrain` 内部行为。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
