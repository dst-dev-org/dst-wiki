---
title: AddRecipePostInit 配方 Hook
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 用 AddRecipePostInit 修改已登记的具名配方，用 AddRecipePostInitAny 按配方名筛选后续构造的对象，并识别构造中的拆解标记、分类和 RPC ID。
aliases: [AddRecipePostInit, AddRecipePostInitAny, 配方 Hook, 修改已有配方, 调整已有配方, 修改其他模组配方, 配方后置回调未触发]
tags: [modding, recipe, post-init, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/builder.lua, components/builder_replica.lua, components/playercontroller.lua, main.lua, mods.lua, modutil.lua, networkclientrpc.lua, networking.lua, recipe.lua, recipes.lua, recipes_filter.lua, widgets/redux/craftingmenu_details.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddRecipePostInit 配方 Hook

## 快速判断

- 只改一个已经登记的配方时，调用 `AddRecipePostInit(name, fn)`。它会在注册当下用 `AllRecipes[name]` 调用 `fn`。本版普通字符串名对应的具名回调在后续构造中不会触发。[具名注册与补调](../../../../raw/current/scripts/modutil.lua#L612-L623) [构造派发](../../../../raw/current/scripts/recipe.lua#L178-L192) [回调取表](../../../../raw/current/scripts/mods.lua#L818-L838)
- 目标可能在其他模组稍后才登记时，用 `AddRecipePostInitAny(fn)` 并按 `recipe.name` 筛选。它会回放当前注册表，也能接到后续构造。回调收到实际配方对象，直接改字段会影响同一对象。[Any 注册与补调](../../../../raw/current/scripts/modutil.lua#L601-L610) [写入与派发](../../../../raw/current/scripts/recipe.lua#L178-L192)
- 在参与制作的服务端及客户端各自的 `modmain.lua` 登记。影响配方数据的修改需在两端一致，例如客户端详情和服务端发放产物分别读取各自的 `numtogive`。[运行环境](../../../../raw/current/scripts/mods.lua#L526-L545) [客户端详情](../../../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L249-L259) [服务端产量](../../../../raw/current/scripts/components/builder.lua#L747-L784)

## 关键接口

| 调用 | 注册时的动作 | 回调与返回 |
|---|---|---|
| `AddRecipePostInit(recipename, fn)` | 用配方名作为键，把 `fn` 追加到当前模组的具名回调表。该键已有对象时立即调用一次。 | `fn(recipe)` 接收注册表里的对象。正常完成时接口无返回值，回调的返回值也不参与处理。[实现](../../../../raw/current/scripts/modutil.lua#L612-L623) |
| `AddRecipePostInitAny(fn)` | 把 `fn` 追加到当前模组的回调数组，再用 `pairs(AllRecipes)` 对登记当下的每条记录调用。 | 同样传 `fn(recipe)`，无返回值。回放直接读取注册表，包含其中的拆解配方，也没有配方有效性筛选。[实现](../../../../raw/current/scripts/modutil.lua#L601-L610) [拆解对象登记](../../../../raw/current/scripts/recipe.lua#L174-L181) [拆解构造](../../../../raw/current/scripts/recipe.lua#L239-L243) |

`CreateEnvironment` 把 API 注入各模组的环境，代码直接调用这两个名字。需要自己访问注册表时用 `GLOBAL.AllRecipes`。实际世界生成的 `isworldgen` 为真，注入会在两个接口定义前返回。前端启动设置会使用另建的环境，运行时构造从 `ModManager` 保存的已启用模组环境取回调。[环境与 GLOBAL](../../../../raw/current/scripts/mods.lua#L258-L292) [API 注入](../../../../raw/current/scripts/mods.lua#L317-L320) [世界生成门禁](../../../../raw/current/scripts/modutil.lua#L430-L438) [前端环境](../../../../raw/current/scripts/mods.lua#L374-L406) [运行环境保存](../../../../raw/current/scripts/mods.lua#L476-L480) [查找环境](../../../../raw/current/scripts/mods.lua#L228-L234)

## 关键流程

1. **派发发生在基础构造中。** `Recipe._ctor` 先给 `rpc_id` 写入构造序号，按 `tab == nil` 设置 `is_deconstruction_recipe`，将对象放进 `AllRecipes[name]`。存在 `ModManager` 时，才按两种 Hook 分别取回调并用当前对象调用。取表在每次构造时发生，只查 `enabledmods` 中的模组，没有沿用前一次构造的列表。[初始 RPC ID](../../../../raw/current/scripts/recipe.lua#L113-L117) [写入与调用](../../../../raw/current/scripts/recipe.lua#L174-L192) [取回调](../../../../raw/current/scripts/mods.lua#L818-L838)
2. **具名查表漏传配方名。** `GetPostInitFns(type, id)` 收到 `id` 时才按键取列表，否则对该类型的整张表执行 `ipairs`。构造调用 `GetPostInitFns("RecipePostInit")` 时省略了 `id`，因此普通字符串名下的列表不会被遍历。Any 采用按数字序号追加的回调数组，同一取法可以收集回调。该快照的 Lua 中，两类标识符只在所列登记和构造入口出现。[登记结构](../../../../raw/current/scripts/modutil.lua#L601-L623) [调用参数](../../../../raw/current/scripts/recipe.lua#L184-L191) [取表分支](../../../../raw/current/scripts/mods.lua#L818-L838)
3. **派发之后才完成配方类型、分类和最终 ID。** `Recipe2` 向基础构造传入 `nil` 作为 `tab`，所以此时 Any 回调看到的拆解标记为 `true`，直到 `Recipe2` 自己把它设回 `false`。`DeconstructRecipe` 则在基础构造后把拆解标记和 `nounlock` 均设为 `true`。`AddRecipe2` 随后按传入的 `config.nounlock` 选默认分类，追加显式分类，再用 `SetModRPCID()` 写入配方名的 `smallhash` 并返回对象。若要观察自己刚注册配方的最终标记、分类或 ID，在 [[reference/api/recipes/add-recipe-2#关键接口|AddRecipe2]] 返回后读取。[子类修正](../../../../raw/current/scripts/recipe.lua#L229-L243) [分类与返回](../../../../raw/current/scripts/modutil.lua#L732-L756) [最终 ID](../../../../raw/current/scripts/recipe.lua#L200-L209)

   主机菜单调用本地 Builder。非主模拟的 PlayerController 在无 locomotor 时直接发送。有 locomotor 时须通过 `CanLocomote()` 才设置动作预览回调，由该回调执行发送。实际发出的 `MakeRecipeFromMenu` RPC 携带当时的 `recipe.rpc_id`。收到有效参数且玩家有 Builder 时，服务端用该 ID 在 `AllRecipes` 中匹配配方。[主机和远端入口](../../../../raw/current/scripts/components/builder_replica.lua#L424-L430) [远端发送条件](../../../../raw/current/scripts/components/playercontroller.lua#L5778-L5795) [服务端匹配](../../../../raw/current/scripts/networkclientrpc.lua#L960-L975)

## 典型接入

### 修改已有木板配方，并检查晚建配方的回调

在独立测试模组的 `modmain.lua` 顶层使用以下完整代码。联机时在 `modinfo.lua` 设 `client_only_mod = false`、`all_clients_require_mod = true`，两端加载同一模组。普通启动流程先装载原版 `recipes`，随后加载模组，因此 `boards` 与原版分类表都已初始化。另用唯一的字符串名创建一个新配方，复用原版木板产物。[原版配方装载](../../../../raw/current/scripts/main.lua#L225-L228) [模组装载](../../../../raw/current/scripts/main.lua#L394-L402) [木板配方](../../../../raw/current/scripts/recipes.lua#L457-L461) [Ingredient 注入](../../../../raw/current/scripts/modutil.lua#L830-L834) [客户端启用](../../../../raw/current/scripts/networking.lua#L347-L355) [分类装载](../../../../raw/current/scripts/recipes.lua#L1766) [MODS 定义](../../../../raw/current/scripts/recipes_filter.lua#L33) [分类注册表](../../../../raw/current/scripts/recipes_filter.lua#L60-L63) [排序表](../../../../raw/current/scripts/recipes_filter.lua#L1712-L1716)

```lua
local name = "dstwiki_recipe_hook_probe"
local named_hits = 0
local any_hits = 0
local before_flag, before_filter, before_rpc
local mods_filter = GLOBAL.CRAFTING_FILTERS.MODS.default_sort_values

AddRecipePostInit("boards", function(recipe)
    recipe.numtogive = 2
    print("[recipe hook] existing", recipe.name, recipe.numtogive)
end)

AddRecipePostInit(name, function()
    named_hits = named_hits + 1
end)

AddRecipePostInitAny(function(recipe)
    if recipe.name == "boards" then
        print("[recipe hook] any existing", recipe.name, recipe.numtogive)
    elseif recipe.name == name then
        any_hits = any_hits + 1
        before_flag = recipe.is_deconstruction_recipe
        before_filter = mods_filter[name] ~= nil
        before_rpc = recipe.rpc_id
        recipe.numtogive = 2
    end
end)

local recipe = AddRecipe2(name, { Ingredient("log", 2) }, GLOBAL.TECH.NONE, {
    product = "boards",
})

print("[recipe hook] callbacks", named_hits, any_hits)
print("[recipe hook] deconstruction", before_flag, recipe.is_deconstruction_recipe)
print("[recipe hook] in MODS", before_filter, mods_filter[name] ~= nil)
print("[recipe hook] rpc_id", before_rpc, recipe.rpc_id)
print("[recipe hook] output count", recipe.numtogive)
```

在执行 `modmain.lua` 的同一端查看启动日志。预期 `existing` 打印 `boards 2`，对应具名回调当场修改原版配方，`any existing` 再打印 `boards 2`，对应 Any 补调读取到同一对象。`callbacks` 打印 `0 1`，对应新配方跳过具名回调并进入 Any 回调。`deconstruction` 打印 `true false`，`in MODS` 打印 `false true`，`rpc_id` 分别打印构造序号和注册后的名称哈希。`output count` 打印 `2`，对应对产量字段的修改经过构造保留到了返回对象。停用测试模组后重新加载游戏会话可撤销此示例的改动。[补调](../../../../raw/current/scripts/modutil.lua#L601-L623) [构造派发](../../../../raw/current/scripts/recipe.lua#L174-L192) [分类写入](../../../../raw/current/scripts/modutil.lua#L713-L720) [注册收尾](../../../../raw/current/scripts/modutil.lua#L735-L755)

## 常见陷阱与限制

- 在 Any 回调中用 `if recipe.is_deconstruction_recipe then return end` 跳过拆解配方，也会跳过尚在基础构造中的普通 `Recipe2`。需要覆盖某个晚建配方时先按已知配方名匹配，需要检查自己登记配方的最终类型时读取接口返回对象。[基础标记和派发](../../../../raw/current/scripts/recipe.lua#L174-L192) [子类标记](../../../../raw/current/scripts/recipe.lua#L229-L243)
- 两个入口都追加登记，重复注册会重复执行注册当下的补调。Any 的重复条目还会参与后续构造。没有观察到预期日志时，先核对该端是否加载模组和目标配方名，再查触发阶段。注册当下直接调用回调中的错误会进入模组装载的报错路径，构造派发的包装则会记录 `error calling`。[两种注册](../../../../raw/current/scripts/modutil.lua#L601-L623) [构造包装](../../../../raw/current/scripts/mods.lua#L153-L166) [装载报错](../../../../raw/current/scripts/mods.lua#L555-L576)

## 验证记录

- 2026-12-03，Steam buildid 26797476。核对了接口注入、同步补调、具名漏派发、Any 后续派发、配方对象的字段与分类时序，以及示例所用名称和读取位置。
- 未覆盖实际多模组同时修改同一字段的结果、前端预加载的运行效果与外部模组对派发的改写。
- 游戏运行未执行。示例日志观察的是配方字段，远端 RPC 收发依据源码核对。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/recipes/index|制作配方 API]]。
