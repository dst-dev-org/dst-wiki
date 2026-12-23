---
title: 新增自定义容器与保鲜背包
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用同名容器配置让两端识别八格布局与蔬果过滤，接入开闭回调、直接持有物保鲜和 BODY 背包穿脱
aliases: [自定义容器, 新增背包, 蔬果包, 容器格子, 背包过滤, 背包开关, 多装备栏背包兼容, containers.params, itemtestfn, containers-and-backpacks]
tags: [cookbook, prefab, item, equipment, ui, callback, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - entityreplica.lua
  - standardcomponents.lua
  - constants.lua
  - vector3.lua
  - stringutil.lua
  - simutil.lua
  - consolecommands.lua
  - util.lua
  - actions.lua
  - containers.lua
  - components/container.lua
  - components/container_replica.lua
  - components/edible.lua
  - components/equippable.lua
  - components/inspectable.lua
  - components/inventory.lua
  - components/inventory_replica.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/perishable.lua
  - components/preserver.lua
  - prefabs/backpack.lua
  - prefabs/container_classified.lua
  - prefabs/flint.lua
  - prefabs/global.lua
  - prefabs/inventory_classified.lua
  - prefabs/player_common.lua
  - prefabs/veggies.lua
  - screens/playerhud.lua
  - widgets/containerwidget.lua
  - widgets/inventorybar.lua
reliability: verified
validation: source-reviewed
status: active
---

# 新增自定义容器与保鲜背包

## 适用条件

在已有 DST 世界模组中做一个独立的 `my_mod_pack`。普通玩家背上它后能用八格收纳带 `edible_VEGGIE` 标签的物品。包内直接持有的易腐物品采用 0.5 倍基础腐败速率，卸下后留在包里的物品仍受影响。例子复用原版背包资源，不改原版背包的配置。

只要容器时，复用下文的布局、收纳判断和开闭回调，另按宿主决定开包入口。要穿在身上，再组合 `inventoryitem`、`equippable` 与穿脱回调。这里使用原版 `BODY`，背包和身体护甲占同一槽。[原版背包工厂](../../raw/current/scripts/prefabs/backpack.lua#L268-L278) · [同槽检查](../../raw/current/scripts/components/inventory.lua#L1277-L1280)

## 最小 demo

### 两端加载同一份配置

在已有 `modinfo.lua` 保留元信息，合并以下设置。服务端和所有客户端安装同版本，详见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]]。

```lua
client_only_mod = false
all_clients_require_mod = true
```

