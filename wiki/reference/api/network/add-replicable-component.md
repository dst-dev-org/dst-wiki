---
title: AddReplicableComponent 组件 replica 登记
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在运行时模组入口登记自定义组件，让持有该组件的网络实体在客户端可通过 inst.replica 查询，并排查副本为空或值未同步。
aliases: [AddReplicableComponent, 注册自定义组件副本, 让组件在客户端有可查询的 replica, 客户端 replica 为 nil]
tags: [modding, network, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: [class.lua, consolecommands.lua, debugkeys.lua, entityreplica.lua, entityscript.lua, frontend.lua, main.lua, mainfunctions.lua, modindex.lua, mods.lua, modutil.lua, netvars.lua, networking.lua, prefabs/chester.lua, prefabs/cutgrass.lua, reload.lua, screens/consolescreen.lua, strings.lua, util.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddReplicableComponent 组件 replica 登记

## 快速判断

- 在服务端与客户端的 `modmain.lua` 登记相同的组件名，在主模拟给目标网络实体挂载组件。需要查询时读本端的 `inst.replica[name]`，并处理 `nil`。本端登记、实体标签和本端实例都影响结果。[模组入口](../../../../raw/current/scripts/modutil.lua#L852-L855) [挂载入口](../../../../raw/current/scripts/entityscript.lua#L648-L657) [实体复制及访问条件](../../../../raw/current/scripts/entityreplica.lua#L28-L59) [客户端构造](../../../../raw/current/scripts/entityreplica.lua#L74-L84)
- 为组件准备 `scripts/components/<name>_replica.lua`，返回能以宿主实体为参数调用的构造器。Replica 提供客户端查询接口，需要传输的值要另接网络变量等同步机制。普通组件实例的字段仍由组件本身持有。[副本构造](../../../../raw/current/scripts/entityreplica.lua#L51-L59) [普通组件构造](../../../../raw/current/scripts/entityscript.lua#L648-L657) [网络变量读写约定](../../../../raw/current/scripts/netvars.lua#L42-L54)
- 双方加载同一模组。联机按实际模组目录名查找所需模组并核对版本，服务器清单用 `info_name` 保存来自 `modinfo.lua` 的显示名。本例用 `all_clients_require_mod = true` 声明客户端也需要此模组，并在双方建立相同的 Prefab 和网络字段。用独立客户端观察，房主本地读到 replica 只能确认主模拟路径。[[reference/api/modinfo/fields#运行端与用户配置|模组运行端声明]] [模组清单字段](../../../../raw/current/scripts/mods.lua#L110-L121) [显示名取值](../../../../raw/current/scripts/modindex.lua#L701-L707) [客户端匹配](../../../../raw/current/scripts/networking.lua#L399-L431) [版本核对](../../../../raw/current/scripts/modindex.lua#L1261-L1284) [网络变量声明约定](../../../../raw/current/scripts/netvars.lua#L29-L36)

## 关键接口

| 接口 | 参数、结果和消费者 |
|---|---|
| `AddReplicableComponent(name)` | 运行时模组环境的函数，无返回值。登记键是组件原名，按原样拼接 `components/<name>_replica`。重复登记同名只是将同一个键设为 `true`。登记表在本端共享，实际项目宜使用模组前缀避免重名。世界生成环境在装配此入口前已提前返回。前端局部加载访问的是设置相关入口，示例在运行时 `modmain.lua` 登记。[世界生成分支](../../../../raw/current/scripts/modutil.lua#L430-L438) [模组包装](../../../../raw/current/scripts/modutil.lua#L852-L855) [前端装载](../../../../raw/current/scripts/mods.lua#L382-L409) [运行时装载](../../../../raw/current/scripts/mods.lua#L524-L546) [模块命名](../../../../raw/current/scripts/entityreplica.lua#L47-L59) [登记表](../../../../raw/current/scripts/entityreplica.lua#L5-L26) [登记函数](../../../../raw/current/scripts/entityreplica.lua#L97-L100) |
| `inst.replica[name]` | `EntityScript` 构造时建立 `inst.replica` 容器。普通组件名称经过元表查询，宿主有 `_<name>` 标签且本端已有对应实例时返回该实例，否则该字段为 `nil`。正常的网络初始化路径中，客户端等 `ReplicateEntity` 为该组件构造副本后再查询。[容器初始化](../../../../raw/current/scripts/entityscript.lua#L241-L245) [访问器](../../../../raw/current/scripts/entityscript.lua#L208-L213) [可见条件](../../../../raw/current/scripts/entityreplica.lua#L28-L32) [客户端构造](../../../../raw/current/scripts/entityreplica.lua#L74-L84) |

## 关键流程

1. **主模拟挂载。** `inst:AddComponent(name)` 先加载普通组件类型，再进入 replica 分支，随后才构造普通组件并写入 `inst.components[name]`。对已登记的名称，首次复制会添加 `_<name>` 并构造副本。Replica 构造器此时可接收宿主并读它之前建立的网络变量，访问同名普通组件应留到挂载后的方法。[[reference/api/hooks/add-component-post-init|普通组件挂载与 Hook]] [组件加载及构造](../../../../raw/current/scripts/entityscript.lua#L632-L665) [登记检查及构造](../../../../raw/current/scripts/entityreplica.lua#L34-L59)
2. **客户端初始化。** 初始标签反序列化后的 Lua 入口 `ReplicateEntity(guid)` 找到本端实体并调用其实例方法。实例按本端登记表扫描 `_<name>` 或 `__<name>`，命中就加载、缓存 replica 构造器并创建本端实例。随后才调用 `OnEntityReplicated`。仅有 `__<name>` 可以触发构造，公开查询仍需要 `_<name>`。[Lua 入口](../../../../raw/current/scripts/mainfunctions.lua#L844-L858) [模块构造](../../../../raw/current/scripts/entityreplica.lua#L47-L59) [初始化顺序及标签门禁](../../../../raw/current/scripts/entityreplica.lua#L74-L84) [公开访问](../../../../raw/current/scripts/entityreplica.lua#L28-L32)
3. **移除及恢复。** 主模拟移除已挂的组件时会取消公开 replica。已有副本的路径移除单下划线标签、加双下划线标签，保留本端实例。再挂载时如果仍有双下划线标签，恢复公开标签并复用先前的实例。[组件移除](../../../../raw/current/scripts/entityscript.lua#L670-L684) [标签切换及复用](../../../../raw/current/scripts/entityreplica.lua#L34-L67)

## 典型接入

### 让独立客户端读到主模拟写入的值

五个文件放在同一模组目录。房主与独立客户端的实际目录名一致，文件代码和 `version` 也保持一致。房主在测试世界启用模组，独立客户端成功加入后再观察。[按目录加载](../../../../raw/current/scripts/mods.lua#L550-L555) [客户端临时启用](../../../../raw/current/scripts/networking.lua#L347-L355) [联机检查](../../../../raw/current/scripts/networking.lua#L399-L431)

示例沿用原版草的动画资源用于定位实体，双方在 `SetPristine()` 前声明相同的 `net_tinybyte`（整数 0–7），并用 `set_local(0)` 显式设定本地初值。主模拟独立保存 `private_value`，在组件构造时用 `set(7)` 写入要同步的值。示例实体不持久化，停用模组后重启测试世界即可撤销。[存档筛选](../../../../raw/current/scripts/mainfunctions.lua#L1115-L1119) [Prefab 登记](../../../../raw/current/scripts/mods.lua#L638-L671) [模组脚本搜索路径](../../../../raw/current/scripts/mods.lua#L524-L545) [资源和共同构造段](../../../../raw/current/scripts/prefabs/cutgrass.lua#L1-L33) [原版在 pristine 前声明并设置初值](../../../../raw/current/scripts/prefabs/chester.lua#L636-L648) [字段范围](../../../../raw/current/scripts/netvars.lua#L4-L17) [两种赋值接口](../../../../raw/current/scripts/netvars.lua#L42-L57)

**`modinfo.lua`**

```lua
name = "DST Wiki Replica Demo"
description = "Read a server value from a replica"
author = "DST Wiki example"
version = "1.0"
api_version = 10
dst_compatible = true
all_clients_require_mod = true
```

**`modmain.lua`**

```lua
AddReplicableComponent("dstwiki_replica_demo")
PrefabFiles = { "dstwiki_replica_demo" }
```

**`scripts/prefabs/dstwiki_replica_demo.lua`**

```lua
local assets = { Asset("ANIM", "anim/cutgrass.zip") }

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    inst.AnimState:SetBank("cutgrass")
    inst.AnimState:SetBuild("cutgrass")
    inst.AnimState:PlayAnimation("idle")
    inst._demo_value = net_tinybyte(inst.GUID, "dstwiki_replica_demo.value")
    inst._demo_value:set_local(0)
    inst.entity:SetPristine()

    if TheWorld.ismastersim then
        inst.persists = false
        inst:AddComponent("dstwiki_replica_demo")
    end
    return inst
end

return Prefab("dstwiki_replica_demo", fn, assets)
```

**`scripts/components/dstwiki_replica_demo.lua`**

```lua
return Class(function(self, inst)
    self.private_value = 99
    inst._demo_value:set(7)
end)
```

**`scripts/components/dstwiki_replica_demo_replica.lua`**

```lua
local DemoReplica = Class(function(self, inst)
    self.inst = inst
end)

function DemoReplica:GetValue()
    return self.inst._demo_value:value()
end

return DemoReplica
```

- **创建并观察。** 独立客户端加入后，房主把鼠标指向双方附近的地面，在主机控制台执行 `c_spawn("dstwiki_replica_demo")`。接下来由独立客户端本地执行探针。管理员在游戏内打开控制台时默认是 `Remote`，看到该提示就单按一次 Ctrl，确认变为 `Local` 后再运行下一行。[创建指令](../../../../raw/current/scripts/consolecommands.lua#L206-L224) [生成及定位](../../../../raw/current/scripts/util.lua#L20-L29) [管理员默认模式](../../../../raw/current/scripts/screens/consolescreen.lua#L26-L34) [模式提示](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L78) [Ctrl 切换及执行位置](../../../../raw/current/scripts/screens/consolescreen.lua#L149-L175) [模式名称](../../../../raw/current/scripts/strings.lua#L10130-L10134)

  `local found; for _, e in pairs(Ents) do if e.prefab == "dstwiki_replica_demo" then found = e; break end end; if found then local r = found.replica.dstwiki_replica_demo; print(TheWorld.ismastersim, found:HasTag("_dstwiki_replica_demo"), r and r:GetValue(), found._demo_value:value()); else print("entity missing"); end`

  **读结果。** 独立客户端本地执行时，等该端完成实体初始化和 netvar 同步后，预期输出 `false, true, 7, 7`，依次为是否主模拟、公开标签、replica 查询值和网络变量直读值。实体入 `Ents` 早于初始标签扫描。查到副本只确认本端已构造副本并有公开标签，值还要看最后一项。读到 `0` 时读的是本例明确写入的本地初值，最后一项为 `7` 才读到了主模拟写入的值。若打印 `entity missing` 或仍读到 `0`，可在实体附近稍等再查。若一直读 `0`，回查主模拟写入和两端的声明。[实体入表](../../../../raw/current/scripts/mainfunctions.lua#L512-L521) [Prefab 命名](../../../../raw/current/scripts/mainfunctions.lua#L387-L392) [客户端初始化](../../../../raw/current/scripts/entityreplica.lua#L74-L84) [网络变量读写](../../../../raw/current/scripts/netvars.lua#L29-L57)
- **验证登记缺失。** 双方使用同一个改版，暂时注释掉 `modmain.lua` 的 `AddReplicableComponent`。重启双方游戏，重新开房、加入并生成测试实体。等初始化和 netvar 同步完成后，再由独立客户端本地执行同一行，预期输出 `false, false, nil, 7`。登记缺失会跳过 replica 路径，独立声明的网络变量仍由普通组件写入。恢复登记行并以相同步骤重新测试即可。[未登记提前返回](../../../../raw/current/scripts/entityreplica.lua#L34-L40) [普通组件的独立构造](../../../../raw/current/scripts/entityscript.lua#L648-L657) [网络变量同步](../../../../raw/current/scripts/netvars.lua#L44-L54)

## 常见陷阱与限制

- **客户端查不到副本。** 先确认宿主在 Prefab 中接入 `AddNetwork()`，并已作为网络实体到达客户端。对于主模拟未联网的实体或远端自己创建的本地实体，这条初始网络复制链不会构造相应的客户端副本。对已到达的网络实体，检查双方是否在各自构造前登记同名组件、主模拟是否挂载、客户端是否已经完成初始标签反序列化和副本构造。客户端自己调用 `AddComponent` 可以走本端构造分支，但该分支只在主模拟加 `_<name>`。缺少这个标签时，构造过也会查到 `nil`。[联网入口](../../../../raw/current/scripts/entityscript.lua#L172-L178) [普通组件挂载](../../../../raw/current/scripts/entityscript.lua#L632-L657) [复制入口](../../../../raw/current/scripts/mainfunctions.lua#L844-L853) [标签与构造条件](../../../../raw/current/scripts/entityreplica.lua#L30-L59) [初始标签分支](../../../../raw/current/scripts/entityreplica.lua#L74-L84)
- **模块加载失败或登记太晚。** 缺失模块或模块返回值不可调用会在本端副本构造阶段报错，主模拟的普通组件构造也在这一阶段之后。同名普通组件的重复挂载会直接返回已有实例，晚登记也不会遍历已有实体补建副本。给已有网络实体动态挂组件时，先查客户端有没有预先构造副本。Lua 中可确认的构造回调在初始标签反序列化后。[普通组件挂载及查重](../../../../raw/current/scripts/entityscript.lua#L632-L657) [副本模块构造](../../../../raw/current/scripts/entityreplica.lua#L47-L59) [预构造与初始标签分支](../../../../raw/current/scripts/entityreplica.lua#L69-L84) [登记函数](../../../../raw/current/scripts/entityreplica.lua#L97-L100)
- **编辑后仍沿用旧登记或实例状态。** 调试 F6 按键检测受 `CHEATS_ENABLED` 控制，调试键脚本还提供重载脚本的加载入口。`reload.lua` 的 Lua 热重载扫描由模块加载器记录的文件。`modmain.lua` 由模组管理器直接加载并在模组环境执行，编辑该文件后，这段扫描不会重跑入口登记。如果重执行 `entityreplica.lua` 本身，它会新建局部登记表。`<name>_replica.lua` 则由 `require` 加载，`Replicas` 保留其返回值。若同一模块命中扫描并成功热替换，旧类表的函数可以就地更新，即使 `Replicas` 仍持有该表。更新函数不会替已有副本重跑构造。要验证登记或构造改动，重启双方游戏、重新加入并生成实体。[调试按键](../../../../raw/current/scripts/frontend.lua#L716-L723) [调试加载入口](../../../../raw/current/scripts/debugkeys.lua#L119-L123) [模组入口装载](../../../../raw/current/scripts/mods.lua#L539-L570) [模组环境执行](../../../../raw/current/scripts/util.lua#L788-L795) [模块加载记录](../../../../raw/current/scripts/main.lua#L121-L153) [登记表和副本缓存](../../../../raw/current/scripts/entityreplica.lua#L5-L28) [缓存读取](../../../../raw/current/scripts/entityreplica.lua#L47-L59) [热重载扫描](../../../../raw/current/scripts/reload.lua#L147-L196) [更新旧模块表](../../../../raw/current/scripts/reload.lua#L31-L58) [重载模块](../../../../raw/current/scripts/reload.lua#L69-L90)
- **查得到副本，但值一直没更新。** 确认双方对同一实体声明了相同的 netvar。主模拟调用 `set` 才走这里的服务端同步写入，客户端用 `value` 读当前本地值。`set_local` 在任一端只写本地值，既不广播也不触发 dirty 事件。`set` 的同步约定是服务端下发，客户端回传需另接请求。普通组件字段也需要显式写入 netvar 才会走这条同步链。[双端声明](../../../../raw/current/scripts/netvars.lua#L29-L36) [同步与本地写入](../../../../raw/current/scripts/netvars.lua#L44-L57) [副本构造参数](../../../../raw/current/scripts/entityreplica.lua#L51-L59)

## 验证记录

- 2026-12-03，Steam buildid 26797476 源码审阅。核对双端模组匹配及启用、运行时模组环境、模块加载、热重载的 Lua 扫描和类表更新、主模拟挂载与移除、客户端初次标签入口及公开查询条件。逐文件核对示例的模组字段、Prefab 注册、资源、组件及副本构造、显式设置本地初值、主模拟写入、登记缺失和控制台执行端。[模组字段读取](../../../../raw/current/scripts/modindex.lua#L599-L652) [Class 构造](../../../../raw/current/scripts/class.lua#L181-L194)
- 游戏运行待验证。示例输出为源码推导。引擎的隐式 netvar 初值、控制台能否观察到同步前的取值、动态附加时机、`TheSim:Reload()` 的内部行为和重连表现待核。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/network/index|网络 API]]。
