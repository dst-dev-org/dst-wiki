---
title: AddCharacterRecipe 注册角色专属配方
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 原始配置的正向标签或技能字段非 nil 时默认归冒险家物品，两项均缺省时归模组物品，实际标签名或技能标识用于检查角色资格。
aliases: [AddCharacterRecipe, 角色专属配方, 冒险家物品, builder_tag, builder_skill, 技能解锁制作配方]
tags: [modding, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/builder.lua, components/builder_replica.lua, components/skilltreeupdater.lua, constants.lua, languages/chinese_s.po, modindex.lua, mods.lua, modutil.lua, prefabs/amulet.lua, prefabs/boards.lua, prefabs/log.lua, prefabs/player_common.lua, prefabs/willow.lua, recipe.lua, recipes.lua, recipes_filter.lua, simutil.lua, skilltreedata.lua, widgets/redux/craftingmenu_hud.lua, widgets/redux/craftingmenu_widget.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddCharacterRecipe 注册角色专属配方

## 快速判断

- 在 `modmain.lua` 顶层调用 `AddCharacterRecipe`。原始配置中 `builder_tag` 或 `builder_skill` 任一非 `nil` 时默认归 `CHARACTER`，包括传入 `false`。构造会把 `false` 归为 `nil`。填写实际标签名或技能标识才能启用相应的正向角色条件，两项都启用时玩家须同时满足。[主环境分界](../../../../raw/current/scripts/modutil.lua#L430-L438) [modmain 装载](../../../../raw/current/scripts/mods.lua#L539-L545) [默认归类](../../../../raw/current/scripts/modutil.lua#L763-L770) [字段构造](../../../../raw/current/scripts/recipe.lua#L136-L139) [制作资格](../../../../raw/current/scripts/components/builder.lua#L954-L969)
- 登记到 `CHARACTER`（冒险家物品）与玩家获得制作资格是两步。分类取决于传入的配置，菜单与服务端随后按玩家状态判断。客户端和服务端均需加载配方，运行端声明、普通产物与 RPC 共用 [[reference/api/recipes/add-recipe-2|AddRecipe2 的接入与制作链]]。[默认归类](../../../../raw/current/scripts/modutil.lua#L763-L775) [分类译名](../../../../raw/current/scripts/languages/chinese_s.po#L430939-L430942) [客户端检查](../../../../raw/current/scripts/components/builder_replica.lua#L396-L417) [主模拟菜单入口](../../../../raw/current/scripts/components/builder.lua#L1041-L1054)

## 关键接口

| 参数或返回 | 约束与消费位置 |
|---|---|
| `AddCharacterRecipe(name, ingredients, tech, config, extra_filters)` | 使用与 `AddRecipe2` 相同的 `Recipe2` 构造。按配方键写入 `AllRecipes[name]`，同键覆盖。登记分类后设置按名称散列计算的 `rpc_id`，成功返回该配方对象。`config.product` 可为不同的产物 Prefab 键。[入口](../../../../raw/current/scripts/modutil.lua#L758-L781) [构造](../../../../raw/current/scripts/recipe.lua#L229-L237) [登记](../../../../raw/current/scripts/recipe.lua#L174-L181) [RPC ID](../../../../raw/current/scripts/recipe.lua#L200-L209) [产物键](../../../../raw/current/scripts/recipe.lua#L98-L107) |
| `config.builder_tag`、`config.builder_skill` | 传实际标签名或技能标识。入口直接看原始配置中两字段是否任一非 `nil`。都为 `nil` 或省略配置时，入口登记到 `MODS`（模组物品），并在启用模组初始化调试输出时打印警告。`nounlock` 与 `no_builder_tag`、`no_builder_skill` 不参与这个默认分类选择。[默认归类](../../../../raw/current/scripts/modutil.lua#L763-L770) [警告开关](../../../../raw/current/scripts/modutil.lua#L145-L150) [开关取值](../../../../raw/current/scripts/modindex.lua#L930-L932) [字段构造](../../../../raw/current/scripts/recipe.lua#L131-L139) [分类译名](../../../../raw/current/scripts/languages/chinese_s.po#L430999-L431002) |
| `config.allowautopick` | 构造后的 `builder_tag` 或 `builder_skill` 任一非 `nil`，且 `allowautopick == nil` 时，构造器还会以配方名写入 `AllBuilderTaggedRecipes`，值为标签或技能标识。懒人护符等经 `FindPickupableItem` 选物的自动拾取按实体 Prefab 查此表，命中真值会排除该候选。想避免这次登记影响同名产物，可另取配方名或在构造时设 `allowautopick = true`。该字段仅跳过本次写入，已有同键记录仍保留，自动拾取还要通过其他过滤条件。[字段构造](../../../../raw/current/scripts/recipe.lua#L136-L139) [写入条件](../../../../raw/current/scripts/recipe.lua#L178-L182) [候选过滤](../../../../raw/current/scripts/simutil.lua#L419-L446) [候选查找](../../../../raw/current/scripts/simutil.lua#L487-L499) [懒人护符调用](../../../../raw/current/scripts/prefabs/amulet.lua#L188-L197) |
| `extra_filters` | 可省略。按数组顺序追加到默认分类之外，例如 `{"REFINE"}`。使用已存在且配有可写列表与排序表的分类键。追加条件及 `FAVORITES`、`EVERYTHING` 的限制见 [[reference/api/recipes/add-recipe-2#常见陷阱与限制|AddRecipe2 的特殊分类限制]]。[追加入口](../../../../raw/current/scripts/modutil.lua#L772-L781) [查表与去重](../../../../raw/current/scripts/modutil.lua#L713-L720) |

## 关键流程

1. **判断角色资格。** `Builder:CanLearn(name)` 先取有效配方，再查正向标签与技能。命中 `no_builder_tag` 或已激活 `no_builder_skill` 也会拒绝。缺少技能树组件时无法满足正向技能要求。`IsActivated` 按玩家 Prefab 查已激活技能表。Replica 在主机委托给 Builder，在有 classified 的远端分支执行对应检查。此处的返回仅反映有效性与角色条件。[主模拟资格](../../../../raw/current/scripts/components/builder.lua#L954-L969) [远端资格](../../../../raw/current/scripts/components/builder_replica.lua#L396-L417) [技能组件委托](../../../../raw/current/scripts/components/skilltreeupdater.lua#L25-L29) [技能状态](../../../../raw/current/scripts/skilltreedata.lua#L27-L34)
2. **判断是否已知并显示条目。** 普通 `KnowsRecipe` 路径在读取已学列表与科技前重新检查标签和技能，所以已经学过的配方仍可能在换角色后失去资格。客户端制作栏为未通过角色资格的普通配方设置 `hide`，普通分类会筛掉这类条目。选中 `EVERYTHING` 时允许显示 `hide` 条目，但仍受搜索与皮肤等过滤条件影响。[主模拟已知判断](../../../../raw/current/scripts/components/builder.lua#L869-L907) [Replica 已知判断](../../../../raw/current/scripts/components/builder_replica.lua#L305-L327) [制作栏状态](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L303-L350) [网格过滤与全部分类例外](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L212-L228)
3. **提交普通物品制作。** 服务端菜单入口检查物品栏和材料。配方已知时进入普通制作，未知时需同时通过 `CanLearn` 与当前科技的原型判断。角色资格只是这条路径上的一部分；完整执行过程见 [[reference/api/recipes/add-recipe-2#关键流程|AddRecipe2 制作流程]]。[菜单执行分支](../../../../raw/current/scripts/components/builder.lua#L1041-L1086)

## 典型接入

### 为薇洛追加用木头做木板的配方

在已有 DST 模组的 `modmain.lua` 顶层放入以下完整示例，联机时服务端和客户端均加载该模组。示例复用原版 `log`、`boards` 及产物图标。薇洛在主机与客户端共用的角色初始化中添加 `pyromaniac` 标签，原版打火机和伯尼配方也用它检查资格。[标签来源](../../../../raw/current/scripts/prefabs/willow.lua#L133-L139) [角色注册](../../../../raw/current/scripts/prefabs/willow.lua#L198) [角色初始化](../../../../raw/current/scripts/prefabs/player_common.lua#L2534-L2540) [主模拟分界](../../../../raw/current/scripts/prefabs/player_common.lua#L2610-L2616) [原版角色配方](../../../../raw/current/scripts/recipes.lua#L92-L94) [木头](../../../../raw/current/scripts/prefabs/log.lua#L60) [木板](../../../../raw/current/scripts/prefabs/boards.lua#L57) [产物图标](../../../../raw/current/scripts/recipe.lua#L98-L107) [材料函数注入](../../../../raw/current/scripts/modutil.lua#L830-L834)

```lua
local name = "dstwiki_willow_boards"
GLOBAL.STRINGS.NAMES.DSTWIKI_WILLOW_BOARDS = "示例薇洛木板"

AddCharacterRecipe(name, { Ingredient("log", 2) }, GLOBAL.TECH.NONE, {
    product = "boards",
    builder_tag = "pyromaniac",
}, { "REFINE" })
```

- **观察普通制作。** 在开启制作栏的普通生存世界中，关闭自由制作，卸下材料折扣装备。薇洛在冒险家物品和精炼材料分类应能找到示例条目。有空位且备齐 2 个木头时，制作一次应消耗 2 个木头并获得 1 个木板。用没有 `pyromaniac` 的角色查看同两个分类，示例条目应被隐藏。原版 `boards` 配方使用自己的登记键。停用模组并重新加载后可撤下示例配方。[无科技档](../../../../raw/current/scripts/constants.lua#L1241-L1246) [精炼分类](../../../../raw/current/scripts/recipes_filter.lua#L1012-L1019) [原版木板配方](../../../../raw/current/scripts/recipes.lua#L459) [材料数量](../../../../raw/current/scripts/components/builder.lua#L500-L515) [默认产量](../../../../raw/current/scripts/recipe.lua#L131-L137) [生成与交付](../../../../raw/current/scripts/components/builder.lua#L717-L784)
- **条目缺失时**，先确认该端加载了模组与配方。在游戏内玩家客户端执行单行控制台指令 `local b = ThePlayer and ThePlayer.replica.builder; if b then print(GetValidRecipe("dstwiki_willow_boards"), b:CanLearn("dstwiki_willow_boards"), b:KnowsRecipe("dstwiki_willow_boards")) end`。配方对象有效但第二项为假时，检查实际标签或激活的技能。第二项为真后再查已知状态与所选分类。[有效配方](../../../../raw/current/scripts/recipe.lua#L211-L221) [Replica 已知判断](../../../../raw/current/scripts/components/builder_replica.lua#L274-L316) [Replica 角色资格](../../../../raw/current/scripts/components/builder_replica.lua#L396-L417)

## 常见陷阱与限制

- `builder_tag = false` 或 `builder_skill = false` 仍能匹配默认归入 `CHARACTER` 的非 `nil` 判断，写到配方对象时却归为 `nil`，相应字段不限制角色。要限制制作者，填实际标签名或技能标识。[原始配置检查](../../../../raw/current/scripts/modutil.lua#L763-L770) [构造归一化](../../../../raw/current/scripts/recipe.lua#L136-L139)
- 自由制作时，主模拟与远端的 `KnowsRecipe` 对未列入 `PREFAB_SKINS_SHOULD_NOT_SELECT` 的产物提前返回真。菜单的自由制作也可在 `CanLearn` 为假时把有效配方标为可制作，但缺少所需皮肤会先隐藏条目。具有 `SKINUNLOCKS.ALWAYS` 的配方还可能在常规角色检查前按皮肤所有权决定已知状态。核对角色限制时用关闭自由制作且无皮肤解锁的普通配方。[主模拟提前返回](../../../../raw/current/scripts/components/builder.lua#L841-L867) [Replica 提前返回](../../../../raw/current/scripts/components/builder_replica.lua#L274-L303) [菜单优先级](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L303-L322)

## 验证记录

- 2026-12-03，Steam buildid 26797476。源码核对了注册与归类、主模拟及 Replica 的角色门禁、菜单与自由制作分支、自动拾取候选过滤，以及薇洛示例的接入。
- 未覆盖技能树注册、放置型配方与各皮肤解锁场景的完整制作链。
- 游戏运行未执行。示例结果与自动拾取过滤依据所列源码推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/recipes/index|制作配方 API]]。
