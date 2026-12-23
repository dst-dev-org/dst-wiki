---
title: 新增护符与服装
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 在 BODY 槽实现穿戴耗能的护符与服装，配对外观和耗尽清理，分别接入精神贡献、冬季保温与防雨，并说明改用 NECK 的条件
aliases: [新增护符, 新增服装, 衣服骨架, 项链槽, 穿戴消耗, 装备保温, 防雨衣, 多装备栏兼容, EQUIPSLOTS.NECK, amulet-and-clothing]
tags: [cookbook, prefab, item, equipment, equipslots, energy, callback, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - entityreplica.lua
  - standardcomponents.lua
  - constants.lua
  - tuning.lua
  - gamelogic.lua
  - equipslotutil.lua
  - scheduler.lua
  - stringutil.lua
  - simutil.lua
  - consolecommands.lua
  - util.lua
  - util/sourcemodifierlist.lua
  - components/equippable.lua
  - components/equippable_replica.lua
  - components/fueled.lua
  - components/inspectable.lua
  - components/insulator.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/moisture.lua
  - components/sanity.lua
  - components/temperature.lua
  - components/waterproofer.lua
  - prefabs/amulet.lua
  - prefabs/global.lua
  - prefabs/raincoat.lua
  - widgets/inventorybar.lua
reliability: verified
validation: source-reviewed
status: active
---

# 新增护符与服装

## 适用条件

在已有 DST 世界模组中增加两件独立装备。护符为穿戴者提供基础精神贡献，服装提供冬季保温和部分防雨。两件都用 `fueled` 管理使用时间，普通穿戴时消耗，卸下暂停，正常消耗到零时移除。仅放在物品栏时不提供这些装备贡献。

**先确定能否同时穿。** 原版 `EQUIPSLOTS` 定义了 `HANDS`、`HEAD`、`BODY` 和 `BEARD`，没有 `NECK`。原版护符与雨衣都指定 `BODY`。本例默认也用同一槽，换穿会走同槽替换流程。已有第三方颈槽时再看下文的接入条件。[原版槽表](../../../raw/current/scripts/constants.lua#L654-L659) · [护符](../../../raw/current/scripts/prefabs/amulet.lua#L409-L411) · [雨衣](../../../raw/current/scripts/prefabs/raincoat.lua#L61-L66) · [同槽换装](../../../raw/current/scripts/components/inventory.lua#L1349-L1366)

## 最小 demo

### 两端加载一个工厂文件

保留已有 `modinfo.lua` 的基本信息，合并以下设置，服务端和客户端均安装相同版本。详见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]]。

```lua
client_only_mod = false
all_clients_require_mod = true
```

