---
title: AddComponentAction 组件动作候选收集
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 按交互场景和宿主组件登记动作候选，核对回调参数、客户端可见性和主模拟执行条件。
aliases: [AddComponentAction, 给对象提供新的交互动作, 给对象添加交互动作候选, 自定义右键动作不出现, 客户端与主机动作候选不同]
tags: [modding, component, actions, callback, network-sync, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, networking.lua, componentactions.lua, entityscript.lua, components/playeractionpicker.lua, components/playercontroller.lua, actions.lua, networkclientrpc.lua, prefabs/axe.lua, consolecommands.lua, screens/consolescreen.lua, mainfunctions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddComponentAction 组件动作候选收集

## 快速判断

- 想让带指定组件的对象在交互中提供动作候选，在 `modmain.lua` 顶层调用 `AddComponentAction(actiontype, component, fn)`。`fn` 向本次列表加入原版 `GLOBAL.ACTIONS` 中的动作，或 [[reference/api/actions/add-action|AddAction]] 的返回对象。先确认交互时实际被收集的是场景目标、光标物品还是已装备物品。[模组入口](../../../../raw/current/scripts/modutil.lua#L478-L481) [原版动作编号](../../../../raw/current/scripts/actions.lua#L749-L760) [自定义动作登记](../../../../raw/current/scripts/modutil.lua#L455-L475) [选取器的右键分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L516-L553)
- 联机候选依赖两端的本地 Lua 登记。网络实体同步已登记的组件编号，客户端再按自己的表查找回调。需要主模拟和远程客户端都收集时，在双端运行同一套登记，保持登记顺序一致，用两端均可读取的数据做候选判断。[编号与查表](../../../../raw/current/scripts/componentactions.lua#L3179-L3213) [客户端接收编号](../../../../raw/current/scripts/entityscript.lua#L92-L99) [缺表提示与收集](../../../../raw/current/scripts/componentactions.lua#L3161-L3168)
- 候选进入选取器后，通常经过排序和过滤，再由输入路径选择。全动作阻断时的库存例外见下表。状态图接入见 [[reference/api/actions/add-stategraph-action-handler#关键接口|AddStategraphActionHandler]]。[选取与包装](../../../../raw/current/scripts/components/playeractionpicker.lua#L151-L180) [输入路径](../../../../raw/current/scripts/components/playeractionpicker.lua#L516-L553)

## 关键接口

`AddComponentAction(actiontype, component, fn)` 由模组环境直接提供，自动传入当前 `env.modname`，无返回值或注销句柄。回调键为模组名、动作类型、组件名。`component` 用实体成功挂载组件时传给 `inst:AddComponent(name)` 的精确原名，例如 `"inventoryitem"`。类型键用下表的大写拼法。未知类型即使写进模组表，`CollectActions` 查不到原版类型也会打印提示并提前返回。[环境注入](../../../../raw/current/scripts/mods.lua#L285-L291) [安装入口](../../../../raw/current/scripts/mods.lua#L317-L319) [登记](../../../../raw/current/scripts/modutil.lua#L478-L481) [同名键的查找与缺类型分支](../../../../raw/current/scripts/componentactions.lua#L3179-L3203) [收集入口](../../../../raw/current/scripts/componentactions.lua#L3245-L3272)

游戏运行时，加载器在模组环境中执行 `modmain.lua`。实际世界生成时，接口在 `isworldgen` 门禁处跳过，加载器也跳过 `modmain.lua`。前端单独建环境跑 `modservercreationmain.lua` 和 `modworldgenmain.lua`，这两个环境同样由 `self.worldgen` 决定能否取得这个接口。运行时登记放在 `modmain.lua`。[接口控制](../../../../raw/current/scripts/modutil.lua#L430-L439) [前端环境与入口](../../../../raw/current/scripts/mods.lua#L384-L406) [游戏加载与执行环境](../../../../raw/current/scripts/mods.lua#L539-L571)

| 类型 | `fn` 参数顺序 | 取候选时的 `inst` 与调用方 |
|---|---|---|
| `SCENE` | `(inst, doer, actions, right)` | 直接交互的场景实体。`GetSceneActions` 对该实体收集。[调用](../../../../raw/current/scripts/components/playeractionpicker.lua#L182-L195) |
| `USEITEM` | `(inst, doer, target, actions, right)` | 正在使用的物品，`target` 是物品作用的实体。用于光标物品作用于对象等路径。[调用](../../../../raw/current/scripts/components/playeractionpicker.lua#L215-L220) [光标物品分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L524-L535) |
| `POINT` | `(inst, doer, pos, actions, right, target)` | 用于指定地点的物品，`pos` 为 `Vector3`，`target` 可缺省。点位在排序后包装成缓冲动作的位置。[点收集](../../../../raw/current/scripts/components/playeractionpicker.lua#L280-L284) [参数分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L427-L443) [点位包装](../../../../raw/current/scripts/components/playeractionpicker.lua#L166-L175) |
| `EQUIPPED` | `(inst, doer, target, actions, right)` | 已装备的物品，`target` 是它作用的实体。鼠标右键路径在符合条件时先查手部装备。[调用](../../../../raw/current/scripts/components/playeractionpicker.lua#L322-L327) [手部装备分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L516-L553) |
| `INVENTORY` | `(inst, doer, actions, right)` | 取库存交互动作的物品。`GetInventoryActions` 先查全动作阻断。阻断时若无容器副本、带 `portablestorage`、服务器暂停或 `hand_inv` 未装备，直接返回空表。其余容器收集后跳过常规排序，只保留首个 `RUMMAGE` 并设 `options.instant = true`，未命中也返回空表。未阻断时强制丢弃分支会跳过组件收集。[阻断分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L333-L358)、[普通分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L360-L375) |
| `ISVALID` | `(inst, action, right)` | 被询问能否接受该 `Action` 的实体。`EntityScript:IsActionValid` 先检查 `action.rmb` 限制，再在适用校验器中遇到任一真值即返回真。原版工具的 `USEITEM` 和 `EQUIPPED` 收集器有这类查询。[校验实现](../../../../raw/current/scripts/componentactions.lua#L3274-L3301) [工具调用](../../../../raw/current/scripts/componentactions.lua#L1854-L1867) [装备工具调用](../../../../raw/current/scripts/componentactions.lua#L2516-L2530) |

前五种的 `doer` 是交互发起者，`actions` 是本次候选列表。在满足条件时用 `table.insert(actions, action)` 追加动作对象。框架直接调用回调并继续读同一个列表，会丢弃收集器的返回值。`right` 为真时表示右键语境，左键路径可以省略它，用 `not right` 判断即可。`ISVALID` 只对显式询问 `IsActionValid` 的调用生效。[原版追加示例](../../../../raw/current/scripts/componentactions.lua#L451-L476) [调用收集器](../../../../raw/current/scripts/componentactions.lua#L3245-L3272) [左键调用](../../../../raw/current/scripts/components/playeractionpicker.lua#L431-L469) [单独的校验入口](../../../../raw/current/scripts/componentactions.lua#L3274-L3301)

联机右键的自定义候选应使用 `AddAction` 的返回对象，由登记写入 `code` 和 `mod_name`。原版动作在原版动作表初始化时获得 `code`。仅用 `GLOBAL.Action(...)` 构造、尚未登记的对象可以进入本端候选列表，此时构造器未分配动作编号。若远端用这样的对象发送带坐标的右键请求，服务器会因缺少数字 `code` 拒绝请求，打印 `Invalid RightClick RPC`，开发分支还会触发断言。[模组动作编号](../../../../raw/current/scripts/modutil.lua#L455-L475) [原版动作编号](../../../../raw/current/scripts/actions.lua#L749-L760) [动作构造](../../../../raw/current/scripts/actions.lua#L294-L351) [候选包装](../../../../raw/current/scripts/components/playeractionpicker.lua#L157-L180) [右键发送](../../../../raw/current/scripts/components/playercontroller.lua#L5132-L5150) [请求参数检查](../../../../raw/current/scripts/networkclientrpc.lua#L113-L144) [日志与断言](../../../../raw/current/scripts/networkclientrpc.lua#L18-L28)

## 关键流程

1. **先登记再挂载。** 模组登记把回调写入映射，还为每次登记追加一个组件编号。实体成功 `AddComponent` 后，在组件 PostInit 之后调用 `RegisterComponentActions(name)`，记录原版和各模组命中的编号。`AddComponentAction` 本身不遍历已有对象。晚登记时，已经记录了该模组该组件编号的旧实例仍可查到同一组件键下更新的回调；未记录编号的实例不会被补登记。[登记与按实体记号](../../../../raw/current/scripts/componentactions.lua#L3179-L3213) [挂载顺序](../../../../raw/current/scripts/entityscript.lua#L648-L667) [按旧编号读当前回调](../../../../raw/current/scripts/componentactions.lua#L3257-L3272)
2. **收集端分别查表。** 网络实体 `AddNetwork` 为服务器模组分配编号数组，主模拟挂载组件时提交编号，非主模拟通过 dirty 事件读回编号。`CollectActions` 先查实体的原版编号，再逐模组查本端回调。字段同步只携带编号，因此在客户端判候选时，读取双方可用的标签、replica 或 netvar，避开只在主模拟挂载的组件字段。非网络实体仍能用所属端的实例编号收集。[服务器模组来源](../../../../raw/current/scripts/mods.lua#L197-L226) [网络字段与事件](../../../../raw/current/scripts/entityscript.lua#L174-L205) [编号提交与分端取表](../../../../raw/current/scripts/componentactions.lua#L3192-L3213) [收集实现](../../../../raw/current/scripts/componentactions.lua#L3245-L3272)
3. **选取鼠标动作。** 输入分支决定收集哪类候选。在常规排序路径上，选取器按 `priority` 降序，应用当前过滤器并装成 `BufferedAction`。两个候选进入同一列表并通过过滤时，要靠排序压过原版候选，`priority` 须严格更高。比较器只看这个值，同值先后不受保证。普通鼠标路径取左右键各自的首项，若两边动作对象相同且用物相同（用物为发起者自身时按无用物处理），会清掉右键首项。远端重选与执行见 [[reference/api/actions/add-action#关键流程|AddAction 的关键流程]]。[鼠标分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L488-L553) [排序、过滤与包装](../../../../raw/current/scripts/components/playeractionpicker.lua#L151-L180) [取首项与去重](../../../../raw/current/scripts/components/playeractionpicker.lua#L658-L679) [Lua 5.1 `table.sort`](https://www.lua.org/manual/5.1/manual.html#pdf-table.sort)

## 典型接入

### 在两端观察普通斧头的 SCENE 候选

在测试模组的 `modinfo.lua` 中设置 `all_clients_require_mod = true`，将以下完整代码放进 `modmain.lua`。原版普通斧头 `axe` 在两端创建网络实体，`inventoryitem` 由主模拟挂载，通用创建入口在工厂返回后给实体设置注册名。示例复用内置 `WALKTO` 作为观察值，只有控制台临时设置探针时才追加。无需新资源、动作定义或状态图。[[reference/api/modinfo/fields#运行端与用户配置|modinfo 字段]] [客户端要求字段](../../../../raw/current/scripts/mods.lua#L110-L121) [斧头构造与挂载](../../../../raw/current/scripts/prefabs/axe.lua#L63-L103) [普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291-L294) [实体命名](../../../../raw/current/scripts/mainfunctions.lua#L387-L397) [原版动作](../../../../raw/current/scripts/actions.lua#L382-L387)

```lua
local ACTIONS = GLOBAL.ACTIONS

AddComponentAction("SCENE", "inventoryitem", function(inst, doer, actions, right)
    if right and inst.prefab == "axe" and doer.dst_wiki_api08_probe then
        table.insert(actions, ACTIONS.WALKTO)
    end
end)
```

在服务器和非房主管理员客户端的模组目录各安装一份测试模组，保持目录名、版本和代码一致。服务器只启用这个测试模组。客户端通过所需版本检查后，临时启用服务器要求的模组。若找不到符合要求的本地版本，客户端会尝试排队临时下载。Steam 版无法把所需模组加入下载队列时会返回 `SERVER_MODS_NOT_ON_WORKSHOP`。[临时启用](../../../../raw/current/scripts/networking.lua#L347-L354) [查找版本与排队下载](../../../../raw/current/scripts/networking.lua#L411-L433) [无法排队时的结果](../../../../raw/current/scripts/networking.lua#L480-L484)

远端管理员成功加入普通测试世界后，用该测试玩家把一把普通斧头放在附近地上，等客户端看见它。在远端管理员客户端，游戏内打开控制台时默认是蓝色 **Remote**，单按 Ctrl 可切换为红色 **Local**。每次执行前确认当前模式，把下方整行用 **Local** 和 **Remote** 各执行一次。Local 在自己的客户端运行，查看本地控制台。Remote 发送到服务器执行，查看服务器日志。在房主本机执行可检查主模拟结果。命令取控制台玩家 5 个世界坐标单位内最近的 `axe`，采集右键语境的原始列表，随后还原临时字段。[打开控制台](../../../../raw/current/scripts/screens/consolescreen.lua#L26-L34) [模式与标识颜色](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L87) [Ctrl 切换](../../../../raw/current/scripts/screens/consolescreen.lua#L149-L151) [控制台分端执行](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L175) [执行 Lua 块](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2202) [玩家选择](../../../../raw/current/scripts/consolecommands.lua#L1-L4) [查找斧头](../../../../raw/current/scripts/consolecommands.lua#L858-L880)

```lua
local p = ConsoleCommandPlayer(); local a = p and c_find("axe", 5, p); if a then local list = {}; local old = p.dst_wiki_api08_probe; p.dst_wiki_api08_probe = true; local ok, err = pcall(a.CollectActions, a, "SCENE", p, list, true); p.dst_wiki_api08_probe = old; local has = false; for _, act in ipairs(list) do has = has or act == ACTIONS.WALKTO end; if ok then print("ismastersim", TheWorld.ismastersim, "WALKTO", has) else print(err) end else print("no player or axe within 5") end
```

预期 Local 打印 `ismastersim false WALKTO true`，Remote 打印 `ismastersim true WALKTO true`。停用模组后重启并用同样条件读列表，预期两端的 `WALKTO` 值为 `false`。本命令直接调用收集器，原版选取器空列表时补 `WALKTO` 的逻辑不在这条观察路径上。若主模拟有而客户端没有，先看客户端是否加载测试模组的 `modmain.lua`，再查两端登记序列和对象的网络同步。若出现 `no player or axe within 5`，检查执行端是否有玩家以及斧头是否在该玩家附近。[加载日志](../../../../raw/current/scripts/mods.lua#L539-L555) [原版斧头拾取候选](../../../../raw/current/scripts/componentactions.lua#L479-L489) [不同步提示](../../../../raw/current/scripts/componentactions.lua#L3161-L3168) [选取器的回退分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L182-L211)

## 常见陷阱与限制

- **按端或实例重复登记。** 同一模组、类型和组件名的后一次登记会覆盖回调，同时推进该组件名的编号。已记录旧编号的实体仍可按旧编号读到同名回调，之后移除组件时则按当前编号查找，可能留住旧记录。把登记集中在加载期；同一组件确需支持多个类型时，双端按相同顺序为各类型各登记一次。多个模组有各自的回调表，都会参与收集。[登记与移除](../../../../raw/current/scripts/componentactions.lua#L3179-L3243) [多模组收集](../../../../raw/current/scripts/componentactions.lua#L3257-L3272)
- **给网络实体本地挂组件。** 纯客户端模组缺少服务器为该模组分配的编号数组。如果在已创建 `actionreplica` 的实体上挂载命中该模组登记的组件，登记实例编号时会直接写对应的数组，数组缺失会报错。[服务器模组清单](../../../../raw/current/scripts/mods.lua#L197-L226) [分配编号数组](../../../../raw/current/scripts/entityscript.lua#L174-L191) [写入编号](../../../../raw/current/scripts/componentactions.lua#L3200-L3213)
- **把鼠标与动作按钮混用。** 即使 `SCENE` 能收集到某动作，动作按钮仍可走 `GetActionButtonAction` 的独立选择逻辑。需要检查动作按钮时，从 [[reference/components/playercontroller#关键接口|playercontroller 的动作按钮入口]] 查对应条件。[动作按钮覆写与门禁](../../../../raw/current/scripts/components/playercontroller.lua#L2105-L2128) [目标查询](../../../../raw/current/scripts/components/playercontroller.lua#L2233-L2294)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。全动作阻断时，库存候选至多保留一个即时 RUMMAGE，跳过常规排序。仅静态核对，未实机测试。
- 源码审阅覆盖 Steam build 26797476 的模组登记、实体编号、网络接收、六类回调、鼠标候选选择及联机右键的编号门限，核对了斧头探针的宿主、可用名称、两端的模组加载前提和控制台模式。
- 未覆盖状态图接入、手柄专项分支、其他模组交错登记或修改选取器时的实际表现。
- 游戏未运行。探针结果为源码推导，范围到原始候选列表。

返回 [[index/reference/api/actions/index|动作 API 索引]]。
