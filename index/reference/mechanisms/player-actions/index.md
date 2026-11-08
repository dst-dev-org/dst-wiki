---
title: 玩家动作执行与预测
created: 2026-12-04
updated: 2026-12-04
type: index
tags: [overview]
---

# 玩家动作执行与预测

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/player-actions/addfuel|玩家给火坑添燃料（ADDFUEL）]] | 活动物品为干木头时左键点火坑。远端开启预测时，预演通过控制器发送检查才发请求。关闭预测时从 `DoAction` 入口发送。主模拟重选候选并在短动作第 6 帧尝试扣一件，按容量增加燃料。 | ADDFUEL、ADDWETFUEL、玩家给火坑添燃料、添柴动画播了却不扣木头、添加燃料动作预测 / active |
| [[reference/mechanisms/player-actions/action-failure|玩家动作失败定位（火坑添料）]] | 对照主模拟重选不匹配、入态前被拒和第 6 帧执行失败，用回调与事件顺序、库存和燃料定位故障。 | 玩家动作失败、主模拟重选不匹配、动作未入态、actionfailed、performaction、添料失败 / active |
| [[reference/mechanisms/player-actions/repair-action-timing|玩家修理动作的长短状态（REPAIR）]] | 右键修理可见的懒人护符和冰帽时，分别定位预测入态转发，以及主模拟各自入态后第 6 帧或默认 1 秒的尝试执行。 | REPAIR、repairshortaction、修理动作长短分流、修理何时扣材料、刷新小痒痒 / active |
| [[reference/mechanisms/player-actions/remote-action-prediction|远端玩家的动作预测与请求时机]] | 用普通玩家左键添料，对照监听主机本地、远端开预测和远端关预测，定位何时发动作请求，以及预演为何等待或未发送。 | 远端关掉预测后动作怎么执行、关了延迟补偿什么时候发动作、EnableMovementPrediction、SetMovementPredictionEnabled、CanLocomote、preview_cb、non_preview_cb / active |
| [[reference/mechanisms/player-actions/predicted-move-stop|远端玩家的方向移动、停步与位置校正]] | 远端玩家在平坦陆地按住方向后松开。预测开启时按条件上报本地位置，主模拟按缓存点追跑、停步或处理位置校正，也可能清除待执行动作。 | 远端走停、方向键停步、移动预测位置校正、PredictWalking、DirectWalking、StopWalking / active |
| [[reference/mechanisms/player-actions/repeated-melee-attack|普通近战连按攻击键为何未再出手]] | 威尔逊持长矛用普通攻击键攻击一只蜘蛛，对照监听主机本地、远端开预测和远端关预测，定位重复输入停在缓冲、冷却或主模拟命中检查的哪一步。 | 连按攻击键不出手、按住攻击键不连打、挥空没掉血、GetAttackTarget、OnRemoteAttackButton、attack_buffer、onmissother / active |

返回 [[index/reference/mechanisms/index|内部机制]]。
