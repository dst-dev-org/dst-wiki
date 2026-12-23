---
title: AddGamePostInit 与 AddSimPostInit 初始化时机
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 区分启动检查与 DoInitGame 填充世界后的回调，按派发门禁、回调参数和世界对象的可用时机选择入口。
aliases: [AddGamePostInit, AddSimPostInit, GamePostInit, SimPostInit, 模组初始化时机, 开服初始化, 读档后访问世界]
tags: [modding, lifecycle, callback, post-init, server-client]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, main.lua, mainfunctions.lua, worldgen_main.lua, gamelogic.lua, networking.lua, screens/redux/serverlistingscreen.lua, prefabs/world.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddGamePostInit 与 AddSimPostInit 初始化时机

## 快速判断

- 与世界实例无关的初始化可用 `AddGamePostInit`。启动检查在 `MODS_ENABLED` 开启时派发，已加载的模组须通过最近失败标记检查，并处于普通启用或强制启用状态。需要在 `DoInitGame` 填充世界后接入，可用 `AddSimPostInit`，回调内读取 `GLOBAL.TheWorld`。[启动检查](../../../../raw/current/scripts/mainfunctions.lua#L1353-L1361)、[模组门禁](../../../../raw/current/scripts/mods.lua#L719-L752)、[最近失败标记](../../../../raw/current/scripts/modindex.lua#L1039-L1049)、[世界初始化](../../../../raw/current/scripts/gamelogic.lua#L929-L959)
- 两个入口都向当前模组环境的列表追加回调。同一函数登记两次，就有两个待派发的条目。登记函数本身不会立即调用回调，列表遍历结束后登记也不会为本轮补调。[登记](../../../../raw/current/scripts/modutil.lua#L334-L344)、[Game 遍历](../../../../raw/current/scripts/mods.lua#L719-L752)、[Sim 遍历](../../../../raw/current/scripts/mods.lua#L807-L815)
- 把运行时回调登记在 `modmain.lua` 或它通过 [[reference/api/loading/modimport|modimport]] 导入的文件里。客户端下载地图后，待执行的加载可能因断线取消。读图成功才进入 `DoInitGame`。`AddSimPostInit` 派发取决于当前进程走到该阶段、错误界面为空且该模组在管理器的启用列表中。涉及服务器玩法时，在回调内核对世界与 `world.ismastersim`。[入口顺序](../../../../raw/current/scripts/mods.lua#L539-L545)、[地图加载入口](../../../../raw/current/scripts/mainfunctions.lua#L1501-L1525)、[世界载入](../../../../raw/current/scripts/gamelogic.lua#L1035-L1044)、[门禁](../../../../raw/current/scripts/gamelogic.lua#L951-L959)、[启用列表](../../../../raw/current/scripts/mods.lua#L807-L815)、[世界端标志](../../../../raw/current/scripts/prefabs/world.lua#L426-L431)

## 关键接口

| 模组环境接口 | 注册、派发与参数 |
|---|---|
| `AddGamePostInit(fn)` | 追加到 `env.postinitfns.GamePostInit`，注册函数没有返回值。启动检查进入 `SetPostEnv` 后，符合条件的模组先获得四个环境字段，再由包装器以空实参列表派发 `fn`。回调返回值不参与该阶段的后续处理。[注册](../../../../raw/current/scripts/modutil.lua#L334-L338)、[派发](../../../../raw/current/scripts/mods.lua#L719-L749) |
| `AddSimPostInit(fn)` | 追加到 `env.postinitfns.SimPostInit`，注册函数没有返回值。世界初始化调用 `ModManager:SimPostInit(nil)`，管理器把值为 `nil` 的 `wilson` 交给包装器，回调的第一个形参读到 `nil`。世界通过 `GLOBAL.TheWorld` 取得，回调返回值不参与派发。[注册](../../../../raw/current/scripts/modutil.lua#L340-L344)、[调用点](../../../../raw/current/scripts/gamelogic.lua#L951-L959)、[包装与派发](../../../../raw/current/scripts/mods.lua#L153-L165)、[遍历](../../../../raw/current/scripts/mods.lua#L807-L815) |

两个入口均由 `CreateEnvironment` 调用的注入器装入模组环境，位置在 `isworldgen` 提前返回之前。常规加载中的 `modworldgenmain.lua` 和 `modmain.lua` 共用环境，登记在任一入口都会进同一轮的相应列表。实际生成世界的 `LoadMods(true)` 及前端部分加载创建各自的环境，其中的登记留在本次环境里。可按 [[reference/api/loading/modimport#关键流程|三条加载路径]] 判断登记落在哪张表。[注入调用](../../../../raw/current/scripts/mods.lua#L298-L319)、[世界生成入口](../../../../raw/current/scripts/worldgen_main.lua#L144-L148)、[注入与挡板](../../../../raw/current/scripts/modutil.lua#L334-L344)、[提前返回](../../../../raw/current/scripts/modutil.lua#L430-L438)、[前端环境](../../../../raw/current/scripts/mods.lua#L384-L406)、[常规环境](../../../../raw/current/scripts/mods.lua#L476-L480)、[入口顺序](../../../../raw/current/scripts/mods.lua#L539-L545)

## 关键流程

### GamePostInit 的启动检查与启用门禁

1. `Start()` 创建 `TheFrontEnd`、载入 `gamelogic` 后进入 `CheckControllers()`。常规分支直接进入 `Check_Mods()`，手柄提示分支可推迟到用户选择后，交由调度器继续。该检查没有主模拟门禁，执行到 `Check_Mods()` 时由 `MODS_ENABLED` 决定是否调用 `SetPostEnv`。[Start](../../../../raw/current/scripts/mainfunctions.lua#L1440-L1465)、[启动与手柄门禁](../../../../raw/current/scripts/mainfunctions.lua#L1353-L1370)、[延迟分支](../../../../raw/current/scripts/mainfunctions.lua#L1383-L1437)
2. `SetPostEnv` 遍历已加载的 `self.mods`，先检查索引的 `IsModNewlyBad`（最近一次记录的 `modinfo.failed`），命中就跳过该模组的派发。其余依次判强制启用、普通启用，两个通过分支都写入 `TheFrontEnd`、`TheSim`、`Point`、`TheGlobalInstance`，再按登记次序调用该模组的回调。仅临时启用也可能进入加载清单，但派发还要通过上述强制或普通启用判断。[加载清单](../../../../raw/current/scripts/modindex.lua#L273-L301)、[启用条件](../../../../raw/current/scripts/modindex.lua#L881-L907)、[最近失败标记](../../../../raw/current/scripts/modindex.lua#L1039-L1049)、[逐个模组派发](../../../../raw/current/scripts/mods.lua#L719-L752)
3. `Check_Mods()` 调用 `SetPostEnv(ThePlayer)`，而 `SetPostEnv` 没有声明该参数，实际派发的包装器调用是 `()`。接入应按这四个注入字段和能力需求编写，世界与玩家逻辑使用各自的生命周期入口。[调用方](../../../../raw/current/scripts/mainfunctions.lua#L1353-L1360)、[形参](../../../../raw/current/scripts/mods.lua#L708)、[字段与回调](../../../../raw/current/scripts/mods.lua#L726-L749)

### SimPostInit 在世界填充后、世界 PostInit 前派发

1. 本地新建世界、读存档和加载地图文件的流程汇入 `DoInitGame`。专服启动成功后安排 `LOAD_SLOT`，同样经该世界初始化路径。[新建与读档](../../../../raw/current/scripts/gamelogic.lua#L1035-L1069)、[专服启动](../../../../raw/current/scripts/networking.lua#L849-L865)、[存档槽分流](../../../../raw/current/scripts/gamelogic.lua#L1103-L1114)、[加载动作](../../../../raw/current/scripts/gamelogic.lua#L1168-L1187)
2. `DoInitGame` 先初始化装备槽与地块，再调用 `PopulateWorld`。后者实例化世界并核对它就是 `TheWorld`。返回后，若 `global_error_widget == nil`，流程在会话统计更新后进入模组派发。若此时已有错误界面，本次略过这处模组派发及其后的世界 `PostInit`。[世界实例](../../../../raw/current/scripts/gamelogic.lua#L391-L398)、[顺序与门禁](../../../../raw/current/scripts/gamelogic.lua#L929-L959)
3. `SimPostInit` 按管理器的 `enabledmods` 列表取模组和各自的回调，没有再跑 Game 的三段判断或四字段注入。派发返回后，下一步才是 `TheWorld:PostInit()`，它会执行世界组件的 `OnPostInit`。延后依赖组件 `OnPostInit` 结果的逻辑，并在需要玩家时改用 [[reference/api/hooks/add-prefab-player-post-init|玩家构造 Hook]] 等合适入口。[启用列表](../../../../raw/current/scripts/mods.lua#L524-L528)、[Sim 派发器](../../../../raw/current/scripts/mods.lua#L807-L815)、[后续调用](../../../../raw/current/scripts/gamelogic.lua#L951-L959)、[世界 PostInit](../../../../raw/current/scripts/prefabs/world.lua#L335-L346)

### 客户端连接与地图加载

- 从服务器列表发起普通加入时，界面调用 `JoinServer`，确认加入请求由 `TheNet:JoinServerResponse` 交给引擎。迁移路径的 `MigrateToServer` 显式安排 `JOIN_SERVER`，该重置分支调用 `TheNet:StartClient`，启动失败时处理断线。[列表入口](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L487-L488)、[普通加入](../../../../raw/current/scripts/networking.lua#L499-L506)、[迁移入口](../../../../raw/current/scripts/networking.lua#L646-L656)、[迁移连接](../../../../raw/current/scripts/gamelogic.lua#L1197-L1201)
- `LoadMapFile(map_name)` 收到下载的地图。`InGamePlay()` 为真时（包括大厅），同步禁用 DLC 并调用 `StartNextInstance` 安排 `LOAD_FILE`。其他情况先把加载函数放进 `pending_map_load`，由 `DoLoadingPortal` 启动白色淡出。回调取走并清空这个共享槽位，有待执行函数才开始加载。[淡出](../../../../raw/current/scripts/mainfunctions.lua#L1490-L1499) [地图入口](../../../../raw/current/scripts/mainfunctions.lua#L1501-L1525)
- `OnNetworkDisconnect` 在处理强制重置前就清空待加载函数。因此不能用下载完成或淡出结束作为 `AddSimPostInit` 已派发的信号。实际重置后，`LOAD_FILE` 分支进入 `DoLoadWorldFile`，读取成功才调用 `DoInitGame`，此后还要通过上面的派发门禁。[取消入口](../../../../raw/current/scripts/mainfunctions.lua#L1851-L1859) [重置参数](../../../../raw/current/scripts/mainfunctions.lua#L1547-L1553) [引擎重置](../../../../raw/current/scripts/mainfunctions.lua#L1580-L1582) [加载分支](../../../../raw/current/scripts/gamelogic.lua#L1184-L1187) [读地图与初始化](../../../../raw/current/scripts/gamelogic.lua#L1035-L1044) [派发](../../../../raw/current/scripts/gamelogic.lua#L951-L959)

## 典型接入

### 用托管测试世界比对两条日志

新建本地测试模组，沿用 [[cookbook/mod-starter#最小-demo|模组起步的 modinfo.lua]]。将下面完整代码保存到模组根目录的 `modmain.lua`。它使用原始模组环境，直接读取注入的 `TheFrontEnd`，通过 `GLOBAL` 访问世界，无需资源或 Prefab。创建或读取一个启用该模组的本地托管测试世界，在加载它且承载主模拟的进程中查看日志。[基础环境](../../../../raw/current/scripts/mods.lua#L263-L298)、[世界模组启用](../../../../raw/current/scripts/modindex.lua#L425-L445)、[Game 注入](../../../../raw/current/scripts/mods.lua#L726-L747)、[世界端标志](../../../../raw/current/scripts/prefabs/world.lua#L426-L431)

```lua
AddGamePostInit(function()
    print("[phase probe] Game frontend=" .. tostring(TheFrontEnd ~= nil))
end)

AddSimPostInit(function(player)
    local world = GLOBAL.TheWorld
    local has_world = world ~= nil
    local is_master = has_world and world.ismastersim == true
    print("[phase probe] Sim arg=" .. tostring(player) ..
        " world=" .. tostring(has_world) .. " master=" .. tostring(is_master))
end)

print("[phase probe] registered")
```

- 预期在正常启动检查与世界初始化完成对应步骤时，日志有 `[phase probe] registered`、`[phase probe] Game frontend=true` 和 `[phase probe] Sim arg=nil world=true master=true`。如果出现手柄提示，先完成提示以继续启动检查。若只有注册日志，按缺少的阶段分别检查模组的普通或强制启用与失败标记，以及当前日志所属进程是否实际加载世界、是否已有脚本错误界面。[手柄流程](../../../../raw/current/scripts/mainfunctions.lua#L1383-L1437)、[Game 派发门禁](../../../../raw/current/scripts/mods.lua#L719-L752)、[Sim 派发门禁](../../../../raw/current/scripts/gamelogic.lua#L933-L959)
- 若注册日志也没有，首查同进程的 `Loading modmain.lua`、`Error loading mod!` 和 `Mod had no modmain.lua. Skipping.`，确认模组启用和文件路径。撤掉测试时禁用测试模组并重新加载测试世界。[加载与失败](../../../../raw/current/scripts/mods.lua#L550-L579)

## 常见陷阱与限制

- **入口可见但回调未派发。** 前端或实际生成世界时可以登记两个 Hook，因而 API 存在、甚至入口执行过，都只能说明那个环境能登记。查看实际运行时环境的入口日志，再按两个派发门禁定位。[注入](../../../../raw/current/scripts/modutil.lua#L334-L344)、[前端加载](../../../../raw/current/scripts/mods.lua#L384-L406)、[世界生成加载](../../../../raw/current/scripts/worldgen_main.lua#L144-L148)、[运行时加载](../../../../raw/current/scripts/main.lua#L389-L399)
- **派发期间追加回调。** 派发器用 `ipairs` 逐项读取登记列表。即使当前正在执行的是原列表最后一项，只要回调将新函数追加到这张列表，遍历正常继续时就会在本轮读到并调用它。[追加](../../../../raw/current/scripts/modutil.lua#L334-L344)、[强制启用时遍历](../../../../raw/current/scripts/mods.lua#L733-L735)、[普通启用时遍历](../../../../raw/current/scripts/mods.lua#L745-L747)、[Sim 遍历](../../../../raw/current/scripts/mods.lua#L810-L812)
- **注册成功而回调抛错。** 派发包装器保护调用回调并在失败时打印 `error calling gamepostinit in mod …` 或 `error calling simpostinit in mod …`，再进入坏模组处理。看到这条日志时从回调堆栈找出错行，修正后重新启用并加载验证。[错误包装](../../../../raw/current/scripts/mods.lua#L153-L165)、[禁用及错误处理](../../../../raw/current/scripts/mods.lua#L584-L616)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。客户端下图分同步与白色淡出两路，断线能取消待执行函数。旧示例在托管世界的登记及两个初始化门禁仍适用。仅静态核对，未实机测试。
- 2026-12-03 按 Steam buildid 26797476 核对了注册与环境归属、启动检查与启用门禁、派发期间追加回调的时机、`DoInitGame` 派发及实参、客户端 Lua 连接入口和下载地图后的加载路径。
- 引擎何时在连接后调用 `LoadMapFile`、哪些加入场景会经过它，以及可变参数包装对末尾 `nil` 的保留行为仍待验证。
- 未运行 DST。示例的名称绑定与日志预期按本地托管世界的主模拟路径核验。

返回 [[index/reference/api/loading/index|模组加载 API]]。
