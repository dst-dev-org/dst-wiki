---
title: "梦魇疯猪与拾荒疯猪行为树（daywalkerbrain、daywalker2brain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "对照两种疯猪如何提议攻击、调整冷却与移动。梦魇疯猪在迂回、盯梢和追击间选择，拾荒疯猪按警告、翻堆、冲撞与持械追击分流。"
aliases: ["daywalkerbrain", "daywalker2brain", "梦魇疯猪 AI", "拾荒疯猪 AI", "梦魇疯猪追击", "拾荒疯猪翻堆条件", "拾荒疯猪冲撞条件"]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:27519578"
sources: ["brains/daywalkerbrain.lua", "brains/daywalker2brain.lua", "prefabs/daywalker.lua", "prefabs/daywalker2.lua", "stategraphs/SGdaywalker.lua", "stategraphs/SGdaywalker2.lua", "brain.lua", "entityscript.lua", "behaviourtree.lua", "behaviours/runaway.lua", "behaviours/leash.lua", "behaviours/leashandavoid.lua", "behaviours/chaseandattack.lua", "behaviours/chaseandattackandavoid.lua", "components/combat.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 梦魇疯猪与拾荒疯猪行为树（daywalkerbrain、daywalker2brain）

## 快速判断

- [[reference/prefabs/daywalker|两种疯猪]] 的主模拟工厂分别 `require` 并安装 `daywalkerbrain`、`daywalker2brain`。梦魇囚禁、受骚扰或败北时清 Brain，恢复敌对时重装；拾荒埋伏和败北时清 Brain，释放后重装。[梦魇加载](../../../../raw/current/scripts/prefabs/daywalker.lua#L27)、[梦魇安装](../../../../raw/current/scripts/prefabs/daywalker.lua#L1298-L1300)、[梦魇阶段](../../../../raw/current/scripts/prefabs/daywalker.lua#L880-L979)、[拾荒加载](../../../../raw/current/scripts/prefabs/daywalker2.lua#L44)、[拾荒安装](../../../../raw/current/scripts/prefabs/daywalker2.lua#L1279-L1281)、[拾荒阶段](../../../../raw/current/scripts/prefabs/daywalker2.lua#L794-L894)
- `SetBrain` 保存工厂并停止旧实例，符合宿主唤醒等条件才创建并启动实例，启动调用 `OnStart` 构树。两树的主要 `PriorityNode` 重评周期为 0.5 秒；每次重评从上到下尝试节点，成功或运行中者占优先，失败继续向下。实际攻击由宿主状态图接请求执行。[安装语义](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[启动](../../../../raw/current/scripts/brain.lua#L205-L235)、[节点秩序](../../../../raw/current/scripts/behaviourtree.lua#L582-L626)、[梦魇根](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L102-L164)、[拾荒根](../../../../raw/current/scripts/brains/daywalker2brain.lua#L186-L271)

## 关键流程

### 梦魇疯猪的迂回与追击

根节点在状态图带 `jumping` 或 `tired` 时闭合。其余时候按下列顺序求值。[根门禁](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L102-L111)

| 顺序 | 候选与继续条件 |
|---|---|
| 迂回 `Kiting` | 已有目标、攻击冷却中且未盯梢。优先 `RunAway`，以 8 距离找合格威胁，逃离到 13 距离停止。若走到后备动作，追踪解锁且无 `stalk_cd` 时设当前目标为盯梢对象。实际进入盯梢则开启新攻击冷却，否则重置冷却。[威胁过滤与距离](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L7-L26)、[门禁](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L45-L52)、[节点](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L111-L124)、[逃离行为](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L182) |
| 盯梢 `Stalking` | 已盯梢且攻击冷却中或无战斗目标。横向移动与等待并行，先等 2 秒或等到盯梢对象不在 8 距离内，再等其进入基础攻击范围才重置攻击冷却。移动落点由相对距离、朝向和随机侧向计算。[门禁和方向](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L36-L43)、[落点与距离](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L59-L92)、[节点](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L125-L136) |
| 追击 `Chase` | 有目标且冷却结束。仍盯梢时，以步行追击并并行运行 4 秒清除盯梢的分支，其余使用普通追攻节点。追击节点复查目标有效性，推进移动并发起 `TryAttack`。[门禁](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L54-L57)、[节点](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L137-L148)、[追击参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L18)、[节点执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L112) |
| 面向、返牢与脱战 | 优先面向仍是当前战斗目标的实体。继续落到末分支时，10 秒后请求 `SetEngaged(false)`，这个计时与返牢／游荡并行。牢房点存在且能触发 `Leash` 时从 16 距离的边界回到 2 距离内。[目标和牢点](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L32-L34)、[面向](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L94-L99)、[节点](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L149-L161)、[拉回执行](../../../../raw/current/scripts/behaviours/leash.lua#L10-L27)、[距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L59) |

候选判断还会设置宿主的 `hit_recovery`，迂回、盯梢与普通追击可使用不同受击恢复参数。最终攻击分流见 [[reference/stategraphs/SGdaywalker#扑击疲惫与落击|梦魇战斗图]]。[候选副作用](../../../../raw/current/scripts/brains/daywalkerbrain.lua#L36-L57)、[图选择](../../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L6-L32)

### 拾荒疯猪的候选与重评

根节点在 `jumping` 时闭合。其余时候先警告，再判翻找、盯梢、追击、游荡。[门禁与优先级](../../../../raw/current/scripts/brains/daywalker2brain.lua#L186-L268)

1. **警告。** 未敌对时优先面向仍有效的盗取者。从当前状态记忆或宿主取盗取者；判定持续时重新比较对象、敌对状态与盗取档次，匹配才保持这个面向分支。[对象](../../../../raw/current/scripts/brains/daywalker2brain.lua#L181-L184)、[保持条件](../../../../raw/current/scripts/brains/daywalker2brain.lua#L193-L211)
2. **翻找。** 需要有当前战斗目标。装备候选来自宿主的 `GetNextItem`，可连翻时若已装备至少两件，Brain 会丢掉装备候选并继续检查能否扔垃圾球。球候选在常规判断中避开距堆太近的目标，距离阈值按目标距宿主是否在 12 内选 20 或 16。失去目标会清空缓存。当前有新候选就通过翻找判断，并仅在新候选为球且不忙碌时保留缓存。当前没有新候选才检查旧的捡球意图，忙碌或已有武器且攻击冷却结束、目标进 6 距离时取消。节点先移动到堆，在卡住或扎根时可尝试攻击；进入发事件的动作后再次取候选，这次跳过球的距离筛选，记录堆与候选送给图。[候选](../../../../raw/current/scripts/brains/daywalker2brain.lua#L41-L69)、[缓存条件](../../../../raw/current/scripts/brains/daywalker2brain.lua#L112-L141)、[卡住试攻](../../../../raw/current/scripts/brains/daywalker2brain.lua#L175-L179)、[移动与请求](../../../../raw/current/scripts/brains/daywalker2brain.lua#L213-L225)
3. **盯梢。** 有目标时，持横扫武器或炮要等冷却中，只有冲撞武器时可以进入。若只有冲撞武器且已冷却，先按 `TestTackle` 尝试发高优先冲撞；随后用 `LeashAndAvoid` 绕堆追近。抵位后可把不到 0.5 秒的攻击冷却归零并重新判断，若仍走盯梢则按实际盯梢标志原地站立或面向目标。[盯梢门禁](../../../../raw/current/scripts/brains/daywalker2brain.lua#L143-L158)、[距离和跑动](../../../../raw/current/scripts/brains/daywalker2brain.lua#L71-L109)、[节点顺序](../../../../raw/current/scripts/brains/daywalker2brain.lua#L227-L251)、[遮挡与移动](../../../../raw/current/scripts/behaviours/leashandavoid.lua#L12-L56)
4. **追击与游荡。** 横扫或炮可用且冷却结束时用 `ChaseAndAttackAndAvoid` 追攻，并行尝试低优先冲撞。节点起始读取堆，移动时重查其有效性；堆在目标前方且夹角小于 45 度时侧绕。没有状态中的盗取者时，末分支允许在堆附近游荡。[追击与冲撞门禁](../../../../raw/current/scripts/brains/daywalker2brain.lua#L160-L173)、[节点](../../../../raw/current/scripts/brains/daywalker2brain.lua#L253-L268)、[追击节点](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L37-L128)

`TestTackle` 用宿主及目标即时位置检查距离，目标够近可通过；需要绕堆时还判断目标、宿主与垃圾堆的方位。直接发出的 `tackle` 请求送达 [[reference/stategraphs/SGdaywalker2#翻堆取武器与攻击执行|拾荒战斗图]] 后，只按当前图是否忙碌、是否败北、传入目标是否有效来决定入态。走 `doattack` 选招时，图会读取当前战斗目标并在冲撞分支执行 `TestTackle`。[几何检验](../../../../raw/current/scripts/prefabs/daywalker2.lua#L398-L461)、[直接冲撞事件](../../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L127-L131)、[普通出招选择](../../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L10-L34)

## 常见陷阱与限制

- `WhileNode` 每次更新都会检查条件，`IfNode` 则在条件通过后让后继节点继续到其成功或失败。追攻节点的 `TryAttack` 通过 combat 向宿主发送 `doattack` 请求，命中受图选招及结算帧限制。[节点语义](../../../../raw/current/scripts/behaviourtree.lua#L767-L788)、[梦魇追攻](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L112)、[拾荒追攻](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L98-L125)、[请求发出](../../../../raw/current/scripts/components/combat.lua#L829-L843)

## 验证记录

- 源码核验（2026-11-22，Steam buildid 26474873）：两个宿主的 Brain 安装、阶段撤换、优先级、候选和主要动作请求消费。
- 未覆盖任意地形下的绕堆路径与完整战斗复现。
- 未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：第 6 参确实显式传 true（布尔），FunctionOrValue(true) 原样返回，与旧 not true 同义。RunAway 只把形参 fn 改名 shouldrunfn；其他引用行同行同文。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
