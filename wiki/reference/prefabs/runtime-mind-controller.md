---
title: "远古织影者的心控减益（mindcontroller）"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "查远古织影者的心控减益如何筛选和续期，按目标绑定的网络实体如何发送心控事件与 HUD 进度。"
aliases: [mindcontroller, 心控减益, 远古织影者心控, 心控进度, 心控覆层]
tags: [prefab, network, server-client, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mindcontroller.lua, prefabs/stalker.lua, brains/stalkerbrain.lua, stategraphs/SGstalker.lua, stategraphs/SGwilson.lua, components/debuff.lua, components/debuffable.lua, entityscript.lua, mainfunctions.lua, scheduler.lua, tuning.lua, prefabs/player_common.lua, screens/playerhud.lua, widgets/mindcontrolover.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 远古织影者的心控减益（mindcontroller）

## 快速判断

- **职责与适用**：远古织影者 `stalker_atrium` 将 `mindcontroller` 作为具名减益挂给合格玩家。实体用同一目标设置引擎父实体和 `CLASSIFIED` 网络目标。[宿主挂载](../../../raw/current/scripts/prefabs/stalker.lua#L955-L971) [宿主注册](../../../raw/current/scripts/prefabs/stalker.lua#L1796-L1799) [目标绑定](../../../raw/current/scripts/prefabs/mindcontroller.lua#L6-L9)
- **优先使用**：查心控何时附着或延长，先看施术和同名减益的复用。查画面和控制触发，分别看 `mindcontrollevel` 与 `mindcontrolled`。[宿主筛选和挂载](../../../raw/current/scripts/prefabs/stalker.lua#L919-L971) [复用](../../../raw/current/scripts/components/debuffable.lua#L95-L107) [两类事件](../../../raw/current/scripts/prefabs/mindcontroller.lua#L15-L29)
- **重要副作用**：附着后进度逐 tick 累积，主模拟每次达到控制阈值的更新都会发 `mindcontrolled`。到期调用 `debuff:Stop()`，经宿主表撤销、脱离并移除实体。[任务与到期](../../../raw/current/scripts/prefabs/mindcontroller.lua#L15-L38) [Stop](../../../raw/current/scripts/components/debuff.lua#L28-L32) [宿主移除](../../../raw/current/scripts/components/debuffable.lua#L110-L123) [脱离回调](../../../raw/current/scripts/prefabs/mindcontroller.lua#L59-L64)
- **修改边界**：本页追到目标 HUD 和玩家状态图的具名事件入口。原版施术者的战斗阶段见 [[reference/prefabs/stalker#战斗阶段与随从|远古织影者战斗阶段]]。

## 注册与构造

| 注册名 | 两端工厂 | 主模拟分支 |
|---|---|---|
| `mindcontroller` | `fn` 创建 `Transform`、`Network`，设 `CLASSIFIED`，定义 `net_byte` `_level`。两端都在 `SetPristine` 前安排 `DoPeriodicTask(0, OnUpdate, nil, TheWorld.ismastersim)`。 | 装 `debuff`，接附着、续期和脱离回调，初始化 `countdown`。附着回调用目标实体做 `SetParent`，另用同一目标设置 `SetClassifiedTarget`。[字面注册与工厂](../../../raw/current/scripts/prefabs/mindcontroller.lua#L41-L69) [附着](../../../raw/current/scripts/prefabs/mindcontroller.lua#L6-L13) |

`mindcontroller` 的标题按效果描述。宿主 `stalker_atrium` 的简中名由 `STRINGS.NAMES.STALKER_ATRIUM` 核对。[宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L352805-L352807)

## 施术门禁与附着

1. 主模拟 Brain 在已有战斗目标、进入防御阶段且 `mindcontrol_cd` 不存在时查询 `HasMindControlTarget`。它在合资格玩家里用 `sanity:IsCrazy()` 计算人数，门槛是候选总数三分之一向上取整。候选数为零时该人数谓词也能满足，实际附着另过执行门禁。[防御阶段](../../../raw/current/scripts/brains/stalkerbrain.lua#L47-L49) [心控决策](../../../raw/current/scripts/brains/stalkerbrain.lua#L104-L111) [战斗目标](../../../raw/current/scripts/brains/stalkerbrain.lua#L134-L148) [人数门槛](../../../raw/current/scripts/prefabs/stalker.lua#L937-L952)
2. `SGstalker` 在 `mindcontrol_loop` 进入和更新时调用 `MindControl()`，重查存活、非鬼魂、启用 debuff、引擎实体可见与空间条件。远古织影者自身在活跃中庭竞技场范围内时，要求目标也通过同一个中庭门的竞技场检查。其他情况用施术者的 `STALKER_MINDCONTROL_RANGE`（`15`）。实际施加还读目标的 `sanity:GetPercentNetworked()`，门槛为 `<= .4`，有 `dappereffects` 时改为 `<= .3`。[状态图调用](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1291-L1306) [目标门禁](../../../raw/current/scripts/prefabs/stalker.lua#L919-L935) [施加](../../../raw/current/scripts/prefabs/stalker.lua#L955-L971) [中庭条件](../../../raw/current/scripts/prefabs/stalker.lua#L976-L981) [调值](../../../raw/current/scripts/tuning.lua#L2359-L2360) [距离调值](../../../raw/current/scripts/tuning.lua#L3421-L3423)
3. `v:AddDebuff("mindcontroller", "mindcontroller")` 经 `EntityScript` 的减益资格检查后交宿主 `debuffable`。无同名记录时组件 `SpawnPrefab`，登记移除监听、设置 `ent.persists = false` 并 `AttachTo`。已有同名记录时调用同个实体的 `Extend`，保留已累积进度。`MindControl()` 的返回计数发生在调用前，用于状态图收尾，单凭计数无法确认每次登记成功。[计数与调用](../../../raw/current/scripts/prefabs/stalker.lua#L955-L971) [实体入口](../../../raw/current/scripts/entityscript.lua#L2148-L2161) [宿主登记与复用](../../../raw/current/scripts/components/debuffable.lua#L72-L107) [附着和续期回调](../../../raw/current/scripts/components/debuff.lua#L35-L55)

## 进度、续期与退出

- **两端进度**：任务时间参数为 `0`，调度器把当前 tick 或更早的到期任务推至下一 tick。找到引擎父实体才累积 `_level`，两端各用 `set_local(old + 1)` 加至 `135`，并向父实体发送 `mindcontrollevel = level / 135`。`_level` 用 netvar 承载，这条周期回调每次增长调用的是 `set_local`。[调度](../../../raw/current/scripts/scheduler.lua#L280-L300) [累积与发事件](../../../raw/current/scripts/prefabs/mindcontroller.lua#L15-L29) [任务装配](../../../raw/current/scripts/prefabs/mindcontroller.lua#L47-L53)
- **主模拟续期**：`ExtendDebuff` 读取当前进度，每次重设 `countdown`。低于 `110` 用 `3 + (135 - 110)`，达到 `110` 则用 `3 + floor(STALKER_MINDCONTROL_DURATION / FRAMES + .5)`，本版时长调值为 `3.5` 秒。首次跨阈值的更新会重设一次，达到阈值的每次更新向父实体推 `mindcontrolled` 并带 `duration`。随后该 tick 也参与倒计时。[阈值与倒计时](../../../raw/current/scripts/prefabs/mindcontroller.lua#L2-L38) [时长调值](../../../raw/current/scripts/tuning.lua#L3421-L3423)
- **显式退出**：主模拟倒计时耗尽时 `debuff:Stop()` 要求目标已经附着，再通过目标 `RemoveDebuff` 清宿主词条、触发 `OnDetach`，调用该 Prefab 的 `inst.Remove`。玩家退出的 `RemoveOnDespawn` 也会移除没设 `keepondespawn` 的减益。实体 `Remove` 取消自身待执行任务，寿命依这条显式清理链核验。[到期](../../../raw/current/scripts/prefabs/mindcontroller.lua#L32-L37) [停止和脱离](../../../raw/current/scripts/components/debuff.lua#L28-L50) [移除登记](../../../raw/current/scripts/components/debuffable.lua#L110-L123) [退出筛选](../../../raw/current/scripts/components/debuffable.lua#L39-L48) [玩家清理入口](../../../raw/current/scripts/prefabs/player_common.lua#L1424-L1436) [实体清理](../../../raw/current/scripts/entityscript.lua#L1747-L1759)

## 关联机制导航

| 对象 | 生效条件与用途 | 证据 |
|---|---|---|
| 组件 `debuff`／`debuffable` | 前者在心控实体上提供附着、续期和脱离，后者在目标上索引同名减益。通用保存可把仍附着的减益写进宿主数据。 | [[reference/components/debuff]] · [[reference/components/debuffable#保存恢复与移除]] · [保存和载入](../../../raw/current/scripts/components/debuffable.lua#L126-L149) |
| 目标 `PlayerHud` 与 `MindControlOver` | HUD 用 owner 创建覆层，覆层监听 owner 的 `mindcontrollevel`，收到正值时刷新退场任务。进度事件停发后按覆层的任务和动画回落。 | [HUD 装配](../../../raw/current/scripts/screens/playerhud.lua#L178-L181) [监听与退场](../../../raw/current/scripts/widgets/mindcontrolover.lua#L25-L78) |
| 目标状态图 `SGwilson` | `mindcontrolled` 的外层入口按 `busy` 和死亡状态检查进入控制态。该状态图另有内部事件处理。 | [事件入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2058-L2062) [循环内处理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L14819-L14839) |

## 常见陷阱与限制

- 单独生成实体会初始化任务和倒计时。未附着时没有父实体产生进度事件，`debuff:Stop()` 也因无目标而跳过。借用原版时应走目标的减益挂载链。[无父分支和停止](../../../raw/current/scripts/prefabs/mindcontroller.lua#L15-L38) [任务初始化](../../../raw/current/scripts/prefabs/mindcontroller.lua#L49-L64) [停止条件](../../../raw/current/scripts/components/debuff.lua#L28-L32)
- `persists = false` 排除世界根实体保存，宿主的 `debuffable:OnSave()` 仍能内嵌记录。载入时重新构造、登记和附着。该 Prefab 没有持久化 `_level` 或 `countdown` 的回调，进度和计时由新实例建立。[根实体筛选](../../../raw/current/scripts/mainfunctions.lua#L1113-L1135) [内嵌存读](../../../raw/current/scripts/components/debuffable.lua#L126-L149) [存档回调协议](../../../raw/current/scripts/entityscript.lua#L1936-L1962) [工厂初始化](../../../raw/current/scripts/prefabs/mindcontroller.lua#L41-L69)

## 验证记录

- 2026-11-29，`steam-buildid:26797476`。核验注册、原版施术门禁、具名减益附着与续期、两端进度、两类消费者入口、移除与宿主存读边界。`mindcontroller` 的简中 `STRINGS.NAMES`、`SKIN_NAMES` 精确键无命中。
- 未运行游戏。未实测附着到达时序及两端进度对齐、存读档和重连画面。公共玩家控制、预测、状态图和技能树依赖暂缓至 PC 先导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
