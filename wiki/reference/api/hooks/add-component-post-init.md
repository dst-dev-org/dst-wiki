---
title: AddComponentPostInit 组件挂载回调
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 按组件名修改各宿主新挂载的组件实例，判断宿主字段、Prefab 后续配置与动作登记何时可用。
aliases: [AddComponentPostInit, 修改已有组件的实例, 组件后初始化, 组件挂载后执行]
tags: [modding, component, callback, post-init, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, entityscript.lua, entityreplica.lua, componentactions.lua, mainfunctions.lua, components/finiteuses.lua, prefabs/axe.lua, bufferedaction.lua, actions.lua, stategraphs/SGwilson.lua, prefabs/shadow_heart_vein.lua, screens/consolescreen.lua, widgets/textedit.lua, modindex.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddComponentPostInit 组件挂载回调

## 快速判断

- 想在多种宿主新装同一种组件时修改实例，在 `modmain.lua` 顶层调用 `AddComponentPostInit(component, fn)`。组件可以在 Prefab 工厂里装入，也可以在实体已存在时动态装入。[登记](../../../../raw/current/scripts/modutil.lua#L566-L573)、[新增组件与派发](../../../../raw/current/scripts/entityscript.lua#L632-L667)
- 回调收到 `fn(component, inst)`，依次是新建的组件实例和宿主实体。此时在 `inst.components` 中按组件名索引即可取得同一实例。调用方在 `AddComponent` 返回后仍可设置同一组件的字段。[挂载与派发](../../../../raw/current/scripts/entityscript.lua#L653-L667)、[斧头工厂后续配置](../../../../raw/current/scripts/prefabs/axe.lua#L110-L117)
- Hook 随执行 `AddComponent` 的一端运行，并从该端已启用的模组取回调。玩法组件依宿主的主模拟门禁判断。例如原版 `axe` 在非主模拟端提前返回，在主模拟的非 `quagmire` 模式下安装 `finiteuses`。[分发](../../../../raw/current/scripts/entityscript.lua#L632-L667)、[取回调](../../../../raw/current/scripts/mods.lua#L818-L837)、[斧头端与模式门禁](../../../../raw/current/scripts/prefabs/axe.lua#L94-L117)

## 关键接口

`AddComponentPostInit(component, fn)` 由模组环境直接提供。登记时，`component` 填传给 `inst:AddComponent` 的原始组件名，例如 `"finiteuses"`。登记和取表按原键精确匹配。重复调用会按登记顺序追加，登记函数没有显式返回值或注销句柄。派发方忽略 `fn` 的返回值，直接调整传入的组件实例即可。[环境注入](../../../../raw/current/scripts/mods.lua#L317-L319)、[登记与追加](../../../../raw/current/scripts/modutil.lua#L566-L573)、[取表与派发](../../../../raw/current/scripts/entityscript.lua#L655-L667)

游戏运行时，加载器在模组环境中执行 `modmain.lua`。实际世界生成阶段传入 `isworldgen = true`，在安装该接口前提前返回，也跳过 `modmain.lua`。[运行时加载](../../../../raw/current/scripts/mods.lua#L539-L545)、[在环境中执行](../../../../raw/current/scripts/mods.lua#L565-L571)、[世界生成门禁](../../../../raw/current/scripts/modutil.lua#L430-L439)

前端部分加载创建两个独立环境，`frontend_env` 执行 `modservercreationmain.lua`，`env` 执行 `modworldgenmain.lua`。两者传入同一个 `self.worldgen`，为真时都在安装前返回，为假或 `nil` 时都可见此接口。游戏运行时的回调登记放在 `modmain.lua`，使登记进入游戏加载使用的模组环境。[前端建环境](../../../../raw/current/scripts/mods.lua#L384-L389)、[前端入口](../../../../raw/current/scripts/mods.lua#L404-L406)、[初始化各自回调表](../../../../raw/current/scripts/modutil.lua#L178-L184)、[共同门禁](../../../../raw/current/scripts/modutil.lua#L436-L439)

## 关键流程

1. **检查和加载。** `EntityScript:AddComponent` 先用小写名查重，重复添加会提前返回已有实例。成功新增的路径用原名加载组件类型，随后调用 `ReplicateComponent(name)`。它会按可复制组件表和宿主状态决定是否构造 replica。[重名检查与加载](../../../../raw/current/scripts/entityscript.lua#L632-L653)、[组件模块加载](../../../../raw/current/scripts/entityscript.lua#L52-L59)、[replica 分支](../../../../raw/current/scripts/entityreplica.lua#L34-L59)
2. **构造、挂载和执行。** 调用组件构造器 `cmp(self)`，写入 `self.components[name]` 和小写名查重表。之后 `GetPostInitFns("ComponentPostInit", name)` 按本端已启用模组和各自的登记顺序收集新列表，再依次调用 `fn(loadedcmp, self)`。同一实例会交给每个已登记函数，后一次赋值可以覆盖前一次。[构造与派发](../../../../raw/current/scripts/entityscript.lua#L653-L663)、[收集列表](../../../../raw/current/scripts/mods.lua#L818-L837)
3. **登记动作并返回。** 回调执行完才调用 `RegisterComponentActions(name)`，按已有原版或模组动作表为该实体记录匹配的组件编号，随后把本次新增的组件返回给调用方。[调用顺序](../../../../raw/current/scripts/entityscript.lua#L659-L667)、[动作组件登记](../../../../raw/current/scripts/componentactions.lua#L3192-L3213)

登记即时追加到模组表，已经挂载的组件不会补调，正在派发的调用使用刚才收集的列表。下一次成功添加同名组件会重新收集函数；`RemoveComponent` 清理旧组件的查重记录后，同一实体也能再次添加并触发回调。[登记](../../../../raw/current/scripts/modutil.lua#L566-L573)、[重新取表](../../../../raw/current/scripts/mods.lua#L818-L837)、[新增与移除](../../../../raw/current/scripts/entityscript.lua#L632-L684)

## 典型接入

### 将普通斧头的 CHOP 耐久消耗加倍

把以下完整代码放进已启用的服务端模组 `modmain.lua`。使用原版 `axe`，无需新资源或新 Prefab。创建模组文件可参照 [[cookbook/mod-starter#最小-demo|模组起步示例]]。[模组加载](../../../../raw/current/scripts/mods.lua#L539-L555)、[普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291-L294)

`finiteuses` 构造时的动作消耗表为空。斧头工厂在 `AddComponent("finiteuses")` 返回后才设置总次数、当前次数、耗尽回调和 `CHOP` 的基础消耗 `1`。`SpawnPrefabFromSim` 在工厂返回后才统一设置 `inst.prefab`。因此在 Hook 内安装实例的消耗回调，等 `finiteuses` 实际读取消耗时再按宿主注册名筛选。具体方法见 [[reference/components/finiteuses#关键接口|finiteuses 接口]]。[组件构造](../../../../raw/current/scripts/components/finiteuses.lua#L10-L21)、[斧头工厂](../../../../raw/current/scripts/prefabs/axe.lua#L63-L117)、[工厂返回后设置名称](../../../../raw/current/scripts/mainfunctions.lua#L387-L397)、[消耗回调的调用](../../../../raw/current/scripts/components/finiteuses.lua#L97-L112)

```lua
AddComponentPostInit("finiteuses", function(component, inst)
    local world = GLOBAL.TheWorld
    if world == nil or not world.ismastersim then
        return
    end

    local previous = component.modifyuseconsumption
    component:SetModifyUseConsumption(function(uses, action, doer, target, item)
        if previous then
            uses = previous(uses, action, doer, target, item)
        end
        if inst.prefab == "axe" and action == GLOBAL.ACTIONS.CHOP then
            return (uses or 1) * 2
        end
        return uses
    end)
end)
```

本例筛选普通斧头和 `ACTIONS.CHOP`。目标由原版动作判断，也可以是 `shadow_heart_vein` 这类用 `CHOP` 的实体。以玩家状态图的普通砍击分支为例，`PerformBufferedAction` 执行 `BufferedAction:Do`，其中先检查有效性、再调用动作函数。动作函数返回成功且动作使用的物品仍有效时，调用物品实体的 `OnUsedAsItem`。实体遍历自己的组件，逐个调用实现了该方法的组件。[非树目标](../../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L199-L203)、[CHOP 条件及执行](../../../../raw/current/scripts/actions.lua#L1741-L1765)、[普通砍击的状态图执行点](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L5098-L5104)、[执行缓冲动作](../../../../raw/current/scripts/entityscript.lua#L1687-L1705)、[物品使用派发](../../../../raw/current/scripts/bufferedaction.lua#L22-L36)、[转发给物品组件](../../../../raw/current/scripts/entityscript.lua#L1819-L1825)

`2` 是每次耐久消耗的倍率。`finiteuses` 先计算适用的角色效率，本例再接续原有消耗回调并对普通斧头的 `CHOP` 加倍。原回调若返回 `nil` 或 `false`，先按原版规则回退到 `1` 次再乘 `2`。返回 `0` 时仍消耗 `0` 次。其他物品或动作沿用原有结果。[消耗顺序](../../../../raw/current/scripts/components/finiteuses.lua#L101-L112)、[原版回退](../../../../raw/current/scripts/components/finiteuses.lua#L85-L87)

**验证与排查。** 在只启用本例的普通测试世界，用主模拟控制台确认 `print(TheWorld.ismastersim)` 为 `true`。把下面一整行粘贴到控制台，按一次回车执行。本命令在一个 Lua 块内新建普通斧头并直接调用组件消费入口，省略角色、目标、状态图和动作判定，只量取剩余次数的差值。[控制台输入](../../../../raw/current/scripts/screens/consolescreen.lua#L247-L259)、[粘贴字符过滤](../../../../raw/current/scripts/widgets/textedit.lua#L196-L203)、[每条命令建一个 Lua 块](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2194)、[生成返回实体](../../../../raw/current/scripts/mainfunctions.lua#L429-L437)、[消费入口](../../../../raw/current/scripts/components/finiteuses.lua#L101-L112)

```lua
local axe = SpawnPrefab("axe"); local finiteuses = axe.components.finiteuses; if finiteuses ~= nil then local before = finiteuses:GetUses(); finiteuses:OnUsedAsItem(ACTIONS.CHOP); print(axe.prefab, before - finiteuses:GetUses()) else print("axe: no finiteuses") end; axe:Remove()
```

预期输出 `axe` 和 `2`。若输出 `axe: no finiteuses`，先检查控制台的执行端和游戏模式。若输出 `axe` 和 `1`，先查服务器日志是否加载了此模组的 `modmain.lua`，以及有没有 `error calling ComponentPostInit: finiteuses`。如果把筛选移到外层 Hook 后才开始输出 `1`，检查 `inst.prefab` 是否还未设置。停用模组并重启测试世界后，重跑命令预期输出 `axe` 和 `1`。命令在输出结果后移除临时斧头。[宿主门禁与原版消耗](../../../../raw/current/scripts/prefabs/axe.lua#L94-L117)、[实例命名时机](../../../../raw/current/scripts/mainfunctions.lua#L387-L397)、[加载日志](../../../../raw/current/scripts/mods.lua#L550-L555)、[回调报错](../../../../raw/current/scripts/mods.lua#L153-L162)、[测试对象移除](../../../../raw/current/scripts/entityscript.lua#L1738-L1754)

若日志有上述回调错误，游戏会标记该模组出错，将其普通启用标志设为 `false` 并保存。本次已收集的回调列表仍按原调用循环处理。修好报错的回调后，确认模组重新启用，再重启世界验证。[登记失败模组](../../../../raw/current/scripts/mods.lua#L584-L588)、[保存禁用状态](../../../../raw/current/scripts/mods.lua#L603-L611)、[模组启用标志](../../../../raw/current/scripts/modindex.lua#L993-L999)、[回调循环](../../../../raw/current/scripts/entityscript.lua#L659-L665)

## 常见陷阱与限制

- **组件名拼错或重复登记。** 键名不匹配时，取表会跳过这条登记。先核对 `AddComponent` 使用的原名和大小写。同一函数登记两次会在一次组件添加中执行两次，本例的两层包装会让普通斧头的 `CHOP` 消耗乘以 `4`。遇到倍率叠加时，检查 `modmain.lua` 和它通过 `modimport` 执行的文件是否重复登记。[按原键登记](../../../../raw/current/scripts/modutil.lua#L566-L573)、[原键取表](../../../../raw/current/scripts/mods.lua#L818-L837)、[逐项调用](../../../../raw/current/scripts/entityscript.lua#L659-L663)、[导入时执行文件](../../../../raw/current/scripts/mods.lua#L301-L314)
- **需要整只实体的最终配置。** 工厂可在 Hook 之后补挂其他组件、覆盖字段，或要等工厂返回才设置注册名。只修改某个 Prefab 的工厂成品时，使用 [[reference/api/hooks/add-prefab-post-init|AddPrefabPostInit]]；对动态安装的组件，在其实际添加或消费路径上接入。[斧头后续配置](../../../../raw/current/scripts/prefabs/axe.lua#L110-L129)、[预制物回调分发](../../../../raw/current/scripts/mainfunctions.lua#L387-L397)
- **把挂载当作动作或同步入口。** `RegisterComponentActions` 读取已有动作定义表。它发生在 Hook 之后；修改一个普通组件实例也应按所改字段实际使用的同步机制判断客户端可见性。[挂载时序](../../../../raw/current/scripts/entityscript.lua#L653-L665)、[动作定义与实体登记](../../../../raw/current/scripts/componentactions.lua#L3179-L3213)、[replica 分支](../../../../raw/current/scripts/entityreplica.lua#L34-L59)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的模组环境、回调登记、取表和报错处置、组件和动作登记时序、重复添加与移除，以及普通斧头工厂、CHOP 耐久消耗和控制台提交路径。
- 未覆盖自定义组件的构造契约、replica 同步细节、其他模组同时改写消耗回调或旧存档中的个别物品设置。
- 游戏未运行。控制台输出为按源码推导的预期，联机与实际 CHOP 动作均未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/hooks/index|Hook API 索引]]。
