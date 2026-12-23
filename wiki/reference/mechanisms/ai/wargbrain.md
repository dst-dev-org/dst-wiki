---
title: "座狼行为树（wargbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查座狼和青年座狼为何请求嚎叫、先啃尸或继续追击，区分节点成功、状态接收、生成结果与各形态的行为门禁。"
aliases: ["wargbrain", "座狼行为树", "座狼嚎叫召唤", "座狼召唤间隔", "座狼啃尸与追击"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/wargbrain.lua", "brains/braincommon.lua", "brains/houndbrain.lua", "prefabs/warg.lua", "prefabs/warglet.lua", "prefabs/corpses.lua", "stategraphs/SGwarg.lua", "stategraphs/SGhound.lua", "stategraph.lua", "entityscript.lua", "simutil.lua", "brain.lua", "behaviourtree.lua", "behaviours/minperiod.lua", "behaviours/leash.lua", "behaviours/standstill.lua", "behaviours/faceentity.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua", "components/combat.lua", "components/hounded.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 座狼行为树（wargbrain）

## 快速判断

- [[reference/prefabs/warg|座狼家族]]和[[reference/prefabs/warglet|青年座狼]]在主模拟实际安装 `wargbrain`。成年工厂接 [[reference/stategraphs/SGwarg|座狼状态图]]，青年座狼接 [[reference/stategraphs/SGhound|猎犬状态图]]。共用这棵树的宿主仍按各自的状态图、召唤计数和战斗配置执行。[成年工厂](../../../../raw/current/scripts/prefabs/warg.lua#L1041-L1068)、[青年座狼工厂](../../../../raw/current/scripts/prefabs/warglet.lua#L275-L309)
- 排查为何嚎叫没有出怪，先分清 Brain 的 `dohowl` 请求、SG 的接收或延后、第 10 帧的实际生成。`MinPeriod` 默认 `15` 秒，从召唤动作节点上次 `SUCCESS` 起算。该节点执行回调后总是置为 `SUCCESS`，即使 SG 未进嚎叫也可能开始计时。[召唤节点](../../../../raw/current/scripts/brains/wargbrain.lua#L76-L86)、[节点结果](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)、[间隔实现](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L29)、[默认值](../../../../raw/current/scripts/tuning.lua#L3029)
- 普通宿主先处理恐慌和电栏避让，然后尝试召唤、啃尸，随后才是追击。`clay` 和 `lunar_aligned` 在 `OnStart` 时读取，姜饼形态的开场分支则动态读取 `intro_state` 状态标签。[建树与顺序](../../../../raw/current/scripts/brains/wargbrain.lua#L59-L125)

## 关键流程

### 宿主与形态门禁

`require("brains/wargbrain")` 取得 Brain 类，两个工厂在主模拟调用 `SetBrain` 安装。实体未被休眠、离场等启用门禁挡住，且没有停止原因时，`SetBrain` 启动实例，`Brain:_Start_Internal()` 调用 `OnStart` 建树，并将未暂停的实例交给更新器。[成年引用](../../../../raw/current/scripts/prefabs/warg.lua#L53)、[成年主模拟分界](../../../../raw/current/scripts/prefabs/warg.lua#L907-L923)、[青年引用](../../../../raw/current/scripts/prefabs/warglet.lua#L18)、[青年主模拟分界](../../../../raw/current/scripts/prefabs/warglet.lua#L264-L280)、[安装门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[启动](../../../../raw/current/scripts/brain.lua#L206-L226)

| 实际宿主 | 使用此树时的差异 |
|---|---|
| 普通 `warg` | `SGwarg`。启用恐慌、啃尸和召唤候选，计数读取跟随者及记下的跟随者尸体。[注册](../../../../raw/current/scripts/prefabs/warg.lua#L1081-L1087)、[接线](../../../../raw/current/scripts/prefabs/warg.lua#L1018-L1063)、[计数](../../../../raw/current/scripts/prefabs/warg.lua#L203-L229) |
| `warglet` | `SGhound`。同属普通决策路径，自有 `NumHoundsToSpawn` 按当前跟随者和有限名额计数。没有成年宿主的尸体计数项。[工厂](../../../../raw/current/scripts/prefabs/warglet.lua#L252-L309)、[计数](../../../../raw/current/scripts/prefabs/warglet.lua#L207-L233)、[配置](../../../../raw/current/scripts/prefabs/warglet.lua#L343-L347) |
| `gingerbreadwarg` | `SGwarg`。工厂把它置于带 `intro_state` 的开场状态，Brain 此时优先命令停下，SG 用动画结束时的战斗目标条件决定退出或续播。宿主的召唤计数固定返回 `0`，因此平常的 Brain 召唤分支让位。[注册](../../../../raw/current/scripts/prefabs/warg.lua#L1097-L1103)、[配置](../../../../raw/current/scripts/prefabs/warg.lua#L979-L988)、[零计数](../../../../raw/current/scripts/prefabs/warg.lua#L231-L233)、[初始状态及接线](../../../../raw/current/scripts/prefabs/warg.lua#L1045-L1063)、[开场消费](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L694-L727) |
| `claywarg` | `SGwarg`。工厂以 `clay` 标签、`statue` 状态和固定 `0` 的召唤计数接入。站成雕像时优先尝试复苏，常态追击之后才轮到静止并尝试回雕像。[注册](../../../../raw/current/scripts/prefabs/warg.lua#L1089-L1095)、[配置](../../../../raw/current/scripts/prefabs/warg.lua#L962-L978)、[零计数](../../../../raw/current/scripts/prefabs/warg.lua#L231-L233)、[雕像接线](../../../../raw/current/scripts/prefabs/warg.lua#L1045-L1068)、[建树](../../../../raw/current/scripts/brains/wargbrain.lua#L59-L74)、[回雕像分支](../../../../raw/current/scripts/brains/wargbrain.lua#L113-L125) |
| `mutatedwarg` | `SGwarg`。建树检测到 `lunar_aligned` 时跳过普通恐慌、电栏避让和啃尸。召唤分支仍按共同门禁评估，使用成年工厂的计数函数。[标签安装](../../../../raw/current/scripts/prefabs/warg.lua#L838-L849)、[注册](../../../../raw/current/scripts/prefabs/warg.lua#L1105-L1112)、[计数接线](../../../../raw/current/scripts/prefabs/warg.lua#L988-L1005)、[决策门禁](../../../../raw/current/scripts/brains/wargbrain.lua#L59-L110) |

### 决策顺序

根 `PriorityNode` 与啃尸分支的内层 `PriorityNode` 都配置 `0.25` 秒。重选时从上往下，第一个返回 `RUNNING` 或 `SUCCESS` 的分支取得优先权，后续分支被重置。未到重选时点时可以继续访问当前运行的节点。`WhileNode` 被访问时重查条件，`IfNode` 在后续节点持续运行时保留已通过的候选。[两级优先节点](../../../../raw/current/scripts/brains/wargbrain.lua#L59-L125)、[优先重选](../../../../raw/current/scripts/behaviourtree.lua#L533-L539)、[选择与延续](../../../../raw/current/scripts/behaviourtree.lua#L582-L635)、[条件重评](../../../../raw/current/scripts/behaviourtree.lua#L661-L689)、[两类条件节点](../../../../raw/current/scripts/behaviourtree.lua#L768-L789)

| 顺序 | 判定与让位 |
|---|---|
| 1. 开场停下 | 当前 SG 带 `intro_state` 时使用 `StandStill`，访问时让 locomotor 停下。状态标签消失后这条让位。[分支](../../../../raw/current/scripts/brains/wargbrain.lua#L62-L65)、[站定节点](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L29) |
| 2. 雕像尝试复苏 | `clay` 且 SG 带 `statue` 时寻找最近的可见存活玩家。距离平方须严格小于 `25`，否则重置计时。首次合格时记下当前时间加 `3` 秒，某次重评严格超过截止时把字段置为 `true`，下一次仍合格才把当次玩家随 `reanimate` 送给 SG。雕像当前态在消费时切到复苏态。[查玩家](../../../../raw/current/scripts/entityscript.lua#L1452-L1460)、[存活与可见条件](../../../../raw/current/scripts/simutil.lua#L64-L85)、[计时](../../../../raw/current/scripts/brains/wargbrain.lua#L24-L35)、[决策](../../../../raw/current/scripts/brains/wargbrain.lua#L67-L68)、[雕像接收](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L731-L766) |
| 3. 恐慌、电栏避让 | 非 `lunar_aligned` 宿主先判断火焰伤害、月火标志或作祟恐慌，再看 `panic_electric_field`。[树中门禁](../../../../raw/current/scripts/brains/wargbrain.lua#L70-L74)、[触发条件](../../../../raw/current/scripts/brains/braincommon.lua#L87-L106) |
| 4. 请求召唤 | `MinPeriod` 允许评估时，依次检查出生已严格超过 `5` 秒、宿主计数大于 `0`、已有战斗目标。任一条件失败可让位。动作还会检查 `howling` 和 `sg.mem.dohowl`，详见下节。[出生计时](../../../../raw/current/scripts/entityscript.lua#L435-L437)、[请求资格](../../../../raw/current/scripts/brains/wargbrain.lua#L18-L22)、[请求节点](../../../../raw/current/scripts/brains/wargbrain.lua#L76-L86)、[间隔实现](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L29) |
| 5. 找尸体、接近、啃咬 | 非 `lunar_aligned` 宿主在无战斗目标，或距上次被攻击**严格超过** `HOUND_FIND_CARCASS_DELAY`（默认 `10` 秒）时可选尸体。因此有目标时也可能在召唤分支让位后先啃尸，再评估追击。[门禁与分支](../../../../raw/current/scripts/brains/wargbrain.lua#L88-L110)、[受击时间读取](../../../../raw/current/scripts/components/combat.lua#L867-L869)、[默认值](../../../../raw/current/scripts/tuning.lua#L1508) |
| 6. 追击 | `ChaseAndAttack(self.inst)` 使用 `combat` 当前目标。启动时验证目标，追击中按位置移动并尝试 `TryAttack()`，目标丢失或已死亡可结束追击。此处未配置该节点的重新找敌回调、时间、距离或出手次数上限。[调用](../../../../raw/current/scripts/brains/wargbrain.lua#L113)、[启动与目标终止](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10)、[目标检查](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L63)、[试攻与可选限制](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L117) |
| 7. 陶土静止、常规游荡 | 前面让位后，`clay` 分支让宿主站定，循环等待 `3` 秒再推 `becomestatue`，SG 还会确认活着且不忙。其后是 `Wander(self.inst)`，此调用没有传家位置。[树尾](../../../../raw/current/scripts/brains/wargbrain.lua#L115-L125)、[等待节点](../../../../raw/current/scripts/behaviourtree.lua#L273-L299)、[SG 门禁](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L204-L209)、[游荡参数](../../../../raw/current/scripts/behaviours/wander.lua#L1-L34) |

### 召唤请求与执行

1. `MinPeriod(inst, WARG_SUMMONPERIOD, true, child)` 的 `true` 让节点初始化时没有上次成功的时间戳。通过候选检查后，动作在既没 `howling` 也没 `sg.mem.dohowl` 时直接调用 `sg:HandleEvent("dohowl")`。这是即时交给 SG 的入口。回调尝试用状态和待办标记判断接受情况，但 `ActionNode:Visit` 忽略回调返回值，执行完总把节点置为 `SUCCESS`。因此动作一旦被执行，`MinPeriod` 就记时间，即使动作因待办已存在而没有派发，或派发后未得到接收，也会占用该间隔。候选条件失败则不会走到此动作。[请求回调](../../../../raw/current/scripts/brains/wargbrain.lua#L76-L86)、[即时派发](../../../../raw/current/scripts/stategraph.lua#L463-L470)、[动作结果](../../../../raw/current/scripts/behaviourtree.lua#L259-L267)、[计时消费者](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L29)
2. `SGwarg` 对活体无 `busy` 时即进 `howl`，忙时置待办。`SGhound` 对活体允许无 `busy`、带 `caninterrupt` 或带 `hit` 且无 `electrocute` 时即进 `howl`，其他忙碌情况也记录待办。`TryHowl` 给青年座狼传入召唤参数。后续由各图可接管的状态消费待办，进入嚎叫时清标记。[成年事件与状态](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L166-L174)、[成年 idle 消费](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L268-L277)、[成年入态](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L593-L603)、[青年事件](../../../../raw/current/scripts/stategraphs/SGhound.lua#L49-L58)、[青年参数](../../../../raw/current/scripts/stategraphs/SGhound.lua#L15-L19)、[青年 idle 消费](../../../../raw/current/scripts/stategraphs/SGhound.lua#L202-L208)、[青年入态](../../../../raw/current/scripts/stategraphs/SGhound.lua#L636-L649)
3. 两张图都从进入 `howl` 起计，到第 `10` 帧才走召唤支路。成年图以 `count == nil` 调 `inst:SpawnHounds()`，对其实际返回的召唤物写入 `combat.lastwasattackedtime`，推迟初次啃尸时机。青年图查 `spawnhounds` 并调用本图内的 `SpawnHound`，该入口保留召唤物原有的啃尸计时。两支都依赖 `TheWorld.components.hounded`，执行端按当时的宿主计数尝试生成，`HasTarget()` 只在上述请求资格中检查。有 `follower` 的生成物才设领袖。落点失败可能没有生成物。[成年执行帧](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L593-L619)、[成年创建](../../../../raw/current/scripts/prefabs/warg.lua#L717-L744)、[青年执行帧](../../../../raw/current/scripts/stategraphs/SGhound.lua#L636-L660)、[青年创建](../../../../raw/current/scripts/stategraphs/SGhound.lua#L127-L143)、[找点门禁](../../../../raw/current/scripts/components/hounded.lua#L427-L458)

| 情形 | 两张状态图如何处理 |
|---|---|
| AI 已进入召唤 `howl`，第 `10` 帧前处理 `heardwhistle` | 状态内处理优先。`SGwarg` 的非 `lunar_aligned` 宿主把 `count` 设为 `2`，使这次嚎叫改走计数分支，第 `10` 帧不调用 `SpawnHounds()`。月亮变异宿主的状态内处理跳过这次改值。`SGhound` 也写入 `count = 2`，同时保留 `spawnhounds`，所以青年座狼到第 `10` 帧仍尝试召唤，正常播完按 `spawnhounds` 分支回 `idle`。[事件处理顺序](../../../../raw/current/scripts/stategraph.lua#L463-L470)、[成年召唤帧](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L607-L620)、[成年状态内处理](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L638-L651)、[青年标记与召唤帧](../../../../raw/current/scripts/stategraphs/SGhound.lua#L640-L660)、[青年状态内处理](../../../../raw/current/scripts/stategraphs/SGhound.lua#L665-L681) |
| 活体在 `chomp_loop` 收到 `dohowl` | 两图的 `chomp_loop` 都带 `busy` 和 `caninterrupt`。`SGhound` 因 `caninterrupt` 立即进召唤 `howl`。`SGwarg` 因 `busy` 写入待办，已经咀嚼至少两轮时可在该轮超时转入 `chomp_pst`，后者第 `8` 帧消费尚在的待办。成年图如果先进入 `stagger_pre` 或走睡眠回调，会清掉待办。[青年标签](../../../../raw/current/scripts/stategraphs/SGhound.lua#L494-L498)、[青年事件](../../../../raw/current/scripts/stategraphs/SGhound.lua#L49-L58)、[成年事件](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L166-L174)、[成年咀嚼至收尾](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L540-L580)、[踉跄清理](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L1129-L1136)、[睡眠清理](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L1335-L1340) |

### 啃尸候选与命中

`SelectCarcass` 在 `30` 单位内搜索带 `creaturecorpse`、无 `NOCLICK`／`fire` 的对象并缓存。`WhileNode` 可因战斗条件变化中断这一支，已开始的 `IfNode` 子树仍使用已选对象。靠近与咬击前再通过 `CheckCarcass` 验证目标有效、仍带尸体标签且未燃烧。`Leash` 用命中距离加尸体物理半径后分别减 `0.5`、`1` 作启动与返回阈值。接近分支仍在 `RUNNING` 时继续运行，达到返回阈值后，装饰器把它的 `SUCCESS` 转为 `FAILED` 以让后续候选被访问。攻击冷却结束才带尸体目标即时发 `chomp`，另有朝向该尸体的后备分支。[缓存与复查](../../../../raw/current/scripts/brains/wargbrain.lua#L39-L55)、[流程](../../../../raw/current/scripts/brains/wargbrain.lua#L88-L110)、[接近判断](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)、[距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60)、[装饰器](../../../../raw/current/scripts/behaviourtree.lua#L410-L423)、[后备转向](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)、[即时事件](../../../../raw/current/scripts/entityscript.lua#L1330-L1349)

两张图均按生命、`chewing` 和 `busy` 标签接收 `chomp`，入态后在各自执行帧按缓存目标的有效性与命中距离发送 `chomped`。成年图发送肉量 `2`，青年座狼在猎犬图使用工厂提供的 `chomp_power = 1.5`。扣肉与耗尽后的腐朽由尸体消费端处理。见 [[reference/stategraphs/SGwarg|座狼状态图]]、[[reference/stategraphs/SGhound#吃地面食物啃尸与续咬|猎犬图的啃尸路径]]。[成年接收与时序](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L194-L202)、[成年执行](../../../../raw/current/scripts/stategraphs/SGwarg.lua#L504-L523)、[青年接收](../../../../raw/current/scripts/stategraphs/SGhound.lua#L98-L106)、[青年执行](../../../../raw/current/scripts/stategraphs/SGhound.lua#L451-L473)、[青年的配置](../../../../raw/current/scripts/prefabs/warglet.lua#L272-L275)、[尸体消费](../../../../raw/current/scripts/prefabs/corpses.lua#L158-L216)

## 常见陷阱与限制

- 青年座狼与普通猎犬共享 `SGhound`。普通猎犬由 [[reference/mechanisms/ai/houndbrain|猎犬行为树]]选择咬墙、地面食物、跟随和归家等分支。青年座狼在 `wargbrain` 走上文的召唤、啃尸、追击与游荡序列，领袖关系和索敌限制另看 [[reference/prefabs/warglet#战斗目标领袖归属和移动各有入口|宿主配置]]。[普通猎犬树](../../../../raw/current/scripts/brains/houndbrain.lua#L196-L250)、[座狼树](../../../../raw/current/scripts/brains/wargbrain.lua#L59-L127)
- `0.25` 秒是优先级重选设置，`15` 秒是同一 `MinPeriod` 实例记录的最小间隔。调度器只更新有效且未休眠的实体，也可据节点睡眠时间延迟更新。整树停止会调用子节点 `OnStop`，追击节点会解除命中和落空监听。同一节点的普通 `Reset` 仅重置运行状态，不清除 `MinPeriod` 的上次成功记录。[调度](../../../../raw/current/scripts/brain.lua#L134-L151)、[整树停止](../../../../raw/current/scripts/brain.lua#L246-L259)、[重置／停止](../../../../raw/current/scripts/behaviourtree.lua#L171-L191)、[最小间隔](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L29)、[监听清理](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L28)

## 验证记录

- 2026-11-22，Steam build `26474873` 源码核对，覆盖五个宿主的装配与门禁、优先级和节点结果、召唤请求到两个状态图的消费、啃尸发起和执行边界。
- 未展开各形态所有状态、路线可达性和世界配置对召唤物的完整影响。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
