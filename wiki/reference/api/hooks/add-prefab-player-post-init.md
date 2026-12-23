---
title: AddPrefabPostInitAny 与 AddPlayerPostInit：按实体特征或玩家标签接入
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 按生成实例的特征批量接入，或为带 player 标签的实例执行回调，判断筛选开销、晚登记时机及各运行端和分片的生效范围。
aliases: [AddPrefabPostInitAny, AddPlayerPostInit, 批量修改多种预制物, 修改所有玩家初始化, 玩家生成后执行, Any Hook 晚登记]
tags: [modding, prefab, callback, post-init, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, mainfunctions.lua, entityscript.lua, prefabs/player_common.lua, prefabs/world.lua, prefabs/pickaxe.lua, prefabs/wilson.lua, prefabs/fx.lua, util/pool.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddPrefabPostInitAny 与 AddPlayerPostInit：按实体特征或玩家标签接入

## 快速判断

- **按目标选入口。** 多种 Prefab 共用一条按标签、组件等运行时特征判断的逻辑，用 `AddPrefabPostInitAny(fn)`。只需处理带 `player` 标签的实例，用 `AddPlayerPostInit(fn)`。目标注册名固定时，用 [[reference/api/hooks/add-prefab-post-init|AddPrefabPostInit]] 按名接入。[登记和筛选](../../../../raw/current/scripts/modutil.lua#L579-L598)、[分发](../../../../raw/current/scripts/mainfunctions.lua#L392-L410)
- **把筛选放在耗时操作前。** 这两个入口共用 Any 列表。每个走到该分发点的实例都会经历列表汇集和逐项调用。玩家入口会先检查 `player` 标签，命中才执行你传入的函数。[汇集](../../../../raw/current/scripts/mods.lua#L818-L837)、[调用](../../../../raw/current/scripts/mainfunctions.lua#L409-L410)、[玩家判定](../../../../raw/current/scripts/modutil.lua#L586-L588)
- **在生效端的 `modmain.lua` 顶层登记。** 该端已加载模组的前提下，实例若走到 `SpawnPrefabFromSim`，回调在工厂返回之后执行。修改玩法组件时先检查 `GLOBAL.TheWorld` 存在且 `ismastersim` 为真，再检查目标组件已挂载。需要覆盖洞穴等次级分片时，也要核对该分片加载了模组。[运行时加载](../../../../raw/current/scripts/mods.lua#L539-L545)、[实例分发](../../../../raw/current/scripts/mainfunctions.lua#L388-L410)、[主模拟标志](../../../../raw/current/scripts/prefabs/world.lua#L426-L431)、[玩家工厂端分支](../../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2615)、[加载前应用覆盖](../../../../raw/current/scripts/mods.lua#L452-L457)

## 关键接口

| 接口 | 登记与回调对象 |
|---|---|
| `AddPrefabPostInitAny(fn)` | 直接把 `fn` 加入当前模组的 Any 列表。进入 Any 分发时调用 `fn(inst)`，由回调自己判断是否处理该实例。[登记](../../../../raw/current/scripts/modutil.lua#L579-L583)、[调用](../../../../raw/current/scripts/mainfunctions.lua#L409-L410) |
| `AddPlayerPostInit(fn)` | 把一个包装函数加入同一列表。包装执行到 `inst:HasTag("player")` 为真时才调用 `fn(inst)`。判断取包装执行时的标签，适用对象由当时的 `player` 标签决定。[登记与包装](../../../../raw/current/scripts/modutil.lua#L586-L589)、[标签读取](../../../../raw/current/scripts/entityscript.lua#L572-L574) |

在 `modmain.lua` 或它用 `modimport` 引入的文件中，直接使用这两个模组环境中的名字，省略 `GLOBAL.` 前缀。`GLOBAL` 指向游戏的 `_G`，可用于读取 `GLOBAL.TheWorld` 等游戏全局。登记只追加，函数没有显式返回值或注销句柄。回调只接收当前实例，回调返回值不会被分发方使用。[游戏全局](../../../../raw/current/scripts/mods.lua#L288-L291)、[导入沿用环境](../../../../raw/current/scripts/mods.lua#L301-L313)、[注入](../../../../raw/current/scripts/mods.lua#L317-L319)、[登记](../../../../raw/current/scripts/modutil.lua#L579-L589)、[分发和实例返回值](../../../../raw/current/scripts/mainfunctions.lua#L409-L417)

## 关键流程

1. **声明。** 运行时为模组新建环境，存入 `self.mods`，并在其中执行 `modmain.lua`。实际世界生成会在安装这两个 API 前提前返回，也跳过 `modmain.lua`。前端部分加载分别用临时环境执行 `modservercreationmain.lua` 和 `modworldgenmain.lua`。若 `isworldgen` 为假，这两个脚本能调用 Hook 登记函数，条目留在调用所用的临时环境里。即使同一模组进入世界后仍启用，实例分发也只读取 `self.mods` 中的运行时环境。[运行时环境](../../../../raw/current/scripts/mods.lua#L476-L480)、[加载](../../../../raw/current/scripts/mods.lua#L539-L545)、[世界生成门禁](../../../../raw/current/scripts/modutil.lua#L436-L437)、[前端环境](../../../../raw/current/scripts/mods.lua#L384-L389)、[前端脚本](../../../../raw/current/scripts/mods.lua#L404-L406)、[环境各自持有登记表](../../../../raw/current/scripts/modutil.lua#L579-L589)、[运行时取表](../../../../raw/current/scripts/mods.lua#L818-L829)、[按名查运行时环境](../../../../raw/current/scripts/mods.lua#L228-L231)
2. **生成并取表。** Lua 的 `SpawnPrefab` 先尝试取得通用 FX 代理，普通物品等未命中项交给 `TheSim:SpawnPrefab`。在本快照的 Lua 脚本中只查到 `SpawnPrefabFromSim` 的定义。该入口找到工厂并拿到非空实例后，设实例名，运行命中的定名列表，然后调用 `GetPostInitFns("PrefabPostInitAny")`。管理器按本端启用模组汇集 Any 条目，每次取表都生成一份新的包装函数列表。逐项调用后，若此时有 `TheWorld`，就向世界派发 `entity_spawned`。[尝试取池与引擎回退](../../../../raw/current/scripts/mainfunctions.lua#L429-L437)、[Lua 生成入口](../../../../raw/current/scripts/mainfunctions.lua#L373-L388)、[分发与事件](../../../../raw/current/scripts/mainfunctions.lua#L390-L417)、[汇集](../../../../raw/current/scripts/mods.lua#L818-L837)
3. **晚登记看取表时点。** 新条目须追加到本端参与分发的运行时模组环境。若在本次取表前登记，例如在本次定名回调里追加，紧接着的 Any 分发就能拿到新条目。若已开始跑 Any 列表，这份列表不变，新条目从下一次取表开始可见。登记不回访已经过分发点的实例。定名入口在 `RegisterPrefabsImpl` 按注册名缓存回调，晚登记的定名函数要等该名字重新取表注册，详见 [[reference/api/hooks/add-prefab-post-init#登记何时生效|定名 Hook 的登记时机]]。[追加](../../../../raw/current/scripts/modutil.lua#L579-L598)、[定名缓存](../../../../raw/current/scripts/mainfunctions.lua#L129-L142)、[取表顺序](../../../../raw/current/scripts/mainfunctions.lua#L394-L410)、[新列表](../../../../raw/current/scripts/mods.lua#L818-L837)

## 典型接入

### 在测试世界确认按标签接入多种实体和玩家

把以下代码放入已启用的世界模组 `modmain.lua` 顶层，在主机开一个只启用本示例的普通生存测试世界。两段分别在实例上写一个 Lua 字段，便于查看命中来源，无需额外资源或声明 `PrefabFiles`。普通与黄金鹤嘴锄共用挂 `sharp` 标签的工厂，威尔逊使用在两端共同阶段挂 `player` 标签的玩家工厂。[模组加载](../../../../raw/current/scripts/mods.lua#L539-L545)、[鹤嘴锄标签](../../../../raw/current/scripts/prefabs/pickaxe.lua#L57-L77)、[两种鹤嘴锄注册](../../../../raw/current/scripts/prefabs/pickaxe.lua#L244-L245)、[威尔逊注册](../../../../raw/current/scripts/prefabs/wilson.lua#L170)、[玩家标签](../../../../raw/current/scripts/prefabs/player_common.lua#L2451-L2455)、[玩家客户端返回](../../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2615)

```lua
AddPrefabPostInitAny(function(inst)
    if inst:HasTag("sharp") then
        inst._dstwiki_api02_sharp = true
    end
end)

AddPlayerPostInit(function(inst)
    inst._dstwiki_api02_player = true
end)
```

1. 选威尔逊进入世界后，在主机控制台执行 `print(TheWorld.ismastersim)`，确认结果为 `true`。执行 `for _, p in ipairs(AllPlayers) do print(p.prefab, p._dstwiki_api02_player) end`，预期看到 `wilson` 与 `true`。[主模拟标志](../../../../raw/current/scripts/prefabs/world.lua#L426-L430)、[玩家加入实例列表](../../../../raw/current/scripts/prefabs/player_common.lua#L2402-L2407)、[玩家回调](../../../../raw/current/scripts/modutil.lua#L586-L588)
2. 执行 `for _, name in ipairs({"pickaxe", "goldenpickaxe"}) do local p = SpawnPrefab(name); print(p.prefab, p._dstwiki_api02_sharp, p._dstwiki_api02_player); p:Remove() end`。预期两种鹤嘴锄都显示 `true`、`nil`，命令会移除测试实体。将 `sharp` 换成你要筛选的标签时，应重新核对目标在回调执行时是否具备它。[生成并返回实例](../../../../raw/current/scripts/mainfunctions.lua#L429-L437)、[鹤嘴锄标签](../../../../raw/current/scripts/prefabs/pickaxe.lua#L57-L77)、[移除](../../../../raw/current/scripts/entityscript.lua#L1738-L1749)
3. 主机上的新实例仍显示 `nil` 时，先查该模组是否加载了 `modmain.lua`，再查 `PrefabPostInitAny` 回调报错和目标标签。`AddPlayerPostInit` 也以 `PrefabPostInitAny` 的类型名报告回调错误。修复回调异常后，重新加载前确认模组仍处于启用状态。撤销对照可停用模组并重进测试世界，新构造的实例预期没有示例字段。[加载日志](../../../../raw/current/scripts/mods.lua#L550-L562)、[包装类型名](../../../../raw/current/scripts/mods.lua#L829-L832)、[回调错误处理](../../../../raw/current/scripts/mods.lua#L153-L160)、[失败标记与保存](../../../../raw/current/scripts/mods.lua#L603-L611)

## 常见陷阱与限制

- **回调报错会记录模组停用。** 运行时包装用 `xpcall` 捕获异常，写出 `error calling PrefabPostInitAny in mod …`。错误处理设置模组索引的 `disabled_bad`，清除普通启用标志并请求保存。有前端时还会请求显示模组错误界面。当前会话的分发依据仍是已加载的模组列表和登记表，后续实例可能再次执行同一回调。重载后若模组缺失，检查保存的启用状态和加载时的覆盖配置。强制或临时启用也会影响加载结果。[回调包装](../../../../raw/current/scripts/mods.lua#L153-L165)、[停用与保存入口](../../../../raw/current/scripts/mods.lua#L603-L611)、[错误界面](../../../../raw/current/scripts/mods.lua#L613-L619)、[停用字段](../../../../raw/current/scripts/modindex.lua#L993-L998)、[持久化](../../../../raw/current/scripts/modindex.lua#L184-L211)、[当前分发](../../../../raw/current/scripts/mods.lua#L818-L837)、[加载筛选](../../../../raw/current/scripts/modindex.lua#L273-L285)、[覆盖配置](../../../../raw/current/scripts/mods.lua#L452-L457)
- **按出现问题的分片排查。** 洞穴等次级分片按自身已加载的模组汇集回调。专服加载时读取 `../modoverrides.lua` 并应用模组启用项。各分片实际加载的模组不同时，Hook 可能只在部分分片生效。[应用覆盖与取加载列表](../../../../raw/current/scripts/mods.lua#L452-L460)、[建立本端启用列表](../../../../raw/current/scripts/mods.lua#L524-L528)、[覆盖文件名](../../../../raw/current/scripts/modindex.lua#L372-L388)、[专服读文件分支](../../../../raw/current/scripts/modindex.lua#L405-L411)、[应用启用项](../../../../raw/current/scripts/modindex.lua#L435-L445)
- **玩家筛选也有逐实例开销。** 每次 Any 分发会遍历已启用模组并为收集到的回调创建包装。每个登记的玩家包装也会被调用一次，非玩家只跳过其内层函数。同一函数重复登记会留下多个调用机会。互相依赖的步骤放进同一个回调，当前列表用 `pairs` 遍历。源码可用于判断执行频次与筛选位置，实际耗时需测量。[汇集与包装](../../../../raw/current/scripts/mods.lua#L818-L837)、[逐项调用](../../../../raw/current/scripts/mainfunctions.lua#L409-L410)、[玩家判断](../../../../raw/current/scripts/modutil.lua#L579-L589)
- **把实例后初始化和后续状态区分开。** `SpawnSaveRecord` 经常规工厂重建实例时，先生成并运行 Hook，之后才恢复保存的位置和持久数据。主模拟的公共玩家工厂在返回前已经推送 `ms_playerspawn`，在 `AddPlayerPostInit` 里登记监听赶不上这一次。直接使用 `CreateEntity()` 只构造并登记实体对象，单独调用它不会进入 Prefab Hook 分发。[重建入口](../../../../raw/current/scripts/mainfunctions.lua#L464-L474)、[持久数据](../../../../raw/current/scripts/mainfunctions.lua#L494-L503)、[玩家工厂返回](../../../../raw/current/scripts/prefabs/player_common.lua#L2964-L2969)、[直接创建实体](../../../../raw/current/scripts/mainfunctions.lua#L512-L521)
- **通用 FX 可能复用代理。** `TrySpawnServerPooledFx` 查到表内名字且取得有效代理时，先还原到场景，再设置注册名、旋转和缩放并重启特效。这一段不重跑定名或 Any 回调，也不再为本次复用派发 `entity_spawned`。因此用 Any 记录每次特效播放会漏计。另留意 `exitlimbo` 早于代理改名。本页玩家和两种鹤嘴锄示例不走该复用分支。[查表与复用](../../../../raw/current/scripts/prefabs/fx.lua#L239-L262) [恢复场景](../../../../raw/current/scripts/util/pool.lua#L154-L166) [离开隐藏态](../../../../raw/current/scripts/entityscript.lua#L378-L413)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。Any 和玩家回调按实际构造分发，代理复用跳过命名回调、Any 和生成事件。复核晚登记与玩家标签示例。仅静态核对，未实机测试。
- 源码审阅覆盖 Steam build 26797476 的模组环境、Any 取表、玩家标签筛选、定名缓存、回调报错、分片模组配置和示例接入。
- 引擎何时调用 `SpawnPrefabFromSim`（含各客户端生成路径）、其他模组改标签或重入生成的组合行为，以及实际运行耗时待核验。
- 未运行游戏，控制台输出、远程客户端和分片间 `modoverrides.lua` 配置差异均待实测。

返回 [[index/reference/api/hooks/index|Hook API 索引]]。
