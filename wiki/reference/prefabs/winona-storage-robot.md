---
title: "薇机人（winona_storage_robot）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇诺娜工程版储存机器人，落地可接电路充电。已部署的机器人失活后可周期检查搬运工作，标记等待最低电量时须达到第 3 段才开始检查，找到工作后才重新部署。读档时有剩余电量且存有出生点会直接部署。"
aliases: ["winona_storage_robot", "winona_storage_robot_placer", "薇机人", "薇诺娜储存机器人", "W.I.N.bot"]
tags: [prefab, creature, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winona_storage_robot.lua", "components/fueled.lua", "stategraphs/SGwinona_storage_robot.lua", "languages/chinese_s.po", "mainfunctions.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 薇机人（winona_storage_robot）

## 快速判断

- 职责与适用：工程电路驱动的储存机器人。物品态接电池充电，部署后装 SG／Brain 执行拾取与储存，失活时回退到物品物理并重新接电；官方简中名「薇机人」取自 `STRINGS.NAMES.WINONA_STORAGE_ROBOT`＝「W.I.N.bot」的简中译文。[工厂](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L659-L828)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L354905-L354907)
- 优先使用：需要「工程电池网供电 + 可部署 + 屏幕外自动失活／再激活」的机器人时用本注册；靠 `MAGIC` 燃料与废料修理的 [[reference/prefabs/storage-robots]] 是另一族。[构造](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L736-L779)
- 重要副作用：`_isactive` netvar 随部署／失活切换；失活会拆掉 `locomotor`／SG／Brain 并改回 `inventoryitem` 物理。仍处于已部署状态时，低于 `WINONA_STORAGE_ROBOT_LOW_FUEL_PCT`（2%）并失活，或燃料归零，都会置 `_waitforminbattery`。已部署、失活、未持有且仍有电时可尝试启动周期观察。带等待标记时须达到第 3 段（50% 起）才启动。周期任务发现可搬运工作后由 `TryReactivate` 重新部署。读档时若仍有电且存有出生点，则直接 `OnDeploy`。[部署](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L174-L203)、[失活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L233-L266)、[观察与再激活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L205-L231)、[读档分支](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L401-L425)
- 修改边界：`deployable` 由燃料段回调动态装卸——`fn` 内没有直接 `AddComponent("deployable")` 语句，但工厂末尾用正值 `WINONA_STORAGE_ROBOT_FUEL` 初始化触发段回调（0→正段），工厂返回时组件已挂好、新造实体可部署；只有燃料归零后才移除，空电实例不可部署。接线火花 `winona_battery_sparks` 是本文件 `prefabs` 列表中的已注册 FX，不同于传送台内部未注册火花。本页不展开废料修理链（本族无 `forgerepairable`）。[初始化](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L774-L783)、[动态装卸](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L337-L355)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winona_storage_robot` | `fn`：公共端 `MakeInventoryPhysics`、`companion`／`NOBLOCK`／`scarytoprey`／`storagerobot`／`engineering`／`engineeringbatterypowered`／`usedeploystring` 标签、`_originx`／`_originz`／`_isactive` netvar、`idle_off` 动画与 `wire` 隐藏、非专用服 `deployhelper` → `SetPristine` → 主模拟挂 `knownlocations`／`inspectable`／`inventory`／`inventoryitem`／`circuitnode`／`powerload` 与事件监听，末尾挂 `fueled`（4 段）并用正值 `InitializeFuelLevel` 后 `RefreshLedStatus` | 物品／部署双形态；`fn` 无 SG／Brain／`locomotor`，也无直接 `AddComponent("deployable")` 语句，但末尾正值燃料初始化触发 `OnSectionChanged(4, 0)` 在工厂内补挂 `deployable`，因此工厂返回的新实体可部署（空电后才移除）。`DoTaskInTime(0, OnInit)` 接电路。[注册](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L827-L828)、[构造](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L659-L784)、[段回调](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L337-L343)、[初始化触发](../../../raw/current/scripts/components/fueled.lua#L289-L302) |
| `winona_storage_robot_placer` | `MakePlacer(..., placer_postinit_fn)`；`CreatePlacerStorageRobot` 是未注册的子实体，挂到预览上显示机器人本体 | 仅部署预览；`deployhelper_key = "winona_battery_engineering"`，`engineering_footprint_override = WINONA_STORAGE_ROBOT_FOOTPRINT` | [预览](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L788-L828) |

注册名逐字取 `return` 语句首个实参／工厂名；工程版没有 `_item` 注册名。[注册](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L827-L828)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`circuitnode`／`powerload`／`fueled` | `circuitnode` 范围 `WINONA_BATTERY_RANGE - WINONA_STORAGE_ROBOT_FOOTPRINT + WINONA_ENGINEERING_FOOTPRINT`、`rangeincludesfootprint = true`；`powerload` 默认 0、充电时 `WINONA_STORAGE_ROBOT_POWER_LOAD_CHARGING`；`fueled` 为 `FUELTYPE.MAGIC`、`rate = 1`、4 段 | 仅主模拟；`AddBatteryPower` 调 `SetCharging`，临时把 `rate` 设为 `WINONA_STORAGE_ROBOT_RECHARGE_RATE` 并乘 `quickcharge` 的 `QUICKCHARGE_MULT` | [接线](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L736-L745)、[充能](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L109-L139) |
| 部署：`OnDeploy` | 换角色物理、按 `pt` 传送、装 `locomotor`（`WINONA_STORAGE_ROBOT_RUNSPEED`）、`SetStateGraph("SGwinona_storage_robot")`＋`SetBrain(brain)`、`fueled:StartConsuming()`、更新出生点、`_isactive:set(true)` | 仅主模拟；加载时 `OnLoad` 调 `OnDeploy(inst)` 不传 `pt` | [部署](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L174-L203)、[加载](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L411-L412) |
| 失活：`OnDeactivateRobot` | 拆 Brain／SG／`locomotor`、停 `fueled`、清动作与声音、改回 `inventoryitem` 物理、`_isactive:set(false)`；未持有时重新 `ConnectTo("engineeringbattery")` | 仅主模拟；SG 的 `idle` 在空电或 `wantstosleep` 时转 `poweroff`，该状态 `animover` 才回调 `OnDeactivateRobot`（退场链）。失活时只在电量低于 2% 或燃料归零且仍部署时设 `_waitforminbattery`；醒着时启动 `TryWatchForReactivate` | [失活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L233-L266)、[SG 退场](../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L48-L52)、[poweroff 回调](../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L113-L118) |
| 动态组件：`deployable` | `OnSectionChanged` 在 `oldsection == 0` 时 `AddComponent("deployable")`（`restrictedtag = "handyperson"`、`SetDeploySpacing(DEPLOYSPACING.DEFAULT)`、`ondeploy = OnDeploy`），`newsection == 0` 时移除；`oldsection < 3 and newsection >= 3` 时尝试再激活 | 仅主模拟；`fn` 无直接添加语句，但工厂末尾正值 `InitializeFuelLevel` 触发 `oldsection==0` 分支，故工厂返回时已挂 `deployable`；只有燃料归零后组件被移除、空电实例不可部署。归零时若仍 `_deployed`，同时置 `_waitforminbattery` | [分段](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L337-L355)、[初始化](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L774-L779) |
| 再激活：`TryReactivate`／`TryWatchForReactivate` | 每 3 秒检查是否有可拾取物或可存物品/容器，有则 `OnDeploy(inst)`；须已部署、无 SG、未持有、非空电，且不在等待最低电量的门槛内 | 仅主模拟；`_waitforminbattery` 要求当前段 ≥3（第 3 段起）才启动监视，且 `TryReactivate` 实际要有可拾取／可存入目标才 `OnDeploy`；未标等待的已部署、未持有、非空电实例可直接启动观察。并非「已满段」才启动 | [再激活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L205-L231) |
| 状态／LED | `SetLedEnabled`／`CancelLedBlink`／`SetLedStatusOn`／`Off`／`Blink`／`RefreshLedStatus` 按充电、满电、空电与睡眠切换灯与闪烁任务；`GetStatus` 在无 SG 时返回 `CHARGING`／`CHARGED`／`OFF`／`SLEEP` | 主模拟；`OnEntitySleep` 保存剩余闪烁时间，`OnEntityWake` 恢复 | [LED](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L25-L92)、[状态](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L582-L590) |
| 物品／持有生命周期 | `OnPutInInventory` 取消初始化任务、`SetWasDeployed(false)` 并失活、`Disconnect`；`OnDropped` 落地接 `engineeringbattery` 否则断开；`on_no_longer_landed`／`floater_startfloating` 断开或失活 | 仅主模拟；`_landed_owner` 的 `winona_gadget_recharge` 技能决定是否 `_quickcharge` | [持有](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L268-L335) |
| 工具／数据：`StorageRobotCommon` | 共用 `prefabs/storage_robot_common.lua` 的出生点与 `FindItemToPickupAndStore`／`FindContainerWithItem`，Brain 仍是 `storage_robotbrain` | 主模拟；与 [[reference/prefabs/storage-robots]] 共享工具但注册独立 | [引入](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L15-L16)、[再激活判定](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L205-L218) |
| 标签：`nobundling` | `OnItemGet`／`OnItemLose` 按单格 `inventory` 是否含 `nobundling` 物品动态加／删同名标签 | 仅主模拟；事件 `itemget`／`itemlose` 驱动 | [标签](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L647-L657) |
| 存读档 | `OnSave` 写充电剩余毫秒 `power`、`deployed`／`waitforminbattery` 与 `quickcharge`；`OnLoad` 恢复这些字段，非空电且存有出生点则直接 `OnDeploy`，否则接电路并按需等再激活 | 仅主模拟；`power` 以 `GetTaskRemaining * 1000` 存；读档直接部署不经第 3 段门禁、也不先搜索搬运对象，与运行中失活后的自动再激活路径不同 | [存读](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L384-L428) |

## 常见陷阱与限制

- **和瓦器人当成同一注册的不同形态**：两者独立文件、独立注册。本族无 `forgerepairable`、靠电路充电，部署态才有 SG／Brain；瓦器人靠燃料与废料修理、构造即挂 SG／Brain。修理材料见 [[reference/prefabs/wagpunk-bits]]。[本族构造](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L659-L784)、[瓦器人构造](../../../raw/current/scripts/prefabs/storage_robot.lua#L581-L601)
- **把「构造时无直接 AddComponent」读成「新造实体不能部署」，或把旧档空电读成「组件从未挂出」**：三个状态要分开。① `fn` 里确实没有直接 `AddComponent("deployable")` 语句；② 工厂末尾用正值 `WINONA_STORAGE_ROBOT_FUEL` 初始化，`InitializeFuelLevel` 触发 `OnSectionChanged(4, 0)` 的 `oldsection==0` 分支把 `deployable` 挂上，所以工厂返回的新实体已可部署；③ 旧档空电走的是「先挂后卸」，不是「从未挂出」：`SpawnSaveRecord` 先按工厂生成实体（此时满燃料态、`deployable` 已挂、段位 4），再 `SetPersistData` 恢复存档，且逐组件 `OnLoad` 先于宿主 `OnLoad` 执行；`fueled:OnLoad` 读到 `data.fuel = 0`，Lua 中 0 为真，仍调用 `InitializeFuelLevel(0)`，段位由 4→0 触发段回调，宿主在 `newsection == 0` 分支把先前挂上的 `deployable` 移除（运行中被扣到 `newsection==0` 也走同一分支）。空电实例最终不可部署，是读档后被卸除的结果，而非工厂没挂。[生成再恢复存档](../../../raw/current/scripts/mainfunctions.lua#L464-L503)、[组件 OnLoad 先于宿主](../../../raw/current/scripts/entityscript.lua#L2000-L2020)、[初始化](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L774-L779)、[段回调](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L337-L350)、[fueled OnLoad](../../../raw/current/scripts/components/fueled.lua#L139-L142)、[InitializeFuelLevel](../../../raw/current/scripts/components/fueled.lua#L289-L302)
- **失活等于销毁／不再回来，或「失活就等最低电量」**：失活保留 `_deployed` 与出生点；但只有正常失活时电量低于 `LOW_FUEL_PCT`（2%）或燃料归零且仍部署才置 `_waitforminbattery`，屏幕外失活还先有 2 秒延时且传送后若被唤醒就直接退出。标了等待的实例要充到当前段 ≥3 才启动周期观察，未标等待的已部署实例可直接观察；周期任务仍要有可拾取／可存入目标才 `OnDeploy`。并非所有失活都进入等最低电量分支。[失活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L233-L266)、[再激活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L205-L231)、[阈值](../../../raw/current/scripts/tuning.lua#L3738)
- **把电路入口当固定半径**：`circuitnode` 范围含 footprint 修正且 `rangeincludesfootprint = true`，不能把 `finder` 半径或对端满额标签当所有入口硬约束。[接线](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L736-L742)
- **接线火花当未注册 FX**：本文件的 `DoWireSparks` 生成的是 `prefabs` 列表里声明的 `winona_battery_sparks`，与传送台的未注册内部火花不同。[资源](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L10-L13)、[火花](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L612-L622)

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873；覆盖注册与构造分端、电路充能、部署／失活／再激活、动态 `deployable`、LED／状态、持有与存读档；未审校 Brain 决策细节、SG 状态帧、技能树增益全流程与客户端灯效时序。
- 游戏运行：未运行；部署、失活再激活、充能与屏幕外搬运待实测。

相关：[[reference/prefabs/storage-robots]]、[[reference/prefabs/wagpunk-bits]]

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
