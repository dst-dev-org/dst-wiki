---
title: AddRecipeFilter 与 AddRecipeToFilter 组织制作栏分类
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在客户端制作栏构造前登记自定义分类，用精确键添加配方，并排查分类按钮或配方条目缺失。
aliases: [AddRecipeFilter, AddRecipeToFilter, 添加制作栏分类, 给原版配方添加分类, 制作栏分类按钮不显示, 制作栏分类里没有配方]
tags: [modding, recipe, ui]
dst_build: "steam-buildid:27519578"
sources: [components/builder.lua, components/builder_replica.lua, constants.lua, crafting_sorting.lua, languages/chinese_s.po, main.lua, modindex.lua, mods.lua, modutil.lua, prefabs/global.lua, recipe.lua, recipes.lua, recipes_filter.lua, strings.lua, util.lua, widgets/button.lua, widgets/controls.lua, widgets/image.lua, widgets/redux/craftingmenu_hud.lua, widgets/redux/craftingmenu_widget.lua, widgets/widget.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddRecipeFilter 与 AddRecipeToFilter 组织制作栏分类

## 快速判断

- 在显示该制作栏的客户端所加载的 `modmain.lua` 顶层，先用 `AddRecipeFilter` 建立分类，再用 `AddRecipeToFilter` 加入已有配方。对自己注册的配方，也可通过 [[reference/api/recipes/add-recipe-2#关键接口|AddRecipe2 的 filters 参数]] 加入。两接口由模组环境注入，在 worldgen 环境会跳过这一段注入。[模组环境](../../../../raw/current/scripts/mods.lua#L258-L292) [注入与加载](../../../../raw/current/scripts/mods.lua#L317-L319) [modmain 阶段](../../../../raw/current/scripts/mods.lua#L539-L571) [worldgen 分界](../../../../raw/current/scripts/modutil.lua#L430-L438) [分类 API](../../../../raw/current/scripts/modutil.lua#L674-L720) [配方分类参数](../../../../raw/current/scripts/modutil.lua#L738-L750)
- 分类名登记时转成大写。之后添加成员、填写分类文案时都用登记后的键。成员键用配方名，产物 Prefab 名可能不同。[分类登记](../../../../raw/current/scripts/modutil.lua#L687-L720) [文案取值](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L735-L755) [配方名与产物名](../../../../raw/current/scripts/recipe.lua#L98-L107)

## 关键接口

| 接口或字段 | 参数、结果与消费位置 |
|---|---|
| `AddRecipeFilter(filter_def, index)` | `filter_def` 为定义表，提供字符串 `name` 和图标的 `atlas`、`image`。接口原地大写化 `name`，用两张新空表覆盖传入的 `recipes` 和 `default_sort_values`，然后把同一个定义插入 `CRAFTING_FILTER_DEFS` 并按大写键写入 `CRAFTING_FILTERS`。`index` 是定义列表的一基插入位置，省略则追加到列表末尾。调用无返回值。[登记与数据检查](../../../../raw/current/scripts/modutil.lua#L674-L711) |
| `atlas`、`image`、`image_size` | `atlas` 为图集路径，`image` 为图集内的纹理名。传字符串时直接取值，传函数时创建按钮会以 `(owner, filter_def)` 调用并使用其返回值。`image_size` 可指定缩放图标时使用的宽高，默认均为 54，再受按钮整体缩放影响。自带图标时，在 `modmain.lua` 的 `Assets` 声明对应 `Asset("ATLAS", ...)` 和 `Asset("IMAGE", ...)`，供模组资源加载。[取值与绘制](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L735-L767) [函数求值](../../../../raw/current/scripts/util.lua#L1718-L1724) [图集解析](../../../../raw/current/scripts/widgets/image.lua#L84-L95) [原版资源声明](../../../../raw/current/scripts/prefabs/global.lua#L312-L313) [Asset 注入](../../../../raw/current/scripts/modutil.lua#L830-L834) [模组资源加载](../../../../raw/current/scripts/mods.lua#L673-L680) |
| `custom_pos`、显示文案 | 普通分类让 `custom_pos` 缺省或为 `false`。真值使普通分类网格跳过该定义，原版顶部的收藏、制作站等按钮有各自的创建代码。给 `GLOBAL.STRINGS.UI.CRAFTING_FILTERS[大写分类键]` 设置非空文案，按钮创建时用它初始化悬停提示，选中时从该提示取得搜索框文案。[字符串表](../../../../raw/current/scripts/strings.lua#L10927-L10936) [按钮取值](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L738-L749) [提示创建](../../../../raw/current/scripts/widgets/widget.lua#L708-L734) [普通网格与顶部按钮](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L829-L865) [普通网格条件](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L886-L899) |
| `AddRecipeToFilter(recipe_name, filter_name)` | 按原样用 `filter_name` 查分类，并用 `recipe_name` 作成员键。接口无返回值。目标普通分类须有可写的 `recipes` 和 `default_sort_values`。若排序映射中该键的值为 `nil`，接口就追加到列表，并把列表长度写为默认排序位置。已有映射则跳过。可写入尚未注册的配方名，配方进入网格前仍需有相应的 HUD 配方数据。未知分类键直接结束。[成员登记](../../../../raw/current/scripts/modutil.lua#L713-L720) [网格取值](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L206-L232) |

## 关键流程

1. **创建分类按钮。** 原版先加载配方及过滤器定义，再加载运行时模组。制作栏构造时沿 `CRAFTING_FILTER_DEFS` 的顺序为普通网格创建按钮，并按名称登记已创建的按钮。`index` 是包含顶部专用定义在内的列表位置。实际网格跳过 `custom_pos` 定义，自定义普通分类即使没有成员也会获得按钮。构造后才登记普通分类的新键时，`Refresh` 沿用已有按钮，选择缺少按钮的键会回退到 `EVERYTHING`。按原版流程显示新按钮需要重新构造制作栏部件。按钮是否可用还取决于整个制作栏是否允许显示，例如 `no_crafting` 为真的模式会跳过显示。[原版加载](../../../../raw/current/scripts/main.lua#L224-L227) [过滤器定义载入](../../../../raw/current/scripts/recipes.lua#L1766) [模组加载](../../../../raw/current/scripts/main.lua#L389-L402) [初始定义](../../../../raw/current/scripts/recipes_filter.lua#L28-L39) [制作栏构造](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L15-L35) [网格创建](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L886-L899) [刷新路径](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L361-L374) [选中检查](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L695-L731) [显示入口](../../../../raw/current/scripts/widgets/controls.lua#L1030-L1035)
2. **初始化默认排序。** 制作栏部件在构造时建立 `DefaultSort`。它按分类浅拷贝普通 `recipes` 列表，并据当时的 `AllRecipes` 和排序映射初始化未排序集合。默认迭代先取该分类的已排序列表，再取未排序集合。登记分类及初始成员应在这一构造前完成。向已有分类追加成员时，快照已有的键可在重新应用筛选后按当前成员映射进入网格，仍需通过可见性条件。构造前已列为成员、后来才登记的配方，也可在 HUD 补齐有效配方数据后被筛选。若目标分类的快照缺少该键，重建 HUD 配方数据、调用普通 `Refresh` 或重新筛选都不会补进默认排序。按原版流程重取普通分类的快照需要重新构造制作栏部件。[排序实例](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L25-L59) [初始化快照](../../../../raw/current/scripts/crafting_sorting.lua#L3-L23) [默认迭代](../../../../raw/current/scripts/crafting_sorting.lua#L74-L97) [HUD 数据更新](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L258-L271) [HUD 条目填充](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L294-L298) [网格筛选](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L206-L232) [刷新路径](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L361-L374)
3. **筛选配方网格。** `UpdateFilterButtons` 遍历分类的 `recipes`，用玩家的有效配方数据更新可制作数等按钮状态。`ApplyFilters` 走当前排序器，用玩家的有效配方数据、皮肤和隐藏状态，再用普通分类的 `default_sort_values` 检查成员。制作站分类还有自己的站点条件。即使成员表已写入，配方仍要通过这些条件才会进入网格。[配方数据建立](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L258-L271) [条目状态](../../../../raw/current/scripts/widgets/redux/craftingmenu_hud.lua#L285-L352) [按钮状态](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L304-L339) [成员与站点](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L183-L232)

## 典型接入

### 将原版斧头放进独立分类

在已能加载的模组根目录，用下列代码作为完整的 `modmain.lua`。让要观察制作栏的客户端启用此模组，在允许制作的普通世界实测。示例复用原版工具分类的图标和 `axe` 配方，可从 [[cookbook/mod-starter|模组起步骨架]] 建立加载环境。`5` 对应本版原版定义中首个普通分类的位置。[图集常量和资源](../../../../raw/current/scripts/constants.lua#L1899-L1902) [原版资源加载声明](../../../../raw/current/scripts/prefabs/global.lua#L312-L313) [原版工具图标与分类顺序](../../../../raw/current/scripts/recipes_filter.lua#L28-L39) [原版配方](../../../../raw/current/scripts/recipes.lua#L393)

```lua
local filter_name = "dstwiki_starter_tools"
local filter_key = string.upper(filter_name)
GLOBAL.STRINGS.UI.CRAFTING_FILTERS[filter_key] = "入门工具"

AddRecipeFilter({
    name = filter_name,
    atlas = GLOBAL.CRAFTING_ICONS_ATLAS,
    image = "filter_tool.tex",
}, 5)
AddRecipeToFilter("axe", filter_key)

local filter = GLOBAL.CRAFTING_FILTERS[filter_key]
print(filter_key, filter and filter.default_sort_values.axe)
```

- **观察结果。** 在没有其他模组调整该分类或斧头配方时，启动日志应打印 `DSTWIKI_STARTER_TOOLS` 和 `1`。进世界打开制作栏，普通分类网格应显示“入门工具”的工具图标，选中后显示原版斧头条目，斧头也继续列在原版工具分类。停用示例后重新启动游戏再观察，旧实例的分类和排序快照随之退出。[新增成员](../../../../raw/current/scripts/modutil.lua#L713-L720) [原版工具成员](../../../../raw/current/scripts/recipes_filter.lua#L892-L896) [斧头译名](../../../../raw/current/scripts/languages/chinese_s.po#L341700-L341702) [客户端已知条件](../../../../raw/current/scripts/components/builder_replica.lua#L274-L316) [客户端科技遍历](../../../../raw/current/scripts/components/builder_replica.lua#L319-L345) [主机科技判断](../../../../raw/current/scripts/components/builder.lua#L869-L915) [普通网格](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L886-L899)
- **排查空分类。** 将示例的第二个实参错写为 `filter_name` 时，查找的是小写键，启动日志中排序位置为 `nil`，按钮仍在但分类空白。改回 `filter_key` 并重启验证。若日志已是 `1`，先检查同名配方的有效性，再查玩家状态和界面筛选条件。[大写化与精确查找](../../../../raw/current/scripts/modutil.lua#L687-L720) [空分类按钮](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L886-L899) [有效配方](../../../../raw/current/scripts/recipe.lua#L211-L221) [网格门禁](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L206-L232)

## 常见陷阱与限制

- **特殊分类键。** `FAVORITES` 的成员列表和排序映射是读取个人收藏的函数，`EVERYTHING` 的定义中则没有这两张表。把任一键传给 `AddRecipeToFilter` 会在索引排序映射时抛错。找不到分类键时接口直接结束，可按此区分拼写错误与特殊分类。`DefaultSort` 处理收藏变化或被选中时，会单独重取 `FAVORITES` 的排序候选。`EVERYTHING` 在默认排序下仍从构造时的快照取候选，配方网格按搜索条件筛选，允许 `hide` 状态的条目，但仍要求 HUD 配方数据且排除缺少皮肤的条目。[EVERYTHING 定义](../../../../raw/current/scripts/recipes_filter.lua#L57-L63) [收藏访问函数](../../../../raw/current/scripts/recipes_filter.lua#L1712-L1719) [写入分支](../../../../raw/current/scripts/modutil.lua#L713-L720) [收藏排序更新](../../../../raw/current/scripts/crafting_sorting.lua#L25-L54) [快照初始化](../../../../raw/current/scripts/crafting_sorting.lua#L3-L23) [搜索判定](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L183-L188) [网格可见性](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L206-L232)
- **分类登记失败或按钮出错。** 定义、名称、`atlas` 或 `image` 缺值时，`AddRecipeFilter` 提前返回，跳过列表插入和按键写入。错误消息经 `initprint` 输出，只有启用模组初始化调试输出时才会打印，该开关默认关闭。图标路径与纹理名由界面创建按钮时取用。漏填非空文案时，`SetHoverText` 不会创建悬停对象，选中该按钮时访问 `w.hovertext.string` 会出错。[缺值与登记分支](../../../../raw/current/scripts/modutil.lua#L682-L710) [输出条件](../../../../raw/current/scripts/modutil.lua#L145-L150) [开关取值](../../../../raw/current/scripts/modindex.lua#L930-L932) [开关初始化](../../../../raw/current/scripts/modindex.lua#L1089-L1116) [提示创建条件](../../../../raw/current/scripts/widgets/widget.lua#L708-L734) [选中回调](../../../../raw/current/scripts/widgets/button.lua#L180-L204) [按钮取值](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L738-L757) [图集解析](../../../../raw/current/scripts/widgets/image.lua#L84-L95)
- **重复登记分类。** 同一大写键再次注册会在定义列表中再插一个节点，并把按键查到的值改为新定义。用模组专用前缀保持键唯一。[列表与映射写入](../../../../raw/current/scripts/modutil.lua#L687-L711)

## 验证记录

- 2026-12-03，Steam buildid 26797476。源码核对了接口注入、定义与成员写入、分类按钮与默认排序的构造时机、晚登记后的网格候选和成员门禁、缺值返回与初始化调试输出、特殊分类和原版斧头示例。
- 未覆盖运行期重建制作栏的方法、自定义顶部按钮的挂载或不同模组的加载优先级。
- 游戏运行未执行。示例结果依据所列源码推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/recipes/index|制作配方 API]]。
