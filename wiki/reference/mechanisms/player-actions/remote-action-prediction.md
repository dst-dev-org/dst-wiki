---
title: 远端玩家的动作预测与请求时机
created: 2026-12-04
updated: "2026-12-20"
type: mechanism
size_class: simple
summary: 用普通玩家左键添料，对照监听主机本地、远端开预测和远端关预测，定位何时发动作请求，以及预演为何等待或未发送。
aliases: [远端关掉预测后动作怎么执行, 关了延迟补偿什么时候发动作, EnableMovementPrediction, SetMovementPredictionEnabled, CanLocomote, preview_cb, non_preview_cb]
tags: [mechanism, actions, state-machine, server-client, network-sync]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/fueled.lua, components/locomotor.lua, components/playercontroller.lua, entityscript.lua, languages/chinese_s.po, networkclientrpc.lua, prefabs/player_common.lua, screens/redux/optionsscreen.lua, stategraph.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 远端玩家的动作预测与请求时机

## 快速判断

- 对照场景用普通存活、步行且动作未受阻断的玩家，从自己的物品栏拿起干木头，左键点地面火坑，实际候选为 `ADDFUEL`。选取活动物品、主模拟重选和实际燃料结算见 [[reference/mechanisms/player-actions/addfuel|玩家给火坑添燃料（ADDFUEL）]]。
- 先核对左键选中的是 `ADDFUEL`，再定位点击方的 `playercontroller.ismastersim` 和 `playercontroller.locomotor`。监听主机本地点击走主模拟。远端本地有移动器时，点击当时通过 `CanLocomote()` 才安装这次添料的 `preview_cb`。远端本地没有移动器时，原版 `ADDFUEL` 在进入 `DoAction` 时发带编号请求。[左键候选](../../../../raw/current/scripts/components/playercontroller.lua#L4843-L4854) [点击分流](../../../../raw/current/scripts/components/playercontroller.lua#L4902-L4944) [无预回调时的发送点](../../../../raw/current/scripts/components/playercontroller.lua#L4605-L4615) [主模拟与预测派发](../../../../raw/current/scripts/components/playercontroller.lua#L4692-L4707)
- 服务器上的远端玩家仍是主模拟实体。服务端用 `remote_predicting` 记录预测状态，左键请求的接收门禁检查主模拟、控制器启用及无本地 `handler` 这三个条件。监听服务器和专用服务器的远端玩家走同一个接收入口。[本地输入的绑定条件](../../../../raw/current/scripts/components/playercontroller.lua#L316-L322) [接收门禁](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L4971) [服务端预测通知处理](../../../../raw/current/scripts/components/playercontroller.lua#L5993-L6010)

## 关键流程

### 开关改变本端配置和服务端标记

1. 简中设置的「延迟补偿」可选「预测」或「无」。应用设置时，选项界面调用 `ThePlayer:EnableMovementPrediction(...)`；归属设置初始化控制器时从 `Profile:GetMovementPredictionEnabled()` 读值。`player_common.lua` 的 `EnableMovementPrediction` 只在允许预测且非主模拟时改配置。普通存活玩家从无移动器开启时，挂 `embarker` 和 `locomotor`，同步已存在的控制器的 `locomotor` 引用，再挂 `SGwilson_client` 并开启引擎预测。关闭已有预测时，停用引擎预测，清本地缓冲和状态图，置空控制器引用，移除两个组件并停物理运动。若是首次建控制器，构造函数直接取当时的移动器。[选项](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L2055-L2063) [简中标签](../../../../raw/current/scripts/languages/chinese_s.po#L440440-L440452) [应用](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L942-L950) [归属初始化](../../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027) [开关实现](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L942) [控制器构造](../../../../raw/current/scripts/components/playercontroller.lua#L73-L80)
2. 发生上述增删时，本端安排 `DoTaskInTime(0, ...)`，发送布尔值 `RPC.SetMovementPredictionEnabled`。主模拟的 `OnRemoteToggleMovementPrediction` 更新 `remote_predicting`，停步后用 `locomotor:Clear()` 清理目的地与移动器缓冲，再更新跳平台许可并重置远控输入。重置还清除远端漂移朝向、水平速度与移动器限速缓存。启用预测时在这里关闭该移动器自行跳平台的许可。仅当标记变化时切换 `newstate` 监听：开时写入当前主图状态并持续发布，关时移除监听并把 `classified.currentstate` 置 `0`。主模拟仍用创建时配置的 `locomotor` 和 `SGwilson`。`remote_authority` 是独立的控制器字段，开关 RPC 不改它。[延后通知](../../../../raw/current/scripts/prefabs/player_common.lua#L908-L942) [RPC 转交](../../../../raw/current/scripts/networkclientrpc.lua#L977-L986) [移动器清理](../../../../raw/current/scripts/components/locomotor.lua#L875-L883) [远控重置](../../../../raw/current/scripts/components/playercontroller.lua#L3718-L3742) [服务端切换与状态发布](../../../../raw/current/scripts/components/playercontroller.lua#L5982-L6010) [主模拟移动器](../../../../raw/current/scripts/prefabs/player_common.lua#L2679-L2683) [主图](../../../../raw/current/scripts/prefabs/player_common.lua#L2883) [两个字段的初值](../../../../raw/current/scripts/components/playercontroller.lua#L87-L101)

### 同一次添料左键从哪里发出

| 点击方 | 通过所在端检查后的路径 |
|---|---|
| 监听主机的本地玩家 | 本机 `CONTROL_PRIMARY` 进入 `OnLeftClick`，主模拟分支清战斗目标，`DoAction` 把候选推给主模拟 `locomotor:PushAction`。这次点击直接进入服务器执行路径。专用服务器上的远端玩家没有这个本地点击入口，其候选来自接收端重选。[输入分发](../../../../raw/current/scripts/components/playercontroller.lua#L650-L657) [点击分端](../../../../raw/current/scripts/components/playercontroller.lua#L4902-L4905) [派发](../../../../raw/current/scripts/components/playercontroller.lua#L4692-L4707) [远端入口](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L4983) |
| 远端本地，开预测 | 本端 `remote_controls[CONTROL_PRIMARY] == nil` 时，先记 `0` 并发无参 `RPC.LeftClick`，早于 `CanLocomote()` 与 `DoAction` 的检查。通知通过主模拟的接收门禁后，服务端清战斗目标、登记按下并提前返回。`OnLeftClick` 在调用 `DoAction` 前，只有 `act.action ~= ACTIONS.WALKTO` 且当时 `CanLocomote()` 为真才安装 `preview_cb`。添料动作通过 `DoAction` 的检查并进入 `locomotor:PreviewAction` 后，移动器在抵达火坑时把它交给 `SGwilson_client` 的 `doshortaction`。入态时播 `pickup` 接 `pickup_lag`，并调用 `PerformPreviewBufferedAction()`。实际发送条件见下文「预演有没有抵达发送点」。[通知及回调](../../../../raw/current/scripts/components/playercontroller.lua#L4922-L4944) [无参接收](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L4971) [预演接近目标](../../../../raw/current/scripts/components/locomotor.lua#L965-L979) [抵达交接](../../../../raw/current/scripts/components/locomotor.lua#L1623-L1638) [状态选择](../../../../raw/current/scripts/stategraph.lua#L405-L428) [添料映射](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L362-L363) [入态](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3182) |
| 远端本地，关预测 | 左键为候选装 `non_preview_cb`。原版 `ADDFUEL` 的 `pre_action_cb` 为空，故 `DoAction` 入口立即调用发送回调，早于该函数后续的有效性、`IsBusy()` 与重复动作检查。本端没有运行 `doshortaction` 的预测图；随后由主模拟处理收到的请求。[关预测清理](../../../../raw/current/scripts/prefabs/player_common.lua#L921-L931) [预回调字段和添料定义](../../../../raw/current/scripts/actions.lua#L336-L339) [添料定义](../../../../raw/current/scripts/actions.lua#L379-L380) [左键装发送回调](../../../../raw/current/scripts/components/playercontroller.lua#L4922-L4927) [发送及后续检查](../../../../raw/current/scripts/components/playercontroller.lua#L4605-L4663) |

带编号的两种远端请求都由同一个 RPC 处理器检查参数类型及换算后的点击点范围，放行后交给主模拟的 `OnRemoteLeftClick`。主模拟以自己的候选匹配请求的动作编号和模组名，通过后才调用 `DoAction`。主模拟若进入 `SGwilson` 的 `doshortaction`，在状态时间轴第 6 帧尝试执行。`StartAction` 在 `remote_predicting` 与 `remote_authority` 同时为真，且状态内存和动作选项都未禁止快进时，会在入态后把动画时间加一个 `GetTickTime()`，并把状态图的 `lastupdatetime` 往前移相同的量。[参数校验](../../../../raw/current/scripts/networkclientrpc.lua#L61-L94) [点击点范围](../../../../raw/current/scripts/networkclientrpc.lua#L43-L45) [点击点换算与派发](../../../../raw/current/scripts/networkclientrpc.lua#L95-L109) [主模拟重选](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L4983) [候选匹配](../../../../raw/current/scripts/components/playercontroller.lua#L5005-L5025) [入态后快进](../../../../raw/current/scripts/stategraph.lua#L430-L449) [快进更新字段](../../../../raw/current/scripts/stategraph.lua#L769-L772) [短动作执行帧](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8049-L8060)

### 开了预测仍未发动作请求时查什么

1. **点击进没进预演。** `OnLeftClick` 有鼠标输入、控制器启用和 HUD 等前置检查。没看到带添料编号的请求时，先查实际左键动作。普通左键未选中双击动作且无左键候选时，先以 `(inst, ACTIONS.WALKTO)` 调用当前 `actionfilter`。若拒绝，直接返回，这次点击连后面的按下通知也不会发。无过滤器或放行才创建原版 `WALKTO`。已有添料候选不走这次兜底检查。开预测时，`WALKTO` 不装 `preview_cb`，该次点击仅在本端尚未记录按下时才发无参 `RPC.LeftClick`。关预测时会给它装 `non_preview_cb`，原版 `WALKTO` 无 `pre_action_cb`，进入 `DoAction` 就发送走路编号。[鼠标和 HUD 门禁](../../../../raw/current/scripts/components/playercontroller.lua#L4743-L4765) [左键候选回落](../../../../raw/current/scripts/components/playercontroller.lua#L4843-L4854) [发送回调的装配](../../../../raw/current/scripts/components/playercontroller.lua#L4922-L4944) [原版走路动作](../../../../raw/current/scripts/actions.lua#L386) [预回调字段](../../../../raw/current/scripts/actions.lua#L336-L339) [入口发送](../../../../raw/current/scripts/components/playercontroller.lua#L4605-L4615)

   若选中的是添料，再看本端检查。非主模拟的 `CanLocomote()` 要求有 `locomotor`、本端状态图无 `busy`、实体无 `pausepredict`、`pausepredictionframes` 没有正值，以及 `entity:CanPredictMovement()` 放行。`DoAction` 还会检查对象有效性、`IsBusy()` 与是否重复。远端的 `IsBusy()` 另外读实体 `busy` 标签。已有缓冲与新缓冲的 `action` 对象、`target` 和点位相同时会去重，旧缓冲正在预演且实体和图同时有 `idle` 时例外。[移动与忙碌检查](../../../../raw/current/scripts/components/playercontroller.lua#L763-L779) [动作有效性及去重](../../../../raw/current/scripts/components/playercontroller.lua#L4617-L4663)
2. **预演有没有抵达发送点。** 路上若目的地或缓冲动作失效，`locomotor:Clear()` 会调用 `SetBufferedAction(nil)`，对仍保存在移动器里的旧缓冲先调用 `Fail()` 再置空。若状态图的处理器条件返回假值，或已配置的目标状态函数返回 `nil`，`PreviewAction` 拒绝入态，客户端实体直接把刚放入的缓冲置为 `nil`，该分支不调用这份缓冲的 `Fail()`。若已进添料短态，`PerformPreviewBufferedAction()` 处理尚未标为 `ispreviewing` 的缓冲，并经控制器尝试发送。`RemoteBufferedAction` 要求 `classified` 存在且 `iscontrollerenabled:value()` 为真。通过后先向玩家派 `pre_remotebufferedaction`，直接传本次缓冲对象，再按需补报预测位置，最后调用 `preview_cb`。滑冰时的停滑请求可能先于补报，见 [[reference/mechanisms/player-actions/predicted-move-stop#尚未执行的动作在哪一步受影响|预演和停滑顺序]]。门禁失败时只清移动采样 tick。即使发送被挡住，本端仍把缓冲标为 `ispreviewing`，所以同一个缓冲再经过 `PerformPreviewBufferedAction()` 时会跳过发送。[路上失效](../../../../raw/current/scripts/components/locomotor.lua#L1571-L1576) [移动器清理](../../../../raw/current/scripts/components/locomotor.lua#L875-L883) [移动器调用 Fail](../../../../raw/current/scripts/components/locomotor.lua#L1198-L1202) [预测处理器门禁](../../../../raw/current/scripts/stategraph.lua#L405-L428) [缓冲置空与预演标记](../../../../raw/current/scripts/entityscript.lua#L1620-L1640) [真正的发送门](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836)
3. **入态后等的是主图状态。** `doshortaction` 用主模拟发布的 `classified.currentstate` 做同名匹配，匹配后还须 `FlattenMovementPrediction()` 返回真才以 `noanim` 转 `idle`。如果没有匹配且本地缓冲已空，播放 `pickup_pst` 后转 `idle`。若短态的 2 秒超时先到，则调用 `ClearBufferedAction()`，如果本端仍有缓冲，就先调用该对象的 `Fail()` 再置空，随后播收尾并转 `idle`。由此触发的失败回调属于本端缓冲。[当前状态匹配](../../../../raw/current/scripts/stategraph.lua#L764-L767) [短态等待和超时](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3200) [超时常量](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L7) [本地清缓冲](../../../../raw/current/scripts/entityscript.lua#L1596-L1601) [[reference/mechanisms/player-actions/action-failure#预测端的回调在哪里|两端回调的归属]]

   判断这次添料是否结算，在主模拟把 `performaction` 对应到本次缓冲，核对是否到达第 6 帧。入态遭拒也可能发这个事件，第 6 帧的执行返回失败则发 `actionfailed`。成功接收时，火坑在处理燃料后发 `takefuel`。对照该火坑的事件、燃料值和玩家库存，确认实际扣料及燃料变化。[启动拒绝](../../../../raw/current/scripts/entityscript.lua#L1676-L1683) [第 6 帧](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8049-L8060) [执行与事件](../../../../raw/current/scripts/entityscript.lua#L1687-L1717) [收料成功事件](../../../../raw/current/scripts/components/fueled.lua#L197-L228) [[reference/mechanisms/player-actions/addfuel#一根木头何时被消耗火坑增加多少|主模拟取料与结算]]

## 典型接入

对照三种路径时，远端切换选项后等本端组件和服务端 `remote_predicting` 更新，再在可见的普通地面火坑旁单击一次。另选需要走几步的距离，可以观察预演交接。按点击方记实际左键动作、`ismastersim`、`locomotor`、`CanLocomote()` 和实际发送的左键参数，按主模拟记 `OnRemoteLeftClick` 重选结果和实际入态。预测端缺带编号的添料请求时，先查无候选时是否因过滤提前返回或回落为 `WALKTO`，再查 `preview_cb` 是否装配并由 `RemoteBufferedAction` 调用。收到带编号请求后的失配、起始拒绝和执行失败，按 [[reference/mechanisms/player-actions/action-failure|玩家动作失败定位（火坑添料）]] 继续定位。[左键候选回落](../../../../raw/current/scripts/components/playercontroller.lua#L4843-L4854) [点击发包](../../../../raw/current/scripts/components/playercontroller.lua#L4917-L4944) [预演发送条件](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [请求重选与提交](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L5025)

## 常见陷阱与限制

- 若给动作新增 `pre_action_cb`，无本地 `locomotor` 的左键路径改在 `DoAction` 校验之后先调用 `pre_action_cb(buffaction)` 再调用已有的 `non_preview_cb()`。因此原版添料的入口即发时序不适用于带预回调的动作；预演路径则在 `locomotor:PreviewAction` 开头调用预回调。[无预回调时入口发送](../../../../raw/current/scripts/components/playercontroller.lua#L4605-L4615) [有预回调时的分支](../../../../raw/current/scripts/components/playercontroller.lua#L4692-L4707) [预测移动器的预回调](../../../../raw/current/scripts/components/locomotor.lua#L902-L913)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。左键无候选时过滤器拒绝 WALKTO 会早于按下通知返回。已有添料走原预测链，通过控制器门禁后先派动作对象，再按需补报位置并调用预演回调。仅静态核对，未实机测试。
- 源码审阅：Steam build 26797476，核对普通存活玩家用干木头左键点地面火坑的三条路径、开关通知、发送门和客户端短态等待。
- 未覆盖：手柄、鬼魂、特殊状态、切换中的同时输入、移动位置校正、连续攻击和模组覆盖。
- 游戏运行：未运行。步骤与分支来自 Lua；未测量网络时延或引擎预测收敛结果。

返回 [[index/reference/mechanisms/player-actions/index|玩家动作执行与预测]]。
