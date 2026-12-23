---
title: "熊獾与装甲熊獾行为树（beargerbrain）"
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: "查两种熊獾的冲锋与岸边追击门禁，以及普通熊獾的食物优先级、抢食仇恨和游荡。"
aliases: ["beargerbrain", "熊獾行为树", "熊獾冲锋", "熊獾岸边追击", "熊獾觅食", "熊獾打劫箱子", "熊獾抢食仇恨", "装甲熊獾 AI"]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:27519578"
sources: ["brains/beargerbrain.lua", "prefabs/bearger.lua", "stategraphs/SGbearger.lua", "brain.lua", "behaviourtree.lua", "entityscript.lua", "brains/braincommon.lua", "behaviours/chaseandram.lua", "behaviours/chaseandattack.lua", "behaviours/doaction.lua", "components/combat.lua", "components/eater.lua", "components/thief.lua", "actions.lua", "ocean_util.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 熊獾与装甲熊獾行为树（beargerbrain）

## 快速判断

- 主模拟的 `bearger` 与 `mutatedbearger` 均由 `commonfn` 安装 `beargerbrain`。建树时读取已设好的 `lunar_aligned` 标签来分流恐慌分支，觅食节点在执行候选函数时看宿主组件。Brain 已安装后是否启动还取决于实体休眠、离场等条件。[装甲标签](../../../../raw/current/scripts/prefabs/bearger.lua#L759-L766) [安装](../../../../raw/current/scripts/prefabs/bearger.lua#L544-L550) [启动门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) [启动回调](../../../../raw/current/scripts/brain.lua#L206-L218) [分流](../../../../raw/current/scripts/brains/beargerbrain.lua#L251-L285)
- 查冲锋或隔水追击，先看[战斗与移动优先级](#战斗与移动优先级)。Brain 驱动移动和发起攻击，具体选招与生效帧归 [[reference/stategraphs/SGbearger#入口与选招|SGbearger]]。[准备与尝试](../../../../raw/current/scripts/behaviours/chaseandram.lua#L87-L130) [状态图执行](../../../../raw/current/scripts/stategraphs/SGbearger.lua#L389-L403)
- 查食物、箱子、背包或蜂巢，参见[普通熊獾觅食](#普通熊獾觅食)。普通宿主安装 `inventory`、`eater` 和 `thief`，装甲宿主的专属分支安装位面组件并启用连击与后跳。[普通工厂](../../../../raw/current/scripts/prefabs/bearger.lua#L564-L587) [装甲工厂](../../../../raw/current/scripts/prefabs/bearger.lua#L809-L839)

## 关键流程

### 战斗与移动优先级

两层 `PriorityNode` 的重评参数为 0.25 秒。重评时按顺序采用先到的 `RUNNING` 或 `SUCCESS`，重评间仍可推进当前运行节点。外层 `WhileNode` 要求 SG 没有 `jumping` 或 `staggered`，条件检查失败时不推进下方决策。[树结构](../../../../raw/current/scripts/brains/beargerbrain.lua#L251-L305) [重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L630) [条件装配](../../../../raw/current/scripts/behaviourtree.lua#L768-L788) [失败短路](../../../../raw/current/scripts/behaviourtree.lua#L661-L675)

| 顺序 | 决策、继续条件与执行边界 |
|---|---|
| 恐慌 | 普通形态先试 `BrainCommon.PanicTrigger`。该 helper 检查正在承受火伤、月火标志或 `hauntable.panic`。装甲在建树时被判为月亮阵营，跳过普通恐慌节点。[宿主分支](../../../../raw/current/scripts/brains/beargerbrain.lua#L251-L262) [公共恐慌](../../../../raw/current/scripts/brains/braincommon.lua#L87-L95) |
| `ChaseAndRam` | 若 `canrunningbutt` 为假值且已有 `GroundPound` 冷却，冲锋条件失败。其余时候要求已有战斗目标、目标无 `beehive` 标签，且已处于 `running` 或满足起冲距离。新起冲排除 `IsNear(target, 10)`，陆地目标可进入，海面或船上目标还须通过按普通攻击距离减 0.25 的岸边可达估算。[外层门禁](../../../../raw/current/scripts/brains/beargerbrain.lua#L264-L275) [距离](../../../../raw/current/scripts/brains/beargerbrain.lua#L228-L240) [攻击距离](../../../../raw/current/scripts/tuning.lua#L2661-L2664) [岸距测试](../../../../raw/current/scripts/ocean_util.lua#L257-L262) |
| 冲锋执行 | 节点起步缓存方向，SG 可转向时重新对齐。方向偏离超限且目标距至少 20 或宿主在平台时，节点标记失败、停下并调用 `ForceAttack`。从起点移动至少 60 或当前计时超过 8 秒也会停下并失败，平台差异检查为假时再调用 `ForceAttack`。无有效目标时失败，目标已死则成功。非攻击前摇且平台差异检查为假时尝试 `TryAttack`。节点收到 `onattackother` 或 `onmissother` 时清空 `startruntime`，后续未进入 `TryAttack` 成功分支且计时为空时重新起算并调用 `BattleCry`。其中 `onattackother` 在伤害交给目标之前发出，战斗结算的 `onhitother` 是另一事件。[参数](../../../../raw/current/scripts/brains/beargerbrain.lua#L11-L15) [事件与清计时](../../../../raw/current/scripts/behaviours/chaseandram.lua#L15-L31) [平台检查及目标失效](../../../../raw/current/scripts/behaviours/chaseandram.lua#L33-L79) [冲锋、起算与退出](../../../../raw/current/scripts/behaviours/chaseandram.lua#L87-L149) [Combat 入口](../../../../raw/current/scripts/components/combat.lua#L829-L851) [出手事件](../../../../raw/current/scripts/components/combat.lua#L1166) [交伤](../../../../raw/current/scripts/components/combat.lua#L1212-L1218) [命中通知](../../../../raw/current/scripts/components/combat.lua#L715-L725) |
| `ChaseAndAttack` | 冲锋让位后，按当前战斗目标试常规追击，配置 9.5 秒、放弃距离 60。远处且目标不在有效地上时，该节点改用候选岸边距离计算移动点。如果震地可用、目标不是蜂巢、按 4.75 单位估计能从岸上够到，则采用 4.75，否则采用射程、保留目标缓冲、平台半径与余量之和。仍要等待实际攻击门禁与 SG 生效帧。[Brain 参数与岸距](../../../../raw/current/scripts/brains/beargerbrain.lua#L219-L226) [调用](../../../../raw/current/scripts/brains/beargerbrain.lua#L275-L277) [执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L117) [计时配置](../../../../raw/current/scripts/tuning.lua#L2674-L2675) |
| 觅食、打蜂巢、游荡及站立 | 无可继续的高优先行为时，普通熊獾先尝试基地内觅食，再尝试同样的两种觅食动作，随后找可攻击的 `beehive`。最终尝试 `Wander`，夏季以 `spawnpoint` 为中心，夏／秋距离参数分别是 30／400，其他季节传 0，最后备用 `StandStill`。出生点由 Brain 初始化记录，普通形态的 `onwakeup` 再记一次。[次序](../../../../raw/current/scripts/brains/beargerbrain.lua#L279-L305) [游荡参数](../../../../raw/current/scripts/brains/beargerbrain.lua#L198-L207) [常量](../../../../raw/current/scripts/tuning.lua#L2669-L2672) [初始记点](../../../../raw/current/scripts/brains/beargerbrain.lua#L308-L310) [睡醒重记](../../../../raw/current/scripts/prefabs/bearger.lua#L391-L393) |

普通形态和装甲形态的 `combat` 都以 3 秒配置重选。普通形态睡眠时不选，醒着先在 7.5 单位内找正在以它为目标的可攻击实体。若 `last_eat_time` 存在且已过 30 秒，再找 37.5 单位内库存有 `honeyed` 物品的可攻击实体，此处只查标签。装甲形态查 14 单位的可攻击实体。候选进入 `TryRetarget`，普通建议只会在无当前目标时采用，当前为建筑而新目标非建筑时有专门替换分支。实际受击事件还会设置攻击者为目标。[两种候选](../../../../raw/current/scripts/prefabs/bearger.lua#L101-L158) [普通周期](../../../../raw/current/scripts/prefabs/bearger.lua#L575-L579) [装甲周期](../../../../raw/current/scripts/prefabs/bearger.lua#L818-L822) [尝试与采用](../../../../raw/current/scripts/components/combat.lua#L232-L283) [受击设置](../../../../raw/current/scripts/prefabs/bearger.lua#L193-L195)

### 普通熊獾觅食

1. `At Base` 先检查 `eater`。首次在 30 单位内见到至少两个 `structure` 实体时把 `seenbase` 设真并供存档保存，之后可继续走该节点。它与后面的普通觅食都尝试 `EatFoodAction` 再试 `StealFoodAction`。[基地判定](../../../../raw/current/scripts/brains/beargerbrain.lua#L185-L196) [优先级](../../../../raw/current/scripts/brains/beargerbrain.lua#L279-L287) [存读字段](../../../../raw/current/scripts/prefabs/bearger.lua#L160-L168)
2. `EatFoodAction` 要同时有库存和 `eater`。忙碌且没有 `wantstoeat` 时退出，允许过门时先找库存里 `CanEat` 的目标排 `EAT`。没有可吃的库存物品且状态不忙，才扫 15 单位的有效地面食物，优先 `honeyed`，其余取遍历中先找到的可食物品排 `PICKUP`。`CanEat` 要有 `edible`，仅有 `honeyed` 标签仍须过这一关。[收集候选](../../../../raw/current/scripts/brains/beargerbrain.lua#L32-L65) [可食门禁](../../../../raw/current/scripts/components/eater.lua#L288-L302)
3. `StealFoodAction` 要求状态不忙、库存存在且未满。按顺序选择煮好的锅、可采收蜂箱、含蜂蜜类可食物件的冰箱／箱子／背包、可收的晾晒架或作物、蘑菇农场、含其他可食物件的冰箱／箱子／背包，最后才尝试清单中的可采植物。冰箱与箱子还查 `workable` 并排 `HAMMER`，背包返回的是内部食物实体，作为 `STEAL` 的目标。与前者不同，野生 `beehive` 在最后的攻击节点用 `ACTIONS.ATTACK`、动作超时参数 7 秒。[筛选](../../../../raw/current/scripts/brains/beargerbrain.lua#L67-L143) [返回顺序](../../../../raw/current/scripts/brains/beargerbrain.lua#L146-L182) [蜂巢节点参数](../../../../raw/current/scripts/brains/beargerbrain.lua#L285-L287)
4. `DoAction` 在 `READY` 时取动作并交 `locomotor`，后续靠动作回调、失效或超时决定完成状态。`STEAL` 在真正提交时重新检查目标距离小于 4，再把当时的所有者和物件交给 `thief`。容器过防偷检查后由 `DropItem` 放下物件，落地后才可能成为另一次拾取目标。具体提交帧见 [[reference/stategraphs/SGbearger#入口与选招|状态图动作入口]]。[节点状态](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55) [提交门禁](../../../../raw/current/scripts/actions.lua#L812-L829) [容器偷取](../../../../raw/current/scripts/components/thief.lua#L38-L55)

普通宿主监听玩家 `performaction`。同一动作目标且熊獾未睡眠时会计入抢食，达到门槛 3 时调用 `SuggestTarget(player)`，受当前目标门禁限制。取得战斗目标后改为监听对方 `dropitem`，掉下能吃的物品可清掉仇恨，丢失或杀死目标时清理监听。[抢目标](../../../../raw/current/scripts/prefabs/bearger.lua#L345-L376) [门槛](../../../../raw/current/scripts/tuning.lua#L2667-L2668) [建议目标](../../../../raw/current/scripts/components/combat.lua#L232-L238) [更新监听](../../../../raw/current/scripts/prefabs/bearger.lua#L309-L323) [击杀清理](../../../../raw/current/scripts/prefabs/bearger.lua#L395-L399) [放食物与接线](../../../../raw/current/scripts/prefabs/bearger.lua#L589-L617)

## 常见陷阱与限制

- 冲锋的最远位移以 `ChaseAndRam` 启动地点为起点，命中取决于随后 `combat` 和 SG。装甲形态的后跳恢复禁用跑动后跳时，仍可在震地冷却未计时的情况下入冲锋节点。[Brain 门禁](../../../../raw/current/scripts/brains/beargerbrain.lua#L264-L275) [恢复标记](../../../../raw/current/scripts/prefabs/bearger.lua#L707-L724) [跑动选招](../../../../raw/current/scripts/stategraphs/SGbearger.lua#L66-L87)
- 查掉毛来源时使用活体的 `shedder` 和宿主震地回调。`beargeroffscreen` 的 `require` 在此构建被注释，树内离屏判断也停在注释中。[注释入口](../../../../raw/current/scripts/brains/beargerbrain.lua#L1-L9) [离屏条件](../../../../raw/current/scripts/brains/beargerbrain.lua#L242-L245) [掉毛接线](../../../../raw/current/scripts/prefabs/bearger.lua#L487-L490) [震地补毛](../../../../raw/current/scripts/prefabs/bearger.lua#L261-L265)

## 验证记录

- 源码审阅于 2026-11-22，Steam buildid 26474873。核对建树及宿主差异、优先级与节点状态、冲锋与岸边距离、战斗候选、觅食排序与动作接线。
- 未覆盖具体渡水地形的可达结果、路径动态避障及玩家同帧竞争动作的实际表现。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
