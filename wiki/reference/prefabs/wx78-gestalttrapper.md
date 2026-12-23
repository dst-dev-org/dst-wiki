---
title: "灵体传输模块（wx78_gestalttrapper）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "WX-78 的插槽物品：本体只是 socketable 库存物，插到 WX-78／备份机体后给宿主加 possessable_chassis 标签并置 _has_trapper，使虚影能占据机体；配合幻灵捕获机（gestalt_cage）做捕获—装笼—释放转运，但释放时 TryToSpawnPossessedBody 可能失败、笼子仍被消耗，闭环并非必然。捕获判定归 gestaltcage／gestaltcapturable 组件，空笼与 filled1/2/3 是独立 prefab，本页只写宿主侧接线。"
aliases: ["wx78_gestalttrapper", "灵体传输模块", "Spectral Transfer Module", "WX78 虚影陷阱", "虚影陷阱", "GESTALTTRAPPER", "socket_gestalttrapper"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_gestalttrapper.lua", "prefabs/wx78_common.lua", "prefabs/gestalt_cage.lua", "components/gestaltcage.lua", "prefabs/skilltree_wx78.lua", "prefabs/wx78_backupbody.lua", "actions.lua", "stategraphs/SGwilson.lua", "brains/braincommon.lua", "constants.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 灵体传输模块（wx78_gestalttrapper）

## 快速判断

- 职责与适用：一个插入 WX-78 体系的库存物，官方名"灵体传输模块"。本体不执行捕获，只提供 `SOCKETNAMES.GESTALTTRAPPER` 插槽；插槽被宿主接受后，宿主获得 `possessable_chassis` 标签与 `_has_trapper` 标志，虚影才能把它当作可占据机体。[本体构造](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L6-L41)、[插槽回调](../../../raw/current/scripts/prefabs/wx78_common.lua#L750-L769)
- 优先使用：查"虚影为什么能占据 WX-78／机体"看下文[插槽接线](#插槽接线possessablechassis)；查捕获动作与装笼看[捕获闭环](#捕获闭环宿主侧顺序)；查组件内部（瞄准集合、等级/位面、消耗）直接读 [[reference/components/gestaltcage]] 与 [[reference/components/gestaltcapturable]]。
- 重要副作用：插槽接入时给宿主 `AddTag("possessable_chassis")` 并 `SetTrapper(inst, true)`；移除插槽时反向撤销。非玩家实体的 `_has_trapper` 变化推 `trapper_changed` 事件，玩家侧由状态图处理。[标签与标志](../../../raw/current/scripts/prefabs/wx78_common.lua#L754-L757)、[SetTrapper](../../../raw/current/scripts/prefabs/wx78_common.lua#L921-L928)
- 修改边界：本页只写这个物品本体与其宿主侧接入顺序。技能树／备份机体的插槽激活点只记入口，不展开技能与机体流程；按注册名路由，`winona_remote` 是称手遥控器（工程技能遥控，归 [[reference/prefabs/winona-remote]]），`wx78_drone_zap_remote` 是 WX-78 电刑机控制器（归 [[reference/prefabs/character-gear-extra]]），都不是本模块；空笼与 `gestalt_cage_filled1/2/3` 的构造和使用见 [[reference/prefabs/gestalt-cage|幻灵捕获机]]。[激活点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L74)、[备份机体](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L123)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wx78_gestalttrapper` | 单工厂 `fn()`：客户端 Transform/AnimState/Network＋`MakeInventoryPhysics`、bank/build `wx78_gestalttrapper`、动画 `idle`、`pickupsound="metal"`、浮水、`MakeItemSocketable_Client(inst, SOCKETNAMES.GESTALTTRAPPER)` → `SetPristine` → `not TheWorld.ismastersim` 返回；服务端 `MakeItemSocketable_Server`＋`SetSocketQuality(SOCKETQUALITY.LOW)`、`inspectable`／`inventoryitem`／`MakeHauntableLaunch` | 无 `equippable`、无 SG/Brain、无耐久；核心行为全在插槽被宿主接受后由宿主侧触发。[客户端段](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L6-L28)、[服务端段](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L30-L38)、[注册](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L41) |

插槽名常量 `SOCKETNAMES.GESTALTTRAPPER = "socket_gestalttrapper"` 定义在 `constants.lua`，本体通过它声明 socketable 接口；`SOCKETQUALITY.LOW` 是该插槽的质量等级。[常量](../../../raw/current/scripts/constants.lua#L3040)、[质量](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L31)

## 插槽接线（possessable_chassis）

插槽要被宿主接受，宿主需先在对应插槽位写入该插槽名——`ActivateSocketsIn(inst, 1, SOCKETNAMES.GESTALTTRAPPER)` 在技能树与备份机体两处调用，底层是 `socketholder:SetSocketPositionName`。[激活函数](../../../raw/current/scripts/prefabs/wx78_common.lua#L771-L775)、[技能树](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L74)、[备份机体](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L123)

宿主侧的接收/撤销由 `wx78_common.lua` 两个回调完成，顺序如下：

1. `OnGetSocketable(inst, item, doer)` 读 `item.components.socketable:GetSocketName()`；命中 `SOCKETNAMES.GESTALTTRAPPER` 时 `inst:AddTag("possessable_chassis")`，再 `WX78Common.SetTrapper(inst, true)`。[接入](../../../raw/current/scripts/prefabs/wx78_common.lua#L750-L757)
2. `OnRemoveSocketable(inst, item)` 在同名插槽上 `inst:RemoveTag("possessable_chassis")`，再 `SetTrapper(inst, false)`。[撤销](../../../raw/current/scripts/prefabs/wx78_common.lua#L760-L769)
3. `SetTrapper` 仅在 `_has_trapper` 改变时写入；非玩家实体推 `trapper_changed(inst._has_trapper)`，玩家分支注释明确"handled in SGwilson"，本页不展开。[标志](../../../raw/current/scripts/prefabs/wx78_common.lua#L921-L928)

`possessable_chassis` 标签的消费方是虚影 brain：它以 `POSESSABLE_CHASSIS_TAGS = { "possessable_chassis" }` 在 SEE 距离内找有效机体，找到后经 `ActionNode` 用 `self.inst:PushEventImmediate("possess_chassis", { target = ... })` 把事件推给**虚影自身**，并把机体作为 `target` 数据带上——事件接收者是虚影，不是被占据的目标。[脑侧查找与推送](../../../raw/current/scripts/brains/braincommon.lua#L621-L657)

该事件由虚影自身的 SG 消费：`CommonHandlers.OnPossessChassis` 收到后 `GoToState("possess_chassis", data.target)`，在帧事件里才对**目标**调用 `target:TryToSpawnPossessedBody(isplanar, true)`，并按返回值决定是否 `inst.persists = false`；这是 SG 路径，与装笼释放路径（见下）各自独立。[SG 消费与帧事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2958-L3006)

## 捕获闭环（宿主侧顺序）

下列是本页涉及的宿主侧顺序；组件内部（捕获判定、瞄准者集合、等级/位面）不复制，见链接。

1. **虚影占据**：虚影 brain 找到带 `possessable_chassis` 的机体（即已插入本模块的宿主）后，把 `possess_chassis` 事件推给虚影自身、目标作数据（见[插槽接线](#插槽接线possessablechassis)）；`gestalt_cage.lua` 的 `UseableTargetedItem_ValidTarget` 也以该标签判定可用目标。[脑侧](../../../raw/current/scripts/brains/braincommon.lua#L629-L654)、[目标校验](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L334-L336)
2. **空笼捕获**：`ACTIONS.POUNCECAPTURE.fn` 取 `act.invobject`，确认有 `components.gestaltcage`、未被拟态揭示后，调用 `cage.components.gestaltcage:Capture(act.target, act.doer)`；玩家状态机 `pouncecapture_pre` 在 `onenter` 用 `tool.components.gestaltcage:OnTarget(target)` 标记瞄准，`onexit` 在打断时 `OnUntarget()`。[动作](../../../raw/current/scripts/actions.lua#L6588-L6600)、[状态机](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25720-L25805)、[Handler](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1753)
3. **装笼与消耗**：`gestaltcage:Capture` 要求目标有启用的 `gestaltcapturable`（近距离判定），成功后移除空笼本体并生成对应等级的 `gestalt_cage_filledN`；装载笼生成在地面。[捕获](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37)、[[reference/prefabs/gestalt-cage|幻灵捕获机]]、[[reference/components/gestaltcage]]、[[reference/components/gestaltcapturable]]
4. **释放回机体（可能失败仍消耗笼）**：`UseableTargetedItem_ValidTarget` 先以 `possessable_chassis` **预筛**可用目标；`OnUsedOnChassis` 的**执行门禁**检查的是**笼子 `inst`** 是否带 `irreplaceable`（不是目标），通过后只在目标同时有 `TryToSpawnPossessedBody` 方法与 `possessable_chassis` 标签时才调用 `target:TryToSpawnPossessedBody(inst.isplanar, true)`，随即**不看返回值**就 `inst:Remove()` 删笼并返回成功。[目标预筛](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L334-L336)、[执行与删笼](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L332)

   `TryToSpawnPossessedBody` 在 owner 为空、owner 是快照用户会话（`is_snapshot_user_session`）、或 `DoActivate(possessedbody)` 失败时返回 `false`（激活失败时还会回滚物理与备份机体）。由于 `OnUsedOnChassis` 忽略这个返回值，这些情况下笼子照样被消耗，却没有生成附身机体——所以"完成闭环"不是必然结果，要区分预筛、执行门禁、笼子消耗与成功生成四件事。[失败条件](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L166-L190)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| API／数据：`SOCKETNAMES.GESTALTTRAPPER` | 本体作为 socketable 声明该插槽；宿主在 slot 1 激活后才接受 | 常量值 `socket_gestalttrapper`；服务端 `SetSocketQuality(LOW)` | [常量](../../../raw/current/scripts/constants.lua#L3040)、[本体](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L22-L31) |
| 组件：`socketable`（经 `MakeItemSocketable_*`） | 提供插槽名、质量与自目标设置；宿主侧 `socketholder` 接收 | 客户端/服务端两段 helper；本页不展开 helper 内部 | [客户端](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L22)、[服务端](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L30-L31) |
| 组件：`inspectable`／`inventoryitem` | 可检视、可拾取的库存物；无 `equippable` | 仅服务端 | [组件段](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L33-L34) |
| 关联 Prefab：`gestalt_cage`（空笼） | 捕获工具，持 `gestaltcage` 组件；本模块给它提供可被占据的宿主 | 独立 prefab，玩家装备后执行 POUNCECAPTURE | [工厂](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L52-L98)、[组件挂载](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L93)；[[reference/prefabs/gestalt-cage|幻灵捕获机]] |
| 关联 Prefab：`gestalt_cage_filled1/2/3` | 捕获产物落地并可拾取。一级和二级可向符合条件的机体尝试释放 | 独立注册，各有动画/库存接线，不并入本页 | [注册](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L790-L792)、[库存](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L417-L417)；[[reference/prefabs/gestalt-cage|幻灵捕获机]] |
| 关联 Prefab：`gestalt_cage_swap_fx` | 空笼换装跟随层，与本模块无直接接线 | 归 [[reference/prefabs/gestalt_trail]] 覆盖 | [声明](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L789) |
| 组件：`gestaltcage`／`gestaltcapturable` | 捕获判定与目标标记；本页只给宿主侧接入顺序 | 机制归组件页，不重复展开 | [[reference/components/gestaltcage]]、[[reference/components/gestaltcapturable]] |

**归属判定**：`gestalt_cage.lua` 同时注册空笼、`gestalt_cage_swap_fx`、`filled1/2/3`、两个 placer 与 `gestalt_cage_filled_placerindicator`（共 8 项），其中 filled 三兄弟各自挂 `inventoryitem`，是独立库存物而非 FX 或本模块附属实体。其主体入口是 [[reference/prefabs/gestalt-cage|幻灵捕获机]]，换装 FX 登记于 [[reference/prefabs/gestalt_trail|外围 FX 族]]；`wx78_inventorycontainer` 归 B43，本页不抢其归属。[注册清单](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L788-L795)

## 常见陷阱与限制

- **本体不会捕获**：`wx78_gestalttrapper` 自身没有 `gestaltcage` 组件，也没有动作/状态机；把"捕获虚影"写到本体会落空，捕获必须经玩家装备的空笼与 `ACTIONS.POUNCECAPTURE`。[本体段](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L30-L38)、[动作](../../../raw/current/scripts/actions.lua#L6588-L6600)
- **标签与标志要成对撤销，漏掉的是不同字段**：`OnRemoveSocketable` 同时 `RemoveTag("possessable_chassis")` 与 `SetTrapper(inst, false)`。只漏 `RemoveTag` 会残留 `possessable_chassis` 标签，虚影仍可能把它当目标；只漏 `SetTrapper(false)` 则残留 `_has_trapper` 标志（标签已去掉，不再被该标签选中），两者后果不同，不能都写成"残留标签"。[撤销](../../../raw/current/scripts/prefabs/wx78_common.lua#L765-L768)、[SetTrapper](../../../raw/current/scripts/prefabs/wx78_common.lua#L921-L928)
- **装载笼的库存与位面图标。** 三个等级的装载笼各有独立 `inventoryitem`。只有二级安装 `SetIsPlanar`，它随位面标记切换库存图标。[一级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L417)、[二级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L538)、[三级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L629)、[图标切换](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L449-L479)、[二级接线](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L564-L568)
- **释放可能失败仍消耗笼**：`OnUsedOnChassis` 检查的是笼子自身的 `irreplaceable`，调用 `TryToSpawnPossessedBody` 后忽略返回值就删笼；owner 为空、为快照用户会话或 `DoActivate` 失败都会返回 `false`，结果是机体没生成、笼已消耗。[门禁与删笼](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L332)、[失败条件](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L166-L190)
- **遥控器按注册名与组件区分**：`winona_remote`（称手遥控器，工程技能物品，挂 `spellbook`／`aoetargeting`／`aoespell`，归 [[reference/prefabs/winona-remote]]）与 `wx78_drone_zap_remote`（WX-78 电刑机控制器，带 `wx_remotecontroller` 标签与 `equippable`／`batteryuser`，归 [[reference/prefabs/character-gear-extra]]）是两种不同注册。本模块本体经 `MakeItemSocketable_*` 挂 `socketable`，服务端另有 `inspectable`／`inventoryitem` 与闹鬼辅助，无 `equippable`、也无耐久组件；把这些遥控器的组件当成模块的组件会落空，`upgrademodule`／`finiteuses` 是 [[reference/prefabs/wx78-modules]] 电路芯片工厂的组件，不在本模块上。[称手遥控器](../../../raw/current/scripts/prefabs/winona_remote.lua#L650-L753)、[控制器](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L351-L418)、[本模块组件段](../../../raw/current/scripts/prefabs/wx78_gestalttrapper.lua#L21-L39)

## 验证记录

- 源码审阅：build 26474873，核验 `wx78_gestalttrapper.lua` 全文、`wx78_common.lua` 的插槽接收/撤销/`SetTrapper`/`ActivateSocketsIn`、`gestalt_cage.lua` 的空笼工厂、filled 释放判定（执行门禁检查笼子 `irreplaceable`、忽略 `TryToSpawnPossessedBody` 返回值仍 `inst:Remove()`）与注册清单、`wx78_backupbody.lua` 的 `TryToSpawnPossessedBody` 失败条件（owner 空／快照会话／激活失败返回 false）、`actions.lua` 的 POUNCECAPTURE、`SGwilson.lua` 的 pouncecapture 两状态、`braincommon.lua` 的 chassis 查找与事件推送给虚影自身、`commonstates.lua` 的 SG 消费与帧事件对目标调用、技能树与备份机体的激活点、`constants.lua` 插槽常量；简中名按 `chinese_s.po` 精确键 `STRINGS.NAMES.WX78_GESTALTTRAPPER`（灵体传输模块）核验。[po 键](../../../raw/current/scripts/languages/chinese_s.po#L355540-L355542)
- 未覆盖项：`gestaltcage`／`gestaltcapturable` 组件内部逻辑（按语义读组件页，未逐行回源组件实现）；`MakeItemSocketable_*` helper 与 `socketholder` 内部；`filled1`/`filled3` 的库存图像分支；技能树节点与备份机体完整流程；`wx78_big_spark.md` 等 FX 页未逐页复核。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[reference/components/gestaltcage|织影牢笼组件]]、[[index/reference/prefabs/index|Prefab 索引]]。