将下段合并到 `modmain.lua`。这里没有世界实例依赖，不能把配置藏进服务端分支。保持 `containers.params` 的键和 **Prefab 注册名** 相同，两端都能按名找到它。[模组环境](../../raw/current/scripts/mods.lua#L289) · [加载工厂文件](../../raw/current/scripts/mods.lua#L654-L657) · [布局查表](../../raw/current/scripts/containers.lua#L7-L15)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_pack"

GLOBAL.STRINGS.NAMES.MY_MOD_PACK = "蔬果包"
GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_PACK =
    "给新鲜蔬果留个位置。"

local containers = GLOBAL.require("containers")
local slots = {}
for row = 0, 3 do
    local y = 114 - row * 75
    slots[#slots + 1] = GLOBAL.Vector3(-162, y, 0)
    slots[#slots + 1] = GLOBAL.Vector3(-87, y, 0)
end

local vegetable = "edible_" .. GLOBAL.FOODTYPE.VEGGIE
containers.params.my_mod_pack = {
    widget = {
        slotpos = slots,
        animbank = "ui_backpack_2x4",
        animbuild = "ui_backpack_2x4",
        pos = GLOBAL.Vector3(-5, -80, 0),
    },
    issidewidget = true,
    type = "pack",
    openlimit = 1,
    itemtestfn = function(container, item, slot)
        return item:HasTag(vegetable)
    end,
}
```

- **格号与画面**。新表沿用原版两列四行的位置，按从上到下、每行从左到右插入，未另设 `numslots` 时由 `#slotpos` 得到 8。独立面板按顺序创建格子。手柄或开启整合背包时，侧栏请求会转向物品栏重建，检查可用格数即可。[背包坐标](../../raw/current/scripts/containers.lua#L23-L40) · [格子创建](../../raw/current/scripts/widgets/containerwidget.lua#L134-L141) · [HUD 分流](../../raw/current/scripts/screens/playerhud.lua#L432-L438) · [整合栏](../../raw/current/scripts/widgets/inventorybar.lua#L329-L341)
- **收纳判断**。两端都以 `(container, item, slot)` 调用过滤函数，自动入包时 `slot` 可为空。这里各格同规则，只查标签。主、副食物类型都可能产生该标签。服务端 `GiveItem` 还要经过 `CanTakeItemInSlot` 的物品资格、只读状态和指定槽位等检查，过滤通过也可能放不下。[标签来源](../../raw/current/scripts/components/edible.lua#L9-L15) · [客户端判断](../../raw/current/scripts/components/container_replica.lua#L340-L373) · [服务端判断](../../raw/current/scripts/components/container.lua#L269-L295) · [入包入口](../../raw/current/scripts/components/container.lua#L447-L451)

### 新建背包工厂

新建 `scripts/prefabs/my_mod_pack.lua`。日志用来观察首开和末关，确认开闭顺序后可删去两条 `print`。装备时先关掉这只包原有的会话，再为玩家打开，避免地面查看者继续占用。

```lua
local assets = {
    Asset("ANIM", "anim/backpack.zip"),
    Asset("ANIM", "anim/swap_backpack.zip"),
    Asset("ANIM", "anim/ui_backpack_2x4.zip"),
}

local function OnOpen(inst, data)
    print("my_mod_pack opened", data.doer)
end

local function OnClose(inst, doer)
    print("my_mod_pack closed", doer)
end

local function OnEquip(inst, owner)
    owner.AnimState:OverrideSymbol("swap_body", "swap_backpack", "swap_body")
    local pack = inst.components.container
    pack:Close()
    if owner:HasTag("player") and not owner:HasTag("equipmentmodel")
        and pack.canbeopened and pack:CanOpen() then
        pack:Open(owner)
    end
end

local function OnUnequip(inst, owner)
    owner.AnimState:ClearOverrideSymbol("swap_body")
    inst.components.container:Close(owner)
end

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddSoundEmitter()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)

    inst.AnimState:SetBank("backpack1")
    inst.AnimState:SetBuild("swap_backpack")
    inst.AnimState:PlayAnimation("anim")
    inst:AddTag("backpack")

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inspectable")
    inst:AddComponent("inventoryitem")
    inst.components.inventoryitem:ChangeImageName("backpack")
    inst.components.inventoryitem.cangoincontainer = false

    inst:AddComponent("container")
    local pack = inst.components.container
    pack:WidgetSetup("my_mod_pack")
    pack.onopenfn = OnOpen
    pack.onclosefn = OnClose

    inst:AddComponent("preserver")
    inst.components.preserver:SetPerishRateMultiplier(0.5)

    inst:AddComponent("equippable")
    local wear = inst.components.equippable
    wear.equipslot = EQUIPSLOTS.BODY
    wear:SetOnEquip(OnEquip)
    wear:SetOnUnequip(OnUnequip)
    return inst
end

return Prefab("my_mod_pack", fn, assets)
```

**为什么客户端提前返回也有格子？** 主模拟添加 `container` 后显式传配置键，`WidgetSetup` 同时设置组件和本机 replica。工厂返回后才设置实例名。远端根据复制标签建立 replica，在构造时调用 `containers.widgetsetup(self)`，用 `self.inst.prefab` 查本地同名配置。物品进出再由 `container_classified` 的网络槽同步。若改成不同键，要另外让远端 replica 设置相同配置，不能只改服务端参数。[实例命名](../../raw/current/scripts/mainfunctions.lua#L388-L392) · [组件与本机副本](../../raw/current/scripts/components/container.lua#L86-L95) · [远端复制](../../raw/current/scripts/entityreplica.lua#L75-L83) · [副本构造](../../raw/current/scripts/components/container_replica.lua#L22-L53) · [绑定格数](../../raw/current/scripts/components/container_replica.lua#L153-L159)

**打开时谁负责什么？** `Open` 会为同一打开者关闭同 Prefab 或同 `type` 的已开容器。`openlimit` 由 `CanOpen` 检查，直接调用 `Open` 时要自行检查资格。首开回调的第二参是含 `doer` 的表，末关直接传人物。`Close()` 关闭所有打开者，`Close(owner)` 针对当前穿戴者。[打开与回调](../../raw/current/scripts/components/container.lua#L617-L634) · [首开](../../raw/current/scripts/components/container.lua#L658-L659) · [关闭范围](../../raw/current/scripts/components/container.lua#L674-L688) · [末关](../../raw/current/scripts/components/container.lua#L711-L712) · [人数限制](../../raw/current/scripts/components/container.lua#L735-L736)

**外观与替换点**。地面使用 `backpack1`、`swap_backpack`、`anim`，穿戴只替换人物的 `swap_body`，卸下清掉同一个符号。图标传不带扩展名的 `backpack`，让副本查原版图集。改名时同步工厂文件、`PrefabFiles`、注册名、配置键、`WidgetSetup` 参数及大写字符串键，原版资源名可保留。[资源](../../raw/current/scripts/prefabs/backpack.lua#L3-L5) · [地面动画](../../raw/current/scripts/prefabs/backpack.lua#L245-L251) · [穿脱](../../raw/current/scripts/prefabs/backpack.lua#L167-L191) · [图标](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L132) · [图集](../../raw/current/scripts/components/inventoryitem_replica.lua#L163-L168)

## 按需求扩展

| 需求 | 改动位置 |
|---|---|
| 改成大容量容器 | 读 [[reference/components/container#新容器的客户端布局|双端布局]]。原版载入时已统计 `MAXITEMSLOTS`，本例未超过既有上限。若新布局超出上限，两端都要在创建 `container_classified` 前提高它，并匹配面板资源。[上限计算](../../raw/current/scripts/containers.lua#L2494-L2495) · [网络槽池](../../raw/current/scripts/prefabs/container_classified.lua#L1057-L1058) |
| 手提容器或普通箱子 | 读 [[reference/components/container#可拾取且未装备的容器|未装备时的打开条件]] 和 [[reference/components/container#关键接口|布局与开关]]。重新选定面板、`type` 和触发方式，去掉背包专用的穿脱逻辑与侧栏设置。 |
| 根据物品调整保鲜倍率 | 读 [[reference/components/preserver#关键接口|倍率接口]]。倍率挂在直接持有者上，食物离包后按新持有者结算。潮湿和温度还会影响结果，低温冻结分支甚至能覆盖基础倍率。[持有者取值](../../raw/current/scripts/components/perishable.lua#L157-L164) · [后续修正](../../raw/current/scripts/components/perishable.lua#L134-L154) · [扣时](../../raw/current/scripts/components/perishable.lua#L190-L196) |
| 区分人物主栏与背包 | 读 [[reference/components/inventory#携带范围的选择|携带范围]]。`cangoincontainer = false` 限制包本身进入普通容器，内部物品另走本包的过滤。[入箱检查](../../raw/current/scripts/components/container.lua#L269-L275) |

## 边界与验证

- **多装备栏**。原版 `GetOverflowContainer` 在未忽略溢出时查 `BODY`，服务端还要求该容器 `canbeopened`。第三方模组若把包移到独立槽，须核对双方槽位注册与复制、溢出查询、整合栏、自动收纳、穿脱开闭和动画。若允许身体装备与包共存，双方都改 `swap_body` 会相互覆盖，卸下其中之一还可能清掉另一件的图。未核实目标版本和配置前保留原版槽位。[服务端](../../raw/current/scripts/components/inventory.lua#L1459-L1466) · [远端](../../raw/current/scripts/prefabs/inventory_classified.lua#L205-L210) · [装备通知](../../raw/current/scripts/components/inventory.lua#L1364-L1371)
- **卸下与销毁**。正常换装先卸旧件。原版普通库存换下不可收纳的包可能将它掉在地上，关包不会清空内容。容器移除时会执行 `Close`，要销毁并退回内容则应在删除前显式处理掉落和锁格。改格数或收紧过滤前先在备份档迁移物品，读档会按旧格号调用 `GiveItem`，拒收时可能落地。[换装](../../raw/current/scripts/components/inventory.lua#L1349-L1365) · [移除](../../raw/current/scripts/components/container.lua#L1086-L1087) · [锁格](../../raw/current/scripts/components/container.lua#L182-L189) · [读档](../../raw/current/scripts/components/container.lua#L996-L1001) · [失败处理](../../raw/current/scripts/components/container.lua#L557-L566)

**待执行检查**。在隔离测试世界由管理员在服务端逐条执行 `c_spawn("my_mod_pack")`、`c_spawn("carrot")`、`c_spawn("flint")`。用空身体槽的普通角色拾取背包，确认八格、穿戴图和首开日志。向空格放胡萝卜应允许，燧石应被拒。用同批、同环境的胡萝卜对照包内外新鲜度，再测卸装末关、换装、重载及第二位客户端接手。[生成](../../raw/current/scripts/consolecommands.lua#L208-L215) · [拾取装备](../../raw/current/scripts/actions.lua#L936-L951) · [蔬果类型](../../raw/current/scripts/prefabs/veggies.lua#L599-L604) · [燧石类型](../../raw/current/scripts/prefabs/flint.lua#L42-L43)

验证记录（Steam buildid 26797476）核对了双端注册与布局、物品过滤、开闭回调、穿脱、直接持有者保鲜、溢出栏和读档入口。未覆盖旧档迁移实现、皮肤、海上漂浮及第三方槽位实现。未启动游戏，资源按原版声明与调用核验，未检安装包内容、引擎内部及联机表现。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
