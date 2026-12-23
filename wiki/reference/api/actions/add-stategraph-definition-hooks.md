---
title: 状态图定义 Hook 与状态、事件扩展
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在 modmain.lua 改写已有状态图定义、接入新状态与图级事件，核对覆盖、派发顺序和实际生效端。
aliases: [AddStategraphPostInit, AddStategraphState, AddStategraphEvent, 给已有状态图加状态, 修改共享状态图定义, 状态图事件没触发, 状态进不去]
tags: [modding, post-init, callback, state-machine, event, server-client]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, main.lua, stategraph.lua, entityscript.lua, update.lua, prefabs/player_common.lua, prefabs/world.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, screens/consolescreen.lua, screens/redux/servercreationscreen.lua, mainfunctions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 状态图定义 Hook 与状态、事件扩展

## 快速判断

- 在 `modmain.lua` 顶层登记。要在合并完成后改现有定义，用 `AddStategraphPostInit`。要按名字加入 `State` 或图级 `EventHandler`，分别用 `AddStategraphState` 和 `AddStategraphEvent`。动作到状态的入口见 [[reference/api/actions/add-stategraph-action-handler|AddStategraphActionHandler]]。[状态和事件登记](../../../../raw/current/scripts/modutil.lua#L526-L542) [图定义回调登记](../../../../raw/current/scripts/modutil.lua#L556-L563) [模组装载](../../../../raw/current/scripts/mods.lua#L539-L545) [主启动先加载模组](../../../../raw/current/scripts/main.lua#L389-L409)
- 登记键取 `StateGraph(...)` 的第一个参数。普通玩家主模拟图用 `wilson`，开启移动预测的远端本地玩家图用 `wilson_client`。每项登记只由加载该模组且实际构造目标图的一端消费。图定义、缓存和实体实例的关系见 [[reference/api/actions/add-stategraph-action-handler#关键流程|图装配和两端挂载]]。[两张图的构造名](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L29547) [客户端构造名](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L9305) [主模拟挂载](../../../../raw/current/scripts/prefabs/player_common.lua#L2879-L2886) [客户端挂载和清除](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L925)
- 按名字覆盖会影响该端使用同一份图定义的实体。新状态还需要事件、动作处理器或其他代码调用 `GoToState`。图级事件能否执行取决于事件名、派发路径和当前状态的处理结果。[装配和覆盖](../../../../raw/current/scripts/stategraph.lua#L274-L345) [入态](../../../../raw/current/scripts/stategraph.lua#L525-L540) [事件分流](../../../../raw/current/scripts/stategraph.lua#L463-L471)

## 关键接口

| 接口 | 参数与生效方式 |
|---|---|
| `AddStategraphPostInit(graphname, fn)` | `fn(graph)` 收到构造末尾的共享图定义，可原地修改 `graph.states`、`graph.events` 等表。装配顺序是动作处理器、图级事件、状态，各表先放原版条目再合入模组条目，最后才执行回调。回调按 `enabledmods` 顺序收集，每个模组内按登记顺序执行。包装器在成功时返回回调值，构造循环直接调用并丢弃该值，替换图定义要通过原地修改。[登记](../../../../raw/current/scripts/modutil.lua#L556-L563) [取回调](../../../../raw/current/scripts/mods.lua#L818-L838) [回调包装](../../../../raw/current/scripts/mods.lua#L153-L165) [构造消费](../../../../raw/current/scripts/stategraph.lua#L274-L325) |
| `AddStategraphState(graphname, state)` | 传 `GLOBAL.State{...}` 对象。构造器原样保存 `name`，图按这个键写入 `graph.states`，同名状态被整体覆盖。`inst.sg:GoToState(name, params)` 按精确拼写查表，状态名区分大小写。[登记](../../../../raw/current/scripts/modutil.lua#L526-L533) [保留状态名](../../../../raw/current/scripts/stategraph.lua#L213-L223) [合并](../../../../raw/current/scripts/stategraph.lua#L308-L318) [查找](../../../../raw/current/scripts/stategraph.lua#L525-L536) |
| `AddStategraphEvent(graphname, event)` | 传 `GLOBAL.EventHandler(name, fn)` 对象，`fn(inst, data)` 接收实体和事件载荷。构造器要求字符串和函数，将 `name` 转小写。装配时按这个名字在 `graph.events` 中赋值，同名图级处理器被覆盖。发送时采用小写事件名，派发端以传入字符串直接查表。[登记](../../../../raw/current/scripts/modutil.lua#L535-L542) [事件对象](../../../../raw/current/scripts/stategraph.lua#L173-L181) [合并](../../../../raw/current/scripts/stategraph.lua#L296-L305) [查表](../../../../raw/current/scripts/stategraph.lua#L392-L403) [图级回调](../../../../raw/current/scripts/stategraph.lua#L463-L471) |

这三项登记函数只向列表追加对象或回调，无返回值。`AddStategraphPostInit` 的回调在构造时执行。同一加载名再次挂载时复用已装配的缓存定义，晚登记的条目留待下次构造。多模组同名状态或事件以构造时最后一次赋值为准，数据组在构造中通过 `pairs` 遍历，回调则使用 `ipairs`。给自定义状态和事件加模组前缀可避开同名覆盖。[登记](../../../../raw/current/scripts/modutil.lua#L526-L563) [取数据](../../../../raw/current/scripts/mods.lua#L840-L858) [构造遍历](../../../../raw/current/scripts/stategraph.lua#L296-L325) [加载缓存](../../../../raw/current/scripts/entityscript.lua#L62-L73)

### `State{}` 的字段和入态

- `name` 必填。`tags` 是状态标签列表，`events` 接收 `EventHandler` 对象并按事件名索引，`timeline` 接收 `TimeEvent` 对象并按时间升序排列。`GLOBAL.TimeEvent(seconds, fn)` 以入态后的秒数为时间点，`GLOBAL.FrameEvent(frame, fn)` 将帧数乘 `FRAMES`。时间轴回调收到 `inst`。[事件和时间构造](../../../../raw/current/scripts/stategraph.lua#L173-L195) [状态字段和构造](../../../../raw/current/scripts/stategraph.lua#L209-L262) [时间轴回调](../../../../raw/current/scripts/stategraph.lua#L683-L699)
- `GoToState(name, params)` 找到目标后先调用旧状态的 `onexit(inst, name)`。随后重置状态内存和标签，清除超时，切换当前状态，将 `timeinstate` 清零并重设时间轴索引。调用新状态的 `onenter(inst, params)` 并发出 `newstate` 后，才写入 `lastupdatetime` 和 `statestarttime`。`GetTimeInState()` 读取的是当前时间减去 `statestarttime`，所以在 `onenter` 或同步的 `newstate` 实体监听里仍可能读到旧起点计算的时长。[离态和重置](../../../../raw/current/scripts/stategraph.lua#L529-L588) [入态回调和时间起点](../../../../raw/current/scripts/stategraph.lua#L579-L599) [GetTimeInState](../../../../raw/current/scripts/stategraph.lua#L383-L385) [实体同步监听](../../../../raw/current/scripts/entityscript.lua#L1312-L1327)
- `onupdate(inst, dt)` 在持续更新时调用。要使用 `ontimeout(inst)`，先设置 `inst.sg:SetTimeout(seconds)`。更新先处理到期的超时，再处理已到时间点的时间轴回调。提前离开时，后续更新沿用新状态的计时和时间轴。[超时和更新](../../../../raw/current/scripts/stategraph.lua#L656-L705)

## 关键流程

### 事件什么时候进入图级处理器

1. `inst:PushEvent(name, data)` 和 `inst:PushEventImmediate(name, data)` 都先调用实体上已登记的事件监听器。实体有 `sg` 时，即时方式直接进入图的 `HandleEvent`。普通方式需要当前状态或图定义有同名处理器，且 `SGManager` 仍管理这个图实例，才排入状态图事件队列。两条路径其后都还会把事件给实体已有的 Brain。[实体派发](../../../../raw/current/scripts/entityscript.lua#L1312-L1349) [管理者门禁](../../../../raw/current/scripts/stategraph.lua#L39-L45) [处理器存在检查](../../../../raw/current/scripts/stategraph.lua#L401-L403)
2. 普通方式在入队时把该时刻的状态名写入 `data.state`。有传表时直接改写并入队原表，`nil` 或 `false` 时会新建带 `state` 的表。传入可写的表或省略数据。实体仍有效时，状态图管理器才遍历队列。处理每个事件时，`HandleEvent` 用此刻的当前状态尝试状态级处理，并按下一步的规则读取载荷里的 `data.state`。即时方式把载荷直接交给 `HandleEvent`，`nil` 和 `false` 在这里补成空表。[入队](../../../../raw/current/scripts/stategraph.lua#L392-L399) [管理者派发](../../../../raw/current/scripts/stategraph.lua#L145-L157) [缓冲消费与载荷默认值](../../../../raw/current/scripts/stategraph.lua#L463-L488)
3. 当前状态拥有同名处理器，且规范化后的载荷为非表、表里没有 `state` 或 `state` 匹配当前状态名时，先调用状态级处理器。状态级回调返回真值会吞掉这次图级分发。返回 `false` 或 `nil`、未找到处理器或载荷的 `state` 不匹配时，继续尝试图级同名处理器。两个处理器共用 `HandleEvent` 规范化后的载荷，若状态级回调修改了表且继续回退，图级回调可见这些改动。图级回调的返回值由这次派发丢弃，实体监听器已在状态图处理前运行。[状态级门禁](../../../../raw/current/scripts/stategraph.lua#L264-L271) [图级回退和载荷传递](../../../../raw/current/scripts/stategraph.lua#L463-L471) [实体监听顺序](../../../../raw/current/scripts/entityscript.lua#L1312-L1335)

## 典型接入

### 用控制台触发新状态并观察事件回退

在独立的单层测试存档开主模拟与房主客户端同进程的房间，房主在 `TheWorld.ismastersim == true` 的本地控制台验证 `wilson`。房主启用测试模组，远端加载同份模组并开启移动预测，分别用自己的控制台测试。`modinfo.lua` 可按 [[reference/api/actions/add-stategraph-action-handler#典型接入|双端探针方式]] 要求客户端加载。将下方完整代码放入 `modmain.lua`。选普通威尔逊，在安全陆地停稳后测试，期间保持静止和不骑乘。示例只用自有名字注册事件和状态，无需额外资源。`PostInit` 包装本模组登记的图级处理器以打印派发日志。两端都装配图级探针，只有 `wilson` 加入短暂的测试状态。[创建单层或多层房间](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L366-L414) [主模拟标记](../../../../raw/current/scripts/prefabs/world.lua#L426-L431) [模组环境和 `GLOBAL`](../../../../raw/current/scripts/mods.lua#L275-L319) [状态图构造器装载](../../../../raw/current/scripts/main.lua#L217) [主模拟空闲状态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L4203-L4238) [客户端预测开关](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L925)

```lua
local G = GLOBAL
local EVENT = "dst_wiki_api09_sg_event"
local PROBE_STATE = "dst_wiki_api09_sg_state"

AddStategraphState("wilson", G.State{
    name = PROBE_STATE,
    tags = { "busy" },
    onenter = function(inst, step)
        G.print("API09 enter", step)
        inst:PushEventImmediate(EVENT, { step = "consume", consume = true })
        inst:PushEventImmediate(EVENT, { step = "fallback" })
    end,
    onexit = function(inst, nextstate)
        G.print("API09 exit", nextstate)
    end,
    events = {
        G.EventHandler(EVENT, function(inst, data)
            G.print("API09 state", data.step)
            return data.consume == true
        end),
    },
    timeline = {
        G.TimeEvent(0.5, function(inst)
            G.print("API09 timeline", inst.sg.currentstate.name)
            inst.sg:GoToState("idle")
        end),
    },
})

local function RegisterProbe(graphname)
    AddStategraphEvent(graphname, G.EventHandler("DST_WIKI_API09_SG_EVENT", function(inst, data)
        if data.enter and G.TheWorld.ismastersim then
            if inst.sg:HasStateTag("idle") then
                inst.sg:GoToState(PROBE_STATE, data.step)
            else
                G.print("API09 wait for idle")
            end
        end
    end))

    AddStategraphPostInit(graphname, function(graph)
        local handler = graph.events[EVENT]
        local run = handler.fn
        handler.fn = function(inst, data)
            G.print("API09 graph", graph.name, data.step)
            return run(inst, data)
        end
        G.print("API09 definition", graph.name, graph.states[PROBE_STATE] ~= nil)
    end)
end

RegisterProbe("wilson")
RegisterProbe("wilson_client")
```

房主和远端分别在各自控制台用 Local 模式运行这一行。Local 在当前进程执行。多层开房会启动独立服务器，开房界面再作为客户端连入，所以此时房主的 Local 命令走客户端分支。远端用本地玩家的图观察，关闭预测时可能没有目标图。[本地执行分支](../../../../raw/current/scripts/screens/consolescreen.lua#L169-L174) [多层开房和客户端连接](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L366-L399) [命令环境](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2202) [清除客户端图](../../../../raw/current/scripts/prefabs/player_common.lua#L921-L930)

```lua
local p = ThePlayer; local event = "dst_wiki_api09_sg_event"; local graph = TheWorld.ismastersim and "wilson" or "wilson_client"; if p and p.sg and p.sg.sg.name == graph and p.sg.sg.events[event] then p:PushEvent(event, { step = "queued", enter = true }); print("API09 queued", graph) else print("API09 probe unavailable", graph) end
```

- 装配日志预期显示 `API09 definition wilson true` 或 `API09 definition wilson_client false`。同进程房主的 `API09 queued wilson` 是发送后的命令回显。图级探针处理队列时，若角色当时有 `idle` 状态标签，会在图级 `queued` 后输出 `API09 enter queued`，接着看到两次 `API09 state`，只有 `fallback` 进入图级日志。测试状态持续到入态后累计更新时间达到 0.5 秒时，时间轴输出 `API09 timeline` 并调用 `GoToState("idle")`。随后 `API09 exit idle` 中的 `idle` 是传给离态回调的目标名，原版 `idle` 入态时仍可能继续跳转。[装配](../../../../raw/current/scripts/stategraph.lua#L296-L325) [更新与派发](../../../../raw/current/scripts/update.lua#L284-L289) [事件分流](../../../../raw/current/scripts/stategraph.lua#L463-L488) [入态与时间轴](../../../../raw/current/scripts/stategraph.lua#L529-L599) [累计时间与时间点消费](../../../../raw/current/scripts/stategraph.lua#L661-L699) [原版 idle 跳转](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L4203-L4238)
- 远端预期看到 `API09 queued wilson_client` 和 `API09 graph wilson_client queued`，这条路径只验证远端本地事件派发。若打印 `probe unavailable`，先检查本地玩家的图名、移动预测和该端模组加载。若房主看到 `wilson_client`，检查当前进程的 `TheWorld.ismastersim`。若主模拟打印 `wait for idle`，等角色恢复 `idle` 状态标签再试。停用测试模组后重启测试会话并重连，使各端重新装载 Lua。[主模拟标记](../../../../raw/current/scripts/prefabs/world.lua#L426-L431) [客户端挂载条件](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L925) [图定义缓存](../../../../raw/current/scripts/entityscript.lua#L62-L73)

## 常见陷阱与限制

- 各端按各自图名和实际入口消费登记。玩家自定义预测状态需要分别核对进入两张图的条件和客户端如何匹配服务器状态，原版动作示例见 [[reference/api/actions/add-stategraph-action-handler#关键流程|主模拟执行与客户端预测链]]。本页探针的远端路径止于图级事件回调。
- 发送事件时用 `EventHandler` 构造器转换后的小写名，切换状态时则照抄状态定义的拼写。例如原版 `wilson` 图里，`GoToState("doshortaction")` 能查到目标，写成 `GoToState("Doshortaction")` 会打印 `TRIED TO GO TO INVALID STATE`。如果模组登记 `State{name = "Doshortaction"}`，图里会另添一个键。[事件名小写化](../../../../raw/current/scripts/stategraph.lua#L173-L181) [原版状态名](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8030-L8031) [状态键](../../../../raw/current/scripts/stategraph.lua#L308-L318) [查找失败](../../../../raw/current/scripts/stategraph.lua#L529-L535)
- 排查自定义状态内事件没有触发时，检查 `data.state` 和处理时的当前状态名。排查图级回调没有触发时，检查状态级回调是否已经返回真值。[状态门禁](../../../../raw/current/scripts/stategraph.lua#L264-L271) [分流](../../../../raw/current/scripts/stategraph.lua#L392-L403) [回调调用](../../../../raw/current/scripts/stategraph.lua#L463-L471)

## 验证记录

- Steam build 26797476 源码审阅覆盖三个登记入口和定义装配，状态进入、计时与退出，实体事件和状态图派发，以及两端探针的装载和触发路径。
- 未运行游戏。实际日志时序、其他模组同名覆盖时的组合结果和自定义玩家预测状态的两端同步待核验。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/actions/index|交互动作 API 索引]]。
