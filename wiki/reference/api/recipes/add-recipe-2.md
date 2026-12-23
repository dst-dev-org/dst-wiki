---
title: AddRecipe2 注册制作配方
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 用独立配方名为已有或自定义 Prefab 添加制作入口，选择制作栏分类，并排查配方不显示或无法制作的原因。
aliases: [AddRecipe2, 注册配方, 新增制作配方, 给已有物品添加配方, 制作栏配方分类, 配方注册了但不显示, 配方能看到但不能制作, 配方名与产物名]
tags: [modding, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/builder.lua, components/builder_replica.lua, components/playercontroller.lua, constants.lua, crafting_sorting.lua, gamemodes.lua, languages/chinese_s.po, main.lua, mods.lua, modutil.lua, networkclientrpc.lua, networking.lua, prefabs/boards.lua, prefabs/log.lua, recipe.lua, recipes.lua, recipes_filter.lua, techtree.lua, widgets/controls.lua, widgets/redux/craftingmenu_details.lua, widgets/redux/craftingmenu_hud.lua, widgets/redux/craftingmenu_widget.lua, widgets/widgetutil.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddRecipe2 注册制作配方

## 快速判断

- 在 `modmain.lua` 顶层调用 `AddRecipe2` 为已有或自定义 Prefab 添加制作配方。此处可直接调用模组环境注入的 `AddRecipe2` 和 `Ingredient`。科技档可通过 `GLOBAL.TECH` 访问。新增产物本体时先参照 [[cookbook/new-item|新物品骨架]] 注册 Prefab。[环境与入口](../../../../raw/current/scripts/mods.lua#L258-L319) [运行时装载](../../../../raw/current/scripts/mods.lua#L539-L571) [API 注入分界](../../../../raw/current/scripts/modutil.lua#L430-L438) [注册接口](../../../../raw/current/scripts/modutil.lua#L732-L756) [Ingredient 注入](../../../../raw/current/scripts/modutil.lua#L830-L834)
- 为新增配方取模组专用的唯一名称。构造时会写入 `AllRecipes[name]`，同名会覆盖该键上的配方对象。要给已有物品多加一种做法，用独立的配方名，并将 `config.product` 设为该物品的 Prefab 注册名。[登记](../../../../raw/current/scripts/recipe.lua#L174-L192) [产物键](../../../../raw/current/scripts/recipe.lua#L98-L107)
- 制作栏在客户端读取配方，制作动作由服务端处理。参与制作的客户端与服务端都应加载同一配方定义。新增配方宜在客户端制作栏部件构造前登记。设置方法见 [[reference/api/modinfo/fields#运行端与用户配置|模组运行端声明]]。[制作栏读取](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L258-L271) [排序构造](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L25-L38) [菜单与主机分支](../../../../raw/current/scripts/components/builder_replica.lua#L424-L430) [客户端 RPC](../../../../raw/current/scripts/components/playercontroller.lua#L5778-L5793) [服务端接收](../../../../raw/current/scripts/networkclientrpc.lua#L960-L975)

## 关键接口

调用 `AddRecipe2(name, ingredients, tech, config, filters)` 正常结束后返回注册的 `Recipe2` 对象，可按 `AllRecipes[name]` 查登记。接口完成分类登记后调用 `SetModRPCID()`，以配方名的 `smallhash` 设置 `rpc_id`。发生哈希碰撞时会打印错误，仍写入该 ID。菜单 RPC 发送此 ID，服务端遍历配方注册表寻找匹配项。[返回对象](../../../../raw/current/scripts/modutil.lua#L732-L756) [注册键](../../../../raw/current/scripts/recipe.lua#L174-L192) [RPC ID](../../../../raw/current/scripts/recipe.lua#L200-L209) [RPC 收发](../../../../raw/current/scripts/components/playercontroller.lua#L5778-L5793) [服务端匹配](../../../../raw/current/scripts/networkclientrpc.lua#L960-L975)

| 参数 | 要点与消费位置 |
|---|---|
| `name`、`config.product` | `name` 是配方登记、查找与分类使用的键。使用可选的 `config.product` 指定产物 Prefab，省略时产物沿用 `name`。普通制作由服务端按 `recipe.product` 生成实体。[构造](../../../../raw/current/scripts/recipe.lua#L82-L107) [配置传入](../../../../raw/current/scripts/recipe.lua#L229-L237) [生成产物](../../../../raw/current/scripts/components/builder.lua#L717-L738) |
| `ingredients`、`tech` | 普通物品材料用 `{Ingredient("注册名", 数量)}` 描述。制作时按材料类型及数量取物，并应用角色的材料系数。显式传 `GLOBAL.TECH.NONE` 表示各科技维度为 0，其他档位由原型／已知配方判断消费。[材料构造](../../../../raw/current/scripts/recipe.lua#L5-L23) [集料](../../../../raw/current/scripts/components/builder.lua#L500-L517) [科技档](../../../../raw/current/scripts/constants.lua#L1241-L1246) [缺项补零](../../../../raw/current/scripts/techtree.lua#L73-L79) [科技判断](../../../../raw/current/scripts/components/builder.lua#L883-L915) |
| `config` | 可省略。普通配方的 `nounlock` 默认 `false`，`numtogive` 默认 1。显式设 `nounlock = true` 时注册入口把配方加到 `CRAFTING_STATION`，其余情况加到 `MODS`。此默认分类直接看传入的 `config.nounlock`。[默认值](../../../../raw/current/scripts/recipe.lua#L124-L134) [配置与分类](../../../../raw/current/scripts/modutil.lua#L732-L750) |
| `filters` | 可省略。按顺序提供已有分类的键，例如 `{"REFINE"}`。分类的 `recipes` 和 `default_sort_values` 必须是可写表。显式分类追加到默认分类之外，空表仍保留默认分类。查找区分大小写，未知键跳过，已登记的同一配方键不重复追加。[分类追加](../../../../raw/current/scripts/modutil.lua#L713-L720) [默认项及追加顺序](../../../../raw/current/scripts/modutil.lua#L738-L750) [精炼材料列表](../../../../raw/current/scripts/recipes_filter.lua#L1012-L1020) [排序映射](../../../../raw/current/scripts/recipes_filter.lua#L1712-L1719) |

## 关键流程

1. **检查配方是否有效。** 制作栏重建和服务端执行 `BUILD` 时都会以配方名走有效性查询。进入游戏后，`GetValidRecipe(name)` 会检查当前服务器模式的 `invalid_recipes`、`require_special_event` 指定的活动，以及表中当前对象是否标为拆解配方。[[reference/api/recipes/add-deconstruct-recipe#快速判断|同名拆解配方]]会写入同一个 `AllRecipes[name]`，覆盖在先的制作配方。[制作栏重建](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L258-L271) [有效性查询](../../../../raw/current/scripts/recipe.lua#L211-L221) [模式排除](../../../../raw/current/scripts/gamemodes.lua#L302-L305) [活动状态](../../../../raw/current/scripts/constants.lua#L1095-L1097) [登记](../../../../raw/current/scripts/recipe.lua#L174-L181) [拆解标记](../../../../raw/current/scripts/recipe.lua#L239-L243) [BUILD](../../../../raw/current/scripts/actions.lua#L2623-L2627) [服务端重查](../../../../raw/current/scripts/components/builder.lua#L657-L674)
2. **检查制作栏和分类按钮。** 游戏模式或世界设置的 `no_crafting` 为真时，界面的显示入口跳过整个制作栏，例如原版熔炉模式。制作栏已启用时，`CRAFTING_STATION` 按钮在自由制作模式显示。普通模式下，它取决于玩家当前原型机在 `PROTOTYPER_DEFS` 中的 `is_crafting_station`，即使分类中登记了配方也要满足这个条件。[制作栏显示入口](../../../../raw/current/scripts/widgets/controls.lua#L1030-L1035) [设置取值](../../../../raw/current/scripts/gamemodes.lua#L205-L211) [熔炉模式](../../../../raw/current/scripts/gamemodes.lua#L59-L79) [制作站按钮](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L286)

   **晚登记的配方键。** 客户端制作栏部件构造时，`DefaultSort` 复制普通分类的成员列表，并用当时的 `AllRecipes` 初始化未排序集合。如果某个配方键当时既未登记、也未预先加入该分类，之后即使 `RebuildRecipes()` 补齐该键的有效性数据，普通分类用默认排序时仍会漏掉它。常规 `Refresh()` 沿用已有排序集合。若要把遗漏的键纳入排序，需要重新读取配方与分类数据。重新创建客户端制作栏部件会重新执行排序构造。[排序构造调用](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L31) [排序数据初始化](../../../../raw/current/scripts/crafting_sorting.lua#L3-L23) [默认迭代](../../../../raw/current/scripts/crafting_sorting.lua#L74-L97) [网格迭代](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L221-L230) [HUD 补条目](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L294-L298) [HUD 更新](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L370-L375) [界面刷新](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L361-L373) [默认排序刷新](../../../../raw/current/scripts/crafting_sorting.lua#L42-L50)

3. **检查配方条目与玩家条件。** 科技、角色标签或技能、皮肤与当前筛选影响条目是否显示。在未缓冲且未开启自由制作的普通分支中，已知配方缺料时会被判为不可直接制作。选中普通分类时，网格用该分类的 `default_sort_values` 检查配方名。只有选中 `CRAFTING_STATION`、当前有制作站且配方配置了 `station_tag` 时，这一层才检查当前制作站的标签。参见 [[reference/api/recipes/add-character-recipe#关键接口|AddCharacterRecipe 的角色条件与默认分类]]。[玩家状态](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L299-L352) [角色条件](../../../../raw/current/scripts/components/builder.lua#L954-L967) [网格筛选](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L183-L232)
4. **完成实际制作。** 普通物品从菜单点击后，服务端检查物品栏是否打开、材料及已知配方／原型条件，再发起 `BUILD`。执行时还会检查配置的 `canbuild`。普通生成分支在产物生成成功后才扣除该物品配方的普通物品材料。配置 `manufactured` 的配方另需有效制作站，Builder 在这一分支扣料后返回，产物交给制作站实现。[点击入口](../../../../raw/current/scripts/widgets/widgetutil.lua#L54-L103) [菜单制作](../../../../raw/current/scripts/components/builder.lua#L1041-L1086) [发起动作](../../../../raw/current/scripts/components/builder.lua#L629-L644) [执行门禁](../../../../raw/current/scripts/components/builder.lua#L657-L688) [扣料与产物](../../../../raw/current/scripts/components/builder.lua#L712-L741)

## 典型接入

### 为木板添加一种无需科技的做法

在已能加载的 DST 模组根目录的 `modmain.lua` 顶层放入以下代码。空目录可从 [[cookbook/mod-starter|模组起步骨架]] 开始，并在 `modinfo.lua` 设置 `client_only_mod = false`、`all_clients_require_mod = true`。联机测试时，服务端与客户端使用同一版本的模组。示例使用原版 `log` 和 `boards`，复用产物图标。代码可独立作为该模组的 `modmain.lua`。[客户端启用](../../../../raw/current/scripts/networking.lua#L347-L355) [版本检查](../../../../raw/current/scripts/networking.lua#L411-L419) [全局字符串装载](../../../../raw/current/scripts/main.lua#L197) [木头 Prefab](../../../../raw/current/scripts/prefabs/log.lua#L50-L60) [木板 Prefab](../../../../raw/current/scripts/prefabs/boards.lua#L34-L57) [默认配方图标](../../../../raw/current/scripts/recipe.lua#L98-L107) [图集查询](../../../../raw/current/scripts/recipe.lua#L195-L198)

```lua
local name = "dstwiki_boards_from_logs"
GLOBAL.STRINGS.NAMES.DSTWIKI_BOARDS_FROM_LOGS = "示例木板配方"

AddRecipe2(name, { Ingredient("log", 2) }, GLOBAL.TECH.NONE, {
    product = "boards",
}, { "REFINE" })
```

- **可观察结果。** 进入普通世界，用非自由制作、无材料折扣的角色打开制作栏。应能在“模组物品”和“精炼材料”找到新增条目，选中后详情显示“示例木板配方”。物品栏有空位且备齐 2 个木头时，制作一次应消耗 2 个木头并得到 1 个木板。原版 `boards` 配方仍用自己的名称与配置。启用模组并重新加载世界后观察，停用后重新加载再核对新增条目是否撤下。[详情标题取值](../../../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L249-L257) [模组物品译名](../../../../raw/current/scripts/languages/chinese_s.po#L430999-L431002) [精炼材料译名](../../../../raw/current/scripts/languages/chinese_s.po#L431014-L431017) [原版配方](../../../../raw/current/scripts/recipes.lua#L459) [物品交付](../../../../raw/current/scripts/components/builder.lua#L646-L655) [产量与交付](../../../../raw/current/scripts/components/builder.lua#L738-L784)
- **失败定位。** 条目缺失时先查该端是否加载模组，及 `modmain.lua` 是否在追加分类等步骤报错。进入世界后，在出问题的一端执行单行控制台指令 `local r = AllRecipes["dstwiki_boards_from_logs"]; print(r, GetValidRecipe("dstwiki_boards_from_logs"), r and r.is_deconstruction_recipe)`。第一项有对象但第二项为 `nil` 时，若第三项为 `true`，检查同名拆解配方是否覆盖了登记。否则查模式排除与活动条件。前两项都有对象时，按上节检查制作栏、分类按钮、客户端登记时机和条目条件。条目可见但无法制作时，先核对材料，随后检查服务端的配方与产物 Prefab 是否已注册。[装载报错](../../../../raw/current/scripts/mods.lua#L550-L576) [查询分支](../../../../raw/current/scripts/recipe.lua#L211-L221) [服务端生成](../../../../raw/current/scripts/components/builder.lua#L657-L659) [生成与扣料顺序](../../../../raw/current/scripts/components/builder.lua#L712-L741)

## 常见陷阱与限制

- **将特殊分类传给 `filters`。** 按原版定义，`FAVORITES` 的配方列表和排序映射是函数，`EVERYTHING` 没有这两张表。传入任一键都会在索引 `default_sort_values` 时抛错。此时配方和默认分类已经写入，调用尚未执行 `SetModRPCID()` 或返回对象。[特殊分类](../../../../raw/current/scripts/recipes_filter.lua#L57) [表与函数的初始化](../../../../raw/current/scripts/recipes_filter.lua#L1712-L1719) [写入配方](../../../../raw/current/scripts/recipe.lua#L178-L181) [分类写入](../../../../raw/current/scripts/modutil.lua#L713-L720) [调用顺序](../../../../raw/current/scripts/modutil.lua#L732-L756)
- 改了 `name` 后忘记同步配方展示名时，详情标题按大写的 `nameoverride` 或配方名查 `STRINGS.NAMES`，再回退到产物名。示例选择在配方与产物使用不同键时为配方单独命名。[详情标题](../../../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L249-L257)
- 自定义模式排除新配方时，传入 `invalid_recipes` 的是新增配方键。对同一个产物登记多种做法时，分别检查每个配方键。模式配置见 [[reference/api/modinfo/game-modes#关键接口|自定义游戏模式]]。[模式检查](../../../../raw/current/scripts/gamemodes.lua#L302-L305) [按名查询](../../../../raw/current/scripts/recipe.lua#L211-L221)

## 验证记录

- 2026-12-03，Steam buildid 26797476。源码核对了模组环境、配方注册与返回、分类追加出错时的写入顺序、制作栏与配方有效性门禁、默认排序的晚登记边界、普通物品的服务端制作路径及木板示例。
- 未覆盖运行期重建制作栏的接线、各制作站的产物实现、放置型配方、特殊材料、存档迁移及其他配方注册与 Hook 接口。
- 游戏运行未执行。示例结果依据所列源码推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/recipes/index|制作配方 API]]。
