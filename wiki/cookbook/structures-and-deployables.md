---
title: 建造建筑与部署套件
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 同一座木牌可由配方选址建造或随身套件部署，分别处理位置检查、扣料和物品消费，并实现锤拆、返料、燃毁与重建。
aliases: [新增可建造建筑, 新增可部署物, 放置虚影, 建筑套件, 建筑拆除返料, 烧毁重建, structures-and-deployables]
tags: [cookbook, prefab, modding, building, item, recipe, loot, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - networking.lua
  - mainfunctions.lua
  - prefabs.lua
  - prefabutil.lua
  - recipe.lua
  - recipes.lua
  - recipes_filter.lua
  - constants.lua
  - standardcomponents.lua
  - entityscript.lua
  - stringutil.lua
  - actions.lua
  - componentactions.lua
  - networkclientrpc.lua
  - widgets/widgetutil.lua
  - prefabs/homesign.lua
  - prefabs/boards.lua
  - prefabs/log.lua
  - prefabs/global.lua
  - prefabs/player_classified.lua
  - prefabs/mermthrone.lua
  - components/builder.lua
  - components/builder_replica.lua
  - components/playercontroller.lua
  - components/placer.lua
  - components/map.lua
  - components/deployable.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/workable.lua
  - components/lootdropper.lua
  - components/burnable.lua
  - components/constructionsite.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 建造建筑与部署套件

## 适用条件

已有 DST 世界模组，想让玩家在普通陆地上放一块可检查、能锤拆、会烧毁的“路标”。本例只借用木牌外观，不提供写字功能。按是否需要转交给别人，选择下面一条路径，也可以像示例一样同时提供两条。

| 玩家需求 | 配方产物 | 放置时由谁执行 |
|---|---|---|
| 现在选址，取消后自己再放 | `my_mod_post` 建筑，配方含 `placer` | 人物 `builder` 先缓冲制作，再按选点完成建造 |
| 先做出来，带走或交给其他人 | `my_mod_post_kit` 单件物品，配方不填 `placer` | 套件的 `deployable.ondeploy` 生成同一种建筑，成功后移除套件 |

两条路径的材料成本均为 2 个木头，按无折扣、非自由制作估算。原版参照为 [木牌](../../raw/current/scripts/languages/chinese_s.po#L346690-L346692)、[木头](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557) 和 [木板](../../raw/current/scripts/languages/chinese_s.po#L342320-L342322)。先看 [[reference/components/placer#本地判断与执行分工|预览与执行分工]] 可区分两种虚影。

## 最小 demo

### 双端入口

保留已有 `modinfo.lua` 元信息，采用下面两项，让客户端和服务器都加载配方与实体定义。详见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]] 和 [客户端启用](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

将以下内容合并到 `modmain.lua` 顶层。保留其他文件条目，新增文件填一次。`AddRecipe2` 和 `Ingredient` 是模组入口提供的名字，游戏常量和字符串从 `GLOBAL.` 取。[环境](../../raw/current/scripts/mods.lua#L263-L292) [文件遍历](../../raw/current/scripts/mods.lua#L654-L663) [注册接口](../../raw/current/scripts/modutil.lua#L732-L756) [材料](../../raw/current/scripts/modutil.lua#L834) [分类键](../../raw/current/scripts/recipes_filter.lua#L47)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_post"

local strings = GLOBAL.STRINGS
strings.NAMES.MY_MOD_POST = "路标"
strings.RECIPE_DESC.MY_MOD_POST = "在这里立一块路标。"
strings.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_POST = "我记得这条路。"
strings.NAMES.MY_MOD_POST_KIT = "路标套件"
strings.RECIPE_DESC.MY_MOD_POST_KIT = "带到目的地再立起来。"
strings.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_POST_KIT = "还差选个位置。"

AddRecipe2("my_mod_post", { Ingredient("log", 2) }, GLOBAL.TECH.NONE, {
    placer = "my_mod_post_placer",
    min_spacing = 2,
    image = "homesign.tex",
}, { "STRUCTURES" })

AddRecipe2("my_mod_post_kit", { Ingredient("log", 2) }, GLOBAL.TECH.NONE, {
    image = "boards.tex",
}, { "STRUCTURES" })
```

### 建筑、套件与两种虚影

新增 `scripts/prefabs/my_mod_post.lua`。保留下面的多值 `return`。文件返回两种实际对象与两个本地预览，加载器逐个注册。[加载](../../raw/current/scripts/mainfunctions.lua#L189-L200) [Prefab 参数](../../raw/current/scripts/prefabs.lua#L6-L12) [虚影工厂](../../raw/current/scripts/prefabutil.lua#L1-L18)

```lua
require("prefabutil")

local post_assets = { Asset("ANIM", "anim/sign_home.zip") }
local kit_assets = { Asset("ANIM", "anim/boards.zip") }

local function dismantle(inst, worker)
    local fire = inst.components.burnable
    if fire ~= nil then
        fire:Extinguish()
    end
    if not inst:HasTag("burnt") then
        inst.components.lootdropper:SpawnLootPrefab("log")
    end
    inst:Remove()
end

local function save_post(inst, data)
    local fire = inst.components.burnable
    if inst:HasTag("burnt") or (fire ~= nil and fire:IsBurning()) then
        data.burnt = true
    end
end

local function load_post(inst, data)
    local fire = inst.components.burnable
    if data ~= nil and data.burnt and fire ~= nil then
        fire.onburnt(inst)
    end
end

local function make_post()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddSoundEmitter()
    inst.entity:AddNetwork()
    inst:SetDeploySmartRadius(1)
    MakeObstaclePhysics(inst, 0.2)
    inst.AnimState:SetBank("sign_home")
    inst.AnimState:SetBuild("sign_home")
    inst.AnimState:PlayAnimation("idle")
    inst:AddTag("structure")
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inspectable")
    inst:AddComponent("lootdropper")
    inst:AddComponent("workable")
    inst.components.workable:SetWorkAction(ACTIONS.HAMMER)
    inst.components.workable:SetWorkLeft(4)
    inst.components.workable.savestate = true
    inst.components.workable:SetOnFinishCallback(dismantle)

    MakeSmallBurnable(inst, nil, nil, true)
    MakeSmallPropagator(inst)
    inst.OnSave = save_post
    inst.OnLoad = load_post
    return inst
end

local function deploy_kit(inst, pt, deployer, rot)
    local post = SpawnPrefab("my_mod_post")
    if post == nil then
        return
    end
    post.Transform:SetPosition(pt:Get())
    post.Transform:SetRotation(rot)
    post:PushEvent("onbuilt", {
        builder = deployer, pos = pt, rot = rot, deployable = inst,
    })
    inst:Remove()
end

local function configure_kit(inst)
    inst.components.inventoryitem:ChangeImageName("boards")
    inst.components.deployable.keep_in_inventory_on_deploy = true
end

local kit = MakeDeployableKitItem(
    "my_mod_post_kit", "my_mod_post", "boards", "boards", "idle",
    kit_assets, nil, nil, nil, {
        deploymode = DEPLOYMODE.DEFAULT,
        deployspacing = DEPLOYSPACING.DEFAULT,
        ondeploy = deploy_kit,
        master_postinit = configure_kit,
    }
)

return Prefab("my_mod_post", make_post, post_assets, { "log" }),
    MakePlacer("my_mod_post_placer", "sign_home", "sign_home", "idle"),
    kit,
    MakePlacer("my_mod_post_kit_placer", "sign_home", "sign_home", "idle")
```

**替换资源和标识**。`my_mod_*` 换成自己的前缀，同时改文件、注册、配方、生成目标、虚影和大写字符串键。建筑与两个虚影都用 `sign_home` 的 `idle`，保留烧毁外观还需 `burnt` 动画。套件落地借用 `boards` 的包和动画，配方图像填带 `.tex` 的名字，物品 `ChangeImageName` 传无后缀名字。默认图集按图元查找。[木牌资源](../../raw/current/scripts/prefabs/homesign.lua#L3-L7) [木牌构造](../../raw/current/scripts/prefabs/homesign.lua#L49-L69) [木板外观](../../raw/current/scripts/prefabs/boards.lua#L1-L17) [配方图标](../../raw/current/scripts/recipe.lua#L104-L107) [物品改图](../../raw/current/scripts/components/inventoryitem.lua#L470-L473) [补后缀](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L133) [查图集](../../raw/current/scripts/components/inventoryitem_replica.lua#L163-L168)

**套件工厂的参数位置**。前六项是套件名、目标建筑名、bank、build、动画、资源。三个 `nil` 依次省略漂浮参数、附加标签、可燃设置，接着才是部署配置。没有传堆叠上限。工厂在共同端创建物品外观，主模拟添加 `inventoryitem` 和 `deployable` 后调用 `master_postinit`。省略漂浮配置时工厂会设 `SetSinks(true)`，请在陆地测试。[工厂签名](../../raw/current/scripts/prefabutil.lua#L76-L101) [分端与组件](../../raw/current/scripts/prefabutil.lua#L114-L145) [后处理与依赖](../../raw/current/scripts/prefabutil.lua#L159-L175)

### 两条放置路径

**直接建造**。控制器按 `recipe.placer` 生成本地虚影。客户端可能先预测缓冲，服务端 `BufferBuild` 成功时已经扣料并写入缓冲。取消预览只清掉对应的虚影与选址状态，不能据此给玩家退料。再次点同一配方可使用已有缓冲。[点击分流](../../raw/current/scripts/widgets/widgetutil.lua#L82-L104) [客户端预测](../../raw/current/scripts/prefabs/player_classified.lua#L611-L622) [服务端接收](../../raw/current/scripts/networkclientrpc.lua#L1018-L1029) [扣料](../../raw/current/scripts/components/builder.lua#L1180-L1181) [取消与重建虚影](../../raw/current/scripts/components/playercontroller.lua#L1526-L1568)

选点请求要过 `MakeRecipeAtPoint` 的物品栏、配方、缓冲和地图检查。`BUILD` 执行时，`DoBuild` 在调用 `SpawnPrefab` 前清掉已有缓冲。若生成失败，不能指望自动恢复。成功的建筑分支不再重复扣该笔材料，设位置和旋转后向建造者发 `buildstructure`，向建筑发 `onbuilt`，随后调用建筑的 `OnBuilt`。[选点检查](../../raw/current/scripts/components/builder.lua#L1113-L1123) [动作](../../raw/current/scripts/actions.lua#L2623-L2627) [清缓冲](../../raw/current/scripts/components/builder.lua#L683-L693) [生成](../../raw/current/scripts/components/builder.lua#L723-L727) [扣料分支](../../raw/current/scripts/components/builder.lua#L799-L803) [落地通知](../../raw/current/scripts/components/builder.lua#L817-L835)

**套件部署**。先制作单件物品。默认虚影名来自物品名加 `_placer`。用套件在地面右键时，候选动作和预览会用物品 replica，实际 `DEPLOY` 与 `Deploy` 仍会检查位置。通过后 `ondeploy(inst, pt, deployer, rot)` 自己生成、定位并通知路标。示例复用 `onbuilt` 事件，不重放直接建造的 `buildstructure` 或 `OnBuilt`。要让两条路径共用建成效果，可在建筑上监听 `onbuilt`，不要假定事件数据总含 `deployable`。[虚影名](../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L368) [预览](../../raw/current/scripts/components/playercontroller.lua#L2906-L2924) [候选](../../raw/current/scripts/componentactions.lua#L2088-L2104) [默认回调参照](../../raw/current/scripts/prefabutil.lua#L67-L74) [实体建成钩子](../../raw/current/scripts/entityscript.lua#L1726-L1736)

本例用 `keep_in_inventory_on_deploy = true` 跳过普通动作的预先取件，生成返回 `nil` 时保留套件。`Deploy` 不采用 `ondeploy` 的返回值，通过位置检查且回调正常返回后仍会向部署者发 `deployitem` 并返回成功。验收要检查场景中的路标和实际物品数量。移除套件时 `inventoryitem` 从持有者移除整件，若改成可堆叠，必须另做单件消费。[动作分支](../../raw/current/scripts/actions.lua#L1608-L1639) [回调与结果](../../raw/current/scripts/components/deployable.lua#L132-L146) [移除钩子](../../raw/current/scripts/entityscript.lua#L1747-L1758) [整件移除](../../raw/current/scripts/components/inventoryitem.lua#L485-L497) [手中物品](../../raw/current/scripts/components/inventory.lua#L1416-L1421)

## 按需求扩展

- **限制地形或间距**。配方用 `testfn(pt, rot, builder)` 追加条件。套件如改为 `DEPLOYMODE.CUSTOM`，通过工厂的 `custom_candeploy_fn` 在共同端设置测试函数，显式保留需要的地图与间距检查。详见 [[reference/components/deployable#关键接口|部署模式]]、[共同端接线](../../raw/current/scripts/prefabutil.lua#L103-L105) 和 [自定义分支](../../raw/current/scripts/components/deployable.lua#L123-L128)。
- **分批交料施工**。先让建筑或套件生成工地。按工地名登记非空 `CONSTRUCTION_PLANS`，为 `constructionsite` 配施工容器与 `SetOnConstructedFn`。每次提交都可能调用回调，先查 `IsComplete()` 再替换为成品，计划缺失时空循环也返回真。拆工地要停工、按设计退未完工材料，原版默认建筑燃毁会调用 `DropAllMaterials` 并移除站点组件。见 [[reference/components/constructionsite#状态与回调顺序|工地进度]]、[[reference/components/constructionbuilder#状态与中断顺序|施工者中断]]、[计划](../../raw/current/scripts/recipes.lua#L1532-L1535) [回调](../../raw/current/scripts/components/constructionsite.lua#L113-L120) [判定](../../raw/current/scripts/components/constructionsite.lua#L203-L210) [替换](../../raw/current/scripts/prefabs/mermthrone.lua#L17-L30) [拆除](../../raw/current/scripts/prefabs/mermthrone.lua#L51-L56) [燃毁](../../raw/current/scripts/standardcomponents.lua#L116-L119)。
- **接入已有皮肤**。本例只用默认外观。普通物品菜单与地点建造发送皮肤序号时分别按 `recipe.product` 和 `recipe.name` 查表。套件预览读取当前 skin build，原版默认部署回调向 `SpawnPrefab` 传 `linked_skinname` 和 `skin_id`。这里自定义的 `deploy_kit` 省略了皮肤传递。加皮肤时需配套核对套件与成品映射、预览、所有权和重载后的外观。[两种请求](../../raw/current/scripts/components/playercontroller.lua#L5778-L5801) [预览皮肤](../../raw/current/scripts/components/playercontroller.lua#L2906-L2916) [默认传递](../../raw/current/scripts/prefabutil.lua#L67-L72) [生成接口](../../raw/current/scripts/mainfunctions.lua#L429-L437)
- **改变材料和掉落**。配方接入见 [[reference/api/recipes/add-recipe-2#关键接口|配方参数]]。拆除回调按 [[reference/components/workable#工作顺序与原版完成位置|工作完成顺序]] 设置，若要组合随机掉落与配方返料，先查 [[reference/components/lootdropper#关键接口|掉落来源]]。

## 边界与验证

### 位置、拆除与重建

- `MakeObstaclePhysics(inst, 0.2)` 的静态碰撞半径与建造间距独立。这里 `min_spacing` 与套件默认间距都为 2 个世界单位。同类路标作为邻居时，智能半径 1 加上新对象间距的一半得到 2。其他邻居有不同规则，鼠标指向物、地形和平台边界也会影响预览。`MakePlacer` 返回的虚影不联网、不保存，控制器取消时移除。[碰撞](../../raw/current/scripts/standardcomponents.lua#L658-L669) [默认间距](../../raw/current/scripts/constants.lua#L2253-L2257) [邻居计算](../../raw/current/scripts/components/map.lua#L244-L260) [物品部署](../../raw/current/scripts/components/map.lua#L316-L321) [配方建造](../../raw/current/scripts/components/map.lua#L624-L642) [取消](../../raw/current/scripts/components/playercontroller.lua#L1535-L1549)
- 锤拆初始工作量为 4，实际进度受工具效率等影响。完成回调先灭火，未带 `burnt` 标签时仅调用一次 `SpawnLootPrefab("log")`，随后移除实体。正在燃烧但未烧尽也走返料分支。这样避免了无参 `DropLoot()` 默认按建筑同名配方追加返料，即使建筑来自套件。[锤击](../../raw/current/scripts/actions.lua#L1781-L1788) [效率](../../raw/current/scripts/actions.lua#L1694-L1708) [工作完成](../../raw/current/scripts/components/workable.lua#L151-L166) [单件掉落](../../raw/current/scripts/components/lootdropper.lua#L382-L402) [默认开关](../../raw/current/scripts/components/lootdropper.lua#L13-L14) [配方追加](../../raw/current/scripts/components/lootdropper.lua#L242-L254) [生成名单](../../raw/current/scripts/components/lootdropper.lua#L415-L416)
- `MakeSmallBurnable` 第四参传 `true` 选建筑燃尽回调，`MakeSmallPropagator` 负责热传播。烧尽后留下带 `burnt` 标签的残骸，工作量设为 1，移除 `burnable`。锤掉残骸不返料，腾出位置后重新建造或部署。燃烧过程见 [[reference/components/burnable#生命周期|燃烧与熄灭]]。[辅助函数](../../raw/current/scripts/standardcomponents.lua#L166-L175) [传播](../../raw/current/scripts/standardcomponents.lua#L202-L214) [烧毁转换](../../raw/current/scripts/standardcomponents.lua#L52-L70) [移组件](../../raw/current/scripts/standardcomponents.lua#L127-L129) [熄灭与清理](../../raw/current/scripts/components/burnable.lua#L593-L604)
- `workable.savestate` 保存拆除进度。另沿用原版木牌策略，将存档时已燃尽和正在燃烧的对象都按残骸恢复。读档先恢复组件数据，后调宿主 `OnLoad`，此时烧毁转换会重设剩余工作量。这里直接调用包装后的 `onburnt`，不重放自然燃尽前的 `onburnt` 事件，也不续烧剩余秒数。[进度](../../raw/current/scripts/components/workable.lua#L106-L120) [木牌存读](../../raw/current/scripts/prefabs/homesign.lua#L33-L42) [加载顺序](../../raw/current/scripts/entityscript.lua#L2013-L2021) [回调包装](../../raw/current/scripts/components/burnable.lua#L90-L102) [自然燃尽](../../raw/current/scripts/components/burnable.lua#L291-L299)

### 待执行验收

1. 主机与远端各试一次直接建造。在空地预览、取消、重新选点，核对一次扣料和一座建筑。再试贴近已有路标的无效位置，检查预览和服务端结果。
2. 制作套件，丢给另一位玩家拾取。检查物品栏木板图、地面路标虚影、拒绝时仍持有、成功后单件消失。两种路径都应能检查和锤拆。
3. 分别测部分锤拆后重载、燃烧中锤拆、燃烧中存档重载和自然烧尽，核对工作量、返料、残骸清除和原地重建。停用前先在测试世界处理剩余缓冲、套件和路标，备份后重启两端。本例没有存档迁移逻辑。

核验范围为 Steam buildid 26797476 的加载、虚影、两种放置与消费、锤拆返料、燃尽及读档，施工和皮肤只核对上述接入差异。未覆盖船上放置、皮肤注册、外部兼容与安装资源实物，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
