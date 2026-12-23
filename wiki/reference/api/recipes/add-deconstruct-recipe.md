---
title: AddDeconstructRecipe 注册拆解返料
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 按目标 Prefab 登记返料，区分拆解魔杖和读取配方的锤拆结算。
aliases: [AddDeconstructRecipe, 拆解配方, 解构配方, 拆解魔杖返料, 绿杖返料, 锤拆返料]
tags: [modding, recipe, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, componentactions.lua, components/lootdropper.lua, components/spellcaster.lua, components/workable.lua, languages/chinese_s.po, mods.lua, modutil.lua, prefabs/pigskin.lua, prefabs/staff.lua, prefabs/staff_common.lua, prefabs/stickheads.lua, prefabs/twigs.lua, recipe.lua, recipes.lua, tuning.lua, util.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddDeconstructRecipe 注册拆解返料

## 快速判断

- 在 `modmain.lua` 顶层以目标实体的 Prefab 注册名登记返料。拆解魔杖（绿杖）和读取配方的锤拆结算都直接查这个键。物品套装与部署成品的 Prefab 名不同时，按实际要拆的实体取名。客户端的施法候选与主模拟执行分别读表，联机时两端应加载相同定义。[主环境分界](../../../../raw/current/scripts/modutil.lua#L430-L438) [modmain 装载](../../../../raw/current/scripts/mods.lua#L539-L545) [魔杖译名](../../../../raw/current/scripts/languages/chinese_s.po#L346194-L346197) [候选](../../../../raw/current/scripts/componentactions.lua#L1795-L1807) [施法返料键](../../../../raw/current/scripts/prefabs/staff_common.lua#L637-L649) [掉落返料键](../../../../raw/current/scripts/components/lootdropper.lua#L242-L249)
- 登记会覆盖同键的 `AllRecipes` 对象。若同键原先是制作配方，覆盖后该键会被 `GetValidRecipe` 排除，普通制作随之失去该入口。绿杖和锤拆消费者直接读表，原先的一般制作配方也可能提供返料。需要独立的正向配方时，用不同配方名和 `config.product` 指向实际产物，详见 [[reference/api/recipes/add-recipe-2#关键接口|AddRecipe2 的配方名与产物名]]。[共享登记](../../../../raw/current/scripts/recipe.lua#L174-L192) [有效性](../../../../raw/current/scripts/recipe.lua#L211-L221) [拆解标记](../../../../raw/current/scripts/recipe.lua#L239-L243) [BUILD 查询](../../../../raw/current/scripts/actions.lua#L2623-L2627)

## 关键接口

| 参数或返回 | 约束与消费位置 |
|---|---|
| `AddDeconstructRecipe(name, return_ingredients)` | `name` 用目标实体的 `prefab`。正常返回写入共享表的 `DeconstructRecipe` 对象，带有 `is_deconstruction_recipe = true`、`nounlock = true`，默认产量为 1。入口设置按名称散列计算的 `rpc_id`，不登记制作栏分类。调用中没有向内部构造器转发第三个配置参数。[公开入口](../../../../raw/current/scripts/modutil.lua#L784-L792) [构造默认值](../../../../raw/current/scripts/recipe.lua#L131-L134) [RPC ID](../../../../raw/current/scripts/recipe.lua#L200-L209) [内部构造](../../../../raw/current/scripts/recipe.lua#L239-L243) |
| `return_ingredients` | 用如 `{Ingredient("twigs", 3)}` 的列表填普通返料 Prefab 及基础数量。消费者遍历构造后保留在 `recipe.ingredients` 中的材料，角色材料与科技材料另存。基础数量还要经过对应消费端的比例和取整。[材料构造](../../../../raw/current/scripts/recipe.lua#L18-L23) [材料分流](../../../../raw/current/scripts/recipe.lua#L84-L95) [绿杖消费](../../../../raw/current/scripts/prefabs/staff_common.lua#L644-L674) [锤拆消费](../../../../raw/current/scripts/components/lootdropper.lua#L134-L160) |

## 关键流程

### 拆解魔杖

1. **候选和实际执行。** `greenstaff` 的主模拟工厂把绿杖的目标施法回调接到 `destroystructure`。候选动作和 `SpellCaster:CanCast` 都按目标的 `prefab` 查 `AllRecipes`，并要求 `no_deconstruction` 求值为假值（字段为函数时传目标）。执行 `CASTSPELL` 通过 `CanCast` 后才触发回调，回调再次检查配方与该字段。动作还有施法道具及目标状态的门禁。[武器工厂](../../../../raw/current/scripts/prefabs/staff.lua#L231-L244) [绑定回调](../../../../raw/current/scripts/prefabs/staff_common.lua#L786-L792) [候选](../../../../raw/current/scripts/componentactions.lua#L1795-L1807) [动作](../../../../raw/current/scripts/actions.lua#L3446-L3474) [施法门禁](../../../../raw/current/scripts/components/spellcaster.lua#L179-L199) [触发回调](../../../../raw/current/scripts/components/spellcaster.lua#L134-L142) [函数求值](../../../../raw/current/scripts/util.lua#L1718-L1723) [回调重查](../../../../raw/current/scripts/prefabs/staff_common.lua#L637-L642)
2. **计算数量。** 按顺序取耐久次数比例、库存物品的燃料比例、库存物品的护甲比例，缺这些项时取 1，再除以 `recipe.numtogive`。若 `decon_ignores_finiteuses` 对目标求值为真，跳过耐久次数一项。合格材料以 `ceil(基础数量 × 比例)` 向上取整，非零基础数量下至少返 1 件，基础数量为 0 时返 0。材质键以 `gem` 结尾时，只有同时以 `preciousgem` 结尾的项通过筛选。[比例优先级](../../../../raw/current/scripts/prefabs/staff_common.lua#L644-L649) [材料筛选与数量](../../../../raw/current/scripts/prefabs/staff_common.lua#L663-L674)
3. **落地与清理。** 普通目标生成返料，处理目标容器、库存等内容，然后发 `ondeconstructstructure`。事件后按 `no_delete_on_deconstruct` 决定是否移除目标，可堆叠目标只取一件移除。带 `itemmimic` 组件的目标进入 `TurnEvil` 分支，跳过这套返料和清理。[生成落点](../../../../raw/current/scripts/prefabs/staff_common.lua#L605-L634) [拟态分支](../../../../raw/current/scripts/prefabs/staff_common.lua#L653-L674) [卸货与移除](../../../../raw/current/scripts/prefabs/staff_common.lua#L676-L745)

### 锤拆

1. **先看宿主怎么掉落。** `HAMMER` 对支持锤击的 `workable` 推进工作量，做完后触发宿主的完成回调。若回调进入 `LootDropper:DropLoot()` 的默认生成路径，且 `droprecipeloot` 为真，才查 `AllRecipes[inst.prefab]` 追加配方返料。`droprecipeloot` 初始化为真，`SetLoot` 设置的显式列表仍可与配方返料并存；直接传给 `DropLoot` 的掉落列表则跳过 `GenerateLoot`。[锤击入口](../../../../raw/current/scripts/actions.lua#L1781-L1791) [可工作性与执行](../../../../raw/current/scripts/actions.lua#L1694-L1700) [推进](../../../../raw/current/scripts/actions.lua#L1733-L1738) [工作完成](../../../../raw/current/scripts/components/workable.lua#L145-L166) [掉落默认值](../../../../raw/current/scripts/components/lootdropper.lua#L1-L19) [显式列表](../../../../raw/current/scripts/components/lootdropper.lua#L30-L35) [配方追加](../../../../raw/current/scripts/components/lootdropper.lua#L236-L249) [生成入口](../../../../raw/current/scripts/components/lootdropper.lua#L414-L421)
2. **再看配方份额。** 每项为 `ceil(基础数量 × 锤拆系数 × 耐久次数比例)`。普通系数为 0.5，目标带 `burnt` 标签时为 0.25；无 `finiteuses` 时耐久次数比例为 1。此分支可以返 0，并且不读取绿杖用的 `numtogive`、`no_deconstruction` 等字段。燃烧状态可在实际掉落时进一步替换产物，配方份额只是总掉落的一部分。[系数](../../../../raw/current/scripts/tuning.lua#L155-L156) [比例与递归](../../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [配方与其他掉落](../../../../raw/current/scripts/components/lootdropper.lua#L236-L256) [燃烧替换](../../../../raw/current/scripts/components/lootdropper.lua#L415-L445)

   `Ingredient` 的第 4 个参数设置材料的 `deconstruct`。该标记为真值且材料的结算数量为正时，每份按 `AllRecipes` 中的材料键读取子配方并递归，沿用同一个被锤实体的耐久次数比例和 `burnt` 状态。递归实际访问的材料键必须有配方，各步结算数量都为正的循环会使递归无法终止。[材料参数](../../../../raw/current/scripts/recipe.lua#L5) [字段赋值](../../../../raw/current/scripts/recipe.lua#L18-L23) [递归入口](../../../../raw/current/scripts/components/lootdropper.lua#L134-L156)

## 典型接入

### 将普通猪头的基础树枝返料从 4 改成 3

在已有 DST 模组的 `modmain.lua` 顶层放入以下完整示例，联机时服务端和客户端均加载。复用原版的 `pighead`、`pigskin`、`twigs`，不需要新增资源。该注册替换猪头原有的拆解条目。猪头的锤拆完成回调会调用 `DropLoot()`，使用该配方。[原版返料](../../../../raw/current/scripts/recipes.lua#L1611-L1613) [猪头注册](../../../../raw/current/scripts/prefabs/stickheads.lua#L155-L180) [猪皮注册](../../../../raw/current/scripts/prefabs/pigskin.lua#L47) [树枝注册](../../../../raw/current/scripts/prefabs/twigs.lua#L82) [材料函数注入](../../../../raw/current/scripts/modutil.lua#L830-L834) [锤拆接线](../../../../raw/current/scripts/prefabs/stickheads.lua#L120-L139) [完成回调](../../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39)

```lua
AddDeconstructRecipe("pighead", {
    Ingredient("pigskin", 4),
    Ingredient("twigs", 3),
})
```

- 选择无特殊活动、非满月时的两个完好猪头，确保它们未着火也未烧焦。在一个目标上用拆解魔杖，预期掉 4 个猪皮、3 个树枝。在另一个目标上锤到拆完，预期掉 2 个猪皮、2 个树枝。满月、烧焦与原版份额见 [[reference/prefabs/stickheads#锤拆和魔杖返料|鱼人头与猪头]]。停用模组并重新加载后，原版登记恢复为 4 个树枝的基础份额。[拆解魔杖注册](../../../../raw/current/scripts/prefabs/staff.lua#L307) [绿杖数量](../../../../raw/current/scripts/prefabs/staff_common.lua#L644-L674) [锤拆数量](../../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [满月附加掉落](../../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39) [燃烧与活动掉落](../../../../raw/current/scripts/components/lootdropper.lua#L415-L455)

## 常见陷阱与限制

- 目标已登记却无法用绿杖时，分别核对客户端和主模拟的 `AllRecipes[target.prefab]`、`no_deconstruction`，再查施法门禁。锤拆结果不符时，先定位工作完成回调实际传给 `DropLoot` 的参数，确认宿主进入了默认配方掉落分支。[施法门禁](../../../../raw/current/scripts/components/spellcaster.lua#L179-L199) [锤拆生成入口](../../../../raw/current/scripts/components/lootdropper.lua#L414-L421) [配方开关](../../../../raw/current/scripts/components/lootdropper.lua#L242-L249)

## 验证记录

- 2026-12-03，Steam buildid 26797476。源码核对了共享登记及返回、绿杖施法、锤拆返料和猪头示例的两条消费路径。
- 未覆盖其他消费方（如技能扫描）、各宿主专用销毁回调与活动掉落表。
- 游戏运行未执行。示例结果依据所列源码推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/recipes/index|制作配方 API]]。
