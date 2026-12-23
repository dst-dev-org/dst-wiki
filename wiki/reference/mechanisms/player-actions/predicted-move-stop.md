---
title: 远端玩家的方向移动、停步与位置校正
created: 2026-12-04
updated: "2026-12-20"
type: mechanism
summary: "定位远端玩家在平坦陆地按方向键直走再松开时，本地预测位置如何上报，主模拟如何跟进，以及未执行的动作在哪里可能被打断。"
aliases: [远端走停, 方向键停步, 移动预测位置校正, PredictWalking, DirectWalking, StopWalking]
tags: [mechanism, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - prefabs/iceskater_fx.lua
  - components/playercontroller.lua
  - components/locomotor.lua
  - networkclientrpc.lua
  - stategraphs/SGwilson_client.lua
  - stategraphs/SGwilson.lua
  - entityscript.lua
  - update.lua
  - stategraph.lua
  - util.lua
  - math2d.lua
  - mathutil.lua
reliability: verified
validation: source-reviewed
status: active
---

# 远端玩家的方向移动、停步与位置校正

## 快速判断

- 用普通存活、未骑乘的远端玩家在平坦可通行陆地上按住一个键盘移动方向，走起来后松开。保持控制器启用，避开碰撞、拖地、平台、忙碌状态和特殊移动（无滑冰、漂移或扫帚）。主例要求本端已有预测移动器、`CanLocomote()` 通过，且服务端已登记 `remote_predicting`。开关与组件配置见 [[reference/mechanisms/player-actions/remote-action-prediction#开关改变本端配置和服务端标记|预测开启的两端前提]]。[可移动门禁](../../../../raw/current/scripts/components/playercontroller.lua#L763-L780) [服务端预测开关门禁](../../../../raw/current/scripts/networkclientrpc.lua#L452-L466)
- 本端给行进采样和停步末包组包时取 `Transform:GetPredictionPosition()`，动作预演回调前若补样则取本端的 `Transform:GetWorldPosition()`。带坐标的 `RPC.PredictWalking` 经门禁后把报点存入主模拟缓存，主模拟再用自己的 `Transform:GetWorldPosition()` 比较报点，决定追跑、停步或位置处理。[本地采样](../../../../raw/current/scripts/components/playercontroller.lua#L4170-L4185) [动作前补样](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [报点入缓存](../../../../raw/current/scripts/components/playercontroller.lua#L3812-L3821) [主模拟消费](../../../../raw/current/scripts/components/playercontroller.lua#L4060-L4110) [校正分支](../../../../raw/current/scripts/components/playercontroller.lua#L4138-L4168)
- 排查走停后动作消失时，分别查本端方向接管、服务端消费移动点，以及有没有进入后续动作的 `PushAction()`。走近目标的两处动作缓冲与抵达交接见 [[reference/components/locomotor#玩家走近实体时的缓冲交接|移动器和实体的动作缓冲]]。[方向接管](../../../../raw/current/scripts/components/playercontroller.lua#L4407-L4424) [主模拟消费移动点](../../../../raw/current/scripts/components/playercontroller.lua#L4074-L4110) [动作受理入口](../../../../raw/current/scripts/components/locomotor.lua#L1002-L1025)

## 关键流程

### 本端方向输入怎样变成位置上报

1. 控制器更新先尝试 `DoPredictWalking()`，本例继续走到 `DoDirectWalking()`。后者从移动控制量与相机朝向取得世界方向，调用本地 `locomotor:RunInDirection()` 并标记 `directwalking`。移动器提交 `locomote`，本地图 `SGwilson_client` 在普通陆地分支进入 `run_start`；`run_start` 和 `run` 带 `moving`，通过 `RunForward()` 推动本地移动。[取方向](../../../../raw/current/scripts/components/playercontroller.lua#L21-L29) [更新顺序](../../../../raw/current/scripts/components/playercontroller.lua#L3037-L3077) [方向输入](../../../../raw/current/scripts/components/playercontroller.lua#L4369-L4381) [本地移动](../../../../raw/current/scripts/components/playercontroller.lua#L4414-L4438) [移动事件](../../../../raw/current/scripts/components/locomotor.lua#L1236-L1266) [本地图分流](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1057-L1085) [起跑](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1211-L1212) [起跑推动](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1257-L1278) [持续跑](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1340-L1354)
2. 本端可移动且图仍带 `moving` 时，`DoPredictWalking()` 读本地预测位置，以其水平 `x/z` 调用 `RemotePredictWalking()`，记录这次移动采样的 tick 和当时的 `directwalking`。陆地取不到平台时保留世界坐标。发送函数按坐标及缓存模式判断是否带坐标发送；若可复用缓存且有起步或停步标记，则发省略坐标的同名消息。起步标记来自 `GetTimeMoving() == 0`，可选移动计时覆盖值取自 `PopOverrideTimeMoving()`。[采样](../../../../raw/current/scripts/components/playercontroller.lua#L4170-L4185) [选择消息参数](../../../../raw/current/scripts/components/playercontroller.lua#L3971-L3991) [陆地坐标](../../../../raw/current/scripts/components/playercontroller.lua#L5038-L5045) [移动计时](../../../../raw/current/scripts/components/locomotor.lua#L404-L413) [取覆盖值](../../../../raw/current/scripts/components/locomotor.lua#L452-L460)
3. 正常更新先运行组件，再运行状态图。松键的组件更新中，若本地图仍带 `moving`，`DoPredictWalking()` 会先尝试上报该次移动采样，再由 `DoDirectWalking()` 发现方向为空、调用 `Stop()` 排入 `locomote` 并清走路标记。状态图处理停步后，`run_stop` 已带 `idle`。后续控制器更新若能移动、图带 `idle`（代码也接受 `floating`）、非忙、实体无 `boathopping` 标签且 tick 恰好接在上次采样之后，才以当时的预测坐标尝试发送 `isstop=true`。进入这段非移动采样分支后会清记录，下文的动作预演也可能抢先清除。[组件与状态图更新顺序](../../../../raw/current/scripts/update.lua#L255-L289) [停步提交事件](../../../../raw/current/scripts/components/locomotor.lua#L1228-L1234) [排入状态图](../../../../raw/current/scripts/entityscript.lua#L1330-L1345) [事件缓冲](../../../../raw/current/scripts/stategraph.lua#L392-L399) [松键分支](../../../../raw/current/scripts/components/playercontroller.lua#L4452-L4475) [本地停步切换](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1068-L1083) [停步状态标签](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1656-L1669) [停步采样门禁](../../../../raw/current/scripts/components/playercontroller.lua#L4170-L4185)
4. 停步尝试可以发送带坐标的末包，也可以复用缓存并发省略坐标的 `isstop=true` 消息。上一轮 `directwalking` 用于计算要比较的缓存模式，带坐标消息仍使用发送当下的 `self.directwalking`。若松键分支已清这个标记，带坐标的末包会被服务端登记为模式 4。只有实际发出带坐标的 `PredictWalking`，且本端有移动器时，才可能紧接着另发 `DriftFacing`。`predict_drift` 为真时发朝向和水平速度 `vx, vz`，否则有 `iceskating` 状态标签时只发朝向。无坐标起停消息不附发。[末包形状与发送标志](../../../../raw/current/scripts/components/playercontroller.lua#L3971-L3991) [服务端模式](../../../../raw/current/scripts/components/playercontroller.lua#L3812-L3821)

若同样的方向输入来自稳定关闭预测、本端已无移动器的远端玩家，本端以 `RPC.DirectWalking` 上报世界方向，方向或缓存模式变化才发。主模拟检查方向参数，缓存为模式 1，再由自己的 `DoDirectWalking()` 驱动移动器。松键经 `RPC.StopWalking` 清主模拟的远控方向和预测记录，后续控制器更新处理主模拟停步。[方向发送](../../../../raw/current/scripts/components/playercontroller.lua#L4414-L4444) [方向去重](../../../../raw/current/scripts/components/playercontroller.lua#L3952-L3959) [方向校验](../../../../raw/current/scripts/networkclientrpc.lua#L387-L401) [方向缓存](../../../../raw/current/scripts/components/playercontroller.lua#L3754-L3756) [主模拟方向入口](../../../../raw/current/scripts/components/playercontroller.lua#L3792-L3800) [松键到停步](../../../../raw/current/scripts/components/playercontroller.lua#L4452-L4475) [发送停步](../../../../raw/current/scripts/components/playercontroller.lua#L3997-L4002) [停步 RPC](../../../../raw/current/scripts/networkclientrpc.lua#L543-L548) [停步接收](../../../../raw/current/scripts/components/playercontroller.lua#L3938-L3943)

用普通手柄在同一陆地路线保持同一世界方向、再把摇杆放回死区，且可移动等门禁相同时，沿用上面的预测走停链。`GetWorldControllerVector()` 用相对方向的模拟量差值与死区判断，回到死区内就取不到方向。近期动作保护要求有当前方向、记录的近期动作与 `inst:GetBufferedAction()` 返回的是同一个对象，且剩余保护时间大于本次更新的 `dt`。读取当前缓冲时优先取实体动作槽，实体槽为空时再取移动器槽。写入移动器槽且仍有方向时，控制器会记录该动作。若实体槽被另一动作占用，读取结果就与先前记录的移动器动作不同，保护失败。有有效方向时会进入下文的方向接管。世界方向相同即可保护，控制器已登记手柄连接时还允许新旧世界方向的夹角不超过 89°。进入保护分支时，本次更新会保留近期动作并跳过方向接管。[方向和死区](../../../../raw/current/scripts/components/playercontroller.lua#L21-L29) [接入状态](../../../../raw/current/scripts/components/playercontroller.lua#L398-L410) [保护判定](../../../../raw/current/scripts/components/playercontroller.lua#L4382-L4415) [当前缓冲读取](../../../../raw/current/scripts/entityscript.lua#L1722-L1724) [移动器写入与通知](../../../../raw/current/scripts/components/locomotor.lua#L1198-L1209) [方向存在时记录](../../../../raw/current/scripts/components/playercontroller.lua#L5974-L5979) [角差计算](../../../../raw/current/scripts/mathutil.lua#L76-L83)

### 主模拟怎样消费预测点

以下距离均取主模拟玩家与报点之间的水平 `x/z` 距离。线性距离以世界坐标单位表示。[四参数水平距离平方](../../../../raw/current/scripts/util.lua#L562-L568) [停步距离读取](../../../../raw/current/scripts/entityscript.lua#L1443-L1450) [二维距离平方](../../../../raw/current/scripts/math2d.lua#L7-L10)

1. `networkclientrpc.lua` 校验消息的参数形状，要求控制器存在且 `remote_predicting` 为真。本例带坐标的消息须通过 `IsPointInRange()`，即水平距离平方 ≤ 4096（线性距离 ≤ 64）。`OnRemotePredictWalking()` 还要求主模拟、控制器启用且 `handler == nil`。通过接收门禁的带点消息记坐标、模式和停步标记，同时清掉上次追跑方向与停步 tick。这也包括实际发出并被接收的带点动作补样。方向走路标志为真时记模式 3，否则记模式 4。省略坐标的末包使用已有点或已记录的停步 tick 更新通知，二者皆无时取消预测移动计时。这里的 `remote_vector.y` 用作模式标记。两种消息通过接收门禁后，都清掉上次漂移朝向、速度和移动器限速缓存。后续 `DriftFacing` 另行写入，不能把两包合看成一次赋值。[参数及门禁](../../../../raw/current/scripts/networkclientrpc.lua#L425-L467) [接收距离](../../../../raw/current/scripts/networkclientrpc.lua#L43-L46) [接收与缓存](../../../../raw/current/scripts/components/playercontroller.lua#L3812-L3850)
   - `DriftFacing` 的方向须为数字，两个速度须同为数字或同为 `nil`。控制器只在主模拟且 `remote_predicting` 时接收。非 `remote_authority` 且附带速度时，水平速度平方超过 `GetRunSpeed()² + 0.001` 会被拒绝。`ClearRemotePredictData()` 也清除漂移数据和限速缓存。[参数检查](../../../../raw/current/scripts/networkclientrpc.lua#L491-L512) [朝向与速度](../../../../raw/current/scripts/components/playercontroller.lua#L3852-L3868) [清预测数据](../../../../raw/current/scripts/components/playercontroller.lua#L3726-L3742)
2. 主模拟在非跳跃的正常移动更新中取到模式 3／4 的缓存点后，以当时的 `Transform:GetWorldPosition()` 算距离平方。停步阈值取水平距离平方，有远端漂移朝向 `remote_predict_drift_dir` 或主图带 `floating` 时为 0.0001（线性距离 0.01），本例两者都无，取 0.05（线性距离约 0.224）。方向优先取远端漂移朝向，否则按当前位置指向报点。超过所用阈值就按所选方向 `RunInDirection()`，并记录追跑方向，由主状态图和移动器推进。距离平方不超过阈值就调用 `Stop({ force_idle_state = true })`，将模式归零并记停步 tick，收到或尚未收到 `isstop` 都适用。控制器构造时先取 `IsConsole()` 作为 `remote_authority`，该结果不为真时用 `TheNet:GetClientTableForUser(self.inst.userid)` 查询客户端表，取 `admin`、`moderator`、`friend` 中任一真值。若 `IsConsole()` 为假，且客户端表无该玩家条目或三类标记均不为真值，近停时调用 `SetMoveDir()` 后再停步。只有 `remote_authority` 为真、缓存有上次追跑方向、且它与当前所选方向夹角 ≥ 90° 时，该分支才会先写入报点坐标。[比较与追跑](../../../../raw/current/scripts/components/playercontroller.lua#L4060-L4110) [检测停步](../../../../raw/current/scripts/components/playercontroller.lua#L4137-L4142) [远端权限的初值](../../../../raw/current/scripts/components/playercontroller.lua#L97-L101) [角差计算](../../../../raw/current/scripts/mathutil.lua#L76-L83) [主图移动分流](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1824-L1865) [主图持续跑](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L11446-L11460)
3. 若距离平方 > 16（线性距离 > 4），主模拟已先按所选方向请求追跑，随后将缓存模式归零，并以自己的当前世界位置调用 `Physics:Teleport()`。若已记停步 tick，恰在它的下一个 tick、模式仍为 0 且无优先消费的新点，主模拟带 `idle`（也接受 `floating`）、移动器未漂移且到保留报点的距离平方 ≤ 0.25（线性距离 ≤ 0.5），才在本例把 `Transform` 写到该点。这里用 [`IsDrifting()`](../../../../raw/current/scripts/components/locomotor.lua#L753-L755) 查 `driftx` 是否非 `nil`，与上一步收到漂移朝向是两项独立条件。远差与次 tick 写点分支对所有 `remote_authority` 取值使用相同门禁。[远差与次 tick 阈值](../../../../raw/current/scripts/components/playercontroller.lua#L9-L11) [追跑请求](../../../../raw/current/scripts/components/playercontroller.lua#L4094-L4097) [停步点读取](../../../../raw/current/scripts/components/playercontroller.lua#L3786-L3790) [同地 Teleport 与次 tick 写点](../../../../raw/current/scripts/components/playercontroller.lua#L4138-L4168)

### 尚未执行的动作在哪一步受影响

- **方向接管。** 本端有方向且近期动作保护未保留动作时，`DoDirectWalking()` 先清实体动作，本地可移动时也清移动器缓冲。主模拟处理模式 3／4 时同样清实体动作；超出停步阈值而调用 `RunInDirection()` 时，`WalkInDirection()` 还清移动器缓冲、目的地和路径。已有缓冲被这两种清除接口处理时会调用其 `Fail()`。[方向保护与接管](../../../../raw/current/scripts/components/playercontroller.lua#L4382-L4424) [主模拟清除点](../../../../raw/current/scripts/components/playercontroller.lua#L4090-L4110) [实体清除](../../../../raw/current/scripts/entityscript.lua#L1596-L1601) [移动器清除](../../../../raw/current/scripts/components/locomotor.lua#L1198-L1209) [追跑清目的地](../../../../raw/current/scripts/components/locomotor.lua#L1236-L1266)
- **单纯停步或松键同时新来动作。** `Stop()` 本体撤掉目的地并保留两处动作字段，主模拟模式 3／4 的实体动作清除发生在调用它之前。松键走到 `DoDirectWalking()` 的停步分支时，若可移动且没有 `controller_attack_override`，便在 `Stop()` 后取仍占移动器槽的动作。只有取到这个对象，才会在清走路标记后重试，本端调用 `PreviewAction()`，主模拟调用 `PushAction()`。正常起始检查与抵达交接仍然适用。[主模拟接近报点](../../../../raw/current/scripts/components/playercontroller.lua#L4090-L4110) [单独 Stop](../../../../raw/current/scripts/components/locomotor.lua#L1211-L1234) [松键重试](../../../../raw/current/scripts/components/playercontroller.lua#L4452-L4475) [[reference/components/locomotor#玩家走近实体时的缓冲交接|动作抵达交接]]
- **本端进入动作预演。** 到达 `RemoteBufferedAction()` 后，`classified` 存在且 `iscontrollerenabled:value()` 为真时才调用 `preview_cb()`。通过门禁后先向玩家派 `pre_remotebufferedaction`，直接传缓冲动作对象。若此后仍留有移动采样 tick，用本端 `GetWorldPosition()` 尝试补一条预测移动消息并清 tick，再调用预演回调。门禁失败时，此函数只清 tick。若滑冰特效在客户端监听玩家且已有位置记录、玩家有状态图，监听器可在补样前先发 `PredictStopIceSkating`。主模拟有 `iceskater` 时调用其 `Stop()`。这一步不属于普通陆地走停。[监听与解绑](../../../../raw/current/scripts/prefabs/iceskater_fx.lua#L468-L504) [预测停滑](../../../../raw/current/scripts/prefabs/iceskater_fx.lua#L1069-L1082) [停滑接收](../../../../raw/current/scripts/networkclientrpc.lua#L1408-L1414) [动作预演到发送](../../../../raw/current/scripts/entityscript.lua#L1633-L1640) [门禁、补样与回调](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836)
- **主模拟接到动作。** 移动器的 `PushAction()` 在 `TestForStart()` 前调用 `OnRemoteBufferedAction()`。若还有模式 3／4 的预测点、主模拟非忙且主模拟与报点坐标有差，就检查是否能贴点。在这几个前提下，`remote_authority` 为真时跳过距离与通行检查，否则须同时满足水平距离平方 ≤ `min((GetRunSpeed() * FRAMES)^2, 0.25)` 和报点可通行。已有预测点随后改记模式 5。因此，即使 `TestForStart()` 拒绝动作，主模拟仍可能已经贴点或改记模式。后续移动更新处理模式 5 时，若任一动作槽已占用，或主图既非 `idle` 也非 `moving`，会跳过旧报点的追跑处理。[动作起始检查顺序](../../../../raw/current/scripts/components/locomotor.lua#L1002-L1025) [主模拟贴点与模式 5](../../../../raw/current/scripts/components/playercontroller.lua#L5838-L5881) [保留动作门禁](../../../../raw/current/scripts/components/playercontroller.lua#L4074-L4092)

## 常见陷阱与限制

- 排查位置偏差时，记录主模拟的世界坐标与状态，结合上报位置和 Lua 实际命中的分支判断。在客户端画面上是否收敛、何时收敛及回拉幅度，需要同一版本的联机运行记录。`GetPredictionPosition()` 的坐标生成以及物理与网络同步如何更新画面都在引擎侧。[本端位置采样](../../../../raw/current/scripts/components/playercontroller.lua#L4170-L4185) [主模拟位置调用](../../../../raw/current/scripts/components/playercontroller.lua#L4138-L4168)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。仅有坐标的预测包可补发 DriftFacing。远端朝向或 floating 把停步距离平方降至 0.0001，次 tick 校正另查移动器未漂移；预演回调前可先停滑。仅静态核对，未实机测试。
- 源码审阅 2026-12-04，Steam build 26797476，覆盖普通远端玩家在平坦陆地的键盘直走、松键、预测消息及主模拟消费和待执行动作边界。同场景短对照为稳定关闭预测，以及手柄保持单一世界方向后释放回死区。
- 未覆盖复杂手柄目标、平台、骑乘、静态障碍碰撞、预测开关切换途中与特殊移动。引擎预测坐标生成、同步／回拉及延迟下的消息到达和可见偏差待同版运行核实。
- 游戏运行未执行。

返回 [[index/reference/mechanisms/player-actions/index|玩家动作执行与预测]]。
