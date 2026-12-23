---
title: 便携热源与照明复合道具
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用一盏可补燃料的灯实现手持供热与点火、落地供热与烤制，按位置挂接网络光源，收起或耗尽时撤销效果。
aliases: [便携热源, 复合道具, 手持取暖, 地面烤架, 提灯点火, 入箱熄灯, Light 网络同步, portable-heat-and-composite]
tags: [cookbook, prefab, item, equipment, energy, actions, network-sync, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modindex.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - standardcomponents.lua
  - constants.lua
  - stringutil.lua
  - scheduler.lua
  - util.lua
  - util/sourcemodifierlist.lua
  - consolecommands.lua
  - componentactions.lua
  - actions.lua
  - components/inspectable.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/equippable.lua
  - components/container.lua
  - components/heater.lua
  - components/temperature.lua
  - components/fueled.lua
  - components/fuel.lua
  - components/lighter.lua
  - components/burnable.lua
  - components/cooker.lua
  - components/cookable.lua
  - prefabs/mininglantern.lua
  - prefabs/propsign.lua
  - prefabs/lightbulb.lua
  - prefabs/global.lua
  - stategraphs/SGwilson.lua
  - stategraphs/SGwilson_client.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 便携热源与照明复合道具

## 适用条件

在已有 DST 世界模组里新增一盏暖灯。下面的状态表就是验收目标。物品只存一份燃料，主模拟根据**当前持有者、是否装备、是否有余量**决定开哪些功能。

| 状态 | 光源挂到哪里 | 输出给 `temperature` 的热量参数 | 可用组件与消耗 |
|---|---|---|---|
| 普通角色装备到手上，有余量 | 装备者 | `equippedheat = 45`，作用于装备者 | `lighter` 点火，按时间耗能 |
| 在地面，有余量 | 灯本体 | `heat = 60`，作用于附近，额外截断距离为 4 | `cooker` 烤单件食物，按时间耗能 |
| 普通物品栏、鼠标活动物品、背包、箱子或装备模型 | 无 | 三个通道都为空 | 撤下两种动作组件，停耗 |
| 余量为零 | 无 | 同上 | 同上，保留空灯，可补燃料 |

这里的“手持”指 `EQUIPSLOTS.HANDS` 已装备。拿鼠标拖起物品属于活动物品。网络光源跟随角色，装备热量只计入持有者的体温计算。灯自身无需维护体温。若只要可手动开关的普通灯，先看 [[reference/prefabs/lantern#关联机制导航|提灯的开关和光源]]。[手部槽](../../raw/current/scripts/constants.lua#L654-L656) · [活动物品](../../raw/current/scripts/components/inventory.lua#L1012-L1019)

## 最小 demo

### 两端登记

保留已有 `modinfo.lua` 的基本信息，合并以下两项。服务端和客户端安装同一版本。[互斥检查](../../raw/current/scripts/modindex.lua#L684-L685) · [版本检查入口](../../raw/current/scripts/mods.lua#L897-L906)

```lua
client_only_mod = false
all_clients_require_mod = true
```

合并到 `modmain.lua`。只填一次文件名，文件末尾会返回灯和光源两个 Prefab。大写字符串键对应物品注册名。[模组环境](../../raw/current/scripts/mods.lua#L289) · [登记文件](../../raw/current/scripts/mods.lua#L654-L661) · [加载多个返回值](../../raw/current/scripts/mainfunctions.lua#L188-L200) · [名称](../../raw/current/scripts/entityscript.lua#L840-L843) · [检查语](../../raw/current/scripts/stringutil.lua#L396-L404)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_warmlamp"

GLOBAL.STRINGS.NAMES.MY_MOD_WARMLAMP = "暖灯"
GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_WARMLAMP =
    "拿着能取暖，放下还能烤点吃的。"
```

### 新建物品和光源

将以下完整内容放进 `scripts/prefabs/my_mod_warmlamp.lua`。光源只负责照明，物品负责供热、消耗与动作。两者分别创建网络实体，在 `SetPristine` 后区分主模拟与客户端。

```lua
local assets = {
    Asset("ANIM", "anim/lantern.zip"),
    Asset("ANIM", "anim/swap_lantern.zip"),
}
local GLOW = "my_mod_warmlamp_glow"

local function GlowFn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddLight()
    inst.entity:AddNetwork()
    inst:AddTag("FX")
    inst.Light:SetColour(1, 0.85, 0.6)
    inst.Light:SetIntensity(0.6)
    inst.Light:SetRadius(3)
    inst.Light:SetFalloff(0.9)
    inst.Light:Enable(true)
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end
    inst.persists = false
    return inst
end

local function Stop(inst)
    inst.components.fueled:StopConsuming()
    inst.components.heater.heat = nil
    inst.components.heater.equippedheat = nil
    inst:RemoveComponent("lighter")
    inst:RemoveComponent("cooker")

    local parent, glow = inst._litparent, inst._glow
    inst._litparent, inst._glow = nil, nil
    if parent ~= nil and parent ~= inst and parent:IsValid() then
        parent.AnimState:Hide("LANTERN_OVERLAY")
    end
    if glow ~= nil and glow:IsValid() then
        glow:Remove()
    end
    inst.AnimState:PlayAnimation("idle_off")
end

local function Refresh(inst)
    local owner = inst.components.inventoryitem.owner
    local parent
    if not inst.components.fueled:IsEmpty() then
        if owner == nil then
            if not inst:IsInLimbo() then
                parent = inst
            end
        elseif inst.components.equippable:IsEquipped()
            and not owner:HasTag("equipmentmodel") then
            parent = owner
        end
    end
    if parent == inst._litparent then
        return
    end

    Stop(inst)
    if parent == nil then
        return
    end
    local glow = SpawnPrefab(GLOW)
    if glow == nil then
        return
    end
    inst._glow, inst._litparent = glow, parent
    glow.entity:SetParent(parent.entity)
    inst:ListenForEvent("onremove", function(removed)
        if inst._glow == removed then
            inst._glow = nil
            Stop(inst)
        end
    end, glow)

    if parent == inst then
        inst.AnimState:PlayAnimation("idle_on")
        inst.components.heater.heat = 60
        inst:AddComponent("cooker")
    else
        parent.AnimState:Show("LANTERN_OVERLAY")
        inst.components.heater.equippedheat = 45
        inst:AddComponent("lighter")
    end
    inst.components.fueled:StartConsuming()
end

local function OnEquip(inst, owner)
    owner.AnimState:OverrideSymbol("swap_object", "swap_lantern", "swap_lantern")
    owner.AnimState:OverrideSymbol("lantern_overlay", "swap_lantern", "lantern_overlay")
    owner.AnimState:Show("ARM_carry")
    owner.AnimState:Hide("ARM_normal")
    owner.AnimState:Hide("LANTERN_OVERLAY")
    Refresh(inst)
end

local function OnUnequip(inst, owner)
    Stop(inst)
    owner.AnimState:Hide("ARM_carry")
    owner.AnimState:Show("ARM_normal")
    owner.AnimState:Hide("LANTERN_OVERLAY")
    owner.AnimState:ClearOverrideSymbol("lantern_overlay")
    owner.AnimState:ClearOverrideSymbol("swap_object")
end

local function CanRefuel(inst)
    return not inst.components.fueled:IsFull()
end

local function LampFn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank("lantern")
    inst.AnimState:SetBuild("lantern")
    inst.AnimState:PlayAnimation("idle_off")
    inst:AddTag("HASHEATER")
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inspectable")
    local item = inst:AddComponent("inventoryitem")
    item:ChangeImageName("lantern")
    item:SetOnPutInInventoryFn(Stop)
    item:SetOnDroppedFn(Refresh)

    local heater = inst:AddComponent("heater")
    heater:SetThermics(true, false)
    heater:SetHeatRadiusCutoff(4)

    local fuel = inst:AddComponent("fueled")
    fuel.fueltype = FUELTYPE.CAVE
    fuel:InitializeFuelLevel(120)
    fuel.accepting = true
    fuel:SetCanTakeFuelItemFn(CanRefuel)
    fuel:SetTakeFuelFn(Refresh)
    fuel:SetDepletedFn(Stop)

    local equip = inst:AddComponent("equippable")
    equip.equipslot = EQUIPSLOTS.HANDS
    equip:SetOnEquip(OnEquip)
    equip:SetOnUnequip(OnUnequip)

    inst:ListenForEvent("onremove", Stop)
    inst:DoTaskInTime(0, Refresh)
    return inst
end

return Prefab("my_mod_warmlamp", LampFn, assets, { GLOW }),
    Prefab(GLOW, GlowFn)
```

### 替换资源与数值

- **外观**。沿用原版提灯的地面动画、持握符号和灯罩亮层，物品栏始终用 `lantern`。换素材时成组替换资源声明、bank、build、动画和两个覆盖符号；不带亮层的素材还要去掉对应显隐。图标传无扩展名的图元名。换注册名时同步大写键和光源名，换文件名时同步 `PrefabFiles`。[动画包](../../raw/current/scripts/prefabs/mininglantern.lua#L3-L4) · [本体](../../raw/current/scripts/prefabs/mininglantern.lua#L240-L244) · [亮态](../../raw/current/scripts/prefabs/mininglantern.lua#L77-L86) · [持握与卸装](../../raw/current/scripts/prefabs/mininglantern.lua#L133-L157) · [清除手持覆盖](../../raw/current/scripts/prefabs/propsign.lua#L18-L21) · [图标后缀](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L132)
- **照明**。光半径 3、强度 0.6、衰减 0.9 和暖色是示例值。主模拟用 `SpawnPrefab` 创建光源并设置父实体，关闭时移除。两端使用相同的固定光参数，开关由网络光源的存在与否表达。客户端不再生成第二盏灯，也不从本地余量推算亮度。[提灯挂接](../../raw/current/scripts/prefabs/mininglantern.lua#L64-L79) · [独立网络光源](../../raw/current/scripts/prefabs/mininglantern.lua#L206-L224) · [设置并启用 Light](../../raw/current/scripts/prefabs/lightbulb.lua#L31-L35)
- **燃料**。示例初始 120 单位，默认周期 1 秒、速率 1、无其他修正时每个常规周期扣 1。点火和烤制不另扣。没有配置首扣，反复在第一个周期前收起可能不扣量。[默认值](../../raw/current/scripts/components/fueled.lua#L83-L98) · [倍率](../../raw/current/scripts/util/sourcemodifierlist.lua#L13-L18) · [开始消耗](../../raw/current/scripts/components/fueled.lua#L269-L276) · [首次调度](../../raw/current/scripts/scheduler.lua#L295-L296) · [扣量与停耗](../../raw/current/scripts/components/fueled.lua#L325-L347)

## 按需求扩展

| 需求 | 调整与验证 |
|---|---|
| 改为装在背包也能取暖 | 先改收纳状态的消耗策略，再设置并在停用时清空 `carriedheat`。角色会分别检查主栏、可用的溢出容器和活动物品，不会据此遍历任意嵌套容器。见 [[reference/components/heater#携带范围与地面热源的分工|供热范围]] 与 [实际遍历](../../raw/current/scripts/components/temperature.lua#L381-L413)。 |
| 让道具本身也会变冷 | 另接 [[reference/components/temperature#自然温度绝热与容器如何选择|物品自身温度]]，按需用 `heatfn(inst, observer)` 读取自身温度。关灯时同步清掉函数或让它返回 nil 并清空固定值。[附近输出取值顺序](../../raw/current/scripts/components/heater.lua#L54-L56) |
| 按余量变暗 | 从 [[reference/components/fueled#多档耗能与启停|耗能更新]] 接入。首次生成、周期扣量和补充后都要刷新现有光源；本例同一父实体会直接返回。原版用 `GetPercent()` 调光。[提灯更新](../../raw/current/scripts/prefabs/mininglantern.lua#L34-L39) · [更新回调](../../raw/current/scripts/components/fueled.lua#L325-L336) |
| 点火或烤制额外扣燃料 | 先决定按尝试次数还是按实际产物扣量。[[reference/components/lighter#关键接口|点火回调]] 在调用 `Ignite` 后执行，目标已经燃烧或免疫时未必新起火。[[reference/components/cooker#关键接口|烤制回调]] 的 `oncookfn(inst, newitem, chef)` 可能收到空产物，之后仍会移除原料。[点火](../../raw/current/scripts/components/lighter.lua#L18-L25) · [起火条件](../../raw/current/scripts/components/burnable.lua#L352-L354) · [产物与移除](../../raw/current/scripts/components/cooker.lua#L25-L48) |

## 边界与验证

### 供热、动作与余量分别检查

**体温**。默认只放热。普通角色的 `temperature:OnUpdate` 在装备通道按温差计算，当前体温低于 45 时本例贡献 `45 - 当前体温`。地面通道先搜附近的 `HASHEATER`，对 60 应用距离衰减、截断与湿身修正，折算值高于当前体温才加温差。环境、保温与速率限制仍会影响最终变化。光照边缘不能当作取暖边缘，测试时避开无敌和锁温状态。[输出与倍率](../../raw/current/scripts/components/heater.lua#L3-L12) · [提前返回](../../raw/current/scripts/components/temperature.lua#L311-L319) · [搜索](../../raw/current/scripts/components/temperature.lua#L346-L351) · [装备](../../raw/current/scripts/components/temperature.lua#L367-L379) · [附近](../../raw/current/scripts/components/temperature.lua#L434-L471) · [实际结算](../../raw/current/scripts/components/temperature.lua#L488-L514)

**动作**。两种动作组件只在对应状态装上。增删组件会更新动作列表，组件自己管理 `lighter` 或 `cooker` 标签。不要在初始公共构造里把这两个标签常驻。[组件装卸](../../raw/current/scripts/entityscript.lua#L653-L683) · [动作列表写入](../../raw/current/scripts/componentactions.lua#L3192-L3225) · [客户端监听](../../raw/current/scripts/entityscript.lua#L179-L196) · [点火标签](../../raw/current/scripts/components/lighter.lua#L4-L11) · [烤制标签](../../raw/current/scripts/components/cooker.lua#L4-L9)

- 手持时右键点击带 `canlight` 的合格目标，可收集 `LIGHT`。这里检查的 `fueldepleted` 和 `INLIMBO` 属于**目标**。执行时还要有工具的 `lighter`，因此空灯要撤掉它。动作返回成功也不能据此认定目标已新起火。[候选](../../raw/current/scripts/componentactions.lua#L2393-L2396) · [执行](../../raw/current/scripts/actions.lua#L2690-L2697)
- 步行时把可烤原料用在地面亮灯上，按目标带 `cooker` 的 `COOK` 分支处理。动作先取出原料，再检查余量、原料燃烧或投掷等条件；检查不通过会尝试还回原料。成功生成的产物交给操作者的库存。没有接多格炖锅配方。[候选](../../raw/current/scripts/componentactions.lua#L1105-L1113) · [检查](../../raw/current/scripts/components/cooker.lua#L12-L18) · [执行](../../raw/current/scripts/actions.lua#L2014-L2041) · [生成产物](../../raw/current/scripts/components/cookable.lua#L18-L35)
- 可用荧光果补灯。接收端和燃料端都使用 `FUELTYPE.CAVE`。满灯时标签仍可能给出加燃料动作，主模拟的 `CanRefuel` 在实际加量前拒绝。用物品加燃料成功时先加量，消耗提交的燃料物品，再回调 `Refresh`。在箱内或背包内即使补上也保持熄灭。[类型标签](../../raw/current/scripts/components/fueled.lua#L45-L51) · [荧光果燃料](../../raw/current/scripts/prefabs/lightbulb.lua#L56-L58) · [候选](../../raw/current/scripts/componentactions.lua#L1310-L1325) · [执行与退料](../../raw/current/scripts/actions.lua#L2189-L2206) · [接收与回调](../../raw/current/scripts/components/fueled.lua#L197-L228)

### 切换、移除与读档

1. **入栏先关，装备再开**。普通装备流程先执行 `OnPutInInventory`，再设已装备并调穿戴函数，最后才写装备表。因此 `Refresh` 读物品的 `IsEquipped()`。箱子接收物品也走入栏回调。卸下时立即关闭并恢复手臂外观，正常丢弃等到清除持有者、重回场景后才按地面状态开启。[入栏](../../raw/current/scripts/components/inventoryitem.lua#L348-L360) · [装备顺序](../../raw/current/scripts/components/inventory.lua#L1364-L1366) · [穿脱](../../raw/current/scripts/components/equippable.lua#L92-L122) · [箱子](../../raw/current/scripts/components/container.lua#L542-L547) · [掉落](../../raw/current/scripts/components/inventoryitem.lua#L369-L392)
2. **先断开引用，再移除光源**。同一父实体不重复开灯。主动关灯先清引用，光源的 `onremove` 回调就不会递归移除它。光源若单独消失，回调会停掉物品效果，等待下次刷新。物品本身移除也走 `Stop`；原版库存移除仍装备的物品时会强制卸下，恢复持握外观。直接删组件不走这套物品移除流程。[事件参数](../../raw/current/scripts/entityscript.lua#L1312-L1326) · [移除顺序](../../raw/current/scripts/entityscript.lua#L1747-L1758) · [通知库存](../../raw/current/scripts/components/inventoryitem.lua#L485-L488) · [卸装](../../raw/current/scripts/components/inventory.lua#L1424-L1427)
3. **读档按现状恢复**。常规扣量跨到零段才触发耗尽回调。余量不同于上限时保存，读档用 `InitializeFuelLevel` 恢复，不走耗尽回调。示例默认熄灭，构造后延迟一次复查，让同步载入的余量和归属先落实；保存的装备还会尝试重新装备。直接生成在地面的灯也能启动。自定义转移若只清持有者、没有走丢弃回调，须在最终落点主动刷新。[耗尽](../../raw/current/scripts/components/fueled.lua#L305-L319) · [余量存取](../../raw/current/scripts/components/fueled.lua#L133-L142) · [初始化](../../raw/current/scripts/components/fueled.lua#L289-L301) · [还原存档](../../raw/current/scripts/mainfunctions.lua#L466-L503) · [重装备](../../raw/current/scripts/components/inventory.lua#L306-L311) · [延迟调度](../../raw/current/scripts/scheduler.lua#L276-L285)

**待执行检查**。隔离世界由管理员在服务端执行 `c_spawn("my_mod_warmlamp")`。让第二位客户端观察初次落地、手持移动、换手、入箱和重新丢弃，有光时再让观察者重连。按表对照两人的体温变化和动作候选，测试烤制、点火、耗尽、用 `lightbulb` 补充，以及空灯与半满灯分别在地面、手上和箱中的读档。移除亮灯后检查原地、角色身上均无残光。[生成命令](../../raw/current/scripts/consolecommands.lua#L208-L215) · [放置](../../raw/current/scripts/util.lua#L20-L27)

验证记录（Steam buildid 26797476）核对了两端加载、资源调用、光源父实体、动作装卸与执行、体温计算、燃料和普通库存存取链。未覆盖皮肤、落水、跨分片迁移与第三方组件改写。未启动游戏，未验证打包资源内容、引擎复制细节、实际显示与联机时序。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
