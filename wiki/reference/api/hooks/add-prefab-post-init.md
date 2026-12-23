---
title: AddPrefabPostInit：在指定 Prefab 的实例构造后接入
created: 2026-12-02
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 按注册名挂接实例回调，判断主模拟组件何时可改，以及实例名与请求名不同时哪些回调会执行。
aliases: [AddPrefabPostInit, 指定预制物生成后执行, 修改原版实体初始化, Prefab 实例后初始化]
tags: [modding, prefab, callback, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, mainfunctions.lua, entityscript.lua, prefabs/world.lua, prefabs/flower.lua, prefabs/pickaxe.lua, components/tool.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddPrefabPostInit：在指定 Prefab 的实例构造后接入

## 快速判断

- 想给某一种原版实体改初始组件参数，在已启用模组的 `modmain.lua` 顶层调用 `AddPrefabPostInit("pickaxe", fn)`。登记时保存函数，生成鹤嘴锄时才把这一个实例交给它。[登记](../../../../raw/current/scripts/modutil.lua#L593-L599)、[构造与调用](../../../../raw/current/scripts/mainfunctions.lua#L388-L397)
- 同一个键可以挂多个函数。它们操作同一实例，给同一字段赋值时，后一次写入可能覆盖前一次。把必须连续执行的调整放进自己的一个回调。[按键追加](../../../../raw/current/scripts/modutil.lua#L593-L599)、[汇集函数](../../../../raw/current/scripts/mods.lua#L829-L832)、[逐项调用](../../../../raw/current/scripts/mainfunctions.lua#L394-L405)
- 回调发生在该端工厂返回之后。它本身没有主模拟门禁；客户端也加载了模组且在本地构造对应实例时，可进入回调。涉及玩法组件时，在回调里检查 `GLOBAL.TheWorld.ismastersim`，并核对目标工厂在哪一端挂载组件。[实例分发](../../../../raw/current/scripts/mainfunctions.lua#L388-L397)、[鹤嘴锄的两端分支](../../../../raw/current/scripts/prefabs/pickaxe.lua#L85-L102)

## 关键接口

`AddPrefabPostInit(prefab, fn)` 由模组环境直接提供。`prefab` 填实际注册名字符串，如 `"pickaxe"`。登记按原键追加，不检查该名称是否存在。注册时按 `prefab.name` 精确取表，中文显示名、标签、文件路径或通配符都不能代替注册名。没有对应注册项的键不会进入定名缓存，生成时也不会报告 Hook 键未命中。开启模组初始化日志时，登记会打印传入的键名。登记函数没有显式返回值，也没有返回注销句柄。[环境注入](../../../../raw/current/scripts/mods.lua#L317-L319)、[按键追加](../../../../raw/current/scripts/modutil.lua#L593-L599)、[初始化日志](../../../../raw/current/scripts/modutil.lua#L145-L150)、[按注册名缓存](../../../../raw/current/scripts/mainfunctions.lua#L139-L142)、[命名回调分发](../../../../raw/current/scripts/mainfunctions.lua#L392-L405)

`fn(inst)` 收到工厂返回的实体实例，只有这一个参数。直接修改 `inst` 或它已有的组件即可。分发方忽略回调返回值，返回另一个对象或 `false` 都不能替换本次实例或阻止后续回调。[构造与分发](../../../../raw/current/scripts/mainfunctions.lua#L388-L410)、[返回原实例 GUID](../../../../raw/current/scripts/mainfunctions.lua#L413-L417)

### 登记何时生效

1. **加载模组。** 运行时加载器在模组环境中执行 `modmain.lua`，环境中的 `GLOBAL` 指向游戏全局。实际世界生成阶段会在安装此 API 之前提前返回，也跳过 `modmain.lua`。前端部分加载要单独看：它另建环境执行 `modservercreationmain.lua` 与 `modworldgenmain.lua`。当传入的 `isworldgen` 为假时环境中也可见此函数，但这次加载没有执行游戏用的 `modmain.lua`。[运行环境](../../../../raw/current/scripts/mods.lua#L289-L291)、[加载分支](../../../../raw/current/scripts/mods.lua#L539-L545)、[执行脚本](../../../../raw/current/scripts/mods.lua#L565-L571)、[世界生成门禁](../../../../raw/current/scripts/modutil.lua#L436-L437)、[前端环境](../../../../raw/current/scripts/mods.lua#L384-L389)、[前端入口](../../../../raw/current/scripts/mods.lua#L404-L406)
2. **注册 Prefab。** 管理器遍历已启用模组，按键取出登记的函数，包装后放入一个新列表。`RegisterPrefabsImpl` 以注册名缓存这份列表。晚登记的回调不会自动进入当前这份缓存。等同一注册名再次注册并重新取表时，若本端仍启用该模组且其环境还保有这条登记，回调就会进入新的缓存。[汇集并返回新表](../../../../raw/current/scripts/mods.lua#L818-L837)、[按注册名重取并缓存](../../../../raw/current/scripts/mainfunctions.lua#L129-L143)
3. **生成实例。** `SpawnPrefabFromSim` 取请求名的路径末段并转小写，找到工厂后调用它。若返回的 `inst` 非空，先设置实例名，再运行实例名对应的缓存列表；此轮结束时若 `inst.prefab` 与请求名不同，再运行请求名对应的缓存列表。随后每次分发都重新调用 `GetPostInitFns("PrefabPostInitAny")` 取出并执行 Any 回调，最后在世界存在时派发 `entity_spawned`。同一列表由 `pairs` 遍历，不能把其中两个回调的相对执行顺序当作接口保证。[请求名与查找](../../../../raw/current/scripts/mainfunctions.lua#L373-L379)、[设置实例名](../../../../raw/current/scripts/entityscript.lua#L840-L843)、[分组分发与事件](../../../../raw/current/scripts/mainfunctions.lua#L388-L417)

## 典型接入

### 将普通鹤嘴锄的基础采矿工作量设为 2

将以下代码放入模组的 `modmain.lua`，在测试世界启用该模组，使主模拟实际加载它。只在客户端启用的模组无法修改服务器上的 `tool`。新建模组可从 [[cookbook/mod-starter#最小-demo|模组起步示例]] 开始，无需新增资源或注册 Prefab。[服务端模组筛选](../../../../raw/current/scripts/mods.lua#L197-L206)、[按本端已启用模组取回调](../../../../raw/current/scripts/mods.lua#L818-L832)

普通鹤嘴锄和黄金鹤嘴锄是两个独立注册。普通鹤嘴锄在主模拟上安装 `tool` 并登记 `MINE`，省略效率参数时默认值为 1。[原版注册](../../../../raw/current/scripts/prefabs/pickaxe.lua#L244-L246)、[端与组件](../../../../raw/current/scripts/prefabs/pickaxe.lua#L85-L102)、[效率读写](../../../../raw/current/scripts/components/tool.lua#L37-L44)

```lua
AddPrefabPostInit("pickaxe", function(inst)
    local world = GLOBAL.TheWorld
    if world == nil or not world.ismastersim then
        return
    end

    local tool = inst.components.tool
    if tool ~= nil then
        tool:SetAction(GLOBAL.ACTIONS.MINE, 2)
    end
end)
```

这里的 `2` 是采矿动作读取的基础工作量。角色倍率、反冲和特殊工作量处理仍会影响目标实际承受的工作量，不能把基础值直接换算成挖碎每块岩石所需的次数。[采矿动作](../../../../raw/current/scripts/actions.lua#L1768-L1769)、[工具值与倍率](../../../../raw/current/scripts/actions.lua#L1704-L1717)、[目标结算](../../../../raw/current/scripts/actions.lua#L1720-L1735)

**验证与排查。** 在只启用本示例的测试世界，进入世界后按以下顺序检查。

1. 在控制台执行 `print(TheWorld.ismastersim)`。值为 `true` 时再测组件；值为 `false` 时先切换到可执行服务器命令的控制台。这个值标识命令执行端，模组是否已加载要另查。[主模拟标志](../../../../raw/current/scripts/prefabs/world.lua#L426-L431)、[非主模拟提前返回](../../../../raw/current/scripts/prefabs/pickaxe.lua#L85-L92)
2. 核对 `AddPrefabPostInit` 的登记键。普通鹤嘴锄填 `pickaxe`，黄金鹤嘴锄的注册名是 `goldenpickaxe`。排查其他 Prefab 时，先查传给 `Prefab(...)` 的名称。遇到下文玫瑰一类会改实例名的工厂，再核对 `inst.prefab` 和实际请求名是否分别命中回调。[注册名参数](../../../../raw/current/scripts/prefabs/pickaxe.lua#L244-L246)、[传给 Prefab](../../../../raw/current/scripts/prefabs/pickaxe.lua#L121)、[实例名与请求名分发](../../../../raw/current/scripts/mainfunctions.lua#L392-L405)
3. 执行 `local p = SpawnPrefab("pickaxe"); print(p.components.tool:GetEffectiveness(ACTIONS.MINE)); p:Remove()`，预期打印 `2` 并清理刚生成的普通鹤嘴锄。[生成并取回实例](../../../../raw/current/scripts/mainfunctions.lua#L429-L437)、[组件读值](../../../../raw/current/scripts/components/tool.lua#L37-L44)、[实例移除](../../../../raw/current/scripts/entityscript.lua#L1738)
4. 主模拟仍打印 `1`，说明读到了原版效率。先确认测试世界启用了此模组，检查服务器日志中该模组的 `modmain.lua` 加载记录和回调错误。确认代码已放在 `modmain.lua` 顶层后重启测试世界，使回调在 Prefab 注册时进入缓存，再用同一命令新建普通 `pickaxe`。做撤销对照时，停用模组并重启世界，新建实例预期为 `1`。[加载日志与入口](../../../../raw/current/scripts/mods.lua#L539-L555)、[回调错误处理](../../../../raw/current/scripts/mods.lua#L153-L162)、[定名缓存](../../../../raw/current/scripts/mainfunctions.lua#L139-L142)、[实例分发](../../../../raw/current/scripts/mainfunctions.lua#L394-L405)、[原版赋值](../../../../raw/current/scripts/prefabs/pickaxe.lua#L101-L102)

## 常见陷阱与限制

- **一次生成可能命中两个键。** 原版请求 `flower_rose` 使用 `rosefn`，但工厂把实例命名为 `flower`。正常路径依次命中 `flower` 和 `flower_rose`，两者收到同一实例。把同一函数登记到这两个键，或者重复登记到同一键，都会留下多个调用机会；添加监听或叠加数值的回调要避免重复登记。[玫瑰注册](../../../../raw/current/scripts/prefabs/flower.lua#L264-L266)、[工厂命名](../../../../raw/current/scripts/prefabs/flower.lua#L228-L232)、[按键追加](../../../../raw/current/scripts/modutil.lua#L593-L599)、[两轮调用](../../../../raw/current/scripts/mainfunctions.lua#L392-L405)
- **已在场的实例与读档重建是两种情况。** 登记代码没有遍历现有实体，已在场实例不会收到补发。由 `SpawnSaveRecord` 重建的实体先走生成流程，之后才恢复保存的位置和持久数据；若要使用读档后的最终值，应检查目标组件的加载逻辑。[登记](../../../../raw/current/scripts/modutil.lua#L593-L599)、[读档生成与定位](../../../../raw/current/scripts/mainfunctions.lua#L464-L475)、[恢复持久数据](../../../../raw/current/scripts/mainfunctions.lua#L494-L503)
- **按目标选 Hook。** 只改某个注册名，用本页接口。需要按任意实例的运行时特征筛选，用 `AddPrefabPostInitAny(fn)`；只关心玩家可用 `AddPlayerPostInit(fn)`，其实现是在 Any 回调中检查 `player` 标签。若目标是各种 Prefab 上新装的某种组件，`AddComponentPostInit(component, fn)` 的回调参数是 `(组件实例, 宿主实体)`，触发点在组件装入时。[Any 与玩家筛选](../../../../raw/current/scripts/modutil.lua#L579-L589)、[组件登记](../../../../raw/current/scripts/modutil.lua#L566-L572)、[组件挂载与调用](../../../../raw/current/scripts/entityscript.lua#L653-L665)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的模组环境、登记键校验边界、定名缓存与重新取表、实例分发、玫瑰双键、存档重建及鹤嘴锄示例的组件与工作量消费。
- 未覆盖引擎原生生成内部实现、其他模组改写实例名或组件后的组合效果。
- 未运行游戏；主模拟控制台结果和远端客户端行为均未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/hooks/index|Hook API 索引]]。
