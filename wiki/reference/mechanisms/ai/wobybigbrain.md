---
title: 大小沃比行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查沃比何时跟随、坐下、避战和归队，以及觅食、拾物、弹药回收和大形态协作的决策门禁。
aliases: [wobybigbrain, wobysmallbrain, 沃比行为树, 沃比跟随, 沃比拾物, 沃比觅食, 沃比找回弹药]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wobybig.lua, prefabs/wobysmall.lua, prefabs/woby_commands_classified.lua, brains/wobybigbrain.lua, brains/wobysmallbrain.lua, brains/wobycommon.lua, behaviours/follow.lua, behaviourtree.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 大小沃比行为树

## 快速判断

- 小沃比使用 `wobysmallbrain`，大沃比使用 `wobybigbrain`，两者接入 `brains/wobycommon`。跟随目标来自 `follower:GetLeader()`，技能检查与指令使用绑定的沃尔特和指令 classified。[小形态挂载](../../../../raw/current/scripts/prefabs/wobysmall.lua#L794-L797)、[大形态挂载](../../../../raw/current/scripts/prefabs/wobybig.lua#L1021-L1031)、[小图领袖](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L7-L37)、[大图领袖](../../../../raw/current/scripts/brains/wobybigbrain.lua#L5-L19)、[共享技能检查](../../../../raw/current/scripts/brains/wobycommon.lua#L77-L89)
- 两个根都在跳跃或当前状态为 `transform` 时挡住常态分支。坐下、避战和主人交互的优先级在普通跟随和大多数帮助动作之前。候选已出但动作没有结算时，查 [[reference/stategraphs/SGwobybig|大小沃比状态图]]。[小形态根](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L177-L242)、[大形态根](../../../../raw/current/scripts/brains/wobybigbrain.lua#L226-L294)

## 关键流程

### 两种形态的优先级

| 形态 | 从高到低 |
|---|---|
| 小沃比 | 有领袖时先查配送、坐下、观赛，再查避战、沃尔特交互和轮盘。之后是召回、觅食、弹药回收、拾物、玩伴、跟随、面向主人和亲昵；无领袖时留在原地。[小形态树](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L177-L242) |
| 大沃比 | 先查配送、坐下和避战。轮盘关闭时，避战组先判惊慌，再尝试逃离，最后在战斗附近尝试拾弹或面向领袖。之后查小游戏观赛、领袖是否尝试上马、沃尔特其他交互和轮盘。召回之后依次查协作砍树或开矿、觅食、弹药回收、拾物、跟随、面向其他交互者和徘徊。[大形态树](../../../../raw/current/scripts/brains/wobybigbrain.lua#L226-L294) |

- 轮盘开着时会跳过常规逃离分支，若有适用的避战目标，改为面向领袖。常态 `Follow` 的最大距离与接近目标距离，小形态分别为 4.5 和 4，大形态分别为 12 和 7。大形态节点允许跑步跟。通用节点在超出最大距离或判断为不同平台时发起接近。进入接近后，同平台且严格小于目标距离时判成功。不同平台的比较要求 locomotor 允许跳平台。[小参数](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L10-L18)、[小分支](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L183-L220)、[大参数](../../../../raw/current/scripts/brains/wobybigbrain.lua#L8-L12)、[大分支](../../../../raw/current/scripts/brains/wobybigbrain.lua#L232-L275)、[跟随判定](../../../../raw/current/scripts/behaviours/follow.lua#L75-L156)
- 坐下节点在 `ShouldSit()` 时发坐下事件。正在配送的标志会压制坐下判定。持续坐下的大沃比也可能按登记的危险状态切换畏缩。[坐下](../../../../raw/current/scripts/brains/wobycommon.lua#L214-L259)、[大形态危险回调](../../../../raw/current/scripts/brains/wobybigbrain.lua#L160-L168)、[大形态装配](../../../../raw/current/scripts/brains/wobybigbrain.lua#L220-L224)
- 口哨将召回标志置真并清配送、取消坐下或清当前 Brain 动作。召回优先尝试并行分支。该分支同时运行跟随、独立的 10 秒计时，以及等到领袖为空或双方相距不足 8 后再等 4 秒的序列。三者任一成功即可清标志。若 `Follow` 返回失败，并行分支会提前失败，树可落到等待约 1.25 秒再清标志的后备分支。例如小沃比初始与领袖在同平台、相距 3 时，`Follow` 可一开始就失败。[召回指令](../../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L442-L467)、[召回树](../../../../raw/current/scripts/brains/wobycommon.lua#L384-L416)、[小形态召回跟随](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L202-L204)、[小形态距离](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L10-L11)、[跟随结果](../../../../raw/current/scripts/behaviours/follow.lua#L90-L141)、[并行节点](../../../../raw/current/scripts/behaviourtree.lua#L661-L695)
- 快递有目的地数据时优先归到目的地附近，再按包槽找接受物品的容器并生成 `STORE`。无可用容器时会清正在配送的标志。沃尔特记箱和地图指令见 [[reference/components/wobycourier|沃比快递组件]]。[配送节点](../../../../raw/current/scripts/brains/wobycommon.lua#L205-L212)、[存物候选](../../../../raw/current/scripts/brains/wobycommon.lua#L261-L297)

### 采集与拾物的逐段门禁

| 行为 | 决策与动作 |
|---|---|
| 觅食 | 技能接通沃尔特的 `newstate`，大沃比被骑时移除监听并清队列。普通 `PICK`、可觅食的目标、非 `quickpick`、指令打开且未坐下才入队；召回中还检查离沃尔特的距离。队列去重，最多五项，15 秒超时，取目标时再移除超距者。Brain 同时检查技能和指令，产出 `WOBY_PICK`，动作成功或失败都移除当前队首。[小形态队列](../../../../raw/current/scripts/prefabs/wobysmall.lua#L531-L631)、[大形态队列](../../../../raw/current/scripts/prefabs/wobybig.lua#L507-L609)、[共享节点](../../../../raw/current/scripts/brains/wobycommon.lua#L174-L201) |
| 一般拾物 | 同时检查拾物技能与指令，在主人附近先查和包里物品同 prefab 的候选，再查任意满足过滤的候选。要求物品已落地、位置可通行、与沃比同平台，排除陷阱、有碰撞冲突的物品和离此前记录的危险过近的候选。符合条件才生成 `WOBY_PICKUP`。[候选过滤与优先](../../../../raw/current/scripts/brains/wobycommon.lua#L25-L75)、[技能和指令](../../../../raw/current/scripts/brains/wobycommon.lua#L77-L89) |
| 弹药回收 | 须有拾物技能，且沃尔特手上的弹弓内已有带 `recoverableammo` 的物品；搜索按其中的 prefab。正常回收分支靠近主人会优先尝试交还；拾取部分另查拾物开关，交还部分可以在开关关闭时执行。避战内的独立弹药分支只拾取。交还先查主人库存、交易接受与容量，再生成 `GIVEALLTOPLAYER`。[弹弓及候选](../../../../raw/current/scripts/brains/wobycommon.lua#L93-L126)、[交还与分支](../../../../raw/current/scripts/brains/wobycommon.lua#L128-L170) |
| 大形态协作 | 同时要求 `walter_woby_taskaid` 与 `ShouldWork()`。砍比挖优先；Finder 取得任务后设动作距离参数为 `3 + 目标物理半径`，并通知领袖。实际扑到工作对象的门禁在状态图。[开关和 Finder](../../../../raw/current/scripts/brains/wobybigbrain.lua#L172-L216)、[优先顺序](../../../../raw/current/scripts/brains/wobybigbrain.lua#L259-L275) |

## 常见陷阱与限制

- 沃尔特改变动作后，若最后入队的目标仍可采，Prefab 会移除它；状态图也监听转发的 `playernewstate`，可以清掉当前仍针对可采目标的长动作。正常结算的 `WOBY_PICK` 会生成一次采集产物并抛出，结果要到动作侧查。[小形态取消路径](../../../../raw/current/scripts/prefabs/wobysmall.lua#L547-L572)、[大形态取消路径](../../../../raw/current/scripts/prefabs/wobybig.lua#L523-L548)、[采集有效性和产物](../../../../raw/current/scripts/actions.lua#L6312-L6344)
- 换形、饥饿值和存档属于 [[reference/prefabs/woby|沃比形态本体]]。行为树查询的是当下的领袖、技能、指令与队列，查躲避或技能动作失败时还要检查表中先于它的分支。[小形态优先级](../../../../raw/current/scripts/brains/wobysmallbrain.lua#L177-L242)、[大形态优先级](../../../../raw/current/scripts/brains/wobybigbrain.lua#L226-L294)

## 验证记录

- 2026-11-22，Steam build 26474873。静态核对大小两树的主分支、共有技能动作候选、觅食队列和召回接线。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
- 返回 [[index/reference/mechanisms/ai/index|行为树索引]]。
