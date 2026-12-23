---
title: "暴躁箱子与拟态蠕虫行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查暴躁箱子的满格还原、食物与地面候选，以及拟态蠕虫的牵引、避敌和延时复制。"
aliases: ["chest_mimicbrain", "itemmimic_revealedbrain", "暴躁箱子为什么不吃", "暴躁箱子满格", "拟态蠕虫怎么找目标", "拟态蠕虫为什么躲开"]
tags: [mechanism, ai, creature, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/chest_mimicbrain.lua, brains/itemmimic_revealedbrain.lua, prefabs/chest_mimic.lua, prefabs/itemmimic_revealed.lua, prefabs/itemmimic_data.lua, actions.lua, components/eater.lua, components/inventory.lua, components/locomotor.lua, stategraphs/SGchest_mimic.lua, stategraphs/SGitemmimic_revealed.lua, behaviours/leash.lua, behaviours/runaway.lua, behaviours/panicandavoid.lua, entityscript.lua, simutil.lua, util.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暴躁箱子与拟态蠕虫行为树

## 快速判断

[[reference/prefabs/mimics|暴躁箱子]]每 0.25 秒择节点，先处理惊慌与满格，再找食、追击和游荡。拟态蠕虫的节点间隔参数为 0.5 秒，先牵引、避险，再安排拟态。实际结算和动作帧见[[reference/stategraphs/SGmimics|拟态状态图]]。[箱脑与接线](../../../../raw/current/scripts/prefabs/chest_mimic.lua#L427-L428) [箱根节点](../../../../raw/current/scripts/brains/chest_mimicbrain.lua#L67-L94) [虫脑与接线](../../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L14-L16) [虫接线](../../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L172-L186) [虫根节点](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L84-L103)

## 暴躁箱子

- 库存普通槽全有物件即视作满格。未忙时在当前位置用距离 15 的可走偏移找还原点，找不到则不建动作；即使仍有 `angry` 计时，满格分支也先于找食及追击。只建 `MOLEPEEK` 缓冲动作，实到动作触发帧才尝试还原。[选点](../../../../raw/current/scripts/brains/chest_mimicbrain.lua#L12-L25) [满格定义](../../../../raw/current/scripts/components/inventory.lua#L791-L799) [优先级](../../../../raw/current/scripts/brains/chest_mimicbrain.lua#L67-L87) [还原动作帧](../../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L176-L197)
- 未跳时才走找食、追打和游荡段；找食还需没有 `angry`、未忙、无交互冷却且库存未满。半径 30 内找至少存在 1 秒、带 `_inventoryitem` 标签及 `inventoryitem` 组件的候选，排重物、生物、防盗、够不着等对象。候选可以带 `canbepickedup=false`。脑用 `CanEat` 选择 `EAT`，否则建 `PICKUP`；到执行时，拾取和实际进食各有自己的门。动作的额外门要求未被持有、非飞行态且与箱水平距离仍严格小于 4。只有动作成功回调才开 3 至不足 7 秒的交互冷却。战斗组件另每 3 秒在 20 内重选，排棋子和箱怪标签，留敌复检 `CanTarget`。追击时间参数 100，游荡以最近活玩家位置为中心，找不到再用记下的出生点，参数半径 20。[水平距门](../../../../raw/current/scripts/entityscript.lua#L1433-L1441) [随机冷却](../../../../raw/current/scripts/util.lua#L547-L549) [可见目标](../../../../raw/current/scripts/simutil.lua#L31-L42) [拾取执行门](../../../../raw/current/scripts/actions.lua#L894-L905) [进食分派](../../../../raw/current/scripts/actions.lua#L799-L810) [进食执行门](../../../../raw/current/scripts/components/eater.lua#L198-L205) [拾物和成功回调](../../../../raw/current/scripts/brains/chest_mimicbrain.lua#L27-L58) [最近玩家](../../../../raw/current/scripts/entityscript.lua#L1457-L1460) [游荡与追打](../../../../raw/current/scripts/brains/chest_mimicbrain.lua#L60-L94) [敌人标签](../../../../raw/current/scripts/prefabs/chest_mimic.lua#L222-L238) [战斗接线](../../../../raw/current/scripts/prefabs/chest_mimic.lua#L357-L363) [范围](../../../../raw/current/scripts/tuning.lua#L8556-L8562)

## 拟态蠕虫

- 跳跃标签挡住整段选择。已有 `leash` 点就先按半径 4 牵引，没点跳过该项。每次 `jump` 事件另尝试开 5 秒 `recently_spawned`，同名存在时不续期，跟图有没有接受起跳分开。此计时内先惊慌跑，进入惊慌节点时找距离小于 4 的最近可见活玩家作为避让对象；没有对象也会随机跑。其后普通逃离用 `FindClosestPlayer` 取最近可见玩家，不限活人，也不依赖头次现形的目标。`RunAway` 再验目标有效且距离小于 4，距离超过 6 时停下。[牵引和根节点](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L49-L61) [优先级](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L84-L103) [牵引执行](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) [牵引调值](../../../../raw/current/scripts/tuning.lua#L7627-L7628) [跳事件计时](../../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L51-L55) [事件接线](../../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L172-L180) [近距判定](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[两种选人方式](../../../../raw/current/scripts/simutil.lua#L64-L85) [惊慌找人](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L7-L25) [惊慌执行](../../../../raw/current/scripts/behaviours/panicandavoid.lua#L9-L49) [逃离选择](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L179)
- 初始 5 秒锁或已有延时任务时不再找对象。其余在周围 15 打乱候选并遍历，保留遍历中最后一个合格物件；要有装备和库存物件标签，排容器、带生命、可堆叠、重物、小生物和离场标签，另排已附 `itemmimic`。有牵引点时，物品还须距该点严格小于 4。找中先发 `eye_up` 并排 7 秒，回调才复验对象有效及必需和排除标签，未重查距离、牵引或拟态组件。即便不能派发也会尝试开半个时段（15 秒）`mimic_blocker` 并清任务引用。[初始计时](../../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L163-L165) [候选与延时](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L49-L82) [标签集](../../../../raw/current/scripts/prefabs/itemmimic_data.lua#L2-L5) [延时重查](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L27-L47) [时段长度](../../../../raw/current/scripts/tuning.lua#L19)
- 派发时把距离参数 3 的 `NUZZLE` 交给移动组件，置排队标志，并注册成功／失败清标志和 20 秒兜底；动作走失败回调还会发 `eye_down`。排队等候阻止后面的游荡，牵引和避险仍处于高优先级。复制本身由状态图动画完成回调调用世界组件，另验目标与落点；缓冲在复制失败退态被清，失败回调可随之执行。[排队及优先级](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L27-L47) [等候节点](../../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L84-L103) [接近目标](../../../../raw/current/scripts/components/locomotor.lua#L1066-L1080) [复制及清缓冲](../../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L135-L163) [缓冲失败](../../../../raw/current/scripts/entityscript.lua#L1596-L1601)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。拟态蠕虫普通逃离选最近可见玩家，初现惊慌仍限范围内的可见活玩家。仅静态核对，未实机测试。
- Steam build 26474873 静态核对两个实装脑、回调门和动作交接；未运行游戏，未验证地形寻路、任务与死亡同帧顺序或多虫竞争同一目标。

返回 [[index/reference/mechanisms/ai/special-encounters-index|拟态与特殊遭遇行为树]]。
