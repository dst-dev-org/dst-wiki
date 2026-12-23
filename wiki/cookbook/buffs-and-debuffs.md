---
title: 自定义 Buff 与 Debuff 的施加、续期与撤销
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用进食事件施加独立的加速和减速效果，同键刷新计时，死亡时撤销，普通离线时只让加速随玩家会话保存。
aliases: [自定义 Buff, 自定义 Debuff, 限时移速倍率, 重复施加续期, 死亡清除效果, 重连保留增益, buffs-and-debuffs]
tags: [cookbook, modding, lifecycle, event, callback, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - mainfunctions.lua
  - networking.lua
  - prefabs.lua
  - entityscript.lua
  - componentutil.lua
  - scheduler.lua
  - prefabs/player_common.lua
  - prefabs/player_common_extensions.lua
  - prefabs/player_classified.lua
  - prefabs/foodbuffs.lua
  - prefabs/veggies.lua
  - components/eater.lua
  - components/health.lua
  - components/health_replica.lua
  - components/debuffable.lua
  - components/debuff.lua
  - components/timer.lua
  - components/locomotor.lua
  - components/playerspawner.lua
  - consolecommands.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 自定义 Buff 与 Debuff 的施加、续期与撤销

## 适用条件

给已有 DST 世界模组增加两种限时效果。选能吃浆果和烤浆果、具有 `locomotor` 和 `debuffable` 的普通玩家。为方便对照，下面把两种食物作为不同触发器。倍率、时长与离线策略都是示例设定。[玩家组件](../../raw/current/scripts/prefabs/player_common.lua#L2682-L2683) [进食与效果管理](../../raw/current/scripts/prefabs/player_common.lua#L2795-L2820) [两种物品的注册](../../raw/current/scripts/prefabs/veggies.lua#L1096-L1106) [译名](../../raw/current/scripts/languages/chinese_s.po#L342130-L342137)

| 玩家吃下 | 效果管理键与 Prefab 名 | 外部移速倍率 | 每次施加后的时长 | 普通离线处理 |
|---|---|---|---|---|
| 浆果 `berries` | `my_mod_haste` | 1.2 | 60 游戏秒 | 保留到玩家会话保存，恢复时用剩余时间 |
| 烤浆果 `berries_cooked` | `my_mod_slow` | 0.75 | 30 游戏秒 | 退场时先撤销，再保存会话 |

两者都用目标的 `debuffable` 登记、独立的 `debuff` 实体承载。重复同键只刷新时长，两键可以并存。死亡时两者都清除。示例不绘制 HUD 图标，也不为效果创建网络实体。[按键分派](../../raw/current/scripts/components/debuffable.lua#L95-L107) [原版隐藏效果](../../raw/current/scripts/prefabs/foodbuffs.lua#L182-L210)

## 最小 demo

### 两端加载，主模拟监听进食

已有 `modinfo.lua` 保留其他字段，确保两端启用相同版本。见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]] 和 [客户端启用](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

将以下代码合入 `modmain.lua` 顶层。保留原 `PrefabFiles`，在模组环境调用 `AddPlayerPostInit`。只在玩家创建后的回调里通过 `GLOBAL.TheWorld` 判断主模拟。替换 `my_mod_` 时同步修改文件名、键、字段和工厂返回值。[环境](../../raw/current/scripts/mods.lua#L283-L291) [追加文件](../../raw/current/scripts/mods.lua#L654-L663) [玩家过滤](../../raw/current/scripts/modutil.lua#L580-L590) [工厂后调用](../../raw/current/scripts/mainfunctions.lua#L387-L411)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_pace_effects"

local effects = {
    berries = "my_mod_haste",
    berries_cooked = "my_mod_slow",
}

local function OnEat(player, data)
    local food = data and data.food
    local key = food and effects[food.prefab]
    if key and player:IsValid() and player.components.locomotor
        and player.components.debuffable then
        player:AddDebuff(key, key)
    end
end

local function OnPlayerRemoved(player)
    player:RemoveEventCallback("oneat", OnEat)
    player:RemoveEventCallback("onremove", OnPlayerRemoved)
    player._my_mod_pace_bound = nil
end

AddPlayerPostInit(function(player)
    if not GLOBAL.TheWorld.ismastersim or player._my_mod_pace_bound then
        return
    end
    player._my_mod_pace_bound = true
    player:ListenForEvent("oneat", OnEat)
    player:ListenForEvent("onremove", OnPlayerRemoved)
end)
```

`eater:Eat` 通过偏好检查后，在进食者上发 `oneat`，载荷含 `food`、`feeder`，随后才调用食物的 `OnEaten` 并处理消耗。所以效果落在实际吃下去的玩家身上。这里不改食物的单回调，也不再扣一份物品。[进食门禁](../../raw/current/scripts/components/eater.lua#L198-L205) [事件顺序](../../raw/current/scripts/components/eater.lua#L270-L284)

### 两个效果共用一个工厂

新建 `scripts/prefabs/my_mod_pace_effects.lua`。文件在游戏环境中执行，返回两个 `Prefab`，无需美术或音频。`inst` 是本次效果，`target` 是玩家。每个效果实例各有一个计时器和一对监听目标的回调，两个实例可安全复用相同的计时器名和倍率键。[文件加载](../../raw/current/scripts/mainfunctions.lua#L188-L202) [原版父子关系与撤销](../../raw/current/scripts/prefabs/foodbuffs.lua#L150-L179) [计时器按名查找](../../raw/current/scripts/components/timer.lua#L27-L48) [倍率按来源和键登记](../../raw/current/scripts/components/locomotor.lua#L506-L527)

```lua
local EXPIRY = "my_mod_expiry"
local SPEED = "my_mod_pace"

local function Stop(inst)
    if inst:IsValid() then
        inst.components.debuff:Stop()
    end
end

local function OnTimerDone(inst, data)
    if data and data.name == EXPIRY then
        Stop(inst)
    end
end

local function OnDetached(inst, target)
    inst.components.timer:StopTimer(EXPIRY)
    inst:RemoveEventCallback("timerdone", OnTimerDone)
    if inst._my_mod_stop then
        inst:RemoveEventCallback("death", inst._my_mod_stop, target)
        inst:RemoveEventCallback("onremove", inst._my_mod_stop, target)
        inst._my_mod_stop = nil
    end
    local motor = target and target.components.locomotor
    if motor then
        motor:RemoveExternalSpeedMultiplier(inst, SPEED)
    end
    inst:Remove()
end

local function MakePace(name, mult, duration, keep)
    local function OnAttached(inst, target, followsymbol, followoffset, data, buffer)
        local motor = target.components.locomotor
        if not motor then
            inst:DoTaskInTime(0, Stop)
            return
        end
        inst.entity:SetParent(target.entity)
        inst.Transform:SetPosition(0, 0, 0)
        inst._my_mod_stop = function()
            Stop(inst)
        end
        inst:ListenForEvent("death", inst._my_mod_stop, target)
        inst:ListenForEvent("onremove", inst._my_mod_stop, target)
        motor:SetExternalSpeedMultiplier(inst, SPEED, mult)
    end

    local function OnExtended(inst, target, followsymbol, followoffset, data, buffer)
        local timer = inst.components.timer
        timer:StopTimer(EXPIRY)
        timer:StartTimer(EXPIRY, duration)
    end

    local function fn()
        local inst = CreateEntity()
        if not TheWorld.ismastersim then
            inst:DoTaskInTime(0, inst.Remove)
            return inst
        end

        inst.entity:AddTransform()
        inst.entity:Hide()
        inst:AddTag("CLASSIFIED")
        inst.persists = false

        inst:AddComponent("debuff")
        local effect = inst.components.debuff
        effect:SetAttachedFn(OnAttached)
        effect:SetExtendedFn(OnExtended)
        effect:SetDetachedFn(OnDetached)
        effect.keepondespawn = keep

        inst:AddComponent("timer")
        inst:ListenForEvent("timerdone", OnTimerDone)
        inst.components.timer:StartTimer(EXPIRY, duration)
        return inst
    end

    return Prefab(name, fn)
end

return MakePace("my_mod_haste", 1.2, 60, true),
    MakePace("my_mod_slow", 0.75, 30, false)
```

### 一次施加到一次撤销

1. **施加**。`player:AddDebuff(key, prefab)` 默认检查管理器启用状态以及死亡、幽灵状态。本例让两个参数取同一个字符串。实体入口返回 `true` 只说明通过门禁并调用了组件。需要确认实际结果时，查 `player:GetDebuff(key)` 和该来源的倍率。[实体入口](../../raw/current/scripts/entityscript.lua#L2143-L2162) [死亡判断](../../raw/current/scripts/componentutil.lua#L7-L20) [组件登记](../../raw/current/scripts/components/debuffable.lua#L72-L91)
2. **挂载**。新键先登记后调用 `OnAttached`。效果监听玩家的 `death` 和 `onremove`，回调首参会是事件源玩家，所以用闭包捕获效果。撤销时要交回原函数和原事件源。玩家缺少移动组件时，示例安排下一次调度停止，避免在登记通知尚未结束时同步删除。[回调参数](../../raw/current/scripts/components/debuff.lua#L35-L40) [监听](../../raw/current/scripts/entityscript.lua#L1214-L1229) [事件派发](../../raw/current/scripts/entityscript.lua#L1312-L1327) [调度](../../raw/current/scripts/scheduler.lua#L276-L285)
3. **续期**。同键命中旧对象时调用 `OnExtended`，即使传入另一种 Prefab 也不会替换。直接对已存在的计时器再次 `StartTimer` 只会打印提示并返回。本例先停再开，不叠加倍率，不重复挂监听。计时器到期先清掉自身记录，再向效果实体发 `timerdone`。[续期分支](../../raw/current/scripts/components/debuffable.lua#L95-L106) [参数](../../raw/current/scripts/components/debuff.lua#L53-L56) [计时与停止](../../raw/current/scripts/components/timer.lua#L31-L66)
4. **撤销**。到期或目标退出时，`Stop` 请求目标按键移除。主动驱散也用 `player:RemoveDebuff(key)`。管理器先删键并撤下对效果的移除监听，再通知并调用 `OnDetach`。组件清空 `name` 和 `target` 后才把旧目标传给 `OnDetached`，因此按回调入参撤销倍率，最后删除效果。[停止](../../raw/current/scripts/components/debuff.lua#L28-L31) [移除顺序](../../raw/current/scripts/components/debuffable.lua#L110-L123) [旧目标](../../raw/current/scripts/components/debuff.lua#L44-L50) [取消监听](../../raw/current/scripts/entityscript.lua#L1249-L1256) [移除实体](../../raw/current/scripts/entityscript.lua#L1747-L1754)

## 按需求扩展

- **换触发器或做互斥效果**。沿用 [[reference/components/eater#进食顺序与恢复|进食顺序]] 排查食物被拒的情况。若希望两种效果互斥，在新效果通过业务条件后先按键撤掉另一种，再申请新效果。旧效果移除和新效果生成分两步，需自行处理新效果生成失败。见 [[reference/components/debuffable#关键接口|管理键与返回值]]。
- **累计剩余时长**。将 `OnExtended` 的重开逻辑改为先取 `timer:GetTimeLeft(EXPIRY)`，存在时用 `SetTimeLeft` 写入剩余加增量并设上限，不存在时再启动。暂停中的计时器只改剩余值，若要继续走还需恢复。见 [[reference/components/timer#关键接口|计时器操作]] 和 [暂停分支](../../raw/current/scripts/components/timer.lua#L95-L113)。
- **换属性或增加跟随特效**。为每项修正保留对应的来源、键和撤销操作。新增任务和监听也要在撤销时成对取消。`followsymbol`、`followoffset` 是传入的定位参数，本例隐藏实体不显示跟随动画。见 [[reference/components/debuff#关键接口|效果回调与跟随参数]] 和 [[reference/components/locomotor#关键接口|速度倍率]]。

## 边界与验证

**多人移动**。本例由主模拟按来源相乘，两个效果同时存在时贡献 `1.2 × 0.75 = 0.9`。装备、地面等仍会另外参与计算。玩家存在 `player_classified` 时，外部倍率通过其网络字段传递，客户端读取并结合预测倍率。不要在客户端再施加一份。[来源乘积](../../raw/current/scripts/components/locomotor.lua#L496-L503) [写入](../../raw/current/scripts/components/locomotor.lua#L74-L77) [网络字段](../../raw/current/scripts/prefabs/player_classified.lua#L1614-L1618) [远端读取](../../raw/current/scripts/components/locomotor.lua#L155-L161) [服务端合算](../../raw/current/scripts/components/locomotor.lua#L179-L205)

**死亡和离线分开处理**。`keepondespawn` 只控制 `RemoveOnDespawn` 是否略过该效果。生命组件发出 `death` 时两个效果都请求停止。玩家的 `CommonPlayerDeath` 还会禁用管理器并移除全部效果，不能用 `Enable(false)` 只清本模组的键。[死亡事件](../../raw/current/scripts/components/health.lua#L584-L591) [玩家清理](../../raw/current/scripts/prefabs/player_common_extensions.lua#L632-L648) [禁用与退场的差异](../../raw/current/scripts/components/debuffable.lua#L28-L48)

| 路径 | 两个效果的去向 |
|---|---|
| 普通玩家离线 | 主模拟发 `ms_playerdespawn`，退场过程完成后调用玩家 `OnDespawn`。其中 `RemoveOnDespawn` 先撤减速，保留加速。会话有效且走保存分支时先序列化，再移除玩家。此时旧加速实例也会随玩家 `onremove` 停止，已保存的数据仍可恢复。[离线](../../raw/current/scripts/mainfunctions.lua#L1803-L1816) [监听](../../raw/current/scripts/components/playerspawner.lua#L211-L213) [退场回调](../../raw/current/scripts/components/playerspawner.lua#L134-L149) [清理](../../raw/current/scripts/prefabs/player_common.lua#L1417-L1435) [保存与移除](../../raw/current/scripts/components/playerspawner.lua#L81-L103) [会话条件](../../raw/current/scripts/networking.lua#L303-L318) |
| 玩家在线时保存 | 若未先调用退场清理，仍在管理器中的两个键都可写入。`persists = false` 让效果不作为独立世界实体保存，管理器却会主动对效果调用 `GetSaveRecord`，记录其计时器。[世界实体筛选](../../raw/current/scripts/mainfunctions.lua#L1117-L1120) [玩家保存](../../raw/current/scripts/mainfunctions.lua#L1202-L1208) [组件存档](../../raw/current/scripts/entityscript.lua#L1936-L1946) [管理器存档](../../raw/current/scripts/components/debuffable.lua#L126-L136) |
| 重连恢复已有会话 | 服务端恢复玩家组件。管理器只为缺失的键调用 `SpawnSaveRecord`，先构造效果，读入 `timer` 保存的剩余时间，再登记并执行 `OnAttached` 重挂倍率。不要在挂载回调重启倒计时，也别依赖首次传入的 `data`、`buffer`。本例没有按现实离线时长扣时，若实际调用 `LongUpdate(dt)`，计时器会另减 `dt`。[恢复入口](../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [逐组件读取](../../raw/current/scripts/entityscript.lua#L2000-L2015) [按键恢复](../../raw/current/scripts/components/debuffable.lua#L139-L149) [恢复效果数据](../../raw/current/scripts/mainfunctions.lua#L503-L509) [剩余时间](../../raw/current/scripts/components/timer.lua#L122-L148) |

**待执行验收**。在隔离世界分别用主机和远端角色测试，命令均在服务端执行。用 `c_listallplayers()` 按 `userid` 找到测试玩家的当前序号，代入 `c_select(AllPlayers[n])` 的 `n`。依次执行 `c_give("berries", 2, true)`、`c_give("berries_cooked", 1, true)`。两次都传 `dontselect = true`，避免改选食物。每次发放或查询前用 `print(c_sel() == ConsoleCommandPlayer(), ConsoleCommandPlayer().userid)` 核对选中的是同一测试玩家，若不符先重新选人。未选中玩家时会回退到 `ThePlayer` 或 `AllPlayers[1]`。[列表与选择](../../raw/current/scripts/consolecommands.lua#L291-L309) [控制台选人](../../raw/current/scripts/consolecommands.lua#L2-L4) [发放](../../raw/current/scripts/consolecommands.lua#L486-L505) [选中对象](../../raw/current/scripts/mainfunctions.lua#L672-L686)

1. 吃一份浆果，等数秒再吃第二份。查询 `ConsoleCommandPlayer():GetDebuff("my_mod_haste")`，确认同一对象的 `components.timer:GetTimeLeft("my_mod_expiry")` 回到接近 60。再吃烤浆果，检查两键并存。对返回的效果 `effect`，用 `player.components.locomotor:GetExternalSpeedMultiplier(effect, "my_mod_pace")` 分别检查来源。[查询倍率](../../raw/current/scripts/components/locomotor.lua#L549-L561)
2. 分别试自然到期、主动驱散、死亡和复活。检查对应键消失、该来源倍率回到 1，其他独立来源未被本例的逐键清理误删。直接删除效果时，管理器的 `onremove` 监听会清键，移动组件也会清理失效来源，但管理器不会经此调用 `OnDetached`。仍应走正常撤销路径。[外部移除](../../raw/current/scripts/components/debuffable.lua#L72-L85) [来源移除监听](../../raw/current/scripts/components/locomotor.lua#L513-L523) [移除倍率](../../raw/current/scripts/components/locomotor.lua#L531-L547)
3. 重新施加两个效果，趁尚有足够余量让远端玩家正常退场并重连。重连后重新执行 `c_listallplayers()`，按原 `userid` 选中新玩家实体，再查两个效果，不沿用旧序号、玩家或效果引用。核对只恢复加速，剩余时间按保存时的值继续。另用在线存档快照对比。停用前让受影响角色上线并驱散两个键，确认再次保存，备份后停用并重启。示例不迁移未清理的离线记录，也不支持运行中热卸载。见 [移除时清空选择](../../raw/current/scripts/mainfunctions.lua#L527-L536) 和 [[reference/components/debuffable#保存恢复与移除|保存与移除边界]]。

核验范围为 Steam buildid 26797476 的进食触发、同键续期、来源倍率、死亡与移除、普通会话保存和恢复的 Lua 调用链。未覆盖原生会话调度、跨分片、换角、异常断线和网络预测表现。未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
