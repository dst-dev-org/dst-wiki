---
title: 角色与物品换肤、技能树注册与恢复
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 为自定义角色注册一项可撤销的节食技能并切换普通形态外观，让样品在丢下时换装，区分本机预览、官方皮肤校验与技能恢复。
aliases: [自定义角色技能树, 角色换肤, 物品皮肤回调, 本地换图标, 技能洗点与重生, character-skins-and-skilltree]
tags: [cookbook, modding, prefab, item, callback, ui, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modutil.lua
  - mainfunctions.lua
  - gamelogic.lua
  - prefablist.lua
  - prefabs.lua
  - prefabskins.lua
  - prefabskin.lua
  - prefabs/skinprefabs.lua
  - prefabs/backpack.lua
  - prefabs/wurt.lua
  - prefabs/log.lua
  - prefabs/boards.lua
  - standardcomponents.lua
  - prefabs/player_common.lua
  - prefabs/player_common_extensions.lua
  - stategraph.lua
  - stategraphs/SGwilson.lua
  - prefabs/skilltree_defs.lua
  - prefabs/skilltree_wilson.lua
  - skilltreedata.lua
  - skinsutils.lua
  - simutil.lua
  - strings.lua
  - tuning.lua
  - networking.lua
  - networkclientrpc.lua
  - util/sourcemodifierlist.lua
  - components/skilltreeupdater.lua
  - components/experiencecollector.lua
  - components/playerinspectable.lua
  - components/skinner.lua
  - components/hunger.lua
  - components/builder.lua
  - components/inventory.lua
  - components/inventory_replica.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - entityscript.lua
  - consolecommands.lua
  - util.lua
  - widgets/itemtile.lua
  - widgets/redux/loadoutselect.lua
  - widgets/redux/skilltreebuilder.lua
  - widgets/redux/skilltreewidget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 角色与物品换肤、技能树注册与恢复

## 适用条件

要做三种不同范围的外观变化，先选谁持有状态。

| 需求 | 持有者与恢复时机 |
|---|---|
| 木匠学会“省粮”时换围裙，普通饥饿消耗再乘 0.9 | 主模拟从技能回调派生效果，恢复有效选择时重建，复活时按原版变身时序恢复外观。 |
| 同一件样品在木头和木板外观间切换 | 自定义 Prefab 保存布尔值。主模拟改动画和物品栏图标，读档按值重建。 |
| 只看另一张图标 | 本机物品副本临时覆盖，关闭预览时清除。 |

前两项要求服务端和客户端加载相同代码及资源。沿用 [[cookbook/custom-character#最小-demo|木匠角色与双端声明]]，角色键为 `my_mod_carpenter`，没有官方主体皮肤或其他形态控制器。自备与玩家符号布局兼容的 `anim/my_mod_apron.zip`，包内 build 为 `my_mod_apron`。只做物品可独立取下面的物品登记和 Prefab，沿用两端加载声明，无需围裙。

## 最小 demo

### modmain.lua 接入新树

追加到角色登记后，启动时只执行一次，勿放在主模拟判断内。模组入口先于 `TheSkillTree` 建立与读档，直接取定义模块，回调收到玩家后再碰世界和组件。[加载次序](../../raw/current/scripts/main.lua#L399) [技能实例](../../raw/current/scripts/main.lua#L424-L426) [模组环境](../../raw/current/scripts/mods.lua#L263-L289) [运行入口](../../raw/current/scripts/mods.lua#L539-L544)

```lua
local character = "my_mod_carpenter"
local key = "my_mod_frugal"
local defs = GLOBAL.require("prefabs/skilltree_defs")
GLOBAL.assert(defs.SKILLTREE_DEFS[character] == nil, "skill tree already exists")

Assets = Assets or {}
Assets[#Assets + 1] = GLOBAL.Asset("ANIM", "anim/my_mod_apron.zip")
GLOBAL.STRINGS.SKILLTREE.PANELS.MY_MOD_WOODWORK = "木工"

local function RefreshLook(inst)
    if inst:HasTag("playerghost") or (inst.sg ~= nil and inst.sg:HasStateTag("ghostbuild")) then
        return
    end
    inst:ApplySkinOverrides()
end

local function Enable(inst, fromload)
    inst.components.hunger.burnratemodifiers:SetModifier(inst, 0.9, key)
    inst.overrideskinmodebuild = "my_mod_apron"
    RefreshLook(inst)
end

local function Disable(inst, fromload)
    inst.components.hunger.burnratemodifiers:RemoveModifier(inst, key)
    if inst.overrideskinmodebuild == "my_mod_apron" then
        inst.overrideskinmodebuild = nil
        RefreshLook(inst)
    end
end

defs.CreateSkillTreeFor(character, {
    [key] = {
        title = "省粮",
        desc = "穿上工作围裙，通常的饥饿消耗降低 10%。",
        icon = "wilson_alchemy_1",
        pos = { 0, 110 },
        group = "my_mod_woodwork",
        tags = { "my_mod_woodwork" },
        root = true,
        defaultfocus = true,
        onactivate = Enable,
        ondeactivate = Disable,
    },
})
defs.SKILLTREE_ORDERS[character] = { { "my_mod_woodwork", { 0, 150 } } }

AddPrefabPostInit(character, function(inst)
    if GLOBAL.TheWorld.ismastersim then
        -- 仅作补充。变身中的重绘留给状态图。
        inst:ListenForEvent("ms_respawnedfromghost", RefreshLook)
    end
end)
```

- **注册与布局。** 原版 `BuildAllData` 按内置名单加载 `prefabs/skilltree_<角色键>`，将构建函数返回的 `SKILLS` 交给 `CreateSkillTreeFor(characterprefab, skills)`，再分别写顺序、背景配置与自定义函数。模组创建同名文件不会自动入名单。这里调用模块导出函数建新树，另填 `SKILLTREE_ORDERS`。不要覆盖已有角色的整张树。[原版名单及调用](../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L315) [模块导出](../../raw/current/scripts/prefabs/skilltree_defs.lua#L334-L340) [原版返回结构](../../raw/current/scripts/prefabs/skilltree_wilson.lua#L484-L486)
- **界面。** 装扮页按角色键查树。节点按 `group` 分组，标题取组名大写键，顺序表第二项放标题坐标，节点各有 `pos`。选择一个默认焦点。示例借用原版图标，缺少角色背景时控件打印提示并用后备图。[装扮页](../../raw/current/scripts/widgets/redux/loadoutselect.lua#L238-L246) [分组](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L555-L560) [标题表](../../raw/current/scripts/strings.lua#L17797-L17808) [标题](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L526-L543) [坐标](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L498-L508) [焦点](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L298-L301) [原版图标](../../raw/current/scripts/prefabs/skilltree_wilson.lua#L16-L24) [背景回退](../../raw/current/scripts/widgets/redux/skilltreewidget.lua#L37-L44)
- **持续效果。** 玩家已有 `skilltreeupdater`、`hunger` 与 `skinner`。同一玩家和键重复设置覆盖原项，撤销时只删该键。倍率参与常规扣减，饥饿暂停时跳过。不要在激活回调重复发道具或累计乘写基础值。[更新器](../../raw/current/scripts/prefabs/player_common.lua#L2519) [饥饿](../../raw/current/scripts/prefabs/player_common.lua#L2764-L2766) [外观](../../raw/current/scripts/prefabs/player_common.lua#L2835) [倍率签名](../../raw/current/scripts/util/sourcemodifierlist.lua#L64) [同键覆盖](../../raw/current/scripts/util/sourcemodifierlist.lua#L78-L97) [撤销](../../raw/current/scripts/util/sourcemodifierlist.lua#L103-L121) [消耗](../../raw/current/scripts/components/hunger.lua#L146-L154)
- **外观撤销。** 本例独占 `overrideskinmodebuild`。`ApplySkinOverrides` 在这里回到 `wilson` bank，将该字段作为普通形态的默认 build。模式已有皮肤数据时数据优先。激活、撤销和复活监听都经 `RefreshLook`，遇到实体标签 `playerghost` 或状态标签 `ghostbuild` 就跳过即时重绘。监听随实体移除。[原版设置](../../raw/current/scripts/prefabs/wurt.lua#L149-L150) [清除](../../raw/current/scripts/prefabs/wurt.lua#L171-L172) [重绘](../../raw/current/scripts/prefabs/player_common.lua#L1825-L1830) [优先级](../../raw/current/scripts/components/skinner.lua#L470-L477) [状态标签](../../raw/current/scripts/stategraph.lua#L616-L617) [注册](../../raw/current/scripts/modutil.lua#L593-L598) [执行](../../raw/current/scripts/mainfunctions.lua#L392-L397) [清理](../../raw/current/scripts/entityscript.lua#L1753)
- **复活时序。** `DoActualRez` 在 `source` 非空和怀表物品分支已主动调用 `ApplySkinOverrides`。进入 `reviver_rebirth` 的分支则先用 `ghost` bank 播变身动画，随后移除 `playerghost` 并发出 `ms_respawnedfromghost`，此时仍有 `ghostbuild`。让状态图在第 88 帧读取当前覆盖值并恢复外观，退出时还会重绘以处理打断。示例的复活监听只补绘，不重新加点。[复活源](../../raw/current/scripts/prefabs/player_common_extensions.lua#L359-L362) [怀表与变身分支](../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [事件](../../raw/current/scripts/prefabs/player_common_extensions.lua#L427-L430) [入态](../../raw/current/scripts/stategraphs/SGwilson.lua#L15438-L15462) [切换帧](../../raw/current/scripts/stategraphs/SGwilson.lua#L15472-L15478) [退出](../../raw/current/scripts/stategraphs/SGwilson.lua#L15500-L15508)

### modmain.lua 登记样品

在同一文件顶层追加。样品是独立物品，只有外观借用木头和木板。[模组资源入口](../../raw/current/scripts/mods.lua#L654-L679)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_sample"
GLOBAL.STRINGS.NAMES.MY_MOD_SAMPLE = "木工样品"
GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_SAMPLE = "丢在地上会翻面。"
```

### scripts/prefabs/my_mod_sample.lua

```lua
local assets = {
    Asset("ANIM", "anim/log.zip"),
    Asset("ANIM", "anim/boards.zip"),
}

local function Draw(inst, flat)
    local look = flat and "boards" or "log"
    inst.AnimState:SetBank(look)
    inst.AnimState:SetBuild(look)
    inst.AnimState:PlayAnimation("idle")
end

local function Apply(inst, flat)
    inst.my_mod_flat = flat
    Draw(inst, flat)
    inst.components.inventoryitem:ChangeImageName(flat and "boards" or "log")
end

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    Draw(inst, false)
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inspectable")
    inst:AddComponent("inventoryitem")
    Apply(inst, false)
    inst.components.inventoryitem:SetOnDroppedFn(function(item)
        Apply(item, not item.my_mod_flat)
    end)
    inst.OnSave = function(item, data)
        data.my_mod_flat = item.my_mod_flat
    end
    inst.OnLoad = function(item, data)
        Apply(item, data ~= nil and data.my_mod_flat == true)
    end
    return inst
end

return Prefab("my_mod_sample", fn, assets)
```

两端先建共同外观。主模拟接管丢弃和恢复，`OnDropped` 在抛出物理处理后调用回调，再推 `ondropped`，不用同时监听两次。任何经过该入口的丢落都能翻面。状态随物品保存，旧档缺字段取木头面。不要从动画反推玩法状态。[木头](../../raw/current/scripts/prefabs/log.lua#L3-L17) [木板](../../raw/current/scripts/prefabs/boards.lua#L3-L17) [物理](../../raw/current/scripts/standardcomponents.lua#L379-L387) [背包丢弃](../../raw/current/scripts/components/inventory.lua#L733-L743) [回调槽](../../raw/current/scripts/components/inventoryitem.lua#L293-L294) [时序](../../raw/current/scripts/components/inventoryitem.lua#L386-L392) [保存](../../raw/current/scripts/entityscript.lua#L1957-L1958) [加载](../../raw/current/scripts/entityscript.lua#L2019-L2020)

## 按需求扩展

### 只在本机换图标

把木头面的样品放进远端玩家主栏第一格。本地控制台用 `ThePlayer.replica.inventory:GetItemInSlot(1)` 取得物品，确认仍为该样品且没有其他覆盖。对它的 `replica.inventoryitem` 调 `OverrideImage("boards")` 预览，关闭时对同一副本调 `OverrideImage(nil)` 撤销。参数不带扩展名。这个覆盖只影响本机，客户端图像映射仍可优先。主模拟的 `ChangeImageName` 则通过副本写网络图像字段。见 [[reference/components/inventoryitem#生命周期|物品生命周期]]。[取槽](../../raw/current/scripts/components/inventory_replica.lua#L316-L320) [临时图与优先级](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L156) [更新通知](../../raw/current/scripts/widgets/itemtile.lua#L188-L198) [界面取图](../../raw/current/scripts/widgets/itemtile.lua#L64-L72) [主模拟换图](../../raw/current/scripts/components/inventoryitem.lua#L470-L472) [副本接线](../../raw/current/scripts/components/inventoryitem.lua#L5-L6)

### 接入官方外观时先查所有权和回调

1. `prefabskins.lua` 的 `PREFAB_SKINS[基础键]` 列出候选。构造基础 Prefab 时会把当时的候选加入依赖。`prefablist.lua` 列出的 `skinprefabs` 文件另用 `CreatePrefabSkin(name, info)` 构造标记为 `is_skin` 的记录。只改候选列表既不生成记录，也不授予所有权。[列表](../../raw/current/scripts/prefabskins.lua#L163-L168) [依赖](../../raw/current/scripts/prefabs.lua#L14-L16) [入口](../../raw/current/scripts/prefablist.lua#L1164) [加载](../../raw/current/scripts/gamelogic.lua#L235-L239) [构造](../../raw/current/scripts/prefabskin.lua#L4074-L4091)
2. **角色。** 原版 `base` 记录可用 `skins.normal_skin`、`skins.ghost_skin` 映射形态。普通出生校验中，原版有效角色的同名 `_none` 走默认分支，其他主体要查拥有权及列表。只命中模组名单时主体保留 `nil`，四个服装槽分别校验。落地时 `SetSkinName` 读记录，`SetSkinMode` 重绘，`SetSkinsOnAnim` 会清服装符号覆盖。换衣等再次重绘时可能丢失本例传入的默认 build，接入其他形态系统时应统一管理重绘。见 [[reference/components/skinner#模式重绘与事件顺序|外观重绘]]。[形态记录](../../raw/current/scripts/prefabs/skinprefabs.lua#L18395-L18402) [校验](../../raw/current/scripts/networking.lua#L214-L245) [落地](../../raw/current/scripts/networking.lua#L252-L259) [记录读取](../../raw/current/scripts/components/skinner.lua#L577-L589) [符号清理](../../raw/current/scripts/components/skinner.lua#L43-L50) [换衣重绘](../../raw/current/scripts/components/skinner.lua#L626-L627)
3. **物品。** 普通制作菜单把产品键和请求皮肤交给 `ValidateRecipeSkinRequest`。非空皮肤需通过拥有权、产品列表与活动锁，否则返回 `nil`。生成还要看配方的 `chooseskin`。另一路 `SpawnPrefab` 的 `IsItemId` 只是查类别表，不能据此判定拥有权。[菜单](../../raw/current/scripts/components/builder.lua#L1053-L1054) [验证](../../raw/current/scripts/networking.lua#L173-L182) [生成](../../raw/current/scripts/components/builder.lua#L723) [传入引擎](../../raw/current/scripts/mainfunctions.lua#L429-L437) [类别表](../../raw/current/scripts/skinsutils.lua#L58-L59) [查键](../../raw/current/scripts/skinsutils.lua#L606-L612)
4. **追到清理。** 以背包列表首项 `backpack_advent` 为例，`item` 记录的 `init_fn(inst, skin_custom)` 转给背包初始化函数。构造器为非 `base` 或 NPC 基础外观从全局按基础键拼接 `_clear_fn` 取清理函数。背包清理恢复 build 与图标，释放附加回调。穿脱另在持有者身上覆盖和清除符号。[记录](../../raw/current/scripts/prefabs/skinprefabs.lua#L1223-L1230) [清理入口](../../raw/current/scripts/prefabskin.lua#L4157-L4161) [普通初始化](../../raw/current/scripts/prefabskin.lua#L106-L120) [背包接线](../../raw/current/scripts/prefabskin.lua#L144-L171) [恢复默认](../../raw/current/scripts/prefabskin.lua#L130-L133) [穿脱](../../raw/current/scripts/prefabs/backpack.lua#L155-L189)

### 扩充节点并保持两端一致

- `CreateSkillTreeFor` 对按序遍历到的普通节点从 0 分配 `rpc_id`，写反查表和定义。初始选择只用首个位域，注册代码在计数达到 32 时已警告。小树留足余量，双端用同一批键，别按玩家配置改变定义。新键首次写入定义表会标记 `modded`，保存开启时仍有本机存储路径，不能依赖原版角色的在线写回。[编号顺序](../../raw/current/scripts/prefabs/skilltree_defs.lua#L9-L15) [计数](../../raw/current/scripts/prefabs/skilltree_defs.lua#L32-L40) [反查](../../raw/current/scripts/prefabs/skilltree_defs.lua#L93-L98) [位域](../../raw/current/scripts/skilltreedata.lua#L81-L99) [新键标记](../../raw/current/scripts/prefabs/skilltree_defs.lua#L317-L320) [写回条件](../../raw/current/scripts/skilltreedata.lua#L371-L379) [本机存储](../../raw/current/scripts/skilltreedata.lua#L300-L310)
- **让后继技能可点。** 普通技能任选其一时，从各上游用 `connects` 指向同一后继。要同时满足多项条件，给每项定义带 `lock_open` 的锁节点，再把这些锁的键列入后继的 `locks`。前置必须存在，后继不要标成根。数据校验对每项接受已学技能或已开的锁，但可写面板只给已学普通技能标记 `activated`，检查 `locks` 时要求每项都有 `lock_open` 真值。直接把普通技能键列入 `locks` 会使后继无法激活。见 [[reference/mechanisms/wilson-skilltree#关键流程|原版技能实例]]。[前置生成](../../raw/current/scripts/prefabs/skilltree_defs.lua#L45-L79) [数据校验](../../raw/current/scripts/skilltreedata.lua#L413-L436) [面板判定](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L679-L698) [激活按钮](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L865-L869) [原版锁与后继](../../raw/current/scripts/prefabs/skilltree_wilson.lua#L333-L387)
- 自制背景和图标先登记资源，再调用模组环境的 `RegisterSkilltreeBGForCharacter(atlas, charactername)` 与 `RegisterSkilltreeIconsAtlas(atlas, tex)`。前者追加 `_background.tex`，后者传完整元素名，节点 `icon` 本身不带 `.tex`。[公开入口](../../raw/current/scripts/modutil.lua#L964-L971) [控件拼名](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L471-L473) [背景查询](../../raw/current/scripts/simutil.lua#L804-L813) [图标查询](../../raw/current/scripts/simutil.lua#L845-L851)

## 边界与验证

### 按时间检查加点与重生

1. 新角色先积累经验。普通玩家工厂挂经验收集器，按 `TOTAL_DAY_TIME` 周期检查有无该树，再加 1 经验。首点阈值为 3。可写界面在可用点数大于零、节点可激活且未激活时提供按钮。前端用 `TheSkillTree`，游戏内本人用 `skilltreeupdater`。[挂载](../../raw/current/scripts/prefabs/player_common.lua#L2860) [周期](../../raw/current/scripts/components/experiencecollector.lua#L3-L22) [阈值](../../raw/current/scripts/tuning.lua#L7040-L7041) [点数](../../raw/current/scripts/skilltreedata.lua#L58-L78) [对象](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L608-L621) [按钮](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L865-L871)
2. 游戏内成功加点时，远端本人先发本地事件并按编号请求，主模拟有实际变更才执行节点回调。托管本人的成功分支两侧都走。校验失败会回滚本次数据变动。不要让客户端事件再扣一次或再加倍率。其他玩家的查看数据还经过 `playerinspectable`。[数据层](../../raw/current/scripts/skilltreedata.lua#L127-L144) [分端](../../raw/current/scripts/components/skilltreeupdater.lua#L73-L107) [挂查看组件](../../raw/current/scripts/prefabs/player_common.lua#L2730) [查看数据](../../raw/current/scripts/components/playerinspectable.lua#L11-L27)
3. 新出生先把选择位域静默装入并缓存，静默时没有激活回调。读档也只先留编码数据。握手发送状态时，适用角色的缓存经当前经验校验，成功才静默移除所列技能、恢复非静默后重激活。此时 `fromload` 取跳过验证标志，不能当作严格的读档判据。服务端 `ms_skilltreeinitialized` 和客户端 `skilltreeinitialized_client` 表示握手阶段，单凭事件不能断定某个节点恢复成功。[提交](../../raw/current/scripts/mainfunctions.lua#L2055-L2073) [出生](../../raw/current/scripts/networking.lua#L266-L267) [缓存与重激](../../raw/current/scripts/components/skilltreeupdater.lua#L237-L284) [握手](../../raw/current/scripts/prefabs/player_common_extensions.lua#L1073-L1100)
4. 选角界面有已激活技能时可洗点，`RespecSkills` 清该角色的激活表并更新保存状态，不会逐个调用世界实体的 `ondeactivate`。客户端发取消请求时服务端分支没有执行取消，反向客户端处理则支持取消。若自建游戏内洗点，须由主模拟校验并确认成功撤销，先处理依赖节点。见 [[reference/components/skilltreeupdater#关键接口|技能查询与操作]]。[按钮条件](../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L842-L847) [洗点调用](../../raw/current/scripts/widgets/redux/skilltreewidget.lua#L184-L186) [数据处理](../../raw/current/scripts/skilltreedata.lua#L20-L22) [服务端接收](../../raw/current/scripts/networkclientrpc.lua#L1189-L1204) [客户端接收](../../raw/current/scripts/networkclientrpc.lua#L1520-L1531) [撤销回调](../../raw/current/scripts/components/skilltreeupdater.lua#L120-L148)

### 测试与撤回

- 激活前后比较同条件饥饿消耗和围裙，重连并复活复查倍率只算一次。走 `reviver_rebirth` 时，检查变身动画在切换帧前仍使用幽灵外观。再从选角洗点，用新出生角色复查基础外观和消耗。不要用仍保留旧选择的世界会话替代新出生测试。
- 隔离世界主模拟控制台执行 `c_spawn("my_mod_sample")`，在陆地拾取、丢下两轮，对照另一客户端的地面动画与重新拾取后的图标。翻到木板面再存读档。撤回先清本机覆盖，移除测试物品，换回无依赖角色后再撤掉代码和资源，两端重新启动。[命令](../../raw/current/scripts/consolecommands.lua#L208-L216) [生成位置](../../raw/current/scripts/util.lua#L20-L27)

Steam build `26797476` 已核对皮肤记录与 Lua 校验、角色重绘、物品翻面与存取、技能注册及握手。Steam build `27075228` 复核背包候选、注册与清理回调、角色形态记录及技能标题表，其余示例所用接口沿用原审阅。未运行游戏，未验证引擎内皮肤回调调度、账号服务、自制资产、跨分片恢复或实际联机表现。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
