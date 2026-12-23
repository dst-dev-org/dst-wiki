---
title: 自定义右键动作与双端玩家状态图
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 给场景里的木头增加右键清点动作，远端预测入态发请求，主模拟到执行帧复查玩家权限和目标再报数。
aliases: [自定义右键动作, 动作有提示不执行, 新增玩家动作状态, 双端状态图预测, 动作被打断, custom-actions-and-sg]
tags: [cookbook, modding, actions, state-machine, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modindex.lua
  - networking.lua
  - modutil.lua
  - actions.lua
  - stringutil.lua
  - componentactions.lua
  - bufferedaction.lua
  - networkclientrpc.lua
  - entityscript.lua
  - stategraph.lua
  - constants.lua
  - simutil.lua
  - prefabs/log.lua
  - prefabs/player_common.lua
  - prefabs/player_classified.lua
  - prefabs/woodie.lua
  - components/playeractionpicker.lua
  - components/playercontroller.lua
  - components/locomotor.lua
  - components/health.lua
  - components/rider.lua
  - components/inventoryitem.lua
  - components/stackable.lua
  - components/talker.lua
  - stategraphs/SGwilson.lua
  - stategraphs/SGwilson_client.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 自定义右键动作与双端玩家状态图

## 适用条件

在已有 DST 世界模组里，让普通玩家空手右键地上的木头，做一次俯身动作并尝试说出**执行时**的堆叠数量。动作不拾取、不消耗。适合需要独立动画时序、可能在结算前被打断的操作。只想沿用原版时序时，见下方复用方案。[木头译名](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557) [网络实体和主模拟组件](../../raw/current/scripts/prefabs/log.lua#L19-L60)

测试时用存活、未变身、未骑乘、可检查物品的普通角色，光标和手部都留空，目标放在光照充足的陆地。光标持物会改走用物分支，手持装备已提供候选时也可能跳过场景收集。优先级只影响进入同一列表的动作。[选取分支](../../raw/current/scripts/components/playeractionpicker.lua#L516-L553) [可见性和取首项](../../raw/current/scripts/components/playeractionpicker.lua#L625-L659)

## 最小 demo

### 两端加载

保留已有 `modinfo.lua` 的其他元信息，设好下面两项。两端的模组名、版本、代码及登记顺序保持一致。服务端和远端都要登记动作、组件候选和两张图，不能在顶层按 `TheWorld.ismastersim` 提前返回。[运行端互斥检查](../../raw/current/scripts/modindex.lua#L684-L685) [版本匹配](../../raw/current/scripts/networking.lua#L411-L430) [动作编号](../../raw/current/scripts/modutil.lua#L455-L475) [组件编号](../../raw/current/scripts/componentactions.lua#L3179-L3190)

```lua
client_only_mod = false
all_clients_require_mod = true
```

### 动作、候选与两个状态

将下段放在 `modmain.lua` 顶层，只加载一次。若本模组已为 `("SCENE", "inventoryitem")` 调用 `AddComponentAction`，把清点分支并入原回调。同一模组重复登记相同的 `(actiontype, component)` 会覆盖先前回调并更新组件编号。[登记写入](../../raw/current/scripts/componentactions.lua#L3179-L3190) 见 [[reference/api/actions/add-component-action#常见陷阱与限制|重复登记的影响]]。替换 `MY_MOD_`、`my_mod_` 前缀及提示文案。使用普通玩家已有的 `pickup`、`pickup_pst` 和预测用 `pickup_lag`，不需要增加资源或 Prefab。`Add*` 用运行时环境的函数，类、常量和全局对象通过 `GLOBAL.` 取。[加载顺序](../../raw/current/scripts/main.lua#L206-L217) [加载模组](../../raw/current/scripts/main.lua#L399) [环境注入](../../raw/current/scripts/mods.lua#L289-L317) [运行入口](../../raw/current/scripts/mods.lua#L539-L545) [主模拟动画](../../raw/current/scripts/stategraphs/SGwilson.lua#L8031-L8046) [预测动画](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3182)

```lua
local state_name = "my_mod_count_logs"

-- 候选只读两端可见的信息。允许查看的玩家才可以清点。
local function CanOffer(doer, target)
    return target ~= nil and target:IsValid() and target.prefab == "log"
        and not target:HasTag("INLIMBO")
        and doer ~= nil and doer:IsValid() and doer:HasTag("player")
        and not doer:HasTag("playerghost") and not doer:HasTag("wereplayer")
        and (doer.CanExamine == nil or doer:CanExamine())
end

local count = AddAction("MY_MOD_COUNT_LOGS", "清点", function(act)
    local doer, target = act.doer, act.target
    if not GLOBAL.TheWorld.ismastersim or not CanOffer(doer, target) then
        return false
    end

    local player = doer.components
    local item = target.components
    if player.health == nil or player.health:IsDead()
        or (player.rider ~= nil and player.rider:IsRiding())
        or player.talker == nil or item.stackable == nil
        or item.inventoryitem == nil or item.inventoryitem:IsHeld()
        or not doer:CanInteractWith(target) or not doer:IsNear(target, 3)
        or not GLOBAL.CanEntitySeeTarget(doer, target) then
        return false
    end

    local n = item.stackable:StackSize()
    GLOBAL.print("[my_mod_count_logs]", n)
    player.talker:Say("木头数量 " .. GLOBAL.tostring(n), nil, true)
    return true
end)
count.priority = 3
count.invalid_hold_action = true

AddComponentAction("SCENE", "inventoryitem", function(inst, doer, actions, right)
    if right and CanOffer(doer, inst) then
        GLOBAL.table.insert(actions, count)
    end
end)

local function Begin(inst, followup)
    inst.sg.statemem.pending = inst.bufferedaction
    inst.components.locomotor:Stop()
    inst.AnimState:PlayAnimation("pickup")
    inst.AnimState:PushAnimation(followup, false)
end

local function ClearPending(inst)
    local pending = inst.sg.statemem.pending
    if pending ~= nil and inst.bufferedaction == pending then
        inst:ClearBufferedAction()
    end
end

local server = GLOBAL.State{
    name = state_name,
    tags = { "doing", "busy" },
    onenter = function(inst)
        Begin(inst, "pickup_pst")
        inst.sg:SetTimeout(10 * GLOBAL.FRAMES)
    end,
    timeline = {
        GLOBAL.TimeEvent(6 * GLOBAL.FRAMES, function(inst)
            local pending = inst.sg.statemem.pending
            if pending ~= nil and pending.action == count
                and inst.bufferedaction == pending then
                inst:PerformBufferedAction()
            end
        end),
    },
    ontimeout = function(inst)
        inst.sg:GoToState("idle", true)
    end,
    onexit = ClearPending,
}

local function CancelPreview(inst)
    ClearPending(inst)
    inst.AnimState:PlayAnimation("pickup_pst")
    inst.sg:GoToState("idle", true)
end

local client = GLOBAL.State{
    name = state_name,
    tags = { "doing", "busy" },
    server_states = { state_name },
    onenter = function(inst)
        Begin(inst, "pickup_lag")
        inst:PerformPreviewBufferedAction()
        inst.sg:SetTimeout(2)
    end,
    onupdate = function(inst)
        if inst.sg:ServerStateMatches() then
            if inst.entity:FlattenMovementPrediction() then
                inst.sg:GoToState("idle", "noanim")
            end
        elseif inst.bufferedaction == nil then
            CancelPreview(inst)
        end
    end,
    ontimeout = CancelPreview,
}

local function Register(graph, state)
    local handler = GLOBAL.ActionHandler(count, state_name)
    AddStategraphState(graph, state)
    AddStategraphActionHandler(graph, handler)
    AddStategraphPostInit(graph, function(sg)
        if sg.states[state_name] ~= state or sg.actionhandlers[count] ~= handler then
            GLOBAL.print("[my_mod_count_logs] check registration", graph)
        end
    end)
end

Register("wilson", server)
Register("wilson_client", client)
```

### 从提示追到结算

1. `AddAction(id, str, fn)` 返回同一个登记对象。默认 `instant` 为假，提示按动作 ID 查文案。`AddComponentAction("SCENE", "inventoryitem", fn)` 的回调依次收目标、玩家、候选表和右键标记。清点的优先级设为 3，高于拾取 `PICKUP`（1）。若左右键首项都是拾取且用物相同，`DoGetMouseActions` 会清掉右键。`invalid_hold_action` 跳过控制器记录本次 `lastheldaction` 的分支。[定义与转交](../../raw/current/scripts/modutil.lua#L442-L480) [默认值](../../raw/current/scripts/actions.lua#L306-L316) [提示](../../raw/current/scripts/stringutil.lua#L331-L333) [排序和实参](../../raw/current/scripts/components/playeractionpicker.lua#L151-L195) [按住分支](../../raw/current/scripts/components/playercontroller.lua#L4684-L4693)

   **为什么设为 3？** 对普通可拾取的地面木头，空手且未按强制检查键时，左右键都可收集到拾取 `PICKUP`（1）。满足检查条件时，右键还有检查 `LOOKAT`（−3）。候选按优先级降序排，取通过过滤的首项。清点用默认值 0 会排在拾取之后，设为 1 则同分，比较器没有规定谁先。要让清点稳定排在这两项之前，优先级需大于 1。[左键入口](../../raw/current/scripts/components/playeractionpicker.lua#L445-L463) [检查条件](../../raw/current/scripts/componentactions.lua#L463-L475) [拾取条件](../../raw/current/scripts/componentactions.lua#L479-L488) [拾取优先级](../../raw/current/scripts/actions.lua#L367) [检查优先级](../../raw/current/scripts/actions.lua#L384)

   **为什么右键提示会消失？** `DoGetMouseActions` 分别取左右键首项。若两者是同一个动作对象，且用物 `invobject` 相同（用物是执行者自身时按 `nil` 比较），就清掉右键，不再取下一项。本例若两边都选中拾取，且都没有用物，就会触发去重。[场景传参](../../raw/current/scripts/components/playeractionpicker.lua#L182-L195) [缓冲字段](../../raw/current/scripts/bufferedaction.lua#L2-L7) [取首项与去重](../../raw/current/scripts/components/playeractionpicker.lua#L658-L676)

2. 主模拟挂组件后登记动作组件编号。远端从网络数组更新本地映射，再由 `CollectActions` 转发。不要在候选里要求客户端拥有服务端的 `stackable`。目标离场有 `INLIMBO` 标记，玩家有 `player` 标签。`CanExamine` 允许角色覆盖，例子沿用原版检查的可选调用。[挂载](../../raw/current/scripts/entityscript.lua#L653-L665) [写入](../../raw/current/scripts/componentactions.lua#L3200-L3211) [接收](../../raw/current/scripts/entityscript.lua#L189-L203) [更新](../../raw/current/scripts/entityscript.lua#L96-L98) [转发](../../raw/current/scripts/componentactions.lua#L3257-L3267) [离场](../../raw/current/scripts/entityscript.lua#L348-L352) [玩家](../../raw/current/scripts/prefabs/player_common.lua#L2453) [变身](../../raw/current/scripts/prefabs/woodie.lua#L1062) [检查门禁](../../raw/current/scripts/componentactions.lua#L463-L467)
3. `SGwilson` 和 `SGwilson_client` 是加载名，登记键取图定义的 `wilson` 和 `wilson_client`。处理器以动作对象为键，字符串目标交给 `ActionHandler`。两张图分别合并处理器、事件和状态后才调 `AddStategraphPostInit` 的回调。这里只比对对象，能发现回调运行时已存在的覆盖，不能预见后续修改。[登记](../../raw/current/scripts/modutil.lua#L518-L533) [回调](../../raw/current/scripts/modutil.lua#L557-L562) [处理器](../../raw/current/scripts/stategraph.lua#L159-L170) [图构造](../../raw/current/scripts/stategraph.lua#L281-L323) [主图挂载](../../raw/current/scripts/prefabs/player_common.lua#L2883) [主图名](../../raw/current/scripts/stategraphs/SGwilson.lua#L29547) [预测条件](../../raw/current/scripts/prefabs/player_common.lua#L877-L909) [预测图名](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L9305)
4. 两端到达目标时分走提交或预演。预测端入态调用 `PerformPreviewBufferedAction`，控制器满足条件才调 `preview_cb` 发出带编号的右键请求。无预测且无 `pre_action_cb` 时，本例走 `non_preview_cb`。服务端检查请求参数后重选候选，匹配编号和模组名才交给 `DoAction`。[抵达](../../raw/current/scripts/components/locomotor.lua#L1623-L1638) [预演选态](../../raw/current/scripts/stategraph.lua#L405-L427) [转交](../../raw/current/scripts/entityscript.lua#L1620-L1639) [发送门禁](../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [无预测](../../raw/current/scripts/components/playercontroller.lua#L4605-L4615) [请求](../../raw/current/scripts/components/playercontroller.lua#L5132-L5154) [接收](../../raw/current/scripts/networkclientrpc.lua#L142-L157) [反查](../../raw/current/scripts/actions.lua#L281-L290) [重选](../../raw/current/scripts/components/playercontroller.lua#L5158-L5182)
5. 主模拟入态保存本次缓冲对象。`6 * FRAMES` 是状态时间轴的执行点，`10 * FRAMES` 是本例退出期限。`FRAMES` 为 1/30 秒。预测快进、打断或同次更新先超时换态都会影响实际执行，不能按点击后的墙钟时间验收。`PerformBufferedAction` 通过 `Do()` 校验后才调用动作函数。返回假值时走失败路径，清点不会改动木头。[开始](../../raw/current/scripts/entityscript.lua#L1657-L1682) [选态与快进](../../raw/current/scripts/stategraph.lua#L430-L449) [帧单位](../../raw/current/scripts/constants.lua#L16) [超时与时间轴](../../raw/current/scripts/stategraph.lua#L656-L703) [缓冲校验](../../raw/current/scripts/bufferedaction.lua#L22-L50) [执行和失败](../../raw/current/scripts/entityscript.lua#L1700-L1718)

## 按需求扩展

- **改成另一种可拾取物**。一起改候选、服务端复查和反馈。按 [[reference/api/actions/add-component-action#关键接口|场景和实参]] 选择宿主，按 [[reference/components/stackable#关键接口|堆叠读写]] 判断能否计数。若改为消耗，先完成所有门禁，自己处理后续失败的补偿。`Fail` 只调失败回调并清空回调表。[失败处理](../../raw/current/scripts/bufferedaction.lua#L104-L109)
- **沿用普通短动作**。去掉自建状态、检查回调和 `Register` 调用，两图各用 `AddStategraphActionHandler(图名, GLOBAL.ActionHandler(count, "doshortaction"))`。原版主图执行前会移除 `busy`，本例保留到退出。见 [[reference/api/actions/add-stategraph-action-handler#关键流程|处理器选态]] 和 [原版时间轴](../../raw/current/scripts/stategraphs/SGwilson.lua#L8049-L8073)。
- **换执行帧或等待时间**。让主图超时晚于执行点。客户端 `server_states` 填主图实际状态名，`SetTimeout(2)` 单位为秒。更名时同步两图与处理器。见 [[reference/api/actions/add-stategraph-definition-hooks#关键接口|状态字段]]、[匹配表构造](../../raw/current/scripts/stategraph.lua#L232-L242) 和 [原版预演退出](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3185-L3200)。

## 边界与验证

**匹配入态不代表清点成功。** 开预测时主模拟同步状态名，远端据此匹配，`FlattenMovementPrediction()` 为真才按 `"noanim"` 回空闲，让原版空闲状态接管预演缓冲的超时清理。未匹配且缓冲消失，或到达预演期限，则收尾回空闲。主图提前离开时，`ClearPending` 只清自己入场时保存的缓冲。换态会重建 `statemem`，普通空闲入口本身也会清缓冲。[状态名写入](../../raw/current/scripts/components/playercontroller.lua#L5982-L6007) [网络字段](../../raw/current/scripts/prefabs/player_classified.lua#L1611) [匹配](../../raw/current/scripts/stategraph.lua#L764-L766) [退出和换态](../../raw/current/scripts/stategraph.lua#L538-L551) [清缓冲](../../raw/current/scripts/entityscript.lua#L1596-L1600) [主图空闲](../../raw/current/scripts/stategraphs/SGwilson.lua#L4204-L4214) [客户端空闲](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1116-L1145) [延后清理](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1199-L1202)

**在隔离世界待测**。房主和远端各点一次，再让远端关闭预测重测。

1. 地面放一堆 3 个木头，右键清点，主模拟日志应记录 3，堆量不变。`Say` 可能因世界禁言等条件提前返回，已有讲话也可能被打断。这里成功表示读取数量并请求说话。[读取数量](../../raw/current/scripts/components/stackable.lua#L59-L60) [说话组件](../../raw/current/scripts/prefabs/player_common.lua#L2488) [说话条件](../../raw/current/scripts/components/talker.lua#L267-L295)
2. 在动作执行前让另一人拾走目标，检查没有报数且角色能恢复操作。目标失效或持有者变化可能在 `Do()` 内就被拒绝。进入回调后仍查持有、交互关系、水平距离严格小于 3 个世界单位、可见性、存活与骑乘。例子的权限是角色检查资格，不含私人物权规则。[持有](../../raw/current/scripts/components/inventoryitem.lua#L462-L463) [交互](../../raw/current/scripts/entityscript.lua#L1811-L1816) [距离](../../raw/current/scripts/entityscript.lua#L1433-L1440) [可见](../../raw/current/scripts/simutil.lua#L541-L557) [存活](../../raw/current/scripts/components/health.lua#L547-L548) [骑乘](../../raw/current/scripts/components/rider.lua#L246-L247)
3. 若只见动画，按 [[reference/api/actions/add-action#关键流程|编号、重选和执行]] 逐步定位。撤销时移除登记代码或停用模组，两端重启并重连。加载过的图会被缓存，不在运行中删改共享表。[图缓存](../../raw/current/scripts/entityscript.lua#L62-L72)

已按 Steam buildid 26797476 回核鼠标右键、两图装配、预演与主模拟执行、拒绝及退出路径。未运行游戏，未核验手柄、其他形态、动画资源实物或原生预测实现。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
