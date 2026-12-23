---
title: AddStategraphActionHandler 把动作接入状态图
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在 modmain.lua 按图名登记动作处理器，核对玩家主模拟的状态执行和远程客户端的动作预测。
aliases: [AddStategraphActionHandler, 把自定义动作接入玩家状态图, SGwilson, SGwilson_client, 自定义动作没有预测动画, 自定义动作出现但不执行]
tags: [modding, actions, state-machine, callback, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, main.lua, entityscript.lua, stategraph.lua, prefabs/wilson.lua, prefabs/player_common.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, components/playercontroller.lua, components/locomotor.lua, bufferedaction.lua, actions.lua, networking.lua, screens/consolescreen.lua, mainfunctions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddStategraphActionHandler 把动作接入状态图

## 快速判断

- 在 `modmain.lua` 顶层用 `AddStategraphActionHandler(图名, GLOBAL.ActionHandler(动作, 目标状态))` 规定动作进入哪一个状态。图名取 `StateGraph(...)` 的第一个参数。原版动作从 `GLOBAL.ACTIONS` 按 ID 取对象，例如 `GLOBAL.ACTIONS.ADDFUEL`。自定义动作可用 [[reference/api/actions/add-action|AddAction]] 定义并取返回的对象。需要为交互添加动作候选时，使用 [[reference/api/actions/add-component-action|AddComponentAction]] 等候选入口。[原版动作表](../../../../raw/current/scripts/actions.lua#L357-L380) [自定义动作登记](../../../../raw/current/scripts/modutil.lua#L442-L476) [处理器登记](../../../../raw/current/scripts/modutil.lua#L517-L524) [图名和处理器表](../../../../raw/current/scripts/stategraph.lua#L274-L294)
- 普通玩家主模拟在 `wilson` 上执行动作。远程客户端要为自己的普通玩家预测指定动作状态，还须在本地加载模组并给 `wilson_client` 登记。两个图各自消费本端的登记项。[主模拟挂图](../../../../raw/current/scripts/prefabs/player_common.lua#L2877-L2886) [本地预测挂图](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L908) [图定义取本地登记](../../../../raw/current/scripts/mods.lua#L840-L859)
- 登记先于图定义的构造，定义会被同一端的多个实体共享。同图同一个 `Action` 对象只保留一个处理器，重新挂同一图也会复用缓存的定义。[合并处理器](../../../../raw/current/scripts/stategraph.lua#L274-L294) [同名加载项缓存](../../../../raw/current/scripts/entityscript.lua#L62-L73) [挂载图实例](../../../../raw/current/scripts/entityscript.lua#L1174-L1188)

## 关键接口

`AddStategraphActionHandler(stategraph, handler)` 直接从模组环境调用，无返回值。`stategraph` 用内部图名，保留原拼写；`handler` 是 `GLOBAL.ActionHandler(action, state[, condition])` 构造的对象，`action` 用 `AddAction` 返回值或 `GLOBAL.ACTIONS.ID` 中的对象。登记时把处理器追加到当前模组对该图的列表。构造图时才检查处理器类型，并按 `handler.action` 作键。[模组环境和 GLOBAL](../../../../raw/current/scripts/mods.lua#L263-L319) [全局构造器加载](../../../../raw/current/scripts/main.lua#L213-L219) [登记与构造器](../../../../raw/current/scripts/modutil.lua#L517-L524) [处理器字段](../../../../raw/current/scripts/stategraph.lua#L159-L171) [图定义检查](../../../../raw/current/scripts/stategraph.lua#L281-L294)

- `state` 可传现有状态名，也可传 `function(inst, bufferedaction)`，按本次动作选状态并返回其名称。`inst` 是当前发起动作的实体。返回 `nil` 会停止该处理器路径。如果省略 `state`，通过条件检查后走直接执行或直接预览分支。可选的 `condition(inst)` 先于目标选择运行，只收到实体，为假值时拒绝该处理器。[构造器](../../../../raw/current/scripts/stategraph.lua#L159-L171) [客户端选择](../../../../raw/current/scripts/stategraph.lua#L405-L428) [主模拟选择](../../../../raw/current/scripts/stategraph.lua#L430-L461)
- 游戏运行阶段的 `modmain.lua` 是登记入口。游戏启动先加载模组，再进入常规 Prefab 注册。实际世界生成在 `isworldgen` 处跳过此接口，也跳过 `modmain.lua`。菜单前端的 `FrontendLoadMod` 另建临时环境，只尝试加载 `modservercreationmain.lua` 和 `modworldgenmain.lua`。若临时环境提供该接口，登记写入当时的环境。运行时挂图读取游戏加载器另建并保存的启用模组环境。[游戏启动顺序](../../../../raw/current/scripts/main.lua#L389-L410) [世界生成门禁](../../../../raw/current/scripts/modutil.lua#L430-L439) [前端环境与入口](../../../../raw/current/scripts/mods.lua#L374-L411) [游戏环境装配](../../../../raw/current/scripts/mods.lua#L476-L480) [游戏内启用和加载入口](../../../../raw/current/scripts/mods.lua#L524-L546) [按模组名取环境](../../../../raw/current/scripts/mods.lua#L228-L234) [取启用模组数据](../../../../raw/current/scripts/mods.lua#L840-L859)

| 作用端与条件 | 实体加载名 | API 登记键与图的默认状态 |
|---|---|---|
| 普通玩家在主模拟。威尔逊通过玩家公用工厂接入。 | `SGwilson` | `"wilson"`，默认 `"init"`。[威尔逊工厂](../../../../raw/current/scripts/prefabs/wilson.lua#L166-L170) [主模拟分支](../../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [挂图](../../../../raw/current/scripts/prefabs/player_common.lua#L2877-L2886) [图定义](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L29547) |
| 远程客户端的本地普通玩家启用移动预测时。鬼魂另选鬼魂图。 | `SGwilson_client` | `"wilson_client"`，默认 `"init"`。[本地玩家所有权与设置](../../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027) [预测门禁和挂图](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L910) [图定义](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L9305) |

## 关键流程

1. **装配共享定义。** 加载实体状态图时，按 `SetStateGraph` 的加载名查缓存，首次需要时 `require("stategraphs/"..name)`。`StateGraph` 构造把原版处理器装入表，再合入各模组登记的处理器，然后合入事件和状态，最后把图定义传给 `AddStategraphPostInit` 的回调。实体的 `inst.sg` 持有自己的当前状态、计时及内存，`inst.sg.sg` 指向共享定义，挂载时实例进入定义的默认状态。[加载缓存](../../../../raw/current/scripts/entityscript.lua#L62-L73) [构造顺序](../../../../raw/current/scripts/stategraph.lua#L274-L325) [实例字段与初态](../../../../raw/current/scripts/stategraph.lua#L332-L345) [挂载与进初态](../../../../raw/current/scripts/entityscript.lua#L1174-L1188)
2. **主模拟开始和执行。** 玩家控制器经 locomotor 把缓冲动作交给实体。`PushBufferedAction` 先做起始检查，`WALKTO` 和即时动作经专用分支，普通非即时动作由 `StartAction` 查图上的处理器。找不到处理器或处理器拒绝时，实体把缓冲动作标为失败并清除。已进入的状态按自己的入场或时间轴处理缓冲动作，例如普通玩家 `doshortaction` 的 `6 * FRAMES` 时间点调用 `PerformBufferedAction`。实际到 `BufferedAction:Do()` 还会再检查有效性，然后调用 `action.fn(bufferedaction)`。[控制器分支](../../../../raw/current/scripts/components/playercontroller.lua#L4684-L4707) [locomotor 提交](../../../../raw/current/scripts/components/locomotor.lua#L1066-L1082) [实体派发](../../../../raw/current/scripts/entityscript.lua#L1657-L1684) [按动作选状态](../../../../raw/current/scripts/stategraph.lua#L430-L461) [原版短动作](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8030-L8066) [执行缓冲动作](../../../../raw/current/scripts/entityscript.lua#L1687-L1713) [实际动作函数](../../../../raw/current/scripts/bufferedaction.lua#L22-L50)
3. **客户端预测和发送。** 玩家控制器在可预测的输入路径调用 locomotor 的 `PreviewAction`。到实体的 `PreviewBufferedAction` 后，普通路径由本地图选状态。缺处理器的非即时动作可走图上的 `previewaction`，`options.instant` 则在实体层直接预览。原版 `wilson_client` 的 `previewaction` 和 `doshortaction` 均在入场调用 `PerformPreviewBufferedAction`，经控制器触发该动作的 `preview_cb`。例如预测右键输入的回调发送动作代码和模组名，服务器重新选取候选，匹配后才交给 `DoAction`。[控制器选择](../../../../raw/current/scripts/components/playercontroller.lua#L4692-L4707) [locomotor 预览入口](../../../../raw/current/scripts/components/locomotor.lua#L961-L982) [实体预览与回调转发](../../../../raw/current/scripts/entityscript.lua#L1605-L1640) [预览缺省分支](../../../../raw/current/scripts/stategraph.lua#L405-L428) [原版缺省预览状态](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L2220-L2243) [短动作预测状态](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3167-L3200) [触发回调](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [右键请求](../../../../raw/current/scripts/components/playercontroller.lua#L5145-L5150) [服务端重选](../../../../raw/current/scripts/components/playercontroller.lua#L5158-L5182)

## 典型接入

### 同一个动作分别验证主模拟执行与客户端预测

在普通测试模组的 `modinfo.lua` 设置 `all_clients_require_mod = true`，房主启用模组，远端客户端使用同一目录名、版本和代码的模组加入。将下方完整代码放进 `modmain.lua`。探针用唯一动作 ID，借用原版两图的 `doshortaction`，与原版 `ADDFUEL` 的双图接法一致，无需新增状态或资源。[客户端要求字段](../../../../raw/current/scripts/mods.lua#L110-L124) [客户端匹配版本](../../../../raw/current/scripts/networking.lua#L411-L431) [临时启用](../../../../raw/current/scripts/networking.lua#L347-L355) [主模拟原版处理器](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1044-L1050) [客户端原版处理器](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L358-L365)

```lua
local probe = AddAction("DST_WIKI_API09_PROBE", "SG 接入探针", function(act)
    print("API09 execute", act.doer.sg.currentstate.name)
    return true
end)

local ActionHandler = GLOBAL.ActionHandler
AddStategraphActionHandler("wilson", ActionHandler(probe, "doshortaction"))
AddStategraphActionHandler("wilson_client", ActionHandler(probe, "doshortaction"))
```

选普通、存活且站定的玩家，等角色可操作后，在**房主本机**和**已启用移动预测的远端客户端本机**各用 Local 控制台执行下方整行。两次各用自己的角色。探针直接提交无目标的缓冲动作，客户端临时设置的 `preview_cb` 只打印状态名，因此这个动作的预览探针不会提交到服务器。鼠标候选和动作网络请求可通过自己的实际入口另测。[控制台本地执行](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L175) [命令代码的执行](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2202) [动作默认非即时](../../../../raw/current/scripts/actions.lua#L294-L309) [缓冲动作及无目标校验](../../../../raw/current/scripts/bufferedaction.lua#L2-L19) [起始校验](../../../../raw/current/scripts/bufferedaction.lua#L39-L50)

```lua
local p = ThePlayer; local a = ACTIONS.DST_WIKI_API09_PROBE; local master = TheWorld.ismastersim; if p and p.sg and a and p.sg.sg.name == (master and "wilson" or "wilson_client") then local b = BufferedAction(p, nil, a); if master then p:PushBufferedAction(b) else b.preview_cb = function() print("API09 preview", p.sg.currentstate.name) end; p:PreviewBufferedAction(b) end else print("API09 probe unavailable") end
```

- 房主预期在短动作时间轴打印 `API09 execute doshortaction`。客户端预期在进入预测状态时打印 `API09 preview doshortaction`，预测状态随后按原版等待、超时退出。两条日志分别观察 `action.fn` 和预览回调。[主模拟执行时点](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8030-L8067) [客户端入场和超时](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3167-L3200)
- 若客户端打印 `API09 preview previewaction`，先查客户端登记键和加载的模组代码。若打印 `API09 probe unavailable`，先查动作是否已定义、角色是否已加载目标图以及客户端预测是否开启。改动登记或停用测试模组后，重启相应测试会话并重连，让各端重新加载 Lua。[预览回退](../../../../raw/current/scripts/stategraph.lua#L405-L428) [关闭预测时清除图](../../../../raw/current/scripts/prefabs/player_common.lua#L921-L930) [定义缓存](../../../../raw/current/scripts/entityscript.lua#L62-L73)

## 常见陷阱与限制

- **用文件名登记，或等实体生成后再登记。** `"SGwilson"` 是加载名，图定义用 `"wilson"` 查表。登记只改模组列表；同一 Lua 会话里，已构造的图和继续使用缓存定义的新实体都不会收到这次补登。[图名与取表](../../../../raw/current/scripts/stategraph.lua#L274-L294) [登记函数](../../../../raw/current/scripts/modutil.lua#L517-L524) [加载缓存](../../../../raw/current/scripts/entityscript.lua#L62-L73)
- **在动作定义前读取动作对象。** 如果动作 ID 还未登记，`GLOBAL.ACTIONS[id]` 为 `nil`，`ActionHandler` 会保存这个值。图构造时以它作为处理器表的键，抛出 `table index is nil` 并中断这次挂图。先调用 `AddAction`，把返回的动作对象交给 `ActionHandler`。[定义并返回动作](../../../../raw/current/scripts/modutil.lua#L442-L476) [保存动作](../../../../raw/current/scripts/stategraph.lua#L159-L171) [构造时按对象建键](../../../../raw/current/scripts/stategraph.lua#L289-L294) [加载并挂图](../../../../raw/current/scripts/entityscript.lua#L1174-L1188)
- **多个处理器写同一个动作键。** 图构造先写原版，再写模组；后一笔赋值覆盖同一个 `Action` 对象的前一笔。同一模组的登记列表按 `ipairs` 遍历，各模组列表在图内由 `pairs` 遍历，接口没有指定跨模组覆盖优先级。若另一个模组用相同 ID 创建了新 `Action`，可能更新 `ACTIONS[id]`，图内处理器仍按实际对象查找。[写入顺序](../../../../raw/current/scripts/stategraph.lua#L281-L294) [取模组数据](../../../../raw/current/scripts/mods.lua#L840-L859) [动作 ID 写入](../../../../raw/current/scripts/modutil.lua#L442-L475) [运行时查键](../../../../raw/current/scripts/stategraph.lua#L405-L436)
- **目标状态未加入这一张图，或名字拼写不同。** 先在对应图复用已有状态或用 [[reference/api/actions/add-stategraph-definition-hooks#关键接口|AddStategraphState]] 提供状态定义。状态名保留原样，按完整字符串查找。若图里只有 `doshortaction`，填 `Doshortaction` 会查不到。`GoToState` 找不到状态时会打印 `TRIED TO GO TO INVALID STATE` 后返回，动作处理路径仍可能返回 `true`。自定义预测状态若采用原版这套匹配机制，还要设可匹配的 `server_states`，例如客户端 `doshortaction` 接受服务器同名状态。[附加状态入口](../../../../raw/current/scripts/modutil.lua#L526-L533) [状态名](../../../../raw/current/scripts/stategraph.lua#L213-L223) [合并状态](../../../../raw/current/scripts/stategraph.lua#L308-L325) [无效状态](../../../../raw/current/scripts/stategraph.lua#L525-L536) [预测匹配](../../../../raw/current/scripts/stategraph.lua#L232-L243) [匹配比较](../../../../raw/current/scripts/stategraph.lua#L764-L767) [同名状态实例](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3167-L3189)
- **自定义预测状态只播了动画。** 走原版预测右键路径时，`PreviewAction` 命中处理器并尝试切到目标状态后直接返回。要转发本次缓冲动作，可在自定义状态的 `onenter` 调用 `inst:PerformPreviewBufferedAction()`，原版 `doshortaction` 就在入场调用。省略这一步且未在别处转发时，即使本地播放了动画，`preview_cb` 也不会发送带动作代码的右键请求。控制器只有在 `classified` 存在且 `iscontrollerenabled` 为真时才调用该回调。[选态后返回](../../../../raw/current/scripts/stategraph.lua#L405-L428) [实体预览转发](../../../../raw/current/scripts/entityscript.lua#L1633-L1640) [原版入场](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3167-L3183) [控制器门禁](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [右键请求](../../../../raw/current/scripts/components/playercontroller.lua#L5141-L5150)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的模组环境、注册与图构造缓存、普通玩家两张图的挂载条件、缓冲动作和预测分支，以及探针使用的原版短动作状态与控制台入口。
- 游戏未运行。探针的预期日志来自源码推导，覆盖 `doshortaction` 的两条本地路径。鬼魂图、其他形态和预测同步的实际结果待另测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/actions/index|交互动作 API 索引]]。
