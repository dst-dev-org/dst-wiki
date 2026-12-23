---
title: 制作配方、自定义筛选器与科技原型机
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 注册可建造的原型机和独立科技维度，让角色在自定义分类中用木头与精神试制木板，学会后可离站制作。
aliases: [自定义制作筛选器, 新增科技树, 新科技原型机, 配方排序与解锁, 消耗精神制作, 原型机不生效, recipes-and-tech]
tags: [cookbook, modding, recipe, building, ui, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modutil.lua
  - networking.lua
  - mainfunctions.lua
  - prefabs.lua
  - prefabutil.lua
  - constants.lua
  - recipe.lua
  - recipes.lua
  - recipes_filter.lua
  - techtree.lua
  - tuning.lua
  - crafting_sorting.lua
  - prefabs/global.lua
  - prefabs/scienceprototyper.lua
  - prefabs/boards.lua
  - prefabs/log.lua
  - prefabs/player_classified.lua
  - components/prototyper.lua
  - components/builder.lua
  - components/builder_replica.lua
  - components/playercontroller.lua
  - components/workable.lua
  - standardcomponents.lua
  - entityscript.lua
  - stringutil.lua
  - actions.lua
  - bufferedaction.lua
  - networkclientrpc.lua
  - widgets/widgetutil.lua
  - widgets/redux/craftingmenu_details.lua
  - widgets/redux/craftingmenu_hud.lua
  - widgets/redux/craftingmenu_pinbar.lua
  - widgets/redux/craftingmenu_widget.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 制作配方、自定义筛选器与科技原型机

## 适用条件

在已有 DST 世界模组中做一台“木工试验台”。玩家用 4 个木头建台，靠近后花 2 个木头和 5 点精神试制 1 个木板。试制成功后，该角色能离开机器继续用这个配方。原版木板配方保留，学习记录按各自的配方名区分。[原版做法](../../raw/current/scripts/recipes.lua#L459) [木板](../../raw/current/scripts/languages/chinese_s.po#L342320-L342322) [木头](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557)

按需求决定是否增加科技维度。仅想换材料或改用一级科学时，保留 `AddRecipe2`，科技参数用 `GLOBAL.TECH.NONE` 或 `GLOBAL.TECH.SCIENCE_ONE` 即可。本例需要原版科学机器无法提供的新等级，所以要改两端共用的科技列表。请用隔离世界，保证服务器和所有客户端加载相同版本、相同顺序的科技扩展。[科技档](../../raw/current/scripts/constants.lua#L1241-L1246) [科学机器的树](../../raw/current/scripts/tuning.lua#L1270-L1275) [玩家网络字段](../../raw/current/scripts/prefabs/player_classified.lua#L1525-L1538)

## 最小 demo

### 两端加载

在已有 `modinfo.lua` 保留其余元信息，设置以下两项。见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]] 和 [客户端启用](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

在 `modmain.lua` 顶层合并下段，保留已有 `PrefabFiles`。`AddRecipeFilter`、`AddPrototyperDef`、`AddRecipe2` 和 `Ingredient` 由运行时模组环境注入，游戏全局用 `GLOBAL.` 取。这里不读取世界实例，也不按主模拟分支跳过客户端。原版配方已在此之前载入。[入口顺序](../../raw/current/scripts/main.lua#L227) [加载模组](../../raw/current/scripts/main.lua#L399) [环境](../../raw/current/scripts/mods.lua#L263-L292) [运行阶段](../../raw/current/scripts/mods.lua#L539-L545) [注入分界](../../raw/current/scripts/modutil.lua#L436-L438) [材料构造器](../../raw/current/scripts/modutil.lua#L834)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_bench"

local tree = GLOBAL.require("techtree")
local key = "MY_MOD_JOINERY"
local stations = GLOBAL.TUNING.PROTOTYPER_TREES
local strings = GLOBAL.STRINGS

-- 只在启动时执行一次。遇到重名先改整套标识。
for _, name in GLOBAL.ipairs(tree.AVAILABLE_TECH) do
    GLOBAL.assert(name ~= key, "duplicate tech " .. key)
end
GLOBAL.table.insert(tree.AVAILABLE_TECH, key)
GLOBAL.TECH.NONE[key] = 0
for _, recipe in GLOBAL.pairs(GLOBAL.AllRecipes) do
    recipe.level[key] = 0
end
for _, levels in GLOBAL.pairs(stations) do
    levels[key] = 0
end
GLOBAL.TECH.MY_MOD_JOINERY_ONE = tree.Create({ [key] = 1 })
stations.MY_MOD_BENCH = tree.Create({ [key] = 1 })

strings.UI.CRAFTING.NEEDSMY_MOD_BENCH = "靠近木工试验台试制。"
strings.UI.CRAFTING_FILTERS.MY_MOD_WOOD = "木工试验"
strings.NAMES.MY_MOD_BENCH = "木工试验台"
strings.RECIPE_DESC.MY_MOD_BENCH = "用它学习新的木板做法。"
strings.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_BENCH = "试试两根木头够不够。"
strings.NAMES.MY_MOD_PRESS_BOARDS = "压制木板"
strings.RECIPE_DESC.MY_MOD_PRESS_BOARDS = "集中精神，节省木头。"

AddRecipeFilter({
    name = "MY_MOD_WOOD",
    atlas = GLOBAL.CRAFTING_ICONS_ATLAS,
    image = "filter_science.tex",
})
AddPrototyperDef("my_mod_bench", {
    icon_atlas = GLOBAL.CRAFTING_ICONS_ATLAS,
    icon_image = "station_science.tex",
    is_crafting_station = false,
})

AddRecipe2("my_mod_bench", {
    Ingredient("log", 4),
}, GLOBAL.TECH.NONE, {
    placer = "my_mod_bench_placer",
    min_spacing = 2,
    image = "researchlab.tex",
}, { "MY_MOD_WOOD" })

AddRecipe2("my_mod_press_boards", {
    Ingredient("log", 2),
    Ingredient(GLOBAL.CHARACTER_INGREDIENT.SANITY, 5),
}, GLOBAL.TECH.MY_MOD_JOINERY_ONE, {
    product = "boards",
    description = "my_mod_press_boards",
}, { "MY_MOD_WOOD" })
```

### 原型机与建造虚影

新增 `scripts/prefabs/my_mod_bench.lua`。一个文件返回机台和预览两个 Prefab，注册数组填文件名主体一次。机台可锤拆，示例不返料。[文件加载](../../raw/current/scripts/mods.lua#L654-L663) [逐个注册](../../raw/current/scripts/mainfunctions.lua#L189-L200) [Prefab 参数](../../raw/current/scripts/prefabs.lua#L6-L12) [预览工厂](../../raw/current/scripts/prefabutil.lua#L1-L18)

```lua
require("prefabutil")

local assets = { Asset("ANIM", "anim/researchlab.zip") }

local function dismantle(inst, worker)
    inst:RemoveComponent("prototyper")
    inst:Remove()
end

local function make_bench()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    inst:SetDeploySmartRadius(1)
    MakeObstaclePhysics(inst, 0.4)
    inst.AnimState:SetBank("researchlab")
    inst.AnimState:SetBuild("researchlab")
    inst.AnimState:PlayAnimation("idle")
    inst:AddTag("structure")
    inst:AddTag("prototyper")
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inspectable")
    inst:AddComponent("prototyper")
    inst.components.prototyper.trees = TUNING.PROTOTYPER_TREES.MY_MOD_BENCH
    inst:AddComponent("workable")
    inst.components.workable:SetWorkAction(ACTIONS.HAMMER)
    inst.components.workable:SetWorkLeft(2)
    inst.components.workable:SetOnFinishCallback(dismantle)
    return inst
end

return Prefab("my_mod_bench", make_bench, assets),
    MakePlacer("my_mod_bench_placer", "researchlab", "researchlab", "idle")
```

共同端复用科学机器的动画包、bank、build、`idle`、碰撞和虚影，机台没有礼物功能。原版图集提供分类、机台按钮与物品图标，木板沿用产物的默认图元。替换 `my_mod_*` 时同步文件名、注册键、配方、虚影和大写字符串键，保留所复用的原版资源名。[机台资源](../../raw/current/scripts/prefabs/scienceprototyper.lua#L73-L76) [工厂与分端](../../raw/current/scripts/prefabs/scienceprototyper.lua#L173-L217) [机台与虚影配对](../../raw/current/scripts/prefabs/scienceprototyper.lua#L299-L301) [物理](../../raw/current/scripts/standardcomponents.lua#L658-L669) [分类图](../../raw/current/scripts/recipes_filter.lua#L24-L38) [机台图](../../raw/current/scripts/recipes.lua#L9) [图集](../../raw/current/scripts/prefabs/global.lua#L312-L313) [产物图元](../../raw/current/scripts/recipe.lua#L98-L107)

### 配方、筛选器与排序

1. `AddRecipeFilter(定义, 插入位置)` 把名字转为大写并初始化空成员表。位置影响分类按钮的定义顺序，省略则追加。选中分类时界面会用它的悬停文本，需填 `STRINGS.UI.CRAFTING_FILTERS`。[登记](../../raw/current/scripts/modutil.lua#L687-L711) [按钮文案](../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L738-L749)
2. `AddRecipe2(配方名, 材料数组, 科技, 配置, 分类键数组)` 以配方名登记。这里两个普通配方自动进入 `MODS`，又依次加入 `MY_MOD_WOOD`。`product` 缺省用配方名，第二个配方另指向 `boards`。详情标题先按配方名取值，说明默认按产物取值，故单独给第二个配方传 `description`。[分类与返回](../../raw/current/scripts/modutil.lua#L713-L720) [注册顺序](../../raw/current/scripts/modutil.lua#L732-L756) [登记键](../../raw/current/scripts/recipe.lua#L178-L179) [标题](../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L249-L253) [说明](../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L362)
3. 制作栏部件构造时，默认排序会复制普通分类的成员列表。选中本例的“木工试验”（`MY_MOD_WOOD`），清空搜索并使用默认排序，两项都可见时按注册顺序先显示“木工试验台”，再显示“压制木板”。晚注册的新键可能未被收进这份快照。切到“所有”（`EVERYTHING`）或“收藏夹”（`FAVORITES`）时，不能据此推断两项的顺序，后者会读取个人收藏列表。[排序构造](../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L31-L34) [复制](../../raw/current/scripts/crafting_sorting.lua#L6-L16) [迭代](../../raw/current/scripts/crafting_sorting.lua#L79-L89) [选中分类](../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L707-L723) [筛选](../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L212-L228) [所有](../../raw/current/scripts/recipes_filter.lua#L57) [收藏夹](../../raw/current/scripts/recipes_filter.lua#L1718-L1719) [分类译名](../../raw/current/scripts/languages/chinese_s.po#L430970-L430977)
4. 远端制作普通物品还要用配方名派生的 `rpc_id` 发请求，服务端按 ID 找配方，启动日志若报哈希冲突应换配方名。[RPC 标识](../../raw/current/scripts/recipe.lua#L200-L208) [发送](../../raw/current/scripts/components/playercontroller.lua#L5778-L5792) [接收](../../raw/current/scripts/networkclientrpc.lua#L966-L971)

### 新维度怎样生效

| 接线 | 为什么要做 |
|---|---|
| 给 `AVAILABLE_TECH` 追加维度，给 `TECH.NONE` 补零 | `player_classified` 从 `TECH.NONE` 复制初值，按列表逐项创建等级网络变量。主模拟写入，远端脏事件更新科技表。此例只加等级，不扩展 `BONUS_TECH` 的人物加成。[列表与补零](../../raw/current/scripts/techtree.lua#L63-L85) [字段初始化](../../raw/current/scripts/prefabs/player_classified.lua#L1525-L1538) [写入](../../raw/current/scripts/components/builder_replica.lua#L133-L138) [读取](../../raw/current/scripts/prefabs/player_classified.lua#L559-L568) |
| 旧配方的 `level` 和旧机台树都补零 | 两端 `KnowsRecipe` 会按列表比较等级，缺数值可能报错。`CanPrototypeRecipe` 反而跳过机器缺失的键，缺项会干扰提示候选筛选。新配方构造会再用 `TechTree.Create` 补齐维度。[服务端](../../raw/current/scripts/components/builder.lua#L896-L905) [远端](../../raw/current/scripts/components/builder_replica.lua#L332-L339) [比较](../../raw/current/scripts/widgets/widgetutil.lua#L16-L23) [构造](../../raw/current/scripts/recipe.lua#L113-L117) |
| 配方要求和机台产能各建一张表 | `MY_MOD_JOINERY_ONE` 是所需等级，`MY_MOD_BENCH` 是提供的树。提示算法在 `TUNING.PROTOTYPER_TREES` 中找可用机器，只有本台匹配时拼出 `NEEDS` 加树名，再查 `STRINGS.UI.CRAFTING`。[候选](../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L44-L64) [显示](../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L132-L137) |
| `AddPrototyperDef` 和 `prototyper.trees` 分别设置 | 前者以 Prefab 名登记界面定义，控制图标和专用制作站按钮。后者才给人物提供科技。普通扫描取首个符合条件的站点，附近几台机器不会合并供给。[定义](../../raw/current/scripts/modutil.lua#L666-L671) [图标](../../raw/current/scripts/widgets/redux/craftingmenu_pinbar.lua#L433-L436) [专用按钮](../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L276-L285) [选站](../../raw/current/scripts/components/builder.lua#L254-L274) [其余站点](../../raw/current/scripts/components/builder.lua#L301-L305) |

## 按需求扩展

- **给已有配方再挂分类**。在分类创建后调用 `AddRecipeToFilter(配方名, 大写分类键)`，按 [[reference/api/recipes/add-recipe-filter#关键流程|按钮与排序快照]] 排查空分类。仅加一种做法见 [[reference/api/recipes/add-recipe-2#关键接口|配方参数]]。
- **每次都要靠站**。用全新配方名测试 `nounlock = true`，保留显式分类。此时默认分类改为 `CRAFTING_STATION`，当前示例的 `is_crafting_station = false` 不会在普通模式开启该专用按钮。没有其他科技来源、已知记录或自由制作时，离站后不能再靠本台的等级发起制作。若还要求执行瞬间在指定机台旁，另用 `canbuild(recipe, builder, pt, rotation, current_prototyper, skin)` 核对实体有效性、类型与距离，失败返回 `false`。见 [[reference/components/builder#关键接口|人物制作入口]]、[执行前复查](../../raw/current/scripts/components/builder.lua#L683-L688) 和 [解锁门禁](../../raw/current/scripts/components/builder.lua#L463-L472)。
- **多人使用时开灯或播放动画**。按 [[reference/components/prototyper#关键接口|首人开启、末人关闭与逐人回调]] 配对。拆台时本例显式移除组件以撤下使用者监听，再移除实体。扩展自建任务时也要覆盖退出与移除路径。[锤拆完成](../../raw/current/scripts/components/workable.lua#L155-L166) [移组件](../../raw/current/scripts/entityscript.lua#L670-L679) [使用者清理](../../raw/current/scripts/components/prototyper.lua#L19-L33)

## 边界与验证

**先看材料消耗，再看学习奖励。** 当前生命和当前精神材料用 5 的整数倍。精神按向上取整的当前值检查是否至少为 5，普通制作扣料时调用 `DoDelta(-5)`。木头数量另受材料系数影响。木板是物品，正常路径先生成产物再扣料。首次原型成功后，解锁还会调用精神奖励，所以不能用首次制作的精神净变化倒推成本。[材料种类](../../raw/current/scripts/constants.lua#L2126-L2137) [构造检查](../../raw/current/scripts/recipe.lua#L5-L17) [门禁](../../raw/current/scripts/components/builder.lua#L606-L610) [普通材料](../../raw/current/scripts/components/builder.lua#L929-L938) [生成扣料](../../raw/current/scripts/components/builder.lua#L723-L741) [精神消耗](../../raw/current/scripts/components/builder.lua#L576-L577) [成功回调](../../raw/current/scripts/components/builder.lua#L1079-L1087) [奖励与学习](../../raw/current/scripts/components/builder.lua#L463-L472)

**待执行验收**。选无折扣、无科技加成、未学习且关闭自由制作的普通角色，物品栏留空位，主机和远端各测一遍。

1. 不靠机器时，打开“木工试验”，检查可建台和试制提示。用 4 个木头建台，远离其他机器后靠近本台，检查图标与试制选项。只有靠近、尚未制作就离开，仍应受科技限制。[界面状态](../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L323-L346) [建台预扣料](../../raw/current/scripts/components/builder.lua#L1136-L1144) [写入缓冲](../../raw/current/scripts/components/builder.lua#L1180-L1181)
2. 先试精神不足，再备足精神和 2 个木头，确认得到木板。锤掉台子，再备料离站制作。保存重载后重测，已学配方按仍有效的配方键恢复。另一个未学角色单独验证。[动作成功](../../raw/current/scripts/bufferedaction.lua#L22-L35) [学习记录](../../raw/current/scripts/components/builder.lua#L451-L456) [读取已知](../../raw/current/scripts/components/builder.lua#L883-L888) [存取](../../raw/current/scripts/components/builder.lua#L87-L112)
3. 试验结束先拆台，备份世界，再停用并重启两端。不要在运行中删除科技列表项或重复执行顶层注册。该列表参与网络字段构造，本例没有热卸载或旧存档迁移逻辑。

核验范围为 Steam buildid 26797476 的两端加载、配方与图标、科技同步、原型判定、普通物品扣料和学习、机台拆除。未覆盖其他科技扩展并存、跨版本存档和原生网络实现，未检查安装资源实物，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
