---
title: 新增远程武器与施法法杖
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用三把手持物分别接入追踪弹普攻、指向治疗和选地抛射群疗，区分命中扣耐久、发射扣弹药与施法冷却
aliases: [远程武器骨架, 投射物武器, 指向施法, 地面范围施法, 抛物线群疗, 法杖冷却, 弹药消耗, ranged-and-magic-weapons]
tags: [cookbook, item, equipment, prefab, actions, server-client, modding]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - standardcomponents.lua
  - stringutil.lua
  - simutil.lua
  - util.lua
  - vector3.lua
  - scheduler.lua
  - consolecommands.lua
  - componentactions.lua
  - actions.lua
  - bufferedaction.lua
  - stategraphs/SGwilson.lua
  - stategraphs/SGwilson_client.lua
  - components/playercontroller.lua
  - components/playeractionpicker.lua
  - components/inventory.lua
  - components/inspectable.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/equippable.lua
  - components/combat.lua
  - components/weapon.lua
  - components/projectile.lua
  - components/complexprojectile.lua
  - components/finiteuses.lua
  - util/sourcemodifierlist.lua
  - containers.lua
  - components/container.lua
  - components/spellcaster.lua
  - components/aoetargeting.lua
  - components/reticule.lua
  - components/aoespell.lua
  - components/map.lua
  - components/rechargeable.lua
  - components/health.lua
  - prefabs/player_common.lua
  - prefabs/staff.lua
  - prefabs/staff_common.lua
  - prefabs/staff_projectile.lua
  - prefabs/eyeofterror_mini_projectile.lua
  - prefabs/reticule.lua
  - prefabs/slingshot.lua
  - prefabs/king_cane.lua
  - prefabs/houndstooth_blowpipe.lua
  - screens/redux/scrapbookdata.lua
reliability: verified
validation: source-reviewed
status: active
---

# 新增远程武器与施法法杖

## 适用条件

已有 DST 世界模组，普通角色在陆地使用原版 `HANDS` 槽。先按输入方式选一条路径。示例把三把杖放在同一文件中，便于对照它们在什么时候检查目标、消耗资源和产生效果。

| 物品 | 玩家操作 | 主模拟何时结算 |
|---|---|---|
| 蓝杖 `my_mod_bolt` | 装备后对可攻击目标普攻 | 发射独立的 `ice_projectile`，命中进入武器攻击结算才计耐久 |
| 绿杖 `my_mod_mend` | 装备后右键指向受伤玩家 | 通过目标检查时开始冷却，随即尝试治疗 |
| 黄杖 `my_mod_rain` | 装备后在空地开启瞄准，再确认地点 | 抛出 `my_mod_orb` 时开始冷却，落地时才筛选范围内的受伤玩家 |

蓝杖只用耐久，绿、黄杖只用各自的充能。需要可装填的实体弹药时看扩展。示例不加配方、轮盘或自定义动作。

## 最小 demo

### 注册文件与名称

