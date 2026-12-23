---
title: AddAction 自定义动作定义
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在 modmain.lua 定义自定义交互动作，核对动作编号、主模拟执行与客户端预测，排查有提示却不执行的动作。
aliases: [AddAction, 定义自定义动作, 自定义动作不执行, 自定义动作有提示却没反应, 自定义动作编号, 动作被原版抢先]
tags: [engine, actions, modding, network, server-client]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, actions.lua, bufferedaction.lua, stringutil.lua, componentactions.lua, networkclientrpc.lua, networking.lua, entityscript.lua, stategraph.lua, components/playeractionpicker.lua, components/playercontroller.lua, components/locomotor.lua, prefabs/axe.lua, prefabs/player_common.lua, mainfunctions.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, widgets/hoverer.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# AddAction 自定义动作定义

## 快速判断

- 在 `modmain.lua` 顶层用 `AddAction(id, str, fn)` 定义动作，再用返回的对象接入 [[reference/api/actions/add-component-action|AddComponentAction 组件动作候选收集]]。运行时模组环境直接提供这两个函数。实际生成世界的环境会跳过这组接口。[环境装配](../../../../raw/current/scripts/mods.lua#L277-L319) [运行时入口与登记](../../../../raw/current/scripts/modutil.lua#L430-L481) [场景候选调用点](../../../../raw/current/scripts/components/playeractionpicker.lua#L182-L195)
- 联机鼠标交互在主模拟和远端客户端上登记同一套动作。给每个动作加模组前缀，同一模组内按两端一致的顺序登记。全局 ID 用于查对象和提示文本，鼠标 RPC 用模组名和登记编号。[动作登记](../../../../raw/current/scripts/modutil.lua#L455-L475) [右键发送](../../../../raw/current/scripts/components/playercontroller.lua#L5132-L5154) [反查](../../../../raw/current/scripts/actions.lua#L281-L291)
- 动作有提示却不执行时，先确认主模拟选到了同一动作，再查开始条件。即时动作通过开始检查后可直接执行。非即时动作在带状态图的玩家上需要命中执行路径，需要把动作接到执行状态时，参见 [[reference/api/actions/add-stategraph-action-handler#关键接口|AddStategraphActionHandler]] 的动作对象、处理器和目标状态。[主模拟重选](../../../../raw/current/scripts/components/playercontroller.lua#L5158-L5182) [实体分派](../../../../raw/current/scripts/entityscript.lua#L1657-L1683) [状态图分支](../../../../raw/current/scripts/stategraph.lua#L430-L461)

## 关键接口

| 接口／字段 | 签名与约束 | 消费位置与效果 |
|---|---|---|
| `AddAction(id, str, fn)` | `id`、`str` 都须为字符串，`fn` 须为函数。内部构造 `Action()` 并写入这三个字段，返回登记的动作对象。 | `GLOBAL.ACTIONS[id]` 持有该对象。常规提示用 `id` 查 `GLOBAL.STRINGS.ACTIONS`，动作字符串覆盖函数可先给出结果。[登记](../../../../raw/current/scripts/modutil.lua#L442-L476) [文本读取](../../../../raw/current/scripts/bufferedaction.lua#L52-L65) [字符串表](../../../../raw/current/scripts/stringutil.lua#L331-L333) |
| `AddAction(action)` | 兼容传入 `GLOBAL.Action({...})` 的实例，预先设置字符串 `action.id`、提示用的 `action.str` 和执行用的 `action.fn`。此分支只校验实例身份与字符串 ID，附加的 `str`、`fn` 参数不会被读取。 | API 登记并返回传入的同一个对象。未改写实例默认 `fn` 时，执行会返回 `false`。直接构造 `Action` 时使用选项表，旧位置参数路径会打印弃用警告。[兼容签名](../../../../raw/current/scripts/modutil.lua#L442-L476) [构造器与默认值](../../../../raw/current/scripts/actions.lua#L293-L310) |
| `action.fn(act)` | `act` 是一次 `BufferedAction`，提供 `doer`、`target`、`invobject` 等字段，是否有目标或用物取决于选取语境。回调返回 `success[, reason]`。 | `BufferedAction:Do()` 先查有效性，再调用回调并保存 `reason`。第一个返回值在 Lua 中为真时，若 `invobject` 存在且有效，先调用它的 `OnUsedAsItem`，随后由 `Succeed()` 运行成功回调。返回假值时由 `Fail()` 运行失败回调。未通过有效性检查时直接返回 `false`。[缓冲对象](../../../../raw/current/scripts/bufferedaction.lua#L2-L20) [校验与派发顺序](../../../../raw/current/scripts/bufferedaction.lua#L22-L50) [成功回调](../../../../raw/current/scripts/bufferedaction.lua#L82-L88) [失败回调](../../../../raw/current/scripts/bufferedaction.lua#L104-L110) |
| `priority`、`instant`、`rmb` | 默认分别为 `0`、`false`、`nil`。可以保存 `AddAction` 的返回对象并设置所需字段。 | 选取器按 `priority` 降序排序，同值无额外比较规则。两项都通过过滤时，要靠优先级确保自定义动作在同一列表中排在竞争项之前，须严格高于该项的 `priority`。常规鼠标入口取过滤后的首项。主模拟的即时执行检查 `action.instant` 或这次缓冲动作的 `options.instant`。普通 `SCENE` 右键候选由回调按 `right` 追加。原版工具收集器会调用目标的 `IsActionValid`，该方法和大地图的部分分支会读取 `rmb`。[默认值](../../../../raw/current/scripts/actions.lua#L306-L310) [优先级比较器](../../../../raw/current/scripts/components/playeractionpicker.lua#L151-L153) [排序与过滤](../../../../raw/current/scripts/components/playeractionpicker.lua#L162-L180) [鼠标取首项](../../../../raw/current/scripts/components/playeractionpicker.lua#L658-L659) [即时判断](../../../../raw/current/scripts/entityscript.lua#L1663-L1683) [工具判断](../../../../raw/current/scripts/componentactions.lua#L2516-L2529) [校验入口](../../../../raw/current/scripts/componentactions.lua#L3274-L3278) [地图左右键](../../../../raw/current/scripts/components/playercontroller.lua#L5278-L5302) |

## 关键流程

1. **登记动作和编号。** `AddAction` 用 `env.modname` 写入 `action.mod_name`，再断言 ID 为字符串。通过后才写 `ACTIONS[id]`、把 ID 追加到该模组的 `ACTION_MOD_IDS[mod_name]`，取追加后的长度为 `action.code`，并把对象放进 `MOD_ACTIONS_BY_ACTION_CODE[mod_name][code]`。传入新构造的 `Action` 实例若缺少字符串 ID，断言失败时实例已带 `mod_name`，此次调用尚未分配编号。原版动作有单独的 `ACTIONS_BY_ACTION_CODE`，不同模组的编号也各自计数。模组之间仍共用 `ACTIONS[id]` 和 `STRINGS.ACTIONS[id]`。[模组登记](../../../../raw/current/scripts/modutil.lua#L455-L475) [原版编号表](../../../../raw/current/scripts/actions.lua#L749-L762)
2. **远端发请求，主模拟重选。** 以鼠标右键为例，远端发送 `code`、`mod_name` 等数据。主模拟的 RPC 处理器通过参数与坐标检查后调用控制器。控制器按请求的模组名从模组表反查动作，没有模组名时查原版表，把结果暂存为 `CLIENT_REQUESTED_ACTION`，供重新选取时需要它的逻辑读取。选完即清除此值，只有重选的右键候选同时匹配 `code` 和 `mod_name` 才交给 `DoAction`。[两种远端发送路径](../../../../raw/current/scripts/components/playercontroller.lua#L5120-L5154) [RPC 入口](../../../../raw/current/scripts/networkclientrpc.lua#L113-L160) [反查与清除](../../../../raw/current/scripts/actions.lua#L281-L291) [请求值的一个消费者](../../../../raw/current/scripts/componentactions.lua#L2093-L2098) [主模拟重选与匹配](../../../../raw/current/scripts/components/playercontroller.lua#L5158-L5182)

   给候选传入已登记的自定义动作对象，写法见 [[reference/api/actions/add-component-action#关键接口|AddComponentAction 的候选回调]]。仅构造 `Action` 时尚无 `code`。带坐标的右键动作请求若缺少数字编号，服务端的 Lua 参数检查会在动作反查前拒绝它。空参数的右键按下通知可单独通过。无 locomotor 的远端客户端在动作未配置 `pre_action_cb` 时会先尝试发送动作请求，再检查本地动作有效性和忙碌状态。[构造器](../../../../raw/current/scripts/actions.lua#L294-L351) [登记编号](../../../../raw/current/scripts/modutil.lua#L455-L471) [参数门禁](../../../../raw/current/scripts/networkclientrpc.lua#L113-L155) [非预测端先发送](../../../../raw/current/scripts/components/playercontroller.lua#L4605-L4647)

3. **主模拟执行。** 玩家控制器在有效性与忙碌等检查后把动作交给 locomotor。实体的 `PushBufferedAction` 通过 `TestForStart` 后，即时动作直接调用 `BufferedAction:Do()` 并清理缓冲，`PushBufferedAction` 自身不转发执行结果。非即时动作先保存在实体上。无状态图时发出 `startaction`，有状态图时调用 `StartAction`，若启动未获接受则执行失败回调并清理缓冲。状态图以动作对象查处理器，条件通过且给出目标状态时切换状态。有处理器且通过条件、但未设置 `deststate` 时，直接调用 `PerformBufferedAction`。状态中实际调用 `PerformBufferedAction` 时，才会再调用 `Do()`，成功时该方法返回 `true`，失败时发出 `actionfailed`。[控制器检查](../../../../raw/current/scripts/components/playercontroller.lua#L4617-L4663) [主模拟派发](../../../../raw/current/scripts/components/playercontroller.lua#L4684-L4707) [locomotor 即时入口](../../../../raw/current/scripts/components/locomotor.lua#L1057-L1080) [实体开始与执行](../../../../raw/current/scripts/entityscript.lua#L1657-L1720) [状态图处理器](../../../../raw/current/scripts/stategraph.lua#L430-L461)
4. **有移动预测时走客户端预演。** `PreviewBufferedAction` 会让本次动作的 `options.instant` 优先直达预演，否则有状态图时经 `PreviewAction` 检查本端处理器。处理器拒绝或目标状态函数返回空值时清空客户端缓冲。有处理器但未配置目标状态函数时，可直接预演。在图有处理器表但当前动作无处理器时，非即时动作转入 `previewaction`，即时动作可直接预演。预演入口 `PerformPreviewBufferedAction` 让控制器在满足条件时调用发送回调，并标记 `ispreviewing`，这条预演路径发出请求，玩法回调在主模拟执行。[实体预演](../../../../raw/current/scripts/entityscript.lua#L1605-L1640) [状态图预演](../../../../raw/current/scripts/stategraph.lua#L405-L428) [玩家客户端的通用预演状态](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L2221-L2231) [发送回调](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836)

## 典型接入

### 右键地上的普通斧头执行即时动作

用以下两个文件建一个测试世界模组。把 `modinfo.lua` 和 `modmain.lua` 放在同一模组目录下，无需额外资源。普通斧头 `axe` 是网络实体，由主模拟挂载 `inventoryitem`。模组在加载期先定义动作，再给该组件登记候选，使用两端可读的实体注册名和 `INLIMBO` 标签判定目标。示例把 `rmb` 留为默认值，右键由候选回调的 `right` 决定。[模组加载](../../../../raw/current/scripts/mods.lua#L539-L555) [斧头工厂与组件](../../../../raw/current/scripts/prefabs/axe.lua#L63-L103) [普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291-L294) [工厂返回后设置注册名](../../../../raw/current/scripts/mainfunctions.lua#L387-L397) [名称赋值](../../../../raw/current/scripts/entityscript.lua#L840-L844) [离场标签](../../../../raw/current/scripts/entityscript.lua#L348-L352) [SCENE 调用](../../../../raw/current/scripts/components/playeractionpicker.lua#L182-L195)

`modinfo.lua` 使用 DST 模组 API 版本 10，并要求远端客户端加载相同模组。[API 版本](../../../../raw/current/scripts/mods.lua#L1-L6) [元信息检查](../../../../raw/current/scripts/modindex.lua#L634-L664) [服务器发布的模组信息](../../../../raw/current/scripts/mods.lua#L110-L121)

```lua
name = "DST Wiki Action Probe"
description = "Test a custom right-click action on a plain axe."
author = "Example"
version = "0.1.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
client_only_mod = false
all_clients_require_mod = true
```

`modmain.lua` 的执行函数只在主模拟记录命中。用动作 ID 前缀区分测试登记，返回 `true` 让缓冲动作走成功分支。[模组环境名称](../../../../raw/current/scripts/mods.lua#L263-L291) [执行与返回](../../../../raw/current/scripts/bufferedaction.lua#L22-L36)

```lua
local function IsTestAxe(inst)
    return inst ~= nil and inst.prefab == "axe" and not inst:HasTag("INLIMBO")
end

local test_action = AddAction("DSTWIKI_API08_TEST_AXE", "测试斧头", function(act)
    if not GLOBAL.TheWorld.ismastersim or not IsTestAxe(act.target) then
        return false
    end

    print("[DSTWIKI_API08_TEST_AXE] executed")
    return true
end)
test_action.priority = 10
test_action.instant = true

AddComponentAction("SCENE", "inventoryitem", function(inst, doer, actions, right)
    if right and IsTestAxe(inst) then
        table.insert(actions, test_action)
    end
end)
```

1. 在服务器和远端客户端各安装一份测试模组，目录名、版本和代码保持一致。服务器只启用这个测试模组，启动普通生存世界。远端通过所需模组检查后，游戏会临时启用服务器要求的模组。未发布的副本若未装好或版本不符合要求，进入下载分支后可能因排队失败而无法加入。[临时启用](../../../../raw/current/scripts/networking.lua#L347-L354) [查找版本与下载](../../../../raw/current/scripts/networking.lua#L411-L433) [失败结果](../../../../raw/current/scripts/networking.lua#L480-L484)
2. 把普通斧头放在白天或照明足够的地面上，确保斧头对玩家可见。让存活的威尔逊在附近保持空闲，清空光标上的物品和手部装备，再把鼠标悬停在斧头上并右键。预期有「测试斧头」提示，服务器日志打印 `[DSTWIKI_API08_TEST_AXE] executed`，斧头留在地上。这里的优先级 10 高于原版拾取的 1 与检查的 −3。选到的动作由控制器经 locomotor 到实体的即时分支，最终 `BufferedAction:Do()` 调用本例函数并返回 `true`。可分别让本机房主和已加入的远端玩家点一次。[本地鼠标的可见性检查](../../../../raw/current/scripts/components/playeractionpicker.lua#L598-L654) [目标的光照与可见性](../../../../raw/current/scripts/simutil.lua#L541-L557) [空手的场景分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L516-L553) [取首项](../../../../raw/current/scripts/components/playeractionpicker.lua#L658-L679) [原版优先级](../../../../raw/current/scripts/actions.lua#L363-L384) [提示读取](../../../../raw/current/scripts/widgets/hoverer.lua#L106-L115) [即时派发](../../../../raw/current/scripts/entityscript.lua#L1668-L1674) [成功返回](../../../../raw/current/scripts/bufferedaction.lua#L22-L36)
3. 提示缺失时先查光标指中的斧头对玩家是否可见，必要时把斧头放到亮处再试。然后确认客户端加载了 `modmain.lua`，并检查斧头是否进入 `SCENE` 候选。远端有提示但服务器没有测试日志时，先核对两端的登记和主模拟重选，再查忙碌和缓冲动作有效性。停用测试模组并重启测试世界后，预期自定义提示和日志都消失。[黑暗中的鼠标动作筛选](../../../../raw/current/scripts/components/playeractionpicker.lua#L622-L654) [加载日志](../../../../raw/current/scripts/mods.lua#L550-L559) [主模拟重选](../../../../raw/current/scripts/components/playercontroller.lua#L5158-L5182) [控制器检查](../../../../raw/current/scripts/components/playercontroller.lua#L4617-L4647) [缓冲检查](../../../../raw/current/scripts/bufferedaction.lua#L39-L50)

### 非即时对照：原版拾取何时结算

沿用上例的可见目标和空闲玩家条件。让存活的威尔逊保持未骑乘、手部和光标空着，左键点击照明足够的地面上的普通斧头，走原版 `PICKUP`。在该条件下，主模拟处理器选 `doshortaction`。locomotor 把范围内的缓冲动作提交给实体后，状态图启动该状态。其时间轴在第 6 帧调用 `PerformBufferedAction`，再由 `Do()` 执行 `ACTIONS.PICKUP.fn`。通过拾取校验后，普通玩家手部空着且斧头允许装备时会装备它并返回 `true`。有移动预测的普通玩家用 `SGwilson_client`，该图的 `doshortaction` 在进入状态时执行预演。[本地鼠标可见性](../../../../raw/current/scripts/components/playeractionpicker.lua#L622-L654) [左键场景入口](../../../../raw/current/scripts/components/playeractionpicker.lua#L431-L463) [原版场景候选](../../../../raw/current/scripts/componentactions.lua#L479-L489) [移动后提交](../../../../raw/current/scripts/components/locomotor.lua#L1618-L1638) [主模拟玩家图](../../../../raw/current/scripts/prefabs/player_common.lua#L2877-L2884) [拾取的状态选择](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1197-L1205) [第 6 帧执行](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8030-L8060) [执行函数](../../../../raw/current/scripts/entityscript.lua#L1687-L1715) [拾取校验及装备](../../../../raw/current/scripts/actions.lua#L894-L961) [客户端玩家图](../../../../raw/current/scripts/prefabs/player_common.lua#L901-L909) [客户端拾取与预演](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L489-L495) [进入预演状态](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3182)

## 常见陷阱与限制

- **动作被原版抢先。** 先确认自定义动作和竞争项进入了同一个待排序列表。比如光标空着并对场景目标取右键动作时，若手部装备已给出非空的 `EQUIPPED` 候选，选取器便跳过 `SCENE` 回退。此时调高场景动作优先级也进不了该列表。原版常用的比较值有 `ATTACK` 2、`PICKUP` 1、`LOOKAT` −3、`WALKTO` −4。在场景列表为空时，`WALKTO` 可以作为回退单独出现。[右键分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L516-L553) [原版优先级](../../../../raw/current/scripts/actions.lua#L363-L386) [场景回退](../../../../raw/current/scripts/components/playeractionpicker.lua#L195-L211)
- **按端或按条件注册部分动作。** 同一模组内多登记、少登记或改变先后顺序，都会使后续编号可能指向另一动作。把共用登记放在两端相同的加载路径里，按固定顺序执行。依据运行端分支的玩法代码可放进执行回调。[编号分配](../../../../raw/current/scripts/modutil.lua#L459-L471) [请求反查](../../../../raw/current/scripts/actions.lua#L281-L287)
- **用相同 ID 重新登记。** 同名 ID 的后一次登记覆盖全局动作与文本，同时为当前模组再追加一个编号。若后一次传入不同对象，旧编号槽仍指向旧对象，先前保存该对象的候选或状态图处理器也依旧用它。若重复传入同一个对象，旧编号槽仍引用该对象，但它的 `code` 已变为新编号。给各个动作使用带模组前缀的唯一 ID。[登记写入点](../../../../raw/current/scripts/modutil.lua#L455-L476) [状态图按对象取键](../../../../raw/current/scripts/stategraph.lua#L283-L293)
- **把动作执行回调当作候选校验。** `BufferedAction:Do` 先查实体与持有关系等有效性，主模拟还会调用动作上已设置的 `validfn`。找不到非即时动作的状态处理路径时，主模拟可能发出 `performaction` 事件后直接运行失败回调。排查时用玩法回调的副作用确认实际结算。[缓冲有效性](../../../../raw/current/scripts/bufferedaction.lua#L22-L50) [状态图启动失败](../../../../raw/current/scripts/entityscript.lua#L1676-L1683)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的两种定义方式、ID 与编号、本地鼠标可见性、右键 RPC、即时示例至回调返回，以及原版拾取的状态图执行点与客户端预演。
- 未覆盖手柄、地图动作完整链、其他模组同改选取器的实际结果，以及状态图扩展注册。
- 游戏未运行。双端安装、提示、RPC 到达与服务器日志结果为按源码推导的验收预期。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/actions/index|交互动作 API 索引]]。
