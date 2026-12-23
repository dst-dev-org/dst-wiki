---
title: 玩家修理动作的长短状态（REPAIR）
created: 2026-12-04
updated: "2026-12-20"
type: mechanism
summary: 以右键修理懒人护符和冰帽为例，追查 REPAIR 何时进入长短状态、何时发出预测请求、何时恢复和扣料。
aliases: [REPAIR, repairshortaction, 修理动作长短分流, 修理何时扣材料, 刷新小痒痒]
tags: [mechanism, actions, state-machine, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: [actions.lua, bufferedaction.lua, componentactions.lua, constants.lua, entityscript.lua, networkclientrpc.lua, simutil.lua, stategraph.lua, strings.lua, stringutil.lua, tuning.lua, components/finiteuses.lua, components/locomotor.lua, components/perishable.lua, components/playeractionpicker.lua, components/playercontroller.lua, components/repairable.lua, components/repairer.lua, components/stackable.lua, languages/chinese_s.po, prefabs/amulet.lua, prefabs/hats.lua, prefabs/inv_rocks_ice.lua, prefabs/mosquitomusk.lua, prefabs/mosquitosack.lua, prefabs/nightmarefuel.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, widgets/hoverer.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 玩家修理动作的长短状态（REPAIR）

## 快速判断

- 普通玩家两张图收到 `REPAIR` 后各自读取目标的 `repairshortaction`，带标记进 `doshortaction`，否则进 `dolongaction`。先找出实际候选，再看目标标记及本端状态。[主模拟](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1048-L1050) [远端预测](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L364-L366)
- 主模拟短态在入态后 `6 * FRAMES` 尝试执行；本例长态取默认 1 秒超时。启用移动预测的远端玩家在本地入态时转发请求，修复量和材料消耗由主模拟执行。[短态时间轴](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8034-L8060) [长态超时](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8367-L8389) [长态执行](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8400-L8409) [预览转发](../../../../raw/current/scripts/entityscript.lua#L1633-L1640)
- 两例都用普通威尔逊，在陆地徒步、未搬运重物时把自己的材料拿作活动物品，右键点击可见的地面目标。短态用噩梦燃料修还有剩余次数的受损懒人护符，长态用冰修部分融化且仍有效的冰帽。若控制器判忙，`DoAction()` 会在把 `REPAIR` 交给移动器前返回。[右键取候选](../../../../raw/current/scripts/components/playeractionpicker.lua#L516-L536) [可见性检查](../../../../raw/current/scripts/components/playeractionpicker.lua#L622-L654) [材料门禁](../../../../raw/current/scripts/componentactions.lua#L1688-L1708) [两端判忙](../../../../raw/current/scripts/components/playercontroller.lua#L772-L780) [动作提交门禁](../../../../raw/current/scripts/components/playercontroller.lua#L4628-L4647)

## 关键流程

### 两个原版目标如何提供候选

本地取光标动作时，`DoGetMouseActions()` 在 `position == nil` 分支取鼠标下的目标，并用 `CanEntitySeeTarget` 判断该地面目标是否可见。目标在暗处且未通过可见性检查时，提前从暗处分支返回，其中的右键白名单没有 `REPAIR`。可见时，右键用活动材料走 `GetUseItemActions(target, useitem, true)` 以收集 `USEITEM` 候选。`repairer` 按 `MATERIALS` 对照目标的材料标签与可修类别，符合条件时添加同一个 `ACTIONS.REPAIR`。鼠标选择再取右键列表首项。[本地选择和暗处分支](../../../../raw/current/scripts/components/playeractionpicker.lua#L602-L659) [可见性实现](../../../../raw/current/scripts/simutil.lua#L541-L558) [候选收集](../../../../raw/current/scripts/components/playeractionpicker.lua#L215-L221) [候选门禁](../../../../raw/current/scripts/componentactions.lua#L1688-L1708) [材料表](../../../../raw/current/scripts/constants.lua#L1939-L1959) [取首项](../../../../raw/current/scripts/components/playeractionpicker.lua#L658-L675)

| 目标和材料 | 候选资格 | 分流标记 |
|---|---|---|
| 懒人护符 `orangeamulet` ＋ 噩梦燃料 `nightmarefuel` | 护符的 `repairable_nightmare` 与燃料的 `finiteuses_nightmare` 匹配。护符次数降低时，`finiteuses` 更新 `finiteusesrepairable`。可先装备护符，让它自动拾取物品消耗次数，再脱下放到地面。[护符配置](../../../../raw/current/scripts/prefabs/amulet.lua#L553-L565) [拾取扣次数](../../../../raw/current/scripts/prefabs/amulet.lua#L207-L210) [燃料配置](../../../../raw/current/scripts/prefabs/nightmarefuel.lua#L78-L86) [次数回调](../../../../raw/current/scripts/components/finiteuses.lua#L1-L21) [目标标签](../../../../raw/current/scripts/components/repairable.lua#L1-L8) [可修标签](../../../../raw/current/scripts/components/repairable.lua#L26-L32) | `orange()` 将 `repairshortaction` 作为 `commonfn` 的第二个参数，工厂在 `SetPristine()` 和主模拟分支前执行 `AddTag(tag)`，两端都有此标记。[调用](../../../../raw/current/scripts/prefabs/amulet.lua#L543-L548) [共同加标记](../../../../raw/current/scripts/prefabs/amulet.lua#L378-L405) |
| 冰帽 `icehat` ＋ 冰 `ice` | 冰帽的 `repairable_ice` 与冰的 `freshen_ice` 匹配，目标还须带 `fresh`、`stale` 或 `spoiled` 中之一，这些标签来自 `perishable`。[冰帽配置](../../../../raw/current/scripts/prefabs/hats.lua#L1696-L1709) [冰的配置](../../../../raw/current/scripts/prefabs/inv_rocks_ice.lua#L102-L113) [材料类别标签](../../../../raw/current/scripts/components/repairer.lua#L8-L22) [新鲜度标签](../../../../raw/current/scripts/components/perishable.lua#L1-L23) | `fns.ice` 使用 `simple(ice_custom_init)`。共同工厂及冰帽初始化均不添加 `repairshortaction`，这里进入长态。[共同初始化](../../../../raw/current/scripts/prefabs/hats.lua#L188-L234) [冰帽初始化](../../../../raw/current/scripts/prefabs/hats.lua#L1659-L1712) |

### 两端怎样选态和退出

这条原版右键候选路径无需先走进移动器的到达距离。地面目标的 `REPAIR` 未设置专用到达距离，`GoToEntity` 为本例设定的基础值是 `0.15` 加目标和玩家的物理半径。`OnUpdate` 在 `dt > 0` 时会用半个更新步的跑动距离与基础值取较大值来判定是否抵达。主模拟接到带动作编号的远端右键请求时，按转换后的点击坐标与玩家当前位置比较，平面距离不超过 64 才继续处理该请求。[动作定义](../../../../raw/current/scripts/actions.lua#L359) [基础常量](../../../../raw/current/scripts/components/locomotor.lua#L13) [抵达距离配置](../../../../raw/current/scripts/components/locomotor.lua#L1102-L1137) [抵达判定](../../../../raw/current/scripts/components/locomotor.lua#L1586-L1596) [请求距离](../../../../raw/current/scripts/networkclientrpc.lua#L43-L46) [右键处理](../../../../raw/current/scripts/networkclientrpc.lua#L145-L155)

`DoAction` 将动作交给相应端的移动器，抵达时由移动器把缓冲交给当地实体。开启预测的远端由客户端 `PreviewAction` 查本端处理器并切状态。两种预测状态均在 `onenter` 调 `PerformPreviewBufferedAction()`，由控制器调用预览回调，发带动作编号及目标的 `RPC.RightClick`。主模拟收到有效请求后用 `DoGetMouseActions(position, target)` 重选右键候选。此调用传入点击坐标，跳过本地暗处分支；重选后的动作编号和模组名匹配才提交。实体通过 `TestForStart()` 后让主模拟的 `StartAction` 查处理器并进入该端状态。[控制器分支](../../../../raw/current/scripts/components/playercontroller.lua#L4692-L4707) [抵达时交接](../../../../raw/current/scripts/components/locomotor.lua#L1623-L1637) [两端处理器调用](../../../../raw/current/scripts/stategraph.lua#L405-L450) [预览转发](../../../../raw/current/scripts/entityscript.lua#L1633-L1640) [回调门禁](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [右键请求](../../../../raw/current/scripts/components/playercontroller.lua#L5141-L5154) [主模拟接收](../../../../raw/current/scripts/networkclientrpc.lua#L145-L160) [主模拟重选](../../../../raw/current/scripts/components/playercontroller.lua#L5158-L5182) [起始检查](../../../../raw/current/scripts/entityscript.lua#L1657-L1683)

| 状态 | 主模拟 `SGwilson` | 启用移动预测的远端 `SGwilson_client` |
|---|---|---|
| `doshortaction` | 入态停步，播 `pickup` 接 `pickup_pst`。状态第 6 帧解除 `busy` 并调 `PerformBufferedAction()`，第 10 帧的超时进入 `idle` 并让已在播的动画接续。[短态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8031-L8067) | 入态停步，播 `pickup` 接 `pickup_lag`，同时预览转发。匹配主模拟同名状态且 `FlattenMovementPrediction()` 返回真时转 `idle`，参数为 `noanim`。若未匹配且缓冲已空，播 `pickup_pst` 后转 `idle`；等到本地 2 秒超时时先清缓冲，再作同样收尾。[短态预测](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3200) [预测超时常量](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L7) |
| `dolongaction` | 入态停步并播放 `build_pre`、循环 `build_loop`，目标有效时向它发 `startlongaction`。处理器只返回状态名，入态默认设 1 秒超时。第 4 帧解除 `busy`；到超时才停止施工音效、播 `build_pst` 并调用 `PerformBufferedAction()`。动画队列结束且动画完成时，若未恢复口袋翻找则进入 `idle`。[长态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8364-L8420) | 入态停步，播 `build_pre`、循环 `build_loop` 和预览施工音效，同时预览转发，第 4 帧解除 `busy`。同名匹配且预测收敛时转 `idle`／`noanim`；未匹配且无缓冲，或本地 2 秒超时清缓冲后，播 `build_pst` 并转 `idle`。离态停止 `make_preview`。[长态预测](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3230-L3277) [预测超时常量](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L7) |

两种主模拟状态在离态时只会清理仍等于入态记录、且未被控制器保留为 `lastheldaction` 的缓冲动作。长态离态还会停施工音效。结算前若缓冲已空，`PerformBufferedAction()` 无动作可提交。[短态离态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8069-L8075) [长态离态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8422-L8432) [执行入口](../../../../raw/current/scripts/entityscript.lua#L1687-L1705)

预测端若因同名匹配进入 `idle` 的 `noanim` 分支，该分支另设超时，届时清理仍标作 `ispreviewing` 的缓冲动作。[预测确认后的空闲态](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1128-L1135) [空闲态超时](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L1199-L1201)

与 [[reference/mechanisms/player-actions/addfuel#两端的短动作各做什么|给火坑添燃料的短态]] 共用的第 6 帧，从**各自的主模拟状态入场**算起。`GoToState` 先将 `timeinstate` 归零，再运行 `onenter`；状态更新推进本端时钟，`FRAMES` 定义为 `1/30` 秒。长态默认的 1 秒也是主模拟入态后设置的时长；远端的 2 秒从本地预测入态开始等待。鼠标点击、走近、请求到达和当前状态的计时各有自己的起点。主模拟 `StartAction` 还可能为有权限的远端预测补进一 tick，所以这里记录的是配置的状态时标。[入态时钟](../../../../raw/current/scripts/stategraph.lua#L579-L599) [状态更新](../../../../raw/current/scripts/stategraph.lua#L656-L693) [帧常量](../../../../raw/current/scripts/constants.lua#L16) [预测快进条件](../../../../raw/current/scripts/stategraph.lua#L430-L448) [快进实现](../../../../raw/current/scripts/stategraph.lua#L764-L772)

### 到执行点以后怎样结算

主模拟到执行点时，`BufferedAction:Do()` 重新检查对象有效性、目标所有者和原本持有的材料。这些地面右键用料场景中的 `ACTIONS.REPAIR.fn` 取 `act.invobject`，调用目标 `repairable:Repair(doer, material)`。匹配材料并通过恢复分支后，目标先恢复，材料栈再取一件移除，然后调用可选的 `onrepaired`。[执行复检](../../../../raw/current/scripts/bufferedaction.lua#L22-L46) [动作分派](../../../../raw/current/scripts/actions.lua#L984-L998) [结果顺序](../../../../raw/current/scripts/components/repairable.lua#L148-L182) [栈取一件](../../../../raw/current/scripts/components/stackable.lua#L109-L115)

- 懒人护符结算时增加 50 次，上限 225。成功消耗一份噩梦燃料，随后由地面护符播放修复音效。[恢复值](../../../../raw/current/scripts/tuning.lua#L6874) [上限](../../../../raw/current/scripts/tuning.lua#L214) [次数分支](../../../../raw/current/scripts/components/repairable.lua#L135-L144) [封顶](../../../../raw/current/scripts/components/finiteuses.lua#L128-L130) [回调接线](../../../../raw/current/scripts/prefabs/amulet.lua#L557-L565) [地面音效](../../../../raw/current/scripts/prefabs/amulet.lua#L333-L338)
- 冰帽在结算时未满新鲜度且通过前述校验，便增加 25 个百分点，封顶 100%。即使只差几个百分点，也消耗一整块冰。满值冰帽的 `fresh` 标签仍满足候选的鲜度条件；若到执行时仍满值，保鲜分支返回失败，本次不扣冰。[冰的修复量](../../../../raw/current/scripts/prefabs/inv_rocks_ice.lua#L111-L113) [新鲜度标签](../../../../raw/current/scripts/components/perishable.lua#L1-L9) [候选标签条件](../../../../raw/current/scripts/componentactions.lua#L1697-L1706) [保鲜分支](../../../../raw/current/scripts/components/repairable.lua#L126-L133) [比例夹取](../../../../raw/current/scripts/components/perishable.lua#L274-L291) [扣料前的判定](../../../../raw/current/scripts/components/repairable.lua#L164-L176)

### 蚊子血囊刷新小痒痒也走长态

沿用对可见地面目标使用活动材料的右键输入。取已取得的一份蚊子血囊 `mosquitosack` 作活动物品，右键点击部分腐坏、仍有效的小痒痒 `mosquitomusk`。血囊以 `MATERIALS.VITAE` 提供 `freshen_vitae`，目标带 `repairable_vitae` 和新鲜度标签，仍用 `USEITEM.repairer` 提出 `REPAIR`。[血囊配置](../../../../raw/current/scripts/prefabs/mosquitosack.lua#L33-L40) [目标配置](../../../../raw/current/scripts/prefabs/mosquitomusk.lua#L35-L46) [材料标签](../../../../raw/current/scripts/components/repairer.lua#L17-L22) [新鲜度标签](../../../../raw/current/scripts/components/perishable.lua#L1-L23) [候选条件](../../../../raw/current/scripts/componentactions.lua#L1697-L1706) [简中名](../../../../raw/current/scripts/languages/chinese_s.po#L348730-L348737)

右键提示中的「刷新」来自 `REPAIR.strfn` 对 `repairable_vitae` 返回的 `REFRESH`，悬停提示按缓冲动作的 ID 和文案变体取 `STRINGS.ACTIONS.REPAIR.REFRESH`。小痒痒的工厂没有 `repairshortaction`，两端仍选 `dolongaction`。主模拟入态后 1 秒超时执行，通过前述有效性和材料校验且目标新鲜度未满时，材料的 `perishrepairpercent = 1` 使小痒痒恢复至满新鲜度，随后扣一份血囊。[右键提示入口](../../../../raw/current/scripts/widgets/hoverer.lua#L107-L114) [缓冲动作取文案](../../../../raw/current/scripts/bufferedaction.lua#L52-L65) [文案键](../../../../raw/current/scripts/actions.lua#L975-L982) [字符串查找](../../../../raw/current/scripts/stringutil.lua#L331-L333) [查找文案变体](../../../../raw/current/scripts/stringutil.lua#L1-L49) [原版字符串表](../../../../raw/current/scripts/strings.lua#L454-L458) [简中文案](../../../../raw/current/scripts/languages/chinese_s.po#L1675-L1677) [目标工厂](../../../../raw/current/scripts/prefabs/mosquitomusk.lua#L11-L53) [主模拟分流](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1048-L1050) [预测分流](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L364-L366) [材料修复量](../../../../raw/current/scripts/prefabs/mosquitosack.lua#L38-L40) [目标恢复](../../../../raw/current/scripts/components/repairable.lua#L126-L133) [夹取](../../../../raw/current/scripts/components/perishable.lua#L282-L290) [成功后扣料](../../../../raw/current/scripts/components/repairable.lua#L153-L176)

## 常见陷阱与限制

- 换一枚满次数的懒人护符，`repairshortaction` 仍在，`finiteusesrepairable` 缺失。同一份噩梦燃料的右键收集因此跳过 `REPAIR`。如果候选出来后、实际执行前次数已补满，恢复分支也会拒绝，本次材料不扣。[目标工厂](../../../../raw/current/scripts/prefabs/amulet.lua#L543-L565) [候选门禁](../../../../raw/current/scripts/componentactions.lua#L1697-L1706) [满次数拒绝](../../../../raw/current/scripts/components/repairable.lua#L135-L141) [消费门禁](../../../../raw/current/scripts/components/repairable.lua#L164-L176)
- 冰帽例的第 4 帧解除 `busy` 只影响状态标记；检查是否生效时，查主模拟长态的 `ontimeout` 和当时的目标、材料。加入自定义动作或处理器时见 [[reference/api/actions/add-stategraph-action-handler#关键流程|状态图如何消费动作处理器]]，通用恢复顺序和材料配置见 [[reference/components/repairable#恢复分支与顺序|目标恢复分支]]、[[reference/components/repairer#关键接口|材料字段]]。[长态时间轴和超时](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8393-L8409)

## 验证记录

- 源码审阅（2026-12-04，Steam build `26797476`）覆盖懒人护符、冰帽与小痒痒的材料配置、右键候选、两端入态和退出、恢复与扣料，以及「刷新」提示的取值。
- 未覆盖同用噩梦燃料的原版长态宿主、关闭预测的远端、库存格输入、骑乘、搬运重物、锻造修理及网络延迟实测。
- 游戏运行未测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/player-actions/index|玩家动作执行与预测]]。