将下段合并到 `modmain.lua`。只登记一个不带扩展名的文件名，加载器会处理文件返回的两个 Prefab。名称和通用检查语分别按各自的注册名取大写键。[模组环境](../../../raw/current/scripts/mods.lua#L289) · [遍历文件](../../../raw/current/scripts/mods.lua#L654-L661) · [处理多个返回值](../../../raw/current/scripts/mainfunctions.lua#L188-L198) · [名称](../../../raw/current/scripts/entityscript.lua#L840-L843) · [检查语回退](../../../raw/current/scripts/stringutil.lua#L396-L407)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_wear"

GLOBAL.STRINGS.NAMES.MY_MOD_CHARM = "静心坠"
GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_CHARM =
    "戴着它，心里踏实一点。"
GLOBAL.STRINGS.NAMES.MY_MOD_COAT = "夹棉外衣"
GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_COAT =
    "能挡些雨，也能留住些热气。"
```

### 新建护符与服装工厂

将以下完整内容放在 `scripts/prefabs/my_mod_wear.lua`。保持 `use_neck = false` 即可按原版槽位测试。工厂文件在游戏脚本环境中运行，创建实体时才查询装备槽编号。

```lua
local EquipSlot = require("equipslotutil")
local use_neck = false

local function CharmSlot()
    local neck = EQUIPSLOTS.NECK
    if use_neck and type(neck) == "string" and EquipSlot.ToID(neck) ~= nil then
        return neck
    end
    return EQUIPSLOTS.BODY
end

local function OnUnequip(inst, owner)
    inst.components.fueled:StopConsuming()
    if inst.components.equippable.equipslot == EQUIPSLOTS.BODY then
        owner.AnimState:ClearOverrideSymbol("swap_body")
    end
end

local function OnModel(inst)
    inst.components.fueled:StopConsuming()
end

local function MakeWear(name, spec)
    local function OnEquip(inst, owner)
        if inst.components.equippable.equipslot == EQUIPSLOTS.BODY then
            owner.AnimState:OverrideSymbol("swap_body", spec.swapbuild, spec.symbol)
        end
        inst.components.fueled:StartConsuming()
    end

    local function fn()
        local inst = CreateEntity()
        inst.entity:AddTransform()
        inst.entity:AddAnimState()
        inst.entity:AddNetwork()
        MakeInventoryPhysics(inst)

        inst.AnimState:SetBank(spec.bank)
        inst.AnimState:SetBuild(spec.bank)
        inst.AnimState:PlayAnimation(spec.anim)
        if spec.coat then
            inst:AddTag("waterproofer")
        end

        inst.entity:SetPristine()
        if not TheWorld.ismastersim then
            return inst
        end

        inst:AddComponent("inspectable")
        inst:AddComponent("inventoryitem")
        inst.components.inventoryitem:ChangeImageName(spec.icon)

        inst:AddComponent("fueled")
        local fuel = inst.components.fueled
        fuel.fueltype = spec.coat and FUELTYPE.USAGE or FUELTYPE.MAGIC
        fuel:InitializeFuelLevel(120)
        fuel:SetDepletedFn(inst.Remove)

        inst:AddComponent("equippable")
        local wear = inst.components.equippable
        wear.equipslot = spec.coat and EQUIPSLOTS.BODY or CharmSlot()
        wear:SetOnEquip(OnEquip)
        wear:SetOnUnequip(OnUnequip)
        wear:SetOnEquipToModel(OnModel)

        if spec.coat then
            inst:AddComponent("insulator")
            inst.components.insulator:SetWinter()
            inst.components.insulator:SetInsulation(TUNING.INSULATION_SMALL)
            inst:AddComponent("waterproofer")
            inst.components.waterproofer:SetEffectiveness(0.5)
        else
            wear.dapperness = 3 / 60
        end
        return inst
    end

    return Prefab(name, fn, spec.assets)
end

return MakeWear("my_mod_charm", {
    assets = {
        Asset("ANIM", "anim/amulets.zip"),
        Asset("ANIM", "anim/torso_amulets.zip"),
    },
    bank = "amulets",
    anim = "blueamulet",
    icon = "blueamulet",
    swapbuild = "torso_amulets",
    symbol = "blueamulet",
}), MakeWear("my_mod_coat", {
    coat = true,
    assets = { Asset("ANIM", "anim/torso_rain.zip") },
    bank = "torso_rain",
    anim = "anim",
    icon = "raincoat",
    swapbuild = "torso_rain",
    symbol = "swap_body",
})
```

### 资源、穿脱与耗尽

- **替换资源**。护符沿用寒冰护符的地面动画与穿戴符号，外衣沿用雨衣。两套资源的地面 bank 与 build 各自同名，所以这里共用 `spec.bank`。换成不同名的资源时拆开两项，并核对穿戴 build、来源符号和图标。`ChangeImageName` 传不带 `.tex` 的图元名。改注册名要同步大写字符串键，改工厂文件名才改 `PrefabFiles`。[护符资源](../../../raw/current/scripts/prefabs/amulet.lua#L3-L4) · [地面动画](../../../raw/current/scripts/prefabs/amulet.lua#L371-L375) · [蓝色变体](../../../raw/current/scripts/prefabs/amulet.lua#L469-L470) · [穿戴符号](../../../raw/current/scripts/prefabs/amulet.lua#L62) · [雨衣资源与回调](../../../raw/current/scripts/prefabs/raincoat.lua#L3-L19) · [雨衣地面动画](../../../raw/current/scripts/prefabs/raincoat.lua#L40-L45) · [图标](../../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L132)
- **穿脱配对**。两端建立网络实体和地面外观，客户端在 `SetPristine` 后返回。主模拟的穿戴回调覆盖身体图并启动消耗。若穿戴者有 `equipmentmodel` 标签，普通回调与物品的 `equipped` 事件之后还会调用 `OnModel`，保留显示并停耗。卸下时停止任务，身体槽再清掉本例覆盖的符号。[回调顺序](../../../raw/current/scripts/components/equippable.lua#L92-L105) · [卸装](../../../raw/current/scripts/components/equippable.lua#L115-L122) · [停止任务](../../../raw/current/scripts/components/fueled.lua#L339-L347)
- **用量单位**。120 是示例初始量，默认每周期 1 秒、基础速率 1。无额外修正时一次常规更新扣 1，连续穿戴约 120 秒。此处未设额外首扣，频繁穿脱可能在首个周期之前取消任务。外衣的 `USAGE` 在耐久不足且允许缝补时会加 `needssewing` 标签，护符用 `MAGIC`。两者都没开启普通燃料接收。[默认倍率](../../../raw/current/scripts/util/sourcemodifierlist.lua#L17-L18) · [默认值](../../../raw/current/scripts/components/fueled.lua#L85-L98) · [启动](../../../raw/current/scripts/components/fueled.lua#L269-L276) · [首次调度](../../../raw/current/scripts/scheduler.lua#L295-L296) · [扣量](../../../raw/current/scripts/components/fueled.lua#L325-L331) · [缝补标签](../../../raw/current/scripts/components/fueled.lua#L62-L66)
- **归零清理**。正常从正值消耗到零时，`DoDelta` 检测到分段变化且余量非正，调用 `depleted(inst)`。这里传的是函数 `inst.Remove`。移除实体时，`inventoryitem` 通知持有者从库存移除该物品。物品仍在装备表中时，库存强制卸下它，前述卸装回调因此也能清理穿戴图。[分段](../../../raw/current/scripts/components/fueled.lua#L177-L178) · [耗尽条件](../../../raw/current/scripts/components/fueled.lua#L305-L318) · [实体移除](../../../raw/current/scripts/entityscript.lua#L1749-L1758) · [通知库存](../../../raw/current/scripts/components/inventoryitem.lua#L485-L488) · [强制卸装](../../../raw/current/scripts/components/inventory.lua#L1424-L1427) · [回调入口](../../../raw/current/scripts/components/inventory.lua#L1219-L1227)

## 按需求扩展

| 需求 | 调整与验证 |
|---|---|
| 改精神贡献 | 读 [[reference/components/equippable#关键接口|装备字段]]。护符的 `3 / 60` 是每秒基础贡献，折合每分钟 3 点。角色专用计算、湿物品惩罚、倍率和环境仍会改变结果。卸下后装备汇总不再读这件物品。[物品取值](../../../raw/current/scripts/components/equippable.lua#L196-L211) · [装备合计](../../../raw/current/scripts/components/sanity.lua#L510-L523) · [按时间结算](../../../raw/current/scripts/components/sanity.lua#L590-L609) |
| 把保温换成隔热 | 读 [[reference/components/insulator#关键接口|保温方向]]。外衣用冬季小档，影响冷环境下降温速率。改成 `SetSummer()` 影响暖环境下升温分支。`equippable.insulated` 负责电气绝缘。[切换方向](../../../raw/current/scripts/components/insulator.lua#L7-L12) · [小档配置](../../../raw/current/scripts/tuning.lua#L2270) · [按装备累加](../../../raw/current/scripts/components/temperature.lua#L254-L266) · [温度分支](../../../raw/current/scripts/components/temperature.lua#L488-L502) · [绝缘](../../../raw/current/scripts/components/equippable.lua#L64-L65) |
| 调防雨比例 | 读 [[reference/components/waterproofer#关键接口|防水贡献]]。外衣设置 0.5，普通降雨、无其他防水来源和特殊状态时，雨水带来的增湿速率减半。这里先加 `inventoryitem`，再加 `waterproofer`，后者还会关闭物品自身的湿度组件。[组件副作用](../../../raw/current/scripts/components/waterproofer.lua#L7-L10) · [装备防水](../../../raw/current/scripts/components/inventory.lua#L2740-L2759) · [雨水增湿](../../../raw/current/scripts/components/moisture.lua#L212-L235) |
| 保留耗尽的物品 | 读 [[reference/components/fueled#关键接口|耗尽回调与用量]]。替换移除策略时，还要决定如何停用属性、卸装、恢复使用和处理空耐久旧档。只停耗会保留仍由装备表读取的属性。 |

## 边界与验证

### 第三方多装备栏与 NECK

使用原版时保留 `false`。接入第三方多装备栏模组前，逐项核对实际版本和配置。

1. **双方的槽表与编号一致**。世界初始化在填充世界前建立槽名和编号的映射，副本通过编号复制槽位。别在 `modmain` 调 `ToID`，也别只给 `EQUIPSLOTS` 临时加字段。示例不创建槽位。[初始化时机](../../../raw/current/scripts/gamelogic.lua#L929-L933) · [编号表](../../../raw/current/scripts/equipslotutil.lua#L6-L21) · [副本读写](../../../raw/current/scripts/components/equippable_replica.lua#L14-L19)
2. **颈槽可用且允许该护符**。确认提供方用的是 `EQUIPSLOTS.NECK`，检查客户端图标、点击和手柄操作，服务端换装、掉落与读档均能处理，再将 `use_neck` 改为 `true`。开关开启后，若键缺失、值非字符串或本端映射查不到编号，工厂回退 `BODY`。查到编号只说明本端有此映射，不能证明对端、界面或其他回调也支持。[原版槽控件](../../../raw/current/scripts/widgets/inventorybar.lua#L99-L105) · [[reference/mechanisms/ui/crafting-and-equipment-slots#装备槽怎样重建和刷新|槽位控件刷新]]
3. **外观各自清理**。额外颈槽上的护符沿用耗能和精神逻辑，不写也不清身体符号，避免干扰并穿的衣服或背包。若要显示颈饰，须按提供方约定另配动画层及撤销逻辑。换装中途不要直接改已穿物品的 `equipslot`。库存按装备时选定的键存物，卸装也要按对应键找回。[选槽](../../../raw/current/scripts/components/inventory.lua#L1277-L1280) · [写入装备表](../../../raw/current/scripts/components/inventory.lua#L1364-L1366)

### 读档和试穿

`fueled` 在余量不同于上限时保存余量，读取时调用 `InitializeFuelLevel`，它不会执行耗尽回调。若另行写入零余量存档，不能指望加载时自动删除。人物读档会尝试重新装备保存的装备，切换槽位方案前先脱下相关物品并备份。单独删除 `equippable` 也不会调用这里的卸装回调。[余量读写](../../../raw/current/scripts/components/fueled.lua#L133-L141) · [初始化路径](../../../raw/current/scripts/components/fueled.lua#L289-L301) · [重装备](../../../raw/current/scripts/components/inventory.lua#L306-L311) · [组件移除](../../../raw/current/scripts/components/equippable.lua#L55-L60)

**待执行检查**。隔离世界中由管理员在服务端分别执行 `c_spawn("my_mod_charm")` 和 `c_spawn("my_mod_coat")`。普通角色依次试穿，核对同槽替换和旧图清理。卸下等待几个周期再穿，检查余量暂停、继续、读档和归零消失。对照有无装备时的精神变化、寒冷降温和雨天增湿，再用第二位客户端检查人物显示。若启用颈槽，交换护符与外衣的穿脱顺序，确认另一件的效果和画面不受影响。[控制台生成](../../../raw/current/scripts/consolecommands.lua#L208-L215)

验证记录（Steam buildid 26797476）核对了多 Prefab 加载、原版外观调用、槽位编号、穿脱与耗尽移除、三项装备贡献以及余量读档。未覆盖第三方实现、旧档迁移、皮肤和特殊角色。未启动游戏，未检安装包资源内容、引擎内部、实际耗时及联机显示。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/equipment/index|装备场景导航]]。
