---
title: 安全接入 PostInit 与链式包装原版方法
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 按构造时机选择 Hook，给木头的检查方法加逐玩家计数，保留前后包装与全部返回值，并让可选的 Upvalue 探测失败时跳过。
aliases: [PostInit 挂载时机, AddClassPostInit, 链式包装原版方法, 防止重复挂载, Upvalue 查找失败, 撤销实例 Hook, postinit-and-mod-hooks]
tags: [cookbook, modding, post-init, lifecycle, callback, event, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modutil.lua
  - modindex.lua
  - networking.lua
  - gamelogic.lua
  - class.lua
  - strict.lua
  - mainfunctions.lua
  - entityscript.lua
  - prefabs/log.lua
  - prefabs/world.lua
  - prefabs/player_common.lua
  - components/inspectable.lua
  - components/playeractionpicker.lua
  - actions.lua
  - debughelpers.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 安全接入 PostInit 与链式包装原版方法

## 适用条件

在已有 DST 世界模组中，想看每位玩家调用木头检查描述的次数，又要保留角色原话和其他扩展。示例只在主模拟记录，计数跟随玩家实体，不写存档。检查描述也可能被其他代码读取，因此数字表示方法调用次数，不能当作成功检查次数。[木头译名](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557) [检查动作读取描述](../../raw/current/scripts/actions.lua#L1268-L1279) [主模拟判定](../../raw/current/scripts/prefabs/world.lua#L426-L431) [日志中的实体标识](../../raw/current/scripts/entityscript.lua#L219)

先按需要的数据选择入口。下表各行可以独立取舍，示例把它们放在一起，用日志核对构造顺序。

| 需要什么 | 入口和时机 |
|---|---|
| 某个类刚构造好的实例 | `AddClassPostConstruct(模块路径, fn)` 立即加载返回类表的模块并包住 `_ctor`，先调上一层构造器，再用同一组参数调 `fn(self, ...)`。已构造的实例不会补调。[构造包装](../../raw/current/scripts/modutil.lua#L153-L165) [实例创建](../../raw/current/scripts/class.lua#L165-L197) |
| 宿主组件表已指向该组件 | `AddComponentPostInit(组件名, fn)` 收到 `(组件实例, 宿主)`，此后宿主才登记组件动作。此刻 Prefab 工厂可能还在继续配置。[登记](../../raw/current/scripts/modutil.lua#L566-L573) [挂载顺序](../../raw/current/scripts/entityscript.lua#L648-L665) |
| 已完成工厂配置的一种物品 | `AddPrefabPostInit(注册名, fn)` 收到实体。按名回调在注册 Prefab 时缓存，生成时先跑工厂并设名，再派发。实例名与请求名不同时还可能再查请求名。[登记](../../raw/current/scripts/modutil.lua#L592-L599) [缓存](../../raw/current/scripts/mainfunctions.lua#L139-L142) [派发](../../raw/current/scripts/mainfunctions.lua#L387-L410) |
| 每个带 `player` 标签的实体 | `AddPlayerPostInit(fn)` 在通用 Prefab 回调中筛标签，`fn(inst)` 也可能收到其他玩家。不要依赖本地玩家或界面。[筛选](../../raw/current/scripts/modutil.lua#L579-L590) [玩家标签](../../raw/current/scripts/prefabs/player_common.lua#L2453) |
| 世界已经填充，准备做一次诊断 | `AddSimPostInit(fn)` 在本版正常 `DoInitGame` 路径收到 `nil`，位置在 `PopulateWorld` 后、`TheWorld:PostInit()` 前。不能用形参取得玩家，也别等到这一步才登记已有物品的回调。[登记](../../raw/current/scripts/modutil.lua#L340-L344) [填充](../../raw/current/scripts/gamelogic.lua#L933) [派发点](../../raw/current/scripts/gamelogic.lua#L951-L959) [传参](../../raw/current/scripts/mods.lua#L807-L812) |

**查找 `AddClassPostInit` 时**，本版 `scripts` 下所有 Lua 文件按此拼写检索无命中。运行时环境提供 `AddClassPostConstruct` 和 `AddGlobalClassPostConstruct`。本例的 `components/inspectable` 直接返回类表，用前者。后者还需要传全局类名。[环境入口](../../raw/current/scripts/modutil.lua#L346-L354) [全局类查找](../../raw/current/scripts/modutil.lua#L167-L175) [模块返回](../../raw/current/scripts/components/inspectable.lua#L87)

## 最小 demo

### 放在运行时模组中

沿用已有 `modinfo.lua` 的其他元信息，按以下设置让两端使用相同模组。这里为方便核对两端加载而选用这一配置。计数、日志和写入实例的逻辑都限制在主模拟。[字段组合](../../raw/current/scripts/modindex.lua#L684-L685) [远端版本检查](../../raw/current/scripts/networking.lua#L411-L430)

```lua
client_only_mod = false
all_clients_require_mod = true
```

下段整体放进 `modmain.lua` 顶层。替换 `my_mod_` 前缀和日志文案，无需增加资源或 Prefab。`env` 指向本模组环境，用它防止同一环境重复登记。`GLOBAL.` 访问游戏全局，读取可选名称时用 `rawget` 避免未声明全局报错。[加载](../../raw/current/scripts/main.lua#L399) [运行时入口](../../raw/current/scripts/mods.lua#L539-L545) [模组环境](../../raw/current/scripts/mods.lua#L289-L317) [严格全局](../../raw/current/scripts/strict.lua#L21-L25)

```lua
local function IsMaster()
    local world = GLOBAL.rawget(GLOBAL, "TheWorld")
    return world ~= nil and world.ismastersim
end

-- 仅诊断，跳过探测不影响任何实例回调。
local function HasNamedFunction(fn, wanted)
    local lib = GLOBAL.rawget(GLOBAL, "debug")
    local get = GLOBAL.type(lib) == "table" and GLOBAL.rawget(lib, "getupvalue")
    if GLOBAL.type(get) ~= "function" or GLOBAL.type(fn) ~= "function" then
        return false
    end
    for i = 1, 64 do
        local ok, name, value = GLOBAL.pcall(get, fn, i)
        if not ok or name == nil then
            return false
        end
        if name == wanted then
            return GLOBAL.type(value) == "function"
        end
    end
    return false
end

local function Probe()
    if not IsMaster() then
        return
    end
    local action = GLOBAL.ACTIONS.LOOKAT
    local found = action ~= nil
        and HasNamedFunction(action.fn, "ShouldLOOKATStopLocomotor")
    GLOBAL.print("[my_mod_log] upvalue", found and "found" or "skipped")
end

local function InitPlayer(inst)
    if IsMaster() and inst.my_mod_log_queries == nil then
        inst.my_mod_log_queries = 0
    end
end

local function Wrap(cmp, inst)
    if cmp.my_mod_log_wrapped then
        return
    end
    local previous = cmp.GetDescription
    local previous_remove = cmp.OnRemoveFromEntity
    if GLOBAL.type(previous) ~= "function"
        or GLOBAL.type(previous_remove) ~= "function" then
        return
    end

    -- 区分实例自有方法和通过类表查到的方法。
    local own = GLOBAL.rawget(cmp, "GetDescription")
    local own_remove = GLOBAL.rawget(cmp, "OnRemoveFromEntity")
    local active = true
    local Detach

    local function Describe(self, viewer, ...)
        if active and self == cmp and inst.components.inspectable == cmp
            and viewer ~= nil and GLOBAL.type(viewer.my_mod_log_queries) == "number" then
            viewer.my_mod_log_queries = viewer.my_mod_log_queries + 1
            GLOBAL.print("[my_mod_log] queries", viewer.GUID, viewer.my_mod_log_queries,
                cmp.my_mod_log_stage or "prefab")
        end
        return previous(self, viewer, ...)
    end

    local function Remove(self, ...)
        if self == cmp then
            Detach()
        end
        return previous_remove(self, ...)
    end

    Detach = function()
        if not active then
            return
        end
        active = false
        inst:RemoveEventCallback("onremove", Detach)
        inst:RemoveEventCallback("my_mod_stop_log", Detach)
        if cmp.GetDescription == Describe then
            cmp.GetDescription = own
        end
        if cmp.OnRemoveFromEntity == Remove then
            cmp.OnRemoveFromEntity = own_remove
        end
        cmp.my_mod_log_stage = nil
    end

    cmp.my_mod_log_wrapped = true
    cmp.GetDescription = Describe
    cmp.OnRemoveFromEntity = Remove
    inst:ListenForEvent("onremove", Detach)
    inst:ListenForEvent("my_mod_stop_log", Detach)
end

local function Attach(inst)
    if IsMaster() and inst.prefab == "log" and inst.components.inspectable then
        Wrap(inst.components.inspectable, inst)
    end
end

if not GLOBAL.rawget(env, "my_mod_log_registered") then
    env.my_mod_log_registered = true

    -- 两个阶段标记只用于观察接入顺序，去掉后仍能按 Prefab 包装。
    AddClassPostConstruct("components/inspectable", function(cmp, inst)
        if IsMaster() and inst:HasTag("log") then
            cmp.my_mod_log_stage = "class"
        end
    end)
    AddComponentPostInit("inspectable", function(cmp, inst)
        if IsMaster() and inst:HasTag("log") then
            cmp.my_mod_log_stage = cmp.my_mod_log_stage == "class"
                and "class + component" or "component"
            -- 工厂返回前可能尚未设置注册名。已命名实体重挂组件则在此接入。
            Attach(inst)
        end
    end)
    AddPrefabPostInit("log", Attach)
    AddPlayerPostInit(InitPlayer)
    AddSimPostInit(Probe)
end
```

### 怎样确认接入顺序

- 木头在公共段先加 `log` 标签，主模拟随后挂 `inspectable`。该组件构造器保存 `inst` 并给宿主加检查标签。类回调和组件回调用标签标记阶段，最终包装仍要求注册名为 `log`。普通生成时 `SetPrefabName` 在工厂返回后，故首次安装有按名回调兜底。已命名的木头移除再添加组件时，组件回调可直接接入新实例。[工厂](../../raw/current/scripts/prefabs/log.lua#L19-L28) [组件和注册](../../raw/current/scripts/prefabs/log.lua#L48-L60) [类加载路径](../../raw/current/scripts/entityscript.lua#L52-L58) [构造与移除](../../raw/current/scripts/components/inspectable.lua#L1-L11) [设名](../../raw/current/scripts/entityscript.lua#L840-L843)
- `Describe` 先计数，再调用安装时找到的上一层。用 `return previous(self, viewer, ...)` 保留调用对象、额外参数和全部返回值。只取第一个值再返回会丢失可能存在的文本过滤上下文和原作者标识。只改实例，不能在包装内重新调用 `self:GetDescription(viewer)`，否则可能递归进入自身。[描述返回分支](../../raw/current/scripts/components/inspectable.lua#L53-L84) [消费位置](../../raw/current/scripts/actions.lua#L1268-L1278)
- `Detach` 先停用，再用原函数引用撤下监听。若方法仍由本层持有，恢复安装前的实例字段。原先没有自有字段时写回 `nil`，继续走类表查找。若外层已换成另一函数，保留外层，旧闭包即使仍被调用也只转发。组件上的布尔标记保留到该实例废弃，表示不再对同一组件安装第二次。[类表查找](../../raw/current/scripts/class.lua#L102-L109) [监听](../../raw/current/scripts/entityscript.lua#L1214-L1228) [撤销](../../raw/current/scripts/entityscript.lua#L1249-L1255) [事件派发](../../raw/current/scripts/entityscript.lua#L1312-L1326)

## 按需求扩展

- **只改某种物品的检查结果**。从 [[reference/api/hooks/add-prefab-post-init#关键接口|按名实例回调]] 和 [[reference/components/inspectable#关键接口|描述来源]] 选公开入口。若不需要跨宿主观察或组件重挂支持，可以去掉两个阶段标记回调。需要处理重挂时保留 [[reference/api/hooks/add-component-post-init#关键流程|组件回调]]。
- **换成其他玩家或类功能**。逐个玩家的逻辑先看 [[reference/api/hooks/add-prefab-player-post-init#关键流程|标签筛选]]，改构造后的控件先核对 [[reference/api/ui/add-class-post-construct#关键接口|模块返回值和构造参数]]。类包装影响该会话随后经这份类表构造的实例。即使主模拟判断在回调里，两端也都会执行注册时的 `require`。
- **仅在世界可用后诊断**。保留 [[reference/api/loading/add-game-sim-post-init#关键流程|SimPostInit]]。本例只按名称和类型观察 `ACTIONS.LOOKAT.fn` 直接引用的局部函数，不调用、不替换它。第 1 至 64 个槽是示例的查找预算。调试库缺失、读取抛错、找不到名称或类型变化都会跳过。上一层若已包住这个函数，也可能只看到外层变量。不要依赖固定槽号或递归改写未知闭包。[原版枚举示意](../../raw/current/scripts/debughelpers.lua#L44-L52) [局部函数](../../raw/current/scripts/actions.lua#L1208-L1213) [动作中的引用](../../raw/current/scripts/actions.lua#L1227-L1236)

## 边界与验证

**同一环境、同一组件、同一玩家分别防重**。环境标记只覆盖同一 `env` 内重复执行此段，无法撤销已登记的类构造包装。实例停用不改类和注册列表，完整停用须移除代码或禁用模组并重启会话。若其他扩展直接覆盖方法且不转发，本层可能收不到调用。不要用定时回写的方式争夺方法。

**在隔离世界待测**

1. 启动后看主模拟的 `upvalue` 诊断。让两位玩家在亮处空手站定，分别对普通木头使用强制检查加左键，走普通 `LOOKAT` 分支。核对检查台词和各自从 1 开始的计数，普通首次挂载的阶段应为 `class + component`。改查其他物品不应增加木头计数。把探测名称临时换为不存在的名字再重启，预期 `skipped`，检查与计数仍可用。[强制检查](../../raw/current/scripts/components/playeractionpicker.lua#L445-L452) [特殊检查优先分支](../../raw/current/scripts/actions.lua#L1227-L1245)
2. 在主模拟测试代码中对已包装的木头实例 `inst` 调用 `inst:PushEvent("my_mod_stop_log")`。这是本例自定义事件，重复发送后再检查此实例应无新增计数，其他木头仍能记录。另让测试包装在本例之后接管方法并转发，停用后确认外层仍在且描述返回值未丢失。[事件入口](../../raw/current/scripts/entityscript.lua#L1343-L1344)
3. 分别验证拆组件和移实体。`RemoveComponent` 先清宿主表，再调旧组件的 `OnRemoveFromEntity`，本例保留其移除检查标签的行为。`EntityScript:Remove` 路径通过 `onremove` 通知，在清空全部监听前执行本例撤销。玩家计数没有跨实体引用，新玩家实例从零初始化。[拆组件](../../raw/current/scripts/entityscript.lua#L670-L683) [移实体](../../raw/current/scripts/entityscript.lua#L1738-L1754)

已按 Steam buildid 26797476 回核上述入口、木头生成、检查描述的消费者、拆组件与实体移除、可选 Upvalue 探测。未运行游戏，未核验第三方加载顺序、保存迁移或引擎侧销毁分支。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
