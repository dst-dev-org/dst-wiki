---
title: 自定义食材、锅中料理与香料调味
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 让新食材在烹饪锅和便携烹饪锅煮出指定料理，为四种原版香料分别登记调味产物，衔接锅内和收取后的新鲜度。
aliases: [新增食材, 自定义料理, 便携锅食谱, 香料站调味, 料理保鲜, food-and-cooking]
tags: [cookbook, food, item, recipe, modding, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - networking.lua
  - modutil.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - standardcomponents.lua
  - constants.lua
  - tuning.lua
  - containers.lua
  - actions.lua
  - componentactions.lua
  - cooking.lua
  - preparedfoods.lua
  - preparedfoods_warly.lua
  - preparednonfoods.lua
  - spicedfoods.lua
  - cookbookdata.lua
  - prefabs/veggies.lua
  - prefabs/preparedfoods.lua
  - prefabs/spices.lua
  - prefabs/cookpot.lua
  - prefabs/portablecookpot.lua
  - prefabs/portablespicer.lua
  - prefabs/table_winters_feast.lua
  - prefabs/warly.lua
  - prefabs/player_common_extensions.lua
  - components/stewer.lua
  - components/playeractionpicker.lua
  - components/tradable.lua
  - components/trader.lua
  - components/shelf.lua
  - components/edible.lua
  - components/eater.lua
  - components/foodmemory.lua
  - components/perishable.lua
  - components/preserver.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/inspectable.lua
  - components/stackable.lua
  - simutil.lua
  - consolecommands.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 自定义食材、锅中料理与香料调味

## 适用条件

在已有 DST 世界模组里新增“酸莓”。烹饪锅或已部署的便携烹饪锅里，四格各放一份酸莓，煮出一份“酸莓酱”。收取后可以直接吃，也能在便携香料站选一种原版香料调味。用能操作相应设备的角色，示例不改变角色权限、生成地或采集掉落。[锅名](../../raw/current/scripts/languages/chinese_s.po#L344425-L344427) [便携锅名](../../raw/current/scripts/languages/chinese_s.po#L349980-L349982) [香料站名](../../raw/current/scripts/languages/chinese_s.po#L349995-L349997)

先分清三个问题。能否投料看食材表，能煮出什么看当前锅的配方表，收取后能吃什么、多久腐败看实际生成的 Prefab。原版把 `preparedfoods.lua` 中的数据同时交给料理注册和物品工厂。这里建一份自己的数据供两边读，不改原版表。[锅具登记](../../raw/current/scripts/cooking.lua#L189-L215) [原版果酱](../../raw/current/scripts/preparedfoods.lua#L252-L263) [物品工厂入口](../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)

## 最小 demo

### 两端登记

已有 `modinfo.lua` 保留其余字段，确保服务器和客户端都加载同一版。见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]]、[客户端启用](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

在 `modmain.lua` 顶层合并下段。`PrefabFiles` 追加文件名，模块在 `scripts/` 下。注册函数由模组环境注入，游戏全局通过 `GLOBAL.` 读取。替换 `my_mod_` 时一并替换模块名、文件名、配方键及测试条件。不要用主模拟判断包住投料和配方登记。[模组环境](../../raw/current/scripts/mods.lua#L273-L292) [模块路径](../../raw/current/scripts/mods.lua#L526-L545) [烹饪入口](../../raw/current/scripts/modutil.lua#L636-L652) [Prefab 文件加载](../../raw/current/scripts/mods.lua#L654-L663)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_foods"

AddIngredientValues({ "my_mod_berry" }, { fruit = 0.5 }, false, false)
local foods = GLOBAL.require("my_mod_food_data")
for _, data in GLOBAL.ipairs(foods) do
    GLOBAL.STRINGS.NAMES[GLOBAL.string.upper(data.name)] = data.label
    if data.spice then
        AddCookerRecipe("portablespicer", data)
    elseif data.test then
        AddCookerRecipe("cookpot", data)
        AddCookerRecipe("portablecookpot", data)
    end
end
```

### 食材、主菜和调味数据

新建 `scripts/my_mod_food_data.lua`。每种调味结果有独立的名称和测试函数。只读取原版调味果酱的香料效果与依赖，保留自定的基础三维、名称和保质期。`no_cookbook` 跳过本例的烹饪指南条目，省去自制指南图标。[调味数据生成](../../raw/current/scripts/spicedfoods.lua#L25-L45) [温度与回调](../../raw/current/scripts/spicedfoods.lua#L47-L81) [指南登记条件](../../raw/current/scripts/cooking.lua#L9-L29)

```lua
local berry = {
    name = "my_mod_berry", label = "酸莓",
    health = 1, hunger = 6, sanity = 0, perishtime = TUNING.PERISH_FAST,
}

local jam = {
    name = "my_mod_jam", label = "酸莓酱",
    health = 8, hunger = 35, sanity = 5, perishtime = TUNING.PERISH_MED,
    test = function(cooker, names, tags)
        return names.my_mod_berry == 4 and (tags.fruit or 0) >= 2
    end,
    priority = 60, weight = 1, cooktime = 0.5, no_cookbook = true,
    overridebuild = "cook_pot_food", overridesymbolname = "jammypreserves",
}

local originals = require("spicedfoods")
local function Season(key, label)
    local effect = originals["jammypreserves_" .. key]
    return {
        name = jam.name .. "_" .. key, basename = jam.name, label = label,
        health = jam.health, hunger = jam.hunger, sanity = jam.sanity,
        perishtime = jam.perishtime,
        test = function(cooker, names, tags)
            return names[jam.name] == 1 and names[key] == 1
        end,
        priority = 100, weight = 1, cooktime = 0.12,
        overridebuild = jam.overridebuild, overridesymbolname = jam.overridesymbolname,
        spice = effect.spice, oneatenfn = effect.oneatenfn, prefabs = effect.prefabs,
        temperature = effect.temperature, temperatureduration = effect.temperatureduration,
        nochill = effect.nochill,
    }
end

return {
    berry, jam,
    Season("spice_garlic", "蒜香酸莓酱"),
    Season("spice_sugar", "甜味酸莓酱"),
    Season("spice_chili", "辣味酸莓酱"),
    Season("spice_salt", "咸味酸莓酱"),
}
```

### 一份工厂生成六种物品

新建 `scripts/prefabs/my_mod_foods.lua`。用原版浆果和果酱的贴图、动画作占位。换美术时一起检查地面 `swap_food`、锅里 `swap_cooked` 和物品栏图标。调味版另用 `plate_food`、香料覆盖图和果酱底图。Prefab 文件在游戏环境执行，返回各个 `Prefab`。[构造与资源参数](../../raw/current/scripts/prefabs.lua#L6-L17) [文件多返回值](../../raw/current/scripts/mainfunctions.lua#L188-L202) [浆果资源](../../raw/current/scripts/prefabs/veggies.lua#L391-L395) [果酱与调味资源](../../raw/current/scripts/prefabs/preparedfoods.lua#L7-L22) [原版呈现](../../raw/current/scripts/prefabs/preparedfoods.lua#L39-L73)

```lua
local function MakeFood(data)
    local dish = data.test ~= nil
    local garnish = data.spice and string.lower(data.spice)
    local bank = garnish and "plate_food" or (dish and "cook_pot_food" or "berries")
    local image = dish and data.overridesymbolname or "berries"
    local assets = {
        Asset("ANIM", "anim/" .. bank .. ".zip"),
        Asset("INV_IMAGE", image),
    }
    if garnish then
        table.insert(assets, Asset("ANIM", "anim/cook_pot_food.zip"))
        table.insert(assets, Asset("ANIM", "anim/spices.zip"))
        table.insert(assets, Asset("INV_IMAGE", garnish .. "_over"))
    end
    local deps = { "spoiled_food" }
    for _, name in ipairs(data.prefabs or {}) do
        table.insert(deps, name)
    end

    local function fn()
        local inst = CreateEntity()
        inst.entity:AddTransform()
        inst.entity:AddAnimState()
        inst.entity:AddNetwork()
        MakeInventoryPhysics(inst)
        inst.AnimState:SetBank(bank)
        inst.AnimState:SetBuild(bank)
        inst.AnimState:PlayAnimation("idle")
        if dish then
            inst:AddTag("preparedfood")
            inst.AnimState:OverrideSymbol("swap_food", data.overridebuild, image)
        end
        if garnish then
            inst:AddTag("spicedfood")
            inst.AnimState:OverrideSymbol("swap_garnish", "spices", garnish)
            local tex = image .. ".tex"
            inst.inv_image_bg = { image = tex, atlas = GetInventoryItemAtlas(tex) }
        end
        inst.entity:SetPristine()
        if not TheWorld.ismastersim then
            return inst
        end

        inst.food_basename = data.basename
        inst:AddComponent("inspectable")
        inst.components.inspectable:SetDescription(dish and "还带着些酸味。" or "煮一锅试试。")
        inst:AddComponent("inventoryitem")
        inst.components.inventoryitem:ChangeImageName(garnish and garnish .. "_over" or image)
        inst:AddComponent("stackable")
        inst.components.stackable.maxsize = TUNING.STACK_SIZE_SMALLITEM

        inst:AddComponent("edible")
        local edible = inst.components.edible
        edible.foodtype = FOODTYPE.VEGGIE
        edible.healthvalue = data.health
        edible.hungervalue = data.hunger
        edible.sanityvalue = data.sanity
        edible.spice = data.spice
        edible.temperaturedelta = data.temperature or 0
        edible.temperatureduration = data.temperatureduration or 0
        edible.nochill = data.nochill
        edible:SetOnEatenFn(data.oneatenfn)

        inst:AddComponent("perishable")
        local perish = inst.components.perishable
        perish:SetPerishTime(data.perishtime)
        perish.onperishreplacement = "spoiled_food"
        perish:StartPerishing()
        return inst
    end

    return Prefab(data.name, fn, assets, deps)
end

local items = {}
for _, data in ipairs(require("my_mod_food_data")) do
    table.insert(items, MakeFood(data))
end
return unpack(items)
```

原料和成品都是 `FOODTYPE.VEGGIE`，只给成品加 `preparedfood`。玩家能否吃还取决于饮食和偏好，基础三维也会受腐败、食用者吸收等影响。`ChangeImageName` 传不含 `.tex` 的名字，副本补扩展名并找图集。[物品初始化](../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L147) [角色偏好](../../raw/current/scripts/prefabs/warly.lua#L35-L42) [偏好筛选](../../raw/current/scripts/components/eater.lua#L304-L321) [结算](../../raw/current/scripts/components/eater.lua#L211-L237) [图标](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L133) [图集](../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L168)

## 按需求扩展

- **允许混搭或熟料**。`names` 按别名归一后计格数，`tags` 累加食材值。改为只看 `tags.fruit` 会把普通浆果等也纳入。`AddIngredientValues` 重建同名条目，后两个布尔值只扩展 `_cooked`、`_dried` 食材键，实物和烤制、晾晒途径需另接。见 [[reference/api/cooking/add-ingredient-values#关键接口|食材值登记]]、[浆果贡献](../../raw/current/scripts/cooking.lua#L92-L93) 和 [计数](../../raw/current/scripts/cooking.lua#L217-L230)。
- **只在便携锅出菜**。删掉 `cookpot` 那行，保留 `portablecookpot`。普通锅和 `archive_cookpot` 仍会接受这种食材，按各自已有配方选方。便携物品 `portablecookpot_item` 不是开煮用的键。见 [[reference/api/cooking/add-cooker-recipe#关键流程|按锅选方]]、[共用容器过滤](../../raw/current/scripts/containers.lua#L369-L390) 和 [部署](../../raw/current/scripts/prefabs/portablecookpot.lua#L325-L332)。
- **接入指南或改进食效果**。需要指南时补齐成品图标和条目数据，再去掉主菜的 `no_cookbook`。仅吃下带 `preparedfood` 的食物不会为未登记的产物补建有效条目。修改进食回调时保留原有香料回调，避免后一次设置覆盖前一次。见 [[reference/api/cooking/add-cooker-recipe#烹饪指南的条目与解锁|指南解锁]]、[[reference/components/edible#关键接口|进食回调]]、[统计入口](../../raw/current/scripts/prefabs/player_common_extensions.lua#L922-L927) 和 [有效性检查](../../raw/current/scripts/cookbookdata.lua#L147-L154)。
- **换保鲜容器**。物品的 `perishable` 会检查持有者的 `preserver` 等条件。调整保鲜速率见 [[reference/components/preserver#关键接口|持有者倍率]]，调整最大时长且保留比例见 [[reference/components/perishable#关键接口|保质期与剩余比例]]。[持有者分支](../../raw/current/scripts/components/perishable.lua#L63-L89)、[标签分支](../../raw/current/scripts/components/perishable.lua#L119-L125) [保留比例](../../raw/current/scripts/components/perishable.lua#L263-L267)

## 边界与验证

**能下锅却出错菜**。容器按 `IsCookingIngredient` 过滤且不接收整叠。正常烹饪动作检查满格，主模拟开煮时按锅名选方并销毁材料，完成后正常收取才生成产物。四份酸莓还满足原版果酱的测试，本例用更高的 `priority` 胜出。并列最高才一起按权重抽选，抽取循环直接减 `weight`，务必显式给正数。`cooktime` 是倍率，普通锅本例耗时 `BASE_COOK_TIME × 0.5` 秒，便携锅默认再乘 `0.8`。[动作门禁](../../raw/current/scripts/actions.lua#L2042-L2054) [筛选与抽取](../../raw/current/scripts/cooking.lua#L238-L287) [开煮](../../raw/current/scripts/components/stewer.lua#L142-L176) [收取](../../raw/current/scripts/components/stewer.lua#L276-L307) [便携锅](../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L290) [倍率](../../raw/current/scripts/tuning.lua#L4632)

**锅里空白或调味错配**。两种锅都显式指定 `overridebuild` 和 `overridesymbolname`，否则展示模组产物时可能按新名称找资源。未烧毁的香料站首格接受带 `preparedfood` 且无 `spicedfood` 的料理，排除 `wetgoop`，第二格需要 `spice`。这只检查能否放入。若只给主菜加标签却没登记调味配方，原版香料还能匹配低优先级的调味 `wetgoop`。新增香料也要补齐每种允许组合，避免无候选时开煮读空配方。[普通锅](../../raw/current/scripts/prefabs/cookpot.lua#L105-L109) [便携锅](../../raw/current/scripts/prefabs/portablecookpot.lua#L120-L124) [香料站](../../raw/current/scripts/prefabs/portablespicer.lua#L133-L156) [槽位](../../raw/current/scripts/containers.lua#L425-L431) [调味兜底](../../raw/current/scripts/spicedfoods.lua#L25-L36) [配方读取](../../raw/current/scripts/components/stewer.lua#L147-L148)

**锅内和背包分开计时**。本例各道料理的 `perishtime` 都是正数。设开煮时有 `perishable` 的各格平均新鲜度为 `p`，两种锅初始产物比例为 `(1 + p) / 2`。香料站开了 `keepspoilage`，只取平均值，原版香料自身不计入平均。煮好后，锅内保质时间为配方 `perishtime` 乘初始比例。尚未腐坏就收取，成品按初始比例乘锅内剩余时间占比继续腐败。别只填正的 `cookpot_perishtime` 而漏掉 `perishtime`，否则初始比例可能为 `nil`。[计算](../../raw/current/scripts/components/stewer.lua#L148-L165) [香料站设置](../../raw/current/scripts/prefabs/portablespicer.lua#L272-L279) [香料实体](../../raw/current/scripts/prefabs/spices.lua#L22-L49) [完工计时](../../raw/current/scripts/components/stewer.lua#L88-L99) [收取换算](../../raw/current/scripts/components/stewer.lua#L301-L305) [重启腐败任务](../../raw/current/scripts/components/perishable.lua#L321-L330)

**调味版还有哪些差异**。本例只读原版 `spicedfoods`，沃利的 `foodmemory` 按该表查基础菜名，所以这四种新调味版与原味各自计次。给实体填 `food_basename` 可供进食统计读取，不能合并这些记忆。见 [[reference/components/foodmemory#关键接口|重复料理记忆]]、[沃利](../../raw/current/scripts/languages/chinese_s.po#L354570-L354572) 和 [记忆键](../../raw/current/scripts/components/foodmemory.lua#L28-L42)。

**节庆餐桌为何没有放置动作**。本例未加 `tradable`。原版餐桌启用交易时有 `trader` 标签，沿用 `acceptnontradable = false`，没有 `alltrader`。普通玩家拿着这两类成品对准餐桌时，`inventoryitem` 不会为它提供 `GIVE` 候选，`preparedfood` 标签本身也不会生成该动作。餐桌的“放置”只是 `GIVE` 的显示文字。[物品动作收集](../../raw/current/scripts/components/playeractionpicker.lua#L215-L220) [普通物品分支](../../raw/current/scripts/componentactions.lua#L1438-L1455) [交易默认值](../../raw/current/scripts/components/trader.lua#L25-L31) [标签](../../raw/current/scripts/components/trader.lua#L1-L11) [餐桌接线](../../raw/current/scripts/prefabs/table_winters_feast.lua#L497-L504) [动作文字](../../raw/current/scripts/actions.lua#L2225-L2235) [译名](../../raw/current/scripts/languages/chinese_s.po#L1010-L1012)

若要试交付，在工厂的主模拟分支给成品加 `if dish then inst:AddComponent("tradable") end`。未骑乘的玩家这时可对有 `trader` 标签的餐桌取得 `GIVE` 候选。执行时还要通过交付检查，餐桌要求交易启用、无 `takeshelfitem` 且未着火或烧毁，本例成品的 `preparedfood` 满足食物条件。[原版料理](../../raw/current/scripts/prefabs/preparedfoods.lua#L157) [动作候选](../../raw/current/scripts/componentactions.lua#L1869-L1876) [执行](../../raw/current/scripts/actions.lua#L2322-L2329) [交付门禁](../../raw/current/scripts/prefabs/table_winters_feast.lua#L42-L52) [接收回调](../../raw/current/scripts/components/trader.lua#L129-L153)

交付成功后，原味和调味版都因没有 `wintersfeastcookedfood` 而被退回。餐桌先尝试换图，随即播放 `bump` 拒收动画、设置 `canfeast = false` 并安排弹出。原味按物品名和当前 build（`cook_pot_food`）找符号。调味版按 `_spice_` 拆出基础名 `my_mod_jam`，读取 `item.food_symbol_build` 或回退到 `item.AnimState:GetBuild()`（本例为 `plate_food`）。锅面替换字段不参与，补齐符号也不能让这道菜留桌开宴。[上架](../../raw/current/scripts/prefabs/table_winters_feast.lua#L136-L140) [上架回调](../../raw/current/scripts/components/shelf.lua#L34-L39) [换图与开宴分支](../../raw/current/scripts/prefabs/table_winters_feast.lua#L214-L235) [拒收动画](../../raw/current/scripts/prefabs/table_winters_feast.lua#L121-L133) [弹出](../../raw/current/scripts/prefabs/table_winters_feast.lua#L103-L114)

**待执行验收**。仅启用本例，用主机和远端各做一轮，收取时留空格，避免与已有物品合堆。

1. 用服务端控制台 `c_give("my_mod_berry", 4)` 备料。两种锅各煮一次，检查四格、锅面、收取名称和图标。把其中一份改成普通浆果，确认不出酸莓酱。[发放](../../raw/current/scripts/consolecommands.lua#L486-L505) [名称读取](../../raw/current/scripts/entityscript.lua#L840-L844)
2. 用不同新鲜度的材料，比较刚出锅、留锅一段时间、收取后进保鲜容器三种情况。例如 `p = 0.6` 时初始比例为 `0.8`，若锅内保质时间已过一半，收取比例约 `0.4`。再将成品分别配四种香料，核对调味名、再次调味被拒、进食效果及新鲜度。盐味对新鲜食物的生命倍率加 `0.25`，其他三种由进食回调尝试施加效果。[盐味](../../raw/current/scripts/tuning.lua#L4635-L4637) [生命计算](../../raw/current/scripts/components/edible.lua#L121-L142) [进食回调](../../raw/current/scripts/spicedfoods.lua#L5-L22)
3. 烹饪中及完工后分别存读档检查产物。撤销测试时清空锅具、香料站和自定义物品，备份后停用并重启两端。锅会保存产物名与剩余时间，本例不做运行中反注册或旧键迁移。[锅的存取](../../raw/current/scripts/components/stewer.lua#L203-L245)

核验范围为 Steam buildid 26797476 的投料与选方、六种物品构造、锅面展示、餐桌动作候选与交付后退菜、调味、进食记忆和保质换算。未覆盖额外香料、其他模组改表与原生网络实现。未检查安装资源实物，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
