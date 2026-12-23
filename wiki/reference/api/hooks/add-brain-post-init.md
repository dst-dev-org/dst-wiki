---
title: AddBrainPostInit：在 Brain 实例启动后修改行为树
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 按 Brain 模块名注册回调，扩展原版生物的决策逻辑，等 Brain 实例启动后调整其行为树。
aliases: [AddBrainPostInit, 扩展原版生物的决策逻辑, 修改原版生物行为树, Brain 实例启动后接入]
tags: [modding, ai, callback, post-init, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, class.lua, brain.lua, entityscript.lua, mainfunctions.lua, behaviourtree.lua, brains/babybeefalobrain.lua, prefabs/babybeefalo.lua, prefabs/world.lua, behaviours/wander.lua, consolecommands.lua, util.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddBrainPostInit：在 Brain 实例启动后修改行为树

## 快速判断

- 在运行时模组的 `modmain.lua` 顶层调用 `AddBrainPostInit("babybeefalobrain", fn)`，按宿主实际加载的 Brain 模块后缀选目标。注册作用于类，使用该类启动的 Brain 实例会进入回调。[登记](../../../../raw/current/scripts/modutil.lua#L627-L634)、[宿主加载的模块](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L33)、[Brain 调用回调](../../../../raw/current/scripts/brain.lua#L206-L226)
- 回调参数是 Brain 实例。`brain.inst` 是宿主，目标 `OnStart` 建出的行为树可经 `brain.bt` 访问。动物醒来重建 Brain 或把停止的 Brain 重新启动时可以再次执行回调，修改代码要能重复运行。[启动顺序](../../../../raw/current/scripts/brain.lua#L206-L225)、[停止后重启](../../../../raw/current/scripts/entityscript.lua#L1104-L1127)、[禁用与重建](../../../../raw/current/scripts/entityscript.lua#L1146-L1171)
- 小皮弗娄牛只在主模拟侧安装 Brain，所以服务器或房主的主模拟必须加载模组。其他目标的生效端由各自宿主的挂载与启动条件决定。[注册无端门禁](../../../../raw/current/scripts/modutil.lua#L627-L634)、[小皮弗娄牛主模拟分支](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L140-L142)、[安装 Brain](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L185-L197)

## 关键接口

`AddBrainPostInit(brain, fn)` 用 `require("brains/" .. brain)` 取得类，并把函数追加到类上的 `modpostinitfns`。例如小皮弗娄牛的 Prefab 注册名是 `babybeefalo`，宿主加载的是 `brains/babybeefalobrain`，因此参数填 `"babybeefalobrain"`。传 Prefab 注册名、加 `brains/` 或加 `.lua` 都会改变传给 `require` 的模块名。登记函数没有返回注销句柄。[注册实现](../../../../raw/current/scripts/modutil.lua#L627-L634)、[模块名](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L33)、[原版实体注册](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L200)

在 `modmain.lua` 顶层登记时，如果拼出的模块找不到，`require` 会抛错，该文件余下的语句停止执行。先在主模拟的模组加载日志里找 `Error loading mod!`。当 `moderror` 只打印时，加载器把模组加入失败列表，后续 `DisplayBadMods` 会禁用该模组，并在 PC 上把停用状态写入模组索引。启用模组错误抛出时，`moderror` 会在写入失败列表之前向上抛错。[登记时加载模块](../../../../raw/current/scripts/modutil.lua#L627-L634)、[执行模组脚本](../../../../raw/current/scripts/util.lua#L788-L791)、[处理加载失败](../../../../raw/current/scripts/mods.lua#L565-L576)、[模组错误分支](../../../../raw/current/scripts/modutil.lua#L105-L118)、[处理失败列表](../../../../raw/current/scripts/mods.lua#L603-L611)、[停用标志](../../../../raw/current/scripts/modindex.lua#L993-L999)、[保存停用状态](../../../../raw/current/scripts/modindex.lua#L184-L212)

`fn(brain)` 收到一个 Brain 实例。可以就地调整本实例已建好的节点或字段。`_Start_Internal` 忽略回调返回值，因此返回新树或 `false` 不会替换树或结束本轮分发。同一列表按 `ipairs` 顺序逐个调用，重复登记会重复执行，后写同一字段的回调可能覆盖先写的值。[实例查找类成员](../../../../raw/current/scripts/class.lua#L102-L109)、[构造实例](../../../../raw/current/scripts/class.lua#L165-L194)、[追加](../../../../raw/current/scripts/modutil.lua#L627-L634)、[调用](../../../../raw/current/scripts/brain.lua#L216-L225)

## 关键流程

1. **加载与登记。** 运行时加载器在模组环境里执行 `modmain.lua`。`AddBrainPostInit` 位于 `isworldgen` 提前返回之后，实际世界生成环境不注入它。前端部分加载会执行 `modservercreationmain.lua` 和 `modworldgenmain.lua`，它没有执行游戏用的 `modmain.lua`。当传入 `isworldgen` 为假时，前端构造的环境也可以含有该函数。[环境注入](../../../../raw/current/scripts/mods.lua#L317-L319)、[运行时入口](../../../../raw/current/scripts/mods.lua#L539-L545)、[执行环境](../../../../raw/current/scripts/mods.lua#L565-L571)、[世界生成门禁](../../../../raw/current/scripts/modutil.lua#L436-L437)、[前端环境](../../../../raw/current/scripts/mods.lua#L384-L389)、[前端入口](../../../../raw/current/scripts/mods.lua#L404-L406)
2. **安装与启动。** `EntityScript:SetBrain` 保存构造入口。宿主等待初始睡眠状态、处于 limbo 或已休眠时延后构造。实例建立后绑定 `brain.inst`，宿主没有仍生效的停用理由才调用 `_Start_Internal`。初始化睡眠状态待定的实体可在唤醒时走 `_EnableBrain_Internal` 构造并启动。[实体初始标志](../../../../raw/current/scripts/entityscript.lua#L218-L222)、[安装](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[启用](../../../../raw/current/scripts/entityscript.lua#L1160-L1171)、[唤醒入口](../../../../raw/current/scripts/mainfunctions.lua#L725-L745)
3. **执行与消费。** `_Start_Internal` 对已启动的 Brain 提前返回。正常启动先执行目标 `OnStart`，清除 `stopped` 标志，未暂停时加入调度队列。已有的 `OnInitializationComplete` 随后执行，再由 `_Start_Internal` 自己读取 `self.modpostinitfns` 并传入 `self`。之后管理器调度的 `OnUpdate` 会更新该实例的 `bt`。[启动与分发](../../../../raw/current/scripts/brain.lua#L206-L226)、[加入调度](../../../../raw/current/scripts/brain.lua#L100-L104)、[调度更新](../../../../raw/current/scripts/brain.lua#L142-L147)、[更新行为树](../../../../raw/current/scripts/brain.lua#L228-L236)

## 典型接入

### 缩小小皮弗娄牛后备游荡节点的回返阈值

把代码放入已启用的测试模组 `modmain.lua`，让本地房主的主模拟加载它。新建测试模组可用 [[cookbook/mod-starter#最小-demo|模组起步示例]]。`babybeefalobrain` 的 `OnStart` 把唯一一个根直属 `Wander` 节点加入树，原版距离阈值为 8。例子把它改为 4，保留节点的位置来源和其他候选。[原版阈值](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L7-L10)、[建树](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L21-L43)、[行为树根](../../../../raw/current/scripts/behaviourtree.lua#L12-L15)、[节点名与子列表](../../../../raw/current/scripts/behaviourtree.lua#L54-L58)、[游荡节点字段](../../../../raw/current/scripts/behaviours/wander.lua#L8-L13)

```lua
AddBrainPostInit("babybeefalobrain", function(brain)
    local root = brain.bt and brain.bt.root
    if root and root.children then
        for _, node in ipairs(root.children) do
            if node.name == "Wander" and type(node.GetMaxDistSq) == "function" then
                local before = node:GetMaxDistSq()
                node.maxdist = 4
                print("[babybeefalo wander]", brain.inst.GUID, before, node:GetMaxDistSq())
                return
            end
        end
    end
    print("[babybeefalo wander] missing root Wander", brain.inst.GUID)
end)
```

`Wander` 读取 `herd` 的已知坐标，比较当前位置到该坐标的距离平方与 `maxdist²`。存在该坐标且距离大于 4 个世界坐标单位时，修改后的节点会在选方向时走回返分支。实际走向还取决于这次是否选中 `Wander`、宿主是否有 `herd` 坐标，以及当前节点状态。[位置来源与优先级](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L25-L39)、[距离与分支判定](../../../../raw/current/scripts/behaviours/wander.lua#L86-L102)、[回返消费](../../../../raw/current/scripts/behaviours/wander.lua#L110-L121) 原版决策见 [[reference/mechanisms/ai/babybeefalobrain#躲避与跟随|小皮弗娄牛的躲避与跟随]]。

1. 只启用本示例模组，把鼠标指向本地测试世界里玩家附近的陆地，再用主模拟控制台执行 `c_spawn("babybeefalo")`。生物会生成在控制台取到的光标位置。等它醒来并启动 Brain 后，在主模拟日志中找 `[babybeefalo wander]`、该实体的 GUID 和两个数值。本地测试看房主控制台，专用服务器看目标分片的服务器日志。预期为 `64`、`16`，即 `8²` 和 `4²`。这项观察可在尚未跟随牛群时完成。[控制台生成](../../../../raw/current/scripts/consolecommands.lua#L208-L225)、[取光标位置](../../../../raw/current/scripts/consolecommands.lua#L6-L8)、[生成与落点](../../../../raw/current/scripts/util.lua#L20-L31)、[唤醒启用](../../../../raw/current/scripts/mainfunctions.lua#L725-L745)、[主模拟安装 Brain](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L140-L142)、[平方读值](../../../../raw/current/scripts/behaviours/wander.lua#L100-L103)
2. 没有回调输出时先查主模拟的 `modmain.lua` 加载日志。有 `Error loading mod!` 时核对报错位置及模块名。加载通过后，再确认测试生物是否已在主模拟启动 Brain。有 `missing root Wander` 时核对当前 build 的根节点或其他模组对树的调整。撤销时停用模组并重启测试世界，新 Brain 使用原版阈值 8。[加载日志](../../../../raw/current/scripts/mods.lua#L550-L576)、[模块解析](../../../../raw/current/scripts/modutil.lua#L627-L634)、[启动调用](../../../../raw/current/scripts/brain.lua#L206-L225)、[原版阈值](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L7-L10)

## 常见陷阱与限制

- **晚登记不会立即重跑在场 Brain。** 列表在启动时现场读取，追加后的函数可被使用该列表的后续启动读到。唤醒重建及 `StopBrain` 后解除最后一个停用理由可以重新进入启动。暂停和停止状态可以同时成立。对已暂停的 Brain 调用 `Resume` 会清除 `paused`，`stopped` 为假时才重新加入调度。`Resume` 不触发启动回调。[追加列表](../../../../raw/current/scripts/modutil.lua#L627-L634)、[启动时读取](../../../../raw/current/scripts/brain.lua#L206-L225)、[唤醒重建](../../../../raw/current/scripts/entityscript.lua#L1146-L1171)、[停止及重启](../../../../raw/current/scripts/entityscript.lua#L1104-L1127)、[停止保留暂停状态](../../../../raw/current/scripts/brain.lua#L246-L259)、[暂停与恢复分支](../../../../raw/current/scripts/brain.lua#L269-L285)
- **回调时机跟 Brain 启动走。** `OnStart` 按目标实现准备自己的字段，宿主可在工厂里的任意位置安装 Brain。需要宿主组件或 Prefab 名时，核对目标实际启动路径和字段当时的可用性。生成分发在工厂返回后才补设 Prefab 名。用类键挂接时，共用这个类的宿主也会进入回调。[安装与启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[工厂返回与命名](../../../../raw/current/scripts/mainfunctions.lua#L388-L397)、[类级登记](../../../../raw/current/scripts/modutil.lua#L627-L634)
- **分片各自登记。** 地表与洞穴进程分别加载模组，目标生物所在分片的主模拟需要实际执行该模组的 `modmain.lua`。`ismastersim` 与 `ismastershard` 分别判定。排查 `modoverrides.lua` 时，非专用服务器在槽位有效且未采用旧会话路径时从集群的 `Master` 槽位读取。其余服务器分支以本进程的持久化路径读取 `../modoverrides.lua`。[按覆盖配置选择要加载的模组](../../../../raw/current/scripts/mods.lua#L442-L457)、[执行入口](../../../../raw/current/scripts/mods.lua#L539-L545)、[两种世界标志](../../../../raw/current/scripts/prefabs/world.lua#L426-L431)、[覆盖配置文件名](../../../../raw/current/scripts/modindex.lua#L372-L378)、[读取覆盖配置](../../../../raw/current/scripts/modindex.lua#L405-L411)

## 验证记录

- Steam build 26797476 源码审阅覆盖模组环境与加载失败、类登记、实例分发、延迟构造、停止与暂停的组合，以及小皮弗娄牛示例的字段读写和生成条件。
- 未覆盖其他 Brain 的节点形态、模组组合或引擎原生睡眠与唤醒时机。跨分片加载与配置差异未实测。
- 未运行游戏，示例日志及运行时游荡路径待实测。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 entityscript.lua、mainfunctions.lua、consolecommands.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 13 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/api/hooks/index|Hook API 索引]]。
