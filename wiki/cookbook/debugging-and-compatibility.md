---
title: 模组调试、性能排查与多模组兼容
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 在测试世界按分片追踪木头生成回调，分开采集堆栈与批量计时，用对照组定位配方、状态图、RPC、Hook 和装备槽冲突。
aliases: [控制台热测, dumptable, 无头专服, 洞穴日志, 多模组冲突, 性能排查, debugging-and-compatibility]
tags: [cookbook, modding, post-init, server-client, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - util/pool.lua
  - prefabs/fx.lua
  - main.lua
  - mods.lua
  - modutil.lua
  - modindex.lua
  - networking.lua
  - gamelogic.lua
  - frontend.lua
  - screens/consolescreen.lua
  - mainfunctions.lua
  - consolecommands.lua
  - debugprint.lua
  - debugtools.lua
  - prefabs/world.lua
  - shardnetworking.lua
  - prefabs/log.lua
  - languages/chinese_s.po
  - entityscript.lua
  - components/worldcharacterselectlobby.lua
  - recipe.lua
  - stategraph.lua
  - networkclientrpc.lua
  - components/inspectable.lua
  - constants.lua
  - equipslotutil.lua
  - components/equippable_replica.lua
  - components/equippable.lua
  - components/inventory.lua
reliability: verified
validation: source-reviewed
status: active
---

# 模组调试、性能排查与多模组兼容

## 适用条件

单独启用时正常，联机或加装其他模组后生成物品卡顿、回调疑似执行两次，或只有洞穴报错。先用同一条命令确认执行端，再比较每批生成次数、回调次数、移除前后存量和耗时。要查加载就崩溃的情况，先看下文的日志定位，世界尚未创建时不能运行本例。

仅在有管理权限、可丢弃的测试世界使用。本例会真的生成并移除原版木头，其他生成和移除回调也可能产生副作用。请把诊断代码放进独立的测试模组，方便在停用待查模组后保留相同的测量条件。[木头译名](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557) · [原版工厂与注册](../../raw/current/scripts/prefabs/log.lua#L6-L60) · [生成派发](../../raw/current/scripts/mainfunctions.lua#L387-L417) · [移除派发](../../raw/current/scripts/entityscript.lua#L1747-L1759)

## 最小 demo

### 装入测试模组

沿用 [[cookbook/mod-starter#文件与替换点|起步骨架]] 的其余元信息，在 `modinfo.lua` 采用以下配置，地面和洞穴均启用，远端也用相同版本。[互斥检查](../../raw/current/scripts/modindex.lua#L684-L686) · [远端版本检查](../../raw/current/scripts/networking.lua#L411-L430)

```lua
client_only_mod = false
all_clients_require_mod = true
```

以下是完整的测试用 `modmain.lua`。统一替换 `my_mod_` 前缀，包括控制台里的事件名。无需新资源。运行时的登记函数来自模组环境，游戏全局经 `GLOBAL.` 读取。先登记生成回调，等世界填充后才接收诊断命令。[环境](../../raw/current/scripts/mods.lua#L288-L317) · [加载入口](../../raw/current/scripts/mods.lua#L539-L545) · [模拟初始化登记](../../raw/current/scripts/modutil.lua#L340-L344) [按名登记](../../raw/current/scripts/modutil.lua#L592-L599) · [回调缓存](../../raw/current/scripts/mainfunctions.lua#L139-L142) · [世界填充与派发](../../raw/current/scripts/gamelogic.lua#L929-L959) [调用参数](../../raw/current/scripts/mods.lua#L807-L813)

```lua
if env.my_mod_probe_loaded then
    return
end
env.my_mod_probe_loaded = true

local EVENT = "my_mod_probe"
local TAG = "[my_mod_probe]"
local current

AddPrefabPostInit("log", function(inst)
    local s = current
    if s == nil then
        return
    end
    s.hits = s.hits + 1
    if s.trace and s.hits == 1 then
        s.first = inst.GUID
        s.stack = GLOBAL.debugstack()
    end
end)

local function Measure(s)
    s.before = GLOBAL.c_countprefabs("log", true)
    local start = GLOBAL.GetTimeRealSeconds()
    for i = 1, s.requested do
        local item = GLOBAL.SpawnPrefab("log")
        if item == nil or not item:IsValid() then
            s.failed_at = i
            break
        end
        item:Remove()
        s.removed = s.removed + 1
    end
    s.seconds = GLOBAL.GetTimeRealSeconds() - start
    s.after = GLOBAL.c_countprefabs("log", true)
end

local function OnProbe(world, mode)
    if not world.ismastersim or current ~= nil then
        return
    end
    if mode == "off" then
        world:RemoveEventCallback(EVENT, OnProbe)
        GLOBAL.print(TAG, "off", GLOBAL.TheShard:GetShardId())
        return
    end
    if mode ~= "trace" and mode ~= "time" then
        return
    end
    local s = {
        trace = mode == "trace",
        requested = mode == "trace" and 1 or 10,
        hits = 0,
        removed = 0,
        shard = GLOBAL.TheShard:GetShardId(),
        tick = GLOBAL.GetTick(),
    }
    current = s
    local ok, err = GLOBAL.xpcall(function()
        Measure(s)
    end, GLOBAL.debug.traceback)
    current = nil
    GLOBAL.print(TAG, mode, s.shard, s.tick)
    if not ok then
        GLOBAL.print(TAG, "aborted", err)
        return
    end
    if s.stack then
        GLOBAL.print(TAG, s.stack)
        s.stack = nil
    end
    GLOBAL.dumptable(s, 0, 0)
end

AddSimPostInit(function()
    local w = GLOBAL.TheWorld
    if w == nil then
        return
    end
    GLOBAL.print(TAG, "init", w.ismastersim, w.ismastershard,
        GLOBAL.TheNet:IsDedicated())
    if w.ismastersim then
        w:RemoveEventCallback(EVENT, OnProbe)
        w:ListenForEvent(EVENT, OnProbe)
        GLOBAL.print(TAG, "ready", GLOBAL.TheShard:GetShardId())
    end
end)
```

`init` 依次打印本端是否主模拟、是否主分片、是否专服。主模拟再打印 `ready` 和分片 ID。原版通过 `ismastersim and not TheShard:IsSecondary()` 得出 `ismastershard`。若用后者拦住诊断，次分片上的主模拟就收不到本例的命令。[世界字段](../../raw/current/scripts/prefabs/world.lua#L426-L431) · [专服分支](../../raw/current/scripts/prefabs/world.lua#L555-L568) · [分片 ID](../../raw/current/scripts/shardnetworking.lua#L12-L18)

### 控制台热测

这里的热测指在同一局反复触发已装入的回调。修改登记代码后完整重启测试端，避免只重跑入口却沿用旧回调。进入世界后按以下顺序逐行提交，命令直接在游戏控制台执行，不放进模组文件。

| 步骤 | 命令 | 核对结果 |
|---|---|---|
| 确认执行端 | `print("[my_mod_probe]", TheWorld.ismastersim, TheWorld.ismastershard, TheNet:IsDedicated())` | 先看第一项。为假时，换到目标分片的主模拟再继续 |
| 取一次堆栈 | `TheWorld:PushEvent("my_mod_probe", "trace")` | 找同一分片的 `trace`、首次回调的堆栈和字段表 |
| 做批量对照 | `TheWorld:PushEvent("my_mod_probe", "time")` | 不采集首个堆栈，每批最多生成并移除 10 个 |
| 停止本局监听 | `TheWorld:PushEvent("my_mod_probe", "off")` | 应出现 `off`。再发 `trace`，本监听不再打印结果 |

控制台与显示日志有不同的开关。控制台的远程选项已开启、`GetIsClient()` 为真且符合服务器管理员或 `IsConsole()` 条件时，界面才调用 `SendRemoteExecute`，否则走本地 `ExecuteConsoleCommand`。发送后到目标进程的日志确认，不能凭按钮判断授权和执行结果。本地入口用 `pcall` 执行，成功时不会自动打印返回值。若传了 GUID，还会临时切换 `ThePlayer`，所以本例不靠玩家对象判端。[开关](../../raw/current/scripts/frontend.lua#L458-L475) · [远程状态](../../raw/current/scripts/screens/consolescreen.lua#L60-L86) [提交](../../raw/current/scripts/screens/consolescreen.lua#L160-L175) · [本地执行](../../raw/current/scripts/mainfunctions.lua#L2185-L2202)

世界既是事件源也是监听者，回调收到 `(world, mode)`。`PushEvent` 在当前实体上派发，示例没有增加从客户端到主模拟的 RPC。重复监听前只撤掉同一函数。移除世界实体时也会清理监听。`off` 留下按名注册的空闲生成回调，要彻底撤销就停用测试模组并重启各端。[监听](../../raw/current/scripts/entityscript.lua#L1214-L1229) · [派发](../../raw/current/scripts/entityscript.lua#L1312-L1345) · [定向撤销](../../raw/current/scripts/entityscript.lua#L1249-L1256) · [移除清理](../../raw/current/scripts/entityscript.lua#L1749-L1754)

### 读懂一次结果

- **先验样本。** 在没有额外生成的原版木头对照组，预期 `hits == removed == requested` 且 `before == after`。`hits` 统计测量期间本回调收到的次数，含嵌套生成。`removed` 统计调用移除并正常返回的次数。`failed_at` 标明没有取得有效返回实体的轮次。看到它、`aborted` 或其他报错就弃掉该批，查首错并恢复测试副本。其他回调异常可能已被独立捕获，本例不能回滚它们的副作用。[生成返回](../../raw/current/scripts/mainfunctions.lua#L429-L437) · [有效性和移除](../../raw/current/scripts/entityscript.lua#L1800-L1809) · [回调包装](../../raw/current/scripts/mods.lua#L818-L837) [异常处理](../../raw/current/scripts/mods.lua#L153-L165)
- **区分流量和存量。** `c_countprefabs("log", true)` 遍历本端 `Ents`，先跳过 `dbg_IsInPool` 识别的对象，再按 `prefab` 精确比较，第二参抑制打印并保留返回值。移除路径会清掉对应项。前后相等仍可能有大量生成与销毁，也不能说明 Lua 引用已释放。不要每帧扫描。[计数](../../raw/current/scripts/consolecommands.lua#L905-L916) · [从实体表移除](../../raw/current/scripts/mainfunctions.lua#L527-L545)
- **更换样本前先查生成入口。** `log` 走常规构造。通用 FX 取到旧代理时不重新跑 `AddPrefabPostInit`，代理还可能换名，不能照搬木头示例的等式或手动移除步骤。池检查只在加载模块时为 `dev` 分支且已有 `TheSim` 才有效，其他环境的计数仍可能包含回池对象。[选取代理](../../raw/current/scripts/prefabs/fx.lua#L239-L262) [调试开关](../../raw/current/scripts/util/pool.lua#L1-L3) [检查范围](../../raw/current/scripts/util/pool.lua#L68-L78)
- **读栈与字段。** `first` 是首个回调实体的 GUID，用来关联这一批的日志。`debugstack()` 返回调用位置字符串，深栈可省略中段。`dumptable(s, 0, 0)` 直接打印，第二参是缩进，第三参为零时仍列顶层键值，不继续展开子表。只传自己筛出的扁平小表，避免输出整个世界。[实体标识](../../raw/current/scripts/entityscript.lua#L215-L220) · [堆栈](../../raw/current/scripts/debugtools.lua#L40-L69) · [表参数和递归](../../raw/current/scripts/debugtools.lua#L113-L159)
- **再比耗时。** `tick` 记录批次开始前的模拟刻。`seconds` 是实时时钟差，包含生成、同步回调和移除，不含两次存量扫描及本例最后的打印。只比较 `time` 组。每组先预热一次，再各跑至少五批，记录中位数、最大值和回调次数。若读数为零，先考虑计时分辨率。这个数不能换算为每帧耗时，也不能拆出某个 Hook 的独占成本。[时钟](../../raw/current/scripts/mainfunctions.lua#L599-L613) · [原版差值用法](../../raw/current/scripts/components/worldcharacterselectlobby.lua#L137-L139)

## 按需求扩展

### 从第一处异常倒查

按进程保存日志，搜索本例前缀、分片 ID 和模拟刻，向前找第一处异常。若连 `init` 都没有，先查加载错误。若有 `ready` 但没有 `trace`，核对执行端、事件名和是否已停用。遇到 `error calling` 时保留回调类型、文件与行号，沿堆栈找到最靠近异常的自有代码，再对照调用者传入的对象。一次无异常的 `trace` 只能显示当时的构造链，无法补出稍后任务的栈。[回调报错](../../raw/current/scripts/mods.lua#L153-L165) · [[reference/mechanisms/core/debug-tools#查模组加载错误为何带局部变量|加载错误与详细堆栈]]

`print` 把参数转成文本交给日志接收器，主程序注册了 `TheSim:LuaPrint`。当平台判定 `IsNotConsole()` 为真时，控制台缓存接收日志，只保留最近 20 条记录。浮层已滚走时回到相应进程的完整输出查找。无头专服用服务器进程日志对照远端客户端日志，避免在服务端读取 HUD 或要求本地玩家存在。[平台判断](../../raw/current/scripts/main.lua#L9-L15) · [接收器](../../raw/current/scripts/main.lua#L178-L181) · [输出与缓存](../../raw/current/scripts/debugprint.lua#L45-L102) · [调试函数](../../raw/current/scripts/main.lua#L213-L215) [控制台函数加载](../../raw/current/scripts/main.lua#L535-L543) · [专服主屏条件](../../raw/current/scripts/gamelogic.lua#L39-L44) · [[reference/mechanisms/core/debug-tools#输出去了哪里|日志流向]]

### 缩小冲突范围

固定游戏版本、测试存档副本、玩家动作和配置。始终保留诊断模组，依次跑空白对照、只开甲、只开乙、甲乙同开。若同开才复现，再固定甲，把其余候选分半启用，保留各自必需依赖。两半均不复现时补测跨组组合。每次重启记录实际加载顺序，最后只关掉一个可疑接入点再复测。木头样本用于检查生成路径，配方、穿脱和动作要另做对应操作。

| 现象 | 比较什么，如何隔离 |
|---|---|
| 配方材料变了 | `AddRecipe2` 把名称传给构造器，`AllRecipes[name]` 存配方，产物可以另设。先对照两端最终的注册名、产物和材料，再给新增配方独立前缀。只换显示名避不开同键写入。[登记](../../raw/current/scripts/modutil.lua#L732-L755) [构造](../../raw/current/scripts/recipe.lua#L229-L237) [产物](../../raw/current/scripts/recipe.lua#L98) [写表](../../raw/current/scripts/recipe.lua#L178-L181) · [[cookbook/recipes-and-tech#配方筛选器与排序|配方与分类]] |
| 有动作提示却进错状态 | 在同一状态图内，动作处理器按动作对象写入，状态按名称写入，随后还有图的 PostInit。分开比较预测端和主模拟的动作键、目标状态与实际执行帧。只换状态名仍可能争用同一动作。[登记](../../raw/current/scripts/modutil.lua#L518-L533) [合并](../../raw/current/scripts/stategraph.lua#L282-L325) [预览](../../raw/current/scripts/stategraph.lua#L405-L415) [按名入态](../../raw/current/scripts/stategraph.lua#L529-L535) · [[cookbook/custom-actions-and-sg#从提示追到结算|双端动作链]] |
| RPC 到错处理器 | 内置请求按当版 `RPC` 名称取码。新增 `DriftFacing` 和 `PredictStopIceSkating` 后，排序插入点以后的原编号会变。给模组的服务端请求使用独立命名空间，名称不要仅靠大小写区分。`AddModRPCHandler` 追加函数，再把名称指向新编号。核对两端同一命名空间内的注册次序和编号，避免按本地偏好跳过登记。接收端按命名空间和编号取函数，另有入队条件。[漂移](../../raw/current/scripts/networkclientrpc.lua#L491-L496) [停滑与编号](../../raw/current/scripts/networkclientrpc.lua#L1408-L1435) [入口](../../raw/current/scripts/modutil.lua#L857-L860) [小写键与编号](../../raw/current/scripts/networkclientrpc.lua#L1839-L1884) [发送](../../raw/current/scripts/networkclientrpc.lua#L1916-L1919) [接收](../../raw/current/scripts/networkclientrpc.lua#L1931-L1947) · [[cookbook/network-sync-and-rpc#发出第一条请求|请求校验]] |
| Hook 叠加后效果重复或描述丢失 | 在自有包装前后记录调用次数。按实例防重复，保留接入时的上一层并原样转交参数和多返回值。撤销时仅在当前字段仍指向自己的包装时还原，否则停用本层逻辑，避免抹掉后来者。检查描述就有返回三个值的分支。[描述分支](../../raw/current/scripts/components/inspectable.lua#L67-L85) · [[cookbook/postinit-and-mod-hooks#怎样确认接入顺序|验证包装顺序]] |
| 第三方多装备栏模组中穿脱错位 | 先关闭槽位适配，回到原有槽位测试。原版槽表没有 `NECK`。双方在世界填充前建立编号映射，副本按编号同步。比较双方槽名和编号、界面格位及主模拟实际穿脱，重连与读档再测。穿戴回调执行时库存槽还未写入新物品，卸下回调在清槽前执行。[槽表](../../raw/current/scripts/constants.lua#L654-L660) [编号](../../raw/current/scripts/equipslotutil.lua#L6-L21) [副本](../../raw/current/scripts/components/equippable_replica.lua#L14-L20) [穿戴](../../raw/current/scripts/components/inventory.lua#L1364-L1377) [卸下](../../raw/current/scripts/components/inventory.lua#L1219-L1241) [回调](../../raw/current/scripts/components/equippable.lua#L92-L123) · [[cookbook/equipment/amulet-and-clothing#第三方多装备栏与-neck|兼容开关与回退]] |

## 边界与验证

1. **托管和远端。** 在托管主模拟上先跑一批。再用远端本地控制台发相同事件，预期本例没有测量输出。切换到有权限的远程执行后，按目标服务器日志验收。
2. **无头专服和洞穴。** 分别收集地面、洞穴进程的 `ready`，记录各自分片 ID。进入洞穴后重新判端，再执行同一组命令。核对哪个进程出现测量结果，不把两个分片的计数相加。先在洞穴停测，回地面确认仍能取得样本，再停掉地面监听。
3. **回归与撤销。** 去掉可疑接入点后，从原副本重复触发真实故障操作，确认问题消失且原功能仍可用。停用诊断模组，重启并复查。若异常中断了生成或清理，丢弃测试副本，避免把临时实体或其他模组写入的数据带入正式存档。

- 源码审阅：2026-12-12，Steam build 26797476。核对控制台路由、打印与堆栈、世界事件、生成与移除、计时和五类冲突入口。
- 未覆盖：引擎远程授权、平台日志落盘位置、时钟精度、具体分片部署和第三方扩展行为。
- 游戏运行：未运行游戏或专服，未实测性能与兼容性。

- 2026-12-20 按 Steam buildid 27519578 核对。保留木头调试样例，说明通用 FX 复用会漏计，区分调试池过滤、内置 RPC 重新编号和模组独立登记。仅静态核对，未实机测试。

返回 [[index/cookbook/index|cookbook 场景导航]]。
