---
title: "locomotor"
created: "2026-10-12"
updated: "2026-12-20"
type: component
summary: "配置来源化移动倍率、目的地与动作衔接，区分停步、取消动作和玩家客户端预测。"
aliases: ["生物移动加速", "移动倍率", "走到目标", "跟随移动", "取消移动动作", "走近目标时动作丢失", "locomotor"]
tags: [component, creature, mechanism, lifecycle, server-client, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["components/locomotor.lua", "prefabs/pigman.lua", "prefabs/player_common.lua", "stategraphs/SGpig.lua", "stategraphs/commonstates.lua", "behaviours/follow.lua", "modutil.lua", "components/playercontroller.lua", "entityscript.lua", "bufferedaction.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "prefabs/iceskater_fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# locomotor

## 快速判断

- 职责与适用：移动速度、目的地／寻路与动作衔接；选择行为由 Brain／控制器负责，动画／状态切换由 SG 配合，归属用 [[reference/components/follower]]。[移动器目的地](../../../raw/current/scripts/components/locomotor.lua#L1102-L1109) [通用移动状态切换](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407)
- 优先使用：独立效果用 SetExternalSpeedMultiplier／配对移除；装备才生效的属性优先 [[reference/components/equippable#关键接口]]，不重复维护穿脱倍率。[独立倍率](../../../raw/current/scripts/components/locomotor.lua#L506-L528) [装备倍率消费](../../../raw/current/scripts/components/locomotor.lua#L179-L205)
- 来源倍率相乘，同 source／key 替换，source 移除自动撤销。[来源倍率](../../../raw/current/scripts/components/locomotor.lua#L496-L524)
- 玩家走近实体时，动作先由移动器持有。抵达后先发通知，再尝试交给玩家实体。中途调用 `Stop()` 会清目的地，缓冲需另查。[停步](../../../raw/current/scripts/components/locomotor.lua#L1211-L1234) [抵达交接](../../../raw/current/scripts/components/locomotor.lua#L1614-L1642)
- 修改边界：本例服务端权威配置；locomotor 在玩家客户端也可存在并用于预测，不能套“所有 components 都只在服务端”。玩家模式／组件重建另核验。[构造时按端分流](../../../raw/current/scripts/components/locomotor.lua#L267-L294) [玩家挂载预测组件](../../../raw/current/scripts/prefabs/player_common.lua#L877-L908)

## 关键接口

| 接口／字段 | 参数或返回 | 条件、作用与证据 |
|---|---|---|
| `walkspeed`／`runspeed`／`GetWalkSpeed()`／`GetRunSpeed()` | 基础数值／结算数值 | 结算含外部、装备或骑乘、地皮与 throttle；直接改基速会被目标模式切换覆盖。[骑乘基速](../../../raw/current/scripts/components/locomotor.lua#L92-L100) [主模拟倍率结算](../../../raw/current/scripts/components/locomotor.lua#L179-L205) [实际速度接口](../../../raw/current/scripts/components/locomotor.lua#L605-L611) [猪人恢复普通形态时重设基速](../../../raw/current/scripts/prefabs/pigman.lua#L338-L352) |
| `SetExternalSpeedMultiplier(source, key, mult)` | source 为实体；唯一 key；数值倍率 | 同来源键替换，各来源／键相乘；nil key 忽略，nil／1 倍率移除；source 要支持事件监听。[倍率相乘](../../../raw/current/scripts/components/locomotor.lua#L496-L504) [写入与监听](../../../raw/current/scripts/components/locomotor.lua#L506-L528) |
| `RemoveExternalSpeedMultiplier(source, key?)` | 原实体与键 | 有 key 只移除该项，省略移整个来源；GetExternalSpeedMultiplier 无项返回 1。[移除来源或键](../../../raw/current/scripts/components/locomotor.lua#L531-L547) [读取倍率](../../../raw/current/scripts/components/locomotor.lua#L550-L562) |
| `GoToEntity(target, action?, run?)`／`GoToPoint(pt, action?, run?, overridedest?)` | 实体／位置、可选 BufferedAction、跑步标志 | 设目的地与移动意图，通常 FindPath，directdrive 分支直接驱动；不保证立即到达或路径可达。[实体目的地](../../../raw/current/scripts/components/locomotor.lua#L1102-L1157) [点目的地](../../../raw/current/scripts/components/locomotor.lua#L1160-L1196) |
| `SetReachDestinationCallback(fn)` | `(inst)` 单槽 | 抵达先发 `onreachdestination`，再调用此回调，之后才尝试提交动作。[回调登记](../../../raw/current/scripts/components/locomotor.lua#L898-L900) [抵达顺序](../../../raw/current/scripts/components/locomotor.lua#L1614-L1638) |
| `Stop()`／`Clear()` | 常用无参调用 | `Stop()` 清目的地、路径与移动意图，保留移动器缓冲。`Clear()` 清目的地、抵达回调、移动意图及移动器缓冲。取消此处整项移动意图可用 `Stop()` 重置路径，再用 `Clear()` 清除缓冲。两者都不负责清漂移向量。[Stop](../../../raw/current/scripts/components/locomotor.lua#L1211-L1234) [Clear](../../../raw/current/scripts/components/locomotor.lua#L875-L883) |
| `SetDriftVelXZ(vx, vz)` / `IsDrifting()` / `ClearDriftVel()` | 世界水平速度 / 布尔值 / 清除 | `driftx ~= nil` 即漂移。设值时若移动器未在更新，立即换算到本地速度。漂移中 `StopMoving()` 仍把 `isrunning` 设为假，但保留换算后的速度，预测客户端还置 `predict_drift`。清漂移时移除向量与该标志，未在更新才顺带停移。[停移分流](../../../raw/current/scripts/components/locomotor.lua#L474-L492) [设置、查询和清除](../../../raw/current/scripts/components/locomotor.lua#L721-L755) |
| `SetMotorSpeed(speed)` | 请求速度 | 横移优先。非远程预测的漂移会按请求速度与前向分量的方向和大小调整本地 X，保留侧向 Z。远程预测有漂移方向或本身漂移时，可按外部预测点距离和上报间隔限制速度，沿指向该点的向量驱动。两者都未接管时才直接写 `(speed, 0, 0)`。[速度分流](../../../raw/current/scripts/components/locomotor.lua#L778-L852) |
| `inst:ClearBufferedAction()` | 无参 | 对当前实体缓冲调用 `Fail()` 后清该字段。移动器缓冲有自己的清理入口。[实体清理](../../../raw/current/scripts/entityscript.lua#L1596-L1603) |

### 移动与动作边界

原猪人先构造 locomotor，再设 SGpig／Brain；SG 的 locomote handler 根据移动／跑步意图与当前状态切换 walk／run。Follow 行为更新目标位置后发 GoToPoint，已有高优先级行为可覆盖意图；只调 GoToPoint 不补全新生物的 Physics、SG 或行为树。[构造移动器](../../../raw/current/scripts/prefabs/pigman.lua#L825-L827) [普通猪人装配调用](../../../raw/current/scripts/prefabs/pigman.lua#L925-L943) [普通猪人 Brain 与 SG](../../../raw/current/scripts/prefabs/pigman.lua#L338-L343) [SGpig 的移动事件](../../../raw/current/scripts/stategraphs/SGpig.lua#L39-L59) [Follow 发出移动](../../../raw/current/scripts/behaviours/follow.lua#L131-L155)

### 玩家走近实体时的缓冲交接

用存活、未骑乘、空闲且动作未被阻断的普通玩家左键点陆地火坑为例。鼠标拿着自己的干木头并选中 `ADDFUEL`，点击时发起端与火坑的距离大于下述抵达阈值，途中没有方向键或拖地输入。鼠标动作通过控制器门禁后，房主本地经 `locomotor:PushAction()` 的起始检查才走 `GoToEntity()`。能进入 `CanLocomote()` 分支的预测客户端经 `locomotor:PreviewAction()` 走实体分支。远端带动作编号的请求通过主模拟重选和控制器检查后才由主模拟调用 `PushAction()`。关闭预测时，在主模拟观察这段交接。请求和添料结果见 [[reference/mechanisms/player-actions/addfuel#房主远端预测与主模拟重选|添燃料的输入与重选]]。[控制器有效性门禁](../../../raw/current/scripts/components/playercontroller.lua#L4621-L4647) [控制器分流](../../../raw/current/scripts/components/playercontroller.lua#L4692-L4706) [服务端重选匹配](../../../raw/current/scripts/components/playercontroller.lua#L5006-L5025) [主模拟走向实体](../../../raw/current/scripts/components/locomotor.lua#L1066-L1080) [预测走向实体](../../../raw/current/scripts/components/locomotor.lua#L961-L979)

走近阶段，`GoToEntity()` 把目标放进 `locomotor.dest`，动作放进 `locomotor.bufferedaction`。接手后，玩家实体和状态图读 `inst.bufferedaction`。调试时分开看两处，`inst:GetBufferedAction()` 优先返回实体缓冲，空时才读移动器缓冲。开着预测的远端与主模拟各自持有动作，排障时应在同一端跟踪对象身份。[设置目的地与移动缓冲](../../../raw/current/scripts/components/locomotor.lua#L1102-L1109) [实体与状态图](../../../raw/current/scripts/entityscript.lua#L1676-L1683) [读取顺序](../../../raw/current/scripts/entityscript.lua#L1722-L1724)

火坑添料的 `arrive_dist` 取 `ARRIVE_STEP` 加玩家与火坑的物理半径。更新先检查玩家实体是否有效。有目的地时，目的地或动作失效，以及 `health` 组件判定玩家已死亡，都会清掉移动缓冲并提前返回。检查到达时比较水平距离平方与 `arrive_dist²`。`dt > 0` 时，阈值还会取它与 `(GetRunSpeed() × dt × 0.5)²` 的较大者。设置目的地时若状态图没有 `moving` 状态标签，会立即用 `dt = 0` 检查一次。两端分别用当时的位置判断，主模拟收到请求时可能已经在阈值内。[添料动作定义](../../../raw/current/scripts/actions.lua#L379-L380) [实体到达距离](../../../raw/current/scripts/components/locomotor.lua#L1113-L1137) [即时抵达检查](../../../raw/current/scripts/components/locomotor.lua#L1149-L1157) [玩家实体有效性](../../../raw/current/scripts/components/locomotor.lua#L1544-L1556) [路上检查与距离](../../../raw/current/scripts/components/locomotor.lua#L1571-L1596)

| 情况 | 缓冲变化与排查入口 |
|---|---|
| 抵达时移动器有动作，且两槽对象不同 | 先发 `onreachdestination`、调用已有的抵达回调，再读取两个槽。移动器暂存自己的动作并直接置空该槽，把原对象交给主模拟实体的 `PushBufferedAction()` 或预测端实体的 `PreviewBufferedAction()`。收尾依次 `Stop()`、`Clear()`。只要收尾前未重新写回这个对象，移动器的这次清理就不会对它调用 `Fail()`。交给实体后仍可能因去重、主模拟起始检查或状态图拒绝而没有入态。添料的实际执行见 [[reference/mechanisms/player-actions/addfuel#两端的短动作各做什么]]。[通知、交接与收尾](../../../raw/current/scripts/components/locomotor.lua#L1614-L1642) [主模拟实体接手](../../../raw/current/scripts/entityscript.lua#L1642-L1683) [预测实体接手](../../../raw/current/scripts/entityscript.lua#L1605-L1624) |
| 抵达时两槽持有同一个动作对象 | 若抵达通知和回调后两槽仍指向同一对象，跳过再次提交，移动器仍执行 `Stop()`、`Clear()`。若收尾时槽未被回调改写，`Clear()` 对这个共享对象调用 `Fail()` 并置空移动器槽，实体字段保留原引用。移动器的清理只直接写自己的槽，`locomote` 或失败回调仍可能改动字段。[同对象门禁与收尾](../../../raw/current/scripts/components/locomotor.lua#L1623-L1642) [Stop 的事件](../../../raw/current/scripts/components/locomotor.lua#L1228-L1234) [Clear](../../../raw/current/scripts/components/locomotor.lua#L875-L883) [失败与写槽](../../../raw/current/scripts/components/locomotor.lua#L1198-L1209) |
| 主动清除 | `locomotor:Clear()` 经 `SetBufferedAction(nil)` 清移动器槽，`inst:ClearBufferedAction()` 清实体槽，两者各对所在槽的旧动作调用 `Fail()`。`Fail()` 运行该对象的失败回调并清空两组回调。监听 `actionfailed` 时应另查发事件的入口，例如主模拟移动器或实体的起始检查拒绝新动作时会显式发这个事件。[移动器清理](../../../raw/current/scripts/components/locomotor.lua#L875-L883) [实体清理](../../../raw/current/scripts/entityscript.lua#L1596-L1603) [失败回调](../../../raw/current/scripts/bufferedaction.lua#L104-L110) [移动器起始拒绝](../../../raw/current/scripts/components/locomotor.lua#L1018-L1025) [实体起始拒绝](../../../raw/current/scripts/entityscript.lua#L1652-L1661) |
| 替换前的鼠标去重 | 控制器的 `DoAction()` 按动作、目标和位置与当前动作比较。三项相同会提前返回。若旧动作已标记 `ispreviewing`，而实体和状态图都有 `idle`，则可继续。[控制器去重](../../../raw/current/scripts/components/playercontroller.lua#L4649-L4663) |
| 替换移动器缓冲 | 主模拟 `PushAction()` 先对新动作调用 `TestForStart()`。拒绝时发 `actionfailed` 并在 `Clear()` 前返回，通过后才清旧移动缓冲。预测 `PreviewAction()` 直接 `Clear()` 后再按动作分流，入口没有同一项 `TestForStart()`。单独调用 `SetBufferedAction()` 时，即使写回同一对象，也会先对已有动作调用 `Fail()`。[主模拟检查与清理](../../../raw/current/scripts/components/locomotor.lua#L1014-L1025) [预测清理](../../../raw/current/scripts/components/locomotor.lua#L902-L913) [移动器写槽](../../../raw/current/scripts/components/locomotor.lua#L1198-L1209) |
| 替换实体缓冲 | 实体接手时用动作、目标与用物比较，同项重入要看 `idle`。主模拟要求状态图有 `idle` 才放行同项，预测要求状态图和实体都有 `idle`。去重放行后，主模拟先对旧动作 `Fail()` 并清槽，再测新动作。预测在本例的普通状态图分支直接写入新动作，由状态图决定预演，返回假值时清槽。[主模拟接手](../../../raw/current/scripts/entityscript.lua#L1642-L1661) [预测接手](../../../raw/current/scripts/entityscript.lua#L1605-L1624) |
| 单独停步 | 路上单独调用 `locomotor:Stop()` 会撤掉目的地和路径并停止移动更新，方法本身保留两处动作字段并发出 `locomote`。软停步条件成立时由状态图接管物理停步，其余调用 `StopMoving()`，漂移时仍可滑行。仅靠这次调用，旧移动缓冲没有目的地可继续走近。玩家按方向键可能进入控制器主动清理的分支，那里先清实体缓冲，可移动时再清移动器缓冲。[Stop 实现](../../../raw/current/scripts/components/locomotor.lua#L1211-L1234) [更新的目的地门禁](../../../raw/current/scripts/components/locomotor.lua#L1571-L1576) [方向移动接管](../../../raw/current/scripts/components/playercontroller.lua#L4407-L4424) |

**对照地面普通斧头的 `PICKUP`。** 玩家手部及光标空着，范围内只有一把可见、可拾的斧头，初始距离在动作按钮搜索范围内且大于实际抵达阈值。`PICKUP` 在普通陆地的 `ExtraPickupRange` 为 0。选中同一把斧头后，鼠标走 `DoAction()` 去重，空格的 `DoActionButton()` 直接分流到移动器或发送请求。空格请求在主模拟复核通过也直接 `PushAction()`。两路通过入口检查后都走 `GoToEntity()`，沿用上面的抵达和两槽交接，两端的普通处理器都转入 `doshortaction`。主模拟进入 `GoToEntity()` 时若已在 `dt = 0` 的抵达阈值内且状态图无 `moving`，可即时走到交接分支。两种输入如何选中斧头及确认拾取见 [[reference/components/playercontroller#空格与鼠标左键拾取地面的普通斧头|空格与左键拾取斧头]]。[搜索及指定目标复核](../../../raw/current/scripts/components/playercontroller.lua#L2275-L2291) [本地空格分流](../../../raw/current/scripts/components/playercontroller.lua#L2296-L2319) [主模拟空格分流](../../../raw/current/scripts/components/playercontroller.lua#L2339-L2351) [原版动作](../../../raw/current/scripts/actions.lua#L367) [陆地附加距离](../../../raw/current/scripts/actions.lua#L154-L164) [主模拟拾取状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1197-L1205) [预测拾取状态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L489-L495)

## 典型接入

### 猪人移动乘一点二并保留原版行为

目标模组 `modmain.lua`；沿用 pigman 资源、Physics、Brain 和 SG。不覆盖 SetNormalPig 设置的 walk／run 基速，改独立来源倍率。[猪人物理与动画](../../../raw/current/scripts/prefabs/pigman.lua#L748-L767) [移动器初始化](../../../raw/current/scripts/prefabs/pigman.lua#L825-L827) [普通形态 Brain、SG 和基速](../../../raw/current/scripts/prefabs/pigman.lua#L338-L352) [Prefab 后置注册](../../../raw/current/scripts/modutil.lua#L593-L599)

```lua
AddPrefabPostInit("pigman", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    local locomotor = inst.components.locomotor
    if locomotor ~= nil then
        locomotor:SetExternalSpeedMultiplier(inst, "my_mod_pig_speed", 1.2)
    end
end)
```

source 使用当前猪人，key 改为目标模组唯一命名。1.2 是倍率，基础模式变化后仍乘此项；实际速度还受地皮／其他倍率，不改变跟随距离、攻击频率或行为优先级。只想招募后加速，应在归属变化中配对添加／移除，不能直接套成全猪人效果。[[reference/components/follower#关键接口]] [主模拟倍率结算](../../../raw/current/scripts/components/locomotor.lua#L179-L205) [写入倍率](../../../raw/current/scripts/components/locomotor.lua#L506-L528)

本例不自建存档，初始化重施；停用后新初始化不再添加。当前撤销用 `RemoveExternalSpeedMultiplier(inst, "my_mod_pig_speed")`；source 删除自动撤销，组件移除亦解除来源监听。重新创建组件时须由所属玩法重施，不能假设旧来源表自动保留。[来源移除回调](../../../raw/current/scripts/components/locomotor.lua#L513-L523) [手动移除倍率](../../../raw/current/scripts/components/locomotor.lua#L531-L547) [移除组件时解绑](../../../raw/current/scripts/components/locomotor.lua#L388-L398)

## 常见陷阱与限制

- **使用字符串 source 或重复造 key**：此机制监听 source 的 onremove，传实体；同键更新不会叠加，不同键会相乘，临时效果用稳定来源／键并配对移除。[来源监听及倍率更新](../../../raw/current/scripts/components/locomotor.lua#L496-L528)
- **滑冰时已有目标也可能改变。** `iceskater_fx` 开始滑冰时，若已有目的地和移动缓冲，`WALKTO` 的 `arrive_dist` 至少调到 2。其他动作若目标点既非陆地格、又无可见地面，且不满足有海洋世界的目标平台条件，会经 `SetBufferedAction(nil)` 清掉移动缓冲。与输入端禁止新候选分开排查。[起滑检查](../../../raw/current/scripts/prefabs/iceskater_fx.lua#L42-L68) [移动缓冲清理](../../../raw/current/scripts/components/locomotor.lua#L1198-L1209)
- **远端朝向与速度可分离。** 更新目的地朝向时若有 `remote_predict_drift_dir`，会绕开该处路径点推进和倒退转向，可转向时直接取这个方向。`locomote` 的 `{ dir = facedir }` 仍要求开启方向传递且有方向。`UsePredictDriftDir` 写 `predict_drift_dir`，并非单独触发 `DriftFacing` 的开关。[目标朝向](../../../raw/current/scripts/components/locomotor.lua#L1686-L1748) [事件数据](../../../raw/current/scripts/components/locomotor.lua#L1779-L1781) [发包分支](../../../raw/current/scripts/components/playercontroller.lua#L3971-L3983)
- **停步后还读到待执行动作**。观察 `locomotor.dest` 和两处缓冲，再确认应清理哪一处。排查主动清除时跟踪旧动作的 `Fail()` 回调，遇到新动作起始检查拒绝时查 `actionfailed`。见[玩家走近实体时的缓冲交接](#玩家走近实体时的缓冲交接)。
- **服务端加速直接推广为玩家预测已正确**：玩家通过 classified／客户端分支获取速度，predict multiplier 是另一入口；本页猪人案例不证明骑乘、幽灵或玩家预测／重建正确。[Classified 速度字段](../../../raw/current/scripts/components/locomotor.lua#L68-L78) [客户端速度倍率](../../../raw/current/scripts/components/locomotor.lua#L208-L233) [预测专用倍率](../../../raw/current/scripts/components/locomotor.lua#L564-L569)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。漂移时 StopMoving 保留水平速度。起滑可能增大 WALKTO 抵达距离或清其他移动缓冲。普通猪人跟随不传第六参，独立倍率和陆地动作交接仍适用。仅静态核对，未实机测试。
- 原整页基线为 Steam build 26474873，覆盖速度倍率、移动与动作接口和猪人加速案例。按 Steam build 26797476 定向复核未骑乘玩家给陆地火坑添料、空格和左键拾取地面斧头的缓冲交接，并核对原速度倍率和猪人装配的源码引用。
- 未覆盖路径算法、手柄、平台与跳船、骑乘、幽灵及预测组件重建、攻击专用抵达门禁和网络延迟。
- 未运行游戏。猪人移动、玩家动作交接及多人环境的表现待实测。

## 相关链接

- [[reference/components/follower#生命周期与实际跟随|归属与实际跟随]]
- [[reference/components/equippable#典型接入|手杖装备加速]]
- [[reference/components/debuff#三十秒加速效果并成对撤销|限时来源加速]]
- [[reference/components/platformhopdelay|船平台起跳延迟]]
