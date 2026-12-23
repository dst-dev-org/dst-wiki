---
title: 自定义生物与两阶段 Boss
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用猎犬动画组装陆地生物，主模拟选取玩家并追击，有目标且生命不高于一半时提高基础伤害，脱战还原伤害，死亡结算犬牙。
aliases: [自定义生物, 新增两阶段 Boss, 行为树追击, 仇恨与脱战重置, 怪物死亡掉落, creatures-and-bosses]
tags: [cookbook, modding, creature, ai, state-machine, loot, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modindex.lua
  - networking.lua
  - mainfunctions.lua
  - class.lua
  - prefabs.lua
  - prefabs/hound.lua
  - prefabs/deerclops.lua
  - prefabs/player_common.lua
  - prefabs/houndstooth.lua
  - prefabs/world.lua
  - entityscript.lua
  - standardcomponents.lua
  - simutil.lua
  - componentutil.lua
  - components/combat.lua
  - components/combat_replica.lua
  - components/health.lua
  - components/locomotor.lua
  - components/sleeper.lua
  - components/freezable.lua
  - components/lootdropper.lua
  - brain.lua
  - brains/houndbrain.lua
  - behaviourtree.lua
  - behaviours/chaseandattack.lua
  - behaviours/standstill.lua
  - stategraph.lua
  - stategraphs/commonstates.lua
  - stategraphs/SGhound.lua
  - consolecommands.lua
  - util.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 自定义生物与两阶段 Boss

## 适用条件

在已有 DST 世界模组中增加一只可在陆地生成的守卫。它等在原地，发现玩家后跑近攻击，失去目标就停在当前位置。保留剩余生命，半血或以下重新接敌时立即进入高伤害阶段。死亡时按固定表尝试掉落一颗犬牙。示例把选敌、决策、出招和结算拆开，适合分别替换索敌范围、追击策略、动画或阶段效果。[猎犬译名](../../raw/current/scripts/languages/chinese_s.po#L346745-L346747) [犬牙译名](../../raw/current/scripts/languages/chinese_s.po#L346765-L346767)

先在隔离世界白天、平坦陆地测试。只注册可生成的 Prefab，不接世界刷怪、巢穴、回家寻路、过海或多人专用血条。这里的 Boss 指有战斗阶段的独立生物，是否用巨型碰撞和 `epic` 标签另行选择。

## 最小 demo

### 两端加载

保留已有 `modinfo.lua` 的其他元信息，两端安装相同版本。将下面两项设为相应值。[互斥检查](../../raw/current/scripts/modindex.lua#L684-L685) [客户端匹配](../../raw/current/scripts/networking.lua#L411-L430)

```lua
client_only_mod = false
all_clients_require_mod = true
```

在 `modmain.lua` 顶层登记一次。已有 `PrefabFiles` 时只把文件名并入原数组。模组环境直接写 `PrefabFiles`，游戏全局从 `GLOBAL` 读取。统一替换各文件里的 `my_mod_`、`MY_MOD_` 与显示名。[环境](../../raw/current/scripts/mods.lua#L289-L291) [脚本路径和入口](../../raw/current/scripts/mods.lua#L527-L544) [文件登记](../../raw/current/scripts/mods.lua#L654-L679) [名称读取](../../raw/current/scripts/entityscript.lua#L840-L843)

```lua
PrefabFiles = { "my_mod_guard" }
GLOBAL.STRINGS.NAMES.MY_MOD_GUARD = "守卫"
```

### 建立宿主和战斗规则

保存为 `scripts/prefabs/my_mod_guard.lua`。后面两个模块由这个宿主加载，不列入 `PrefabFiles`。Prefab 文件返回 `Prefab(注册名, 构造函数, 资源, 依赖)`。这里沿用原版猎犬的 `hound` 动画库、`hound_ocean` 外观和 `hound_body` 碎冰挂点，仅取陆地动作。世界已列出冻结动画与碎冰依赖。[加载](../../raw/current/scripts/mainfunctions.lua#L171-L200) [参数](../../raw/current/scripts/prefabs.lua#L6-L12) [资源与模块](../../raw/current/scripts/main.lua#L215-L241) [猎犬动画](../../raw/current/scripts/prefabs/hound.lua#L3-L5) [默认工厂](../../raw/current/scripts/prefabs/hound.lua#L613-L624) [冻结](../../raw/current/scripts/prefabs/world.lua#L31) [碎冰](../../raw/current/scripts/prefabs/world.lua#L212) [犬牙](../../raw/current/scripts/prefabs/houndstooth.lua#L59)

```lua
require("stategraphs/commonstates")
local GuardBrain = require("brains/my_mod_guardbrain")
local assets = {
    Asset("ANIM", "anim/hound_basic.zip"),
    Asset("ANIM", "anim/hound_ocean.zip"),
}
local PLAYER = { "player" }

local function CanEngage(inst, target)
    local c = inst.components
    return target ~= nil and target:IsValid() and target:HasTag("player")
        and not inst:IsAsleep() and not c.health:IsDead()
        and not c.sleeper:IsAsleep() and not c.freezable:IsFrozen()
        and inst:IsNear(target, 14) and c.combat:CanTarget(target)
end

local function Retarget(inst)
    local combat = inst.components.combat
    if combat.target == nil then
        return FindEntity(inst, 8, function(candidate)
            return CanEngage(inst, candidate) and combat:ShouldAggro(candidate)
        end, PLAYER)
    end
end

local function RefreshPhase(inst)
    local c = inst.components
    local angry = c.combat.target ~= nil and not c.health:IsDead()
        and c.health:GetPercent() <= .5
    c.combat:SetDefaultDamage(angry and 30 or 15)
end

local function TargetChanged(inst)
    inst.components.locomotor:Stop()
    if inst.sg:HasStateTag("attack") or inst.sg:HasStateTag("moving") then
        inst.sg:GoToState("idle")
    end
    RefreshPhase(inst)
end

local function OnEntitySleep(inst)
    inst.components.combat:SetTarget(nil)
end

local function OnDeath(inst)
    if inst._my_mod_paid or not inst.components.health:IsDead() then
        return
    end
    inst._my_mod_paid = true
    inst:SetBrain(nil)
    local combat = inst.components.combat
    combat:SetRetargetFunction(nil, nil)
    combat:SetTarget(nil)
    inst.sg:GoToState("death")
    inst.components.lootdropper:DropLoot()
end

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddSoundEmitter()
    inst.entity:AddNetwork()
    MakeCharacterPhysics(inst, 10, .5)
    inst.Transform:SetFourFaced()
    inst.AnimState:SetBank("hound")
    inst.AnimState:SetBuild("hound_ocean")
    inst.AnimState:PlayAnimation("idle", true)
    inst:AddTag("monster")
    inst:AddTag("hostile")

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("locomotor").runspeed = 6
    inst:AddComponent("health"):SetMaxHealth(600)
    inst:AddComponent("sleeper")
    MakeMediumFreezableCharacter(inst, "hound_body")

    local loot = inst:AddComponent("lootdropper")
    loot.droprecipeloot = false
    loot:SetLoot({ "houndstooth" })

    local combat = inst:AddComponent("combat")
    combat:SetAttackPeriod(2)
    combat:SetRange(2, 3)
    combat:SetShouldAggroFn(CanEngage)
    combat:SetKeepTargetFunction(CanEngage)
    inst.my_mod_can_engage = CanEngage
    RefreshPhase(inst)

    inst:SetStateGraph("SGmy_mod_guard")
    inst:ListenForEvent("newcombattarget", TargetChanged)
    inst:ListenForEvent("droppedtarget", TargetChanged)
    inst:ListenForEvent("healthdelta", RefreshPhase)
    inst:ListenForEvent("death", OnDeath)
    inst.OnEntitySleep = OnEntitySleep
    combat:SetRetargetFunction(1, Retarget)
    inst:SetBrain(GuardBrain)
    return inst
end

return Prefab("my_mod_guard", fn, assets, { "houndstooth" })
```

两端都建立网络实体、物理、标签与动画。主模拟才装组件，先准备好移动和战斗能力再入初始状态，最后交给框架启动决策。组件构造返回实例。这里只在构造时设生命上限，反复调用 `SetMaxHealth` 还会重设当前生命。[猎犬分端](../../raw/current/scripts/prefabs/hound.lua#L463-L481) [分端返回与移动](../../raw/current/scripts/prefabs/hound.lua#L499-L524) [组件返回](../../raw/current/scripts/entityscript.lua#L653-L667) [设置生命](../../raw/current/scripts/components/health.lua#L504-L507) [实体监听](../../raw/current/scripts/entityscript.lua#L1214-L1228) [冻结助手](../../raw/current/scripts/standardcomponents.lua#L352-L358)

### 行为树选择追击或停步

保存为 `scripts/brains/my_mod_guardbrain.lua`。`SetBrain` 接受构造器，实体在实例化之后才写进 `self.inst`，在 `OnStart` 建树。两个行为模块加载后提供节点类。优先级节点按顺序尝试，追击没有目标时失败，后备节点停步。这里的 0.25 是优先级重评周期参数，独立于重新寻找目标的任务。[类构造](../../raw/current/scripts/class.lua#L175-L176) [原版导入](../../raw/current/scripts/brains/houndbrain.lua#L1-L12) [绑定](../../raw/current/scripts/entityscript.lua#L1129-L1142) [启动与更新](../../raw/current/scripts/brain.lua#L206-L235) [建树](../../raw/current/scripts/behaviourtree.lua#L12-L24) [重评参数](../../raw/current/scripts/behaviourtree.lua#L533-L538) [选择](../../raw/current/scripts/behaviourtree.lua#L582-L614) [停步](../../raw/current/scripts/behaviours/standstill.lua#L10-L28)

```lua
require("behaviours/chaseandattack")
require("behaviours/standstill")

local GuardBrain = Class(Brain, function(self)
    Brain._ctor(self)
end)

function GuardBrain:OnStart()
    self.bt = BT(self.inst, PriorityNode({
        ChaseAndAttack(self.inst, 10, 14),
        StandStill(self.inst),
    }, .25))
end

return GuardBrain
```

### 状态图控制出招帧

保存为 `scripts/stategraphs/SGmy_mod_guard.lua`，大小写与 `SetStateGraph` 一致。通用移动事件只选跑步，显式把待机动画改成 `idle`。攻击时序沿用猎犬的前摇与攻击队列，`longattack` 让追击节点暂跳过移动与起手尝试。普通受击不另设硬直。[模块路径](../../raw/current/scripts/entityscript.lua#L62-L72) [默认状态](../../raw/current/scripts/entityscript.lua#L1174-L1184) [状态图参数](../../raw/current/scripts/stategraph.lua#L274-L282) [移动与待机](../../raw/current/scripts/stategraphs/commonstates.lua#L388-L423) [跑步](../../raw/current/scripts/stategraphs/commonstates.lua#L578-L603) [猎犬攻击](../../raw/current/scripts/stategraphs/SGhound.lua#L221-L247) [追击分支](../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L101)

```lua
require("stategraphs/commonstates")

local function StillCurrent(inst, target)
    return inst.components.combat:TargetIs(target)
        and inst:my_mod_can_engage(target)
end

local events = {
    CommonHandlers.OnLocomote(true, false),
    CommonHandlers.OnSleep(),
    CommonHandlers.OnFreeze(),
    EventHandler("doattack", function(inst, data)
        local target = data and data.target
        if StillCurrent(inst, target) and inst.components.combat:CanAttack(target) then
            inst.sg:GoToState("attack", target)
        end
    end),
}

local states = {
    State {
        name = "attack",
        tags = { "busy", "attack", "longattack" },
        onenter = function(inst, target)
            inst.sg.statemem.target = target
            inst.components.locomotor:Stop()
            inst.components.combat:StartAttack()
            inst.AnimState:PlayAnimation("atk_pre")
            inst.AnimState:PushAnimation("atk", false)
        end,
        timeline = {
            FrameEvent(16, function(inst)
                local target = inst.sg.statemem.target
                if StillCurrent(inst, target) then
                    inst.components.combat:DoAttack(target)
                end
            end),
        },
        events = {
            EventHandler("animqueueover", function(inst)
                inst.sg:GoToState("idle")
            end),
        },
    },
    State {
        name = "death",
        tags = { "busy", "dead" },
        onenter = function(inst)
            inst.components.locomotor:Stop()
            RemovePhysicsColliders(inst)
            inst.AnimState:PlayAnimation("death")
        end,
    },
}
CommonStates.AddIdle(states, nil, "idle")
CommonStates.AddRunStates(states)
CommonStates.AddSleepStates(states)
CommonStates.AddFrozenStates(states)
return StateGraph("my_mod_guard", states, events, "idle")
```

### 从发现玩家到命中

1. **找敌**。实体活跃时按 1 秒周期尝试，首次有随机偏移。空目标时从半径 8 的结果中找首个符合条件的玩家。注意 `FindEntity` 把候选放在谓词首参，`SetKeepTargetFunction` 的首参却是守卫。返回候选后还要经过建议、有效性、仇恨与隐藏状态检查。[玩家标签](../../raw/current/scripts/prefabs/player_common.lua#L2453) [候选](../../raw/current/scripts/simutil.lua#L31-L38) [首次与周期](../../raw/current/scripts/components/combat.lua#L273-L283) [建议](../../raw/current/scripts/components/combat.lua#L232-L267) [可选目标](../../raw/current/scripts/components/combat_replica.lua#L292-L323) [仇恨](../../raw/current/scripts/components/combat.lua#L422-L447) [设目标](../../raw/current/scripts/components/combat.lua#L471-L478)
2. **追击与脱离**。保持目标需距离严格小于 14，组件会间歇复查。追击节点另有距离和超时判断，距离平方达到 14² 或有效追击计时超过 10 秒可放弃。攻击和未命中事件都会清掉追击计时起点，后续尝试失败可重新起计。脱战不封锁搜索，玩家仍在发现圈时可能很快再被选中。[距离](../../raw/current/scripts/entityscript.lua#L1439-L1440) [保持](../../raw/current/scripts/components/combat.lua#L315-L340) [计时重置](../../raw/current/scripts/behaviours/chaseandattack.lua#L13-L33) [追击与放弃](../../raw/current/scripts/behaviours/chaseandattack.lua#L55-L114) [丢弃](../../raw/current/scripts/components/combat.lua#L519-L532)
3. **出招**。`TryAttack` 通过条件后发 `doattack`，普通事件到 SG 可排队，入态前再查当前目标与攻击条件。`StartAttack` 开始 2 秒冷却。第 16 帧重验原目标，交给 `DoAttack` 判断能否命中。两段距离参数 2、3 分别用于起手和命中，本例计算时还加目标物理半径。不要在结算帧再套带忙碌和冷却判断的 `CanAttack`。[发起](../../raw/current/scripts/components/combat.lua#L829-L839) [派发](../../raw/current/scripts/entityscript.lua#L1312-L1334) [起手](../../raw/current/scripts/components/combat.lua#L763-L794) [冷却](../../raw/current/scripts/components/combat.lua#L118-L139) [范围](../../raw/current/scripts/components/combat.lua#L146-L148) [距离计算](../../raw/current/scripts/components/combat.lua#L1022-L1034) [帧换算](../../raw/current/scripts/stategraph.lua#L193-L194) [命中检查](../../raw/current/scripts/components/combat.lua#L1147-L1153)
4. **换目标与转阶段**。直接换目标时 `DropTarget(true)` 跳过 `droppedtarget`，随后的 `newcombattarget` 也要清旧追击。两条路径都停步并退出旧攻击，换态重建 `statemem` 和时间线，已开始的冷却保留。生命变化走 `healthdelta` 时同样重算基础伤害。只在新实体上独占这个基础字段，给已有生物加效果要另存原值并处理其他来源的修改。若前摇中越过半血，结算用当时的基础值，15 与 30 都不代表玩家最终扣血。[目标事件](../../raw/current/scripts/components/combat.lua#L366-L392) [停步](../../raw/current/scripts/components/locomotor.lua#L1211-L1233) [换态](../../raw/current/scripts/stategraph.lua#L550-L555) [新时间线](../../raw/current/scripts/stategraph.lua#L580-L591) [生命比例](../../raw/current/scripts/components/health.lua#L478-L479) [生命变化](../../raw/current/scripts/components/health.lua#L641-L643) [基础伤害](../../raw/current/scripts/components/combat.lua#L901-L902) [结算](../../raw/current/scripts/components/combat.lua#L1212-L1218)

## 按需求扩展

- **改成巨型 Boss**。在公共构造段用 `MakeGiantCharacterPhysics(inst, 1000, .5)` 替换原物理调用。两者参数都是实体、质量与胶囊半径。巨型组使用 `GIANTS`，掩码少了 `SMALLOBSTACLES`。外观缩放和 `inst:AddTag("epic")` 在原版另行设置，按需要分别接入。见 [普通碰撞](../../raw/current/scripts/standardcomponents.lua#L411-L425)、[巨型碰撞](../../raw/current/scripts/standardcomponents.lua#L453-L466)、[实际组合](../../raw/current/scripts/prefabs/deerclops.lua#L379-L391) 和 [[reference/prefabs/deerclops#组件与同步|巨兽组件接线]]。
- **巡逻或换招**。把后备停步节点换成巡逻逻辑前，先确定原点来源与追击优先级。见 [[reference/mechanisms/ai/houndbrain#常规树的优先级|猎犬分支]] 和 [[reference/components/locomotor#移动与动作边界|移动请求]]。更换动画要重核时长、结算帧和结束事件，见 [[reference/stategraphs/SGhound#攻击从尝试到结算|原版攻击状态]]。另做玩家触发的交互时见 [[cookbook/custom-actions-and-sg#从提示追到结算|玩家动作与预测]]。
- **改睡眠、冻结与奖励**。分别检查 [[reference/components/sleeper#生命周期|睡醒测试]]、[[reference/components/freezable#状态机受击与清理|冻结状态和清理]] 与 [[reference/components/lootdropper#关键接口|固定、概率和共享表]]。若加同名制作配方，留意 `droprecipeloot` 默认开启，示例主动关闭，避免在固定表之外返料。[默认值](../../raw/current/scripts/components/lootdropper.lua#L13-L14) [生成名单](../../raw/current/scripts/components/lootdropper.lua#L236-L249)

## 边界与验证

**控制与休眠**。本例沿用默认睡醒测试，地表入夜还要满足无目标、非忙碌等条件。睡眠和冻结成功后各自暂停 Brain、清空目标，通用 SG 接管表现。停脑时行为树递归停止，追击节点会撤下命中与未命中监听。[停脑](../../raw/current/scripts/brain.lua#L246-L257) [停树](../../raw/current/scripts/behaviourtree.lua#L33-L34) [逐节点停止](../../raw/current/scripts/behaviourtree.lua#L182-L189) `IsFrozen()` 包括解冻过渡，退出冻结相关状态时通用回调处理符号与循环声音。不同原因的暂停要分别解除，别在动画结束时强开 Brain。[自然睡眠](../../raw/current/scripts/components/sleeper.lua#L74-L100) [入睡](../../raw/current/scripts/components/sleeper.lua#L279-L306) [唤醒](../../raw/current/scripts/components/sleeper.lua#L323-L333) [冻结判断](../../raw/current/scripts/components/freezable.lua#L115-L116) [冻结与恢复](../../raw/current/scripts/components/freezable.lua#L248-L299) [事件](../../raw/current/scripts/stategraphs/commonstates.lua#L29-L58) [睡眠状态](../../raw/current/scripts/stategraphs/commonstates.lua#L1203-L1223) [解冻清理](../../raw/current/scripts/stategraphs/commonstates.lua#L1308-L1340) [暂停原因](../../raw/current/scripts/entityscript.lua#L1104-L1125)

实体休眠走 `OnEntitySleep`。本例先丢目标，框架停 Brain 并让 SG 休眠，组件取消寻敌任务，唤醒时按配置重排。存活读档沿用生命组件保存值，示例不另存仇恨、攻击帧或阶段标志，重新接敌时按血量判断。若外部直接写当前生命而没有发 `healthdelta`，要另行刷新阶段。[休眠](../../raw/current/scripts/mainfunctions.lua#L696-L719) [唤醒](../../raw/current/scripts/mainfunctions.lua#L738-L753) [寻敌任务](../../raw/current/scripts/components/combat.lua#L287-L305) [生命存取](../../raw/current/scripts/components/health.lua#L155-L179) [直接设值](../../raw/current/scripts/components/health.lua#L500-L501)

**死亡与清除**。生命从正值归零时先发世界事件，再发实体 `death`。由实体监听停脑、取消寻敌、清目标、切入死亡状态并调用一次 `DropLoot()`，不用动画结束再掉一遍。正质量实体保留地面碰撞。这个 SG 没有 `corpse` 状态，走默认淡出路径。掉物生成可能失败，节日还可能追加奖励。[死亡与淡出](../../raw/current/scripts/components/health.lua#L584-L603) [留尸条件](../../raw/current/scripts/componentutil.lua#L1472-L1474) [判断入口](../../raw/current/scripts/componentutil.lua#L1546-L1549) [碰撞](../../raw/current/scripts/standardcomponents.lua#L818-L827) [设置名单](../../raw/current/scripts/components/lootdropper.lua#L30-L34) [生成](../../raw/current/scripts/components/lootdropper.lua#L382-L401) [默认名单](../../raw/current/scripts/components/lootdropper.lua#L415-L416) [逐项掉落与节日分支](../../raw/current/scripts/components/lootdropper.lua#L443-L463)

**待执行验收**。在主机的服务端控制台执行 `c_spawn("my_mod_guard")`，确认 `c_sel()` 非空且 `prefab` 匹配后再操作。分别让主机与远端玩家靠近。[生成与选择](../../raw/current/scripts/consolecommands.lua#L208-L224) [生成条件](../../raw/current/scripts/util.lua#L20-L27) [选择查询](../../raw/current/scripts/consolecommands.lua#L299-L300)

1. 有目标时对守卫执行 `c_sel().components.health:SetPercent(.5)`，查 `c_sel().components.combat.defaultdamage` 为 30。改回 .6 应为 15。再降至半血，让所有玩家远离到保持圈外，检查目标清空、停步、基础值 15，接敌恢复 30。[比例入口](../../raw/current/scripts/components/health.lua#L551-L553)
2. 分开测试前摇中让守卫 `c_sel().components.sleeper:GoToSleep(3)` 或 `c_sel().components.freezable:Freeze(3)`，观察旧攻击的结算被取消、恢复后重新找敌。用 `c_sel().components.health:Kill()` 测死亡与犬牙，另生成一只直接 `c_sel():Remove()` 对比无死亡结算。别用 `c_remove` 代替后者，它会尝试击杀活体。[击杀](../../raw/current/scripts/components/health.lua#L529-L534) [命令分支](../../raw/current/scripts/consolecommands.lua#L1243-L1258)
3. 停用前备份存档，确认并移除各分片的测试实例，保存后停用并重启。直接移除时管理器清退 Brain 和 SG，实体撤监听并取消挂在自身的任务。新加的外部任务或全局登记要单独撤销。本例不支持热卸载。[管理器](../../raw/current/scripts/mainfunctions.lua#L527-L543) [实体清理](../../raw/current/scripts/entityscript.lua#L1738-L1754)

核验范围为 Steam buildid 26797476 的注册、原版资源声明、目标选择、追击、状态切换、阶段与掉落的 Lua 调用链。未核验原生寻路、动画包内容、网络显示时序和其他模组改写。未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