在已有 `modinfo.lua` 中保留其他元信息，确认以下字段。服务器和所有客户端加载同一版网络实体定义，见 [[reference/api/modinfo/fields#运行端与用户配置|运行端设置]]。

```lua
client_only_mod = false
all_clients_require_mod = true
```

合并进 `modmain.lua`。`PrefabFiles` 写工厂文件名，不带扩展名。一个文件可返回多个 `Prefab`，第四个参数列所需的其他 Prefab。改名时同步文件入口、注册名、生成调用、依赖表和大写字符串键。[加载入口](../../../raw/current/scripts/mods.lua#L654)、[返回值](../../../raw/current/scripts/mainfunctions.lua#L189)、[构造参数](../../../raw/current/scripts/prefabs.lua#L6)、[全局环境](../../../raw/current/scripts/mods.lua#L289)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_wands"
local names = GLOBAL.STRINGS.NAMES
local describe = GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE
names.MY_MOD_BOLT = "飞晶杖"
names.MY_MOD_MEND = "回春杖"
names.MY_MOD_RAIN = "甘霖杖"
describe.MY_MOD_BOLT = "晶片会追着目标飞。"
describe.MY_MOD_MEND = "指向一位受伤的同伴。"
describe.MY_MOD_RAIN = "站在水珠落下的地方。"
```

### 三把杖与独立抛射物

新增 `scripts/prefabs/my_mod_wands.lua`，下方为完整文件。`InRange` 同时供本地准星着色和主模拟判距。`ThePlayer` 只在本地准星回调中读取，服务端以动作的 `doer` 为准。

```lua
local assets = {
    Asset("ANIM", "anim/staffs.zip"),
    Asset("ANIM", "anim/swap_staffs.zip"),
}
local orb_assets = { Asset("ANIM", "anim/staff_projectile.zip") }

local function Wounded(player)
    if not (player and player:IsValid() and player:HasTag("player"))
        or player:IsInLimbo() or player:HasTag("playerghost")
        or player:HasTag("nomagic") then
        return false
    end
    local health = player.components.health
    return health ~= nil and not health:IsDead() and health:IsHurt()
end

local function Ready(inst, doer)
    local inv = doer and doer:IsValid() and doer.components.inventory
    return inv and inv:GetEquippedItem(EQUIPSLOTS.HANDS) == inst
        and inst.components.rechargeable:IsCharged()
end

local function CanMend(doer, target, pos, inst)
    return Ready(inst, doer) and Wounded(target) and doer:IsNear(target, 8)
end

local function Mend(inst, target, pos, doer)
    if CanMend(doer, target, pos, inst) then
        inst.components.rechargeable:Discharge(4)
        target.components.health:DoDelta(15)
    end
end

local function Land(orb, attacker, target)
    for _, player in ipairs(AllPlayers) do
        if Wounded(player) and orb:IsNear(player, 3) then
            player.components.health:DoDelta(10)
        end
    end
    orb:Remove()
end

local function Orb()
    local orb = CreateEntity()
    orb.entity:AddTransform()
    orb.entity:AddAnimState()
    orb.entity:AddNetwork()
    MakeProjectilePhysics(orb, 1, .1)
    orb.AnimState:SetBank("projectile")
    orb.AnimState:SetBuild("staff_projectile")
    orb.AnimState:PlayAnimation("ice_spin_loop", true)
    orb:AddTag("NOCLICK")
    orb:AddTag("projectile")
    orb:AddTag("complexprojectile")
    orb.entity:SetPristine()
    if not TheWorld.ismastersim then return orb end

    orb.persists = false
    orb:AddComponent("complexprojectile")
    local arc = orb.components.complexprojectile
    arc:SetHorizontalSpeed(14)
    arc:SetGravity(-25)
    arc:SetLaunchOffset(Vector3(0, 1, 0))
    arc:SetOnHit(Land)
    orb:DoTaskInTime(5, orb.Remove)
    return orb
end

local function InRange(doer, pos)
    if not (doer and pos) then return false end
    local d2 = doer:GetDistanceSqToPoint(pos)
    return d2 >= 1 and d2 <= 8 * 8
end

local function Rain(inst, doer, pos)
    if not Ready(inst, doer) or not InRange(doer, pos) then
        return false
    end
    local orb = SpawnPrefab("my_mod_orb")
    if not orb then return false end
    orb.Transform:SetPosition(doer.Transform:GetWorldPosition())
    orb.components.complexprojectile:Launch(Vector3(pos:Get()), doer, inst)
    inst.components.rechargeable:Discharge(8)
    return true
end

local function SetupAim(inst)
    inst:AddComponent("aoetargeting")
    local aim = inst.components.aoetargeting
    aim:SetRange(8)
    aim:SetAllowRiding(false)
    aim.reticule.mouseenabled = true
    aim.reticule.targetfn = function()
        return Vector3(ThePlayer.entity:LocalToWorldSpace(5, 0, 0))
    end
    aim.reticule.validfn = function(item, marker, pos)
        return InRange(ThePlayer, pos)
    end
end

local function SetReady(inst, enabled)
    if inst.components.aoetargeting then
        inst.components.aoetargeting:SetEnabled(enabled)
    else
        inst:AddOrRemoveTag("nomagiccast", not enabled)
    end
end

local function SetupMagic(inst, area)
    inst:AddComponent("rechargeable")
    local charge = inst.components.rechargeable
    charge:SetOnDischargedFn(function(item) SetReady(item, false) end)
    charge:SetOnChargedFn(function(item) SetReady(item, true) end)
    if area then
        inst:AddComponent("aoespell")
        inst.components.aoespell:SetSpellFn(Rain)
    else
        inst:AddComponent("spellcaster")
        local spell = inst.components.spellcaster
        spell.quickcast = true
        spell.canuseontargets = true
        spell:SetCanCastFn(CanMend)
        spell:SetSpellFn(Mend)
    end
end

local function SetupBolt(inst)
    inst:AddComponent("weapon")
    inst.components.weapon:SetDamage(20)
    inst.components.weapon:SetRange(8, 10)
    inst.components.weapon:SetProjectile("ice_projectile")
    inst:AddComponent("finiteuses")
    inst.components.finiteuses:SetMaxUses(12)
    inst.components.finiteuses:SetUses(12)
    inst.components.finiteuses:SetOnFinished(inst.Remove)
end

local function Wand(anim, icon, mode)
    return function()
        local inst = CreateEntity()
        inst.entity:AddTransform()
        inst.entity:AddAnimState()
        inst.entity:AddSoundEmitter()
        inst.entity:AddNetwork()
        MakeInventoryPhysics(inst)
        inst.AnimState:SetBank("staffs")
        inst.AnimState:SetBuild("staffs")
        inst.AnimState:PlayAnimation(anim)
        if mode == "bolt" then
            inst:AddTag("weapon")
            inst:AddTag("rangedweapon")
        else
            inst:AddTag("rechargeable")
            if mode == "rain" then SetupAim(inst) end
        end
        inst.entity:SetPristine()
        if not TheWorld.ismastersim then return inst end

        inst:AddComponent("inspectable")
        inst:AddComponent("inventoryitem")
        inst.components.inventoryitem:ChangeImageName(icon)
        inst:AddComponent("equippable")
        local equip = inst.components.equippable
        equip.equipslot = EQUIPSLOTS.HANDS
        equip:SetOnEquip(function(item, owner)
            owner.AnimState:OverrideSymbol("swap_object", "swap_staffs", "swap_"..anim)
            owner.AnimState:Show("ARM_carry")
            owner.AnimState:Hide("ARM_normal")
        end)
        equip:SetOnUnequip(function(item, owner)
            owner.AnimState:Hide("ARM_carry")
            owner.AnimState:Show("ARM_normal")
        end)
        if mode == "bolt" then
            SetupBolt(inst)
        else
            SetupMagic(inst, mode == "rain")
        end
        return inst
    end
end

return Prefab("my_mod_bolt", Wand("bluestaff", "icestaff", "bolt"), assets, {"ice_projectile"}),
    Prefab("my_mod_mend", Wand("greenstaff", "greenstaff", "mend"), assets),
    Prefab("my_mod_rain", Wand("yellowstaff", "yellowstaff", "rain"), assets, {"reticule", "my_mod_orb"}),
    Prefab("my_mod_orb", Orb, orb_assets)
```

**替换资源**时分开看地面动画、手持符号与图标。蓝杖动画是 `bluestaff`，手持用 `swap_bluestaff`，图标却取 `icestaff`。`ChangeImageName` 不加 `.tex`，由 replica 组装图元名并查图集。抛射物沿用原版冰弹动画，准星沿用 `reticule`，均无需另放模组资源。[法杖工厂](../../../raw/current/scripts/prefabs/staff.lua#L31)、[持握](../../../raw/current/scripts/prefabs/staff.lua#L92)、[蓝杖图元](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L735)、[图集](../../../raw/current/scripts/components/inventoryitem_replica.lua#L163)、[弹体](../../../raw/current/scripts/prefabs/staff_projectile.lua#L86)、[准星](../../../raw/current/scripts/prefabs/reticule.lua#L28)

### 在测试世界对照三条路径

启用模组并重载，先将光标移到陆地，再在有权限的服务端控制台分别执行 [c_spawn](../../../raw/current/scripts/consolecommands.lua#L208)。拾取后逐把装备，以下为待测预期。

```lua
c_spawn("my_mod_bolt")
c_spawn("my_mod_mend")
c_spawn("my_mod_rain")
```

1. **蓝杖**对普通可攻击目标发射冰弹，观察耐久。20 是基础伤害，`SetRange(8, 10)` 给出攻击／命中距离增量。冰弹外观不会带来原版法杖攻击回调里的加寒冷度效果。[距离计算](../../../raw/current/scripts/components/combat.lua#L1014)、[伤害入口](../../../raw/current/scripts/components/combat.lua#L889)、[原版接线](../../../raw/current/scripts/prefabs/staff_common.lua#L237)、[寒冷度](../../../raw/current/scripts/prefabs/staff_common.lua#L200)
2. **绿杖**右键指向水平距离小于 8 的受伤同伴，进入基础 4 秒冷却并尝试回复 15 点生命。换满血目标、超距或未装备时即使出现候选，服务端也应拒绝效果。这里查的是执行时的距离。
3. **黄杖**在步行时使用，先清空鼠标上的物品。在没有其他右键动作的可见空地右击进入瞄准，左击确认，瞄准时再右击取消。选水平距离 1 至 8 的合法点，抛射后进入基础 8 秒冷却。让两名受伤玩家站到实际落点附近，水平距离小于 3 的合格玩家各尝试回复 10 点生命，施法者也可受益。再测落地前离开范围。[开启与取消](../../../raw/current/scripts/components/playercontroller.lua#L5065)、[确认](../../../raw/current/scripts/components/playercontroller.lua#L4788)、[水平距离](../../../raw/current/scripts/entityscript.lua#L1439)

## 按需求扩展

| 需求 | 应改的位置 |
|---|---|
| 自制追踪弹 | 从 [[reference/components/weapon#关键接口|发射入口]] 接到 [[reference/components/projectile#伤害与发射分工|独立弹体]]。在弹体上配 `projectile`、物理、命中与落空清理，手持物只指定弹体名。把 `projectile` 挂到手持物上会优先进入丢出物品本身的分支。[普攻分支](../../../raw/current/scripts/components/combat.lua#L1168) |
| 实体弹药 | 另配 [[reference/components/container#新容器的客户端布局|双端弹药槽]]。参照原版单槽方案监听本物品 `itemget`／`itemlose`，装入时设置弹体、射程和远程标签，清槽时还原。发射后对可写槽内的弹药调用 `RemoveItem(stack, false)` 取一份，再对非空返回值调用 `Remove()`。若从多件堆叠中拆出一件，本次不会触发清槽的 `itemlose`。[槽位](../../../raw/current/scripts/containers.lua#L1467)、[筛选](../../../raw/current/scripts/containers.lua#L1948)、[装卸](../../../raw/current/scripts/prefabs/houndstooth_blowpipe.lua#L80)、[监听](../../../raw/current/scripts/prefabs/houndstooth_blowpipe.lua#L227)、[拆分](../../../raw/current/scripts/components/container.lua#L1025) |
| 改成消耗次数或切换冷却 | [[reference/components/finiteuses#原版不同消费模式|次数扣除]]、[[reference/components/rechargeable#关键接口|充能]]。每种资源选一个扣除时点。若把攻击损耗改为显式扣次，先用 `SetIgnoreCombatDurabilityLoss(true)` 避免重复，再考虑最后一次移除发射器对飞行中弹体的影响。[忽略战斗损耗](../../../raw/current/scripts/components/finiteuses.lua#L93) |
| 改目标类型或落地效果 | 绿杖改 [[reference/components/spellcaster#典型接入|目标过滤]]。黄杖分开改 [[reference/components/aoetargeting#关键接口|瞄准]]、[[reference/components/aoespell#关键接口|施法]] 和 [[reference/components/complexprojectile#关键接口|落地回调]]。若要即时群疗，直接在 `Rain` 通过检查后按选点筛选玩家，去掉弹体与依赖。 |

## 边界与验证

**发射、命中和耐久。** 普攻通过前置检查后，`LaunchProjectile` 生成独立弹体，调用 `Throw(武器, 目标, 攻击者)`，本次 `DoAttack` 随即返回。冰弹命中时从发射器 `inventoryitem.owner` 重新取攻击者，有战斗组件才回到 `DoAttack`。飞行中丢弃或转交可能改变结果。原版冰弹在命中回调和落空回调清理自身。[发射](../../../raw/current/scripts/components/weapon.lua#L123)、[提前返回](../../../raw/current/scripts/components/combat.lua#L1185)、[命中归属](../../../raw/current/scripts/components/projectile.lua#L236)、[冰弹命中绑定](../../../raw/current/scripts/prefabs/staff_projectile.lua#L93)、[命中移除](../../../raw/current/scripts/prefabs/staff_projectile.lua#L22)、[落空移除](../../../raw/current/scripts/prefabs/staff_projectile.lua#L81)、[命中分派](../../../raw/current/scripts/components/projectile.lua#L264)、[落空分派](../../../raw/current/scripts/components/projectile.lua#L213)

- 蓝杖初始耐久 12。普通非反弹攻击进入 `Weapon:OnAttack` 后，无倍率修正时扣 1，耗尽移除。不能据此保证能发射恰好 12 枚或目标一定扣血。[结算点](../../../raw/current/scripts/components/combat.lua#L1224)、[损耗条件](../../../raw/current/scripts/components/weapon.lua#L111)、[耗尽](../../../raw/current/scripts/components/finiteuses.lua#L64)
- 若想每次发射都消耗弹药，`SetOnProjectileLaunch` 的前置回调没有返回值否决机制。`SetOnProjectileLaunched` 的后置回调参数为 `(武器, 攻击者, 目标, 弹体)`，生成返回空值也能走到这里。原版单槽例直接扣弹。若希望生成失败时保留弹药，先检查第四个参数和弹药槽。清空弹体名只关闭该远程分支，空仓禁普攻还需单独处理。[回调顺序](../../../raw/current/scripts/components/weapon.lua#L125)、[原版扣弹](../../../raw/current/scripts/prefabs/houndstooth_blowpipe.lua#L69)

**从输入到执行。** 普通角色的绿杖走 `quickcastspell`，黄杖走 `castspell`。客户端状态执行预览，服务端在各自的动画时间线上执行缓冲动作。候选出现或起手动画播放后，手持物和目标仍可能变化。[客户端分支](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L590)、[普通预览](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L4100)、[快速预览](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L4135)、[黄杖执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16326)、[绿杖执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16386)

**指向施法。** 绿杖只开 `canuseontargets` 并提供 `SetCanCastFn`。不再开内置 `canonlyuseon*`，因为内置分支与自定义判定为或关系。候选可能来自装备或直接使用物品。`Ready` 会核对手部槽中是否仍是这把杖。`CASTSPELL` 通过 `CanCast` 后调用 `CastSpell`，忽略效果函数返回值，物品还会发 `onspellcast`。用判定函数拒绝动作，效果处也复核，不能从事件推断实际回血。[装备候选](../../../raw/current/scripts/componentactions.lua#L2476)、[另一入口](../../../raw/current/scripts/componentactions.lua#L1783)、[状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1309)、[目标判定](../../../raw/current/scripts/components/spellcaster.lua#L190)、[执行](../../../raw/current/scripts/actions.lua#L3466)、[通知](../../../raw/current/scripts/components/spellcaster.lua#L134)

**选点与落地。** 黄杖在 `SetPristine` 前双端加 `aoetargeting`，仅主模拟加 `aoespell`。`SetRange` 供动作距离使用，`validfn` 供本地着色。`CASTAOE` 经 `CanCast` 检查启用、骑乘和地图，本例再查手持、充能与水平距离。`Rain` 明确返回成败，`CastSpell` 会向有效施法者发 `oncastaoespell`，其中 `success` 在本例只表明抛射流程成功。[动作距离](../../../raw/current/scripts/components/playeractionpicker.lua#L168)、[着色](../../../raw/current/scripts/components/reticule.lua#L172)、[执行](../../../raw/current/scripts/actions.lua#L4543)、[门禁](../../../raw/current/scripts/components/aoespell.lua#L51)、[结果](../../../raw/current/scripts/components/aoespell.lua#L11)

- `Launch` 会改目标向量的高度，传新副本并避开零水平距离。14 参与总初速求解，重力设为 −25。下降至近地面时 `Hit()` 先停止运动再回调，第三参可为空。`Land` 用弹体实际位置筛选，准星只标选点。普攻若另选 `complexprojectile`，`weapon` 传入的是目标当时的坐标，落地效果与扣次仍需自行接入。[轨迹](../../../raw/current/scripts/components/complexprojectile.lua#L106)、[目标高度](../../../raw/current/scripts/components/complexprojectile.lua#L157)、[落地](../../../raw/current/scripts/components/complexprojectile.lua#L191)、[普攻接线](../../../raw/current/scripts/components/weapon.lua#L146)
- 两种治疗均排除幽灵、死亡、满血、带 `nomagic` 标签及 `IsInLimbo()` 返回真的对象，未按队伍划分。`DoDelta` 受无敌、重定向及生命上限等限制。抛出后即使无人受益或弹体提前消失也不返还冷却。[治疗判定](../../../raw/current/scripts/components/health.lua#L521)、[生命变化](../../../raw/current/scripts/components/health.lua#L614)、[上限](../../../raw/current/scripts/components/health.lua#L573)

**恢复与清理。** 充能回调在满充状态切换时触发。绿杖切换 `nomagiccast`，黄杖由主模拟切换 `SetEnabled` 并同步，二者都在服务端检查 `IsCharged()`。卸装恢复手臂，保留物品的冷却。正常换下手部装备时玩家控制器清理旧准星显示，禁用瞄准会停止选点。已抛出的水珠独立结算，不持久化，落地移除，另设 5 秒超时移除。实体移除会取消自身挂起任务。[充能](../../../raw/current/scripts/components/rechargeable.lua#L101)、[瞄准同步](../../../raw/current/scripts/components/aoetargeting.lua#L40)、[卸装](../../../raw/current/scripts/components/playercontroller.lua#L252)、[准星清理](../../../raw/current/scripts/components/reticule.lua#L72)、[任务清理](../../../raw/current/scripts/entityscript.lua#L1754)

核验范围为 Steam buildid 26797476 的注册、原版资源调用、穿脱、普通攻击与两种施法的候选和执行、消耗与移除路径。弹药槽只核对原版接线，未提供完整装填界面。
未核验安装包内美术文件、引擎物理内部、移动平台、特殊角色状态图与其他模组兼容性。
未运行游戏。还需在主机和远端分别测试取消选点、施法中换装、最后一点耐久、冷却中存读档和飞行中丢杖。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/cookbook/equipment/index|装备场景导航]]。
