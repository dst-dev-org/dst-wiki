---
title: "playercontroller"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "玩家输入枢纽组件：缓存并执行左右键与动作按钮动作，把本地输入转成预测 + RPC 发往主机重推导校验；本页聚焦动作按钮与鼠标主链路，移动/攻击/建造等系统只给流程索引。"
aliases: ["玩家控制器", "动作按钮", "playercontroller", "空格拾取"]
tags: [component, callback, network-sync]
size_class: complex
dst_build: "steam-buildid:27519578"
sources: ["components/playercontroller.lua", "prefabs/player_common.lua", "components/rider_replica.lua", "actions.lua", "prefabskins.lua", "networkclientrpc.lua", "components/inventory_replica.lua", "components/inventory.lua", "components/stackable.lua", "prefabs/flint.lua", "prefabs/axe.lua", "components/equippable.lua", "components/playeractionpicker.lua", "componentactions.lua", "entityscript.lua", "mods.lua", "modutil.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# playercontroller

## 快速判断

- 职责与适用：`inst == ThePlayer 或 TheWorld.ismastersim` 时与 [[reference/components/playeractionpicker]] 一起挂载（[player_common.lua:1019-1027](../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027)）；picker 只产出候选，本组件负责缓存（`self.LMBaction/RMBaction`）、执行（预测或直推 locomotor）与跨端发送/校验。候选生成规则见 playeractionpicker 页与 componentactions。
- 优先使用：接管动作按钮用 `actionbuttonoverride` 字段（[L2118-L2128](../../../raw/current/scripts/components/playercontroller.lua#L2118-L2128)，原版用例 [rider_replica.lua:143-146](../../../raw/current/scripts/components/rider_replica.lua#L143-L146)）；执行任意 BufferedAction 用 `DoAction(buffaction)`（[L4605-L4713](../../../raw/current/scripts/components/playercontroller.lua#L4605-L4713)）；查询当前鼠标动作用 `GetLeftMouseAction()/GetRightMouseAction()`（[L5390-L5396](../../../raw/current/scripts/components/playercontroller.lua#L5390-L5396)）。
- 重要副作用：`DoAction` 通过校验与去重后会清 `attack_buffer`，本地有目标时闪烁高亮，并可能尝试自动装备手上物品（`DoActionAutoEquip`，[L4715-L4741](../../../raw/current/scripts/components/playercontroller.lua#L4715-L4741)）；客户端发送还取决于调用方装入的 `preview_cb`／`non_preview_cb` 和相应分支。
- 修改边界：本组件同时存在于本地端与主机端同一玩家实体；`self.handler ~= nil` 表示本地输入端（仅 ThePlayer，[Activate](../../../raw/current/scripts/components/playercontroller.lua#L316-L349)），主机上的远程玩家走 `OnRemote*` 系列。改输入行为优先用 override 钩子或动作过滤栈（picker 页），不要整方法替换。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `GetActionButtonAction(force_target)` | `-> BufferedAction 或 nil` | 动作按钮（空格）主查询：门禁（远端按住中／`IsEnabled`／`IsBusy`／force_target 可见性）→ `actionbuttonoverride` → 默认链检查 `IsBlockingAllActions()` → 满手拦截 → 幽灵 HAUNT、捕虫网、gestalt 捕捉、月光静态捕捉、CATCH、UNPIN、复活尸体等专项 → 白名单 FindEntities（直接行走 3 否则 6）逐个 `GetPickupAction`（[L2105-L2294](../../../raw/current/scripts/components/playercontroller.lua#L2105-L2294)）。 |
| `GetPickupAction(self, target, tool)`（文件内 local） | `-> ACTION 或 nil` | 拾取优先级链：smolder→SMOTHER；`TOOLACTIONS` 标签对（目标 `k.."_workable"` + 工具 `k.."_tool"` → `ACTIONS[k]`）；陷阱/矿；inactive→ACTIVATE；可拾取→PICKUP（`HasItemSlots` 缓存 `replica.inventory:GetNumSlots() > 0`，判断主栏总格数，主模拟取 `maxslots`；目标有 `equippable` 副本也可通过该项）；pickable→PICK；harvestable/readyforharvest→HARVEST；unsaddler/brush 工具；corpse→REVIVE_CORPSE；sweeper 工具+sweepable→SWEEP。[动作分支](../../../raw/current/scripts/components/playercontroller.lua#L2016-L2078) [缓存槽数](../../../raw/current/scripts/components/playercontroller.lua#L31-L39) [副本槽数](../../../raw/current/scripts/components/inventory_replica.lua#L197-L203) [主模拟总格数](../../../raw/current/scripts/components/inventory.lua#L588-L590) |
| `DoActionButton()` | `-> nil` | 有 `placer` 时，允许建造且建造副本存在并空闲就走 `MakeRecipeAtPoint`，否则可调失败回调。无 `placer` 才调 `GetActionButtonAction()`。选到动作后，主机交给 `locomotor:PushAction`，无移动器的客户端先调可选 `pre_action_cb` 再调 `RemoteActionButton`。预测客户端须能移动，非 `WALKTO` 才在 `PreviewAction` 前挂 `preview_cb`（[L2296-L2337](../../../raw/current/scripts/components/playercontroller.lua#L2296-L2337)）。 |
| `RemoteActionButton(action, isreleased)` | `-> nil` | 客户端发送：`SendRPCToServer(RPC.ActionButton, actioncode, target, isreleased, noforce, mod_name)`，发送前写 `remote_controls[CONTROL_ACTION]`，有动作取 `BUTTON_REPEAT_COOLDOWN`，无动作取 `0`（[L2364-L2371](../../../raw/current/scripts/components/playercontroller.lua#L2364-L2371)）。 |
| `OnRemoteActionButton(actioncode, target, ...)` | 主机 RPC 入口 | `SetClientRequestedAction(actioncode, mod_name)` 后重跑 `GetActionButtonAction(target)`，**仅当重推导结果的 code＋mod_name 与客户端声明一致才执行**，`canforce` 时可强制目标点（[L2339-L2362](../../../raw/current/scripts/components/playercontroller.lua#L2339-L2362)；[SetClientRequestedAction](../../../raw/current/scripts/actions.lua#L281)）。 |
| `DoAction(buffaction, spellbook)` | `-> nil` | 通用执行：有效性（invobject/target/doer、busy，CASTAOE 可重铸例外）→ 去重（同 action+target+pos 通常返回，预演中且实体与状态图都空闲时例外）→ ATTACK retarget、高亮 → autoequip → 主机 PushAction／非预测客户端按有无 `pre_action_cb` 分流（无时发送早于校验，见下文）／预测 `PreviewAction`（[L4605-L4713](../../../raw/current/scripts/components/playercontroller.lua#L4605-L4713)）。 |
| `OnLeftClick(down)` / `OnRemoteLeftClick(...)` | 鼠标左键链 | 本地普通左键先看双击候选（picker `GetDoubleClickActions`），未选中才读 `GetLeftMouseAction()`。仍无动作时才查 `actionfilter(inst, ACTIONS.WALKTO)`，无过滤器或放行才构造兜底，拒绝则直接返回。已有动作跳过此次判断。若有地图目标则打开地图并返回。远端普通场景点击走 `RPC.LeftClick`（平台相对坐标，[GetPlatformRelativePosition](../../../raw/current/scripts/components/playercontroller.lua#L5038-L5045)）。主机：`DoGetMouseActions` 重推导后按 code+mod_name 匹配，接受 lmb/rmb/dblclick 与原版 `LOOKAT`／`WALKTO` 兜底，主机的两种兜底都不重复本地这次过滤（[L4743-L4957](../../../raw/current/scripts/components/playercontroller.lua#L4743-L4957)、[L4959-L5036](../../../raw/current/scripts/components/playercontroller.lua#L4959-L5036)）。 |
| `OnRightClick(down)` / `OnRemoteRightClick(...)` | 鼠标右键链 | 本地 `GetRightMouseAction()` 为空时可关闭制作栏或法术轮。若没有关掉界面，退回活动物品，尝试范围瞄准或蓄力，仍可能发无参按下通知。部署时可写预览旋转和落点。带编号的 `RPC.RightClick` 在主机只匹配重选出的右键动作，不套用左键兜底（[L5047-L5156](../../../raw/current/scripts/components/playercontroller.lua#L5047-L5156)、[L5158-L5189](../../../raw/current/scripts/components/playercontroller.lua#L5158-L5189)）。 |
| `LMBaction/RMBaction` 缓存 | BufferedAction 或 nil | 在 `OnUpdate` 的启用、本地、动作可见分支，鼠标模式刷新：`playeractionpicker:DoGetMouseActions()`（[L2829-L2842](../../../raw/current/scripts/components/playercontroller.lua#L2829-L2842)）；手柄模式置 nil 并改走控制器目标选择。 |
| `GetGroundUseAction(position, spellbook)` | `-> lmb, rmb` | 空地点击（手柄动作键与 `RPC.ControllerActionButtonPoint` 主机侧重推导用）：手物品 aoetargeting 校验 `CanCastAtPoint` 后取 picker `GetPointActions`，含 TERRAFORM_REMOVE 换 target 特例（[L5442-L5517](../../../raw/current/scripts/components/playercontroller.lua#L5442-L5517)；调用点 [L834](../../../raw/current/scripts/components/playercontroller.lua#L834)、[L1007](../../../raw/current/scripts/components/playercontroller.lua#L1007)）。 |
| `actionbuttonoverride(inst, force_target)` | 钩子字段 `-> buffaction, usedefault` | 回调先于阻断检查。返回非 `nil` 动作或 `usedefault` 为假值就直接结束。`nil, true` 回落默认链，若阻断则无动作。`rider_replica` 在骑乘时设置、下骑清除（[L2118-L2128](../../../raw/current/scripts/components/playercontroller.lua#L2118-L2128)、[rider_replica.lua:141-147](../../../raw/current/scripts/components/rider_replica.lua#L141-L147)）。 |
| `IsEnabled()/IsBusy()/CanLocomote()` | `-> bool[, bool]` | 开关由 `classified.iscontrollerenabled`＋HUD 焦点决定（第二返回值 ishudblocking 放行移动）；busy 主机看状态图、客户端还看 pauseprediction；CanLocomote 是预测执行门（[L494-L505](../../../raw/current/scripts/components/playercontroller.lua#L494-L505)、[L763-L780](../../../raw/current/scripts/components/playercontroller.lua#L763-L780)）。 |
| `client_forward_target` / `client_forward_action_target` 标签 | 实体字段／标签 | 动作按钮搜索与控制器交互目标把替身实体（茶铺柜台、残影 FX、全息图、高尔夫道具）前转到真实目标再判定（[L2259](../../../raw/current/scripts/components/playercontroller.lua#L2259)、[L2278](../../../raw/current/scripts/components/playercontroller.lua#L2278)、[L3483](../../../raw/current/scripts/components/playercontroller.lua#L3483)）；"动作按钮前进动作"实例见 [[reference/components/sweeper]]。 |

## 典型接入

### 空格与鼠标左键拾取地面的普通斧头

让存活且未骑乘的威尔逊保持空闲且未被 `playeractionpicker` 阻断动作，清空手部装备和光标物品。把一把普通斧头放在照明足够的地面，距离玩家少于 3，附近只留这一个可交互目标。每次将斧头放回原处后再换一种输入试一次。

- **本地选目标。** 没有建造预览时，`DoActionButton` 无参调用 `GetActionButtonAction()`。通过控制器的启用与忙碌检查后，若 `actionbuttonoverride` 接管，直接采用其返回值。默认链先检查全动作阻断，再查满手和动作状态。遇到 `IsFloaterHeld()`、未骑乘的 `IsHeavyLifting()` 或 `IsDoingOrWorking()` 为真时，搜索前即返回 `nil`。`IsDoingOrWorking` 无状态图时查实体，非主模拟有状态图且带 `autopredict` 时只查状态图，其余取二者任一。进入默认拾取搜索后，以玩家为中心，半径在 `directwalking` 时为 3，否则为 6，按搜索返回顺序取首个通过实体可见性、玩家视野检查且 `GetPickupAction` 给出动作的目标。因此光标停在空地上时，空格仍可选到身旁的斧头。鼠标悬停斧头时，picker 从该实体的 `SCENE` 候选取左键 `PICKUP`；单击读已缓存的左键动作。[查询、接管与阻断](../../../raw/current/scripts/components/playercontroller.lua#L2105-L2128) [动作状态分流](../../../raw/current/scripts/components/playercontroller.lua#L2080-L2088) [满手和状态检查](../../../raw/current/scripts/components/playercontroller.lua#L2130-L2143) [空格搜索](../../../raw/current/scripts/components/playercontroller.lua#L2275-L2290) [本地派发](../../../raw/current/scripts/components/playercontroller.lua#L2296-L2319) [鼠标缓存](../../../raw/current/scripts/components/playercontroller.lua#L2842) [单击读取](../../../raw/current/scripts/components/playercontroller.lua#L4843-L4854) [[reference/api/actions/add-action#非即时对照原版拾取何时结算|斧头的场景候选]]
- **远端发送。** `RPC.ActionButton` 的动作请求带 `PICKUP` 编号、缓冲动作的目标实体，以及释放、强制和模组相关的可选字段。客户端无 `locomotor` 时直接发送，有预测且 `CanLocomote()` 时装好 `preview_cb` 再调用 `PreviewAction`，由预演回调发出。若经 `RemoteBufferedAction`，须有 `classified` 且控制器启用，先向玩家派 `pre_remotebufferedaction`（直接传动作对象），再按需补报预测位置，最后执行回调。[预演发送顺序](../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836)客户端走到 `DoActionButton` 收尾时，若 `remote_controls[CONTROL_ACTION]` 仍为 `nil`，便发无参 `RemoteActionButton()`。这也涵盖没选到候选或 `CanLocomote()` 为假而未进入预演的情况。预测左键在注册预演回调和调用 `DoAction` 前，若 `remote_controls[CONTROL_PRIMARY]` 为 `nil`，先发无参 `RPC.LeftClick`；其预演回调发动作编号及点击当时已保存的坐标和悬停实体。主模拟启用控制器且由远端操作时，空格无参通知将 `remote_controls[CONTROL_ACTION]` 置 0。左键无参通知先清除战斗目标，再将 `remote_controls[CONTROL_PRIMARY]` 置 0 并返回。两路均从带动作编号的请求开始重算候选。空格抬起时若客户端仍有按键记录，会发送 `RPC.StopControl` 让主模拟清除该记录。[空格动作发送](../../../raw/current/scripts/components/playercontroller.lua#L2301-L2319) [空格按下通知](../../../raw/current/scripts/components/playercontroller.lua#L2333-L2336) [空格载荷](../../../raw/current/scripts/components/playercontroller.lua#L2364-L2370) [左键点击采样](../../../raw/current/scripts/components/playercontroller.lua#L4917-L4919) [左键通知与预演回调](../../../raw/current/scripts/components/playercontroller.lua#L4929-L4938) [左键执行入口](../../../raw/current/scripts/components/playercontroller.lua#L4944) [空格主模拟入口](../../../raw/current/scripts/components/playercontroller.lua#L2339-L2346) [左键主模拟入口](../../../raw/current/scripts/components/playercontroller.lua#L4959-L4971) [抬起空格](../../../raw/current/scripts/components/playercontroller.lua#L625-L628) [发送清除](../../../raw/current/scripts/components/playercontroller.lua#L563-L568) [主模拟清除](../../../raw/current/scripts/components/playercontroller.lua#L549-L553)
- **主模拟定向复核。** 空格请求带斧头实体时，`GetActionButtonAction(target)` 在未被覆盖回调接管的默认链上，用主模拟此刻的阻断与控制器状态、玩家到斧头的距离（`directwalking` 时至多 3，否则至多 6）、目标实体的 `IsVisible()`、`INLIMBO`／`NOCLICK` 标签和拾取资格复核这把斧头。重算出的 `code` 与 `mod_name` 匹配才把同一实体的缓冲动作交给移动器，复核失败则结束本次请求。左键先检查玩家到点击点的水平距离是否在 64 以内，再把请求的位置和实体交给 `DoGetMouseActions` 重算，匹配后走 `DoAction`。[空格目标门禁](../../../raw/current/scripts/components/playercontroller.lua#L2105-L2128) [空格距离计算入口](../../../raw/current/scripts/components/playercontroller.lua#L2142-L2143) [空格复核资格](../../../raw/current/scripts/components/playercontroller.lua#L2043-L2050) [指定目标分支](../../../raw/current/scripts/components/playercontroller.lua#L2287-L2291) [编号匹配](../../../raw/current/scripts/components/playercontroller.lua#L2339-L2351) [左键距离函数](../../../raw/current/scripts/networkclientrpc.lua#L43-L45) [左键坐标门禁](../../../raw/current/scripts/networkclientrpc.lua#L95-L107) [左键重算](../../../raw/current/scripts/components/playercontroller.lua#L4970-L4983) [左键匹配及派发](../../../raw/current/scripts/components/playercontroller.lua#L5006-L5025)
- **最终效果。** 两路通过选取并达到动作执行距离后，这一例都由主模拟在 `doshortaction` 第 6 帧尝试执行 `PICKUP`。普通斧头使用 `equippable` 的默认手槽。手槽为空且斧头允许装备时，`PICKUP.fn` 调用 `Equip`。以主模拟的手槽实际登记这把斧头为成功判据。动画已播放而斧头仍在原处时，先核对主模拟重算是否同意这次请求，再查执行帧与拾取校验。[斧头装备组件](../../../raw/current/scripts/prefabs/axe.lua#L103-L105) [默认手槽](../../../raw/current/scripts/components/equippable.lua#L29) [拾取装备分支](../../../raw/current/scripts/actions.lua#L936-L951) [装备槽写入](../../../raw/current/scripts/components/inventory.lua#L1364-L1366) [[reference/api/actions/add-action#非即时对照原版拾取何时结算|执行帧与装备结算]]

- **换成一块燧石。** 沿用上面的键鼠和玩家条件，使用一块刚生成且无原槽位记录的普通燧石（`flint`），玩家不带背包或其它容器。燧石可堆叠，拾取通过执行校验后走 `GiveItem`。主栏有兼容未满堆时优先并入，即使还有空格。并堆时主栏堆量增加 1，地面原实体被移除。没有这种堆时，若有可收纳的主栏空格，原实体进入空格。`PICKUP.fn` 在调用 `GiveItem` 后直接返回 `true`，以主栏槽位变化或堆量增加确认收纳。[燧石构造](../../../raw/current/scripts/prefabs/flint.lua#L47-L63) [拾取执行校验](../../../raw/current/scripts/actions.lua#L894-L928) [拾取副作用与返回](../../../raw/current/scripts/actions.lua#L934-L961) [分配前检查原槽](../../../raw/current/scripts/components/inventory.lua#L1060-L1095) [主栏叠放](../../../raw/current/scripts/components/inventory.lua#L837-L852) [可用空格](../../../raw/current/scripts/components/inventory.lua#L902-L908) [入栏与并堆](../../../raw/current/scripts/components/inventory.lua#L1140-L1151) [并堆移除与计数](../../../raw/current/scripts/components/stackable.lua#L159-L201)

### 让自定义动作进入右键/左键/动作按钮

- `modmain.lua` 接入片段。两端事先用 [[reference/api/actions/add-action|AddAction]] 同序登记 `MYLMB`、`MYRMB`，并接好动作执行所需的状态图。玩家有 `myuser`，场景目标挂 `mycomponent` 且有 `mytargetable`，两端均能看到标签和动作组件。主模拟动作 `fn` 仍须重验资格。本例限步行、无其他接管的场景。[环境与登记](../../../raw/current/scripts/mods.lua#L263-L292) [注入回调](../../../raw/current/scripts/mods.lua#L317-L319) [动作表和收集器](../../../raw/current/scripts/modutil.lua#L457-L481) [登记与同步](../../../raw/current/scripts/componentactions.lua#L3179-L3214) [场景收集](../../../raw/current/scripts/components/playeractionpicker.lua#L182-L195)

```lua
-- modmain.lua，放在两项动作登记之后
local ACTIONS = GLOBAL.ACTIONS
AddComponentAction("SCENE", "mycomponent", function(inst, doer, actions, right)
    if doer:HasTag("myuser") and inst:HasTag("mytargetable") then
        table.insert(actions, right and ACTIONS.MYRMB or ACTIONS.MYLMB)
    end
end)

-- 在控制器挂载后设置，已有接管时保留原逻辑。
AddComponentPostInit("playercontroller", function(controller)
    if controller.actionbuttonoverride ~= nil then
        return
    end
    controller.actionbuttonoverride = function(player, force_target)
        local picker = player.components.playeractionpicker
        if not picker or picker:IsBlockingAllActions() then
            return nil, false
        end
        if not player:HasTag("myuser") or controller:IsDoingOrWorking() then
            return nil, true
        end
        local radius = controller.directwalking and 3 or 6
        local function eligible(target)
            return target ~= player and target:IsValid() and target.entity:IsVisible()
                and target:HasTag("mytargetable")
                and not target:HasAnyTag("FX", "NOCLICK", "INLIMBO")
                and player:GetDistanceSqToInst(target) <= radius * radius
                and GLOBAL.CanEntitySeeTarget(player, target)
        end
        local target = force_target or GLOBAL.FindEntity(player, radius, eligible, { "mytargetable" })
        if target and eligible(target) then
            return picker:SortActionList({ ACTIONS.MYRMB }, target)[1], false
        end
        return nil, true
    end
end)
```

- `setowner` 可在玩家构造后才挂控制器，故按 [[reference/api/hooks/add-component-post-init|组件挂载]] 接入。骑乘仍会覆盖此字段，下骑清空，示例不会自动恢复。撤销示例可停用模组后重建测试角色。[所有权监听](../../../raw/current/scripts/prefabs/player_common.lua#L2480-L2482) [挂载](../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027) [后初始化登记](../../../raw/current/scripts/modutil.lua#L567-L573) [实例派发](../../../raw/current/scripts/entityscript.lua#L655-L667) [骑乘切换](../../../raw/current/scripts/components/rider_replica.lua#L139-L149)
- 空格直接行走时查 3，否则查 6。主模拟收到指定目标时也重查距离、标签和视野，未命中回落默认链。命中则经 picker 过滤，拒绝时不另选动作。对照两端 `code` 与 `mod_name`，再查 `canforce` 且未置 `noforce` 时的强制动作点。[按条件搜索](../../../raw/current/scripts/simutil.lua#L31-L42) [视野](../../../raw/current/scripts/simutil.lua#L552-L558) [距离平方](../../../raw/current/scripts/entityscript.lua#L1433-L1437) [过滤与包装](../../../raw/current/scripts/components/playeractionpicker.lua#L157-L180) [重算与强制](../../../raw/current/scripts/components/playercontroller.lua#L2339-L2351)

## 常见陷阱与限制

- **主机重推导是安全门**：`OnRemoteActionButton`/`OnRemoteLeftClick`/`OnRemoteRightClick` 对于模组动作，均要求重推导候选的 `action.code` 与 `mod_name` 匹配客户端声明，否则静默丢弃（源码里被注释的 print 是调试残留）。模组若在客户端改写了候选产出（如过滤栈）而主机没同步，动作会"点了没反应"。
- **鼠标缓存有刷新条件。** `GetLeftMouseAction()` 直接返回缓存。动作可见时，手柄路径会清空两键，动作隐藏时该分支跳过刷新。不要把缓存当作当前主模拟重算结果。[刷新条件](../../../raw/current/scripts/components/playercontroller.lua#L2829-L2842) [直接读取](../../../raw/current/scripts/components/playercontroller.lua#L5390-L5396)
- **去重与 busy 抑制**：`DoAction` 对同 action+target+pos 的重复 BufferedAction 直接返回（卡等待除外，[L4650-L4663](../../../raw/current/scripts/components/playercontroller.lua#L4650-L4663)）；busy 时仅 CASTAOE 可重铸例外（[L4628-L4641](../../../raw/current/scripts/components/playercontroller.lua#L4628-L4641)）。
- **自动装备白名单**：`DoActionAutoEquip` 对 DROP/STORE/EQUIP/GIVE/DEPLOY/CONSTRUCT 等一批动作豁免（[L4715-L4741](../../../raw/current/scripts/components/playercontroller.lua#L4715-L4741)）；给新动作配手持物品行为时核对是否需要加入豁免表。即使写了 `autoequipped = true`，主模拟 `EquipActionItem` 仍可能因全动作阻断而不装备。[手槽校验](../../../raw/current/scripts/components/inventory.lua#L2481-L2505)
- **非预测客户端双回调。** `locomotor == nil` 时，无 `pre_action_cb` 且有 `non_preview_cb` 会在有效性和忙碌检查前直接调用后者。两者都有时须走到后段，依次调用 `pre_action_cb(buffaction)`、`non_preview_cb()`。只写前者时 `DoAction` 不会代调，另查调用方是否手动触发。[前置发送](../../../raw/current/scripts/components/playercontroller.lua#L4605-L4615) [后置发送](../../../raw/current/scripts/components/playercontroller.lua#L4692-L4706)

## 未覆盖范围（流程索引）

以下行号对应 Steam build `27519578`，只给流程入口和与动作阻断直接相关的分支，未逐方法审校。

- **攻击链**：`ValidateAttackTarget`(L1757)、`GetAttackTarget`(L1800)、`DoAttackButton`(L1890)、`OnRemoteAttackButton`(L1944)、`attack_buffer` 结算（L2791-L2817）。[选敌](../../../raw/current/scripts/components/playercontroller.lua#L1800-L1808)在全动作阻断时直接返回。
- **建造放置**：`CancelPlacement`(L1526)、`StartBuildPlacementMode`(L1551)、placer 复原（L2820-L2826）。处理部署预览时，阻断会[取消部署影子并隐藏动作准星](../../../raw/current/scripts/components/playercontroller.lua#L2898-L2989)。
- **远端制作的皮肤参数**：Lua 入口传皮肤名。菜单制作按 `recipe.product`、地图放置按 `recipe.name` 从 `PREFAB_SKINS_IDS` 查序号，主机用相应的 `PREFAB_SKINS` 还原名称，再传给 Builder。Steam build `27075228` 在火坑列表首位插入 `firepit_advent`，原首项 `firepit_baker` 变为第 2 项，其余旧项序号也各加 1。Steam build `27519578` 保留上述火坑次序，另有旧组重排，如 [`hambat_nautical`](../../../raw/current/scripts/prefabskins.lua#L998-L1005) 从第 1 变第 3。缓存或直传数字的接入要用皮肤名重算，编码与解码两端须匹配。[客户端编码](../../../raw/current/scripts/components/playercontroller.lua#L5778-L5814)、[菜单解码](../../../raw/current/scripts/networkclientrpc.lua#L960-L972)、[地点解码](../../../raw/current/scripts/networkclientrpc.lua#L988-L1011)、[火坑列表](../../../raw/current/scripts/prefabskins.lua#L847-L862)、[按列表生成反查表](../../../raw/current/scripts/prefabskins.lua#L3083-L3088)。
- **手柄目标选择与动作键**：`DoControllerActionButton`(L797)、`DoControllerAltActionButton`(L1069)、`DoControllerAttackButton`(L1284)、目标更新（L3200-L3643）。阻断时[更新清空目标和锁定](../../../raw/current/scripts/components/playercontroller.lua#L3622-L3643)，[无目标时不空挥，仍可能发按下通知](../../../raw/current/scripts/components/playercontroller.lua#L1334-L1356)。
- **移动与预测**：`OnUpdate` 移动分流（L3037-L3077）、`DoPredictWalking`(L4060)、`DoDragWalking`(L4189)、`DoDirectWalking`(L4369)、双击冲刺 `DoDoubleTapDir`(L4245)、远端预测与停步（L3718-L4002），含 [[reference/mechanisms/player-actions/predicted-move-stop|漂移朝向与停步校正]]。
- **地图控制**：`PullUpMap`(L447)、`GetMapActions`(L5233)、`OnMapAction`(L5341)。
- **其余**：阻断时[瞄准](../../../raw/current/scripts/components/playercontroller.lua#L1613-L1621)与[蓄力尝试](../../../raw/current/scripts/components/playercontroller.lua#L1666-L1674)返回 `false`，[检查按钮](../../../raw/current/scripts/components/playercontroller.lua#L2373-L2382)不选动作，[命令轮盘](../../../raw/current/scripts/components/playercontroller.lua#L2489-L2497)直接返回。另查准星更新（L1733-L1745）、复活按钮（L2441-L2487）、相机控制 `DoCameraControl`(L4501)。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。动作键先调用覆盖再查默认阻断。示例随组件挂载并复核指定目标。左键仅在无候选时过滤 WALKTO，主模拟独立兜底。制作皮肤序号须按名重算。仅静态核对，未实机测试。
- Steam build `27075228` 复核火坑皮肤顺序、编号生成及两路制作 RPC，其他来源字节未变。未运行游戏。
- 2026-12-04，Steam build `26797476` 定点核对键鼠空手拾取普通斧头的两路候选、空按下通知、动作请求、主模拟重算与装备结算，以及单块普通燧石如何入主栏空格或并堆。未核验多个地面目标竞争时的实际搜索返回顺序或其它输入场景，未运行游戏。
- 2026-11-28，Steam build `26797476` 定点复核。定点核对制作两路 RPC 的皮肤名与序号转换、服务端反查及火坑索引变化。原动作按钮与鼠标主链证据字节一致，仍沿用此前审阅。远端制作未运行。 [复查记录](../../updates/build-26797476/index.md#wiki-沿用记录)。

- 源码审阅：2026-10-28，steam-buildid:26230496。本页为精选覆盖，未逐方法审校全部 5943 行：按该版区间 L1-460、491-660、760-780、1988-2360、2653-2900、4545-5130、5324-5560 通读约 1800 行并逐行核对引用锚点；挂载行（player_common.lua:1023-1027）、override 原版用例（rider_replica.lua:141-147）、`SetClientRequestedAction`（actions.lua:281）实读核对；与 [[reference/components/playeractionpicker]] 交叉引用的行号（2830/4913-4916/5103/5513）与该页已核验记录一致。未覆盖系统以当时清单为准。
- 结构检查：validate_page、validate_source_links --strict 通过（见批级记录）。
- 游戏运行：未运行；RPC 校验行为与预测链路未实测。

相关：[[reference/components/playeractionpicker]]、[[reference/components/sweeper]]、[[reference/components/locomotor]]
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
